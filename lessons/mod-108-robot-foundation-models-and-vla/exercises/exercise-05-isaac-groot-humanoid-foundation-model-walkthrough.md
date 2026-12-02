# exercise-05: Isaac GR00T Humanoid Foundation Model Walkthrough

**Estimated effort:** 5 hours

## Objective

Walk through **NVIDIA Isaac GR00T N1 (or N1.5)** — the humanoid-focused VLA — and the **RDT-1B** bimanual diffusion-head VLA, enough to defend the chapter 06 per-surface decision at a design review. The exercise is deliberately a lighter-touch walkthrough than exercises 02–04 because GR00T and RDT-1B require more specialised hardware for a full deployment; the drill here is to inspect, run inference, measure latency, and produce the per-surface rubric evidence.

The exercise completes the "compare open VLA families" learning objective. By the end of it, you can defend the chapter 01 rubric's humanoid / bimanual / dexterous choices with first-hand latency and generalisation numbers.

## Prerequisites

- Chapter 06 of this module (mandatory); chapters 03–05 for comparison.
- Linux workstation with a CUDA-capable GPU (≥ 24 GB VRAM recommended).
- For GR00T: access to the Isaac GR00T repo + Isaac Sim 4.x. Isaac Sim is NVIDIA-specific; a GTX / RTX workstation with recent drivers is required. [developer.nvidia.com/isaac-sim](https://developer.nvidia.com/isaac-sim).
- For RDT-1B: `RoboticsDiffusionTransformer` repo setup; PyTorch stack.
- Weights & Biases project `robotics-ml-mod-108`.
- Optional: access to a humanoid platform or a bimanual rig; otherwise sim-only is fine.

## Problem statement

### Part A — Isaac GR00T N1 inference walkthrough

1. Install Isaac Sim + Isaac Lab following NVIDIA's setup.
2. Clone the `Isaac-GR00T` repo and set it up per README.
3. Load the GR00T N1 (or N1.5) checkpoint.
4. Run inference on a sample humanoid observation (either a provided demo scene or a simple Isaac-Sim-rendered humanoid environment).
5. Measure the **System 1 (fast action expert)** per-call latency and the **System 2 (slow VLM reasoning)** per-call latency separately. Chapter 06 specifies the dual-system split.

Produce `groot-sanity.md` with:

- Install log highlights and version pins (Isaac Sim, GR00T release).
- Inference log for one scene.
- System 1 and System 2 latencies measured separately.
- Effective control rate achievable in deployment (System 1 running at its latency; System 2 cached and refreshed on a slower cadence).

### Part B — GR00T synthetic-data generation sketch

GR00T's pretraining mixture includes synthetic data generated via **GR00T-Mimic** and **GR00T-Dreams** in Isaac Sim. For this exercise you do **not** need to run them at scale; you need to understand the pipeline.

1. Read the GR00T paper's §3 (synthetic-data generation) carefully.
2. Produce `groot-synthetic-pipeline.md` describing:
   - How GR00T-Mimic amplifies real teleop traces into procedurally-varied synthetic trajectories.
   - How GR00T-Dreams generates novel synthetic trajectories from LLM-written task descriptions + Isaac Sim rollouts.
   - The hand-off to mod-104 (Isaac Sim is mod-104's territory) and mod-105 (domain randomisation applies to synthetic data).

### Part C — GR00T composition with mod-110 locomotion

GR00T N1 emits upper-body + base-task-target intent; mod-110's RL-trained whole-body controller handles the gait and fall-recovery. For the humanoid deployment surface:

Produce `groot-mod110-composition.md` sketching:

- The layered control stack: GR00T System 2 (plan, 1–3 Hz) → GR00T System 1 (action chunk, 20–30 Hz) → mod-110 locomotion controller (gait + whole-body, 200–500 Hz) → mod-102 inner-loop (1 kHz).
- The failure modes at each layer boundary — planner / action-expert / locomotion-controller / inner-loop — and who owns each.
- The eval metrics that cross layers: whole-body success rate; gait quality during manipulation; fall-event rate.

### Part D — RDT-1B inference walkthrough

1. Clone the `RoboticsDiffusionTransformer` repo and set it up.
2. Load the published RDT-1B checkpoint.
3. Run inference on a bimanual observation at the published DDIM-step default (and a couple of other step counts: 10, 20, 50).
4. Measure per-chunk latency at each DDIM-step count.

Produce `rdt1b-sanity.md` with:

- Install + load log.
- Per-chunk latency at each DDIM-step count.
- Effective control rate.
- One paragraph on where you would set DDIM steps for a production bimanual deployment given latency vs quality.

### Part E — Per-surface rubric defence

Produce `per-surface-rubric-defence.md` reproducing chapter 06's per-surface decision table with **your measurements** for GR00T and RDT-1B latency, and **chapter 03–05 numbers** for the OXE-anchored families:

| Surface | First-choice | Your measurement | Rationale (one paragraph) |
|---|---|---|---|
| Mobile manipulation | π₀.₅ | <exercise-04 latency> | ... |
| Humanoid | GR00T N1(.5) | <Part A latency> | ... |
| Bimanual dexterous | RDT-1B | <Part D latency at chosen DDIM> | ... |
| Dexterous single-hand | π₀ or RDT-1B | <picks one; cites> | ... |
| Surgical | OpenVLA fine-tune | <cites chapter 03 / exercise-02> | ... |
| Latency-critical | Octo-base | <exercise-03 latency> | ... |
| Language-flexible | OpenVLA | <exercise-02 latency> | ... |

## Requirements

- GR00T inference confirmed; System 1 / System 2 latency measured.
- GR00T synthetic-data pipeline documented at engineer depth.
- GR00T + mod-110 composition stack sketched.
- RDT-1B inference confirmed; DDIM-step trade-off measured.
- Per-surface rubric defence produced with your measurements.

## Starter guidance

- **Isaac Sim setup is the slowest part.** Budget half a day for first-time setup; the GR00T walkthrough itself is fast once Isaac is working.
- **GR00T is NVIDIA-stack-aligned.** Trying to run GR00T outside the Isaac ecosystem is possible but takes substantially more integration work. For this exercise, stay in Isaac.
- **System 2 cadence**: in deployment, System 2 (the VLM plan) runs at ~1 Hz; System 1 (the action expert) runs at 20–30 Hz. Measure them separately or your latency numbers will conflate them.
- **RDT-1B is a 1 B diffusion transformer**: inference-at-20-DDIM-steps is non-trivial. Expect ~5–10 Hz effective control rate at 20 steps on an A100; less on consumer GPUs. If 10 Hz does not fit your deployment, π₀'s flow-matching head is the fallback.
- **The composition sketch (Part C) does not require running mod-110**. It is a documentation exercise. If you want to go deeper, mod-110's PPO-based humanoid locomotion recipes are a follow-on.
- **For Part D, pick a publicly-available bimanual observation**: the RDT-1B repo publishes sample scenes. Do not improvise your own bimanual scene unless you have a real bimanual rig.

## Acceptance criteria

- [ ] `groot-sanity.md` reports inference + System 1 / System 2 latencies.
- [ ] `groot-synthetic-pipeline.md` describes GR00T-Mimic + GR00T-Dreams + the mod-104 / mod-105 hand-off.
- [ ] `groot-mod110-composition.md` sketches the layered control stack and per-layer failure modes.
- [ ] `rdt1b-sanity.md` reports per-chunk latency at 3 DDIM-step counts.
- [ ] `per-surface-rubric-defence.md` is filled with measurements for every row.
- [ ] All inference runs tagged with provenance (model revision, hardware).

## Stretch goals

- **Run GR00T-Mimic on a sample real-teleop trace.** Pick a short bimanual demo (your own or a public one); run it through GR00T-Mimic; capture the synthetic trajectories. This is a hands-on taste of GR00T's synthetic-data pipeline.
- **Post-train GR00T N1 on a small humanoid-shaped dataset.** The Isaac Lab repo has reference humanoid environments; collecting ~100 trajectories and post-training is a day-long exercise.
- **RDT-1B fine-tune on a bimanual task.** Pick a bimanual task (ALOHA-sim or your rig); fine-tune RDT-1B; eval against RDT-1B-zero-shot.
- **Compose GR00T with mod-110 on a humanoid in sim.** Run a whole-body eval (HumanoidBench) with GR00T as the upper-body controller and a mod-110 PPO policy as the locomotion controller. Chapter 06 sketches this; the stretch goal implements it.
- **RDT-1B distillation.** Apply a diffusion-model distillation (consistency / progressive) to RDT-1B; report the latency win and quality drop.
- **Compare GR00T's whole-body eval to a per-task baseline.** If you have HumanoidBench setup, run GR00T and a mod-107-trained PPO on the same tasks; compare.
