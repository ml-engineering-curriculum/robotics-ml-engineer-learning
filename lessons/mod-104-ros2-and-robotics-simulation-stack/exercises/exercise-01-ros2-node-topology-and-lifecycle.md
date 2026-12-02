# exercise-01: ROS 2 Node Topology and Lifecycle

**Estimated effort:** 2 hours

## Objective

Build a small ROS 2 stack — three nodes, one topic chain, one action, one service, and a lifecycle-managed sensor driver — that drills every pattern from chapters 01 and 02. After this exercise you should be able to open an unfamiliar Nav2 or MoveIt 2 launch file and read it without a reference tab open: what the lifecycle manager is for, why one publisher is `TRANSIENT_LOCAL` and another is `BEST_EFFORT`, why some callbacks sit in a reentrant group, and how the action / service / topic triad composes on the wire.

## Prerequisites

- Chapters 01 and 02.
- Ubuntu 22.04 or 24.04 with **ROS 2 Jazzy** (or Humble) installed via `apt`. The exercise works on either distribution; the solution package uses Jazzy.
- `colcon` for building, `rclcpp` and `rclpy` client libraries, `ros2_control` is *not* required for this exercise (we return to it in exercise 02).
- No GPU needed.

## Problem statement

You are standing up the smallest realistic bringup for a mobile-base platform. It has:

- A **camera driver** that owns an exclusive hardware resource (`/dev/video0` or a mocked file-backed source) and must be lifecycle-managed.
- A **perception node** that subscribes to the camera, detects an "obstacle" (any blob brighter than a threshold — do not implement a real detector), and publishes a `std_msgs/Bool` on `/obstacle_detected`.
- A **safety supervisor** that:
  - Subscribes to `/obstacle_detected` and to `/odom`.
  - Publishes `/cmd_vel` with a watchdog: if no `/obstacle_detected` arrives within 200 ms the supervisor commands a zero twist (fail-safe).
  - Exposes a **service** `/safety/set_max_speed(std_srvs::srv::SetBool …)` — define your own `.srv` type for a scalar float max speed with a validator.
  - Exposes an **action** `/safety/estop(std_srvs::action::Trigger …)` — again define your own `.action` whose feedback reports elapsed time since e-stop and whose result returns when the base has stopped (zero-velocity acknowledgement within 500 ms).

Build these three nodes and the custom interfaces, compose them in one launch file with a lifecycle manager, and verify with the ROS 2 CLI that the whole graph behaves as expected.

## Requirements

### Part A — Package layout and custom interfaces

1. Create a colcon workspace with three packages:
   - `safety_interfaces` — `.srv` and `.action` definitions. Follow the chapter-02 custom-interfaces pattern.
   - `camera_lifecycle_driver` (C++, rclcpp + rclcpp_lifecycle).
   - `safety_stack` (your choice of C++ or Python; the perception and safety supervisor nodes live here).
2. Declare the service `SetMaxSpeed.srv` (request: `float64 max_speed`, response: `bool success`, `string reason`). Declare the action `EStop.action` (goal empty, feedback `float64 elapsed_ms`, result `bool stopped`).

### Part B — Lifecycle-managed camera driver

3. Author `CameraDriver` as a `rclcpp_lifecycle::LifecycleNode`:
   - `on_configure`: declare parameters (`device: string`, `fps: int [1–60]`, `topic: string`). Open the device. Create a `LifecyclePublisher<sensor_msgs::msg::Image>` on `image_raw` with `rclcpp::SensorDataQoS()` (`BEST_EFFORT`, `VOLATILE`, `KEEP_LAST(5)`).
   - `on_activate` / `on_deactivate`: toggle the internal `is_active_` flag; the lifecycle publisher starts/stops emitting automatically.
   - `on_cleanup` / `on_shutdown`: release the publisher, close the device.
   - On every timer tick (period = `1/fps`), if active, publish a synthetic image (e.g. a gradient with a timestamp-driven moving rectangle) so downstream nodes have something to react to.
   - Add a parameter-change callback that rejects `fps` outside `[1, 60]`.

### Part C — Perception node

4. Subscribe to `image_raw` with `rclcpp::SensorDataQoS()` (the matching QoS). Each frame, detect "any pixel brighter than 240" in the top half of the image and publish `std_msgs/Bool` on `/obstacle_detected` with `KEEP_LAST(1)` `RELIABLE` QoS.

### Part D — Safety supervisor

5. Subscribe to `/obstacle_detected` and to `/odom` (publish a mock `/odom` from a separate node, or a timer in the supervisor itself; implementation is up to you).
6. Publish `/cmd_vel` with `KEEP_LAST(1)` `RELIABLE` QoS.
7. Implement a 200 ms watchdog: if `/obstacle_detected` is stale, publish zero twist.
8. Implement the `/safety/set_max_speed` service with the parameter validator rejecting negative or > 2.0 m/s requests.
9. Implement the `/safety/estop` action: on goal accept, command zero twist and publish feedback every 50 ms; succeed once `/odom` reports |linear.x| < 0.01 for three consecutive messages; abort after 2 s timeout.
10. Use **callback groups**: a reentrant group for the action execute callback (so it does not block the subscribers), a mutually-exclusive group for everything else. Run under a `MultiThreadedExecutor`.

### Part E — Launch choreography

11. Write one Python launch file that:
    - Starts the camera driver, perception, and safety nodes.
    - Emits lifecycle `configure` → `activate` events on the camera driver after it starts (using `OnProcessStart` + `EmitEvent(ChangeState(...))`).
    - Thread `use_sim_time` through every node as a `LaunchConfiguration`.
    - Set `ROS_DOMAIN_ID` through a `SetEnvironmentVariable` action.

### Part F — Verification

12. Scripted checks (bash or `launch_testing`):
    - `ros2 topic hz /image_raw` reports the expected rate ± 10 %.
    - `ros2 topic info /image_raw --verbose` shows `BEST_EFFORT` / `VOLATILE` on both publisher and subscriber.
    - `ros2 topic info /cmd_vel --verbose` shows `RELIABLE` / `VOLATILE` on both.
    - `ros2 lifecycle get /camera_driver` reports `active` after bringup; `ros2 lifecycle set /camera_driver deactivate` silences `/image_raw` within one period.
    - `ros2 service call /safety/set_max_speed ...` with `max_speed: -1.0` returns `success: false` and a `reason` string.
    - `ros2 action send_goal /safety/estop ...` succeeds within 2 s on a quiescent base; aborts if `/odom` is kept non-zero.

## Starter guidance

- Clone the `ros2_control_demos` and `rclcpp_lifecycle` repositories for reference lifecycle-node patterns.
- Use `rclcpp::SensorDataQoS()` and `rclcpp::SystemDefaultsQoS()` as starting points and override individual policies. Do **not** write raw `rclcpp::QoS` tuples from scratch — the named profiles encode the right defaults.
- The deadlock foot-gun: the action's `execute_callback` is likely to want to call `set_parameter` on itself. Put that call in the reentrant group, or use an async parameters client.
- For `use_sim_time`: thread it through every `Node(...)` or `LifecycleNode(...)` as a parameter; do **not** rely on a global environment variable.
- Validate custom interfaces first (`colcon build --packages-select safety_interfaces`, then `ros2 interface show safety_interfaces/srv/SetMaxSpeed`). A typo in a `.srv` only shows up when a dependent package fails to build.
- `ros2 doctor` on a clean shell is the first thing to run when discovery misbehaves.

## Acceptance criteria

- [ ] Workspace builds cleanly with `colcon build --symlink-install`; `colcon test` passes; no warnings.
- [ ] Custom `SetMaxSpeed.srv` and `EStop.action` resolve via `ros2 interface show`.
- [ ] `CameraDriver` is a lifecycle node; transitions `unconfigured → inactive → active` succeed; `active → inactive` silences `/image_raw` observably via `ros2 topic hz`.
- [ ] Parameter validator rejects `fps < 1 or > 60`.
- [ ] Perception and safety nodes compose with the correct QoS on both ends; `ros2 topic info --verbose` confirms matching profiles.
- [ ] Watchdog: cutting the perception node mid-run causes `/cmd_vel` to go to zero within 200 ms.
- [ ] Action lifecycle is honoured: cancellation stops publishing feedback within 100 ms.
- [ ] Multi-threaded executor: the action execute callback and the odom subscription demonstrably run on different threads (log `std::this_thread::get_id()`).
- [ ] Launch file runs the full bringup with `ros2 launch safety_stack bringup.launch.py` and the lifecycle manager drives the camera driver to `active` automatically.
- [ ] A short `README.md` in the workspace documents how to run and verify each check in Part F.

## Stretch goals

- **Discovery Server.** Re-configure the stack to use Fast DDS Discovery Server with the server on `127.0.0.1:11811`. Verify with two shells using different RMWs (`rmw_fastrtps_cpp`, `rmw_cyclonedds_cpp`) that the Fast DDS clients see each other and that a Cyclone DDS client does not join the server.
- **Composable-node version.** Re-package the three nodes as composable nodes in a single `component_container_mt` with `use_intra_process_comms: true`. Measure the image-handoff latency (publisher timestamp → subscriber receive) in both configurations and report the delta.
- **ros2 bag replay.** Record a 60 s bag of the active stack and replay it. Write a `launch_testing` test that plays the bag and asserts the obstacle count over the run matches a known value.
- **Rust RMW client.** Port the perception node to `rclrs` (the Rust client library) and interoperate with the C++ / Python nodes. Document any QoS or lifecycle gaps you hit.
