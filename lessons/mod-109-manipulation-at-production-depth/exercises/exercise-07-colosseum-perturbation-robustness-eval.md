# exercise-07: COLOSSEUM Perturbation-Robustness Eval

**Estimated effort:** 3 hours

## Objective

Run the **COLOSSEUM** benchmark on a manipulation policy, report per-axis success-rate drop under **each of the 14 perturbation axes** and under **compositional perturbation**, and complete the chapter-07 one-page portfolio report.

The exercise is the paired walkthrough for chapter 07's COLOSSEUM section. COLOSSEUM is the only published open benchmark that systematically varies 14 perturbation axes on top of RLBench tasks. The per-axis generalisation gap is the single most honest "what will actually happen in deployment" number a researcher can produce; the compositional-perturbation number is its production proxy.

## Prerequisites

- Chapter 07 of this module (mandatory); chapter 08 for the standard context.
- A manipulation policy trained on RLBench or portable to it (Transporter, CLIPort, PerAct, RVT, RVT-2, or a VLA with RLBench fine-tuning).
- Python 3.10+; `rlbench` + `pyrep`; `colosseum` from [github.com/robot-colosseum/robot-colosseum](https://github.com/robot-colosseum/robot-colosseum).
- GPU ≥ 16 GB VRAM.
- Wandb project `robotics-ml-mod-109-ex07`.

## Problem statement

### Part A — Pick a policy + 5 RLBench tasks

Pick:

- **Policy**: any manipulation policy trained on RLBench. If you did exercise-02, your Transporter / CLIPort baseline needs retraining on RLBench; alternatively use PerAct or RVT public checkpoints.
- **Tasks**: 5 RLBench tasks that span difficulty — a simple pick-and-place, a multi-step task, an articulated-object task.

Produce `scope.md`.

### Part B — Train / load the baseline

1. Train your policy (or load a public checkpoint) on the standard RLBench distribution for your 5 tasks.
2. Evaluate on 50 trials per task on the standard (unperturbed) RLBench distribution.
3. Record `rlbench-baseline.csv`.

### Part C — Run each of the 14 COLOSSEUM axes

For each of the 14 perturbation axes:

1. Set up COLOSSEUM with that axis perturbed.
2. Run 25 trials per task on the perturbed distribution (5 tasks × 25 trials × 14 axes = 1750 trials).
3. Record per-axis per-task success rate in `colosseum-per-axis.csv`.

The 14 axes (from chapter 07):

1. Object pose; 2. Object colour; 3. Object texture; 4. Object size; 5. Camera viewpoint; 6. Camera FOV; 7. Lighting intensity; 8. Lighting colour; 9. Background texture; 10. Distractor objects; 11. Table texture; 12. Occlusion; 13. Robot appearance; 14. Compositional (multiple axes at once).

### Part D — Compute the generalisation-gap per axis

In `generalisation-gap.md`:

- For each (task, axis): report success rate; gap vs baseline (unperturbed).
- Aggregate: IQM success across tasks per axis; IQM gap per axis; max gap across axes.
- Produce a **generalisation-gap-plot**: x-axis = perturbation axis, y-axis = success rate; one bar per axis + the baseline.

### Part E — Compositional perturbation deep-dive

The compositional axis is the production proxy — it varies multiple axes at once.

1. Run **100 trials per task on the compositional axis** (5 × 100 = 500 trials).
2. Report mean + IQM + Wilson CI.
3. Compare to the single-axis mean; the compositional gap is typically wider than any single axis.

### Part F — Fill the COLOSSEUM row of the chapter-07 template

In `colosseum-row.md`, write the COLOSSEUM row of the chapter-07 one-page template:

- Compositional perturbation success rate + IQM + Wilson CI.
- Per-axis table (14 rows).
- Max gap, worst-case axis.
- Promotion-gate threshold check.

### Part G — Complete the chapter-07 one-page portfolio report

If you have completed exercises 05 and 06, you now have:

- Row 1 (in-distribution ManiSkill): from exercise 05.
- Row 2 (held-out RoboSuite): from exercise 05.
- Row 3 (LIBERO continual): from exercise 06.
- Row 4 (COLOSSEUM compositional): from this exercise.

In `chapter-07-portfolio-report.md`, assemble the full one-page report using the chapter-07 template. Include the promotion-gate pass/fail per row.

### Part H — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A:

- "Your policy's worst axis is 'object colour' with a 30 pp drop. Is that surprising?"
- "The compositional gap is 40 pp — is this policy deployable?"
- "Which axis would you prioritise for domain-randomisation training to close the gap?"
- "Why is the camera-viewpoint axis such a strong signal for the Transporter class of policies?"
- "If someone asks 'can we just use the compositional number as the headline', what's your response?"

## Requirements

- `scope.md` names policy + 5 tasks.
- RLBench baseline run on 50 trials per task.
- All 14 COLOSSEUM axes run on 25 trials per (axis, task) = 1750 trials.
- Compositional axis run on 100 trials per task = 500 trials.
- `generalisation-gap.md` with per-axis gap table and plot.
- `colosseum-row.md` reproduces the chapter-07 row.
- `chapter-07-portfolio-report.md` assembles the full portfolio report using rows 1–2 from exercise-05, row 3 from exercise-06, and row 4 from this exercise.
- `rehearsal-notes.md` has 5 Q&A pairs.
- All runs in wandb project `robotics-ml-mod-109-ex07`.

## Starter guidance

- **COLOSSEUM runs on top of RLBench + PyRep + CoppeliaSim** — this stack can be tricky to set up on headless clusters. Budget 1–2 hours for the install.
- **RLBench's task set differs from ManiSkill's** — if your policy's embodiment doesn't match, use PerAct or RVT (both of which have RLBench pretrained weights).
- **1750 + 500 trials is a lot**. If simulation speed is slow, reduce to 15 trials per (axis, task) = 1050 trials; the Wilson CI widens from ±7pp to ±10pp but the conclusions are usually the same.
- **Expected gap**: for a policy without explicit DR training, the per-axis gap is 10–30pp; the compositional gap is 20–40pp. For a well-DR-trained policy, expect single-digit gaps on 7–10 of the 14 axes and larger on the remaining 3–7.
- **Worst axes are usually**: camera viewpoint, object colour (if the policy relies on visual features), occlusion. Best axes: table texture (ignored by most policies), robot appearance (also often ignored).
- **The compositional axis is harder than the max single-axis**: compositional perturbations compound. If the single-axis mean gap is 20pp, expect the compositional gap to be 30–40pp.
- **Plot carefully**: the bar chart should sort axes by gap size; a chapter-07-ready plot makes the weakest axis visible immediately.

## Acceptance criteria

- [ ] `scope.md` names policy + 5 tasks.
- [ ] Baseline run: 50 trials per task × 5 tasks.
- [ ] All 14 axes run: 25 trials per (axis, task).
- [ ] Compositional axis run: 100 trials per task.
- [ ] `generalisation-gap.md` has the per-axis gap table + plot.
- [ ] `colosseum-row.md` reproduces the chapter-07 row.
- [ ] `chapter-07-portfolio-report.md` assembles the full one-page report (rows 1–4 filled if exercises 05 + 06 are complete; otherwise row 4 only).
- [ ] `rehearsal-notes.md` has 5 Q&A pairs.
- [ ] Wandb logs for all runs.

## Stretch goals

- **Train with domain randomisation**: retrain your policy with aggressive DR on the axes COLOSSEUM measures. Rerun COLOSSEUM; measure the lift. This is the operational fix for the perturbation-robustness gap.
- **Per-task worst-axis analysis**: for each task, which perturbation axis hits it hardest? Does the axis depend on task structure?
- **Compare two policies**: run COLOSSEUM on a Transporter + CLIPort vs a VLA baseline. Which policy is more robust to each axis?
- **Sim-to-real validation**: for one scene, build a real-world analogue with the same perturbation axes (colour, lighting, distractor); measure the real-world generalisation gap vs the simulated COLOSSEUM gap. Do they correlate?
- **Submit to the COLOSSEUM leaderboard** if applicable; follow their submission convention.
- **Author the completed chapter-07 portfolio report as a candidate for the chapter-08 manipulation standard's quarterly review**. Hand to the standard-maintainer (yourself, in this role) as the evidence packet for the next version bump.
