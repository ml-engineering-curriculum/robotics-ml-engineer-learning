# Manipulation-Scaled Benchmarks — ManiSkill, RoboCasa, OmniGibson, BEHAVIOR-1K, RLBench, LIBERO, COLOSSEUM

## Motivation

A policy that solves one task in one room does not tell you much. The research community has converged on a catalogue of **manipulation-scaled benchmarks** that provide (a) a *training distribution* of hundreds or thousands of task variants, and (b) a *held-out evaluation set* under controlled perturbations. Together they operationalise the sim-to-real transfer-eval discipline chapter 07 pins.

The robotics-ML engineer is expected to know this catalogue — to pick the right benchmark per project (training distribution? held-out eval? OOD stress test?), to defend the pick against peers, and to compose multiple benchmarks when one is not enough. The catalogue also feeds the behaviour-level synthetic-data pipeline of chapter 08 — a benchmark's task catalogue *is* synthetic data if you use it that way.

This chapter writes the catalogue.

## Learning objectives

- Identify each benchmark's **physics back-end, simulator, task catalogue, scene catalogue, observation and action schema, and intended use**.
- Compose benchmarks into a **training distribution + held-out eval** partition, defensibly.
- Use **COLOSSEUM** (Pumacay et al.) as the canonical perturbation-robustness benchmark; wire its perturbation axes to the DR axes of chapter 02.
- Choose a benchmark per project with the same decision procedure as chapter 04's simulator-choice matrix.
- Pin the **boundary to chapter 07**: a benchmark is not an eval contract — it is *input* to the contract.

## Reading pointers

- Jiayuan Gu, Fanbo Xiang, Xuanlin Li, Zhan Ling, Xiqiang Liu, Tongzhou Mu, Yihe Tang, Stone Tao, Xinyue Wei, Yunchao Yao, Xiaodi Yuan, Pengwei Xie, Zhiao Huang, Rui Chen, Hao Su. *ManiSkill: Learning-from-Demonstrations Benchmark for Generalizable Manipulation Skills*. 2021 / ManiSkill2 2023 (ICLR) / ManiSkill3 2024. [maniskill.ai](https://www.maniskill.ai/) and [arXiv:2302.04659](https://arxiv.org/abs/2302.04659) (ManiSkill2).
- Soroush Nasiriany, Abhiram Maddukuri, Lance Zhang, Adeet Parikh, Aaron Lo, Abhishek Joshi, Ajay Mandlekar, Yuke Zhu. *RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots*. RSS 2024. [robocasa.ai](https://robocasa.ai/) and [arXiv:2406.02523](https://arxiv.org/abs/2406.02523).
- Chengshu Li, Ruohan Zhang, Josiah Wong, Cem Gokmen, Sanjana Srivastava, Roberto Martín-Martín, Chen Wang, Gabrael Levine, Michael Lingelbach, Jiankai Sun, Mona Anvari, Minjune Hwang, Manasi Sharma, et al. *BEHAVIOR-1K: A Benchmark for Embodied AI with 1,000 Everyday Activities and Realistic Simulation*. CoRL 2022 + updates. [behavior.stanford.edu](https://behavior.stanford.edu/) and [arXiv:2403.09227](https://arxiv.org/abs/2403.09227) (BEHAVIOR-1K).
- Bo Li, Yuke Zhu, Manolis Savva, Peter Chen, et al. *OmniGibson: an Omniverse-based Simulator for Embodied AI*. CoRL 2023 and the [OmniGibson documentation](https://behavior.stanford.edu/omnigibson/).
- Stephen James, Zicong Ma, David Rovick Arrojo, Andrew J. Davison. *RLBench: The Robot Learning Benchmark & Learning Environment*. RA-L 5(2), 2020. [arXiv:1909.12271](https://arxiv.org/abs/1909.12271).
- Bo Liu, Yifeng Zhu, Chongkai Gao, Yihao Feng, Qiang Liu, Yuke Zhu, Peter Stone. *LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning*. NeurIPS 2023 D&B. [arXiv:2306.03310](https://arxiv.org/abs/2306.03310).
- Wilbert Pumacay, Ishika Singh, Jiafei Duan, Ranjay Krishna, Jesse Thomason, Dieter Fox. *The COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation*. RSS 2024. [robot-colosseum.github.io](https://robot-colosseum.github.io/) and [arXiv:2402.08191](https://arxiv.org/abs/2402.08191).
- Yuke Zhu et al. *robosuite*. [robosuite.ai](https://robosuite.ai/) (background from chapter 04).

## ManiSkill (and ManiSkill2 / ManiSkill3)

- **Simulator.** SAPIEN (ManiSkill1 / 2); ManiSkill3 added **GPU parallelism via SAPIEN + Warp** and hundreds of tasks.
- **Catalogue (ManiSkill3).** Thousands of task variants across pick-and-place, insertion (pegs, boxes), articulated-object manipulation (doors, drawers, faucets), deformable manipulation (cloth folding, pour), tool use, and mobile manipulation.
- **Observation schema.** State (joint pos / vel, object pose), RGB, depth, point cloud, segmentation; the task class picks which are available.
- **Action schema.** Joint position / velocity / torque; end-effector pose (operational space); mobile base twist.
- **Intended use.** A unified harness for IL + RL on manipulation tasks with **large task counts**. The task generator exposes procedural variation knobs (object size, initial pose, friction, …). Supports **massive-scale training** since ManiSkill3.
- **When to pick it.** When you want a *single simulator* that covers many manipulation task types with a shared observation / action schema, and you care about reproducible research baselines.
- **When not to pick it.** When you need ROS 2 native integration (use Gazebo), when you need photoreal RTX rendering for a VLA fine-tune (use Isaac Lab / OmniGibson).

## RoboCasa

- **Simulator.** Robosuite (MuJoCo) with large kitchen-scene assets procedurally generated.
- **Catalogue.** 100+ kitchen tasks (open drawer, pick-and-place in cabinet, chopping, pouring, microwave operation); 100+ kitchen scenes with procedural layout variation; several hundred interactable objects.
- **Observation schema.** Standard Robosuite — state + RGB + depth; the kitchen scenes make RGB the primary modality.
- **Action schema.** Robosuite operational-space controllers; Franka / Panda / Spot-arm robot bodies.
- **Intended use.** Household-manipulation at scale. The *task × scene* product gives the training distribution; generalisation is measured by held-out scenes / tasks. Shipped as the Robosuite harness so Robosuite tooling (`skrl`, `robosuite.wrappers`) applies.
- **When to pick it.** Household / kitchen domain; MuJoCo's contact model suits the task class; the team is already on Robosuite.

## OmniGibson and BEHAVIOR-1K

- **Simulator.** Isaac Sim (PhysX 5 + RTX).
- **Catalogue (BEHAVIOR-1K).** 1,000 everyday household activities, each specifying initial / goal conditions in a predicate language (BDDL). 50+ scene templates; 5k+ object categories; 9k+ object instances.
- **Observation schema.** RGB + depth + semantic + instance segmentation via RTX sensors; proprioception; task-state predicates.
- **Action schema.** Operational-space + mobile-base twist + gripper; whole-body control via Fetch / Spot / Tiago / humanoid embodiments.
- **Intended use.** Long-horizon, multi-step, scene-level household tasks. The task generator composes primitive actions to satisfy the predicate-language goal. Natural fit for the chapter 08 **long-horizon task chaining** synthetic-data pipeline.
- **When to pick it.** Household / embodied-AI research; need large scene + object catalogue with photoreal rendering; long-horizon tasks.
- **When not.** Single-task, short-horizon manipulation (ManiSkill / Robosuite is lighter weight).

## RLBench

- **Simulator.** CoppeliaSim (V-REP successor) with a thin Python API.
- **Catalogue.** 100 tabletop manipulation tasks on a Franka Panda, each with a demonstration generator (scripted waypoints).
- **Observation schema.** RGB + depth from head / wrist / left / right cameras; joint state; gripper state.
- **Action schema.** Joint-pos / end-effector pose / waypoint-based.
- **Intended use.** The **demonstration-rich benchmark**. Because every task ships with a scripted demonstrator, RLBench is the canonical venue for *imitation-learning* benchmarks (ACT, Diffusion Policy, PerAct, RVT, Act3D, 3DDA, …).
- **When to pick it.** IL research / baseline reproduction; comparison with the extensive literature of published RLBench numbers.
- **When not.** Need ROS 2 (CoppeliaSim is a separate ecosystem); need GPU-batched training (RLBench is CPU multi-process).

## LIBERO

- **Simulator.** Robosuite (MuJoCo).
- **Catalogue.** 130 tasks across **four suites** targeting different generalisation axes:
  - **LIBERO-Spatial** — same objects, different initial positions.
  - **LIBERO-Object** — same positions, different objects.
  - **LIBERO-Goal** — same objects / positions, different goals.
  - **LIBERO-100** / **LIBERO-Long** — long-horizon, 100 diverse everyday tasks.
- **Observation schema.** Robosuite RGB + state.
- **Intended use.** **Lifelong / continual robot learning** — tasks are designed to measure *transfer* across the four generalisation axes.
- **When to pick it.** Benchmarking lifelong / multi-task / in-context learning; benchmarking VLA fine-tune (mod-108) where LIBERO is a reference evaluation set.
- **When not.** Need task-level diversity bigger than 130 tasks (use OmniGibson / BEHAVIOR-1K).

## COLOSSEUM — the perturbation-robustness benchmark

**COLOSSEUM** (Pumacay et al., RSS 2024) is the odd one out: it is *not* a training-distribution benchmark. It is a **held-out evaluation suite** built to measure how much a policy's success degrades under controlled perturbations.

- **Simulator.** RLBench-compatible (CoppeliaSim) subset of 20 RLBench tasks.
- **Perturbation axes.** 14 of them, each varied to produce in-task variants:
  - Object colour
  - Object texture
  - Object size
  - Background colour
  - Background texture
  - Floor colour
  - Floor texture
  - Lighting colour
  - Lighting intensity
  - Camera pose
  - Distractor-object count
  - Robot colour
  - Table texture
  - Manipulator arm distance
- **Use case.** Train in RLBench nominal, evaluate in COLOSSEUM, report **per-axis success-rate drop**. Gives a crisp, reviewer-friendly **generalisation-gap report** — the shape chapter 07 asks for.

The direct map to this module's DR recipe (chapter 02): **every COLOSSEUM perturbation axis corresponds to a DR axis.** If a policy trained with that axis randomised passes COLOSSEUM at that axis and the one trained without fails, you have your DR efficacy story in one figure.

## Composing benchmarks — training vs evaluation

The engineering move almost no single benchmark gives you is a **partition into a training distribution and a held-out eval set**. You compose:

### Pattern 1 — in-distribution scaling

- **Train** on a large procedural distribution (ManiSkill3 or RoboCasa or BEHAVIOR-1K).
- **Eval in-sim** on held-out seeds of the same distribution.
- **Eval cross-sim** on a different benchmark (LIBERO-Object) that targets the same task type but a different simulator.

This is the "can my policy generalise to a different simulator?" story — a weak but cheap proxy for sim-to-real generalisation.

### Pattern 2 — train-in-sim, eval-on-real via a held-out sim

- **Train** on a procedural distribution with DR / ADR (chapter 02).
- **Eval** on **COLOSSEUM** at each perturbation axis.
- **Report** the per-axis success-rate drop as the generalisation-gap report.
- **Deploy** on the real robot; cite COLOSSEUM pass as a predictor (not a guarantee).

This is the production pattern. Chapter 07 writes the contract that pins it.

### Pattern 3 — task-variety bootstrap for VLA fine-tune (links to mod-108)

- **Train** a robot foundation model on a large, diverse task corpus (Open X-Embodiment, DROID, Bridge V2 — covered in mod-106).
- **Fine-tune** on the project's in-distribution tasks (RoboCasa, ManiSkill, your own).
- **Eval** on LIBERO as the per-axis generalisation set and COLOSSEUM as the perturbation set.

Mod-108 picks this pattern up in detail; this chapter is where the benchmarks are named.

## Choosing a benchmark — the decision procedure

Same shape as chapter 04's simulator-choice matrix:

1. **What task class?** Household / kitchen → RoboCasa / BEHAVIOR-1K. Tabletop manipulation → RLBench / ManiSkill. Long-horizon household → BEHAVIOR-1K / OmniGibson.
2. **Pixel policy or state policy?** Pixels → prefer photoreal (OmniGibson / BEHAVIOR-1K, or Isaac Lab + RoboCasa with RTX). State → any.
3. **Training distribution size matters?** Thousands of variants → ManiSkill3 / RoboCasa / BEHAVIOR-1K. Hundreds → RLBench / LIBERO.
4. **GPU-scale training?** ManiSkill3 (SAPIEN + Warp), Isaac Lab (RoboCasa and OmniGibson via Isaac Sim). RLBench is CPU multi-process.
5. **Need perturbation eval?** COLOSSEUM.
6. **Need lifelong / generalisation-axis eval?** LIBERO.
7. **IL baseline reproduction?** RLBench has the richest published numbers.

Document the choice in the project's `README` with the rationale — this is the artefact mod-112 asks you to defend.

## Benchmarks as synthetic-data generators

A benchmark's task catalogue is **synthetic data** by another name. You can:

- Treat the full ManiSkill3 / RoboCasa / BEHAVIOR-1K task set as the *behaviour-level* training distribution (chapter 08).
- Use the benchmark's procedural variation knobs (object size, initial pose, friction) as DR axes (chapter 02).
- Use the benchmark's scripted demonstrators (RLBench, ManiSkill) as IL seed data (mod-106).

This is why benchmarks sit in this module and not mod-107 — they are a *program* deliverable. The chapter 07 eval contract names which benchmark is in-distribution and which is held-out per project.

## Common bugs the engineer debugs quarterly

- **"Benchmark success rate is lower than the paper's number."** Benchmark version drift — ManiSkill2 → ManiSkill3 tasks changed; LIBERO initial-state distribution changed on a release. Pin the benchmark version with a git tag; log it in `env/benchmark_version`.
- **"Policy succeeds on RLBench, fails on COLOSSEUM only on the `camera_pose` axis."** Camera-extrinsics DR was never turned on at training; add it in chapter 02 config, retrain, re-eval.
- **"BEHAVIOR-1K predicate goals don't match the policy's termination condition."** BDDL goal evaluator ≠ your `TerminationsCfg`. Use the benchmark's goal checker as the eval oracle; keep training terminations tighter.
- **"RoboCasa scene load is very slow in CI."** Scene assets live on remote S3; cache them in the container image or on a persistent volume.
- **"OmniGibson scene randomisation collapses throughput."** Scene swap on every episode is expensive; swap every N episodes or hold the scene fixed across a mini-batch.
- **"Multiple benchmarks report `success_rate` but mean different things."** ManiSkill's `success` is a dense predicate; RLBench's is task-specific. Document which definition the eval report in chapter 07 adopts and *log both* when possible.

## Summary

- The manipulation-scaled benchmark catalogue in scope: **ManiSkill** (large, GPU-parallel in v3), **RoboCasa** (household, Robosuite), **OmniGibson / BEHAVIOR-1K** (long-horizon household, Isaac Sim), **RLBench** (100 Franka tabletop tasks with demos), **LIBERO** (lifelong generalisation, Robosuite), **COLOSSEUM** (perturbation-robustness held-out eval).
- Each benchmark picks a point in (task class × scale × simulator × scene catalogue × observation modalities). The decision procedure is the same as the simulator-choice matrix.
- **COLOSSEUM** is the canonical perturbation-robustness eval; its 14 perturbation axes map one-to-one to DR axes from chapter 02.
- The engineering pattern is **compose benchmarks**: train on a large procedural benchmark, eval on a held-out one, report the generalisation-gap by axis. Chapter 07 writes the contract that pins this.
- Benchmarks are **synthetic data by another name**; the behaviour-level synthetic-data pipeline of chapter 08 uses them as source material.

Chapter 07 picks up the **transfer-eval contract** — how to turn benchmarks + perturbations + real-robot held-out tasks into the single artefact the deployment gate consumes.
