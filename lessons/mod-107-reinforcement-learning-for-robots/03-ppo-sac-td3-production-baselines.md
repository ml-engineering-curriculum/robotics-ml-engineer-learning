# PPO, SAC, and TD3 as Production Baselines

## Motivation

Three model-free algorithms cover the production use of RL in this organisation: **PPO** (on-policy actor-critic), **SAC** (off-policy stochastic actor-critic with entropy regularisation), and **TD3** (off-policy deterministic actor-critic with twin Q and delayed updates). A staff engineer should be able to pick one in under a minute given a task description, and defend the choice at a design review.

This chapter writes those three recipes at production rigour — not as teaching abstractions but as deployable code paths the organisation standardises on. The reference implementations are **Stable-Baselines3** (SB3) and **CleanRL**. Chapter 04 escalates past them when distribution or algorithm breadth justifies it; chapter 09 pins the full standard.

## Learning objectives

- Write **PPO**, **SAC**, and **TD3** from the policy-gradient / TD foundations in chapter 02; identify the stabilisers each one relies on.
- Pick between PPO, SAC, and TD3 for a given task using a defended rubric; defend the choice against the common anti-pattern "we always use PPO."
- Adopt **Stable-Baselines3** as the production reference for the default-shape deployment and **CleanRL** as the single-file reference for debugging and modification.
- Write a **production-baseline checklist** every new RL run passes before it is accepted into the algorithm library.
- Name the **top ten bugs** each algorithm hits and the standard fix.

## Reading pointers

- John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, Oleg Klimov. *Proximal Policy Optimization Algorithms*. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347).
- John Schulman, Philipp Moritz, Sergey Levine, Michael I. Jordan, Pieter Abbeel. *High-Dimensional Continuous Control Using Generalized Advantage Estimation (GAE)*. ICLR 2016. [arXiv:1506.02438](https://arxiv.org/abs/1506.02438).
- Tuomas Haarnoja, Aurick Zhou, Pieter Abbeel, Sergey Levine. *Soft Actor-Critic*. ICML 2018. [arXiv:1801.01290](https://arxiv.org/abs/1801.01290).
- Tuomas Haarnoja, Aurick Zhou, Kristian Hartikainen, et al. *Soft Actor-Critic Algorithms and Applications*. 2018. [arXiv:1812.05905](https://arxiv.org/abs/1812.05905). Includes the auto-tuned entropy temperature `α` chapter 03 defaults to.
- Scott Fujimoto, Herke van Hoof, David Meger. *Addressing Function Approximation Error in Actor-Critic Methods (TD3)*. ICML 2018. [arXiv:1802.09477](https://arxiv.org/abs/1802.09477).
- Logan Engstrom, Andrew Ilyas, Shibani Santurkar, Dimitris Tsipras, Firdaus Janoos, Larry Rudolph, Aleksander Madry. *Implementation Matters in Deep RL: A Case Study on PPO and TRPO*. ICLR 2020. [arXiv:2005.12729](https://arxiv.org/abs/2005.12729).
- Antonin Raffin, Ashley Hill, Adam Gleave, Anssi Kanervisto, Maximilian Ernestus, Noah Dormann. *Stable-Baselines3: Reliable Reinforcement Learning Implementations*. JMLR 22(268), 2021. [JMLR link](https://jmlr.org/papers/v22/20-1364.html). [SB3 code](https://github.com/DLR-RM/stable-baselines3).
- Shengyi Huang, Rousslan Fernand Julien Dossa, Chang Ye, Jeff Braga, Dipam Chakraborty, Kinal Mehta, João G. M. Araújo. *CleanRL: High-quality Single-file Implementations of Deep Reinforcement Learning Algorithms*. JMLR 23(274), 2022. [JMLR link](https://jmlr.org/papers/v23/21-1342.html). [CleanRL code](https://github.com/vwxyzjn/cleanrl).
- Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2021. [arXiv:2109.11978](https://arxiv.org/abs/2109.11978).
- Marcin Andrychowicz et al. *What Matters In On-Policy Reinforcement Learning? A Large-Scale Empirical Study*. ICLR 2021. [arXiv:2006.05990](https://arxiv.org/abs/2006.05990). The PPO ablation.

## PPO — the on-policy default

### The algorithm

PPO's clipped surrogate objective:

```
L^CLIP(θ) = E_t [ min( r_t(θ) · Â_t, clip(r_t(θ), 1 − ε, 1 + ε) · Â_t ) ]
```

where `r_t(θ) = π_θ(a_t | s_t) / π_{θ_old}(a_t | s_t)` and `Â_t` is the GAE-estimated advantage. The clip range `ε` is typically `0.2` for continuous control and `0.1` for discrete. The full training step is:

1. Collect `T × N` env steps using `π_{θ_old}` across `N` parallel envs.
2. Compute `Â_t` via GAE(`γ`, `λ`) on the collected rollout.
3. For `K` epochs over the rollout, sample a minibatch; update `θ` by maximising `L^CLIP + c_1 L^VF − c_2 S[π_θ]` (value loss + entropy bonus).
4. Replace `π_{θ_old}` with the updated `π_θ`; repeat.

### Where PPO wins

- **Massively-parallel simulators** (mod-105 ch 05). PPO's on-policy constraint is weak when you can collect huge rollouts per update; throughput dominates.
- **Locomotion and whole-body control.** The Rudin et al. 2021 ANYmal result is PPO; mod-110's recipes all sit on PPO at production scale.
- **Discrete- or structured-action tasks** where off-policy actor-critic becomes finicky.

### Where PPO loses

- **Expensive environments** (real robot, slow sim). On-policy means every update throws away the data; you cannot afford this.
- **Sparse rewards without exploration bonus.** PPO's entropy bonus is tiny; chapter 07's curriculum / demonstration-aware techniques are needed.

### SB3 reference deployment

```python
from stable_baselines3 import PPO
from stable_baselines3.common.vec_env import SubprocVecEnv, VecNormalize
import gymnasium as gym

def make_env(seed: int):
    def _thunk():
        env = gym.make("HalfCheetah-v4")
        env.reset(seed=seed)
        return env
    return _thunk

envs = SubprocVecEnv([make_env(i) for i in range(16)])
envs = VecNormalize(envs, norm_obs=True, norm_reward=True, clip_obs=10.0)

model = PPO(
    "MlpPolicy",
    envs,
    learning_rate=3e-4,
    n_steps=2048,
    batch_size=64,
    n_epochs=10,
    gamma=0.99,
    gae_lambda=0.95,
    clip_range=0.2,
    ent_coef=0.0,
    vf_coef=0.5,
    max_grad_norm=0.5,
    verbose=1,
    seed=0,
    tensorboard_log="tb/",
)
model.learn(total_timesteps=1_000_000)
```

### The PPO production checklist

- `VecNormalize` with reward and observation normalisation; save the normaliser with the checkpoint (every eval and deployment must match).
- `gae_lambda = 0.95`, `gamma = 0.99` are the defaults; deviate only after chapter 08's reporting-standard ablation says to.
- `clip_range = 0.2` with a learning-rate decay to zero across training keeps the trust region honest.
- **Advantage normalisation** (per-minibatch) is on by default in SB3; keep it on. Engstrom et al. 2020 identify this as one of four implementation details that matter more than algorithm choice for PPO.
- **Target KL early-stop** (`target_kl ≈ 0.02`) prevents PPO from blowing through the clip region when learning rate is misconfigured.
- **`n_epochs` × `batch_size` ≤ rollout size** — otherwise you are overfitting to each rollout.

## SAC — the off-policy default for continuous action

### The algorithm

SAC optimises a maximum-entropy objective:

```
π* = argmax_π E [ Σ_t γ^t ( r_t + α H(π(· | s_t)) ) ]
```

Two Q-critics (`Q_{φ_1}`, `Q_{φ_2}`); a stochastic actor `π_θ(a | s)` typically parameterised as a Gaussian with learned mean and log-std; soft-updated target networks; replay buffer. The critics minimise the Bellman residual against the min of the two target Q's:

```
y = r + γ ( min_i Q_{φ'_i}(s', a') − α log π_θ(a' | s') ),  a' ~ π_θ(· | s')
L_Q = E [ (Q_φ(s, a) − y)^2 ]
```

The actor maximises the soft Q value:

```
L_π = E [ α log π_θ(a | s) − min_i Q_{φ_i}(s, a) ],  a ~ π_θ(· | s)
```

`α` is the entropy temperature. Haarnoja et al. (2018 applications paper) added **automatic entropy tuning**: `α` is learned to keep `E[−log π_θ] ≈ H_target = − dim(A)`. This is the single most important engineering change that made SAC the off-policy default.

### Where SAC wins

- **Continuous-action robotics** at single-env or modest-parallelism scale. The off-policy buffer reuses expensive experience.
- **Sparse-reward continuous control.** The entropy term prevents premature collapse.
- **Real-robot training.** Sample efficiency matters; SAC is the model-free sample-efficiency winner.

### Where SAC loses

- **Discrete-action tasks.** Discrete SAC exists but is less mature; use DQN variants instead.
- **Massively-parallel sim.** PPO's throughput beats SAC's sample efficiency on a per-wall-clock basis once env steps are nearly free.

### SB3 reference deployment

```python
from stable_baselines3 import SAC
from stable_baselines3.common.noise import NormalActionNoise
import gymnasium as gym
import numpy as np

env = gym.make("Humanoid-v4")

model = SAC(
    "MlpPolicy",
    env,
    learning_rate=3e-4,
    buffer_size=1_000_000,
    batch_size=256,
    tau=0.005,
    gamma=0.99,
    train_freq=1,
    gradient_steps=1,
    ent_coef="auto",
    target_entropy="auto",
    use_sde=False,
    policy_kwargs=dict(net_arch=[256, 256]),
    verbose=1,
    seed=0,
    tensorboard_log="tb/",
)
model.learn(total_timesteps=1_000_000)
```

### The SAC production checklist

- `ent_coef = "auto"` and `target_entropy = "auto"` — the automatic-entropy-tuning variant. Manual `α` is a frequent source of silent regression.
- `tau = 0.005` is the Polyak average; smaller (0.001) for brittle tasks, larger (0.01) for stable ones.
- Replay buffer sized **at least** the number of env steps between evaluations; `1M` steps is the Mujoco default.
- **Action rescaling:** the policy's `tanh`-squashed Gaussian outputs `[-1, 1]`; SB3 rescales to the env action space. When implementing from scratch, this is a common bug.
- **`train_freq / gradient_steps`:** 1 gradient step per env step is the honest default. "Update-to-data ratio" tuning (DroQ, REDQ) buys sample efficiency at the cost of stability; chapter 04 discusses.
- **Reward scaling:** SAC is sensitive to reward magnitude via the entropy temperature. If `α` auto-tunes to the LR floor or ceiling, scale the reward.

## TD3 — the deterministic off-policy variant

### The algorithm

TD3 (Twin Delayed DDPG) is a deterministic-policy off-policy actor-critic with three tricks:

1. **Twin Q-networks** with the `min` target — mitigates Q-overestimation.
2. **Delayed policy updates** — the actor updates every `d`-th critic step (`d = 2` by default).
3. **Target policy smoothing** — add clipped Gaussian noise to the target action to regularise the Q.

Where SAC uses a stochastic policy regularised by entropy, TD3 uses a deterministic policy regularised by target-policy noise.

### Where TD3 wins

- **Tasks where a deterministic policy is required** (open-loop playback, predictable behaviour for safety sign-off, downstream residual-RL (mod-106 ch 09)).
- **Tasks where SAC's entropy term misbehaves** — sparse reward with narrow success modes where entropy keeps the policy exploring forever.
- **Simpler debuggability** — TD3's update rules are linear in sampled transitions; SAC's log-prob backprop is a common source of subtle bugs.

### Where TD3 loses

- **Hard exploration tasks** — a deterministic policy with action noise is a weaker exploratory than SAC's stochastic policy.
- **Hyperparameter forgiveness** — SAC's auto-tuned entropy is more forgiving than TD3's exploration-noise hyperparameters.

### SB3 reference deployment

```python
from stable_baselines3 import TD3
from stable_baselines3.common.noise import NormalActionNoise
import gymnasium as gym
import numpy as np

env = gym.make("HalfCheetah-v4")
action_noise = NormalActionNoise(mean=np.zeros(env.action_space.shape),
                                 sigma=0.1 * np.ones(env.action_space.shape))

model = TD3(
    "MlpPolicy",
    env,
    learning_rate=3e-4,
    buffer_size=1_000_000,
    batch_size=256,
    tau=0.005,
    gamma=0.99,
    policy_delay=2,
    target_policy_noise=0.2,
    target_noise_clip=0.5,
    action_noise=action_noise,
    policy_kwargs=dict(net_arch=[400, 300]),
    verbose=1,
    seed=0,
    tensorboard_log="tb/",
)
model.learn(total_timesteps=1_000_000)
```

### The TD3 production checklist

- **Exploration noise** sigma of `0.1` × action range is the default; raise to `0.2` for sparse-reward tasks.
- **Target policy noise** sigma of `0.2` with a clip of `0.5` × action range — this is the smoothing regulariser.
- **Policy delay** of `2` — one actor update per two critic updates.
- `net_arch = [400, 300]` is the original paper's default; `[256, 256]` is a modern alternative that performs comparably.

## CleanRL as the debugging reference

SB3 is the production reference — fast, battle-tested, API-stable. CleanRL is the single-file reference — every line of PPO / SAC / TD3 is visible in a ~300-line script, and when SB3's behaviour surprises you, CleanRL is the control-group. Use CleanRL when:

- You are **debugging a silent regression** — SB3's abstractions hide the bug.
- You are **modifying the algorithm** (custom exploration, auxiliary losses, novel targets). Easier from the single-file script than from the SB3 class hierarchy.
- You are **teaching a new team member**. CleanRL's PPO file is the cleanest exposition of the algorithm outside of the paper.

CleanRL's tracked `wandb` integration matches the mod-105 ch 05 convention; the single-file implementations can drop into the module's experiment harness directly.

## The pick-one rubric (one minute)

| Task property | Favours | Second choice |
|---|---|---|
| Massively-parallel sim, dense reward | **PPO** | SAC (if you need sample efficiency on small parallelism) |
| Continuous action, single env or modest parallelism | **SAC** | TD3 |
| Real-robot training | **SAC** | model-based (ch 06) |
| Sparse reward with narrow success modes | **TD3** | SAC with high initial entropy |
| Deterministic policy required (safety sign-off, residual RL) | **TD3** | PPO with reduced entropy |
| Discrete action | **PPO** | DQN variants (see ch 04) |
| Locomotion / whole-body (mod-110) | **PPO** | — |
| Dexterous manipulation (mod-109) | **SAC** or hybrid BC+residual (mod-106 ch 09) | TD3 |

## The production-baseline checklist

Every run accepted into the algorithm library satisfies:

- [ ] **Algorithm choice** is defended against the rubric table above; the design doc cites the reasoning.
- [ ] **Seeds:** 5+ independent seeds (chapter 08's reporting standard).
- [ ] **Hyperparameters** are the SB3 defaults unless deviations are documented with ablation (chapter 08's discipline).
- [ ] **Env normalisation** is consistent between training and eval; the normaliser is checkpointed.
- [ ] **Reward** is logged separately from reward-shaping components; chapter 07's anti-hacking metrics are tracked.
- [ ] **W&B run** tagged with `code_sha`, `env_id`, `algo`, `seed`, `config_hash`, `commit_message` (the mod-105 ch 05 + mod-106 ch 07 provenance keys; chapter 09's standard writes them down for RL).
- [ ] **Evaluation** on a held-out seed set runs every `N` steps; eval success / return is logged alongside train metrics.
- [ ] **Checkpoint cadence** is at least every `100 k` steps; the final checkpoint is tagged with its eval number.
- [ ] **Deterministic replay** of the final policy produces the same eval number in the training environment (within noise).

The checklist is what separates a "finished training run" from "a baseline we can defend at review."

## Top ten bugs (per-algorithm)

### PPO

1. **Reward normalisation enabled but observation normalisation disabled** — the critic sees unnormalised obs, lr is wrong for its scale.
2. **Rollout buffer not multiple of minibatch size** — last minibatch is tiny; stats bias.
3. **GAE computed with wrong `γ`** — the training `γ` and eval horizon don't match; advantages are inconsistent.
4. **Target KL unset while LR is high** — PPO walks out of the clip region on the first batch.
5. **Advantage normalisation disabled** — Engstrom et al. 2020's #1 implementation detail.
6. **Entropy coefficient left at `0.01`** from Atari when you are on continuous control — exploration collapses.
7. **Clipped value-loss missing** from a custom PPO implementation — value function diverges.
8. **Mixed rollout horizons** across parallel envs — GAE's bootstrap at the rollout boundary is wrong.
9. **Shared actor/critic backbone** with no gradient scaling — critic swamps the actor's gradient.
10. **`vec_env.reset()` loses the normaliser state** mid-run — stats regress.

### SAC

1. **Manual `α`** that is too small — policy collapses to a near-deterministic (overconfident) one.
2. **`ent_coef = "auto"` but `target_entropy` set wrong** — temperature oscillates.
3. **Action rescaling off between tanh-squashed policy and env action space** — policy saturates.
4. **Replay buffer too small** — recent experience dominates; no real off-policy benefit.
5. **Gradient steps > `train_freq`** without raising `batch_size` — critic / actor over-fit replay.
6. **Reward magnitude too small** — entropy swamps reward; policy stays uniform.
7. **Target network `tau` too large** — critic is effectively on-policy; triad instability returns.
8. **`log_prob` numerical blow-up** on tanh-squashed Gaussian at boundary — NaN losses. Clip or use the `log(1 − tanh² + ε)` correction.
9. **Replay sampled from a buffer containing resets with wrong `done` masking** — target Q treats episode boundary as non-terminal.
10. **Multi-env SAC with correlated resets** — seed each env with different stride; otherwise the buffer sees synchronised episodes.

### TD3

1. **Exploration noise too small** — policy never explores beyond initial distribution.
2. **Target policy noise too large** — Q target is high-variance; actor jitters.
3. **Policy delay `d = 1`** — actor over-updates to the twin Q; policy collapses.
4. **Deterministic policy without exploration noise at eval** (correct) vs. **at train** (wrong) — easy to swap by accident.
5. **Twin Q with shared backbone** — the min trick is not independent; overestimation returns.
6. **Action clipping before vs. after noise addition** — noise pushes action outside the env space; env sees clipped version but buffer stores pre-clip. Store what the env saw.
7. **Learning-rate parity between actor and critic** — critic needs a slightly lower LR for stability on hard tasks.
8. **Buffer prefilled with a random policy at wrong scale** — early updates diverge.
9. **Reward scaling missed** — TD3 is less entropy-sensitive than SAC but still cares.
10. **Batched env TD3** — SB3 supports `n_envs > 1` for TD3 but the paper is single-env; results may deviate.

## What CleanRL and SB3 both will not fix

- **A wrong reward.** Chapter 07 is the reward-engineering chapter; chapter 03 assumes you have one.
- **A sim that doesn't transfer.** Mod-105's DR / sysID / transfer-eval contract is the right scaffolding; PPO cannot save a bad sim.
- **An unstable simulator at your parallelism.** MJX topology issues, Isaac Lab contact blow-ups, etc. — upstream to mod-104.
- **A non-stationary observation space.** If your env changes under training (new DR dimensions turned on mid-run), the critic never stabilises.
- **A missing termination predicate.** Episodes that never terminate send GAE's advantage to the moon.

Debugging at the algorithm layer is easier if you confirmed the layers below first.

## Summary

- **PPO, SAC, TD3** are the three model-free production baselines; a staff engineer picks one in under a minute using the rubric.
- **PPO** is the on-policy default — massively-parallel sim, locomotion, whole-body, dense reward.
- **SAC** is the off-policy default for continuous action — sample efficiency, sparse-reward exploration, real-robot training.
- **TD3** is the deterministic-policy off-policy variant — safety-signed policies, residual RL, debuggability.
- **Stable-Baselines3** is the production reference implementation; **CleanRL** is the debugging and modification reference.
- A **production-baseline checklist** gates every new run into the algorithm library — seeds, provenance, defended hyperparameters, checkpoint cadence, deterministic replay.
- **Top ten bugs per algorithm** — the engineer should recognise each on sight; they are the quarterly debugging-rounds subjects.

Chapter 04 escalates to **Ray RLlib** and **Tianshou** for the cases where distribution, algorithm breadth, or research velocity justifies going past SB3 and CleanRL.
