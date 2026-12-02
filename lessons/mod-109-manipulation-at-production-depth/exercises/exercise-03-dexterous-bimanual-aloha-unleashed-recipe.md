# exercise-03: Dexterous / Bimanual ALOHA Unleashed Recipe

**Estimated effort:** 4 hours

## Objective

Reproduce the **ALOHA Unleashed** scaled-IL recipe (chapter 05) for a bimanual task on the published simulated ALOHA environment, measure the demo-count → success-rate curve, and defend the IL / RL / hybrid choice on your results. Optionally extend to a dexterous-hand platform (chapter 04).

The exercise is the paired walkthrough for chapters 04 and 05. You will experience the scaling behaviour of IL on bimanual tasks first-hand: at 20 demos success is poor; at 200 it is reasonable; at 1000+ (if compute permits) it approaches the published numbers. You will also implement one of the chapter-04 dexterous recipes (in-hand reorientation RL, pure IL tool use, or hybrid) and compare.

## Prerequisites

- Chapters 04 and 05 of this module (mandatory).
- Mod-106 chapters 03 (ACT) and 05 (ALOHA Unleashed) for the IL recipe depth.
- Mod-107 ch 03 (massively-parallel RL on IsaacLab) for the dexterous-RL option.
- CUDA GPU ≥ 24 GB VRAM for the diffusion-policy training step; ≥ 48 GB preferred for the full Unleashed recipe.
- Python 3.10+; `lerobot` with LeRobot ACT and Diffusion Policy implementations; the ALOHA simulated environment.
- For the dexterous-option stretch: access to Isaac Lab + a dexterous-hand asset (Allegro is bundled; Shadow and LEAP are community-provided).
- Wandb project `robotics-ml-mod-109-ex03`.

## Problem statement

### Part A — Train ACT on a bimanual simulated task

1. Clone [github.com/huggingface/lerobot](https://github.com/huggingface/lerobot). Install the ACT + ALOHA extras.
2. Pick **one simulated ALOHA task** from the LeRobot-bundled catalogue: `aloha_sim_transfer_cube` or `aloha_sim_insertion`.
3. Train ACT on **20, 50, 200 demos** (three training configurations).
4. Evaluate each trained policy on **50 trials** with 3 seeds (150 trials per config).
5. Record in `act-results.csv`: `task, demos, seed, success_rate`.

### Part B — Train Diffusion Policy (the Unleashed head) on the same task

Repeat Part A with the Diffusion Policy head instead of ACT:

1. Use LeRobot's Diffusion Policy implementation.
2. Train on 20, 50, 200 demos.
3. Evaluate on 150 trials per config.
4. Record in `diffusion-results.csv`.

### Part C — Plot the ALOHA Unleashed claim

In `scaling-curve.md`, plot success rate vs demo count for both ACT and Diffusion Policy. Overlay ALOHA Unleashed's published claim for the task (if directly comparable).

Defend in the one-pager:

- Does your 200-demo success rate match the published trend?
- At what demo count does Diffusion Policy start winning over ACT (if ever)?
- What demo budget would you project for 90% success on the task?

### Part D — Pick a chapter-04 dexterous sub-task and implement one recipe

Pick **one** of the following:

**Option D.1 — In-hand reorientation (RL)**. On Isaac Lab:

- Use the bundled Allegro-in-hand-reorientation task (or Shadow if your Isaac Lab version has it).
- Train PPO for 500M–2B environment steps with domain randomisation.
- Report success rate vs training-step curve.

**Option D.2 — Tool use (IL)**. On ALOHA Unleashed-style setup:

- Pick a tool-use task from the ALOHA Unleashed task set (if your sim has one) or build a simple screwdriver-grasp task.
- Train Diffusion Policy on 200 demos.
- Report success rate.

**Option D.3 — Hybrid pinch grasping (BC + residual RL)**. Based on HIL-SERL:

- Train BC on 100 demos of a pinch-grasping task.
- Fine-tune with residual RL for 10–100 real-trial iterations in sim.
- Report success rate pre- and post-residual.

For each option, produce `dexterous-recipe-results.md` with:

- The task you picked and why.
- The training curve.
- Final success rate.
- A one-paragraph defence of why this recipe family wins on this task (chapter 04 defended choices).

### Part E — The IL / RL / hybrid trade-off defence

In `recipe-choice-defence.md`, reproduce chapter 04 section "The per-sub-task defended choice" table, then add a column: **"your measurement on this sub-task"** with pointer to the relevant results CSV or figure.

For each row where you have direct measurement, defend or amend the chapter 04 claim.

### Part F — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A:

- "Why did Diffusion Policy need more data than ACT to reach 80% on the transfer-cube task?"
- "Your in-hand reorientation RL plateaus at 70%. Is that the literature's number, or should you have reached 85%?"
- "Would you pick ACT or Diffusion Policy on a production deployment with a 100-demo budget per task?"
- "Where is the biggest sim-to-real risk on your dexterous policy?"
- "What would an ALOHA Unleashed-style scaling run cost in compute for your team, and is it worth it?"

## Requirements

- ACT trained on 3 demo counts × 3 seeds.
- Diffusion Policy trained on 3 demo counts × 3 seeds.
- Scaling curve in `scaling-curve.md` with defence.
- One dexterous sub-task implemented per Options D.1–D.3; results in `dexterous-recipe-results.md`.
- `recipe-choice-defence.md` reproduces chapter 04's table with your measurements.
- `rehearsal-notes.md` has 5 Q&A pairs.
- Wandb project `robotics-ml-mod-109-ex03`.

## Starter guidance

- **LeRobot's ALOHA sim is the easiest starting point** — use `aloha_sim_transfer_cube` for Part A if you are new to the setup; it is well-supported by LeRobot's defaults.
- **ACT trains in ~1 hour per config** on a modern GPU. Diffusion Policy is ~2–3 hours.
- **Seed count matters**: 1 seed is noise; 3 seeds gives reasonable error bars. Do not skip.
- **For the dexterous RL option (D.1)**: Isaac Lab's `AllegroHandCubeOrientation` (or similar) is the bundled task. 500M steps is ~4–8 hours on 8x A100; scale down if your resources are tighter.
- **For the tool-use option (D.2)**: ALOHA Unleashed's bundled tasks require the full ALOHA Unleashed codebase + their demo corpus; if not accessible, build a simple screwdriver-grasp task in `aloha_sim`.
- **For the hybrid option (D.3)**: HIL-SERL residual RL is implemented in [github.com/rail-berkeley/serl](https://github.com/rail-berkeley/serl). Follow their pinch-grasping tutorial.
- **Common failure**: training diverges due to action-normalisation mismatch. Check that the LeRobot dataset's action statistics match the training config.
- **Published ALOHA Unleashed scaling**: expect 95%+ on in-distribution tasks at 1000+ demos; your 200-demo results should hit 70–85%.
- **Ablation watch**: the 4-camera setup is load-bearing; if you drop to 2 cameras, success drops significantly (reproduce this if time permits as a stretch).

## Acceptance criteria

- [ ] ACT trained on 3 demo counts × 3 seeds on one simulated ALOHA task; `act-results.csv` has the data.
- [ ] Diffusion Policy trained on same configurations; `diffusion-results.csv` has the data.
- [ ] `scaling-curve.md` has the demo-count vs success-rate plot with ACT + Diffusion Policy; defence of chapter 05's claim.
- [ ] One dexterous sub-task implemented (Option D.1, D.2, or D.3); results in `dexterous-recipe-results.md`.
- [ ] `recipe-choice-defence.md` reproduces chapter 04's defended-choice table with your measurements.
- [ ] `rehearsal-notes.md` has 5 Q&A pairs.
- [ ] All runs logged in wandb.

## Stretch goals

- **Train ALL three dexterous options** (D.1, D.2, D.3). Compare the recipe families' success-vs-cost on your hardware.
- **Full ALOHA Unleashed reproduction** on one task at 1000+ demos. Compare to your 200-demo baseline.
- **ACT vs Diffusion Policy at the published 1000-demo scale** — if compute permits, push the scaling curve to the published regime.
- **Introduce tactile** (chapter 06) into the dexterous RL (D.1): add DIGIT (via TACTO) to the observation; measure the lift.
- **Camera ablation**: train Diffusion Policy with 2 vs 4 cameras; measure the gap. Pin the result in your team's deployment notes.
- **VLA fine-tune comparison**: fine-tune π₀ or RDT-1B on the same 200-demo dataset; compare to your IL head. Does the VLA pretraining pay off at this scale?
- **Hardware pilot**: if you have access to an ALOHA 2 rig, transfer one of your sim policies. Report the sim-to-real gap.
