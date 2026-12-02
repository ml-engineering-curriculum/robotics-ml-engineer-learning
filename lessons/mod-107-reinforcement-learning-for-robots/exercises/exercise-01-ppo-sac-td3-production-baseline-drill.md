# exercise-01: PPO / SAC / TD3 Production-Baseline Drill

**Estimated effort:** 3 hours

## Objective

Reproduce **PPO**, **SAC**, and **TD3** on a canonical continuous-control task set (`dm_control` or Gymnasium MuJoCo), apply chapter 03's production-baseline checklist to each run, and produce the one-page report that defends the chapter-03 claim: *each of the three algorithms earns a specific task shape, and the rubric picks between them in under a minute*.

The exercise is the production-drill baseline — you are not expected to beat state-of-the-art anything. You are expected to internalise the three algorithms' operational properties (stability, sample efficiency, hyperparameter forgiveness) by running them side by side with the chapter's reporting discipline.

## Prerequisites

- Chapters 01, 02, and 03 of this module (mandatory).
- A Linux workstation with a CUDA-capable GPU (≥ 8 GB VRAM); one GPU is sufficient.
- Python 3.10+ and a working install of **Stable-Baselines3** (`pip install "stable-baselines3[extra]"`) and **CleanRL** (clone the repo).
- `gymnasium`, `mujoco` (the Python package; `>= 3.0`), `rliable`, `statsmodels`, `wandb`.
- A W&B account; create a project `robotics-ml-mod-107`.
- Optional: `dm_control` for the parallel dm-suite task.

## Problem statement

### Part A — Stand up the PPO baseline

1. Pick three continuous-control tasks from Gymnasium's MuJoCo suite: `HalfCheetah-v4`, `Hopper-v4`, `Humanoid-v4`.
2. Train **PPO** on each task using the SB3 reference config from chapter 03 (`n_envs=16`, `n_steps=2048`, `batch_size=64`, `n_epochs=10`, `gamma=0.99`, `gae_lambda=0.95`, `clip_range=0.2`). `total_timesteps=1_000_000` per task.
3. Run with **5 seeds** per task (`seed ∈ {0, 1, 2, 3, 4}`).
4. Log every run to W&B with the provenance tags from chapter 09 section 7 (`code_sha`, `env_id`, `env_version`, `algo="ppo@sb3=<version>"`, `seed`, `config_hash`).

### Part B — Stand up the SAC baseline

5. Same three tasks. Train **SAC** with the SB3 reference config (`buffer_size=1_000_000`, `batch_size=256`, `tau=0.005`, `ent_coef="auto"`, `target_entropy="auto"`, `train_freq=1`, `gradient_steps=1`). `total_timesteps=1_000_000`.
6. 5 seeds × 3 tasks.
7. Same provenance tags, with `algo="sac@sb3=<version>"`.

### Part C — Stand up the TD3 baseline

8. Same three tasks. Train **TD3** with the SB3 reference config (`policy_delay=2`, `target_policy_noise=0.2`, `target_noise_clip=0.5`, `NormalActionNoise(sigma=0.1)`, `net_arch=[400, 300]`). `total_timesteps=1_000_000`.
9. 5 seeds × 3 tasks.
10. Same provenance tags, with `algo="td3@sb3=<version>"`.

### Part D — Compute the reporting discipline

11. Collect the per-seed final-return numbers (mean of last 10 eval episodes for each run).
12. Normalise per task to the published PPO human-level or best-reported return (document the normalisation choice).
13. Use `rliable` to compute:
    - **IQM** with 95 % stratified bootstrap CI for each of PPO / SAC / TD3 across the three tasks.
    - **Performance profile** across all (task, seed) pairs.
    - **Probability of improvement** of SAC vs PPO, TD3 vs SAC, PPO vs TD3.
14. Compute the per-task **Wilson CI** on the `fraction of seeds achieving ≥ threshold return` (pick a threshold at 80 % of the max per task).

### Part E — Re-run one condition with CleanRL

15. Pick one `(algo, task)` combination. Re-run the same seeds using the **CleanRL** single-file implementation.
16. Compare the final returns to the SB3 baseline. Explain any gap: implementation differences, library-version drift, seed assignment differences.
17. Keep the comparison as a single row in your W&B project tagged `exercise-01-cleanrl-sanity`.

### Part F — Report

18. Produce `REPORT.md`:
    - Task set + motivation.
    - For each `(algo, task)` row: final-return mean + std + Wilson CI on the threshold-hit proportion.
    - The `rliable` IQM-and-CI table across all three algorithms.
    - The `rliable` performance-profile plot.
    - The `rliable` probability-of-improvement matrix.
    - The CleanRL sanity row + explanation.
    - One paragraph per algorithm: *when does this algorithm earn its slot, in your run's evidence*. Cite chapter 03's rubric.
    - The ten-bug checklist from chapter 03 for each algorithm — mark each bug "not hit", "hit and fixed" (with the fix), or "hit and ignored" (with the reason).

## Requirements

- All runs logged to W&B with chapter 09 section 7 provenance tags.
- 5 seeds per `(algo, task)` combination (15 runs per algorithm; 45 runs total).
- `REPORT.md` reports IQM + stratified bootstrap CI via `rliable`; raw mean / std is not sufficient on its own.
- Wilson CI reported on at least one success-rate-shaped metric.
- The CleanRL sanity row is in the same W&B project.

## Starter guidance

- Use **`SubprocVecEnv`** with `n_envs = 16` for PPO; single env for SAC / TD3 unless you are chasing wall-clock.
- **VecNormalize** must be on for PPO, off for SAC / TD3 (SAC's reward sensitivity handles it internally via entropy tuning). Save the normaliser with the PPO checkpoint.
- The SB3 `Monitor` wrapper logs episode returns correctly for `rliable` consumption; don't hand-roll this.
- `rliable`'s `get_interval_estimates` with `reps=50000` is the paper default; keep it there.
- The CleanRL script (`ppo_continuous_action.py` / `sac_continuous_action.py` / `td3_continuous_action.py`) is a single file; `uv run` or `python` it directly with `--seed` / `--env-id` overrides.
- A **common pitfall:** SB3's `VecNormalize` keeps running stats; if you load a checkpoint into a fresh `VecNormalize`, the stats are wrong. Save and restore together.
- Another pitfall: `gymnasium.make("HalfCheetah-v4")` on some systems silently falls back to `v3` if the `mujoco` package is not installed. Pin `mujoco >= 3.1` and verify the env version at startup.
- For humanoid specifically, SAC often outperforms PPO at this sample budget; your PPO row at Humanoid may be worse — that is an expected finding, not a bug.

## Acceptance criteria

- [ ] PPO, SAC, TD3 each trained on all three tasks with 5 seeds (45 runs total) logged to W&B with provenance tags.
- [ ] `REPORT.md` contains the per-`(algo, task)` final-return table with IQM + bootstrap CI per algorithm.
- [ ] `REPORT.md` contains the `rliable` performance profile and PoI matrix.
- [ ] `REPORT.md` contains the Wilson CI on the threshold-hit proportion.
- [ ] The CleanRL sanity row's final-return is within 10 % of the SB3 baseline's, or the gap is explained.
- [ ] Ten-bug chapter-03 checklist is filled in per algorithm.
- [ ] The report ends with one paragraph per algorithm defending its rubric slot, citing specific numbers from your run.

## Stretch goals

- **Massively-parallel PPO.** Install `rl_games` or `rsl_rl`; re-run PPO on a quadruped locomotion task (`ANYmal` or `Unitree A1`) in Isaac Lab (mod-105 ch 05 harness). Compare env-steps-per-second and wall-clock-to-convergence against SB3's PPO on `HalfCheetah-v4`. Report the ratio.
- **Hyperparameter forgiveness ablation.** For each algorithm, perturb the learning rate by `± 50 %` (three LR values). Measure the IQM drop. The forgiveness ranking (SAC > PPO > TD3) should emerge; if it does not, explain.
- **Replay-buffer size sweep for SAC.** Sweep `buffer_size ∈ {100k, 300k, 1M, 3M}` on `Hopper-v4`. Measure IQM at 1M env-steps. Explain the shape.
- **Target KL early-stop ablation for PPO.** Turn `target_kl` on (`0.02`) and off. Measure the IQM drop on `Humanoid-v4`.
- **Tianshou cross-check.** Re-run SAC on `Hopper-v4` using Tianshou's SAC (chapter 04). Compare final return and wall-clock to SB3.
- **CleanRL custom.** Fork CleanRL's PPO; add Engstrom et al. 2020's four implementation details explicitly as toggles; produce a 2x2 ablation.
