# exercise-05: ManiSkill and RoboSuite Benchmark Sweep

**Estimated effort:** 2 hours

## Objective

Run the **ManiSkill** and **RoboSuite / MimicGen** benchmarks on a manipulation policy of your choice (from exercises 02, 03, or a published checkpoint), report the results using the chapter-07 evaluation template, and produce the first slice of the **four-benchmark portfolio** report for your deployment surface.

The exercise is a **benchmarking drill** — you are not training a new policy, you are running an existing one through two of the four chapter-07 benchmarks (LIBERO and COLOSSEUM land in exercises 06 and 07). By the end you have the first two rows of the chapter-07 one-page evaluation template filled in with real measurements and Wilson confidence intervals.

## Prerequisites

- Chapter 07 of this module (mandatory); chapter 08 for the standard context.
- Mod-107 ch 08 for the reporting-discipline substrate (Wilson / Clopper-Pearson, IQM, rliable).
- A manipulation policy: pick from exercise-02 (Transporter / CLIPort), exercise-03 (ACT / Diffusion Policy), a published checkpoint (OpenVLA / Octo / π₀ / RDT-1B from mod-108), or a baseline you trained elsewhere.
- Python 3.10+; `maniskill2` (or `maniskill3`); `robosuite`; `mimicgen`; `rliable` for aggregation; `scipy` for Wilson CIs.
- Wandb project `robotics-ml-mod-109-ex05`.

## Problem statement

### Part A — Pick a policy and a deployment surface

Pick one policy + surface combination from:

- **Transporter / CLIPort** from exercise-02 → surface = **short-horizon pick-and-place** (home-robot).
- **ACT / Diffusion Policy** from exercise-03 → surface = **bimanual single-arm or bimanual coordinated** (ALOHA-style home).
- **A published VLA checkpoint** (OpenVLA, Octo, π₀) → surface = **multi-task language-conditioned manipulation**.

Produce `scope.md`: policy + surface + the chapter-07 promotion-gate thresholds you would set.

### Part B — Run ManiSkill eval

1. Install ManiSkill 2 or 3 (whichever matches your policy's embodiment).
2. Pick **5 tasks** from ManiSkill that match your deployment surface (pick-and-place subset if your policy is for pick-and-place; mobile subset if mobile; etc.).
3. Run **50 trials per task per seed × 3 seeds** = 750 trials across the 5 tasks.
4. Record: per-task success rate, Wilson 95% CI, mean and IQM across tasks (via rliable).

Produce `maniskill-results.csv` (`task, seed, trial, success`) + `maniskill-summary.md` with the per-task + aggregated numbers.

### Part C — Run RoboSuite + MimicGen eval

1. Install `robosuite`.
2. Pick **3 tasks** from RoboSuite's benchmark set appropriate to your surface.
3. If your policy was trained on a RoboSuite task, evaluate directly. If not, you have two options:
   - Use **MimicGen** to generate a demonstration set for your policy's architecture, retrain briefly, and evaluate.
   - OR evaluate your policy's zero-shot transfer (expect lower numbers).
4. Run **50 trials per task × 3 seeds**.
5. Record as in Part B.

Produce `robosuite-results.csv` + `robosuite-summary.md`.

### Part D — Measure the generalisation gap

For each benchmark, split the eval into:

- **In-distribution** (same scenes / objects / layouts as the training data).
- **Held-out** (unseen object or scene variation, as the benchmark supports).

Report:

- Per-task in-dist and held-out success rate.
- Per-task gap (pp).
- Aggregate IQM in-dist and held-out; aggregate gap.

Produce `generalisation-gap.md`.

### Part E — Fill the chapter-07 one-page report template

In `evaluation-report.md`, reproduce the chapter-07 one-page template with your measurements:

- Deployment: (your surface).
- Policy: (your family + checkpoint).
- Benchmark portfolio: fill rows 1 (in-distribution) and 2 (held-out) with the Part B + C + D numbers. Leave rows 3 (COLOSSEUM) and 4 (deployment-mirror) for exercises 07 and the real-robot test.
- Statistical substrate: specify CI method (Wilson), rliable version, seed + trial counts.
- Promotion gate: pick thresholds from chapter 07's table; indicate which rows pass.

### Part F — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A:

- "Your ManiSkill aggregate IQM is X% — how was it computed?"
- "The gap between in-dist and held-out is Y pp. Is that acceptable?"
- "Why didn't you use MimicGen to generate more training demos before running the eval?"
- "Which ManiSkill task is the weakest, and why?"
- "If someone proposes to replace Wilson with 'mean ± SE', what's your response?"

## Requirements

- `scope.md` names the policy + surface + chapter-07 thresholds.
- ManiSkill eval: 5 tasks × 150 trials each = 750 trials; CSV + summary.
- RoboSuite eval: 3 tasks × 150 trials each = 450 trials; CSV + summary.
- Generalisation-gap report for both benchmarks.
- `evaluation-report.md` reproduces chapter-07's template with rows 1 and 2 filled in.
- `rehearsal-notes.md` has 5 Q&A pairs.
- All runs logged in wandb.

## Starter guidance

- **ManiSkill 3 is GPU-accelerated**; use it if your policy is compatible. ManiSkill 2 is older but has more published baselines.
- **50 trials per task × 3 seeds** is the minimum; your Wilson CI width at n=150 is ±~4pp. If your task runtime is slow (e.g., mobile manipulation), 50 × 1 seed is acceptable with wider CIs.
- **MimicGen takes time to configure correctly**. If your policy's embodiment / action space matches a MimicGen-bundled task, use it; otherwise skip MimicGen for this exercise and run zero-shot.
- **rliable's `score_to_iqm`** is the one you want; see [github.com/google-research/rliable](https://github.com/google-research/rliable) for examples.
- **Scipy Wilson CI** is at `scipy.stats.binomtest(k, n).proportion_ci(confidence_level=0.95, method='wilson')`. Do not use the default Clopper-Pearson at this sample size.
- **Published baselines exist** for most ManiSkill tasks; compare your policy's number to the published baseline. If you are 20+ pp above, suspect a measurement bug; if you are 20+ pp below, suspect training or input-mapping bug.
- **The generalisation gap is often larger than people expect** — 15–30pp for a trained policy on an out-of-distribution object variation. Report honestly.
- **Multi-task aggregation with mean** is the trap chapter 07 warns about. Use IQM.

## Acceptance criteria

- [ ] `scope.md` names the policy + surface + thresholds.
- [ ] ManiSkill eval complete with 50+ trials × 3 seeds × 5 tasks; summary in `maniskill-summary.md`.
- [ ] RoboSuite eval complete with 50+ trials × 3 seeds × 3 tasks; summary in `robosuite-summary.md`.
- [ ] Generalisation gap reported for both benchmarks.
- [ ] `evaluation-report.md` reproduces chapter-07's one-page template with rows 1 and 2 filled in.
- [ ] Wilson CIs computed for all headline numbers.
- [ ] `rehearsal-notes.md` has 5 Q&A pairs.
- [ ] Wandb logs for all runs.

## Stretch goals

- **Full chapter-07 portfolio preview**: run LIBERO (exercise 06) and COLOSSEUM (exercise 07) in parallel and fill rows 3 and 4 of the one-pager.
- **Cross-policy comparison**: run two policies through the same benchmark subset; report the delta. Which policy wins on which task family?
- **Sim-to-real pilot**: if you have access to real hardware, run a small 10-trial deployment-mirror eval alongside the benchmarks. Report the real-vs-sim gap in the one-pager.
- **Submit to a public leaderboard** if the benchmark supports it (ManiSkill has a leaderboard tradition).
- **MimicGen scaling study**: for one task, run MimicGen to generate 10x the demos; retrain; measure the lift. This is the sample-efficiency curve chapter 07 referenced.
- **Reproduce a published baseline exactly** on one benchmark task. Report the gap between your reproduction and the paper's number; hypothesise the cause.
