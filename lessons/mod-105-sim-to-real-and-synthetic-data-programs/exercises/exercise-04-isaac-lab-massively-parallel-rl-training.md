# exercise-04: Isaac Lab Massively-Parallel RL Training

**Estimated effort:** 3 hours

## Objective

Scale an Isaac Lab training run to `num_envs = 4096+` on a single GPU, then to multi-GPU with `torchrun --distributed`, with DR + ADR + the W&B tracking convention from chapter 05, and produce a **throughput budget + scaling report** the organisation can reuse for budgeting future training runs. Unlike exercise 03 (which rebuilds the PPO loop from scratch in JAX), this exercise uses the shipped `rsl_rl` / `skrl` / `RL Games` backend — the engineering work is the **harness**, not the algorithm.

## Prerequisites

- Chapters 04, 05 of this module.
- Mod-104 exercise 05 (Isaac Lab env wrapping) — you need an Isaac Lab task.
- Exercises 01 and 02 of this module (recommended; you reuse the DR config and the sysID file).
- Isaac Sim 4.x + Isaac Lab 2.x; CUDA GPU with ≥ 16 GB VRAM; 2+ GPUs for the multi-GPU section (one GPU acceptable with notes).
- A W&B project `robotics-ml-mod-105`.

## Problem statement

Take the task from exercise 01 (or a stock Isaac Lab locomotion task — `Isaac-Velocity-Flat-Anymal-D-v0` is a good target). Ship it to production-scale training.

### Part A — Single-GPU scale-up

1. Start from your working `Isaac-MyTask-v0` registration. Apply the DR + ADR from exercise 01 and (if done) the sysID-narrowed DR from exercise 02.
2. Run the shipped `rsl_rl/train.py` with `num_envs ∈ {256, 1024, 4096, 8192, 16384}`.
3. Measure env-steps / s and wall-clock per PPO update for each.
4. Record peak GPU memory. Record where OOM happens (if it does).
5. Identify the **throughput sweet spot** — the `num_envs` after which env-steps / s per GPU-$ no longer scales.

### Part B — Fix a throughput regression

6. Introduce one of these three throughput regressions **intentionally** (choose one), measure the drop, and fix it:
   - Add a Python side-effect inside `ObservationsCfg` that calls `.item()` on a tensor (breaks tensor fast-path).
   - Add an `EventCfg` reset that walks per-env in Python (breaks batched reset).
   - Disable `headless` mode (brings the renderer onto the hot path).
7. Report: throughput before, throughput after, throughput after the fix.

### Part C — Multi-GPU scale-up

8. Launch with `torchrun --nproc_per_node=2 scripts/reinforcement_learning/rsl_rl/train.py --task Isaac-MyTask-v0 --num_envs 4096 --headless --distributed`.
9. Measure: throughput at `num_envs_per_device = 2048` on 2 GPUs vs `num_envs = 4096` on 1 GPU.
10. If you have 4+ GPUs, scale to `--nproc_per_node=4` and report scaling efficiency.

### Part D — The W&B tracking convention

11. Confirm every W&B run tags the eight provenance keys from chapter 05.
12. Confirm every run publishes to the namespaces `train/*`, `rollout/*`, `env/*`, `dr/*`, `safety/*`.
13. Log at least one rollout video per 50 updates to `rollout/video`.
14. Upload the final checkpoint and `dr_config.yaml` as versioned W&B Artefacts.

### Part E — Reproducibility

15. Set `seed=42` in the env config and `--seed 42` on the training script.
16. Run the same training twice; verify the first 20 PPO updates produce identical `train/loss_policy` to 6 decimal places (CPU side) or within a stated small tolerance on GPU.
17. If you cannot reproduce, document which non-determinism source is responsible (cuBLAS, cuDNN, scatter-reductions). Pin the known-non-deterministic op list.

### Part F — The throughput budget report

18. Author `THROUGHPUT_BUDGET.md`:
    - Table of env-steps / s × num_envs × GPU count.
    - $ per million env-steps (you can quote a cloud GPU spot price or an in-house cost basis).
    - Wall-clock to first-passing checkpoint on this task.
    - Projected cost of a production training run (e.g. 1B env-steps).
    - The single bottleneck axis (physics, policy, rendering, reset) and the next engineering move that would relax it.

## Requirements

- Training runs log all eight provenance keys; W&B Artefacts for checkpoints and DR config exist and are versioned.
- `THROUGHPUT_BUDGET.md` covers all five bullets.
- The intentional regression + fix cycle is documented with before / after numbers.
- Multi-GPU scaling efficiency is reported (even if sub-linear, with explanation).
- Reproducibility result is honest — either deterministic across runs or with a documented non-determinism source.

## Starter guidance

- Isaac Lab's `rsl_rl` reference training script is at `scripts/reinforcement_learning/rsl_rl/train.py`. Do not fork it; add your task registration and pass flags.
- The single biggest throughput killer is a **per-env Python side effect** in observations / rewards / events. Use `torch.profiler.profile` scoped around one PPO update to find it.
- The reset path is the second biggest. Prefer the batched-reset APIs (`write_root_pose_to_sim(poses, env_ids)` with a tensor `env_ids`, not a Python loop).
- Multi-GPU launch sometimes fails on the second GPU's Isaac Sim init — the Omniverse extension sometimes takes a different code path on non-primary devices. The error usually says "OpenUSD stage not found." Launching with `OMNI_KIT_NO_WINDOW=1` resolves it.
- Rendering on the hot path: `--headless` is mandatory for training; the viewer is for debug only. Even with `--headless`, if any `isaaclab.sensors.Camera` is in the scene and not using `enable_perspective_camera=False` during RL steps, you pay the render cost.
- For reproducibility, the `TORCH_DETERMINISTIC_ALGORITHMS=1` and `CUBLAS_WORKSPACE_CONFIG=:4096:8` environment variables are required; even then, scatter-reductions remain non-deterministic on GPU.

## Acceptance criteria

- [ ] Single-GPU throughput table with 5 env counts recorded.
- [ ] Throughput sweet spot identified and defended.
- [ ] One intentional regression + fix cycle documented.
- [ ] Multi-GPU run completed; scaling efficiency reported.
- [ ] All W&B runs have full provenance tags; artefacts versioned.
- [ ] Rollout video logging works and shows the policy succeeding.
- [ ] Reproducibility experiment run; result documented (deterministic or with named non-det source).
- [ ] `THROUGHPUT_BUDGET.md` covers all five bullets and includes a projected-cost estimate.

## Stretch goals

- **ML-platform submission.** Package the training run as a SkyPilot / Determined / Argo job spec (the chapter 05 contract). Submit it to a cluster; show the exact same provenance tags survive the round-trip.
- **A/B against MJX.** Run exercise 03's MJX task and compare throughput and sample-efficiency per PPO update. Which harness wins on which axis?
- **Cost model.** Fit a simple cost model: `wall_clock_to_pass = f(num_envs, num_gpus)`. Use it to decide whether a hyper-parameter sweep should scale `num_envs` or scale `num_gpus`.
- **Mixed-precision.** Switch the policy to `bfloat16`; measure throughput and sample-efficiency change.
- **Dynamic ADR + scheduler coupling.** When ADR widens, the task gets harder and reward drops; show that the scheduler (`learning_rate`, PPO clip) can be coupled to the ADR schedule to maintain a stable update size.
- **Multi-task curriculum.** Add a second task (reach + lift) and show that training both tasks interleaved beats single-task training on a held-out out-of-distribution task.
