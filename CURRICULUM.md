# Robotics ML Engineer Curriculum

<!-- aicg:orientation:start -->
> **Start here:** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md). Where this role sits relative to the model, what it owns, and who it works with across the sibling curricula.
<!-- aicg:orientation:end -->

**Role level:** 40 (staff-altitude deep specialist — ML Engineering family)
**Planned scope:** 12 modules + 3 projects, 341 hours (186h modules + 155h projects)
**Source of truth:** [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json)

## Overview

The Robotics ML Engineer at level 40 is the staff-altitude deep embodied-AI specialist in the ML Engineering family. The role is hired across humanoid robotics (Figure, Apptronik, Agility, Tesla Optimus, 1X, NEURA, Persona, Boston Dynamics, Unitree), robot-foundation-model labs (Physical Intelligence, Skild AI, NVIDIA GR00T, Scaled Foundations, Google DeepMind RT-X, Toyota Research Institute), mobile manipulation (Hello Robot, Covariant, Dexterity), autonomous vehicles (Waymo, Zoox, Aurora, Nuro), surgical robotics (Intuitive Surgical, Medtronic Hugo, CMR Surgical), industrial automation and warehouse robotics (ABB, KUKA, Fanuc, Amazon Robotics, Symbotic), and agricultural / aerial / defense robotics (Blue River, Skydio, Shield AI, Anduril). Across every vertical it owns the same shape of work: the embodied-AI stack architecture (perception → state estimation → policy → control), imitation and reinforcement learning at production rigour, robot foundation models and VLA fine-tune, sim-to-real engineering at scale, robotics-specific data programs, manipulation and locomotion at production depth, deployment to real robot hardware under real-time and safety constraints, and the staff-scope robotics-ML program leadership that coordinates the peer tracks the organisation depends on.

Postings for this packet were deferred — see [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) `Status` section. The first autonomous `aicg org research` cycle will populate the posting evidence and either confirm the module topology or propose adjustments via `.aicg/curriculum-plan-delta.json`.

## Ownership Rule

Assign primary coverage to the lowest-level role that genuinely requires the skill. Higher-level tracks link to that owner unless additional depth, architectural context, or leadership scope is required. This role defers:

- **Down** to [`senior-ml-engineer-learning`](../senior-ml-engineer-learning) (level 30) for single-team ML engineering, to [`ml-engineer-learning`](../ml-engineer-learning) (level 20) for ML / PyTorch fundamentals, to [`ai-infra-junior-engineer-learning`](../ai-infra-junior-engineer-learning) (level 10) for engineering-craft prerequisites.
- **Sideways at same level** to [`computer-vision-engineer-learning`](../computer-vision-engineer-learning) (peer, level 40) for deep CV depth (consumed, not re-taught); to [`staff-ml-engineer-learning`](../staff-ml-engineer-learning) (level 40, generalist ladder counterpart); to [`senior-agentic-ai-engineer-learning`](../senior-agentic-ai-engineer-learning) (level 40) for agent-of-agents orchestration above a robot policy; to [`ai-infra-senior-architect-learning`](../ai-infra-senior-architect-learning) (level 40); to [`ai-infra-team-lead-learning`](../ai-infra-team-lead-learning) (level 40, engineering-manager path).
- **Sideways at lower level** to [`training-pipeline-engineer-learning`](../training-pipeline-engineer-learning) (peer, level 25) for distributed-training platform engineering; to [`ai-infra-performance-learning`](../ai-infra-performance-learning) (peer, level 30) for deep CUDA-kernel / fused-op / TensorRT-plugin depth; to [`fine-tuning-engineer-learning`](../fine-tuning-engineer-learning) (peer, level 30) for the deep VLA / diffusion-policy post-training stack; to [`model-evaluation-engineer-learning`](../model-evaluation-engineer-learning) (peer, level 30) for benchmark / statistical / calibration methodology; to [`ai-eval-engineer-learning`](../ai-eval-engineer-learning) (peer, level 30) for the application-layer agent-loop evaluation harness; to [`nlp-engineer-learning`](../nlp-engineer-learning) (peer, level 30) for the language side of the VLA contract.
- **Sideways to governance / security** to [`ai-risk-engineer-learning`](../ai-risk-engineer-learning) (peer, level 25) for the engineering craft of AI risk and to [`ai-infra-security-learning`](../ai-infra-security-learning) (level 35) for deep ML/AI security at platform scale.
- **Up** to [`principal-ml-engineer-learning`](../principal-ml-engineer-learning) (level 50) for org- and industry-wide ML technical direction.
- **Out of scope** to classical robotics-controls / motion-planning engineering beyond the working-depth MPC / impedance baseline (future `robotics-controls-engineer` track), to robotics-hardware engineering (future `robotics-hardware-engineer` track), and to functional-safety-practitioner leadership (full ISO 10218 / IEC 61508 safety-case authoring and full FDA RASD submission authoring — this role authors the ML-engineering slice of the evidence but does not lead the certification program).

## Module Plan

| Module | Title | Hours | Status |
|---|---|---|---|
| [mod-101](lessons/mod-101-robotics-ml-role-and-embodied-ai-stack) | The Robotics ML Engineer Role and the Embodied-AI Stack Architecture at Staff Altitude | 10 | planned |
| [mod-102](lessons/mod-102-robot-kinematics-dynamics-control-foundations) | Robot Kinematics, Dynamics, and Control at Engineering Depth | 14 | planned |
| [mod-103](lessons/mod-103-robotics-perception-and-state-estimation) | Robotics Perception, State Estimation, and Sensor Fusion | 12 | planned |
| [mod-104](lessons/mod-104-ros2-and-robotics-simulation-stack) | ROS 2 and the Robotics Simulation / Developer Stack | 14 | planned |
| [mod-105](lessons/mod-105-sim-to-real-and-synthetic-data-programs) | Sim-to-Real Transfer and Robotics Synthetic-Data Programs | 18 | planned |
| [mod-106](lessons/mod-106-imitation-learning-and-demonstration-programs) | Imitation Learning and Demonstration-Data Programs | 20 | planned |
| [mod-107](lessons/mod-107-reinforcement-learning-for-robots) | Reinforcement Learning for Robots at Production Rigour | 20 | planned |
| [mod-108](lessons/mod-108-robot-foundation-models-and-vla) | Robot Foundation Models and Vision-Language-Action (VLA) Models | 20 | planned |
| [mod-109](lessons/mod-109-manipulation-at-production-depth) | Manipulation at Production Depth — Grasping, Dexterous, Bimanual, Tactile | 16 | planned |
| [mod-110](lessons/mod-110-locomotion-and-whole-body-control) | Locomotion and Whole-Body Control — Quadrupeds, Bipeds, Humanoids | 14 | planned |
| [mod-111](lessons/mod-111-deployment-and-robot-safety-engineering) | Deployment to Robot Hardware and the Robot Safety Case | 16 | planned |
| [mod-112](lessons/mod-112-staff-scope-robotics-ml-program-leadership) | Staff-Scope Robotics ML Program Leadership and Communication | 12 | planned |
| | **Total module hours** | **186** | |

## Project Plan

| Project | Title | Hours | Status |
|---|---|---|---|
| [project-101](projects/project-101-sim-trained-robot-learning-stack) | Sim-Trained Robot Learning Stack — Imitation + Reinforcement + Sim-to-Real | 45 | planned |
| [project-102](projects/project-102-vla-fine-tune-and-safe-deploy) | Robot Foundation-Model Fine-Tune and Safety-Guarded Deployment | 50 | planned |
| [project-103](projects/project-103-end-to-end-vertical-robotics-system) | End-to-End Vertical Robotics System for One Regulated Deployment | 60 | planned |
| | **Total project hours** | **155** | |

## Per-module summaries

### [mod-101 — The Robotics ML Engineer Role and the Embodied-AI Stack Architecture at Staff Altitude](lessons/mod-101-robotics-ml-role-and-embodied-ai-stack) (10h)

Positions the role on the level ladder, diagrams the production embodied-AI stack end-to-end (sensor array → calibration + time-sync → state estimation → perception layer owned by CV peer → high-level planner → policy → low-level controller → safety layer → deployment → fleet-ops + monitoring), and names the hand-off contracts to every peer and downstream team. Cites Lynch & Park *Modern Robotics* and Siciliano *Robotics: Modelling, Planning and Control* as the shared classical-robotics vocabulary the role stays fluent in across humanoid / mobile-manipulation / AV / surgical / industrial / warehouse / aerial verticals. Sets the paper-reading cadence that mod-112 operationalises.

### [mod-102 — Robot Kinematics, Dynamics, and Control at Engineering Depth](lessons/mod-102-robot-kinematics-dynamics-control-foundations) (14h)

Forward / inverse kinematics (DH + product-of-exponentials / screw-theory), Lagrangian + Newton-Euler dynamics, manipulator Jacobians, task-space / operational-space + impedance / admittance control, MPC with CasADi + Crocoddyl + OCS2, working-depth whole-body-QP controllers, Drake contact simulation, MoveIt manipulation planning. Reads Lynch & Park chapters 6-13 and Murray-Li-Sastry chapters 2-4. Authors the control-stack hand-off contract — where classical control hands off to learned policies via residual-policy, hybrid sampling-MPC + RL (Dial-MPC family), and warm-start.

### [mod-103 — Robotics Perception, State Estimation, and Sensor Fusion](lessons/mod-103-robotics-perception-and-state-estimation) (12h)

Bayes-filter stack (EKF / UKF / particle filter), VIO (ORB-SLAM3) + metric-semantic SLAM (Kimera), 2D/3D LiDAR SLAM (Cartographer / RTAB-Map), multi-modal sensor fusion (RGB / depth / LiDAR / IMU / tactile / force-torque / joint-encoder) with explicit calibration + time-sync + latency budgets. Consumes the deep CV perception layer authored by [`computer-vision-engineer-learning`](../computer-vision-engineer-learning) (peer, level 40) via a published perception-contract (bounding boxes / masks / grasps / keypoints / scene graphs) and authors the state-estimation output contract mod-106 / 107 / 108 policies consume.

### [mod-104 — ROS 2 and the Robotics Simulation / Developer Stack](lessons/mod-104-ros2-and-robotics-simulation-stack) (14h)

ROS 2 topology (DDS, QoS, lifecycle nodes, actions, services, `ros2_control`), MoveIt 2 and Nav2, Gazebo + Isaac Sim / Isaac Lab as the dual-simulator standard, NVIDIA Isaac ROS accelerated GEMs, URDF / SDF / USD robot descriptions, a parameterised digital-twin of one real robot, the Isaac Lab Gym-wrapper path for RL training and the Gazebo validation-time path. Cites the boundary to mod-111 on real-time ROS 2 (preempt_rt) and to mod-105 on the sim-to-real program.

### [mod-105 — Sim-to-Real Transfer and Robotics Synthetic-Data Programs](lessons/mod-105-sim-to-real-and-synthetic-data-programs) (18h)

Domain randomization (Tobin et al.) + the Zhao et al. sim-to-real survey; sysID + residual-policy correction; massively-parallel RL on MuJoCo MJX and Isaac Lab; simulator-choice matrix (MuJoCo / Isaac / Gazebo / PyBullet / RoboSuite / OmniGibson / Habitat); scaled manipulation benchmarks (ManiSkill, RoboCasa, OmniGibson, BEHAVIOR-1K, RLBench, LIBERO, COLOSSEUM); the sim-to-real transfer evaluation discipline with held-out real tasks + perturbation-robustness + generalisation-gap reporting.

### [mod-106 — Imitation Learning and Demonstration-Data Programs](lessons/mod-106-imitation-learning-and-demonstration-programs) (20h)

Behavioral cloning, DAgger, Action Chunking Transformer (ACT) + ALOHA, Mobile ALOHA, ALOHA Unleashed, Diffusion Policy, Universal Manipulation Interface (UMI); open datasets (DROID, BridgeData V2, RoboSet) + inter-operator agreement + adjudication + failure-mode catalog; Hugging Face LeRobot as the shipping reference library; the IL-recipe standard across teams. Deep post-training (RLHF / DPO on preferences, large-scale PEFT) linked to [`fine-tuning-engineer-learning`](../fine-tuning-engineer-learning) (peer, level 30); visual-encoder choice coordinated with [`computer-vision-engineer-learning`](../computer-vision-engineer-learning) (peer, level 40).

### [mod-107 — Reinforcement Learning for Robots at Production Rigour](lessons/mod-107-reinforcement-learning-for-robots) (20h)

Sutton & Barto chapters 1-8 at engineer depth; PPO / SAC / TD3 production baselines (Stable-Baselines3 / CleanRL / RLlib / Tianshou); offline RL (IQL / CQL / BCQ) on logged demonstrations; model-based RL (DreamerV3 + the world-models line); reward design discipline + LLM-generated rewards (Eureka); benchmarks against MetaWorld / ManiSkill / HumanoidBench / LocoMuJoCo / dm_control continuous-control suite; the organisation's RL algorithm-library + reporting standard (seeds, Wilson CIs, ablations). Distributed-training platform ownership linked to [`training-pipeline-engineer-learning`](../training-pipeline-engineer-learning) (peer, level 25).

### [mod-108 — Robot Foundation Models and Vision-Language-Action (VLA) Models](lessons/mod-108-robot-foundation-models-and-vla) (20h)

RT-1 / RT-2 / RT-X foundational reads; OpenVLA fine-tune on Open X-Embodiment with transfer to a new embodiment; Octo generalist policy walkthrough; π₀ (Physical Intelligence) flow-matching VLA walkthrough; NVIDIA Isaac GR00T N1 humanoid foundation-model walkthrough; RDT-1B bimanual diffusion VLA; pretrained visual-encoder standard (DINOv2, SigLIP, R3M, VIP, Voltron, MVP); language-grounded planning (SayCan, Code-as-Policies, ReKep) composed with a VLA executor; VLA evaluation plan (Open X-Embodiment eval + task-specific held-out suite). Deep VLA post-training linked to [`fine-tuning-engineer-learning`](../fine-tuning-engineer-learning); language-side to [`nlp-engineer-learning`](../nlp-engineer-learning); agentic VLA orchestration to [`senior-agentic-ai-engineer-learning`](../senior-agentic-ai-engineer-learning); app-layer eval to [`ai-eval-engineer-learning`](../ai-eval-engineer-learning).

### [mod-109 — Manipulation at Production Depth — Grasping, Dexterous, Bimanual, Tactile](lessons/mod-109-manipulation-at-production-depth) (16h)

6-DoF grasp planning (Dex-Net 2.0 / 4.0, GraspNet-1Billion, AnyGrasp, Contact-GraspNet) with RGBD / point-cloud / tactile variants; Transporter Networks for pick-and-place; dexterous and bimanual manipulation (ACT + ALOHA Unleashed); tactile-guided and force-feedback manipulation at working depth; benchmarks on ManiSkill / RoboSuite / LIBERO / COLOSSEUM with explicit generalisation-gap reporting. Deep tactile-sensing hardware depth linked out to a future `robotics-hardware-engineer` track.

### [mod-110 — Locomotion and Whole-Body Control — Quadrupeds, Bipeds, Humanoids](lessons/mod-110-locomotion-and-whole-body-control) (14h)

Quadruped locomotion (RMA, Walk These Ways, Isaac Gym legged-gym); bipedal locomotion (Cassie sim-to-real, Berkeley Humanoid); humanoid whole-body control (H2O / OmniH2O motion retargeting from AMASS, Expressive Whole-Body Control) with massively-parallel Isaac Lab training; classical MPC baselines (OCS2 + Crocoddyl + whole-body QP) composed with learned policies via warm-start / residual-policy / sampling-MPC + RL (Dial-MPC) hybrids; locomotion reporting standard (energy efficiency, stability margins, disturbance rejection, terrain diversity).

### [mod-111 — Deployment to Robot Hardware and the Robot Safety Case](lessons/mod-111-deployment-and-robot-safety-engineering) (16h)

Control-loop-safe inference (ONNX / TensorRT / Triton / torch.export + AOTInductor) on Jetson Orin / Thor + NVIDIA DRIVE reference platforms; ROS 2 real-time patterns (preempt_rt, realtime QoS, isolated CPUs, lock-free IPC); watchdog + emergency-stop + fail-safe architectures; the robot safety case per vertical (ISO 10218-1/2 + ISO/TS 15066 + ANSI R15.06 + R15.08 for industrial + mobile robots; ISO 13482 for personal-care / humanoid-in-consumer; IEC 61508 + IEC 62443; EU Machinery Regulation 2023/1230 + EU AI Act Annex III safety-component; ISO 22737 + ISO 21448 + ISO 26262 for low-speed AV + AV; FDA RASD guidance for surgical robots). Deep kernel-authoring linked to [`ai-infra-performance-learning`](../ai-infra-performance-learning) (peer, level 30); functional-safety-practitioner leadership and regulatory-affairs leadership linked out.

### [mod-112 — Staff-Scope Robotics ML Program Leadership and Communication](lessons/mod-112-staff-scope-robotics-ml-program-leadership) (12h)

Multi-team robotics-ML roadmap, build-vs-adopt call on robot foundation models vs. in-house training (RT-X / OpenVLA / Octo / π₀ / GR00T), simulation platforms (Isaac / MuJoCo / Gazebo), teleoperation rigs (ALOHA / UMI / Mobile ALOHA), and the data program; RSS / CoRL / ICRA / IROS / NeurIPS / ICLR paper-reading cadence; cross-audience briefing templates (product / infra / safety / regulator / exec); portfolio-scope robot-risk register using Weights & Biases / MLflow aligned to EU AI Act Annex III + EU Machinery Regulation; mentorship + promotion rubric for L25-L30 robotics / ML engineers.

## Per-project summaries

### [project-101 — Sim-Trained Robot Learning Stack](projects/project-101-sim-trained-robot-learning-stack) (45h)

One embodied task end-to-end in simulation (quadruped traversal, single-arm pick-and-place, ALOHA-style bimanual, humanoid reach-grasp-place). Integrates mod-102 (classical MPC baseline), mod-104 (ROS 2 + Isaac Sim / MuJoCo MJX stack), mod-105 (DR + sysID + residual policy + sim-to-real transfer eval), mod-106 (ACT / Diffusion Policy baseline), mod-107 (PPO / SAC with DR). Deliverable: training code, reporting notebook with success-rate + perturbation-robustness + task-generalisation (Wilson CIs, seed bars), trained-policy ONNX / TensorRT export, demo video, sim-to-real plan, hand-off note to peer tracks.

### [project-102 — Robot Foundation-Model Fine-Tune and Safety-Guarded Deployment](projects/project-102-vla-fine-tune-and-safe-deploy) (50h)

One VLA surface (OpenVLA on Open X-Embodiment, Octo generalist fine-tune, π₀ dexterous fine-tune, or Isaac GR00T N1 humanoid fine-tune) composed with the pretrained visual-encoder standard (DINOv2 / SigLIP or robotics-specific R3M / VIP / Voltron / MVP), a language-grounded planner (SayCan / Code-as-Policies / ReKep), the VLA evaluation plan, and an edge-deployment slice on Jetson with the control-loop-safe inference latency budget met and a watchdog + emergency-stop + fail-safe architecture wrapped around it. Integrates mod-103, 105, 108, 111, 112.

### [project-103 — End-to-End Vertical Robotics System](projects/project-103-end-to-end-vertical-robotics-system) (60h)

One regulated vertical end-to-end (humanoid under ISO 13482 + EU Machinery + EU AI Act; industrial / warehouse under ISO 10218 + ISO/TS 15066 + ANSI R15.06 / R15.08; surgical under FDA RASD; low-speed AV under ISO 22737 + ISO 21448 + ISO 26262). Composes mod-101 (stack architecture), mod-102 (control + MPC), mod-103 (perception + state estimation), mod-104 (ROS 2 + sim), mod-105 (sim-to-real + synthetic data), one of mod-106/107/108 (IL / RL / VLA), one of mod-109/110 (manipulation / locomotion), mod-111 (deployment + safety-case ML slice), mod-112 (program framing). Deliverable: full-artefact folder, two-page executive summary, delegation contract naming every peer the role depends on.
