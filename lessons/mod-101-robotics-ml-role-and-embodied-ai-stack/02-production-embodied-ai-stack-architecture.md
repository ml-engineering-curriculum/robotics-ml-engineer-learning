# The Production Embodied-AI Stack, End to End

## Motivation

Chapter 01 pinned the role down as the owner of the embodied-AI stack. This chapter pins the stack itself down — box by box, from the sensor array on the robot through the controller and the safety layer to the fleet-ops dashboards engineers look at the morning after a rollout. Every subsequent module (102–111) goes deep on a subset of these boxes; this chapter is the integration view none of them can own alone.

The deliverable the engineer should be able to produce after this chapter is a **block diagram of the stack for one chosen vertical**, with every box labelled, every arrow annotated with the data contract that crosses it, and every ownership boundary named. Exercise 02 is exactly that artefact.

## The nine layers of the stack

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  9. Fleet-ops + monitoring  (telemetry, dashboards, incident, release)      │
├─────────────────────────────────────────────────────────────────────────────┤
│  8. Deployment surface      (on-board compute + cloud fallback)             │
├─────────────────────────────────────────────────────────────────────────────┤
│  7. Safety layer            (watchdog, E-stop, speed / force limiting)      │
├─────────────────────────────────────────────────────────────────────────────┤
│  6. Low-level controller    (PID / impedance / MPC / whole-body-QP)         │
├─────────────────────────────────────────────────────────────────────────────┤
│  5. Policy                  (IL / RL / VLA)                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│  4. High-level planner      (classical motion planner  or LLM / VLM agent)  │
├─────────────────────────────────────────────────────────────────────────────┤
│  3. Perception              (owned by CV peer, consumed here)               │
├─────────────────────────────────────────────────────────────────────────────┤
│  2. State estimation        (EKF / UKF / VIO / SLAM, sensor fusion)         │
├─────────────────────────────────────────────────────────────────────────────┤
│  1. Sensor array + calibration + time-sync                                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

The arrows are two-way: the planner and policy consume from state-estimation and perception; the controller and safety layer feed proprioception back; the deployment and fleet-ops layers wrap everything and are where release / canary / rollback happens.

## Layer 1 — Sensor array, calibration, and time-sync

### Sensors by modality

- **Exteroceptive vision** — monocular RGB, stereo pair, RGBD (Intel RealSense D-series, Microsoft Azure Kinect [discontinued but still fielded], ZED stereo).
- **Ranging** — 2D / 3D LiDAR (Velodyne / Ouster / Hesai / Livox families), solid-state depth, time-of-flight.
- **Inertial** — 6-axis / 9-axis IMU (accel + gyro + optional magnetometer), typically running at hundreds of Hz to low kHz.
- **Proprioceptive** — joint encoders (absolute and incremental), motor current sensing.
- **Contact / interaction** — 6-axis force / torque sensors at the wrist, tactile skins and fingertip tactile (GelSight, DIGIT, and the research family that followed), tendon-tension or SEA-deflection sensing.
- **Audio** — microphones, ultrasonic rangers in some verticals.

### Calibration

Every sensor has an intrinsic and an extrinsic. Intrinsics describe the sensor itself (camera focal length, distortion coefficients, IMU bias / scale / axis-misalignment, LiDAR point-cloud correction). Extrinsics describe where the sensor sits on the robot — the SE(3) transform between the sensor frame and a chosen robot base / end-effector frame. The engineering obligation here is **repeatable, re-verifiable calibration**: a checkerboard / ChArUco / AprilTag procedure for cameras, a hand-eye calibration (Tsai-Lenz, Park-Martin, and the modern Daniilidis dual-quaternion variants) for camera-to-arm, an IMU allan-variance / factory-calibration sequence, a LiDAR-camera extrinsic calibration.

Calibration drifts. A production stack carries a **calibration-drift detector** — a residual check at runtime that pages a technician when extrinsics have shifted beyond tolerance.

### Time-sync

Fusion across sensors only works if every sample carries a timestamp in a common clock. The production options are:

- **Hardware trigger** — a single trigger line fires cameras and strobes IMU sampling off the same edge.
- **PTP / IEEE 1588** — software-level clock sync over Ethernet, typical for LiDAR + camera + compute nodes.
- **ROS 2 `message_filters::sync_policies::ApproximateTime`** — software-level approximate sync at the consumer, used when hardware sync is unavailable.
- **gPTP / 802.1AS** — automotive / industrial variants.

The output contract of layer 1 is: **a stream of timestamped, calibrated sensor messages in a known frame tree**, with a latency distribution the downstream layers can reason about. Mod-103 goes deep on this; mod-104 covers ROS 2 QoS and real-time patterns; mod-111 covers the real-time-kernel side.

## Layer 2 — State estimation

The policy and the planner do not consume raw sensor messages. They consume an **estimate of the robot and world state**: where the base is in the world, where the end-effector is, what the obstacle field looks like, which objects are where. State estimation is the Bayes-filter stack that produces that estimate.

### The standard toolbox

- **Extended Kalman Filter (EKF) / Unscented Kalman Filter (UKF)** — for low-dimensional, approximately-Gaussian state (base pose + velocity, IMU bias). The `robot_localization` ROS 2 package and the classic Thrun *Probabilistic Robotics* treatment are canonical references.
- **Particle filter** — for multi-modal belief, typical in global localisation (AMCL in ROS 2 Nav2).
- **Visual-Inertial Odometry (VIO)** — camera + IMU → metric pose at high rate. ORB-SLAM3, VINS-Fusion, OpenVINS, Kimera-VIO are the open reference implementations.
- **LiDAR SLAM** — 2D (slam_toolbox, Cartographer) and 3D (LIO-SAM, FAST-LIO, LOAM descendants) for mobile bases.
- **Factor-graph backends** — GTSAM and Ceres as the two canonical nonlinear optimizers; `gtsam` underpins Kimera and many modern SLAM stacks.
- **Proprioception + IMU on legged / humanoid platforms** — contact-aided inertial state estimation for legged locomotion is a research line in its own right.

### The contract state-estimation hands up

State-estimation publishes a bundle the policy and planner consume:

- **Robot pose** `T_world_base ∈ SE(3)` and twist `V_base ∈ se(3)`, with a covariance.
- **End-effector pose and twist**, derived from forward kinematics (mod-102) composed with joint-encoder readings.
- **A map or local occupancy / cost representation** (occupancy grid, TSDF / ESDF, scene graph, open-vocabulary 3D map, depending on the vertical).
- **Timestamps + covariance + confidence flags** on everything.

Mod-103 authors this contract; downstream modules consume it.

## Layer 3 — Perception (consumed from the CV peer)

The perception layer — object detection and segmentation, tracking, 3D object pose, grasp proposals, scene graphs, VLM features — is **owned by `computer-vision-engineer` (peer, level 40)**. This track does not re-teach it. What this role owns is the **perception contract** — the published interface between the CV peer's models and the policy / planner.

A well-authored perception contract specifies:

- **What outputs** are produced (bounding boxes, masks, keypoints, 6-DoF object poses, grasp SE(3) + confidence, scene-graph edges, visual-encoder features for the policy).
- **In what frame** (camera frame, robot base frame, world frame).
- **At what rate and with what latency distribution** (median and P99).
- **With what calibration / confidence / failure-mode flags** attached.
- **How it degrades** — what the policy should do when the CV peer's model is out of distribution (the hand-off to the safety layer).

The CV peer owns the deep model internals; this role owns the integration and the contract. The joint call on pretrained visual-encoder choice for the policy (DINOv2, SigLIP, R3M, VIP, Voltron, MVP) belongs at the perception-contract boundary and is returned to in mod-106 and mod-108.

## Layer 4 — High-level planner

Above the policy sits a planner that decides **what the policy should do next**. In classical stacks this is a motion planner (sampling-based: RRT* / BIT* / PRM via OMPL, trajectory-optimization-based: TrajOpt, CHOMP, STOMP) that emits a task-space or joint-space trajectory. In modern stacks it is increasingly an **LLM / VLM agent layer** that emits a language or code plan for the policy to execute — SayCan, Code-as-Policies, and ReKep are the canonical examples; mod-108 goes deep.

The two forms coexist in production: a long-horizon LLM / VLM planner proposes a task decomposition, and a classical motion planner realises each sub-task between keyframes.

**Ownership boundary:** the LLM / VLM agent layer is driven by `senior-agentic-ai-engineer` (peer, level 40) above, with the language side by `nlp-engineer` (level 30). The policy / executor side lives here. The contract between them is the **plan-step → policy-input hand-off**: a language condition, a goal pose, a target object, a sub-task label.

## Layer 5 — Policy

The policy is what this role spends most of its time on. Three families cover the production surface:

- **Imitation Learning (IL)** — Behavioral Cloning, DAgger, ACT (Action Chunking Transformer, ALOHA family), Mobile ALOHA, ALOHA Unleashed, Diffusion Policy, Universal Manipulation Interface (UMI). Hugging Face LeRobot is the shipping reference library. Mod-106 goes deep.
- **Reinforcement Learning (RL)** — PPO / SAC / TD3 as production baselines (Stable-Baselines3 / CleanRL / RLlib / Tianshou), offline RL on logged demonstrations (IQL / CQL / BCQ), model-based RL (DreamerV3), reward design discipline, LLM-generated rewards (Eureka). Mod-107 goes deep.
- **Robot Foundation Models and VLAs** — RT-1 / RT-2 / RT-X, OpenVLA, Octo, π₀ (Physical Intelligence), Isaac GR00T N1, RDT-1B as the current references. Mod-108 goes deep.

The three families are not alternatives — they are composed. A typical stack trains a VLA on web-scale and demonstration data, fine-tunes on in-house demonstrations with IL, and corrects residual error with RL in simulation. Mod-105 covers the sim-to-real program that holds this together.

### The policy's output contract

The policy emits a motion command — typically one of:

- **Joint-space position / velocity / torque** command (every joint, every control cycle).
- **Task-space / end-effector SE(3) target or twist**, often with a compliance / impedance spec.
- **Gripper command** (open / close, target width, target force).
- **Action-chunk** — a short horizon of future actions emitted in one inference pass (ACT and Diffusion Policy work this way).

The output has a **frame of reference**, a **control rate**, a **confidence**, and a published **range of validity** the controller and safety layer rely on.

## Layer 6 — Low-level controller

The controller is what the policy's output goes into. It is the real-time layer that drives the actuators at the hardware rate. The toolbox:

- **PID / joint-position / joint-velocity control** at the simple end — the ROS 2 `ros2_control` controllers (`joint_trajectory_controller`, `effort_controllers`, `position_controllers`).
- **Impedance / admittance control** — the controller renders the robot as a mass-spring-damper against the environment, used everywhere contact matters (manipulation, surgical, physical human-robot interaction).
- **Model Predictive Control (MPC)** — CasADi, Crocoddyl, OCS2 are the canonical open-source stacks. Nonlinear MPC on a dynamics model solved at tens to hundreds of Hz.
- **Whole-body QP controllers** for humanoids / legged robots — a quadratic program solved per-cycle over task hierarchies and contact constraints.

Working-depth control engineering (mod-102) is in scope; deep classical-controls research is out of scope and links to a future `robotics-controls-engineer` track. The important hand-off this role authors is **where the classical controller hands off to a learned policy**: residual-policy (the policy emits a correction on top of an MPC), warm-start (the policy proposes a trajectory the MPC refines), sampling-MPC + RL hybrids (the Dial-MPC family), and gain-scheduled impedance. Mod-102 and mod-110 revisit this.

## Layer 7 — Safety layer

Underneath the controller sits a **safety layer** that is not optional and is not negotiable. The ingredients:

- **Watchdog** — a heartbeat the control stack sends; its absence trips a fail-safe. Typical implementations: a hardware watchdog on the real-time MCU plus a software watchdog on the ROS 2 node graph.
- **Emergency stop (E-stop)** — both a hardware E-stop (a physical button wired into the actuator-drive enable line, Category 0 or Category 1 per ISO 13850) and a software E-stop (a topic / signal that drives the robot to a safe state).
- **Speed, force, and torque limits** — enforced below the controller, not by the policy. ISO/TS 15066 quantifies human-safe collision forces for collaborative robots and is the reference for the speed / force limits applied in industrial cobot deployments.
- **Workspace and joint-limit enforcement** — hard limits enforced at the controller layer, often reflected into the planner as a safety margin.
- **Fail-safe states** — a defined posture / configuration the robot enters on fault.
- **Distribution-shift / OOD detection** — a monitor on the policy input that flags when the perception / state-estimation distribution has shifted far from the training distribution, and triggers a degradation (slow down, request a human, enter a safe state). Robotics-specific evidence lives in mod-111.

The safety layer is where the role's authored evidence feeds the vertical-specific safety case (mod-111 and chapter 04 of this module). The layer's interface to the rest of the stack is both a **veto** (the safety layer can override every command above it) and a **monitor** (the safety layer's telemetry is a first-class input to fleet-ops in layer 9).

## Layer 8 — Deployment surface

The stack has to run on **on-board compute** at real-time, with an optional **cloud fallback** for compute-heavy work that does not sit in the control loop.

### On-board compute

- **NVIDIA Jetson Orin** (Orin Nano / Orin NX / AGX Orin) is the current reference embedded platform for ML-heavy robots; **Jetson Thor** is the Blackwell-architecture successor pitched at humanoid / robot foundation-model workloads. [Verify spec claims against NVIDIA's current product pages when authoring vertical designs.] <!-- needs-research: current Jetson Thor shipping status and headline TOPS/TFLOPS numbers from NVIDIA product page as of the authoring date -->
- **NVIDIA DRIVE** (DRIVE Orin, DRIVE Thor) is the reference automotive platform for AV workloads.
- Non-NVIDIA options exist per vertical (Qualcomm, Horizon Robotics, Ambarella in automotive / industrial; Intel + Xilinx / AMD in warehouse / industrial) — the engineering concerns are the same.

### Inference-engine stack

- **ONNX** as the model interchange format, exported from PyTorch via `torch.onnx` / `torch.export`.
- **TensorRT** for optimised inference on NVIDIA edge platforms; `torch.export` + `AOTInductor` as the PyTorch-native alternative.
- **Triton Inference Server** for off-robot or cloud-fallback inference.
- **ONNX Runtime** as the cross-platform baseline.

### Real-time

- **PREEMPT_RT Linux** patch set and `cyclictest` latency characterisation for the real-time kernel; isolated CPUs (`isolcpus`, `nohz_full`) for the control-loop cores; `SCHED_FIFO` / `SCHED_DEADLINE` for the real-time threads.
- **ROS 2 real-time patterns** — lock-free IPC, realtime-safe QoS profiles, memory pre-allocation (`rclcpp::StaticExecutor` + `TLSF` allocators). Mod-104 and mod-111 return to this.

### The cloud-fallback pattern

Not every robot workload fits on-board. A typical production split: the real-time control loop and a safety-critical policy run on-board; long-horizon LLM / VLM planning (SayCan-style), long-tail recovery, and offline fine-tuning run on a cloud-fallback. The **boundary** this role authors is: what has a hard-latency budget (on-board, never degrades), what has a soft-latency budget (cloud, degrades to a cached plan on disconnect), and what is offline (training, evaluation, replay).

## Layer 9 — Fleet-ops and monitoring

The robot in the field is not the end of the project — it is the start of the ops loop. What this layer carries:

- **Telemetry** — policy inputs / outputs, state-estimate covariance, safety-layer events, perception confidence, latency distributions, actuator currents, thermal, battery.
- **Dashboards** — per-robot and per-fleet views, typically on Grafana / Weights & Biases / an in-house equivalent.
- **Incident response** — paging on safety-layer trips, calibration-drift alarms, OOD detector fires, battery / thermal / actuator faults.
- **Release engineering** — canary a new policy on a subset of the fleet, measure, promote; rollback contract on regression. The **release contract** is what this role authors; the pipeline implementation belongs to `ai-infra-mlops` (25) and `ai-infra-ml-platform` (30).
- **Data return** — logged trajectories, demonstrations, and failure cases flow back into the demonstration-data program (mod-106) and the sim-to-real program (mod-105).

The *closed loop* across layers 1–9 is what distinguishes a research project from a production embodied-AI system. The role is accountable for the loop, not for any individual layer in isolation.

## The hand-off contracts by boundary

Every arrow in the diagram is a contract. This table is the one to internalise:

| Arrow | Produced by | Consumed by | Contract fixes |
|---|---|---|---|
| Sensor → State estimation | Hardware / drivers (mod-104 + a hardware peer) | Mod-103 state estimation | Timestamp, frame, intrinsics / extrinsics, latency distribution |
| Sensor → Perception | Hardware / drivers | CV peer (level 40) | Same as above |
| State estimation → Planner / Policy | Mod-103 | Mod-106 / 107 / 108 policies, planner | Pose + twist + covariance, map / scene representation, timestamp, confidence |
| Perception → Policy | CV peer | Mod-106 / 107 / 108 policies | Objects / grasps / keypoints / masks / VLM features, frame, latency, confidence |
| Planner → Policy | `senior-agentic-ai-engineer` / planner | Mod-108 VLA executor, IL / RL policy | Plan-step language condition, goal pose, sub-task label |
| Policy → Controller | Mod-106 / 107 / 108 | Mod-102 controller | Command type (joint / task-space / torque), frame, rate, valid range, confidence |
| Controller → Actuators | Mod-102 | Hardware / firmware (robotics-hardware peer, out-of-scope) | ROS 2 `ros2_control` interface, drive command, safety enable |
| Safety layer → every layer above | Mod-111 | All upper layers | Veto signal, speed / force limits, degradation state |
| Fleet-ops → Infra platform | Mod-112 contract | `ai-infra-mlops` / `ai-infra-ml-platform` | Release / canary / rollback contract, telemetry schema |
| Demonstration + logged trajectories → Data program | Fleet-ops (layer 9) | Mod-106 data program, mod-105 sim-to-real | Episode schema, failure-mode tags, licensing / consent |

Exercise 02 asks the engineer to draw this diagram for one chosen vertical and name every boundary explicitly.

## A worked micro-example — "pick a bottle off a cluttered shelf"

To make the layers concrete, trace one task through the stack:

1. **Layer 1** — Wrist RGBD at 30 Hz, overhead RGBD at 30 Hz, wrist 6-axis F/T at 1 kHz, joint encoders at 1 kHz, IMU on the base at 200 Hz. Hardware trigger ties cameras to the IMU edge; ROS 2 QoS `BEST_EFFORT`, depth 5 on image topics.
2. **Layer 2** — `robot_localization` EKF fuses IMU + joint-encoder-derived base velocity for base pose; forward kinematics on joint encoders gives end-effector pose; a short-horizon TSDF from the wrist RGBD gives a local workspace occupancy.
3. **Layer 3 (CV peer)** — Open-vocabulary object detector + 6-DoF pose estimator publishes `Bottle` with pose + confidence; grasp-proposal network (GraspNet-1Billion / AnyGrasp / Contact-GraspNet) publishes top-k grasps with SE(3) + confidence; a VLM publishes a scene-graph edge `(Bottle, on_shelf, Shelf_2)`.
4. **Layer 4** — LLM / VLM planner decomposes `"pick the water bottle"` into `[approach_shelf, grasp_bottle, retract]`.
5. **Layer 5** — VLA (OpenVLA / Octo / π₀ / in-house) conditioned on the language sub-task + perception bundle + state estimate emits an action chunk at 10–30 Hz; the chunk is a short horizon of end-effector pose + gripper commands.
6. **Layer 6** — A task-space impedance controller at 500–1000 Hz tracks the policy's target with a compliance profile; a compliant finger closure is torque-limited.
7. **Layer 7** — Safety layer enforces speed cap (ISO/TS 15066 collaborative-ops in this hypothetical), workspace envelope, F/T threshold on collision; distribution-shift monitor fires if the scene embedding leaves the training distribution.
8. **Layer 8** — All of the above runs on a Jetson AGX Orin on-board; the long-horizon planner runs on a cloud-fallback with a cached plan for disconnects.
9. **Layer 9** — Telemetry back to Grafana; the grasp attempt (with success label) feeds the demonstration-data program; a canary comparison vs. the previous policy gates promotion.

Every one of those nine steps is a place a bug can live, and every one has a peer the role coordinates with. Chapter 03 picks up the classical-robotics vocabulary that the controller + planner layers assume.

## Summary

- The production embodied-AI stack is **nine layers**: sensor array; state estimation; perception (CV peer); high-level planner (classical or agentic); policy (IL / RL / VLA); low-level controller; safety layer; deployment surface; fleet-ops.
- Every arrow between layers is a **contract**: a message schema, a frame, a rate, a latency budget, a confidence / degradation story. This role authors the contracts; peers implement the layers on either side.
- The **safety layer is a veto**, not a filter. The engineering obligation is that policy and controller errors cannot propagate past it.
- The **deployment surface** is on-board compute at real-time, with a cloud-fallback for non-real-time work. The role authors the latency-budget partition.
- **Fleet-ops closes the loop** — logged data, failure cases, and canary measurements flow back into the data program and the release gate.

Exercise 02 is the chapter-level artefact: a block diagram for one chosen vertical with every box, every arrow, and every hand-off contract named.
