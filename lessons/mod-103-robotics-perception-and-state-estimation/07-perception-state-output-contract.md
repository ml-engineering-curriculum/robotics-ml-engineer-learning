# The Perception + State-Estimation Output Contract

## Motivation

The previous six chapters built a perception + state-estimation stack: a recursive Bayes filter for the base state, a visual-inertial SLAM backend, a LiDAR SLAM backend, a multi-modal sensor fusion layer with calibrated extrinsics and a known latency budget, and a documented interface to the deep-CV perception layer the `computer-vision-engineer` peer owns. This chapter writes the downstream half of the pipeline: the **output contract** this layer publishes to the learned-policy stack of mod-106 (imitation), mod-107 (RL), and mod-108 (VLA / foundation models), and to the classical controller stack (deferred to the planned `robotics-controls-engineer` track).

The contract is the single most important artefact this module produces. A policy or controller consuming a well-specified, stable interface can be trained and deployed independently; a policy consuming an ad-hoc stream of whatever happens to live on the TF tree is a maintenance disaster. The engineer leaves this chapter able to author that contract, defend it, and version it.

## Learning objectives

- Author a **perception + state-estimation output contract** that mod-106 / mod-107 / mod-108 policies can depend on: specific message types, frames, rates, uncertainty, and lifecycle.
- Draw the **two consumer clusters** served by the contract — learned policies (imitation / RL / VLA) and classical controllers (the `robotics-controls-engineer` track, deferred) — and know what each cluster needs.
- Specify a **versioning + change-management** policy for the contract (schema version, deprecation window, policy-signoff process) so the interface survives the next calibration update and the next detector upgrade.
- Decide, per primitive, whether the contract flows **as a tensor** (fixed-size, dense, policy-friendly) or **as a graph / set** (variable size, scene-graph-friendly); understand the trade-offs for each downstream policy family.
- Know the single-sentence boundary to the `robotics-controls-engineer` track and the `computer-vision-engineer` track.

## Reading pointers

- Kaiming He et al. *Mask R-CNN*. ICCV 2017. For the detection + mask contract mod-108 consumes.
- Chelsea Finn, Sergey Levine, et al. *A reduction of imitation learning and structured prediction to no-regret online learning* (DAgger). AISTATS 2011 — the lineage mod-106 reads.
- Tony Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning fine-grained bimanual manipulation with low-cost hardware* (ACT, ALOHA). RSS 2023. The policy shape mod-106 produces.
- Cheng Chi, Siyuan Feng, Yilun Du, et al. *Diffusion Policy: Visuomotor policy learning via action diffusion*. RSS 2023.
- Octo Model Team. *Octo: An Open-Source Generalist Robot Policy*. RSS 2024.
- Open X-Embodiment Collaboration. *Open X-Embodiment: Robotic Learning Datasets and RT-X Models*. ICRA 2024. The de-facto perception / action schema many VLAs adopt.
- Physical Intelligence. *π0: A Vision-Language-Action Flow Model for General Robot Control*. 2024 technical report; the current VLA-input convention.
- Kimera-DSG / Hydra (chapters 03, 06 resources) — the scene-graph output contract.
- ROS 2 [`control_msgs`](https://github.com/ros-controls/control_msgs) and [`nav2_msgs`](https://github.com/ros-planning/navigation2) — the message types the controller / navigation consumers already standardise on.
- Gymnasium Robotics and ROS 2 Reinforcement Learning APIs — the observation-space conventions mod-107 reads.

## Core concepts

### Two consumer clusters

The contract serves two architecturally different downstream consumers.

**Cluster A — Learned policies (mod-106 / mod-107 / mod-108).** An imitation / RL / VLA policy expects an **observation tensor** at a fixed rate (typically 10–30 Hz for ACT / Diffusion Policy, 5–10 Hz for Octo / OpenVLA / π0) plus, often, an **auxiliary prompt** (language instruction, scene-graph context, goal image). The observation tensor is dense, fixed-size, and padded / masked for variable-cardinality primitives. The policy outputs either an action tensor or an action sequence; the robotics side consumes it back for the controller or the robot driver.

**Cluster B — Classical controllers and planners (mod-102, MoveIt / Nav2, and the future `robotics-controls-engineer` track).** A controller needs a **TF tree + a few PoseWithCovariance streams + a map / costmap** at the controller's clock. It does not want a perception tensor; it wants the right few numbers at the right time. The rate requirement is higher (100–1000 Hz for impedance / torque control) and the latency budget tighter, but the data volume is lower.

Most deployments serve both clusters from the same source pipeline — an architecture where the perception + state-estimation layer publishes a *canonical TF2 tree + a canonical set of ROS 2 topics* and both consumers subscribe. The learned-policy side adds a thin *adapter* that assembles the fixed-size tensor on each tick; the controller side subscribes directly.

### Contract — the base-state block

The spine of the contract is the robot's **own state**:

- `/tf` tree including `map → odom → base_link → each actuated joint → each end-effector / tool frame`. `base_link → sensor_X` extrinsics are static TF2 (from the URDF) and must be present.
- `/odom` (`nav_msgs/Odometry`) — high-rate (`≥ 100 Hz`), `odom` frame pose + velocity + twist covariance. This is the controller-side primary state source.
- `/map_pose` or equivalent `geometry_msgs/PoseWithCovarianceStamped` at the SLAM back-end's rate (5–30 Hz). This is the policy-side primary pose source.
- `/joint_states` (`sensor_msgs/JointState`) at the control rate (≥ 500 Hz). Encoders and, where available, torque sense. Chapter 05's base-state estimator does not fuse this, but every downstream consumer needs it.
- `/imu/data` (`sensor_msgs/Imu`) — filtered IMU at its native rate. Many controllers consume this directly for inner-loop body-rate control.
- `/base_state` (project-bespoke) — a single aggregated `geometry_msgs/PoseWithCovarianceStamped + TwistWithCovarianceStamped + IMU snapshot + joint snapshot` sampled at the policy rate (10–30 Hz). Precomputed so the policy adapter does not have to join N streams at every tick.

Pin two invariants: the `map → base_link` composition is read-only to downstream consumers; and the policy / controller consumes the `odom → base_link` for high-rate control and the `map → odom` correction for low-rate drift correction (chapters 04, 05).

### Contract — the exteroceptive scene block

What the policy consumes about the world:

- **Latest RGB-D frame** at the sensor's capture rate, trusting `header.stamp`. Policies that train on raw images (ACT, Diffusion Policy, Octo, π0) read this directly; policies that train on compressed features (CNN / ViT embedding vectors) read a pre-computed `/features` topic.
- **Latest point cloud** (`sensor_msgs/PointCloud2`) from LiDAR or RGB-D, if the policy consumes 3-D. Bandwidth control: a down-sampled, voxelised, or cropped-to-workspace cloud is typically published alongside the raw cloud.
- **Detection / mask stream** from the CV layer (chapter 06). Fed through a stabilisation step (tracker IDs persistent, score-gated) before policy ingest. The policy should consume a *top-K most salient* detection list, not the raw detector output, so its input size is fixed.
- **Scene graph** (Kimera-DSG / Hydra, chapter 06). Used by mod-108 VLAs that are scene-graph-aware; delivered as a diff-stream with a last-full-graph snapshot on subscriber connection.
- **Occupancy / semantic map**. 2-D for Nav2 consumers (`nav_msgs/OccupancyGrid`), 3-D for manipulation planners (`moveit_msgs`), semantic voxel grid for mod-108 VLAs (bespoke, typically Kimera-Semantics TSDF).

The *rate* of these streams is as much a part of the contract as their content. A policy trained at 10 Hz observation rate will not behave the same at 30 Hz; the contract specifies a nominal rate and a tolerance.

### Contract — the interaction block

For contact-rich manipulation (mod-109) and bimanual policies:

- **Wrist force / torque** (`geometry_msgs/WrenchStamped`) per arm at ≥ 500 Hz, filtered and gravity-compensated.
- **Tactile** (e.g. Digit, GelSight, BioTac) at the sensor's native rate; typically published as an image-like tensor plus optional contact-force / contact-point estimates.
- **Gripper state** — opening, applied force, mode (position / force / torque control).

Interaction signals often enter the policy at a *higher* rate than the visual stream — the policy backbone attends to a vision history at 5–10 Hz but to the F/T + tactile history at 50–200 Hz. The contract specifies each per-modality rate and the time-window the adapter should buffer.

### Contract — uncertainty and failure

Uncertainty quantification propagates through the contract:

- **Pose covariances** on every pose message, in the frame of the pose.
- **Semantic labels** carry a score; a policy that gates on label identity gates on score first.
- **Tracker health flags**: `(track_alive, track_stale, track_lost)` so the policy can react to occlusion rather than extrapolate.
- **SLAM health flags**: `(mapping, localising, lost, relocalising)` so the controller can degrade gracefully (e.g. slow down on relocalisation, halt on lost).
- **Sensor health flags**: per-sensor `(ok, degraded, unavailable)` with a reason code.

A policy trained on clean nominal data will fail unpredictably on degraded data; the contract's health flags are the enabling signal for the mod-111 safety stack (`is_perception_degraded → slow down`, etc.).

### Tensor view vs. graph view

A tension in the contract: dense policies (ACT, Diffusion Policy) consume a fixed-size tensor every tick; scene-graph policies (Hydra-conditioned VLAs) consume a variable-size graph. The contract supports both:

- **Tensor adapter.** Publishes `/policy_obs` as a `std_msgs/Float32MultiArray` or (preferably) a bespoke `PolicyObs.msg` with named slots: `rgb`, `depth`, `joint_pos`, `joint_vel`, `ee_pose`, `wrench`, `prev_action`, `timestamp`. Fixed shapes, zero-padded, masked. 10–30 Hz.
- **Graph adapter.** Publishes `/scene_graph` as a diff-stream of node / edge updates with a version counter; subscribers snapshot on connection and diff thereafter. The policy's graph encoder converts to its internal representation.

Both views draw from the same underlying TF2 tree + sensor streams; the engineer owns the adapters.

### Example — a canonical ACT / Diffusion Policy observation

For a bimanual ALOHA-style setup, the ACT paper publishes the observation shape:

- 4 × RGB image `(240, 320, 3)` from 4 cameras (top, wrist-left, wrist-right, front).
- `14` DoF joint state (7 per arm) at 30 Hz.
- `14` DoF previous action (teleop command).

The adapter must assemble this at every tick, latching camera frames at their capture stamp and interpolating joints to the observation timestamp. The contract specifies:

- Image size and encoding (typically BGR8 or RGB8).
- Image stamp policy (closest to observation stamp; threshold if stale > 50 ms).
- Joint state interpolation (zero-order-hold, or linear interp between two bracketing encoders).
- Normalisation (mean / std) applied client-side by the policy — raw values are published; normalisation is in the policy node.

Octo / OpenVLA / π0 land similarly, with (typically) 1–2 cameras and a language-instruction channel.

### Example — a canonical Nav2 / MoveIt controller contract

For a mobile base or manipulator running classical control:

- `/tf` tree with `map → odom → base_link` + arm joints.
- `/odom` at ≥ 100 Hz for the base; `/joint_states` at ≥ 500 Hz for the arm.
- `/scan` or `/scan_cloud` at the LiDAR rate (Nav2 costmap).
- `/goal_pose` / `/move_base/goal` from the planner.
- (For MoveIt) `/octomap_binary` or a dense point cloud + semantic mask for collision checks.

The controller does not consume detection arrays, grasp poses, or scene graphs directly — those flow into the planner (`moveit_msgs/MotionPlanRequest`) which emits a trajectory the controller then tracks. Chapter 03 of mod-102 sets the shape of that trajectory.

### Versioning — the discipline that saves a quarter of engineering time

A perception / state-estimation output contract is a published API. Treat it like one:

- **Semantic versioning** on the contract: major bumps on breaking changes (a message shape changes, a frame renames, a field is removed), minor bumps on additive changes, patch bumps on clarifications.
- **CI check** on the contract: schema stored as `.msg` files; CI compiles them with `ros2 interface show` and fails if a field changes without a version bump.
- **Deprecation window**: a breaking change must be announced one minor version in advance with a dual-publish period during which both the old and new shapes are published.
- **Owner sign-off**: breaking changes require sign-off from the mod-106 / mod-107 / mod-108 policy leads (or their equivalents on the project team). This is how you avoid breaking a model that trained on last quarter's contract.
- **Change log** — a plaintext `CONTRACT_CHANGELOG.md` at the project root. If you have to search a git log to find out when the frame convention flipped, your contract is not a contract.

### Boundaries you cite

Three cites belong in every mod-103 contract document:

- **`computer-vision-engineer` track** (peer, level 40) for depth on detector / segmentor / tracker training, VLM-grounded detection, SAM 2 architecture, and 6-DoF grasp detection networks. Chapter 06 pins this.
- **Future `robotics-controls-engineer` track** for depth on downstream planners and controllers — in particular, Lyapunov / passivity / CBF proofs on the composite perception-controlled system, formal verification, and real-time stability analysis of a perception-in-the-loop controller. Mod-102 pins the "working-depth" boundary; the controls track will pin the formal boundary.
- **Mod-111** (deployment and robot safety engineering) for the production wrapping of this contract — monitoring, SLO alerting, degraded-mode state machines, and the safety case tying perception-health flags to actuator commands.

### The contract document

A minimum viable contract document (single markdown file in the project repo) has these sections:

1. **Overview** — what the contract is, what it is not, who the consumers are.
2. **Versioning** — current version, deprecation window, change-log pointer.
3. **Frames** — TF2 tree diagram, frame conventions (optical vs. link, Y-down vs. Y-up, etc.), each sensor's extrinsic source.
4. **Topics** — every topic the contract defines, with ROS 2 message type, nominal rate, nominal latency, QoS policy, and sample payload.
5. **Uncertainty + health** — covariance conventions, SLAM health, tracker ID lifecycle, sensor health flags.
6. **Adapters** — the tensor adapter and graph adapter specs, including per-adapter rate, shape, and padding / masking policy.
7. **Failure modes** — what the contract does when SLAM is lost, a sensor is unavailable, the CV layer stops publishing.
8. **Change log** — chronological list of versions, what changed, and the sign-off trail.

This document is what every downstream team reads before writing a policy or a controller against the stack. Treat it as the module's deliverable.

## Concrete example — a PolicyObs schema and its adapter

```idl
# PolicyObs.msg — bespoke
std_msgs/Header            header         # stamp + observation frame_id
uint64                     seq            # monotone observation counter
float32[14]                joint_pos      # radians, in joint order of URDF
float32[14]                joint_vel      # rad/s
geometry_msgs/Pose         ee_pose_left   # in base_link
geometry_msgs/Pose         ee_pose_right  # in base_link
geometry_msgs/Wrench       wrench_left    # in left_wrist, gravity-compensated
geometry_msgs/Wrench       wrench_right   # in right_wrist, gravity-compensated
sensor_msgs/Image[]        rgb            # fixed-ordered, named by camera_id metadata
sensor_msgs/Image[]        depth          # same order as rgb
float32[14]                prev_action    # last commanded action
uint8                      slam_health    # 0=mapping, 1=localising, 2=lost, 3=relocalising
uint8[]                    sensor_health  # per-sensor code vector
```

The adapter's job on each tick:

1. Query TF for `base_link → ee_left/right` at the observation stamp.
2. Latch the most recent RGB-D per camera with stamp within slop.
3. Linear-interpolate `/joint_states` to the observation stamp.
4. Latch the most recent `WrenchStamped` per arm with stamp within slop.
5. Read SLAM + sensor health flags.
6. Assemble `PolicyObs`, stamp with observation time, publish at the policy rate.

A stable adapter lives for years. A version bump flows through here first.

## Common bugs the engineer debugs quarterly

- **Policy over-fits to adapter-specific padding.** A policy trained with zero-padded "no detections" learns that zero-padding means empty scene; at deployment an unrelated field is padded differently and the policy generalises wrong. Fix: adapter-padding convention frozen in contract; CI test on sample payloads.
- **Rate skew between SLAM and adapter.** SLAM is publishing at 10 Hz jittering to 6 Hz under load; adapter runs at 30 Hz. The policy sees stale pose and the controller lags. Fix: adapter extrapolates pose with the base-state EKF over the latency window; publishes `pose_extrapolation_dt` so the policy can gate.
- **Frame rename without version bump.** `camera_color_optical_frame` renamed to `d435_color_optical`; downstream policy's TF lookup fails silently. Fix: forbidden by contract versioning CI.
- **Wrench units drift (Nm vs. kNm).** Wrist F/T sensor's driver changes scale after a firmware update; policy's gradient-flat response to force is now 1000× smaller. Fix: units in contract; CI check on magnitude during integration test.
- **QoS mismatch.** Policy uses `RELIABLE + TRANSIENT_LOCAL`, adapter publishes `BEST_EFFORT + VOLATILE`. Silent no-subscription. Fix: QoS in contract; `ros2 topic info -v` in the smoke test.
- **Observation stamp == publish time, not sensor time.** Policy learns to compensate for a *constant* delay; at deployment the delay distribution shifts and the policy is wrong. Fix: adapter stamps the observation at the oldest sensor stamp in the bundle; publishes `data_age` per modality.
- **Scene-graph diffs out of order.** Graph diff with version `N+2` arrives before `N+1`; subscriber's local graph is corrupted. Fix: explicit sequence check in subscriber; request full snapshot on gap.

## Summary

- The output contract is the module's **engineering deliverable**: a single document pinning topics, types, rates, frames, uncertainty, health flags, and lifecycle.
- The contract serves **two consumer clusters** — learned policies (tensor-shaped, fixed rate, mod-106/107/108) and classical controllers (TF + pose stream, high rate, mod-102 / future robotics-controls).
- Both tensor and scene-graph **adapter views** can be derived from the same underlying topics; both are legitimate; the policy family chooses.
- **Versioning discipline** — semver, CI, deprecation window, owner sign-off — is what makes the contract survive an upgrade cycle.
- Cite the **boundaries** out: `computer-vision-engineer` for deep CV; future `robotics-controls-engineer` for formal control-theory depth; mod-111 for deployment / safety wrapping.

That closes the module. The exercises take the engineer from paper to working code — a Bayes filter drill, an ORB-SLAM3 VIO run, a LiDAR SLAM run, a multi-modal fusion integration, and a contract-authoring exercise that ties the previous four to the policy / controller boundary.
