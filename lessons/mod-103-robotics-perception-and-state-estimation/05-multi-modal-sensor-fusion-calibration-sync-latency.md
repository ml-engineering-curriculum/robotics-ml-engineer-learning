# Multi-Modal Sensor Fusion — Calibration, Time Synchronisation, and Latency Budgets

## Motivation

Every filter in chapter 02 and every SLAM backend in chapters 03–04 silently assumes that measurements arrive on a common clock, in the correct coordinate frame, and with a predictable latency the control loop can design around. On a real embodied-AI stack — RGB + depth + LiDAR + IMU + tactile + force-torque + joint-encoder — none of those three assumptions is free. Getting them right is the difference between a SLAM system that publishes smooth 100 Hz poses and one that silently lags 80 ms behind reality and wrecks the controller.

This chapter is the engineering layer that makes the previous chapters work on hardware. It covers extrinsic + temporal calibration, time synchronisation across the sensor stack (ROS 2 clocks, PTP, hardware trigger / strobe), and how to size and maintain a **latency budget** for the perception + state-estimation pipeline downstream policies will consume (chapters 06–07).

## Learning objectives

- Calibrate the **extrinsics** of a multi-camera + IMU + LiDAR rig with Kalibr / lidar_align / allan_variance_ros to the accuracy VIO / SLAM demands (< 3 mm, < 0.1°, < 1 ms time offset).
- Calibrate the **intrinsics** of each sensor to the right error floor for the SLAM backend you selected — pixel-level for monocular VIO, millimetre-scale factory-depth for RGB-D, beam-angle correction for LiDAR.
- Understand the **ROS 2 time model** (`use_sim_time`, `/clock`, steady vs. system clock) and how it interacts with multi-node wall-clock jitter; author a working sensor-synchronised node with `message_filters::sync_policies::ApproximateTime` or an exact-sync sweep-triggered pipeline.
- Specify a **latency budget** for the perception + state-estimation pipeline — the time from a photon hitting a sensor to a pose landing in the controller — and name the dominant terms in it.
- Fuse heterogeneous proprioceptive + exteroceptive sensors (RGB / depth / LiDAR / IMU / joint-encoder / force-torque / tactile) in a single estimator; know where each term lives in the state vector and where its measurement enters the factor graph or the EKF.

## Reading pointers

- Paul Furgale, Joern Rehder, Roland Siegwart. *Unified temporal and spatial calibration for multi-sensor systems*. IROS 2013. The Kalibr time + extrinsic calibration paper. [Kalibr GitHub](https://github.com/ethz-asl/kalibr).
- J. Maye, P. Furgale, R. Siegwart. *Self-supervised calibration for robotic systems*. IV 2013. Online calibration foundation.
- Y.-K. Oh, F. L. Markley. *Attitude estimation: Allan variance and bias instability*. The canonical reference for IMU noise characterisation (via the IEEE-STD-647). Use with [`allan_variance_ros`](https://github.com/ori-drs/allan_variance_ros).
- Dave Gerth et al. *Robot Operating System 2: Design, Architecture, and Uses In The Wild*. Science Robotics 7, 2022. The ROS 2 architecture paper the time / DDS model follows.
- Open Robotics. [*ROS 2 Clock & Time* documentation](https://docs.ros.org/en/humble/Concepts/About-ROS-2-Clock-Topics.html).
- IEEE 1588-2019 — *Standard for a Precision Clock Synchronization Protocol (PTP)*. [PTP overview](https://standards.ieee.org/standard/1588-2019.html).
- Omari, Blösch, Gohl, Siegwart. *Dense visual-inertial navigation system for mobile robots*. ICRA 2015. Sensor-fusion architecture reference.
- Lambert, Rose, Barfoot. *Performance analysis of a loosely-coupled GNSS-INS system*. GPS Solutions 23(3), 2019. Latency / delay-aware fusion patterns used in GNSS/INS.
- Brian J. Julian et al. *Multi-sensor state estimation* — survey chapters in *Handbook of Robotics (Siciliano/Khatib)*, 2nd ed. Chapter 5 for cross-modal fusion patterns.

## Core concepts

### Three calibrations every sensor stack needs

**Intrinsic calibration** — the per-sensor model.

- *Monocular / stereo camera*: pinhole + distortion (Brown-Conrady or Kannala-Brandt / "fisheye"). Calibrate with Kalibr or OpenCV's `calibrateCamera` on an AprilGrid / Checkerboard / Charuco target; ship the YAML the SLAM node reads. Target reprojection error ≤ 0.3 px RMS, worst-single-corner ≤ 1.0 px.
- *RGB-D camera (RealSense D4xx, Azure Kinect)*: factory-calibrated intrinsics are usually adequate; depth bias / scale needs a chequerboard + known-distance validation step per unit. Fresh units are rarely more than 1 % off, aged units can drift to 3 %.
- *2-D LiDAR*: factory-calibrated; verify angular offset by scanning an orthogonal wall and fitting the plane.
- *3-D LiDAR (Velodyne / Ouster / Livox)*: per-beam angular offsets are the sensitive parameter; most OEMs ship a correction table, but the engineer should verify with the manufacturer's calibration tool.
- *IMU*: Allan variance measurement with `allan_variance_ros` (or `kalibr_allan`) over a ~4-hour stationary bag. Outputs `σ_a, σ_ω, σ_ba_rw, σ_bω_rw` — the four parameters the VIO / SLAM filter needs. Skipping this step is the single most common "my VIO diverges on hardware" failure.

**Extrinsic calibration** — the relative poses `T_ij` between sensors.

- *Camera ↔ camera*: stereo calibration with Kalibr or `camera_calibration` (ROS) on a shared target. Sub-pixel residual.
- *Camera ↔ IMU*: Kalibr's `camera-imu` mode. Requires 20–60 s of excited motion (rotations in roll / pitch / yaw) with the sensor viewing the AprilGrid; outputs `T_bc` with (typically) < 2 mm / < 0.1° accuracy on a research-grade MEMS IMU.
- *Camera ↔ LiDAR*: `lidar_align` (Autonomous Systems Lab, ETH), `direct_visual_lidar_calibration` (Koide, AIST 2023), or `livox_camera_calib` — target-based or target-free, depending on the sensor. Sub-centimetre accuracy on a well-lit scene with planar edges.
- *LiDAR ↔ IMU*: typically via a scan-based ICP alignment of the IMU-integrated motion against the LiDAR-matched motion over a known manoeuvre — `lidar_align` supports this.
- *Base link ↔ end-effector* on a manipulator: hand-eye calibration (Tsai-Lenz, Park-Martin, or `moveit_calibration`). < 1 mm / < 0.1° accuracy on a factory arm.

Store extrinsics as a URDF with `<joint type="fixed">` links between `base_link` and each sensor frame; let TF2 compose them at runtime. This is the single source of truth every downstream node queries.

**Temporal calibration** — the per-sensor clock offset.

Kalibr jointly solves `T_bc` and `t_offset` between the camera and the IMU; a typical result on a USB camera + USB IMU is 5–30 ms, dominated by the USB stack. Correcting this in software is mandatory; VIO will diverge silently with even a 10 ms un-corrected offset at typical motion speeds.

### Time synchronisation — software, hardware, and PTP

The accuracy you need:

| Pair | Accuracy target | Feasible with |
| --- | --- | --- |
| Camera ↔ IMU (VIO) | < 1 ms | `ApproximateTime` + Kalibr time offset, or hardware trigger |
| Camera ↔ LiDAR | < 2 ms for 3-D fusion | PTP (IEEE 1588) or hardware strobe |
| LiDAR ↔ IMU (LiDAR-inertial) | < 1 ms | LiDAR's built-in time server + PTP, or hardware deskew with IMU integration |
| Joint encoders ↔ perception | < 10 ms for impedance / force control; < 50 ms for navigation | Shared `/clock` if sim-time, else RT-middleware with bounded jitter |
| GPS ↔ anything | PPS from GPS to IMU strobe | Hardware wire + driver support |

Three mechanisms you will use:

- **Software sync (ROS 2 `ApproximateTime` / `ExactTime` message filters).** The `message_filters::sync_policies::ApproximateTime` policy combines messages by nearest-neighbour time-stamp match within a slop window; `ExactTime` requires identical stamps. Software sync is enough for < 5 ms targets if the source time-stamps are accurate at the kernel-receive time; it is **not** enough if the drivers stamp at wall-clock-receive after a non-deterministic USB queue.
- **PTP (IEEE 1588).** A master clock distributes a timebase over Ethernet with < 1 μs jitter in a single switched network segment. Modern LiDARs (Ouster, Velodyne VLS-128) and higher-end industrial cameras (Basler GigE Vision) all support PTP. On Linux, `linuxptp` (`ptp4l` + `phc2sys`) is the standard; NIC hardware time-stamping is a prerequisite for sub-μs performance.
- **Hardware trigger / strobe.** A master signal — typically from the IMU or from an FPGA / Teensy / STM32 — triggers each camera's exposure start. The camera reports its exposure midpoint back via a GPIO / strobe-out signal that the microcontroller time-stamps on the same clock. This is the only way to achieve < 100 μs cross-sensor sync on a budget setup; it is how PX4 autopilots and most research VI rigs sync their cameras to the IMU.

A production stack usually combines:

1. One or more PTP-synced sensors (LiDAR, cameras) on an Ethernet backbone.
2. A microcontroller that hardware-triggers the non-PTP-capable cameras and the IMU.
3. All nodes run with `use_sim_time:=false` and trust the driver's time-stamp (set from the hardware-trigger or PTP source, not from the wall clock of the host at message arrival).

ROS 2's `/clock` topic is a *simulation* mechanism — in simulation, a single node publishes `/clock` and every other node (`use_sim_time=true`) reads it. On hardware, `/clock` should be *disabled* and every node should use its own steady clock — the simulator/sim-time contract is a landmine when accidentally left on.

### Latency budgets

A latency budget is an engineering contract: a target, dominated by the specific terms the engineer can measure and defend. A realistic indoor stereo-inertial VIO-to-controller budget on a typical mobile manipulator (Jetson-class SBC):

| Term | Typical magnitude | Where it comes from |
| --- | --- | --- |
| Sensor exposure | 1–10 ms | Camera integration time |
| Driver / kernel receive | 2–10 ms | USB / GigE stack, DMA, uvc driver |
| Transport between nodes | 0.5–5 ms | DDS / ROS 2, depends on QoS + locality |
| Feature extraction | 5–15 ms | ORB extractor, GPU-accelerated if available |
| Local BA / IMU pre-integration | 5–30 ms | VIO back-end |
| Publish + TF composition | 1–5 ms | ROS 2 publish, TF lookup in controller |
| **End-to-end budget** | **20–100 ms** | Sum of the above, at ~10–30 Hz effective rate |

Three engineering disciplines flow from this:

1. **Time-stamp at the sensor, not at the receiver.** The pose consumed by a controller 60 ms after the exposure midpoint is still *correct* if its header-stamp says so — the controller can extrapolate (chapter 02's motion-model predict) from the known pose timestamp. Stamp at wall-clock receive, and all of this breaks.
2. **Publish covariance alongside the pose.** A SLAM system that was 3 cm accurate 5 ms ago and 5 cm accurate 50 ms ago should say so in a `PoseWithCovarianceStamped`. The controller / fusion layer (`robot_localization`, Nav2 costmap projection) uses this to down-weight stale measurements.
3. **Decouple high-rate from low-rate.** Any controller that needs 1 kHz joint-torque control cannot wait on a 30 Hz VIO. The standard architecture is: VIO corrects the `map → odom` transform at low rate; wheel-odometry / IMU drives `odom → base_link` at high rate; the controller composes `base_link → tool_frame` via joint encoders at 1 kHz. Chapter 04 touched on this `map` / `odom` split; this is where it lives in the latency budget.

### What goes in a multi-modal state estimator

A production on-robot state estimator fuses:

- **Proprioceptive** — joint encoders, joint-torque sensors, IMU, wheel encoders, contact detectors (force threshold or dedicated contact sensors), inner-loop current-sense for electric actuators.
- **Exteroceptive** — RGB (mono / stereo), RGB-D, 2-D / 3-D LiDAR, GNSS / RTK, UWB anchors, April-Tag / ArUco fiducials, visual tracker outputs from the CV layer (chapter 06).
- **Interaction** — tactile (Digit, Pixmap, BioTac, GelSight), force-torque at the wrist, strain gauges.

Each modality enters the estimator at a specific point:

- The **base-state EKF / UKF** (chapter 02) fuses wheel encoders + IMU + GNSS + VIO drift correction into an `odom → base_link` and a `map → odom` correction. ROS 2's `robot_localization` is the reference node.
- The **VIO / LiDAR-SLAM back-end** (chapters 03–04) ingests images / scans + IMU and publishes a `map → odom` or `map → base_link` correction.
- **Tactile / force-torque** enter the *controller* in chapter 03 of mod-102 (impedance / admittance), not the base-state estimator — they are used for interaction, not for localisation of the robot base. The *exception* is bimanual contact-rich policies (mod-109) where tactile + F/T are explicitly part of the perception-state handed to the policy.
- **Joint encoders** enter the forward-kinematics layer (`robot_state_publisher` in ROS 2), and together with the base-pose from the estimator they produce the full-body configuration downstream policies need.

The pattern that keeps the architecture tractable: **one base-state estimator**, **one SLAM back-end** feeding it, **one joint-state publisher**, with the whole stack publishing to a single TF2 tree. The policy / controller reads this tree; it does not fuse sensors directly.

### Covariance propagation across TF

A pose with covariance published by SLAM in the `map` frame cannot be naïvely added to an IMU-integrated pose in `base_link` — the covariances are in different frames. Standard transforms:

```
# Transform covariance Σ_frame_A to frame B via T_BA
Ad = adjoint(T_BA)                 # 6x6 SE(3) adjoint
Σ_B = Ad · Σ_A · Adᵀ
```

ROS 2 provides `tf2_ros::Buffer::transform` for stamped poses but *does not* automatically transform the covariance. The engineer must do this explicitly; the single most common subtle multi-modal fusion bug is a covariance left in the wrong frame.

### Deskewing a LiDAR scan

A 3-D LiDAR scans the environment over a ~100 ms sweep. If the robot moves during the sweep, the scan is distorted. Correcting this (**deskewing** or **motion compensation**) is standard in every production LiDAR-inertial stack:

```
for each point p_i with sampling time t_i in [t_sweep_start, t_sweep_end]:
    T_i = integrate_imu_from(t_sweep_start, t_i)
    p_corrected_i = T_i · p_i
```

LIO-SAM and FAST-LIO2 do this with the IMU pre-integrated factor from chapter 03; Cartographer 3-D does it via its correlative scan matcher. Skipping deskew at even moderate speeds (0.5 m/s) produces metre-scale drift. Chapter 04 already called this out; it lives in this chapter's engineering scope.

## Concrete example — ROS 2 synchronised sensor node

A minimal pattern for reading RGB + depth + IMU on a shared time budget:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image, Imu
from message_filters import Subscriber, ApproximateTimeSynchronizer

class RgbDImu(Node):
    def __init__(self):
        super().__init__("rgbd_imu_fusion")
        rgb   = Subscriber(self, Image, "/camera/color/image_raw")
        depth = Subscriber(self, Image, "/camera/depth/image_rect_raw")
        imu   = Subscriber(self, Imu,   "/imu/data")
        self.sync = ApproximateTimeSynchronizer(
            [rgb, depth, imu],
            queue_size=30,
            slop=0.02,             # 20 ms — tighten after temporal calibration
        )
        self.sync.registerCallback(self.on_triplet)

    def on_triplet(self, rgb_msg, depth_msg, imu_msg):
        t_rgb   = rgb_msg.header.stamp
        t_depth = depth_msg.header.stamp
        t_imu   = imu_msg.header.stamp
        # ... hand off to the estimator with (rgb, depth, imu, t_rgb) ...

rclpy.init(); node = RgbDImu(); rclpy.spin(node)
```

Three things to study:

1. **`slop` is the temporal-calibration residual.** After Kalibr tells you the camera-IMU offset is 4 ms, set `slop` to ~2× that (8 ms) + margin; wider windows admit stale measurements.
2. **The IMU `queue_size` must be large enough** for the sync policy to find triplets even when IMU messages burst. A 200 Hz IMU paired with a 30 Hz camera needs `queue_size ≥ 30` to retain a full camera period of IMU.
3. **Use the sensor time-stamp, not `now()`.** Every message carries `header.stamp` — the SLAM back-end, the controller, and `tf2` all join on this. Rewriting `header.stamp = self.get_clock().now().to_msg()` in a Python node is a common bug that destroys VIO.

## Concrete example — adjoint-transformed covariance

```python
import numpy as np

def hat(omega):
    return np.array([[0, -omega[2], omega[1]],
                     [omega[2], 0, -omega[0]],
                     [-omega[1], omega[0], 0]])

def SE3_adjoint(T):
    """6x6 adjoint of an SE(3) element T = [[R, t], [0, 1]]."""
    R, t = T[:3, :3], T[:3, 3]
    Ad = np.zeros((6, 6))
    Ad[:3, :3] = R
    Ad[3:, 3:] = R
    Ad[:3, 3:] = hat(t) @ R
    return Ad

# Covariance Σ_A expressed in body A; transport to body B via T_BA.
def transport_covariance(Sigma_A, T_BA):
    Ad = SE3_adjoint(T_BA)
    return Ad @ Sigma_A @ Ad.T
```

The ordering of the 6-vector (translation first vs. rotation first) is a Barfoot convention vs. Pinocchio convention — check whichever library you are reading and *stick with it*. Mixing conventions gives a perfectly symmetric-looking but wrong covariance.

## Common bugs the engineer debugs quarterly

- **Node X stamps messages at wall-clock receive**, and the whole pipeline downstream is now 30 ms behind the sensor. Fix: trust driver stamps; add a lint that rejects any node that overwrites `header.stamp`.
- **`use_sim_time` left on in a hardware deployment.** The system is reading `/clock` from no publisher and every node's clock stalls. Fix: `use_sim_time:=false` in every launch file; add a startup assertion.
- **ROS 2 QoS mismatch.** A camera driver uses `BEST_EFFORT` + `VOLATILE` with `KEEP_LAST 5`, but a subscriber uses `RELIABLE` + `TRANSIENT_LOCAL`. The subscriber silently receives nothing. Fix: unified QoS policy per sensor class.
- **Kalibr time-offset not applied.** The calibration result is saved but the VIO launch file doesn't consume it. Fix: ship a single calibration YAML referenced by every estimator; CI check that the file exists and non-stale.
- **IMU Allan-variance measured in a moving environment.** The noise estimate is inflated by actual motion and the filter is over-confident. Fix: stationary bag on a vibration-isolated surface; verify by checking the plateau of the Allan deviation on the gyro / accel.
- **GPS covariance unit mismatch.** Driver reports in m² (correct), estimator expects m (wrong). Fix: read the spec; log the raw driver covariance vs. the ingested covariance.
- **TF buffer timing out under load.** A 30 Hz policy node waits on TF at 100 Hz and the TF buffer is sized for 1 s but the SLAM is 1.2 s behind. Fix: raise TF buffer length; make policy robust to stale TF (reject with timeout).

## Summary

- **Three calibrations** underpin every multi-modal pipeline: intrinsic per sensor, extrinsic between sensors (pose), temporal between sensors (clock offset). Kalibr covers camera-IMU; `allan_variance_ros` covers IMU noise; `lidar_align` and sibling tools cover LiDAR extrinsics.
- **Time synchronisation** is achieved with a *stack* of mechanisms: software approximate-time filters for loose constraints, PTP for Ethernet-based sensors, hardware trigger / strobe for sub-millisecond camera-IMU sync. Trust driver time-stamps; disable `use_sim_time` on hardware.
- A **latency budget** of 20–100 ms end-to-end is realistic on a Jetson-class stack; name the dominant terms (exposure, transport, feature extraction, BA, publish), and separate high-rate from low-rate paths (`odom → base_link` fast, `map → odom` correction slow).
- Fuse proprioception + exteroception in a **single base-state estimator**, a **single SLAM back-end** correcting it, and a **single TF tree** downstream nodes read. Transport covariances with the `SE(3)` adjoint when crossing frames.
- Deskew LiDAR scans with the IMU pre-integrated factor from chapter 03; skipping this is a top failure at modest speeds.

The remaining two chapters pick up the **interfaces** this sensor pipeline hangs on: chapter 06 defines the handoff from the `computer-vision-engineer` peer (detections, masks, grasps, scene graphs), and chapter 07 defines the output contract the policy / controller stack consumes.
