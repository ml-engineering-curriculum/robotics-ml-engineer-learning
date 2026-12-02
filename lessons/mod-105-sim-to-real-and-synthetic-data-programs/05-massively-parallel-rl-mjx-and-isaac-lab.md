# Massively-Parallel RL Training with MuJoCo MJX and Isaac Lab

## Motivation

Rudin et al. (CoRL 2021) showed that a quadruped locomotion policy can be trained in *minutes* instead of days by running thousands of robot copies in parallel on a single GPU. That paper validated the parallel-env pattern that has become the default for sim-to-real RL. Two implementations of the pattern are the industry standard today:

- **Isaac Lab** — PhysX 5 on GPU, PyTorch-native, Gymnasium-compatible, the harness mod-104 chapter 06 set up.
- **MuJoCo MJX** — MuJoCo's step function ported to JAX / XLA, batched across GPU or TPU with `jax.vmap` / `pmap`.

Shipping either one at production scale is more than "set `num_envs=4096`." The engineer owns the throughput budget, the observation / action pipelines on the hot path, the tensor-batched DR (chapter 02), the sysID coupling (chapter 03), the distributed scale-out across GPUs, the W&B telemetry convention that lets the organisation reproduce any deployed policy, and the ML-platform contract that turns a training script into a scheduled job.

This chapter writes the production training recipe. The RL algorithms themselves (PPO, SAC, TD-MPC, off-policy data flywheels) are the scope of mod-107 — this module's job is the **harness that mod-107 runs on**.

## Learning objectives

- Author a **MuJoCo MJX** RL training loop with `jax.vmap`-batched environments, pure-JAX rollout and update, and `pmap` across GPUs.
- Author an **Isaac Lab** RL training run at scale (`num_envs=4096+`, multi-GPU `torchrun`, multi-node), with sim-time DR and tensor-batched observations.
- Measure and defend **throughput** (env-steps per second per GPU per $) across both harnesses; identify the common throughput killers (Python side effects, renderer in the hot path, reset-time per-env Python).
- Author the **W&B tracking convention** every run adopts — namespaces, media logging, provenance keys (code SHA, asset SHA, sim version, DR config hash, sysID file hash).
- Ship the **ML-platform contract** (container image, job spec, dataset layout, checkpoint format, metric schema, run provenance) — the mod-104 chapter 06 contract applied to this module's training workloads.

## Reading pointers

- Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2021. [arXiv:2109.11978](https://arxiv.org/abs/2109.11978).
- Viktor Makoviychuk et al. *Isaac Gym*. NeurIPS 2021 D&B. [arXiv:2108.10470](https://arxiv.org/abs/2108.10470).
- Google DeepMind. [*MJX documentation*](https://mujoco.readthedocs.io/en/stable/mjx.html) and the [*MuJoCo Playground*](https://github.com/google-deepmind/mujoco_playground) reference tasks.
- Nikita Rudin, David Hoeller, Marco Hutter. [`rsl_rl`](https://github.com/leggedrobotics/rsl_rl) — PPO/A2C implementation.
- Denys Makoviichuk, Viktor Makoviychuk. [`rl_games`](https://github.com/Denys88/rl_games).
- Antonin Raffin et al. *Stable-Baselines3*. JMLR 22(268), 2021.
- Weights & Biases. [*W&B documentation*](https://docs.wandb.ai/) — specifically the sweep, artefact, and experiment-tracking APIs.
- John Schulman et al. *Proximal Policy Optimization Algorithms*. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347). The algorithm the parallel-env pattern most often uses.

## Why parallel envs

PPO (and most on-policy actor-critic methods) is throughput-bound. The policy gradient's variance drops with the number of trajectories sampled before each update; the wall-clock-per-update is dominated by env steps, not by the neural net. Running `N` envs in parallel inside a single process reduces per-step Python overhead to `O(1/N)` of the serial case.

Three distinct levels of parallelism:

1. **Per-env parallelism inside one process.** `jax.vmap` for MJX; CUDA tensor broadcasting for Isaac Lab. This is where the 100×–10000× speed-up comes from.
2. **Multi-GPU parallelism inside one node.** `jax.pmap` or `torchrun --nproc_per_node=8`. Linear scaling if the env is throughput-bound and the policy fits in one GPU.
3. **Multi-node parallelism across a cluster.** `torch.distributed` over NCCL; JAX multi-host. The ML platform owns the scheduling.

The engineering principle: **push work into tensor ops; keep Python off the step function's critical path.**

## Part A — MuJoCo MJX at production scale

### The MJX mental model

MuJoCo's C step function is serial. MJX re-implements the same step in pure JAX. The model becomes `mjx.Model` (a PyTree); the state becomes `mjx.Data` (a PyTree); a step is:

```python
import jax
import jax.numpy as jnp
from mujoco import mjx

model = mjx.put_model(mujoco.MjModel.from_xml_path("scene.xml"))

@jax.jit
def step_fn(data, ctrl):
    data = data.replace(ctrl=ctrl)
    data = mjx.step(model, data)
    return data

# Vectorise over a batch dim
batched_step = jax.vmap(step_fn, in_axes=(0, 0))
```

`batched_step(data_batch, ctrl_batch)` steps `N` envs in parallel on the GPU. The compile is JIT-cached; the first step is slow, subsequent steps are fast.

### A minimal rollout loop

```python
def rollout(model, params, key, n_envs, n_steps):
    datas = jax.vmap(lambda _: mjx.make_data(model))(jnp.arange(n_envs))

    def body(carry, _):
        datas, key = carry
        key, subkey = jax.random.split(key)
        obs = extract_obs(datas)                        # vmap'd
        actions, _ = policy.apply(params, obs, subkey)  # batched forward
        datas = batched_step(datas, actions)
        reward = reward_fn(datas, actions)              # vmap'd
        done = termination_fn(datas)                    # vmap'd
        datas = jax.lax.cond(done.any(), reset_done, lambda x: x, datas)
        return (datas, key), (obs, actions, reward, done)

    (datas, _), traj = jax.lax.scan(body, (datas, key), None, length=n_steps)
    return datas, traj
```

Every function is pure JAX; the whole rollout JITs into a single XLA graph. There is **no Python on the critical path** — not for obs extraction, not for reset, not for the reward.

### Scaling to multi-GPU with pmap

```python
n_devices = jax.local_device_count()
n_envs_per_device = 2048
total_envs = n_envs_per_device * n_devices

params_replicated = jax.device_put_replicated(params, jax.devices())

@jax.pmap
def pmap_rollout(params, key):
    return rollout(model, params, key, n_envs_per_device, n_steps=64)
```

PPO's policy update is `jax.lax.pmean`-synchronised across devices. See the MuJoCo Playground repo for canonical reference training scripts.

### The MJX throughput checklist

- **Topology-invariant batched model.** All envs share the same `mjx.Model` structure (same number of bodies, geoms, joints). Per-env *scalar* variation via broadcast fields is fine (chapter 02's dynamics DR pattern); per-env *topology* variation (different arm length, different wheel count) breaks the vmap and kills throughput.
- **No renderer on the step function.** Visual DR with MJX is handled by (a) applying material / light randomisation inside the shared XML and (b) doing render-time perturbations in a separate pipeline. Keep the step function purely dynamics.
- **Fixed-length rollouts.** `jax.lax.scan` wants a static `length`. Variable-length episodes are handled by masking the loss, not by variable-length scans.
- **Donate buffers.** `jax.jit(..., donate_argnums=(...))` reuses memory for buffers you overwrite; essential to fit large `N` in GPU memory.
- **Mixed precision.** `jnp.bfloat16` activations for the policy; `float32` for physics. Isaac Lab defaults are similar.

Reasonable targets on a single H100 for a simple cartpole / reach task: **200k–1M env-steps / s** at `num_envs = 4096` to `16384`. For a quadruped walking task with contact-rich interaction: **50k–200k / s**. These are order-of-magnitude figures; publish *your* numbers per task alongside the recipe.

## Part B — Isaac Lab at production scale

Mod-104 chapter 06 stood up the Isaac Lab env template; this chapter picks up the production-scale engineering.

### The configuration schema

Isaac Lab uses `@configclass`-decorated dataclasses. A production RL training config is a composition:

```python
from isaaclab.envs import ManagerBasedRLEnvCfg
from isaaclab.scene import InteractiveSceneCfg
from isaaclab.managers import (
    EventTermCfg, RewardTermCfg, TerminationTermCfg,
    ObservationTermCfg, ObservationGroupCfg,
    CurriculumTermCfg,
)

@configclass
class MyTaskSceneCfg(InteractiveSceneCfg): ...
@configclass
class ActionsCfg: ...
@configclass
class ObservationsCfg: ...
@configclass
class RewardsCfg: ...
@configclass
class TerminationsCfg: ...
@configclass
class EventCfg: ...                     # DR here (chapter 02)
@configclass
class CurriculumCfg: ...                # ADR here (chapter 02)

@configclass
class MyTaskCfg(ManagerBasedRLEnvCfg):
    scene       = MyTaskSceneCfg(num_envs=4096, env_spacing=2.5)
    decimation  = 2
    episode_length_s = 5.0
    actions     = ActionsCfg()
    observations= ObservationsCfg()
    rewards     = RewardsCfg()
    terminations= TerminationsCfg()
    events      = EventCfg()
    curriculum  = CurriculumCfg()
```

The pattern that scales: **every term is a tensor op over the `num_envs` batch dim.** Any per-env Python side-effect inside a term collapses throughput.

### Single-GPU scaling

- `num_envs` = 4096 is a common anchor. Sweep up until GPU memory or physics accuracy breaks.
- The policy is batched; a 2-layer MLP runs fine with `num_envs = 16384` on an H100.
- `decimation = 2` to `4` is standard — the physics runs at 200–400 Hz, the policy acts at 50–100 Hz.
- `episode_length_s` of 5–20 s is typical; longer episodes grow the rollout buffer linearly.

### Multi-GPU scaling

```bash
# On one node with 4 GPUs:
torchrun --nproc_per_node=4 \
  scripts/reinforcement_learning/rsl_rl/train.py \
  --task Isaac-MyTask-v0 \
  --num_envs 4096 \
  --headless \
  --distributed
```

The `--distributed` flag wraps the policy in `torch.distributed.nn.parallel.DistributedDataParallel`; envs are sharded across processes. Expect near-linear scaling up to 8 GPUs; multi-node (across nodes with NCCL over Ethernet/InfiniBand) adds latency and the ML-platform contract becomes load-bearing.

### Reset throughput

The single biggest Isaac Lab performance regression in practice is a slow reset. The `EventManager` runs `on_reset` events per episode termination. If any reset event walks the Python side of the scene graph per env, the reset path dominates the step budget. Fixes:

- Resets must be **vectorised tensor ops**. `randomize_rigid_body_mass`, `randomize_actuator_gains`, `reset_joints_by_offset` are examples of the idiom.
- Avoid `set_world_pose` in a Python loop over env indices; use the batched `write_root_pose_to_sim(poses, env_ids)` API.
- Profile with `torch.profiler.profile` scoped around a reset burst.

## The W&B tracking convention

Every training run in the organisation logs the same keys under the same namespaces. This is the piece of the program that outlives any individual engineer.

### The namespace convention

- `train/*` — per-update training metrics. `train/loss_policy`, `train/loss_value`, `train/entropy`, `train/kl`, `train/learning_rate`, `train/grad_norm`.
- `rollout/*` — per-rollout statistics. `rollout/ep_rew_mean`, `rollout/ep_rew_std`, `rollout/ep_len_mean`, `rollout/success_rate`.
- `env/*` — simulator-side counters. `env/steps_per_second`, `env/wall_time`, `env/num_resets`.
- `dr/*` — current DR / ADR schedule state. `dr/mass_lo`, `dr/mass_hi`, `dr/friction_lo`, `dr/friction_hi`, …
- `eval/*` — held-out eval (chapter 07). `eval/success_sim`, `eval/success_sim_perturbed`, `eval/gen_gap`.
- `safety/*` — bounded residuals, action clips, torque saturation events (chapter 03).
- `sysid/*` — the sysID file hash, source path, version.

### The provenance keys every run tags

Logged as `wandb.config` and as tags:

| Key | Example | Why |
|---|---|---|
| `code_sha` | `b74478e...` | Git SHA of the training repo |
| `asset_sha` | `0d3a1f...` | Git SHA of the digital-twin repo |
| `sim_version` | `isaaclab 2.1.0 + isaacsim 4.5.0` | Simulator stack |
| `dr_config_hash` | `sha256:ab12...` | DR config (chapter 02) |
| `sysid_file_hash` | `sha256:cd34...` | sysID file (chapter 03) |
| `task_id` | `Isaac-Reach-Franka-v0` | Gym-registered task |
| `seed` | `42` | RNG seed |
| `container_digest` | `sha256:ef56...` | Docker image digest |
| `gpu_sku` | `H100-80GB × 8` | Hardware |

A policy promoted to the model registry must carry these tags. The deployment stack (mod-111) refuses checkpoints without them.

### Logging videos

- Log a sample rollout video every N updates as `rollout/video`. 10–15 s at 20 FPS is plenty; longer kills bandwidth.
- Keep a video per DR extreme (`dr/boundary_sample`) so the team can see what the policy actually does at the edges of the ADR schedule.
- Store the eval videos (chapter 07) under `eval/video_<task>_<seed>`.

### Artefacts, not run attachments

Checkpoints, DR config, sysID file, eval report — upload as **W&B Artefacts**, not as per-run file attachments. Artefacts have a stable name across runs, versioning, lineage; attachments do not.

## The ML-platform contract — applied

Mod-104 chapter 06 enumerated the generic contract with the `ai-infra-ml-platform` peer (level 30). Applied to this module's workloads:

1. **Base container.** `isaaclab:<version>-cuda<version>` provided by the ML platform; your training code layers on top.
2. **Job spec.** Declarative (SkyPilot / Determined / Argo). Fields the robotics-ML engineer specifies: image tag, entry point, CLI args, GPU count, GPU SKU constraint (training requires Ampere+), CPU, RAM, queue, priority, preemptibility, retries, artefact output path.
3. **Dataset layout.** `s3://robotics-training/<project>/<run-id>/`:
   - `checkpoints/model_<step>.pt`
   - `replicator_dataset/` (chapter 08)
   - `dr_config.yaml` (hash matches `dr_config_hash` tag)
   - `sysid_file.yaml` (hash matches `sysid_file_hash` tag)
   - `eval_report.json` (chapter 07)
   - `wandb-run.id` (link back to the W&B run)
4. **Checkpoint format.** Torch `state_dict` + `env_cfg` snapshot + provenance JSON; a Python-free load path (TorchScript / ONNX) for deployment.
5. **Metric schema.** The `train/rollout/env/dr/eval/safety/sysid` namespaces above.
6. **Run provenance.** The eight provenance keys enumerated above.

Two anti-patterns the contract prevents:

- **Shadow runs.** An engineer trains on a workstation with a non-reproducible asset set and submits the checkpoint through a side channel. The model registry refuses it — no provenance tags, no entry.
- **Platform lock-in.** The job spec is simulator-agnostic; swapping SkyPilot for a bespoke Argo workflow does not touch the training code.

## Common bugs the engineer debugs quarterly

- **"Isaac Lab throughput collapses from 100k to 10k env-steps / s."** A per-env Python side-effect inside `observations` / `rewards` / `events`. Profile with `torch.profiler`; move the work into vectorised tensor ops.
- **"MJX recompiles every episode."** A traced value changed shape or a non-hashable argument slipped into a `jit`'d function. Add `static_argnums`; ensure DR parameters are PyTree leaves, not shape-defining.
- **"Policy trained with `rsl_rl` works; same policy with `skrl` collapses."** Different advantage normalisation / reward clipping conventions. Re-tune hyper-parameters per backend; do not re-use another library's defaults.
- **"W&B logs 500 videos per run and runs out of bandwidth."** Video logging on every update. Downsample to every N updates; keep video resolution modest.
- **"Multi-GPU training is slower than single-GPU."** Policy is small, communication dominates. Lower `num_envs_per_device`; consider gradient accumulation.
- **"Checkpoints saved locally never reach the model registry."** Training script writes to `/tmp` instead of the artefact root. Fail loud if the artefact root is not writable.
- **"Isaac Lab reset grows super-linearly with `num_envs`."** The reset calls into `scene.reset()` instead of the manager-based tensor-batched path. Switch to `EventManager` resets.
- **"XLA compile time is 15 minutes."** Donation flags missing; buffers growing shape-wise; `remat` enabled on too many layers. `JAX_LOG_COMPILES=1` to confirm.

## Summary

- **MuJoCo MJX** and **Isaac Lab** are the two production harnesses for massively-parallel RL. MJX is JAX-native (`vmap` / `pmap`); Isaac Lab is PyTorch-native with Isaac Sim's PhysX back-end. Choose per ecosystem and physics needs (chapter 04).
- The throughput argument works only if **Python is kept off the critical path** — vectorised obs / rewards / events, batched resets, donated buffers.
- **Multi-GPU scaling** is near-linear for throughput-bound envs; multi-node adds platform complexity and should ride on the ML-platform job spec.
- The **W&B tracking convention** pins namespaces (`train/`, `rollout/`, `env/`, `dr/`, `eval/`, `safety/`, `sysid/`) and eight provenance keys (`code_sha`, `asset_sha`, `sim_version`, `dr_config_hash`, `sysid_file_hash`, `task_id`, `seed`, `container_digest`, `gpu_sku`). Every run tags them; the deployment stack refuses checkpoints without them.
- The **ML-platform contract** from mod-104 ch 06 applies here: container image, job spec, dataset layout, checkpoint format, metric schema, run provenance. It is shallow and strongly-typed.

Chapter 06 picks up the **benchmark catalogue** — ManiSkill, RoboCasa, OmniGibson, BEHAVIOR-1K, RLBench, LIBERO, COLOSSEUM — and how the organisation uses them as training distributions and held-out eval sets.
