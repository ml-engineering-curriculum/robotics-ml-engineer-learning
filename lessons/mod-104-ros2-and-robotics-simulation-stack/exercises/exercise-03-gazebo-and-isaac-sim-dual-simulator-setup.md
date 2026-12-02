# exercise-03: Gazebo and Isaac Sim Dual-Simulator Setup

**Estimated effort:** 3 hours

## Objective

Install, launch, and compare **Gazebo Sim** and **NVIDIA Isaac Sim** side by side, with the same robot URDF / USD driving both, and with ROS 2 topic I/O routed cleanly out of each. The exercise is deliberately lightweight on learning algorithms — it is about the *tool* layer. After this exercise the engineer is no longer afraid of either simulator, can decide which to reach for in each future task, and has a repeatable bringup for each.

## Prerequisites

- Chapter 06.
- Ubuntu 22.04 or 24.04 host with **ROS 2 Jazzy** (or Humble) installed.
- `apt install ros-jazzy-ros-gz` for the Gazebo bridge; Gazebo Harmonic or later installed.
- For the Isaac Sim half: a CUDA-capable NVIDIA GPU (Ampere / Ada / Blackwell), NVIDIA driver matching the Isaac Sim release-notes, and Isaac Sim 4.x installed via the Omniverse Launcher or the pip-based distribution. Isaac Lab 2.x cloned into a conda environment.
- Chapter-05 digital-twin exercise (04) completed is helpful but not required; a public URDF is sufficient for this exercise.

## Problem statement

Use a public URDF — the Turtlebot 3 / Turtlebot 4, the Franka Research 3, or your digital-twin from exercise 04 — and bring it up in **both** simulators with the identical controller and sensor wiring, driven by one shared bringup script.

### Part A — Gazebo Sim bringup

1. Author `simstack_bringup/launch/gazebo_bringup.launch.py`:
   - Spawn Gazebo Sim with an empty world plus a textured ground plane.
   - Spawn the robot via `ros_gz_sim create -topic /robot_description`.
   - Start `controller_manager` with `gz_ros2_control::GazeboSimSystem` and your `joint_trajectory_controller` + `joint_state_broadcaster` (or `diff_drive_controller` on a mobile robot).
   - Bridge the sensor topics with `ros_gz_bridge::parameter_bridge`: `/clock`, `/scan` (if a lidar), `/camera/image_raw`, `/imu`.
2. Validate:
   - `ros2 topic hz /clock` emits at the Gazebo step rate.
   - `ros2 topic hz /joint_states` emits at the controller `update_rate`.
   - `ros2 topic hz /scan` emits at the sensor's declared `update_rate`.
   - RViz with the right fixed frame renders both the robot and the lidar scan.

### Part B — Isaac Sim bringup

3. Convert the URDF to USD using the Isaac Sim URDF Importer (chapter 05):
   - CLI: `omni.isaac.urdf` extension's `parse_urdf` entry; or use the UI.
   - Save as `assets/robot.usd`.
4. Author an Isaac Sim launcher Python script (`simstack_bringup/python/isaac_launch.py`) that:
   - Starts an `omni.isaac.kit.SimulationApp` headless.
   - Loads a minimal Isaac Sim stage with a ground plane and lighting.
   - Adds the robot USD as a reference.
   - Starts the `omni.isaac.ros2_bridge` and configures camera / lidar / tf publishers via OmniGraph nodes.
   - Steps the simulation loop at 60 Hz.
5. On the ROS 2 side of the same machine, confirm:
   - `ros2 topic list` shows the same topics as the Gazebo bringup (differences allowed only in topic names deliberately namespaced).
   - `ros2 topic hz` matches the Gazebo numbers within 10 %.

### Part C — Comparative diagnostics

6. Produce a short Markdown report `REPORT.md` with the following per-simulator rows:
   - Boot time from `ros2 launch` start → `/joint_states` first message.
   - `/scan` rate ± std-dev over 30 s.
   - `/image_raw` rate ± std-dev over 30 s.
   - Wall-clock utilisation (watch top / nvidia-smi) during idle-robot step.
   - `ros2 topic delay /scan` (one-way sensor-to-ROS latency).
   - Determinism check: run the same scripted motion (`cmd_vel` square) three times from the same seed; log final pose standard deviation.
7. Add a one-paragraph judgement per simulator: when would you reach for it vs the other?

### Part D — Thin cross-simulator behaviour check

8. Author one `rclpy` node `square_driver` that publishes a `/cmd_vel` square-wave (forward 1 s, left 1 s, forward 1 s, right 1 s, stop).
9. Run against both simulators; capture the `/odom` trajectory via `ros2 bag record`.
10. Plot both trajectories in `matplotlib`. They will *not* match exactly; your job is to understand *why* (contact model differences, controller gains, integration step). Comment inline in the report.

## Requirements

- Both bringups launch with one command each and reach steady state within 60 s on a reasonable workstation.
- All sensor topics have matching `frame_id`s on both sides.
- `/clock` is the authoritative time source for every downstream node; verified by `ros2 param get <node> use_sim_time`.
- The report captures every metric row above and offers a judgement paragraph per simulator.
- The square-wave trajectories plot is included in the report and shows the two simulators' divergence annotated with the likely cause of each deviation.

## Starter guidance

- Install Gazebo through the OSRF apt channel, not a private tarball; `apt-get install gz-harmonic` plus `ros-jazzy-ros-gz-*`.
- On Isaac Sim, the easiest bringup is the Python API from a conda environment that `source`s Isaac Sim's `setup_python_env.sh`.
- The Isaac Sim `omni.isaac.ros2_bridge` extension is a separate enable; verify with `omni.kit.app` → list extensions.
- The `use_sim_time` parameter must be set on *every* ROS 2 node — forgetting it on the `robot_state_publisher` is the usual cause of "TF tree has wrong timestamps."
- For a comparable `/scan` on both: Gazebo's `gpu_lidar` plugin and Isaac Sim's `RTX Lidar` with matching horizontal FOV, angular resolution, and max range. Pin all of those in the URDF / USD so the diff is apples-to-apples.
- The square-wave test is fragile under different physics backends — do not aim for pixel-identical trajectories; aim for a trajectory *shape* that is clearly the same motion plus simulator-specific noise.

## Acceptance criteria

- [ ] `ros2 launch simstack_bringup gazebo_bringup.launch.py` boots a running Gazebo Sim with the robot, sensors, and ROS 2 topics; `ros2 doctor` reports no mismatch.
- [ ] `python -m simstack_bringup.isaac_launch` boots Isaac Sim headless on a GPU host with the robot, sensors, and ROS 2 topics.
- [ ] The same `square_driver` script drives both; `/odom` is recorded for each.
- [ ] The report (`REPORT.md`) includes the metrics table, the trajectory plot, and the judgement paragraphs.
- [ ] A short README documents GPU driver + Isaac Sim version pinning; the instructions reproduce on a fresh machine with those pins.

## Stretch goals

- **ros_gz bridge in Isaac Sim.** Use `omni.isaac.ros2_bridge`'s OmniGraph nodes to publish camera + depth natively at 30 Hz and 60 Hz; measure the frame-drop point.
- **Isaac Sim Replicator ground truth.** Export the lidar scan with semantic labels and verify that the semantic labels match what a `gazebo_ros_segmentation_camera` plugin produces. Document the label-ID conventions.
- **Determinism harness.** Script a 10-run deterministic cmd_vel test in Isaac Sim with fixed seeds and compare the variance across runs to Gazebo. Isaac Sim's PhysX is deterministic under fixed parameters; Gazebo's step is deterministic but the order of callbacks is not.
- **`isaacsim.ros2.bridge.foxy_humble_bridge` compatibility.** If your Isaac Sim ships multiple bridge variants, confirm which maps to your target ROS 2 release and document any gotchas (e.g. mismatched QoS defaults).
