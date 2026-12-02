# exercise-04: Multi-Modal Fusion — RGB / Depth / IMU / Tactile with Calibration + Sync + Latency Budget

**Estimated effort:** 3 hours

## Objective

Build a working multi-modal fusion pipeline for a (simulated or real) bimanual mobile-manipulation rig that consumes **RGB + depth + IMU + wheel odometry + joint encoders + wrist force/torque + (optionally) tactile**, calibrates each modality, time-synchronises them, publishes a fused state, and documents the end-to-end latency budget. The engineer leaves this exercise able to stand up a sensor stack from scratch on a new robot in a day, not a week.

## Prerequisites

- Chapters 02, 05, 06.
- ROS 2 Humble / Iron / Jazzy with `rclpy`, `rclcpp`, `tf2_ros`, `message_filters`, `robot_localization`, `image_transport`, and the appropriate camera / LiDAR / IMU drivers (`realsense2_camera`, `imu_tools`, `urg_node`, etc.).
- `kalibr` (ETH) in a Docker container for camera-IMU calibration.
- `allan_variance_ros` for IMU noise characterisation.

## Problem statement

### Part A — Rig definition (sim or hardware)

1. Describe the target rig in a `rig.md`:
   - Base (differential drive, omni, legged — pick one).
   - Arm(s) — URDF file source.
   - Cameras — count, make, placement.
   - Depth — RealSense D4xx / Azure Kinect / stereo depth from cameras.
   - IMU — body-mounted, make and model.
   - Force / torque — wrist F/T sensor or arm-side proxy.
   - Tactile — Digit, GelSight, or a project-chosen sensor (or "omitted" with explicit note).
   - Optional LiDAR.

If working in simulation, use Isaac Sim, Gazebo (with `ros_gz_bridge`), or MuJoCo-MJX with a ROS 2 bridge. The sim rig must expose the full set of topics in Part B.

### Part B — Topic manifest

2. Define every topic the fused state depends on, with type, nominal rate, `frame_id`, QoS:
   - `/camera_X/color/image_raw`, `/camera_X/depth/image_rect_raw`, `/camera_X/camera_info` per camera.
   - `/imu/data` (`sensor_msgs/Imu`).
   - `/odom` from the base (if `nav_msgs/Odometry`-capable) or the raw wheel ticks.
   - `/joint_states` (`sensor_msgs/JointState`).
   - `/wrist_left/wrench`, `/wrist_right/wrench` (`geometry_msgs/WrenchStamped`).
   - `/tactile_*` if present.
3. Commit this manifest as `topic_manifest.md`.

### Part C — Calibration

4. **Intrinsic + stereo calibration** per camera (Kalibr or `camera_calibration`). Reach < 0.3 px RMS on a ≥ 60-frame AprilGrid / Checkerboard capture. Save the YAML into `calib/`.
5. **IMU noise characterisation** with `allan_variance_ros`. Record a ≥ 2-hour (4 h ideal) stationary bag on a vibration-isolated surface; run the Allan analysis; extract `σ_a, σ_ω, σ_ba_rw, σ_bω_rw`. Save to `calib/imu_allan.yaml`.
6. **Camera-IMU extrinsic + temporal offset** with Kalibr. Record 30–60 s of excited motion (rotations in roll / pitch / yaw while the AprilGrid is in view). Save `T_b_c` and the temporal offset per camera to `calib/cam_imu.yaml`.
7. If LiDAR is present, calibrate LiDAR-to-camera extrinsic with `direct_visual_lidar_calibration` (Koide) or a sibling tool. Save to `calib/cam_lidar.yaml`.
8. **Wrist F/T zeroing + gravity-compensation** — record a 10 s stationary bag at a known gripper pose; use the known weight + pose to fit the gravity-compensation parameters; verify by recording at a second pose and checking the compensated wrench is ~0 N / ~0 Nm.

### Part D — Time synchronisation

9. Publish a `urdf` that makes every extrinsic a static TF (`<joint type="fixed">`). Your robot_state_publisher should expose the full tree.
10. Set up `message_filters::ApproximateTimeSynchronizer` on (RGB, depth, IMU) with `slop` = 2× the Kalibr-measured temporal offset.
11. Verify: subscribe with `rqt_plot` or a tiny logger and confirm synced triplets arrive at the expected rate (30 Hz for a 30 Hz camera stream).
12. If hardware supports PTP or hardware trigger, document the wiring + enable; otherwise record what you would do and why you are falling back to software sync.

### Part E — Fused base state

13. Configure `robot_localization`'s `ekf_node` (or `ukf_node`) to fuse `/odom`, `/imu/data`, and (if a VIO is attached) a `PoseWithCovarianceStamped` from ORB-SLAM3 (reused from exercise 02) into `/odometry/filtered`. Publish `map → odom` and let the wheel-odometry driver publish `odom → base_link`.
14. Verify: monitor `/diagnostics` and `/odometry/filtered`. NIS inside expected band (requires post-run analysis on logged data; `robot_localization` exposes innovations).
15. Enable a differential-drive command into the sim; verify the fused `/odometry/filtered` matches the sim ground truth within 20 cm over a 2 min trajectory.

### Part F — The latency budget document

16. Measure end-to-end latency from sensor-stamp to fused-state-publish for (a) RGB (via the image time-stamp and a TF-lookup at the published pose stamp), (b) IMU, (c) wheel odometry.
17. Write `LATENCY_BUDGET.md` with a table of each stage's measured p50 and p95 latency, and a one-paragraph interpretation. Use chapter 05's budget table as the template.
18. Identify the single dominant term and propose one concrete mitigation (lower camera resolution, GPU-accelerated feature extraction, PTP hardware trigger, QoS tuning). Do not have to implement it — just propose.

### Part G — Covariance-in-frames sanity check

19. Choose a wrist-F/T wrench (expressed in `wrist_link`) and transport it to `base_link` using the `SE(3)` adjoint from chapter 05. Compare to a naïve `tf2`-transformed wrench and discuss the difference in your writeup.

## Requirements

- All calibration artefacts under `calib/`, committed with the rig description.
- Launch files that bring up every node in one command (`ros2 launch exercise_04 bringup.launch.py`).
- `topic_manifest.md`, `rig.md`, `LATENCY_BUDGET.md`, and `REPORT.md` under version control.
- No node overwrites `header.stamp` with wall-clock-now. (Add a lint script that greps for `.header.stamp = self.get_clock().now()` or equivalent.)
- A rosbag of ~2 minutes of operation that reproduces the Part E verification.

## Starter guidance

- If working in simulation, keep calibration *realistic* — add deliberate 1 mm / 0.2° extrinsic noise so the calibration step is non-trivial.
- Kalibr is picky about target pose coverage. Rotate the camera in roll / pitch / yaw across the target, do not just sweep in XY.
- Allan variance: the Allan deviation curve should have a clean `-1/2` slope then a plateau; a wobbly curve means the IMU was not stationary (table vibration, HVAC).
- `robot_localization` config is a YAML; keep it in `config/` and document each entry. The order of inputs matters — later inputs overwrite in the fuse step.
- QoS mismatch kills more sensor-fusion debug time than anything else. Pin QoS per topic in the manifest.
- For the covariance-adjoint check, work on a small example by hand first: a 10 N force in `wrist` expressed in `base_link` 1 m away — see if the signs of the moment term match your intuition.

## Acceptance criteria

- [ ] `rig.md`, `topic_manifest.md`, and `LATENCY_BUDGET.md` all present and non-trivial.
- [ ] `calib/` contains intrinsic, IMU-Allan, camera-IMU extrinsic + temporal offset, wrist-F/T zero + gravity compensation.
- [ ] `message_filters::ApproximateTimeSynchronizer` on (RGB, depth, IMU) demonstrably delivering triplets at expected rate.
- [ ] `robot_localization` EKF/UKF publishing `/odometry/filtered` whose trajectory matches sim ground truth within 20 cm over ≥ 2 min.
- [ ] Latency budget measured and interpreted; dominant term identified; mitigation proposed.
- [ ] Covariance adjoint-transport exercise written up with the delta vs. naïve `tf2`.
- [ ] Reproducibility: one-command launch brings the whole stack up; one-command replay reproduces the Part E check from a saved bag.

## Stretch goals

- **Swap in Kimera-VIO** as the SLAM backend instead of ORB-SLAM3, feeding `/odometry/filtered`; measure trajectory accuracy change.
- **Add tactile fusion.** If a Digit / GelSight is available, add contact-presence detection; publish a `std_msgs/Bool`-style `/contact_left` flag with a measured latency. Document the contact-detection pipeline (image → thresholded delta → debounce) and its noise floor.
- **PTP on a real network.** Set up `ptp4l` on a Linux host with a PTP-capable camera / LiDAR; measure the clock sync accuracy with `pmc` and verify sub-µs performance.
- **Hardware trigger.** Wire a Teensy / STM32 to strobe the camera exposure signal and timestamp it against the IMU clock; measure the achieved sync.
- **Instrument the latency budget per percentile.** Instead of p50 / p95 only, log every stage's latency at 1 kHz and produce a full histogram per stage.
- **`is:perception_degraded` state machine.** Build a tiny node that takes the SLAM health flag, the camera driver's health, and the IMU health and publishes a single `is_perception_degraded` boolean the policy / controller consumes (previewing chapter 07's contract field).
