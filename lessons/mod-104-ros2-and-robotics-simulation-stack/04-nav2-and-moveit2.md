# Nav2 for Navigation and MoveIt 2 for Manipulation Planning

## Motivation

A policy that produces `cmd_vel` on an open floor is a toy. A real deployment has to replan around a human, recover from a stuck condition, flip to teleop when the operator asks, and not drive into the loading-dock door. A manipulation policy that outputs joint-space waypoints is likewise a toy — a real manipulation stack has to plan around the cart in the workcell, retime the trajectory for the active controller, respect the collision envelope of the object in the gripper, and hand the executed trajectory off to `joint_trajectory_controller`.

**Nav2** and **MoveIt 2** are the two application-layer stacks that fill those gaps. They sit between the policy / operator above and the `ros2_control` controllers below. The robotics-ML engineer rarely *writes* a new global planner or a new motion planner — they *configure* and *extend* these two stacks, and they make sure the policy's output contract matches what Nav2 and MoveIt 2 expect. This chapter opens that contract.

## Learning objectives

- Describe Nav2's **behavior-tree-driven** architecture — the servers (`bt_navigator`, `planner_server`, `controller_server`, `smoother_server`, `recoveries_server`, `waypoint_follower`), the behavior-tree engine, and the `nav2_lifecycle_manager`.
- Choose Nav2's **global planner** (NavFn / Theta* / SmacPlanner2D / SmacPlannerHybrid / SmacPlannerLattice) and **local controller** (DWB / MPPI / Regulated Pure Pursuit / Rotation Shim) for a given platform.
- Configure Nav2's **costmap_2d** with the standard layer stack (`static_layer`, `obstacle_layer`, `voxel_layer`, `inflation_layer`, `keepout_filter`) and the **sensor sources**.
- Describe MoveIt 2's planning pipeline — **planning scene**, **planner plugins** (OMPL, Pilz Industrial Motion Planner, CHOMP, STOMP, TrajOpt), trajectory processing, and the move-group action server.
- Configure MoveIt 2 against `ros2_control` through the **`controller_manager` interface** (`FollowJointTrajectory` action), and know where **MoveIt Servo** replaces the plan-execute pattern with a 125+ Hz jacobian-pseudo-inverse teleop path.

## Reading pointers

- Nav2 project. [*Nav2 documentation*](https://docs.nav2.org/) — architecture, configuration, plugin reference.
- Macenski, Martín, White, Clavero. *The Marathon 2: A Navigation System*. IROS 2020. The paper on which the current Nav2 architecture is based.
- Macenski et al. *From the desks of ROS maintainers: A survey of Modern & Capable Mobile Robotics Algorithms in the Robot Operating System 2*. Robotics and Autonomous Systems 150, 2022. The Nav2 planner / controller survey.
- MoveIt project. [*MoveIt 2 documentation*](https://moveit.picknik.ai/main/index.html) — architecture, tutorials, plugin reference.
- Coleman, Şucan, Chitta, Correll. *Reducing the Barrier to Entry of Complex Robotic Software: a MoveIt! Case Study*. Journal of Software Engineering for Robotics, 2014.
- Pilz GmbH. [*Pilz Industrial Motion Planner*](https://moveit.picknik.ai/main/doc/examples/pilz_industrial_motion_planner/pilz_industrial_motion_planner.html).
- Kappler, Özçelikkale et al. [*MoveIt Servo*](https://moveit.picknik.ai/main/doc/examples/realtime_servo/realtime_servo_tutorial.html).

## Nav2 — architecture and the behavior tree

Nav2's top-level entity is a **behavior tree** that lives in `bt_navigator`. A navigation action (`NavigateToPose`, `NavigateThroughPoses`) is executed by ticking a tree of composite nodes (`Sequence`, `Fallback`, `RecoveryNode`, `PipelineSequence`) over leaves that call Nav2 subsystems:

- `ComputePathToPose` — asks `planner_server` for a global path.
- `FollowPath` — asks `controller_server` to drive along the path.
- `SmoothPath` — asks `smoother_server` to post-process.
- `Spin`, `BackUp`, `Wait`, `ClearEntireCostmap` — recovery leaves.
- `RateController`, `PathLongerOnApproach`, `IsBatteryLow` — decorators / conditions.

```
bt_xml (behavior tree, user-editable)
    |
    v
+------------------+     +----------------+     +-------------------+
|   bt_navigator   | --> | planner_server | --> |  global costmap   |
|  (ticks BT)      |     +----------------+     +-------------------+
+----+-------------+     +----------------+     +-------------------+
     |                  | controller_svr | --> |  local  costmap   |
     +----------------->+----------------+     +-------------------+
     +----------------->+----------------+
                        | smoother_server|
                        +----------------+
                        +----------------+
                        | recoveries_svr |
                        +----------------+
                        +----------------+
                        | waypoint_flwr  |
                        +----------------+

    All servers are LifecycleNodes. nav2_lifecycle_manager
    sequences them: configure → activate → (run) → deactivate → cleanup.
```

The engineer's loop is almost always: **tweak the BT XML** to add a recovery or a pre-flight check, **tweak the costmap YAML** to add a sensor source or a layer, and **swap plugins** at the planner / controller slot. You rarely touch the C++ of a server.

A minimal behavior-tree snippet (`nav2_bt_navigator` ships this as the default):

```xml
<root main_tree_to_execute="MainTree">
  <BehaviorTree ID="MainTree">
    <RecoveryNode number_of_retries="6" name="NavigateRecovery">
      <PipelineSequence name="NavigateWithReplanning">
        <RateController hz="1.0">
          <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
        </RateController>
        <FollowPath path="{path}" controller_id="FollowPath"/>
      </PipelineSequence>
      <ReactiveFallback name="RecoveryFallback">
        <GoalUpdated/>
        <RoundRobin name="RecoveryActions">
          <Sequence name="ClearingActions">
            <ClearEntireCostmap name="ClearLocalCostmap-Context"
                                service_name="local_costmap/clear_entirely_local_costmap"/>
            <ClearEntireCostmap name="ClearGlobalCostmap-Context"
                                service_name="global_costmap/clear_entirely_global_costmap"/>
          </Sequence>
          <Spin spin_dist="1.57"/>
          <Wait wait_duration="5"/>
          <BackUp backup_dist="0.15" backup_speed="0.025"/>
        </RoundRobin>
      </ReactiveFallback>
    </RecoveryNode>
  </BehaviorTree>
</root>
```

### Costmap layers and sensor sources

`costmap_2d` is a plug-in layered grid. The layers you will configure:

- **`static_layer`** — reads an occupancy map from `/map` (produced by SLAM or by hand) and marks it as the base layer.
- **`obstacle_layer`** — marks and clears cells from a 2-D laser or sonar sensor source.
- **`voxel_layer`** — the same but for 3-D point clouds; collapses to 2-D with a configurable z-band.
- **`inflation_layer`** — expands lethal cells by the robot's inscribed / circumscribed radius into a cost gradient; the planner uses this to stay away from walls.
- **`range_sensor_layer`** — single-beam sonar / IR.
- **`keepout_filter`, `speed_filter`** — mask-based filters loaded from the map server; handy for staff-only zones.
- **`denoise_layer`** — ray-cast-free morphological denoising.

Sources are configured by name:

```yaml
local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: odom
      robot_base_frame: base_link
      rolling_window: true
      width: 6
      height: 6
      resolution: 0.05
      plugins: ["voxel_layer", "inflation_layer"]
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        observation_sources: scan
        scan:
          topic: /scan
          data_type: LaserScan
          marking: true
          clearing: true
          obstacle_max_range: 2.5
          raytrace_max_range: 3.0
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        inflation_radius: 0.55
```

### Planner plug-ins

| Plugin | Best for | Notes |
| --- | --- | --- |
| `nav2_navfn_planner::NavfnPlanner` | Any holonomic / diff-drive on a 2-D grid | Dijkstra / A*; the default, fine for most indoor robots. |
| `nav2_smac_planner::SmacPlanner2D` | 2-D holonomic / diff-drive with analytic path smoothing | Grid-based A* with smoother. |
| `nav2_smac_planner::SmacPlannerHybrid` | Ackermann / car-like bases | Hybrid-A* with Reeds-Shepp primitives; respects minimum-turning-radius. |
| `nav2_smac_planner::SmacPlannerLattice` | Mixed differential / omni with multi-primitive motion sets | State-lattice planning. |
| `nav2_theta_star_planner::ThetaStarPlanner` | Any-angle paths on a grid | Shorter geometric paths than vanilla A*. |

### Controller plug-ins (local, 10–20 Hz)

| Plugin | Best for | Notes |
| --- | --- | --- |
| `dwb_core::DWBLocalPlanner` | Diff-drive / holonomic, classical DWA lineage | Sample-and-score critic framework; well-documented. |
| `nav2_mppi_controller::MPPIController` | Diff-drive, Ackermann, omni | Model-Predictive Path Integral; strong on obstacle-rich environments. |
| `nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController` | Diff-drive and Ackermann | Simple, predictable, few parameters — a common first-fit. |
| `nav2_rotation_shim_controller::RotationShimController` | Composed with any of the above | Wraps another controller and spins in place first to align heading. |
| `nav2_graceful_controller::GracefulController` | Egomotion that respects terminal heading | Based on the Graceful Controller of Park et al. |

Nav2 ships many more; the full catalogue is in the docs.

### Lifecycle and bringup

Every Nav2 server is a `rclcpp_lifecycle::LifecycleNode`. `nav2_lifecycle_manager` is a central node that calls the configure / activate transitions in the right order on the server list and exposes `/lifecycle_manager_navigation/manage_nodes` so the operator can `startup`, `shutdown`, `pause`, `resume`, or `reset` the whole stack from one service call.

## MoveIt 2 — architecture

MoveIt 2 is the motion-planning front-end for manipulators. Its central node is **`move_group`** — a lifecycle node that:

1. Listens to `/joint_states` + the URDF + `tf` + the **planning scene** (collision objects, attached objects, octomap) to build a world model.
2. Exposes the `moveit_msgs/action/MoveGroup` action and the `moveit_msgs::srv::GetPositionIK` / `GetPositionFK` / `GetCartesianPath` services.
3. Dispatches the plan request to the active **planner plugin** (default: OMPL-based).
4. Runs **trajectory processing** (time-parameterisation, smoothing).
5. Executes the trajectory via `FollowJointTrajectory` on the right `ros2_control` controller.

```
+----------------+       +--------------+       +------------------+
|  user / policy | --->  |  move_group  | --->  | planner plugin   |
|  (action/srv)  |       |   (lifecyc.) |       | (OMPL/Pilz/etc.) |
+----------------+       +------+-------+       +--------+---------+
                                |                        |
                        +-------v------+         +-------v---------+
                        | PlanningScene| <-----> | planning request|
                        | Monitor      |         +--------+--------+
                        +------+-------+                  |
                               |                   +------v------+
                           TF, /joint_states,      | traj proc   |
                           octomap, collision      +------+------+
                           objects                        |
                                                   +------v------+
                                                   | controller  |
                                                   | manager     |
                                                   | (ros2_ctrl) |
                                                   +-------------+
```

### Planner plugins

MoveIt 2 ships several, selected by `planning_pipeline`:

| Pipeline | Planners | Best for |
| --- | --- | --- |
| `ompl` | RRT-Connect, RRT*, PRM, KPIECE, EST, etc. (from the Open Motion Planning Library) | General joint-space planning in cluttered scenes. Default. |
| `pilz_industrial_motion_planner` | Deterministic LIN / PTP / CIRC | Industrial-style point-to-point / linear / circular motions where the trajectory must be predictable and unchanging. |
| `chomp` | Covariant Hamiltonian Optimisation | Smoothing a seed trajectory through a cost field. |
| `stomp` | Stochastic Trajectory Optimization | Noisy sampled perturbations; good at escaping local minima. |
| `trajopt` | Sequential Convex Optimisation | Smooth, constraint-rich trajectories (TrajOpt from Schulman et al.). |

The engineer rarely implements a new planner. They do pick between pipelines per task (industrial station-to-station work → Pilz; cluttered bin-picking → OMPL + CHOMP smoother) and tune the `planning_adapter` chain that pre- and post-processes requests.

### The planning scene

The **planning scene** is MoveIt 2's world model — the robot's current joint state + a collection of **collision objects** + **attached objects** (what the end-effector is currently holding) + an optional **octomap** (3-D occupancy from a depth sensor). Updates come in via `/planning_scene` and `/planning_scene_world`; an attached object follows the end-effector in the collision check and is detached by a service call.

Three guardrails:

- **Keep collision geometry simple.** Primitives (box, sphere, cylinder) check 10–100× faster than meshes. Use meshes only where primitives cannot approximate the shape.
- **Octomap resolution dominates planning latency.** Start at 2.5 cm for tabletop manipulation; coarser for mobile manipulation.
- **Allowed Collision Matrix (ACM).** The ACM lists link pairs that may collide (self-collision between adjacent links, finger-against-held-object). MoveIt Setup Assistant generates a conservative default; review it when a plan unexpectedly fails.

### Controller manager interface

MoveIt 2 integrates with `ros2_control` through the `moveit_controller_manager` plugin. The default implementation is `moveit_simple_controller_manager/MoveItSimpleControllerManager`, configured with:

```yaml
moveit_simple_controller_manager:
  controller_names:
    - arm_controller
    - gripper_controller

  arm_controller:
    type: FollowJointTrajectory
    action_ns: follow_joint_trajectory
    default: true
    joints:
      - panda_joint1
      - panda_joint2
      # ... through joint7
  gripper_controller:
    type: GripperCommand
    action_ns: gripper_cmd
    default: true
    joints:
      - panda_finger_joint1
```

MoveIt 2 sends the plan to `/panda_arm_controller/follow_joint_trajectory` (a `control_msgs/action/FollowJointTrajectory`). The controller side (chapter 03) tracks the trajectory on the realtime thread.

### MoveIt Servo — the 125+ Hz Cartesian path

For teleoperation, visual-servoing, and policy outputs that want to command a 6-DoF Cartesian velocity rather than a planned trajectory, MoveIt Servo computes a Jacobian pseudo-inverse update at 125+ Hz. Input: `geometry_msgs/TwistStamped` (end-effector twist) or `JointJog` (joint velocity). Output: joint-position or joint-velocity commands streamed to `ros2_control`. Collision avoidance and singularity-handling scale factors are built in.

Three use cases the engineer reaches for:

- **Visual-servoing** — a pose-regression network outputs `Twist`; Servo tracks it without a replan per step.
- **Teleoperation** — a space-mouse / VR controller outputs a 6-DoF twist; Servo projects it onto the arm.
- **Policy fine-tuning** — a learned residual publishes a Cartesian correction on top of a planned trajectory.

Servo is *not* a planner; it will drive into obstacles if you let it. Pair with a collision-scaling plugin.

## Policy ↔ Nav2 / MoveIt 2 contract

The key insight for mod-106 / mod-107 / mod-108 is that *you do not have to replace Nav2 or MoveIt 2 to use a learned policy*. The three canonical integration patterns:

1. **Policy produces a goal.** The policy outputs a `PoseStamped`; Nav2 or MoveIt 2 plans and executes to it. Good for high-level navigation ("go to the kitchen") or pick-and-place ("pick the mug at this pose"). The policy never touches the realtime thread.
2. **Policy replaces the planner, not the controller.** The policy outputs a joint-space trajectory or waypoints; `joint_trajectory_controller` tracks it. Covers end-to-end imitation learning for manipulation. MoveIt 2 is still in the path for the planning-scene collision check.
3. **Policy replaces the controller.** The policy outputs `Twist` (mobile) or Cartesian velocity (manipulation) at 10–30 Hz; MoveIt Servo or a custom `ros2_control` chainable-controller tracks it. Covers visuomotor policies for continuous-control tasks.

Mod-106 chapter on action-space design opens this choice in detail; this chapter's job is to make sure you know the four interfaces (goal / joint trajectory / Cartesian twist / joint velocity) that are available.

## Common bugs the engineer debugs quarterly

- **Nav2 lifecycle manager times out.** One server (usually the `map_server`) fails to transition because its parameters are wrong or the map file is missing. `/lifecycle_manager_navigation/is_active` returns `false`; check the server logs.
- **Robot spins in place forever.** `RotationShimController` thinks the heading error is outside tolerance; the local costmap is seeing a ghost obstacle; or the controller's `max_vel_x` is zero. Visualise the costmap in RViz.
- **Global plan goes through a wall.** The static-map layer did not load, or the static-map `lethal_cost_threshold` is too high. Toggle layer visibility in RViz.
- **MoveIt 2 "goal in collision" at start.** The current joint state disagrees with the attached-object pose, or the octomap has a stale point near the end-effector. `/clear_octomap` service + re-plan.
- **MoveIt 2 "failed to plan a path"** with all defaults. The URDF has a self-collision pair that is not in the ACM; the Setup Assistant missed it because the joint limits allow a self-intersection. Add the pair to `allowed_self_collisions`.
- **MoveIt Servo stops at a singularity.** The Jacobian condition number crossed the threshold and Servo scaled the output to zero. Reduce the twist, approach from a different configuration, or lower the threshold.
- **Trajectory execution fails with "path_tolerance_violation".** The planned trajectory is too fast for the `joint_trajectory_controller` PID gains. Tune the gains (chapter 03) or the trajectory time-parameterisation.

## Summary

- **Nav2** is a behavior-tree-driven lifecycle-managed navigation stack: `bt_navigator` ticks a user-editable tree over servers (`planner_server`, `controller_server`, `smoother_server`, `recoveries_server`) that each host a pluggable algorithm against a layered `costmap_2d`.
- **MoveIt 2** is a motion-planning front-end for manipulators: `move_group` owns the planning scene, dispatches to a planner plugin (OMPL / Pilz / CHOMP / STOMP / TrajOpt), runs trajectory processing, and executes through `ros2_control` via `FollowJointTrajectory`.
- **MoveIt Servo** replaces plan-execute with a 125+ Hz Jacobian pseudo-inverse Cartesian-velocity path for teleoperation, visual-servoing, and learned residual policies.
- **Learned policies integrate at three altitudes** — goal producer, plan producer, or velocity producer — and Nav2 / MoveIt 2 cover the lower-altitude engineering so the policy can stay focused on the perception → action map.
- The costmap-layer stack, the planner plugin choice, and the BT XML are the three knobs the engineer actually turns on Nav2; the planning-scene build, the planner pipeline choice, and the controller-manager YAML are the three on MoveIt 2.

Chapter 05 picks up **URDF / SDF / USD robot descriptions and digital-twin authoring** — the geometric / dynamic model that every box in the diagrams above assumes exists.
