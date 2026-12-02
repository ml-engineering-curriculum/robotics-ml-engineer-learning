# exercise-01: BC vs DAgger Baseline Drill

**Estimated effort:** 3 hours

## Objective

Reproduce **behavioral cloning (BC)** and **DAgger** on the LeRobot-shipped `pusht` task (or an equivalent short-horizon single-arm task from LeRobot's hub), measure the compounding-error signature on both, and produce the one-page report that defends the chapter-02 claim: *DAgger's `O(T·ε)` bound is observable, not just theoretical*.

The exercise is deliberately the baseline drill — you are not expected to beat state-of-the-art anything. You are expected to *internalise* the covariate-shift argument by producing it as a curve on your own run.

## Prerequisites

- Chapters 01 and 02 of this module (mandatory).
- A Linux workstation with a CUDA-capable GPU (≥ 8 GB VRAM — this exercise fits on a workstation).
- Python 3.10+ and a working `lerobot` install (follow the project README).
- A W&B account; create a project `robotics-ml-mod-106`.
- (Optional) A Gym-compatible wrapper around a second simulator for the DAgger expert — PushT has a scripted expert in LeRobot; for an ALOHA task, use the ALOHA sim's scripted expert.

## Problem statement

### Part A — Train the BC baseline

1. Pick one of the LeRobot `pusht` / `aloha_sim_transfer_cube_scripted` / `aloha_sim_insertion_scripted` tasks. Pin the dataset: `repo_id="lerobot/<task>"`, `revision="<tagged-version>"`.
2. Train a plain **BC MLP** policy head — observation → 2-layer MLP → action — with:
   - **L1 loss** (chapter 02).
   - **Action normalisation** pulled from `dataset.stats`.
   - **AdamW, lr 1e-4, wd 1e-4**, batch 64, ~50k steps.
3. Log every training run with the W&B provenance tags from chapter 07 (`code_sha`, `dataset_repo_id`, `dataset_revision`, `policy_class="bc"`, `seed`, etc.).

### Part B — Measure the compounding-error signature on BC

4. Build an evaluation harness that runs the BC policy for horizons `T ∈ {10, 25, 50, 100, 200}` steps in the matching LeRobot env.
5. Compute **per-horizon success rate** across 64 episodes per horizon.
6. Plot success vs horizon. The expected shape: near-flat until some horizon, then a steep drop.

### Part C — Implement DAgger with the scripted expert

7. Use the scripted expert that ships with the chosen task. Implement the DAgger loop from chapter 02:
   - Round 0: train BC on 100 expert episodes.
   - Round 1–5: roll out `π_i`; collect 20 episodes per round; label each visited state with the scripted expert's action; aggregate; retrain from scratch.
8. Log the dataset size after each round, and the per-round eval success rate on horizon `T = 100`.

### Part D — Measure the DAgger compounding-error signature

9. After DAgger round 5, re-run the per-horizon evaluation from Part B.
10. Overlay the BC and DAgger success-vs-horizon curves. Expectation: DAgger's curve degrades less steeply as horizon grows.

### Part E — Report

11. Produce `REPORT.md`:
    - Task picked and why.
    - BC baseline config + final success rate.
    - BC success-vs-horizon curve.
    - DAgger round-by-round dataset-size and success curve.
    - DAgger success-vs-horizon curve overlaid with BC's.
    - **The gap you measured** between BC and DAgger at horizon `T = 200`.
    - A one-paragraph discussion: does your measurement support the chapter-02 claim that DAgger's bound is linear in `T` while BC's is quadratic? If not, why not?

## Requirements

- BC and DAgger runs both logged to W&B with provenance tags from chapter 07.
- Dataset `revision` is a tag or commit SHA, not a branch pointer.
- Both policies evaluated on at least 64 episodes per horizon, 5 horizons.
- DAgger ran at least 5 rounds and included at least 100 expert-labelled episodes beyond the initial BC dataset.
- `REPORT.md` includes both curves, the gap table, and the discussion paragraph.

## Starter guidance

- The LeRobot `pusht` dataset and the diffusion-policy project both publish a scripted expert — use the former; it is lighter to set up.
- Keep the BC MLP tiny (≤ 128 hidden units, 2 layers). You are measuring the *statistical* property of BC, not model capacity.
- The compounding-error signature is more visible on the ALOHA tasks than on PushT because PushT has a reset-forgiving reward. If possible run both.
- A common pitfall: forgetting to reset the dataset's `stats` between BC and DAgger rounds. The DAgger-aggregated dataset has a different action distribution; recompute `stats.json` per round.
- Keep the DAgger expert-query rate honest. If your expert is slow to query, cache its responses but do not re-use them across rounds (the expert's own policy is deterministic, so the labels on a repeated state are the same — but the dataset version changes).

## Acceptance criteria

- [ ] BC training run logged with provenance; `REPORT.md` cites the W&B URL.
- [ ] BC success-vs-horizon curve for at least 5 horizons × 64 episodes per horizon.
- [ ] DAgger 5-round loop completed; per-round eval success logged.
- [ ] DAgger success-vs-horizon curve overlaid with BC's.
- [ ] `REPORT.md` contains both curves, the horizon-200 gap table, and the discussion paragraph.
- [ ] If the measured gap is < 10 pp at horizon `T = 200`, the report explains why (e.g. the task's short horizon, scripted-expert label noise).

## Stretch goals

- **HG-DAgger simulation.** Rather than query the scripted expert on every state, introduce an "operator fatigue" model — the expert is only queried when a learned safety classifier flags the state. Compare the operator-query count vs the final success rate.
- **Action normalisation ablation.** Train BC with and without action normalisation; measure the gap. This is the single most common silent-failure bug in chapter 02's bug list.
- **Dataset-revision pinning CI check.** Write the GitHub Action (or equivalent) that fails the CI job when a training config references `revision="main"`. Add it to your repo.
- **BC on a second rig.** Re-run the BC baseline on a *different* LeRobot dataset for the same task (if available). Report the cross-rig performance gap — a preview of the dataset-provenance arguments in chapter 07.
- **Compounding-error attribution.** For each failed episode in your BC eval, record the first step at which the policy's action deviates by > 1σ from the dataset's action distribution. Plot the histogram of first-deviation step — the chapter-02 covariate-shift argument predicts a long tail.
