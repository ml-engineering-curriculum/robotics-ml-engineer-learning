# mod-109-manipulation-at-production-depth: Manipulation at Production Depth — Grasping, Dexterous, Bimanual, Tactile

**Estimated effort:** 16 hours

## What this module does

Mod-106 shipped the imitation-learning program; mod-107 shipped the reinforcement-learning program; mod-108 shipped the Vision-Language-Action program. Those three modules teach *how to train a policy*. This module teaches *how to ship a manipulation stack*: the grasp planner that converts a sensor observation into a 6-DoF pick pose, the pick-and-place architecture that places the object once grasped, the dexterous and bimanual recipes that move manipulation from "one gripper, one object" into real two-hand tool use, the tactile layer that closes the loop once contact is made, and the benchmark portfolio that gates promotion.

Manipulation is the surface where the robotics-ML engineer spends most of their quarterly budget. The model families are all open — Dex-Net and its successors (GraspNet-1Billion, AnyGrasp, Contact-GraspNet) for standalone grasping; Transporter Networks (and the SE(3)-equivariant family that followed) for pick-and-place; ACT and ALOHA Unleashed for bimanual scaled imitation; π₀ and RDT-1B for the VLA layer on dexterous and bimanual arms; GelSight and DIGIT for tactile sensing. The staff-level work is **choosing and composing them**, defending the choice per task shape, and reporting the generalisation gap so that a benchmark number does not mislead a deployment decision.

The module ships six deliverables the organisation adopts:

1. The **manipulation decision rubric** — the per-task-shape map from (grasp class, object class, demo budget, contact regime) to a grasp planner + policy head + sensor layer.
2. The **6-DoF grasp-planning portfolio** — Dex-Net 2.0 / 4.0, GraspNet-1Billion, AnyGrasp, Contact-GraspNet — with RGBD / point-cloud / tactile input variants defended per use case.
3. The **Transporter-Network pick-and-place standard** — spatial-equivariant architectures composed with VLA policies for language-conditioned manipulation.
4. The **dexterous and bimanual recipe** — in-hand reorientation, ACT / ALOHA Unleashed bimanual coordination, tool use — with the defended IL / RL / hybrid choice.
5. The **tactile working-depth program** — GelSight / DIGIT sensor-model consumption, force-closure heuristics, compliant contact strategies — with the hardware-engineering boundary cited.
6. The **manipulation benchmark and reporting portfolio** — ManiSkill, RoboSuite, LIBERO, COLOSSEUM with explicit generalisation-gap reporting.

The staff-level deliverable the module culminates in is the **manipulation standard**, authored in chapter 08, defended at design review, versioned, and reviewed quarterly, with explicit vertical boundaries to mod-111 (surgical safety case) and to the warehouse / industrial mobile-manipulation integrations the team does not own.

## Learning objectives

- Ship **6-DoF grasp planning** — Dex-Net 2.0 / 4.0, GraspNet-1Billion, AnyGrasp, Contact-GraspNet — with sensor-input variants (RGBD / point cloud / tactile) and defended per use case.
- Ship **Transporter-Network spatial-equivariant architectures** for pick-and-place; compose with VLA policies for language-conditioned manipulation.
- Ship **dexterous manipulation on multi-fingered hands** — in-hand reorientation, bimanual coordination (ACT / ALOHA Unleashed), tool use — and defend the IL / RL / hybrid recipe choice.
- Ship **tactile-guided and force-feedback manipulation** at a working depth — GelSight / DIGIT sensor-model consumption, force-closure heuristics, compliant contact strategies — and cite the boundary at which deep tactile-sensing hardware engineering is out of scope.
- Evaluate on **ManiSkill, RoboSuite, LIBERO, COLOSSEUM** with explicit generalisation-gap reporting.
- Cite the **vertical boundary to mod-111** for surgical-robot manipulation safety-case engineering and to the warehouse / industrial mobile-manipulation integrations.

## Lecture chapters

1. [01 — The manipulation program and the per-task-shape decision rubric](01-manipulation-program-and-decision-rubric.md)
2. [02 — 6-DoF grasp planning — Dex-Net, GraspNet-1Billion, AnyGrasp, Contact-GraspNet](02-6dof-grasp-planning-portfolio.md)
3. [03 — Transporter Networks and VLA composition for language-conditioned pick-and-place](03-transporter-networks-and-vla-composition.md)
4. [04 — Dexterous manipulation — in-hand reorientation and tool use](04-dexterous-manipulation-in-hand-and-tool-use.md)
5. [05 — Bimanual recipes — ACT, ALOHA Unleashed, and the IL / RL / hybrid choice](05-bimanual-act-aloha-unleashed-il-rl-hybrid.md)
6. [06 — Tactile-guided manipulation — GelSight / DIGIT and compliant contact](06-tactile-guided-manipulation-gelsight-digit.md)
7. [07 — Manipulation benchmarks — ManiSkill, RoboSuite, LIBERO, COLOSSEUM and generalisation-gap reporting](07-manipulation-benchmarks-and-generalisation-gap.md)
8. [08 — Vertical boundaries and the manipulation standard](08-vertical-boundaries-and-manipulation-standard.md)

## Exercises

1. [exercise-01 — Grasp-planning drill: Dex-Net, GraspNet, AnyGrasp, Contact-GraspNet](exercises/exercise-01-grasp-planning-dexnet-graspnet-anygrasp-drill.md)
2. [exercise-02 — Transporter Networks pick-and-place walkthrough](exercises/exercise-02-transporter-networks-pick-and-place.md)
3. [exercise-03 — Dexterous / bimanual ALOHA Unleashed recipe](exercises/exercise-03-dexterous-bimanual-aloha-unleashed-recipe.md)
4. [exercise-04 — Tactile-guided manipulation at a working depth](exercises/exercise-04-tactile-guided-manipulation-working-depth.md)
5. [exercise-05 — ManiSkill and RoboSuite benchmark sweep](exercises/exercise-05-maniskill-and-robosuite-benchmark-sweep.md)
6. [exercise-06 — LIBERO continual-manipulation eval](exercises/exercise-06-libero-continual-manipulation-eval.md)
7. [exercise-07 — COLOSSEUM perturbation-robustness eval](exercises/exercise-07-colosseum-perturbation-robustness-eval.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- **Mod-101** (role positioning, embodied-AI stack vocabulary).
- **Mod-102** (dynamics and control — the base-controller layer every grasp planner commands through).
- **Mod-103** (perception and state estimation — the RGBD / point-cloud substrate the grasp planners consume).
- **Mod-104** (ROS 2, Gazebo, Isaac Sim + Isaac Lab, URDF / USD — the simulators the benchmark exercises run in).
- **Mod-105** (sim-to-real program — the DR + transfer-eval contract manipulation policies pass through).
- **Mod-106** (imitation learning — ACT and Diffusion Policy as the policy-head substrate chapter 04 and 05 build on).
- **Mod-107** (reinforcement learning — the massively-parallel RL harness that in-hand reorientation runs on).
- **Mod-108** (VLA — the policy layer chapter 03 composes a Transporter on top of, and chapter 05's hybrid choice reaches into).
- A Linux workstation with a CUDA-capable NVIDIA GPU (≥ 16 GB VRAM); access to a dexterous hand or a dexterous-hand simulator for exercise 03; access to a tactile sensor or the public tactile datasets for exercise 04.
- A Hugging Face account; a Weights & Biases account; create a project `robotics-ml-mod-109`.

## Structure

- `01-…md` … `08-…md` — lecture chapters.
- `exercises/` — per-exercise prompts (solutions live in the paired [`robotics-ml-engineer-solutions`](https://github.com/ml-engineering-curriculum/robotics-ml-engineer-solutions) repo, generated separately).
- `labs/` — reserved for long-form labs; the deep manipulation integration lands in **project-101** and **project-103**, not here.
- `quizzes/` — knowledge checks; self-assessment lives inside the exercises here.
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-110** — Locomotion and Whole-Body Control. Consumes this module's upper-body manipulation policies as the thing the whole-body controller carries around; the mobile-manipulation composition chapter 03 writes feeds mod-110's base-arm coordination story.
- **Mod-111** — Deployment and Safety Engineering. The surgical-manipulation safety case, the warehouse manipulation deployment envelope, and the manipulation-eval contract gate all consume this module's standard; chapter 08 writes the hand-off.
- **Mod-112** — Staff-Scope Program Leadership. Picks up the standard-maintenance and quarterly-review cadence this module's chapter 08 writes.
- **Project-101** — Sim-Trained Robot Learning Stack. The sim-to-real stack this module's grasp planners and Transporter composition flow through end-to-end.
- **Project-103** — End-to-End Vertical Robotics System. The portfolio-scale capstone that composes IL + RL + VLA + manipulation + deployment.
- **`computer-vision-engineer` peer** (level 40) — RGBD / point-cloud backbone-portfolio authority; chapter 02 co-authors the encoder choice for grasp-planning with this peer.
- **`industrial-robotics-integration-engineer` peer** (level 30) — warehouse / factory mobile-manipulation integration authority; chapter 08 writes the hand-off this peer consumes.
