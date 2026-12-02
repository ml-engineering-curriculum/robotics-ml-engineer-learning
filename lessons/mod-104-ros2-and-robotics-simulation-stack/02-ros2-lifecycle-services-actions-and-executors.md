# Lifecycle Nodes, Services, Actions, Parameters, and Launch Choreography

## Motivation

Chapter 01 gave you the raw ROS 2 graph — nodes, topics, QoS. That graph is enough for a demo. It is not enough for a robot that has to come up in a predictable order, be reconfigured without a full restart, expose a cancelable `NavigateToPose`, let an operator tune controller gains at runtime, and clean up its sensors on `SIGTERM` without leaving the LiDAR driver's socket half-open. Lifecycle nodes, services, actions, and parameters are the pieces that turn the graph from a set of free-running threads into a *managed system*. This chapter is about those pieces and about the **launch files** that compose them into a deterministic bringup.

## Learning objectives

- Describe the **managed-node state machine** (unconfigured, inactive, active, finalised; configure, activate, deactivate, cleanup, shutdown transitions) and know when a node *must* be a lifecycle node.
- Write a lifecycle node in rclcpp (`rclcpp_lifecycle::LifecycleNode`) and in rclpy; publish to a `rclcpp_lifecycle::LifecyclePublisher` that silently drops in the inactive state.
- Choose between **services** and **actions** for an operation, and implement both server and client with cancellation and feedback.
- Declare, read, and respond to **parameters**; wire a `OnSetParametersCallback` for validation and dynamic reconfiguration.
- Compose a **launch file** that brings a lifecycle-managed stack up in order, using `lifecycle_manager` / `nav2_lifecycle_manager` / `moveit_ros_control_interface` patterns.

## Reading pointers

- Open Robotics. [*Managed nodes (lifecycle)*](https://design.ros2.org/articles/node_lifecycle.html) design article.
- Open Robotics. [*Launch system*](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html) and [*About Parameters*](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Parameters.html).
- Open Robotics. [*Understanding ROS 2 actions*](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html).
- Nav2 project. [`nav2_lifecycle_manager`](https://github.com/ros-navigation/navigation2) — the reference lifecycle-manager implementation that chapter 04's Nav2 bringup uses.

## The managed-node state machine

A **lifecycle node** (OMG term: *managed node*) is a ROS 2 node whose major transitions are externally driven and observable. The canonical use is a sensor driver, a controller, or any node that owns a limited hardware resource and must guarantee an ordered configure / activate / deactivate / cleanup sequence.

The state machine has four **primary states** and three **transition states**:

```
    unconfigured
        |   configure           cleanup
        v                         ^
      inactive <--- deactivate --- active
        |                           ^
        | activate ------------------+
        |
        v shutdown
      finalised
```

- **unconfigured.** The node exists but has not read parameters, allocated buffers, or opened devices. `on_configure()` runs on the transition out.
- **inactive.** Fully configured, ready to run, but publishers are silenced and timers are not firing. `on_activate()` fires on the transition to active; `on_cleanup()` fires on the transition back to unconfigured.
- **active.** Doing work. Publishers publish, timers fire, subscribers process messages. `on_deactivate()` fires on the transition back to inactive.
- **finalised.** Terminal. The node is about to be destroyed. `on_shutdown()` fires on the way in.

Each transition callback returns one of `SUCCESS`, `FAILURE`, or `ERROR`. `FAILURE` returns the node to the previous state; `ERROR` kicks it into an error-handling branch (`on_error`) and typically finalises.

A minimal rclcpp lifecycle sensor driver:

```cpp
#include <rclcpp_lifecycle/lifecycle_node.hpp>
#include <sensor_msgs/msg/image.hpp>

using CallbackReturn =
    rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn;

class CameraDriver : public rclcpp_lifecycle::LifecycleNode {
 public:
  CameraDriver() : LifecycleNode("camera_driver") {
    declare_parameter<std::string>("device", "/dev/video0");
    declare_parameter<int>("fps", 30);
  }

  CallbackReturn on_configure(const rclcpp_lifecycle::State&) override {
    device_ = get_parameter("device").as_string();
    fps_    = get_parameter("fps").as_int();
    if (!open_device(device_)) return CallbackReturn::FAILURE;
    pub_ = create_publisher<sensor_msgs::msg::Image>("image_raw",
                                                     rclcpp::SensorDataQoS());
    timer_ = create_wall_timer(std::chrono::milliseconds(1000 / fps_),
                               [this] { if (is_active_) capture_and_publish(); });
    return CallbackReturn::SUCCESS;
  }
  CallbackReturn on_activate(const rclcpp_lifecycle::State&) override {
    pub_->on_activate();
    is_active_ = true;
    return CallbackReturn::SUCCESS;
  }
  CallbackReturn on_deactivate(const rclcpp_lifecycle::State&) override {
    is_active_ = false;
    pub_->on_deactivate();
    return CallbackReturn::SUCCESS;
  }
  CallbackReturn on_cleanup(const rclcpp_lifecycle::State&) override {
    timer_.reset();
    pub_.reset();
    close_device();
    return CallbackReturn::SUCCESS;
  }
  CallbackReturn on_shutdown(const rclcpp_lifecycle::State&) override {
    close_device();
    return CallbackReturn::SUCCESS;
  }

 private:
  std::string device_;
  int fps_ = 30;
  bool is_active_ = false;
  rclcpp_lifecycle::LifecyclePublisher<sensor_msgs::msg::Image>::SharedPtr pub_;
  rclcpp::TimerBase::SharedPtr timer_;
  // open_device / close_device / capture_and_publish omitted
};
```

Two features to internalise:

- `rclcpp_lifecycle::LifecyclePublisher` is *silent* in the inactive state — the publisher object exists, but `publish()` is a no-op. That is the lifecycle contract: an inactive node must not emit side effects.
- The state machine itself is a **service** exposed by the node (`/camera_driver/change_state`). An external **lifecycle manager** drives the transitions; for Nav2 that is `nav2_lifecycle_manager`, for MoveIt 2 that is an application-specific launcher, and `ros2 lifecycle set /camera_driver configure` is the human-facing CLI.

### When a node must be a lifecycle node

- Owns a hardware resource whose open / close is expensive or exclusive (camera, LiDAR, serial port, CAN bus).
- Participates in a deterministic bringup — a planner that must be configured before the controller is activated, a controller that must be activated after calibration completes.
- Must support a mid-mission reconfiguration — e.g. swapping cost-map layers without a full restart.

A compute-only transform (a tf publisher, a diagnostics aggregator) does not need to be a lifecycle node.

## Services — request / reply

Services are **synchronous request / reply**. Use them for *queries* (`GetMap`, `GetState`), *parameter-like operations* (`LoadController`, `SpawnEntity` in Gazebo), and *short commands* where you want a definitive success / failure response and do not need progress feedback.

```cpp
#include <example_interfaces/srv/add_two_ints.hpp>
using AddTwoInts = example_interfaces::srv::AddTwoInts;

auto node = rclcpp::Node::make_shared("adder");
auto srv = node->create_service<AddTwoInts>(
    "add_two_ints",
    [](const AddTwoInts::Request::SharedPtr req,
       AddTwoInts::Response::SharedPtr    res) {
      res->sum = req->a + req->b;
    });
rclcpp::spin(node);
```

Client side — the common foot-gun is that calling a service from *inside* another callback on the same single-threaded executor deadlocks (the client cannot spin to receive its response). The fix is a **reentrant callback group** (chapter 01) or a separate executor thread, not `wait_for_service` + `send_request().get()` in the main thread.

```python
# rclpy — awaitable style, works cleanly inside an async callback
future = self.cli.call_async(req)
await future
response = future.result()
```

## Actions — goal / feedback / result

Actions are the ROS 2 abstraction for *long-running, cancelable operations with progress*. Under the hood an action is a service (to send the goal and poll the result) + two topics (for feedback and status) stitched together; you do not implement that stitching yourself — `rclcpp_action` and `rclpy.action` do.

Three canonical actions in this track:

- `nav2_msgs/action/NavigateToPose` — goal: a pose; feedback: current pose and distance remaining; result: success / aborted / canceled.
- `moveit_msgs/action/MoveGroup` — goal: a motion plan request; feedback: progress; result: planned + executed trajectory.
- `control_msgs/action/FollowJointTrajectory` — goal: a joint trajectory; feedback: current error; result: success / path tolerance violation / goal tolerance violation. `ros2_control`'s `JointTrajectoryController` serves this.

A minimal action server in rclpy:

```python
from rclpy.action import ActionServer
from nav2_msgs.action import NavigateToPose

class Navigator(Node):
    def __init__(self):
        super().__init__("navigator")
        self._server = ActionServer(
            self, NavigateToPose, "navigate_to_pose",
            execute_callback=self._execute,
            goal_callback=self._goal_cb,
            cancel_callback=self._cancel_cb,
        )

    def _goal_cb(self, _goal):
        return GoalResponse.ACCEPT

    def _cancel_cb(self, _handle):
        return CancelResponse.ACCEPT

    async def _execute(self, handle):
        goal = handle.request
        while not self._reached(goal.pose):
            if handle.is_cancel_requested:
                handle.canceled()
                return NavigateToPose.Result()
            feedback = NavigateToPose.Feedback()
            feedback.distance_remaining = self._distance(goal.pose)
            handle.publish_feedback(feedback)
            await asyncio.sleep(0.1)
        handle.succeed()
        return NavigateToPose.Result()
```

The design rules you internalise:

1. **Honour cancellation promptly.** The operator pressing the stop button on the teach pendant should unwind the action in milliseconds.
2. **Feedback is advisory**, not load-bearing. Clients that *need* the progress stream use a separate topic.
3. **Result is terminal.** Succeed, abort, or canceled — one of three. No fourth state.
4. **A cancelled goal must clean up.** Drop the current trajectory, stop the base, release the hardware interface.

## Parameters — declare, validate, react

ROS 2 parameters are strongly-typed, per-node key / value pairs. Four patterns to internalise:

1. **Declaration.** Every parameter must be declared before it is read. The declaration carries the default, the type, and (optionally) a descriptor with range / step / read-only flags.

   ```cpp
   rcl_interfaces::msg::ParameterDescriptor d;
   d.description = "Camera frame rate (Hz)";
   rcl_interfaces::msg::IntegerRange r; r.from_value = 1; r.to_value = 60; r.step = 1;
   d.integer_range = {r};
   declare_parameter<int>("fps", 30, d);
   ```

2. **Loading.** Launch files load YAML files of parameters per node via the `parameters=[{"fps": 30}]` or `parameters=["my_params.yaml"]` shorthand. YAML files use the canonical `node_name: ros__parameters: ...` structure:

   ```yaml
   camera_driver:
     ros__parameters:
       device: /dev/video2
       fps: 60
   ```

3. **Change callbacks.** Register a callback that validates every proposed change and can reject it:

   ```cpp
   auto cb = [this](const std::vector<rclcpp::Parameter>& params) {
     rcl_interfaces::msg::SetParametersResult r; r.successful = true;
     for (const auto& p : params) {
       if (p.get_name() == "fps" && (p.as_int() < 1 || p.as_int() > 60)) {
         r.successful = false; r.reason = "fps out of range";
       }
     }
     return r;
   };
   add_on_set_parameters_callback(cb);
   ```

4. **Dynamic reconfiguration.** Use the `ros2 param set <node> <name> <value>` CLI or `rclcpp::AsyncParametersClient` from a GUI to change parameters at runtime; the on-set callback decides whether to accept.

Two guardrails to use on day one:

- **Declare every parameter, every time.** Running with `allow_undeclared_parameters: true` is a foot-gun that hides typos.
- **Validate ranges in the on-set callback**, not in `on_configure`. The former catches every future change; the latter only catches the initial read.

## Launch files — composing a lifecycle-aware bringup

ROS 2 launch files are **Python programs** (also XML / YAML for simple cases) that emit a declarative description of processes, nodes, parameters, remappings, and event handlers. The pattern below is the structure the engineer reuses on every project.

```python
# robot_bringup/launch/robot.launch.py
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, EmitEvent, RegisterEventHandler
from launch.event_handlers import OnProcessStart
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node, LifecycleNode
from launch_ros.events.lifecycle import ChangeState
from lifecycle_msgs.msg import Transition

def generate_launch_description():
    use_sim_time = LaunchConfiguration("use_sim_time")

    camera = LifecycleNode(
        package="my_drivers", executable="camera_driver",
        namespace="", name="camera_driver",
        parameters=[{"device": "/dev/video0", "fps": 30,
                     "use_sim_time": use_sim_time}],
    )

    configure = EmitEvent(event=ChangeState(
        lifecycle_node_matcher=lambda n: n.name == "camera_driver",
        transition_id=Transition.TRANSITION_CONFIGURE))

    activate = EmitEvent(event=ChangeState(
        lifecycle_node_matcher=lambda n: n.name == "camera_driver",
        transition_id=Transition.TRANSITION_ACTIVATE))

    return LaunchDescription([
        DeclareLaunchArgument("use_sim_time", default_value="false"),
        camera,
        RegisterEventHandler(OnProcessStart(target_action=camera,
                                            on_start=[configure, activate])),
    ])
```

In production you will typically delegate transitions to a **lifecycle manager** (Nav2's `nav2_lifecycle_manager`, a custom `std_srvs/srv/Trigger` on your bringup node) that owns the correct ordering across many lifecycle nodes. The manager also exposes a `reset` service so operators can re-bootstrap the stack without `kill -9`.

### Composable-node containers in launch

For the composition pattern of chapter 01 you use `ComposableNodeContainer` + `ComposableNode`:

```python
from launch_ros.actions import ComposableNodeContainer
from launch_ros.descriptions import ComposableNode

container = ComposableNodeContainer(
    name="perception_container",
    namespace="",
    package="rclcpp_components",
    executable="component_container_mt",   # _mt = multi-threaded
    composable_node_descriptions=[
        ComposableNode(
            package="image_pipeline",
            plugin="image_proc::RectifyNode",
            name="rectify",
            extra_arguments=[{"use_intra_process_comms": True}],
        ),
        ComposableNode(
            package="my_depth",
            plugin="my_depth::DisparityNode",
            name="disparity",
            extra_arguments=[{"use_intra_process_comms": True}],
        ),
    ],
)
```

This is the shape Nav2 uses for its costmap + planner + controller trio and that chapter 07 extends to the Isaac ROS NITROS GPU-shared-memory containers.

## Interfaces — `.msg`, `.srv`, `.action` definitions

You will inevitably author custom interfaces. The canonical layout:

```
my_interfaces/
├── CMakeLists.txt
├── package.xml
├── msg/
│   └── PerceptionState.msg
├── srv/
│   └── Grasp.srv
└── action/
    └── Pick.action
```

`CMakeLists.txt` wires the generator:

```cmake
find_package(rosidl_default_generators REQUIRED)
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/PerceptionState.msg"
  "srv/Grasp.srv"
  "action/Pick.action"
  DEPENDENCIES geometry_msgs std_msgs)
```

Two engineering rules:

- **Reuse before inventing.** `sensor_msgs`, `geometry_msgs`, `nav_msgs`, `trajectory_msgs`, `control_msgs`, `vision_msgs`, `shape_msgs`, `moveit_msgs` cover 90 % of the field.
- **Timestamp and frame_id everywhere.** Any message that represents something spatial should carry a `std_msgs/Header` so TF and time-synchronised fusion (mod-103 ch. 05) work.

## Common bugs the engineer debugs quarterly

- **Lifecycle manager races.** Activating a node before its dependency has finished configuring. Fix: use the manager's dependency ordering, or sequence via `OnStateTransition` event handlers.
- **Services called from a mutually-exclusive callback group.** Deadlocks as in chapter 01. Move the client into a reentrant group.
- **Action results lost because the server shut down between succeed() and client read.** Fix: `TRANSIENT_LOCAL` goal-result QoS (the default in Jazzy) and a short retry on the client.
- **Un-declared parameter.** Silent defaulting to `PARAMETER_NOT_SET` for an unset key. Declare every parameter.
- **`use_sim_time` partial adoption.** Half the launch tree uses sim time, half uses system time; TF timestamps disagree. Thread `use_sim_time` through *every* `Node` and `LifecycleNode` in the launch description.
- **Interface package circular dependency.** Two packages each depend on the other's custom messages. Hoist the shared types to a third `*_msgs` package.

## Summary

- **Lifecycle nodes** turn free-running processes into a managed state machine with explicit configure / activate / deactivate / cleanup transitions and silent-when-inactive publishers. Use them for anything that owns hardware or participates in a deterministic bringup.
- **Services** are synchronous request / reply; **actions** are goal / feedback / result over a cancelable long-running operation. Nav2 / MoveIt 2 / `ros2_control` expose their primary operations as actions.
- **Parameters** are declared, loaded from YAML, and validated through on-set callbacks. Declare every parameter; validate every range.
- **Launch files** are Python programs that emit a declarative description; `ComposableNodeContainer` + intra-process comms is the performance pattern, `lifecycle_manager` is the bringup pattern.
- **Custom interfaces** follow the `*_msgs` convention, reuse upstream types where possible, and always carry `Header`.

Chapter 03 picks up `ros2_control` — the controller framework that consumes the lifecycle / action / parameter machinery of this chapter and wraps the controllers of mod-102 for real robots.
