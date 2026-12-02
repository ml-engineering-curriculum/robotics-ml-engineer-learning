# exercise-02: MoveIt 2 and Nav2 Integration Drill

**Estimated effort:** 3 hours

## Objective

Stand up a **MoveIt 2 manipulation** stack and a **Nav2 navigation** stack on a shared differential-drive mobile manipulator, driven by a single lifecycle-managed bringup. The exercise forces you to configure both stacks against the same URDF + `ros2_control` controllers from chapter 03, to integrate them (a mobile-manipulation "move to pose then pick" is the canonical shape), and to edit the Nav2 behavior tree and the MoveIt 2 planning pipeline to match a target workcell. After this exercise you can open a vendor's MoveIt 2 config package and a vendor's Nav2 config package without a reference tab open.

## Prerequisites

- Chapters 03 and 04.
- `apt install ros-jazzy-moveit ros-jazzy-navigation2 ros-jazzy-nav2-bringup ros-jazzy-ros-gz` (or the Humble equivalents).
- A reasonable workstation (no GPU needed — Gazebo + CPU suffices).
- Exercise 01 completed (you will reuse the custom-interfaces and lifecycle-management patterns).

## Problem statement

Use a public mobile-manipulator — e.g. the Franka Research 3 on a differential-drive mobile base of your choice (**MIR 250**, **Fetch**, or a composed `turtlebot4_description` + `franka_description`) — or compose your own from two public URDFs. A composed robot in a single URDF + SRDF is acceptable as long as kinematics validates.

You will:

1. Bring the robot up in Gazebo Sim with `gz_ros2_control` driving both the arm (`joint_trajectory_controller` on `effort` interface) and the base (`diff_drive_controller`).
2. Configure MoveIt 2 against the arm and a Nav2 stack against the base.
3. Author a small **mission script** (a Python node) that:
   - Receives a `PickAt(pose)` request.
   - Navigates to a pre-grasp standoff using Nav2's `NavigateToPose`.
   - Plans and executes an arm motion to the grasp pose using MoveIt 2's `MoveGroup` action.
   - Closes the gripper (if available on your robot), lifts, returns home.
4. Tune both stacks so the pick succeeds from at least three randomised start poses in a simple Gazebo workcell (one table, one object).

### Part A — Bringup

1. Author `mobile_manipulator_bringup` with one launch file that starts:
   - `robot_state_publisher` on your composed URDF.
   - `gz sim` with a `workcell.sdf` world (tabletop + a cylindrical object + lighting).
   - `ros_gz_bridge` + `ros_gz_sim create` to spawn the robot.
   - `controller_manager` with `joint_state_broadcaster`, `joint_trajectory_controller`, `diff_drive_controller`.
   - `robot_localization` (EKF) fusing `/odom` from `diff_drive_controller` and the Gazebo-published `/imu`.
   - `slam_toolbox` or `nav2_amcl` + a prebuilt map of the workcell.
   - `nav2_bringup`.
   - `move_group` with your MoveIt 2 config package.

### Part B — Nav2 configuration

2. Fill in `nav2_params.yaml`:
   - Global planner: `nav2_navfn_planner::NavfnPlanner` (justify in a comment why this is right for a diff-drive on a grid).
   - Local planner: `nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController` (or MPPI if your workstation can afford it).
   - Costmap layers — `static_layer`, `voxel_layer` (from a Gazebo LaserScan), `inflation_layer`. Document each parameter that differs from the stock Nav2 values.
3. Edit the behavior tree XML to add a `Spin(1.57)` recovery before the default `BackUp` recovery; justify in a comment.

### Part C — MoveIt 2 configuration

4. Use the MoveIt Setup Assistant to generate a `*_moveit_config` package from your composed URDF + SRDF.
5. Pick two planning pipelines in `moveit_controllers.yaml`:
   - `ompl` as the default.
   - `pilz_industrial_motion_planner` as the alternate.
6. Wire the controller interface:
   ```yaml
   moveit_simple_controller_manager:
     controller_names: [arm_controller, gripper_controller]
     arm_controller:
       type: FollowJointTrajectory
       action_ns: follow_joint_trajectory
       default: true
       joints: [<the arm joints>]
     gripper_controller:
       type: GripperCommand
       action_ns: gripper_cmd
       default: true
       joints: [<gripper joints>]
   ```
7. Verify RViz Motion Planning plugin can plan + execute an arm motion from `ready` to `pre_grasp`; verify that `pilz_industrial_motion_planner` with a `LIN` motion type plans a straight-line Cartesian motion.

### Part D — Mission script

8. Author `pick_mission` (rclpy):
   - Action client for `/navigate_to_pose` (Nav2).
   - Action client for `/move_action` (MoveIt 2 MoveGroup).
   - Action client for `/gripper_controller/gripper_cmd`.
   - On goal (your own custom `PickAt` action, sibling of the one from exercise 01):
     1. Send `NavigateToPose(pre_grasp_standoff)` to Nav2 and await success.
     2. Send a `MoveGroup` request with target pose = grasp pose (± a 2 cm standoff).
     3. Open the gripper.
     4. Linear approach using Pilz `LIN` planning pipeline.
     5. Close the gripper.
     6. Lift via Servo (optional) or a second plan.
     7. Return to `ready`.
   - Cancellation support: any outer cancel pulls back through all three sub-action clients.

### Part E — Verification

9. Three scenarios in Gazebo:
   - **Scenario A — Nominal.** Object on known table position; mission completes end-to-end in < 30 s.
   - **Scenario B — Navigation obstacle.** A moving box blocks the planned path; Nav2 recoveries engage and either reroute or abort cleanly.
   - **Scenario C — Grasp failure.** Object displaced 3 cm from the given pose; the mission must detect the failure (gripper position not reaching commanded close) and abort with a diagnostic message.

## Requirements

- The three stacks (Gazebo, Nav2, MoveIt 2) bring up with one `ros2 launch` command.
- `nav2_lifecycle_manager` and MoveIt 2's own lifecycle management successfully activate all nodes in order on a cold start.
- The mission action succeeds in Scenario A from at least three randomised start poses in a 10-run batch.
- Scenario B produces a behavior-tree trace showing the recovery subtree ticking.
- Scenario C aborts with a non-empty error message in the action result; the robot is left in a safe state (arm at `ready`, gripper open, base stationary).
- The MoveIt 2 ACM (in the generated SRDF) is reviewed and diffed against the Setup Assistant default; any manual overrides are documented.
- No ROS 2 warnings about QoS mismatch, missing TF transforms, or lifecycle timeouts on a nominal boot.

## Starter guidance

- Clone `nav2_bringup/launch/tb3_simulation_launch.py` and `moveit2_tutorials/panda_moveit_config` as reference launch files; do not try to compose from scratch.
- `ros2 topic list | sort` after bringup is your best diagnostic — missing `/map`, `/scan`, `/odom`, or `/joint_states` will each point at a specific misconfiguration.
- For the composed URDF: keep one top-level xacro that `<xacro:include>`'s the base and the arm; write a thin adapter joint between them. Do **not** manually edit the vendor URDFs.
- The `moveit_controllers.yaml` is the most common place to spend 30 minutes on a misdiagnosed action-namespace mismatch. `ros2 action list | grep follow_joint_trajectory` is the first check.
- For Nav2 costmap tuning, start with `inflation_radius = robot_radius + 0.15`; shrink only if it refuses to find a path.
- Pilz `LIN` planning will fail if the goal is unreachable in a straight line (collides with the table). Hand it a pose that is reachable; chapter 04's note on Pilz applies.

## Acceptance criteria

- [ ] `ros2 launch mobile_manipulator_bringup bringup.launch.py` brings the full stack to `active` without manual intervention.
- [ ] All three Gazebo scenarios documented and runnable from a `scripts/run_scenario_<x>.sh` script each.
- [ ] Scenario A succeeds in ≥ 8 / 10 randomised starts in the 10-run batch.
- [ ] Scenario B's behavior-tree groot log shows the recovery subtree engaging.
- [ ] Scenario C aborts and leaves the robot in a documented safe state.
- [ ] `nav2_params.yaml` and `ompl_planning.yaml` each carry inline comments justifying every non-default setting.
- [ ] MoveIt 2 and Nav2 both use the same `use_sim_time` — threaded from the launch file; `ros2 param get /move_group use_sim_time` and `ros2 param get /bt_navigator use_sim_time` both return `true` during sim runs.
- [ ] `colcon test` passes for a small suite that mocks Nav2 / MoveIt 2 action servers and verifies the mission script's cancellation and error handling.

## Stretch goals

- **MoveIt Servo for the final approach.** Replace the Pilz linear-approach plan with a 125 Hz MoveIt Servo `TwistStamped` command driving the end-effector toward the grasp. Report the latency improvement and the engineering changes you had to make.
- **Nav2 MPPI.** Swap `RegulatedPurePursuitController` for `MPPIController`; re-tune for your base; compare the three-scenario success rate on a 10-run batch.
- **Behavior-tree editor.** Author the BT visually in `Groot2` and verify the exported XML round-trips cleanly through Nav2.
- **Multi-arm.** Extend to a dual-arm variant (two Franka arms on one base) and confirm MoveIt 2 handles the two planning groups + planning-scene attached-object machinery for a bimanual hand-off.
- **Replay in Isaac Sim.** Export the robot URDF to USD (chapter 05) and run the same mission against Isaac Sim with the ROS 2 bridge. Document the cost-map / sensor-driver differences you hit.
