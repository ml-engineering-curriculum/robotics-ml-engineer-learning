# exercise-03: DreamerV3 Model-Based RL Walkthrough

**Estimated effort:** 3 hours

## Objective

Reproduce **DreamerV3** on a dense-reward continuous-control task and a sparse-reward pixel-based task, defend chapter 06's claim that *one hyperparameter configuration works across task shapes*, and quantify the sample-efficiency / interpretability trade-off against a model-free SAC baseline.

## Prerequisites

- Chapters 01, 02, 03, and 06 of this module (mandatory).
- A Linux workstation with a CUDA-capable GPU (≥ 12 GB VRAM — DreamerV3's world model + imagination batch is memory-hungry).
- Python 3.10+ and a working install of the authors' **`dreamerv3`** reference (JAX) *or* a well-maintained PyTorch port (document which).
- `dm_control`, `mujoco >= 3.1`, `rliable`, `statsmodels`, `wandb`.
- A W&B account; project `robotics-ml-mod-107`.

## Problem statement

### Part A — Pick the two tasks

1. Pick one **dense-reward continuous-control** task: `dm_control cheetah-run` or `walker-walk`.
2. Pick one **sparse-reward or pixel-based** task: `dm_control reacher-hard` (sparse) or Crafter (`crafter_reward`), from the DreamerV3 paper's table.

### Part B — Train DreamerV3 with the paper defaults

3. Train DreamerV3 with the **xlarge or large** paper configuration — **do not retune hyperparameters** (`imag_horizon=15`, `batch_length=64`, `batch_size=16`, `train_ratio=16`, `lr=1e-4`, symlog + two-hot heads).
4. Train for **1M env-steps** on the dense task and **1M env-steps** on the sparse / pixel task.
5. Run with **3 seeds** per task. Provenance tag per chapter 09 section 7 (include `dreamerv3@jax=<version>` or port version).

### Part C — Train the SAC baseline

6. Train **SAC** (SB3 defaults from chapter 03) on the same dense task at `1M` env-steps. 3 seeds.
7. Train **SAC** on the same sparse / pixel task. If SAC on pixels requires a conv encoder, use SB3's `CnnPolicy` or the DrQ-v2-style pattern; if SAC cannot handle the task at this sample budget, log that fact and move on.

### Part D — Compute the reporting discipline

8. Compute **IQM + 95 % bootstrap CI** for DreamerV3 and SAC per task.
9. Compute the **sample-efficiency curve** — eval return vs env-steps — for both methods on both tasks. Overlay on one plot per task.
10. Compute **wall-clock-to-threshold** (eval return `≥` a declared threshold) for both methods per task.

### Part E — Imagination-quality diagnostics

11. From the DreamerV3 run on the dense task, extract three diagnostic metrics as chapter 06 requires:
    - **Reconstruction loss** on a held-out validation set of 32 real rollouts.
    - **Reward-head calibration** — scatter plot of predicted vs. true reward over 1000 held-out transitions.
    - **Imagination-vs-real return gap** — at 3 eval checkpoints, compare the `λ`-return in imagination vs. the realised return in the env.
12. Plot each one; identify whether any fail the chapter 09 section 8 threshold (20 pp imagination gap triggers review; 50 pp blocks deployment).

### Part F — Report

13. Produce `REPORT.md`:
    - The two tasks and why they span the "dense" and "sparse / pixel" shapes.
    - DreamerV3 and SAC final-return numbers with IQM + CI per task.
    - The two sample-efficiency plots (one per task).
    - The wall-clock-to-threshold table.
    - The three imagination-quality diagnostic plots.
    - One paragraph defending the chapter-06 claim: *one hyperparameter config across tasks*. Did DreamerV3's single config work? Where did it underperform SAC? Does the sample-efficiency curve support the chapter-06 claim that MBRL amplifies sample budget?
    - Note on hardware + wall-clock: DreamerV3's `train_ratio=16` is expensive per env-step; report the GPU-hours.

## Requirements

- 6 DreamerV3 runs + at least 3 SAC runs logged to W&B with provenance.
- `REPORT.md` with the sample-efficiency overlay, the wall-clock-to-threshold table, the three imagination-quality plots, and the IQM + CI headline per task.
- The imagination-quality diagnostics are computed on held-out data (not the training rollout).

## Starter guidance

- **DreamerV3's reference JAX implementation** is the authoritative version. On a CUDA-only cluster, a PyTorch port is acceptable; name the port's repo and version.
- `dm_control` tasks have a canonical reward scale; log the raw reward *and* the `symlog`-ed reward for the reward-head calibration check.
- **Common pitfall:** DreamerV3's `train_ratio=16` means the number of gradient updates per env-step is 16 by default; at `1M` env-steps you are doing `16M` gradient steps. On a single consumer GPU this is multiple days. Reduce `train_ratio` to 8 (paper's small config) only if wall-clock demands.
- Another pitfall: the discrete-latent categorical VAE can collapse at small `β_KL`. If the prior-posterior KL plateaus at 0, raise `β_KL` or shrink the latent.
- **Imagination-quality diagnostics:** log them during training (every 10k steps) so you can plot trajectories in `REPORT.md`.
- A viable alternative is to run on the **Atari-100k** subset (small tasks with the paper's small config) if GPU budget is tight — but then you lose the robotics-relevance of `dm_control`.

## Acceptance criteria

- [ ] DreamerV3 runs on both tasks logged with provenance.
- [ ] SAC baseline runs logged with provenance (or the "SAC cannot do this at the budget" finding is documented with the run that failed).
- [ ] `REPORT.md` contains IQM + 95 % CI per method per task.
- [ ] `REPORT.md` contains the sample-efficiency overlay, the wall-clock-to-threshold table, and the three imagination-quality diagnostic plots.
- [ ] The imagination-vs-real return gap is reported; if > 20 pp, the report discusses the implication.
- [ ] The report takes a position on the chapter-06 "one config across tasks" claim, with evidence.

## Stretch goals

- **TD-MPC2 cross-check.** Install TD-MPC2's reference implementation; run on the dense task with its paper defaults. Compare sample-efficiency and wall-clock to DreamerV3. Comment on when MPC-based planning would be preferred for a robotics deployment.
- **Imagination-horizon ablation.** Sweep `imag_horizon ∈ {5, 10, 15, 25}`; measure IQM + the imagination-vs-real gap. Explain the trade-off.
- **Symlog + two-hot ablation.** Disable either; measure the training stability. The paper's claim is that both are load-bearing — can your run reproduce the failure mode?
- **On-robot sample budget simulation.** Limit the dense task's env-steps to 50k. Compare DreamerV3 and SAC; this is the "real-robot sample budget" argument chapter 06 defends.
- **World-model latent probes.** From a held-out set of rollouts, train a linear probe from the DreamerV3 latent to a known state variable (e.g. the cheetah's torso height). Report the R². An interpretability warm-up for mod-111's safety review.
- **RLlib DreamerV3 cross-check.** Train DreamerV3 via RLlib; compare one seed's final return and GPU-hours.
