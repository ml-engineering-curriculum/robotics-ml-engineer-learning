# mod-107-reinforcement-learning-for-robots: Reinforcement Learning for Robots at Production Rigour

**Estimated effort:** 20 hours

## What this module does

Mod-106 shipped the imitation-learning program: the decision rubric, the ACT + ALOHA bimanual recipe, Diffusion Policy for single-arm dexterous visuomotor tasks, the teleoperation and demonstration-collection program, the LeRobot dataset-versioning convention, and the robotics-specific visual-encoder standard. That program is the default policy-training paradigm for manipulation tasks the organisation demonstrates. It is *not* the right paradigm for every robot behaviour the organisation ships — and the exceptions are what this module owns.

Reinforcement learning (RL) is the default when the task is well-specified by a reward and poorly-specified by a human demonstration — locomotion gaits, whole-body athletic maneuvers, very-dexterous in-hand manipulation that exceeds teleoperation bandwidth, and long-horizon exploration tasks where no human knows the optimal policy. Mod-105 chapter 05 wrote the *harness* — the massively-parallel training loop, the ML-platform contract, the W&B provenance convention — and left the RL *algorithms* for this module. Mod-106 chapter 09 wrote the hand-off to the `fine-tuning-engineer` peer for post-training on the IL head and left the from-scratch RL-trained policy for this module. Mod-110 (locomotion and whole-body control) is downstream of this module; it consumes this module's PPO / SAC recipes at production rigour and adds the gait-specific scaffolding.

The module authors the RL program at staff altitude: the algorithm catalogue the organisation ships, the offline-RL recipes that bridge logged demonstrations to online fine-tune, the model-based RL line for sample-efficient settings, the reward-engineering discipline that keeps the program honest, the benchmark suite the organisation evaluates on, and the reporting standard every published RL result adopts.

The module ships six deliverables the organisation adopts:

1. The **RL algorithm catalogue** — **PPO, SAC, TD3** as the three production-ready model-free baselines, with Stable-Baselines3 / CleanRL as the reference implementations and Ray RLlib / Tianshou as the escalation path when distribution or algorithm breadth justifies it.
2. The **offline-RL recipe set** — **IQL, CQL, BCQ** — for learning from logged demonstrations with the conservatism / pessimism / exploration trade-offs stated explicitly; the offline-to-online fine-tune pattern for safety-critical deployment.
3. The **model-based RL recipe** — **DreamerV3** and the broader world-models line — for sample-efficient regimes; the defended decision between model-based and model-free per task.
4. The **reward-engineering discipline** — shaping without reward-hacking, sparse-reward curricula, **LLM-generated reward functions (Eureka)** and their failure modes, and demonstration-aware RL patterns like **DemoStart** and FastImitation-style reset-from-demo.
5. The **benchmarking + reporting standard** — MetaWorld, ManiSkill, HumanoidBench, LocoMuJoCo, and the **dm_control continuous-control suite** as the organisation's benchmark portfolio; learning curves with seeds, Wilson confidence intervals, and ablation discipline as the published-result contract.
6. The **RL algorithm-library standard** — the single-document version of (1)–(5) every team in the organisation reads and cites, plus the hand-off contracts to the `training-pipeline-engineer` peer (level 25) on distributed-training platform and to the `model-evaluation-engineer` peer (level 30) on benchmark and statistical-methodology depth.

The staff-level deliverable the module culminates in is **the RL algorithm-library + reporting standard** the organisation adopts across teams, defended at design review, versioned, and reviewed quarterly.

## Learning objectives

- Read **Sutton & Barto chapters 1–8** at engineer depth; ship **PPO, SAC, and TD3** as production-ready baselines using **Stable-Baselines3** and **CleanRL** as the reference implementations; use **Ray RLlib** and **Tianshou** where distribution or algorithm breadth justifies it.
- Ship **offline RL** on logged demonstrations — **IQL, CQL, BCQ** — with the trade-offs (conservatism, pessimism, exploration) made explicit; blend offline pretraining with online fine-tune for safety-critical settings.
- Ship **model-based RL** — **DreamerV3** and the world-models line — where sample efficiency matters; defend model-based vs. model-free choice per task.
- Design rewards at staff altitude — shaping discipline, sparse-reward curricula, **LLM-generated reward functions (Eureka)** and their failure modes, demonstration-aware RL (**DemoStart** / FastImitation-style reset-from-demo).
- Benchmark against **MetaWorld, ManiSkill, HumanoidBench, LocoMuJoCo**, and the **dm_control** continuous-control suite; author the organisation's **RL algorithm-library + reporting standard** (curves, seeds, Wilson CIs, ablation discipline).
- Coordinate with `training-pipeline-engineer` (peer, level 25) on the distributed-training platform the RL runs scale on; hand off benchmark / statistical methodology depth to `model-evaluation-engineer` (peer, level 30).

## Lecture chapters

1. [01 — The RL program and the per-task decision rubric](01-rl-program-and-decision-rubric.md)
2. [02 — Sutton & Barto foundations at engineer depth](02-sutton-and-barto-foundations.md)
3. [03 — PPO, SAC, and TD3 as production baselines](03-ppo-sac-td3-production-baselines.md)
4. [04 — Ray RLlib and Tianshou — when to escalate past SB3 and CleanRL](04-rllib-and-tianshou-escalation.md)
5. [05 — Offline RL — IQL, CQL, BCQ, and the offline-to-online fine-tune](05-offline-rl-iql-cql-bcq.md)
6. [06 — Model-based RL — DreamerV3 and the world-models line](06-model-based-rl-dreamer-v3.md)
7. [07 — Reward engineering at staff altitude — shaping, curricula, Eureka, DemoStart](07-reward-engineering-staff-altitude.md)
8. [08 — Benchmarks and the RL reporting standard — MetaWorld, ManiSkill, HumanoidBench, LocoMuJoCo, dm_control](08-benchmarks-and-reporting-standard.md)
9. [09 — The RL algorithm-library standard and the peer hand-offs](09-rl-algorithm-library-standard-and-handoffs.md)

## Exercises

1. [exercise-01 — PPO / SAC / TD3 production-baseline drill](exercises/exercise-01-ppo-sac-td3-production-baseline-drill.md)
2. [exercise-02 — Offline RL IQL / CQL / BCQ walkthrough](exercises/exercise-02-offline-rl-iql-cql-bcq-walkthrough.md)
3. [exercise-03 — DreamerV3 model-based RL walkthrough](exercises/exercise-03-dreamer-v3-model-based-rl-walkthrough.md)
4. [exercise-04 — Eureka LLM reward-shaping drill](exercises/exercise-04-eureka-llm-reward-shaping-drill.md)
5. [exercise-05 — HumanoidBench and LocoMuJoCo benchmark sweep](exercises/exercise-05-humanoidbench-and-locomujoco-benchmark-sweep.md)
6. [exercise-06 — MetaWorld and ManiSkill benchmark sweep](exercises/exercise-06-metaworld-and-maniskill-benchmark-sweep.md)
7. [exercise-07 — RL reporting-standard authoring](exercises/exercise-07-rl-reporting-standard-authoring.md)
8. [exercise-08 — Training-job contract to `training-pipeline-engineer`](exercises/exercise-08-training-job-contract-to-training-pipeline-engineer.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- **Mod-101** (role positioning, embodied-AI stack vocabulary).
- **Mod-102** (dynamics and control — the base-controller layer the policy's actions pass through).
- **Mod-103** (perception and state estimation — the observation stream policies consume).
- **Mod-104** (ROS 2, Gazebo, Isaac Sim + Isaac Lab, URDF / USD digital twin).
- **Mod-105** (sim-to-real program, including the massively-parallel RL *harness* this module's *algorithms* run on).
- **Mod-106** (imitation learning — the IL recipe hand-off the hybrid and offline-RL recipes in this module interoperate with).
- A Linux workstation with a CUDA-capable NVIDIA GPU (≥ 16 GB VRAM) for the training exercises; multi-GPU access (locally or via the shared cluster) for exercises 05, 06, and 08.
- A Weights & Biases account; create a project `robotics-ml-mod-107`.
- A Hugging Face account for pulling LeRobot / D4RL / Open X-Embodiment logged datasets in exercises 02 and 04.

## Structure

- `01-…md` … `09-…md` — lecture chapters.
- `exercises/` — per-exercise prompts (solutions live in the paired [`robotics-ml-engineer-solutions`](https://github.com/ml-engineering-curriculum/robotics-ml-engineer-solutions) repo, generated separately).
- `labs/` — reserved for long-form labs; deep RL integration labs are consolidated into **project-101** and **project-103**, not here.
- `quizzes/` — knowledge checks; self-assessment lives inside the exercises here.
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-108** — Robot Foundation Models and VLA. Consumes this module's offline-RL recipe for value-function pretraining on logged corpora, and the reward-engineering discipline for RL-fine-tune of VLA heads.
- **Mod-109** — Manipulation at Production Depth. Consumes the hybrid BC + residual RL recipe from mod-106 ch 09 plus the **PPO / SAC** recipes from this module for the contact-rich precision phase of long-horizon tasks.
- **Mod-110** — Locomotion and Whole-Body Control. Consumes **PPO** at production rigour plus this module's reward engineering and the massively-parallel harness from mod-105 ch 05; most of its deliverables are RL-trained.
- **Mod-111** — Deployment and Safety Engineering. The eval-contract gate (from mod-105 ch 07) consumes this module's reporting standard and any RL-trained checkpoint's provenance.
- **Mod-112** — Staff-Scope Program Leadership. Picks up the standard-maintenance and quarterly-review cadence this module's chapter 09 writes.
- **Project-101** — Sim-Trained Robot Learning Stack. The capstone project this module's PPO / SAC / offline-RL recipes flow into end-to-end.
- **Project-103** — End-to-End Vertical Robotics System. The portfolio-scale capstone that composes sim-to-real + IL + RL + VLA + deployment.
- **`training-pipeline-engineer` peer** (level 25) — owns the distributed-training platform; chapter 09 writes the hand-off contract this module uses to stand up RL runs at scale.
- **`model-evaluation-engineer` peer** (level 30) — owns the benchmark / statistical methodology depth; chapter 08 and chapter 09 defer to that peer for the deeper statistical machinery while this module owns the robotics-specific benchmark choice.
