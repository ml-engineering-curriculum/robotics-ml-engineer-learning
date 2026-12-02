# exercise-02: ACT + ALOHA Recipe Walkthrough

**Estimated effort:** 4 hours

## Objective

Reproduce the **Action Chunking Transformer (ACT) + ALOHA** recipe from chapter 03 on the LeRobot `aloha_sim_transfer_cube_scripted` (or `aloha_sim_insertion_scripted`) dataset, measure the action-chunking ablation that chapter 03 defends, and understand the temporal-ensembling and CVAE-posterior-collapse failure modes by inducing and fixing each.

By the end, you should be able to defend — with a curve from your own run — why action chunking improves over single-step BC and why the CVAE's KL weight is load-bearing for multi-modal tasks.

## Prerequisites

- Chapters 01, 02, 03 of this module.
- Completed exercise-01 (you will reuse the BC baseline).
- A workstation with a CUDA GPU ≥ 16 GB VRAM.
- `lerobot` installed with the `aloha` extras; the sim-only path is fine (no ALOHA hardware required).
- W&B project `robotics-ml-mod-106`.

## Problem statement

### Part A — Baseline ACT reproduction

1. Train ACT on `lerobot/aloha_sim_transfer_cube_scripted` (pin `revision`) with the chapter-03 defaults: `chunk_size=100`, `kl_weight=10`, ResNet-18 encoders per camera, ~100k steps.
2. Enable **temporal ensembling** at inference with the chapter-03 default decay `m = 0.01`.
3. Log the training run with full provenance (chapter 07 keys).
4. Evaluate for 64 episodes on held-out initial conditions.

### Part B — Action-chunk ablation

5. Train three ACT variants with `chunk_size ∈ {1, 25, 100}` (same other hyperparameters, same seed set).
6. `chunk_size = 1` is effectively the single-step policy; it should exhibit the chapter-02 compounding-error signature.
7. Report per-chunk-size success rate over 64 episodes.
8. Plot success vs chunk size. Expectation: a monotone-improving curve with the gap biggest between 1 and 25.

### Part C — Temporal-ensembling ablation

9. Take the `chunk_size = 100` ACT and run three eval variants:
   - No temporal ensembling (execute the whole chunk open-loop, re-query every 100 steps).
   - Temporal ensembling with `m = 0.01` (paper default).
   - Temporal ensembling with `m = 0.1` (more weight on recent chunks).
10. Report success rate and compute the per-timestep action-jitter (L1 difference between consecutive executed actions). Expectation: no-ensembling has visible chunk-boundary jitter; `m = 0.01` is smoothest.

### Part D — Induce and fix posterior collapse

11. Re-train ACT with `kl_weight = 0.1` (chapter 03's posterior-collapse trap). Train for the same number of steps.
12. Measure the **KL term's magnitude** over training. Expectation: it drops near zero and stays there.
13. Evaluate on the multi-modal `aloha_sim_transfer_cube_scripted` task — the paper's claim is that a too-low `kl_weight` loses the multi-modality.
14. Re-train with `kl_weight = 50`; measure KL magnitude and eval success.
15. Report the three KL-weight runs side by side.

### Part E — Report

16. Produce `REPORT.md`:
    - ACT baseline training config + eval success.
    - Action-chunk ablation table + plot.
    - Temporal-ensembling ablation table + jitter numbers.
    - Posterior-collapse ablation table + KL-magnitude curves.
    - One paragraph defending the chapter-03 recommendation: "action chunking, temporal ensembling, and `kl_weight ≥ 10` are the three settings a staff engineer insists on in review."

## Requirements

- All ACT runs logged to W&B with provenance keys from chapter 07.
- Dataset `revision` is pinned (not a branch pointer).
- Three chunk-size runs completed and plotted; three temporal-ensembling eval variants completed; three KL-weight runs completed.
- `REPORT.md` includes every table, plot, and the closing paragraph.

## Starter guidance

- The LeRobot ACT config expects the ALOHA dataset to have exactly the schema documented in chapter 07. If you built your own dataset, confirm the camera names and state dims match.
- Posterior collapse happens *during training* — log the KL loss per step from the start; waiting until the end makes diagnosing it harder.
- Temporal ensembling increases forward-pass count by `k×` — budget inference compute accordingly. On an A100 this is comfortable; on a 4090 running at 50 Hz with `k = 100`, it is tight.
- A quick sanity-check for action-chunk training: the loss curve for `chunk_size = 1` should be noticeably higher than for `chunk_size = 100` within the first 5k steps, because the longer chunk gives the network more temporal context.
- Keep seeds consistent across runs. The chunk-size and KL-weight gaps are small enough that a bad seed can hide them.

## Acceptance criteria

- [ ] Baseline ACT training run with full provenance, evaluated on 64 episodes.
- [ ] Chunk-size ablation on `{1, 25, 100}` with success-vs-chunk-size plot.
- [ ] Temporal-ensembling ablation on `{none, m=0.01, m=0.1}` with jitter metric.
- [ ] Posterior-collapse ablation on `kl_weight ∈ {0.1, 10, 50}` with KL-magnitude trajectories logged.
- [ ] `REPORT.md` with the three ablations and the closing one-paragraph defence.

## Stretch goals

- **Wrist-camera ablation.** Train ACT with the wrist cameras masked. Measure the success-rate drop; the paper reports 20–50 pp on bimanual tasks. Confirm (or refute) on your rig.
- **Camera-dropout augmentation.** Add random per-camera dropout (`p = 0.1`) during training to force the policy to use all cameras. Compare against the baseline.
- **Chunk-size × task-horizon.** Sweep `chunk_size` on a shorter task (e.g. a reach task) and on a longer task (e.g. `aloha_sim_insertion_scripted`). Report the chunk-size that is optimal per task; confirms the chapter-03 claim that the right `k` is task-dependent.
- **ACT on a Mobile ALOHA-style action space.** Extend the action space to 16-DoF by concatenating a zero base-velocity signal; retrain; measure whether the baseline ACT gracefully handles the extra DoFs (pre-exercise-05 preview).
- **Replace the CVAE with a diffusion head.** Chapter 04 territory; good preview of the recipe swap. Re-run on the same task; compare performance and inference latency.
