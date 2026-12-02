# exercise-06: LIBERO Continual-Manipulation Eval

**Estimated effort:** 3 hours

## Objective

Run the **LIBERO** benchmark on a manipulation policy and report the two **continual-learning metrics** (FWT — forward transfer, NBT — negative backward transfer / forgetting) alongside the single-task success rate. Author the portion of the chapter-07 one-page report that covers continual-learning performance.

The exercise is the paired walkthrough for chapter 07's LIBERO section. LIBERO is the only published open manipulation benchmark that explicitly measures forgetting across sequential task training. Running it and reporting FWT + NBT is the single most informative signal for deployments that add tasks over time — home robots, warehouse robots that pick new SKUs, surgical robots that expand their procedure set.

## Prerequisites

- Chapter 07 of this module (mandatory); chapter 08 for the standard context.
- A manipulation policy capable of sequential multi-task training (ACT, Diffusion Policy, or a VLA head).
- Python 3.10+; `libero` cloned from [github.com/Lifelong-Robot-Learning/LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO); `robosuite` as its substrate.
- A GPU with ≥ 16 GB VRAM.
- Wandb project `robotics-ml-mod-109-ex06`.

## Problem statement

### Part A — Pick a policy + a LIBERO suite

Pick:

- **Policy**: ACT, Diffusion Policy, OpenVLA fine-tuned on LIBERO, Octo, or any policy that can be trained sequentially on multiple tasks.
- **LIBERO suite**: LIBERO-Spatial (10 tasks, spatial variation), LIBERO-Object (10 tasks, object variation), LIBERO-Goal (10 tasks, goal variation), or LIBERO-10 (10 harder tasks across all variations).

Produce `scope.md`: policy + suite + rationale.

### Part B — Baseline: single-task-at-a-time training

1. For each of the 10 tasks in your LIBERO suite, train the policy on that task alone with 50 demos.
2. Evaluate each trained policy on 20 trials.
3. Record in `single-task-baseline.csv`: `task, trial, success`.

This is the **upper bound**: the success rate achievable per task when continual learning is not a constraint.

### Part C — Continual training: sequential multi-task

1. Train the policy sequentially on tasks 1 → 2 → 3 → ... → 10. At each step, train on 50 demos of the current task; no replay of previous tasks' demos (unless you add replay as a stretch goal).
2. After training each task, evaluate the current policy on **all seen tasks (1..current)** on 20 trials each.
3. Record in `continual-training.csv`: `step, task_trained, task_evaluated, trial, success`.

### Part D — Compute the LIBERO metrics

In `libero-metrics.md`, compute and report:

- **FWT (forward transfer)**: average success rate immediately after training each task.
- **NBT (negative backward transfer / forgetting)**: for each task i, compute (success at time of task-i training) − (success after training task 10). A larger drop = more forgetting. Average across all i.
- **AUC (area under learning curve)**: integrate success over training steps.
- **Final success rate on all tasks** after training is complete.

Compare to the single-task-baseline (Part B) upper bound.

### Part E — Replay ablation (optional but recommended)

Repeat Part C with a simple replay strategy: when training task i, also include 10 demos from each earlier task. Report how NBT changes.

Produce `replay-ablation.md`.

### Part F — Fill the LIBERO row of the chapter-07 template

In `libero-row.md`, write the LIBERO row of the chapter-07 one-page template:

- Which LIBERO suite.
- Final success rate on all tasks (IQM + Wilson CI).
- FWT + NBT + AUC.
- Promotion-gate thresholds (from chapter 07; e.g., final success ≥ 70%, NBT ≤ 20pp).
- Pass / fail per the threshold.

### Part G — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A:

- "Why is NBT a load-bearing number for home-robot deployments?"
- "Your NBT is X pp. What replay budget would reduce it to Y pp?"
- "Why did you pick LIBERO-Spatial over LIBERO-Goal?"
- "Your FWT is lower than the published baseline — explain."
- "If a reviewer asked 'is this continual-learning policy production-ready?', how would you answer with your numbers?"

## Requirements

- `scope.md` identifies policy + suite.
- Single-task baseline trained on all 10 tasks; `single-task-baseline.csv` has the data.
- Continual training on all 10 tasks sequentially; `continual-training.csv` has the data with per-step per-task eval.
- `libero-metrics.md` computes FWT, NBT, AUC, final success rate.
- `libero-row.md` reproduces the LIBERO row of the chapter-07 one-pager.
- `rehearsal-notes.md` has 5 Q&A pairs.
- All runs in wandb project `robotics-ml-mod-109-ex06`.

## Starter guidance

- **LIBERO is RoboSuite-based** — if you did exercise-05, the setup is familiar.
- **Start with LIBERO-Spatial** — it is the simplest suite and the published results are most accessible. LIBERO-10 is hardest.
- **The LIBERO repo has baseline implementations** for several policies — if your policy matches one of the baselines, the integration is trivial. If not, budget time for the integration.
- **Single-task baseline is important** — without it, you cannot defend the continual drop.
- **Training 10 tasks sequentially is faster than you expect**: each task is ~15–30 min at 50 demos. Budget ~4 hours for the full sequential run; ~8 hours if you run the replay ablation.
- **FWT is often similar to single-task baseline** — the policy learns each task well at first; the forgetting is in NBT.
- **Expected NBT**: for a vanilla IL policy with no replay, 30–60 pp forgetting is normal. Replay reduces this to 10–20 pp.
- **LIBERO-10 is multi-step** — the 10 tasks each have multi-stage structure. Expected success rates are 30–60%, not 90%+.
- **Published baselines**: the LIBERO paper reports specific numbers per policy per suite; compare yours. Report the gap honestly.

## Acceptance criteria

- [ ] `scope.md` names policy + suite.
- [ ] Single-task baseline complete on all 10 tasks; CSV has data.
- [ ] Continual sequential training complete; CSV has data for each (training step × evaluated task).
- [ ] FWT, NBT, AUC, final success rate reported in `libero-metrics.md`.
- [ ] `libero-row.md` reproduces the chapter-07 row.
- [ ] `rehearsal-notes.md` has 5 Q&A pairs.
- [ ] Wandb logs for all runs.

## Stretch goals

- **Run the replay ablation** (Part E) if not already done. Measure the NBT reduction at 5, 10, 20 replay demos per earlier task.
- **Run a second LIBERO suite** (e.g., Object after Spatial). Compare which suite has the biggest NBT for your policy.
- **Run LIBERO-10** — the hardest suite with the strongest signal for multi-task performance.
- **Compare two policies on LIBERO**: ACT vs Diffusion Policy, or IL vs VLA. Which has better FWT? Which has lower NBT?
- **LwF / EWC baseline**: implement a simple continual-learning method (Learning without Forgetting or Elastic Weight Consolidation) and measure its impact on NBT.
- **Pair with exercise-05**: the chapter-07 one-page template now has rows 1 (ManiSkill), 2 (RoboSuite) from exercise-05 and row 3 (LIBERO) from this exercise. Only row 4 (COLOSSEUM / deployment-mirror) is left.
- **Submit to the LIBERO leaderboard** if your policy is a published baseline; follow their submission convention.
