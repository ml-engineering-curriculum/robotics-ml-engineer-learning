# `ros2_control` and the Controller Stack

## Motivation

Mod-102 handed you the controllers — joint-level PD / PID, Cartesian impedance, operational-space force / position, whole-body-control QPs — and the dynamic models (`pinocchio`, `KDL`). What mod-102 did *not* tell you is how a controller written against a mathematical model actually reads an encoder and writes a torque on a real robot at 1 kHz. That is the job of **`ros2_control`**: a framework that owns the realtime loop, the hardware-abstraction layer, the controller-lifecycle manager, and the ROS 2 interfaces (actions, services, topics) that the rest of the stack (Nav2, MoveIt 2, your policies) talks to.

`ros2_control` is the piece that lets you develop a controller in simulation against `gz_ros2_control` or `ign_ros2_control`, then re-point the hardware interface at a real UR / Franka / Spot / custom base — and keep the controller binary exactly the same. That portability is the reason it is the de-facto standard for every manipulation and mobile-base stack the robotics-ML engineer touches. This chapter opens it.

## Learning objectives

- Describe the three major components of `ros2_control` — **hardware_interface**, **controller_manager**, **controller** — and the realtime loop that ticks them.
- Author a **URDF `<ros2_control>`** block: declare `command_interfaces` and `state_interfaces` per joint; wire the right **hardware component plugin** (System / Sensor / Actuator) to the robot.
- Spawn and configure the stock controllers — `joint_state_broadcaster`, `joint_trajectory_controller`, `forward_command_controller`, `diff_drive_controller`, `admittance_controller`, `effort_controllers::JointGroupEffortController` — and know when each is right.
- Explain how MoveIt 2 (chapter 04) and Nav2 (chapter 04) consume `ros2_control` action servers (`FollowJointTrajectory`, `cmd_vel`).
- State the realtime boundary — what the controller thread may and may not do (`malloc`, `std::mutex`, logging) — and defer the `PREEMPT_RT` / scheduling details to mod-111.

## Reading pointers

- `ros2_control` project. [*Architecture / Concepts*](https://control.ros.org/jazzy/doc/getting_started/getting_started.html) and the [Controllers list](https://control.ros.org/jazzy/doc/ros2_controllers/doc/controllers_index.html).
- `ros2_control` project. [*Writing a new hardware interface*](https://control.ros.org/jazzy/doc/ros2_control/hardware_interface/doc/writing_new_hardware_component.html).
- Open Source Robotics Foundation. [*ros2_control demos*](https://github.com/ros-controls/ros2_control_demos) — the canonical reference packages.
- PickNik Robotics / MoveIt team. [*MoveIt 2 + `ros2_control` integration*](https://moveit.picknik.ai/main/doc/examples/controller_configuration/controller_configuration_tutorial.html).

## Architecture

```
          +---------------------+              +---------------------+
          |   ROS 2 topic /     |  <-- action/ |     Downstream      |
          |   action clients    |     topic -> |  (MoveIt 2, Nav2,   |
          |                     |              |   policy, teleop)   |
          +----------+----------+              +----------+----------+
                     |                                    ^
                     v                                    |
          +--------------------------------------------------------+
          |                controller_manager                      |
          |  - loads / configures / activates controllers          |
          |  - owns the realtime update loop (update_rate Hz)      |
          +---+---------------------+-----------------------+------+
              |                     |                       |
    (write cmd)|          (read state)|          (read state)|
              v                     ^                       ^
   +----------+---------+  +--------+---------+     +-------+---------+
   | joint_trajectory_  |  | joint_state_     | ... | admittance_     |
   | controller         |  | broadcaster      |     | controller      |
   +----------+---------+  +------------------+     +-----------------+
              |
              |  write command_interfaces / read state_interfaces
              v
          +---------------------+
          |  hardware_interface |  (System / Sensor / Actuator plugin)
          |  - read()  at t_k   |
          |  - write() at t_k   |
          +----------+----------+
                     |
                     v
          +---------------------+
          |      Real robot     | (EtherCAT, CAN, USB, SOEM, ROS-Industrial driver)
          +---------------------+
```

Three concrete pieces:

- **`controller_manager`** — a ROS 2 node that owns a **realtime loop** at `update_rate` Hz (typically 100–1000 Hz). On each tick it calls `read()` on each hardware component, `update()` on each active controller, and `write()` on each hardware component. It exposes services to list / load / configure / activate / deactivate / unload controllers (`/controller_manager/list_controllers`, `.../load_controller`, `.../switch_controller`).
- **`hardware_interface`** — a plugin loaded by `controller_manager` that mediates between the controller abstraction (named `command_interface` and `state_interface` handles) and the actual device driver (EtherCAT / CAN / USB / TCP). It has three flavours: `System` (robot-wide, read + write), `Sensor` (read-only, e.g. IMU, F/T sensor), `Actuator` (single-joint actuator abstraction).
- **Controllers** — plugins of type `controller_interface::ControllerInterface` (and `ChainableControllerInterface` for cascaded controllers). Each `update()` reads from state interfaces, does its math, and writes to command interfaces. The `joint_state_broadcaster` is a read-only controller that publishes `sensor_msgs/JointState` on `/joint_states`.

### The realtime loop

`controller_manager`'s thread is the **realtime** thread. Inside `update()` you must not:

- Call `malloc` / `new` / unbounded STL growth (pre-allocate buffers).
- Lock a `std::mutex` that a non-realtime thread holds (use `realtime_tools::RealtimeBuffer`).
- Log at the `INFO` level per tick (`RCLCPP_INFO_THROTTLE` only).
- Block on I/O, DDS discovery, or TF lookups that can hit the network.

Mod-111 picks up the kernel-level enforcement of this boundary (`PREEMPT_RT`, CPU isolation, `mlockall`). Here it is enough to know the boundary exists and that violating it in an `update()` is the number-one cause of controller jitter.

## Describing the robot — the URDF `<ros2_control>` block

`ros2_control` uses the URDF (chapter 05) as its *configuration* document — not just a geometric description. Alongside the `<link>` and `<joint>` elements you add a `<ros2_control>` block that declares which hardware component to load and what interfaces each joint exposes:

```xml
<ros2_control name="FrankaSystem" type="system">
  <hardware>
    <plugin>franka_hardware/FrankaHardware</plugin>
    <param name="robot_ip">172.16.0.2</param>
  </hardware>

  <joint name="panda_joint1">
    <command_interface name="effort"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
    <state_interface name="effort"/>
  </joint>
  <!-- joint2 … joint7 same pattern -->
</ros2_control>
```

Three choices to internalise:

1. **Which interface flavour.** `type="system"` is the usual choice — one plugin controls the whole robot. `type="sensor"` for read-only devices (an external IMU). `type="actuator"` for independent single-joint drivers that cannot share a bus transaction.
2. **Which command interfaces.** `position`, `velocity`, `effort` are the stock set; any string is legal (e.g. `pwm`, `gpio/front_light`). The controller you load must request interfaces that the hardware offers.
3. **Which state interfaces.** `position` + `velocity` is the minimum for a trajectory controller; add `effort` if you want it logged or used by a cascaded admittance controller.

### Mock hardware for development

For bring-up without a robot or simulator attached, the stock `mock_components/GenericSystem` plugin echoes writes back as reads with configurable latency. Swap it out for the real `franka_hardware` / `ur_robot_driver` / `gz_ros2_control::GazeboSimSystem` when you are ready:

```xml
<hardware>
  <plugin>mock_components/GenericSystem</plugin>
</hardware>
```

## The stock controllers you will use

Pulled from `ros2_controllers` — the reference controllers shipped by the project:

| Controller | Purpose | Consumes | Produces |
| --- | --- | --- | --- |
| `joint_state_broadcaster` | Publish `/joint_states` from `state_interfaces` | `position`, `velocity`, `effort` state | `sensor_msgs/JointState` topic |
| `joint_trajectory_controller` | Follow a timed joint trajectory with feed-forward + PID | `trajectory_msgs/JointTrajectory` goal | `position` or `velocity` or `effort` command interfaces |
| `forward_command_controller` | Pass-through: topic value → command interface | `std_msgs/Float64MultiArray` | Direct `position` / `velocity` / `effort` |
| `effort_controllers::JointGroupEffortController` | Group effort pass-through | `Float64MultiArray` | `effort` |
| `diff_drive_controller` | Convert `cmd_vel` to wheel velocities for a differential-drive base | `geometry_msgs/Twist` on `cmd_vel` | Wheel `velocity` interfaces + publishes `odom` + `tf` |
| `mecanum_drive_controller` | Same, for mecanum bases | `Twist` | Four wheel velocities + odom + tf |
| `ackermann_steering_controller` | Ackermann kinematics | `Twist` | Front-steer + rear-drive |
| `tricycle_controller`, `steering_controllers_library::*` | Tricycle / bicycle variants | `Twist` | Per-geometry commands |
| `admittance_controller` | External force → target pose correction (compliant control) | F/T sensor state interfaces | Position or velocity command |
| `pid_controller` | Single-channel PID around a tracked set-point | Any scalar state | Any scalar command |
| `gripper_controllers::GripperActionController` | Open / close a parallel-jaw gripper | `control_msgs/GripperCommand` action | Command interface |

Two patterns you will use repeatedly:

- **`joint_state_broadcaster` is always loaded.** Without it, nothing sees `/joint_states`, TF stops updating, and MoveIt 2 cannot plan.
- **One active command controller per joint.** `controller_manager` rejects overlapping claims. Switch between `joint_trajectory_controller` and `forward_command_controller` with `/controller_manager/switch_controller`, don't try to activate both.

### A working YAML configuration

```yaml
controller_manager:
  ros__parameters:
    update_rate: 1000  # Hz

    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

    joint_trajectory_controller:
      type: joint_trajectory_controller/JointTrajectoryController

    # Declaring the type is enough; the parameters below configure them.

joint_trajectory_controller:
  ros__parameters:
    joints: [panda_joint1, panda_joint2, panda_joint3, panda_joint4,
             panda_joint5, panda_joint6, panda_joint7]
    command_interfaces: [effort]
    state_interfaces:   [position, velocity, effort]
    state_publish_rate: 100.0
    action_monitor_rate: 20.0
    gains:
      panda_joint1: {p: 600.0, i: 0.0, d: 30.0, ff_velocity_scale: 1.0}
      # one block per joint...
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 0.5
      panda_joint1: {goal: 0.01, trajectory: 0.1}
      # one block per joint...
```

Spawn the controllers at launch:

```python
Node(package="controller_manager", executable="spawner",
     arguments=["joint_state_broadcaster",
                "--controller-manager", "/controller_manager"])
Node(package="controller_manager", executable="spawner",
     arguments=["joint_trajectory_controller",
                "--controller-manager", "/controller_manager"])
```

## How MoveIt 2 and Nav2 consume `ros2_control`

**MoveIt 2** talks to `ros2_control` through the `control_msgs/action/FollowJointTrajectory` action that `joint_trajectory_controller` serves. The MoveIt 2 side of the integration is a trajectory-execution manager that:

1. Reads the current joint state from `/joint_states` (published by `joint_state_broadcaster`).
2. Plans a trajectory in joint space.
3. Sends it as a `FollowJointTrajectory` goal to the right controller's action server, waits for the result.

Chapter 04 opens the MoveIt 2 side. The piece to internalise here is that **MoveIt 2 does not own the realtime loop**; `controller_manager` does. MoveIt 2 publishes a goal and gets back a success / abort — the 1 kHz tracking is `joint_trajectory_controller`'s problem.

**Nav2** talks to a `diff_drive_controller` (or similar) by publishing `geometry_msgs/Twist` on `/cmd_vel`; the controller converts `Twist` to wheel velocities and publishes `nav_msgs/Odometry` on `/odom`. Nav2's AMCL and local controller (DWB / MPPI) consume `/odom` and `/tf`; the controller publishes both.

## Chainable and cascaded controllers

Some applications need a controller whose *input* comes from another controller, not from a topic. `ChainableControllerInterface` exposes `reference_interfaces` that another controller can write to. Example: a `pid_controller` around an `admittance_controller` output; the admittance controller publishes reference positions that the PID tracks, and the PID writes torques to the hardware. The chaining avoids the ROS-topic round-trip between them and keeps everything on the realtime thread.

## Common bugs the engineer debugs quarterly

- **Controller activation fails with "Resource conflict: command interface already claimed."** Two active controllers both request the same joint's `position` interface; deactivate one before activating the other, or use `--switch-active` on the spawner.
- **`joint_states` is silent.** `joint_state_broadcaster` was not loaded, or `use_sim_time` is set on the broadcaster but not on the subscribers. Load the broadcaster first; thread `use_sim_time` consistently.
- **Trajectory rejected with "goal_tolerance violation".** The PID gains are too soft or the trajectory is too aggressive. Log residuals and either loosen the per-joint `goal` constraint or tune the gains.
- **Realtime jitter spikes correlated with logs.** Someone added `RCLCPP_INFO` inside an `update()`. Replace with `RCLCPP_INFO_THROTTLE` at 1 Hz or move the log to a non-realtime diagnostics node.
- **Controller does not transition from `unconfigured` → `inactive`.** The parameter YAML has a typo or the joint names in the controller do not match the URDF's `<ros2_control>` block. Diff the two.
- **`gz_ros2_control` plugin not found in simulation.** Gazebo needs the simulator-specific plugin (`gz_ros2_control::GazeboSimSystem` for Gazebo Harmonic / Ionic / Jetty; `ign_ros2_control` for the legacy Ignition releases). Pin the version.

## Summary

- **`ros2_control`** is the framework that owns the realtime controller loop and the ROS 2 interface to the rest of the stack. Three pieces: `controller_manager` (the tick), `hardware_interface` (the abstraction over devices and simulators), and controllers (plugins that do the math).
- The **URDF `<ros2_control>`** block declares command / state interfaces per joint and the hardware plugin to load; swapping the plugin re-points the same controller stack between `mock_components`, a simulator, and the real robot.
- The stock controllers (`joint_state_broadcaster`, `joint_trajectory_controller`, `diff_drive_controller`, `admittance_controller`, …) cover the common cases; chainable interfaces compose them.
- **MoveIt 2** drives `joint_trajectory_controller` via `FollowJointTrajectory`; **Nav2** drives `diff_drive_controller` via `/cmd_vel` and consumes `/odom`.
- The realtime thread is sacred — no `malloc`, no unbounded locks, no verbose logging. Mod-111 picks up the kernel and scheduling enforcement.

Chapter 04 opens **Nav2 and MoveIt 2** — the application-layer stacks that sit on top of `ros2_control` and drive it through actions.
