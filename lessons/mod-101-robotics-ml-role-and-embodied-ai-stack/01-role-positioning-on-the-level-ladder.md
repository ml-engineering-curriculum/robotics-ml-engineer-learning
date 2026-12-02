# Role Positioning on the Level Ladder

## Motivation

"Robotics ML Engineer" is a title that different companies use to mean very different things. Some mean *the person who fine-tunes a VLA*; some mean *the person who owns the perception → control loop on the real robot*; some mean *the person who writes the ROS 2 node that runs an ONNX model*. In practice, the staff-altitude (level 40) version of this role owns a specific slice of the stack, defers a specific set of things to specific peers, and is held to a specific altitude of judgment above the single-team senior ML engineer below it. This chapter pins that slice down so the rest of the module is anchored.

Every subsequent module (102–112) is scoped on the assumption that the reader has internalised this positioning. If a topic is covered deeply here, it is because no peer owns it. If a topic is referenced but deferred, it is because the ownership rule assigns it to a lower-level or peer role and this role consumes it via a published contract.

## The four questions this chapter answers

1. **What does this role own that `senior-ml-engineer` (level 30) does not?**
2. **What does this role share the floor with at level 40?** — `computer-vision-engineer`, `staff-ml-engineer`, `senior-agentic-ai-engineer`, the two level-40 infra peers.
3. **What does this role defer to lower-level peers** (`training-pipeline-engineer`, `ai-infra-performance`, `fine-tuning-engineer`, `model-evaluation-engineer`, `ai-eval-engineer`, `nlp-engineer`, `ai-risk-engineer`), and what does it defer **up** to `principal-ml-engineer` (level 50)?
4. **What is explicitly out of scope** even though it looks adjacent — classical robotics-controls, robotics-hardware engineering, functional-safety-practitioner leadership?

The curriculum-level answers are codified in [`CURRICULUM.md`](../../CURRICULUM.md#ownership-rule) and [`PREREQUISITES.md`](../../PREREQUISITES.md). This chapter puts them in the engineer's hands as working vocabulary, not org-chart diagrams.

## Core concepts

### The level ladder in the ML Engineering family

The track sits in the ML Engineering family at level 40 — a staff-altitude **deep specialist**, not a staff generalist. The ladder below and above is:

| Level | Role | Scope |
|---|---|---|
| 10 | `ai-infra-junior-engineer` | Engineering craft — Linux, Git, Python, HTTP, packaging |
| 20 | `ml-engineer` | Classical ML and PyTorch fundamentals, training-loop basics |
| 30 | `senior-ml-engineer` | Single-team production ML: training loop, registry, one-model reliability, single-A/B |
| **40** | **`robotics-ml-engineer`** (this track) | **Embodied-AI stack at staff altitude — perception → state estimation → policy → control → safety → deployment** |
| 40 (peer) | `computer-vision-engineer` | Deep CV at staff altitude — backbones, detection / segmentation / tracking, 3D vision, VLM |
| 40 (peer) | `staff-ml-engineer` | Generalist staff-ladder counterpart — portfolio of ML surfaces, not one embodied vertical |
| 40 (peer) | `senior-agentic-ai-engineer` | Agent-of-agents orchestration above a robot policy |
| 40 (peer) | `ai-infra-senior-architect` | Platform architecture |
| 40 (peer) | `ai-infra-team-lead` | Engineering-manager path at the same altitude |
| 50 | `principal-ml-engineer` | Org- and industry-wide ML technical direction |

The lower-level peers this role depends on but does **not** own are also fixed: `training-pipeline-engineer` (25), `ai-infra-performance` (30), `fine-tuning-engineer` (30), `model-evaluation-engineer` (30), `ai-eval-engineer` (30), `nlp-engineer` (30), `ai-risk-engineer` (25), `ai-infra-mlops` (25), `ai-infra-ml-platform` (30), `ai-infra-security` (35).

### What this role owns vs. what `senior-ml-engineer` already owns

The senior ML engineer at level 30 is assumed as a prerequisite. That role is fluent in a production training loop, model packaging, a model registry, experiment-tracking tools (W&B / MLflow), and one-model reliability. **This track does not re-teach any of that.** What it adds on top is the embodied-AI shape:

- **Sensor-to-action loop**, not request-to-response — the model has to run inside a control loop at tens to hundreds of Hz with a hard latency budget, not a batch inference endpoint.
- **A real-world state the model has to estimate**, not a pre-computed feature vector — the input to the policy comes out of calibration, time-sync, VIO / SLAM, and sensor fusion the engineer has to understand.
- **A controller and a safety layer underneath the model**, not a product surface — the policy output is a motion command interpreted by a low-level controller behind a watchdog, an E-stop, and speed / force limits.
- **Sim-to-real as a first-class program**, not an offline benchmark — the engineer owns the DR + sysID + residual-policy evidence that a sim-trained policy transfers to the real robot.
- **Demonstration data and teleoperation rigs as a first-class program**, not a labeling pipeline — ALOHA / UMI / Mobile ALOHA rigs, inter-operator agreement, adjudication, failure-mode catalogs.
- **Robot foundation models and VLA fine-tune** — RT-X / OpenVLA / Octo / π₀ / Isaac GR00T as the current frontier the role evaluates, fine-tunes, and composes with planners and controllers.
- **Deployment to real robot hardware** under real-time and safety constraints — Jetson Orin / Thor, preempt_rt, ONNX / TensorRT, watchdog + E-stop + speed / force limiting, and the vertical-specific safety case.

If a task does not touch any of those, the senior ML engineer owns it. If a task touches one of those, this role owns it.

### What this role does **not** own at the same level

Three peer tracks sit at the same altitude and consume / produce complementary artefacts:

- **`computer-vision-engineer` (peer, level 40)** owns deep CV depth — backbones (ResNet / ViT / ConvNeXt / DINOv2 / SigLIP), 2D detection and segmentation and tracking, 3D vision (depth, point clouds, NeRF / Gaussian Splatting), VLM internals, generative vision, and CV compression / edge deploy at staff altitude. This role **consumes** that depth via a published perception-contract (bounding boxes, masks, grasps, keypoints, scene graphs, VLM outputs) and authors the robotics-specific perception slice on top: state estimation, VIO / SLAM, tactile + proprioception fusion. Pretrained visual-encoder choice for the policy is a **joint call** with this peer (chapter 02 names it in the stack diagram; mod-108 and mod-109 return to it).
- **`staff-ml-engineer` (peer, level 40)** is the generalist-ladder counterpart. Both are staff-altitude, but the generalist covers a portfolio of ML surfaces breadth-first; the robotics-ML engineer covers one embodied vertical depth-first. Both have to be fluent in staff-altitude program framing (mod-112), but the depth is non-overlapping.
- **`senior-agentic-ai-engineer` (peer, level 40)** owns agent-of-agents orchestration. When a robot is driven from a high-level LLM / VLM planner that calls a VLA executor, the planner above belongs to the agentic peer; the policy / control / embodied-AI layer belongs here. The contract between them is the plan-step → policy-input hand-off (SayCan, Code-as-Policies, ReKep patterns in mod-108).

### What this role defers down to lower-level peers

The ownership rule — *assign primary coverage to the lowest-level role that genuinely requires the skill* — means this role does not re-teach what a lower-level peer teaches primarily. The deferral set:

- **Distributed-training platform** (FSDP / DeepSpeed / Megatron / TorchTitan, cluster orchestration) → `training-pipeline-engineer` (25). This role authors the robotics training-job **contract** (what the policy expects as input / output, what artefacts come out, what evaluation is gated on); the peer builds the platform.
- **Deep CUDA kernels, fused ops, CUDA graphs, TensorRT plugins** → `ai-infra-performance` (30). This role does **working-depth** compression + edge deploy in mod-111 (ONNX export, TensorRT engine build, latency budget verification) and links deep kernel authoring out.
- **Full VLA / diffusion-policy post-training stack** (SFT / PEFT / LoRA / RLHF / DPO recipe engineering) → `fine-tuning-engineer` (30). This role makes the **staff-altitude architectural call** on which VLA to adopt (mod-108) and composes the pretrained visual-encoder standard (mod-106); deep recipes link out.
- **Benchmark / statistical / judge-vs-human calibration methodology** → `model-evaluation-engineer` (30). This role **uses** the methodology (Wilson CIs, seed bars, bootstrap CIs, ablations) across mod-105 / 107 / 108 / 109 / 110; the methodology-of-methodology links out.
- **Application-layer agent-loop evaluation** (traces, judges, eval-gated CI/CD, online eval for a VLA embedded in a product surface) → `ai-eval-engineer` (30). Hand-off in mod-108 + mod-112.
- **NLP / language side of the VLA language contract** → `nlp-engineer` (30). Vision + action live here; language links out.
- **AI-risk engineering** (red-team programs, adversarial-ML engineering, fairness, privacy, guardrails) at program scope → `ai-risk-engineer` (25). Robotics-specific fail-safe + distribution-shift evidence lives in mod-111; deep governance program engineering links out.
- **ML/AI security at platform scale** (model-extraction defence at the edge, telemetry integrity, MLSecOps for robot fleets) → `ai-infra-security` (35). Robotics-specific telemetry / adversarial robustness lives here at working depth; platform-scale links out.
- **MLOps pipeline implementation** (CI/CD, registry, deployment gates) → `ai-infra-mlops` (25) + `ai-infra-ml-platform` (30). This role authors the robot-model release / canary / rollback **contract**; peers implement.

### What this role defers up to `principal-ml-engineer` (level 50)

Org- and industry-wide ML technical direction, multi-year robotics-ML platform strategy, and board-level framing belong to the principal level. This role operates at **staff** altitude — a multi-team roadmap for the robotics-ML program (mod-112), not an industry-wide direction.

### What is explicitly out of scope

Three bodies of work look adjacent but are not in this role's scope:

- **Classical robotics-controls / motion-planning engineering beyond the working-depth MPC / impedance baseline** — mod-102 covers the working depth; the deep classical-controls stack (nonlinear MPC implementation research, trajectory optimization internals, deep whole-body QP solver engineering) belongs to a `robotics-controls-engineer` track. This role composes those as a baseline and hands off to learned policies via residual-policy, warm-start, and sampling-MPC + RL hybrids.
- **Robotics-hardware engineering** — mechanical, electrical, firmware beyond ROS 2 nodes; actuator bringup; series-elastic-actuator (SEA) tuning; torque-control stack. The policy / learning side lives here; the hardware-bringup side belongs to a `robotics-hardware-engineer` track.
- **Functional-safety-practitioner leadership and regulatory-affairs leadership** — full ISO 10218 / IEC 61508 safety-case authoring; full FDA RASD submission authoring; EU-Machinery conformity assessment leadership. This role authors the **ML-engineering slice** of the evidence (mod-111) but does not lead the certification program.

## Concrete examples

### Example 1 — an incoming request that belongs here

> *"Our pick success rate on the new SKU set dropped from 94% to 71% after we swapped the gripper. Investigate and propose a fix."*

This is a robotics-ML request. The engineer has to look at the perception contract (did the grasp proposal change for the new finger geometry?), the policy (was the policy trained with a different gripper width in simulation — a sim-to-real gap?), the controller (is the force / impedance gain tuned to the new finger compliance?), and the safety layer (are speed / force limits clipping the new grasp?). Fixing it may involve regenerating grasp data with the new finger, adding domain randomization over gripper width, or an adapter / residual-policy on top of an existing VLA. All of that is in-scope for this role.

### Example 2 — an incoming request that belongs to a peer

> *"The language model we use for high-level task planning is hallucinating tool names when it decomposes `clean up the kitchen`. Can you fix the planner?"*

The planner above the robot — the SayCan / Code-as-Policies / ReKep-style LLM layer — is owned by `senior-agentic-ai-engineer` on the agentic ladder, with the language side owned by `nlp-engineer`. This role owns the **contract** at the plan-step → policy-input boundary (what the policy expects as a language condition, what the policy can and cannot do). The planner fix itself defers.

### Example 3 — an incoming request that belongs to a lower-level peer

> *"Our policy fine-tune on 128 GPUs is at 32% MFU. Please optimise the training throughput."*

Distributed-training platform engineering is `training-pipeline-engineer` scope at level 25. This role owns the **training-job contract** (data layout, checkpoint format, gradient-accumulation expectations, evaluation hooks) but the platform-side throughput work defers.

### Example 4 — an incoming request that belongs to the role above

> *"The company is about to commit a three-year, cross-business-unit robotics-ML platform strategy. We need an industry-wide positioning memo to present to the board."*

Industry-wide positioning is `principal-ml-engineer` scope at level 50. This role contributes the staff-altitude technical substance (the build-vs-adopt call on VLAs and simulators from mod-112, the vertical-breadth map from chapter 04) but the industry-wide memo authorship defers up.

## The deferral contract as a working tool

The point of writing the ownership rule down is **not** org-chart hygiene; it is to give the engineer a tool they can reach for in a design review, a sprint plan, or a cross-team roadmap. The contract looks like this in practice:

- **When scoping a project**, name every peer the project will depend on and every peer who will depend on this project's output. The project-103 deliverable requires a one-page delegation contract on exactly that pattern.
- **When reviewing a design**, flag any artefact that is being produced in-house that a peer track is primarily responsible for. The cost of re-implementing a classifier the CV peer already has as a published backbone is paid in every quarterly planning cycle.
- **When mentoring a level-25 / 30 engineer who is growing into the role**, use the ownership rule as the rubric for *what they have to grow into*: from "I can train a model" (L20) to "I can run a production ML service" (L30) to "I own the embodied-AI stack for one vertical" (L40).

Exercise 01 operationalises this contract in a concrete artefact the engineer will keep updated through the rest of the track.

## Summary

- The Robotics ML Engineer at level 40 is a **staff-altitude deep specialist** in the ML Engineering family, not a staff generalist. The embodied-AI stack — perception → state estimation → policy → control → safety → deployment — is what this role owns and what no peer owns.
- **Up** to senior ML engineer at 30: adds the sensor-to-action loop, real-world state estimation, controller + safety layer, sim-to-real as a program, demonstration-data programs, robot foundation models / VLA, and deployment-to-hardware at real-time and safety constraints.
- **Sideways at 40**: defers to the computer-vision peer for deep CV depth (consumed via a perception contract), to the staff-ML-engineer generalist for breadth over a portfolio of ML surfaces, and to the agentic peer for the planner above the policy.
- **Down** to lower-level peers: defers distributed-training platform, deep CUDA kernels, deep VLA post-training recipes, benchmark methodology, app-layer eval, NLP, AI risk, ML/AI security, and MLOps pipeline implementation — while authoring the **contracts** at each boundary.
- **Up** to principal ML engineer at 50: defers industry-wide ML direction.
- **Out of scope**: deep classical controls, robotics hardware, functional-safety-practitioner and regulatory-affairs leadership.

Chapter 02 picks up from here and diagrams the stack this ownership rule applies to — box by box, with the hand-off contracts named at every boundary.
