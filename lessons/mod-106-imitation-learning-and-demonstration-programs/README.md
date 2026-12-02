# mod-106-imitation-learning-and-demonstration-programs: Imitation Learning and Demonstration-Data Programs

**Estimated effort:** 20 hours

## What this module does

Mod-105 shipped the sim-to-real program — domain randomisation, system identification, residual policies, the massively-parallel RL training recipe, and the transfer-eval contract. Those deliverables tell a policy how to *transfer*. They do not tell the organisation *where the policy's behaviour comes from*. For almost every manipulation and bimanual task real robotics teams ship today, the answer is **a human demonstration** — a teleoperator, a kinesthetic lead-through, or a procedurally-generated expert trace that was good enough to imitate.

This module authors the imitation-learning (IL) program at staff altitude: the recipes the organisation ships, the demonstration-collection discipline that feeds them, the dataset-versioning convention that keeps them reproducible, and the visual-encoder decision grid that every visuomotor policy consumes. Deep RL stays in mod-107; RL for locomotion whole-body-control lands in mod-110; **vision-language-action (VLA)** foundation models — the scaled-IL frontier — land in mod-108, and this module is their upstream.

The module ships six deliverables the organisation adopts:

1. The **IL-recipe decision rubric** — the per-task-family map from task shape (bimanual / mobile / dexterous / contact-rich / demo budget) to recipe (BC, DAgger, ACT + ALOHA, Diffusion Policy, Mobile ALOHA, ALOHA Unleashed scaled-IL, hybrid BC + residual RL).
2. The **ACT + ALOHA bimanual recipe**, with the Mobile ALOHA and ALOHA Unleashed extensions that cover mobile manipulation and dexterous scaled-IL.
3. The **Diffusion Policy visuomotor recipe** — the 2026 default for single-arm dexterous visuomotor tasks.
4. The **teleoperation-rig and demonstration-collection program** — ALOHA, UMI, DROID, BridgeData V2, RoboSet as references, with inter-operator agreement, demonstration adjudication, and the failure-mode-catalogue feedback loop.
5. The **demonstration-dataset-versioning convention** — LeRobot + Hugging Face Hub for shared corpora, DVC-equivalent for private ones, with **Datasheets for Datasets** as the required provenance artefact.
6. The **robotics visual-encoder standard** — DINOv2, SigLIP, R3M, VIP, Voltron, MVP as the portfolio, co-authored with the `computer-vision-engineer` peer, with the robotics-specific decision grid as the staff-level deliverable.

The staff-level deliverable the module culminates in is **the IL-recipe standard** the organisation adopts across teams, and **the hand-off contract to the `fine-tuning-engineer` peer** (level 30) for deep post-training (RLHF on preferences, DPO, large-scale PEFT of IL heads).

## Learning objectives

- Compare imitation-learning recipes — **behavioral cloning (BC), DAgger, Action Chunking Transformer (ACT) + ALOHA, Diffusion Policy, hybrid BC + residual RL** — and pick the IL standard per task family.
- Ship the **ACT + ALOHA bimanual recipe**, the **Mobile ALOHA** mobile-manipulation extension, the **ALOHA Unleashed** scaled-IL recipe for dexterous tasks, and the **Diffusion Policy** visuomotor recipe.
- Author a **teleoperation-rig + demonstration-collection program** — ALOHA, UMI, DROID, BridgeData V2, RoboSet as references; include inter-operator agreement, demonstration adjudication, and failure-mode-catalogue feedback loops.
- Ship the **demonstration-dataset-versioning convention** (LeRobot + HF Hub reference, DVC-equivalent for private corpora); author Datasheets-for-Datasets slices for every production demonstration corpus.
- Author the **IL-recipe standard** across teams and defend the staff-level choice (ACT vs. Diffusion Policy vs. hybrids) per task family; hand off the deep post-training recipe (RLHF / DPO on preferences, large-scale PEFT of IL heads) to the `fine-tuning-engineer` peer (level 30).
- Coordinate with the `computer-vision-engineer` peer (level 40) on the visual-encoder choice the IL policy consumes (DINOv2 / SigLIP / R3M / VIP / Voltron / MVP) — this role authors the robotics-specific pretrained-encoder standard.

## Lecture chapters

1. [01 — The imitation-learning program and the per-task decision rubric](01-imitation-learning-program-and-decision-rubric.md)
2. [02 — Behavioral cloning and DAgger — the baseline and the on-policy fix](02-behavioral-cloning-and-dagger.md)
3. [03 — Action Chunking Transformer and the ALOHA bimanual recipe](03-act-and-aloha-bimanual-recipe.md)
4. [04 — Diffusion Policy — the visuomotor diffusion-head recipe](04-diffusion-policy-visuomotor-recipe.md)
5. [05 — Mobile ALOHA and ALOHA Unleashed — the scaled-IL extensions](05-mobile-aloha-and-aloha-unleashed-scaled-il.md)
6. [06 — Teleoperation rigs and the demonstration-collection program](06-teleoperation-rigs-and-demonstration-collection-program.md)
7. [07 — LeRobot + Hugging Face Hub dataset versioning, and Datasheets for Datasets](07-lerobot-hf-hub-dataset-versioning-and-datasheets.md)
8. [08 — The robotics-specific visual-encoder standard](08-visual-encoder-standard-for-robotics-il.md)
9. [09 — The IL-recipe standard and the staff-level hand-off](09-il-recipe-standard-and-staff-level-handoff.md)

## Exercises

1. [exercise-01 — BC vs DAgger baseline drill](exercises/exercise-01-bc-vs-dagger-baseline-drill.md)
2. [exercise-02 — ACT + ALOHA recipe walkthrough](exercises/exercise-02-act-and-aloha-recipe-walkthrough.md)
3. [exercise-03 — Diffusion Policy visuomotor recipe](exercises/exercise-03-diffusion-policy-visuomotor-recipe.md)
4. [exercise-04 — ALOHA Unleashed scaled-IL walkthrough](exercises/exercise-04-aloha-unleashed-scaled-il-walkthrough.md)
5. [exercise-05 — UMI and Mobile ALOHA demonstration rigs](exercises/exercise-05-umi-and-mobile-aloha-demonstration-rigs.md)
6. [exercise-06 — DROID / BridgeData / RoboSet dataset ingest](exercises/exercise-06-droid-bridgedata-roboset-dataset-ingest.md)
7. [exercise-07 — LeRobot + HF Hub dataset publishing](exercises/exercise-07-lerobot-hf-hub-dataset-publishing.md)
8. [exercise-08 — IL-recipe standard authoring](exercises/exercise-08-il-recipe-standard-authoring.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- **Mod-101** (role positioning, embodied-AI stack vocabulary).
- **Mod-102** (dynamics and control — the base-controller layer every teleop rig commands through).
- **Mod-103** (perception and state estimation — the observation stream policies consume).
- **Mod-104** (ROS 2, Gazebo, Isaac Sim + Isaac Lab, URDF / USD digital twin — the simulators the recipes also run in).
- **Mod-105** (sim-to-real program — the DR + transfer-eval contract IL policies pass through).
- A Linux workstation with a CUDA-capable NVIDIA GPU (≥ 16 GB VRAM) for the training exercises; a Jetson Orin or equivalent edge GPU for the inference-latency exercise.
- A Hugging Face account (for exercises 06 and 07).
- A Weights & Biases account (for every exercise's provenance logging).
- Access to a bimanual teleop rig (ALOHA / ALOHA 2 or a compatible build) is useful for the ACT exercises but not required — the LeRobot-shipped ALOHA simulation substitutes for the hardware.

## Structure

- `01-…md` … `09-…md` — lecture chapters.
- `exercises/` — hands-on prompts (solutions live in the paired [`robotics-ml-engineer-solutions`](https://github.com/ml-engineering-curriculum/robotics-ml-engineer-solutions) repo, generated separately).
- `labs/` — reserved for long-form labs; the deep IL integration lands in **project-102** and **project-103**, not here.
- `quizzes/` — knowledge checks; self-assessment lives inside the exercises here.
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-107** — Reinforcement Learning for Robots at Production Rigour. Picks up the massively-parallel RL training recipe from mod-105 ch 05 and layers the deep RL algorithm catalogue; the hybrid BC + residual RL recipe in this module's chapter 09 is the IL↔RL boundary.
- **Mod-108** — Robot Foundation Models and VLA. Consumes this module's IL head as the policy-head substrate; the mod-108 standard shares an authoring with chapter 09's IL-recipe standard.
- **Mod-109** — Manipulation at Production Depth. Consumes the ACT and Diffusion Policy recipes for long-horizon manipulation tasks.
- **Mod-110** — Locomotion and Whole-Body Control. Consumes the hybrid-RL-with-IL-prior pattern for locomotion-with-manipulation.
- **Mod-111** — Deployment and Safety Engineering. The eval-contract gate (from mod-105 ch 07) consumes this module's checkpoint provenance.
- **Mod-112** — Staff-Scope Program Leadership. Picks up the standard-maintenance and quarterly-review cadence this module's chapter 09 writes.
- **Project-102** — VLA Fine-Tune and Safe Deploy. The capstone project this module's recipes and dataset standards flow into.
- **Project-103** — End-to-End Vertical Robotics System. The portfolio-scale capstone that composes IL + VLA + sim-to-real + deployment.
