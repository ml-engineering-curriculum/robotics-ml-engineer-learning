# mod-105-sim-to-real-and-synthetic-data-programs: Sim-to-Real Transfer and Robotics Synthetic-Data Programs

**Estimated effort:** 18 hours

## What this module does

Mod-104 stood up the dual-simulator stack — **Gazebo** for ROS-2-native validation, **Isaac Sim + Isaac Lab** for GPU-parallel training — and shipped a parameterised digital twin. This module picks up the next engineering problem: **a policy trained in simulation does not work on the real robot unless somebody has engineered the transfer.** The reality gap — visual, dynamics, sensor, task — is the single most expensive failure mode on a robotics team, and the robotics-ML engineer at staff altitude owns the *program* that closes it.

The module ships five deliverables the organisation adopts:

1. The **simulator-choice matrix** — which simulator (MuJoCo / MuJoCo MJX / Isaac Sim / Isaac Lab / Gazebo / PyBullet / RoboSuite / OmniGibson / Habitat) earns which task, with the trade-offs made explicit.
2. The **domain-randomisation recipe** — visual + dynamics + sensor DR, written as config, versioned, and swept.
3. The **sysID + residual-policy recipe** — actuator-model fitting, mass / inertia / contact calibration from real-robot traces, and the residual-policy correction on top of a sim-trained base.
4. The **massively-parallel RL training recipe** — MuJoCo MJX (GPU-batched) and Isaac Lab (Omniverse on-GPU) at throughput, with the sim-telemetry + W&B tracking convention that governs every run.
5. The **sim-to-real transfer-eval contract** — held-out real tasks, perturbation-robustness, generalisation-gap report, and the acceptance thresholds the deployment gate in mod-111 enforces.

Deep RL algorithms and the imitation-learning recipe open in mod-107 and mod-106 respectively; this module is the *transfer discipline* that those policy stacks plug into. Pixel-level synthetic data (photoreal pipelines, domain adaptation, labelled dataset engineering) is the `computer-vision-engineer` peer's portfolio-scope deliverable; the robotics-specific slice — behaviour-level task variety, counterfactual dynamics, long-horizon task chaining — lives here.

## Learning objectives

- Read **Tobin et al.** (*Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World*, IROS 2017) and the **Zhao et al. sim-to-real survey** (*Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey*, SSCI 2020); ship **visual + dynamics + sensor domain randomization** at production scale.
- Ship **system identification (sysID)** at scale — actuator-model fitting, mass / inertia tuning, contact-parameter calibration from real-robot traces — and **residual-policy correction** on top of a sim-trained base.
- Ship **massively-parallel RL training** with **MuJoCo MJX** (JAX-backed, GPU-batched) and **Isaac Lab** (Omniverse on-GPU); defend the **simulator-choice matrix** (MuJoCo / MuJoCo MJX / Isaac Sim / Isaac Lab / Gazebo / PyBullet / RoboSuite / OmniGibson / Habitat) per task.
- Ship **manipulation-scaled benchmarks** — **ManiSkill, RoboCasa, OmniGibson, BEHAVIOR-1K, RLBench, LIBERO, COLOSSEUM** — and author the **sim-to-real transfer-evaluation discipline** (held-out real tasks, perturbation-robustness, generalisation-gap reports).
- Author the **sim-to-real program** the organisation adopts — simulator-choice matrix, DR / sysID / residual-policy recipes, the sim-to-real transfer-eval contract, and the sim-telemetry-logging + W&B tracking convention.
- Coordinate with [`computer-vision-engineer-learning`](../../../computer-vision-engineer-learning) (peer, level 40) on the **synthetic-data overlap** — that peer owns CV synthetic data at portfolio scope; robotics-specific extensions (behaviour-level task variety, counterfactual dynamics, long-horizon task chaining) live here.

## Lecture chapters

1. [01 — The reality gap and the sim-to-real program](01-reality-gap-and-the-sim-to-real-program.md)
2. [02 — Visual, dynamics, and sensor domain randomization at production scale](02-visual-dynamics-and-sensor-domain-randomization.md)
3. [03 — System identification and residual-policy correction](03-system-identification-and-residual-policies.md)
4. [04 — The simulator-choice matrix](04-simulator-choice-matrix.md)
5. [05 — Massively-parallel RL training with MuJoCo MJX and Isaac Lab](05-massively-parallel-rl-mjx-and-isaac-lab.md)
6. [06 — Manipulation-scaled benchmarks — ManiSkill, RoboCasa, OmniGibson, BEHAVIOR-1K, RLBench, LIBERO, COLOSSEUM](06-manipulation-scaled-benchmarks.md)
7. [07 — The sim-to-real transfer-eval contract](07-sim-to-real-transfer-eval-contract.md)
8. [08 — Robotics synthetic-data programs and the CV-peer overlap](08-robotics-synthetic-data-and-cv-peer-overlap.md)

## Exercises

1. [exercise-01 — Visual and dynamics domain randomization](exercises/exercise-01-visual-and-dynamics-domain-randomization.md)
2. [exercise-02 — sysID and residual-policy recipe](exercises/exercise-02-sysid-and-residual-policy-recipe.md)
3. [exercise-03 — MuJoCo MJX GPU RL scale-out](exercises/exercise-03-mujoco-mjx-gpu-rl-scale-out.md)
4. [exercise-04 — Isaac Lab massively-parallel RL training](exercises/exercise-04-isaac-lab-massively-parallel-rl-training.md)
5. [exercise-05 — ManiSkill / RoboCasa / OmniGibson benchmark sweep](exercises/exercise-05-maniskill-robocasa-omnigibson-benchmark-sweep.md)
6. [exercise-06 — Sim-to-real transfer-eval contract](exercises/exercise-06-sim-to-real-transfer-eval-contract.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- Mod-101 (role positioning, embodied-AI stack vocabulary).
- Mod-102 (dynamics and control — the base-controller layer sysID calibrates).
- Mod-103 (perception and state estimation — the observation stream policies consume).
- Mod-104 (ROS 2, Gazebo, Isaac Sim + Isaac Lab, URDF / USD digital twin). This module *consumes* the digital-twin and the Isaac Lab harness that chapter 06 of mod-104 set up — it does not re-derive them.
- A CUDA-capable NVIDIA GPU (Ampere / Ada / Blackwell) for chapters 02, 03, 05, 06 and exercises 01, 03, 04, 05. The sysID exercise can run CPU-only. The simulator-choice chapter (04) is literature-only.
- Access to a real robot for one end-to-end transfer pass is useful but not required for the exercises — the exercises frame the transfer discipline so it can be dry-run against a Gazebo "real" or a held-out second simulator.

## Structure

- `01-…md` … `08-…md` — lecture chapters.
- `exercises/` — hands-on prompts (solutions live in the paired [`robotics-ml-engineer-solutions`](https://github.com/ml-engineering-curriculum/robotics-ml-engineer-solutions) repo).
- `labs/` — reserved for long-form labs (the deep sim-to-real integration lands in **project-101**, not here).
- `quizzes/` — knowledge checks (self-assessment lives inside the exercises here).
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-106** — Imitation Learning and Demonstration Programs. Consumes the sim-to-real eval contract for IL policies (behaviour cloning, Diffusion Policy, ACT, UMI) and adds the imitation-specific evaluation protocols.
- **Mod-107** — Reinforcement Learning for Robots at Production Rigour. Picks up the massively-parallel RL training recipe from chapter 05 and adds the deep RL algorithm catalogue (PPO, SAC, TD-MPC, off-policy data flywheels) and the production training-run engineering.
- **Mod-108** — Robot Foundation Models and VLA. Uses the DR + eval-contract discipline for VLA fine-tune evaluation.
- **Mod-109 / mod-110 / mod-111** — Manipulation / Locomotion / Deployment. The eval contract from chapter 07 is the on-ramp to the mod-111 deployment gate.
- **Project-101** — Sim-Trained Robot Learning Stack. The capstone that integrates this module's recipes end-to-end on a single robot and workcell.
