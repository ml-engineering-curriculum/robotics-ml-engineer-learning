# exercise-05: Perception + State Contract Handoff to the Policy Layer

**Estimated effort:** 1 hour

## Objective

Author the **perception + state-estimation output contract** this module's stack publishes to the learned-policy layer of mod-106 (imitation), mod-107 (RL), mod-108 (VLA). The deliverable is a short, *useful* document — a real `.msg` definition, a documented topic list, and a worked example — that a downstream policy team could pick up and implement against without needing to read your mind. This is a writing + spec exercise, not a coding one; the engineering content is in the discipline of choosing the right fields and committing to the versioning policy.

## Prerequisites

- Chapters 06 and 07.
- Access to the pipeline from exercises 02 and 04 (or at least the launch files from them).
- Familiarity with ROS 2 `vision_msgs` and `nav_msgs`.

## Problem statement

### Part A — Define `PolicyObs.msg`

1. Author a bespoke `PolicyObs.msg` under `msg/` in your scratch repo that a diffusion-policy / ACT-style bimanual policy can consume at 10–30 Hz. At minimum, include:
   - `std_msgs/Header header` — observation time + reference frame.
   - `uint64 seq` — observation counter.
   - `float32[] joint_pos`, `float32[] joint_vel` — per-arm joint state.
   - `geometry_msgs/Pose[] ee_poses` — one per end-effector in `base_link`.
   - `geometry_msgs/Wrench[] wrenches` — one per wrist (`WrenchStamped`-equivalent payload).
   - `sensor_msgs/Image[] rgb`, `sensor_msgs/Image[] depth` — fixed-order cameras.
   - `float32[] prev_action` — last action command.
   - `uint8 slam_health`, `uint8[] sensor_health` — health flags.
2. Document each field's units, frame, dtype, and expected shape.

### Part B — Topic manifest + QoS

3. Write `topic_manifest.md` listing every topic the contract defines:
   - `/base_state` (`PolicyObs` adapter output), QoS = `RELIABLE + VOLATILE`, rate 10–30 Hz.
   - `/tf`, `/tf_static`.
   - `/map_pose` (`geometry_msgs/PoseWithCovarianceStamped`), rate = SLAM rate.
   - `/odometry/filtered` (`nav_msgs/Odometry`), rate 100 Hz.
   - `/joint_states`, `/imu/data`, `/camera_*/*`, `/wrist_*/wrench`.
   - `/cv/detections`, `/cv/masks`, `/cv/scene_graph` (from chapter 06).
   - `/health/slam`, `/health/sensors`.
4. For each topic: message type, nominal rate, nominal latency budget, QoS, consumer cluster (policy / controller / both), schema version.

### Part C — Frame conventions

5. Write `FRAMES.md`:
   - TF2 tree diagram (ASCII or linked image).
   - Each sensor's extrinsic source (URDF path or `calib/` artefact).
   - Camera optical frame vs. link frame conventions (Z-forward in optical vs. X-forward in link).
   - `map` → `odom` → `base_link` split (chapter 04 / chapter 05 architecture).

### Part D — Uncertainty + health

6. Write `UNCERTAINTY.md`:
   - Covariance conventions per pose message (which frame, which basis ordering).
   - SLAM health code vocabulary — `{mapping, localising, lost, relocalising}` mapped to `uint8`.
   - Sensor health code vocabulary and per-sensor reason codes.
   - Tracker ID lifecycle policy (born, active, stale, lost, retired).

### Part E — Versioning + change management

7. Write `VERSIONING.md`:
   - Semver policy for the contract.
   - Deprecation window (at least one minor version).
   - CI hook that runs `ros2 interface show` and compares against a golden file — propose the design, do not necessarily implement.
   - Ownership + sign-off process — which role(s) have to approve a breaking change.

### Part F — The worked adapter example

8. Write a ~50–100 line Python adapter node that:
   - Subscribes to the chapter-04 EKF `/odometry/filtered`, the chapter-04 `/joint_states`, the per-camera `/camera_*/color/image_raw` and `/camera_*/depth/image_rect_raw`, the wrist wrenches, and the SLAM health topic.
   - On each tick, assembles a `PolicyObs` message from the most recent in-slop data, stamps with the observation time, and publishes.
   - Logs `data_age_ms` per modality (camera stamp vs. observation stamp, joint-state interp window, etc.).
9. Add a corresponding `rqt_plot` recipe that visualises the health flags and `data_age_ms` over a 2-minute run.

### Part G — The failure-mode section

10. In `REPORT.md`, write short paragraphs on the behaviour and contract response for each of:
    - SLAM is lost; controller should slow down, policy should pause.
    - A camera driver disconnects; `sensor_health[cam_i] = UNAVAILABLE`.
    - Wrist F/T becomes saturated; `sensor_health[ft_i] = DEGRADED`, wrench entries clamp / zero.
    - Detections stop arriving from the CV layer; policy adapter zeroes detection slots.

## Requirements

- All documents in `docs/` under version control: `CONTRACT.md` (top-level index), `FRAMES.md`, `UNCERTAINTY.md`, `VERSIONING.md`, `topic_manifest.md`, `REPORT.md`.
- `msg/PolicyObs.msg` builds cleanly (`colcon build` succeeds).
- Adapter node runs against a recorded rosbag from exercise 04 and publishes `PolicyObs` at the documented rate.
- `CONTRACT_CHANGELOG.md` initialised with v0.1.0 and a short "initial contract" entry.
- A single README with "Here is what a consumer needs to subscribe to" — a smoke test a downstream team would read first.

## Starter guidance

- Resist the urge to over-engineer the message. Prefer *narrow but documented* over *wide but under-specified*. You can always add fields with minor version bumps.
- Imagine the consumer. Which field would a bimanual Diffusion Policy need? Which would an open-vocabulary VLA need? Trim the message to the intersection and expose extras via separate topics.
- Write the `VERSIONING.md` before you freeze fields; it keeps you honest about which fields are load-bearing vs. convenient.
- Use the chapter-07 contract-document structure (overview / versioning / frames / topics / uncertainty / adapters / failure / change-log) as the outline.
- Treat `FRAMES.md` as the thing a new engineer reads first — put the TF diagram at the top.
- For the adapter, use chapter-05's `ApproximateTimeSynchronizer` pattern with a slop tuned to your bag.

## Acceptance criteria

- [ ] `PolicyObs.msg` builds and is documented field-by-field.
- [ ] `topic_manifest.md`, `FRAMES.md`, `UNCERTAINTY.md`, `VERSIONING.md`, `REPORT.md` all present and non-trivial.
- [ ] Adapter node subscribes, assembles, and publishes `PolicyObs` from a recorded bag at the documented rate.
- [ ] `data_age_ms` per modality is logged and visually plausible.
- [ ] Failure-mode responses documented for at least the four scenarios in Part G.
- [ ] `CONTRACT_CHANGELOG.md` v0.1.0 entry present.

## Stretch goals

- **Add a graph-view adapter.** Extend the contract with a `/scene_graph` topic sourced from Hydra (exercise 02); specify the diff-stream format + version counter; prototype a subscriber that prints the current room / object / agent layer.
- **Build a smoke test.** Author a tiny `pytest`-based integration test that spins up the adapter against a canned bag and asserts (a) every `PolicyObs` has a fresh header stamp, (b) `data_age_ms` stays within the budget, (c) no field is NaN / zero-filled unexpectedly.
- **Author the degraded-mode state machine.** Implement an `is_perception_degraded` boolean in a separate node derived from the health flags; document the state diagram; preview the mod-111 safety integration.
- **Draft the mod-108 VLA input adapter** that packages `PolicyObs` + a language instruction + a scene-graph context into an OpenVLA / π0-shaped prompt; discuss what changes vs. an ACT adapter.
- **Write the change-request template.** A `CHANGE_REQUEST.md` template a downstream team would file to request a contract bump; include fields for impact assessment and sign-off.
