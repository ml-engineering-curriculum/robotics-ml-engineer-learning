# exercise-03: MuJoCo MJX GPU RL Scale-Out

**Estimated effort:** 3 hours

## Objective

Train a policy with **MuJoCo MJX** on a GPU at production-scale throughput: `num_envs ≥ 4096`, a pure-JAX rollout + PPO update loop, `jax.pmap` across multi-GPU, and the W&B tracking convention from chapter 05. The exercise's real goal is to internalise the **throughput discipline** of MJX — what keeps Python off the critical path, where the vmap fails, how to measure and defend env-steps-per-second per GPU per $.

## Prerequisites

- Chapters 04 and 05 of this module.
- JAX 0.4+ with CUDA / ROCm / TPU support; MuJoCo 3.x with MJX; `mujoco_playground` for reference tasks and training scripts; Flax or Haiku for the policy; Optax for the optimiser.
- A CUDA-capable GPU (≥ 16 GB VRAM); 2+ GPUs for the multi-GPU section (one GPU is acceptable with a note in the report).
- MuJoCo Menagerie for stock robot assets; a MuJoCo-compatible model of a quadruped (Unitree Go1, Go2, or ANYmal) or a manipulator.

## Problem statement

Pick a stock MuJoCo Playground task — `Go1JoystickFlatTerrain`, `AnymalCFlatTerrain`, or a single-joint `Cartpole` for debugging — or author your own simple task. Build the training loop from the ground up so you understand each piece; **do not** blindly `main.py` the Playground script.

### Part A — Pure-JAX environment

1. Create `mod105_ex03/env.py` with:
   - A `make_model()` that loads the MuJoCo XML and returns an `mjx.Model`.
   - An `init_state(key)` that returns an `mjx.Data` with a randomised initial condition.
   - A `step(data, action)` that applies the action and calls `mjx.step`.
   - An `obs_fn(data)` and a `reward_fn(data, action)` — both pure JAX, both vmap-safe.
   - A `terminated_fn(data)` returning a bool scalar.
2. Vectorise with `jax.vmap`. Run 1024 parallel envs and time one step on a single GPU. Expect 10k–100k env-steps / s for the simple tasks.

### Part B — DR applied via field broadcasting

3. Add a per-env DR vector. For a quadruped: body mass multiplier `U(0.8, 1.2)`, friction `U(0.5, 1.5)`, motor-gain multiplier `U(0.8, 1.2)`, actuator-delay step `U(0, 3)`. Apply by broadcasting into `mjx.Model` fields (`body_mass`, `geom_friction`, `actuator_gainprm`) per env (chapter 02's MJX pattern).
4. Confirm throughput is within 10 % of the no-DR number. If it is not, you have a non-vmap-safe operation on the hot path.

### Part C — PPO loop in pure JAX

5. Implement PPO in Optax + Flax / Haiku:
   - `rollout_fn(params, data_batch, key, horizon)` with `jax.lax.scan`.
   - `compute_gae(rewards, values, dones)` with `jax.lax.scan`.
   - `update_fn(params, batch, opt_state)` with `optax.chain(clip_by_global_norm, adam)`.
   - A `jit`'d full update step.
6. Train for ~10 minutes of wall-clock time on a single GPU. Log `train/*`, `rollout/*`, `env/*` to W&B.

### Part D — Scale to multi-GPU with pmap

7. Replicate `params` with `jax.device_put_replicated(params, jax.devices())`.
8. Wrap `rollout_fn` and `update_fn` with `jax.pmap`; synchronise gradients with `jax.lax.pmean`.
9. Run on 2+ GPUs; verify near-linear throughput scaling (within 20 % of linear).

### Part E — Throughput measurement and defence

10. Produce a `THROUGHPUT.md` reporting:
    - Env-steps / s on 1 GPU at `num_envs ∈ {256, 1024, 4096, 16384}`.
    - Env-steps / s on 2 GPUs at `num_envs ∈ {4096, 16384}` (if you have 2 GPUs).
    - Memory (`torch.cuda.memory_allocated()` equivalent via `jax.devices()[0].memory_stats()`).
    - Wall-clock to first-passing checkpoint (whatever your task's `pass` threshold is).
11. Explain any sub-linear scaling in a paragraph — what is the gate: physics step, policy forward, gradient sync, or buffer allocation?

### Part F — Export and parity with MuJoCo C

12. Export the trained policy as a TorchScript or `pickle` of Flax params + apply fn. Verify it runs via `jax.jit` without any Playground imports.
13. Roll out the same checkpoint in **MuJoCo (C)** (not MJX) with the same deterministic seed; compare reward curves over 10 episodes. Report the per-episode reward delta (should be small — MJX is not bit-identical to MuJoCo C, but functionally close).

## Requirements

- Training run logs the eight provenance keys from chapter 05 (`code_sha`, `asset_sha`, `sim_version`, `dr_config_hash`, `sysid_file_hash` if you integrate exercise 02, `task_id`, `seed`, `container_digest`, `gpu_sku`).
- `THROUGHPUT.md` is honest — do not report the first-step throughput (which is pre-compile). Warm up for ≥ 100 steps before measurement.
- Multi-GPU scaling report is included; if you only have one GPU, run two processes on it with `XLA_PYTHON_CLIENT_MEM_FRACTION` splits and report the degraded scaling instead.
- Parity run against MuJoCo C completes; the per-episode reward delta is within a stated bound.
- No Python callbacks on the hot path — a `JAX_LOG_COMPILES=1` run shows only a *few* compile events across the full training (compile at init + possibly on shape change; no recompilation loops).

## Starter guidance

- The `mujoco_playground` repo has reference scripts for Go1 / ANYmal / cartpole and reference hyper-parameters (learning rate, GAE λ, PPO clip). Start by reproducing one; then rewrite it in your repo.
- The first throughput measurement will be slow — the first `jit` compile is multi-minute on complex scenes. Warm-start by running a short dummy rollout before the timing window.
- **Donate buffers** with `donate_argnums` on your `jit`'d update. Memory does not grow if you donate; it balloons if you don't.
- Mixed precision: cast activations to `bfloat16`; keep physics `float32`. Flax `Dense(..., dtype=jnp.bfloat16)` is the pattern.
- **Do not** put the renderer in the JIT'd graph. Visualisation is cheap only after the JIT; keep it outside.
- Multi-GPU `pmap` with `vmap` nested inside is the canonical pattern — `pmap(vmap(step_fn))` for per-device batched rollout. Confirm your axis names do not collide.
- If multi-GPU is less than 1.5× of single-GPU, the policy or buffer is too small — the gradient sync dominates. Lower the policy size or raise `num_envs_per_device`.

## Acceptance criteria

- [ ] Pure-JAX env with vmap works at ≥ 10k env-steps / s on 1 GPU at `num_envs = 1024`.
- [ ] DR applied via broadcast; throughput within 10 % of no-DR run.
- [ ] PPO training loop runs end-to-end; reward curve monotonically increases on the chosen task.
- [ ] `jax.pmap` multi-GPU scaling run completed; results in `THROUGHPUT.md`.
- [ ] `THROUGHPUT.md` includes env-steps / s table (3+ env counts), memory numbers, wall-clock-to-pass.
- [ ] Parity run against MuJoCo C completed; delta reported.
- [ ] `JAX_LOG_COMPILES=1` output confirms no per-step recompile.

## Stretch goals

- **TPU run.** Submit the same training script to a TPU pod (Google Cloud TPU v5e / v5p via Colab or GKE). Compare throughput and $-per-env-step against GPU.
- **Recurrent policy.** Add an LSTM or GRU to the policy; show that the throughput cost is bounded.
- **Massively-parallel curriculum.** Add ADR (chapter 02); verify the throughput-cost of ADR is negligible under the broadcast pattern.
- **Cross-harness A/B.** Train the same task in Isaac Lab on the same GPU; compare env-steps / s and sample efficiency per PPO update.
- **MJX + `rsl_rl` interface bridge.** Wrap MJX as a `rsl_rl`-compatible vectorised env; defend whether it is worth doing or whether the JAX-native PPO is strictly better.
