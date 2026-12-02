# Model-Based RL — DreamerV3 and the World-Models Line

## Motivation

Chapters 03 and 04 shipped model-free RL — PPO, SAC, TD3 — which treats the environment as a black box, sampling transitions and bootstrapping. That paradigm is sample-inefficient: PPO's canonical MuJoCo recipe burns 1–10M env-steps per task; SAC is sample-efficient but still measures sample budgets in the hundreds of thousands to millions. On a real robot, one million env-steps is tens to hundreds of hours of robot time; on a slow sim it is a weekend's worth of cluster. There are tasks the organisation will never train with model-free RL on real hardware for that reason alone.

**Model-based RL** (MBRL) learns a model of the environment — a *dynamics function* that predicts the next observation and reward from `(obs, action)` — and uses it to amplify limited real-world experience. One real transition can produce thousands of imagined transitions the agent trains on. The idea goes back to Dyna (S&B chapter 8); the modern deep-RL incarnation is the *world models* line that began with Ha & Schmidhuber (2018) and reached engineer-robust maturity at DreamerV3 (Hafner et al., 2023).

**DreamerV3** is this chapter's named default. It is the first MBRL algorithm that **works on dense, sparse, and pixel-based tasks from one hyperparameter configuration** — the engineering property that elevates it from "a research result on a few benchmarks" to "a defensible production recipe." This chapter writes when to pick it, how to run it, and what trade-offs a staff engineer defends.

## Learning objectives

- State the **three regimes** where model-based RL displaces model-free: sample-efficiency-bound tasks, partial-observability-first tasks, and configuration-robustness-bound tasks.
- Describe the **world-models architecture lineage** — Ha & Schmidhuber 2018, PlaNet, Dreamer / DreamerV2 / DreamerV3, TD-MPC, MuZero — and what each one added.
- Write the **DreamerV3** recipe: the recurrent state-space model (RSSM), the symlog two-hot reward head, the actor-critic trained in latent-space imagination, the `λ`-returns in imagination.
- Defend the **model-based vs model-free** choice per task using the chapter-01 decision rubric plus the chapter-06 sample-efficiency / interpretability / sim-fidelity axes.
- Describe the **safety-review cost** of model-based RL — world-model interpretability, imagination-quality metrics, and why mod-111's safety reviewer cares.

## Reading pointers

- David Ha, Jürgen Schmidhuber. *World Models*. [arXiv:1803.10122](https://arxiv.org/abs/1803.10122). The origin paper for the "learn a latent world model, train a controller inside it" recipe.
- Danijar Hafner, Timothy Lillicrap, Ian Fischer, Ruben Villegas, David Ha, Honglak Lee, James Davidson. *Learning Latent Dynamics for Planning from Pixels (PlaNet)*. ICML 2019. [arXiv:1811.04551](https://arxiv.org/abs/1811.04551).
- Danijar Hafner, Timothy Lillicrap, Jimmy Ba, Mohammad Norouzi. *Dream to Control: Learning Behaviors by Latent Imagination (Dreamer / DreamerV1)*. ICLR 2020. [arXiv:1912.01603](https://arxiv.org/abs/1912.01603).
- Danijar Hafner, Timothy Lillicrap, Mohammad Norouzi, Jimmy Ba. *Mastering Atari with Discrete World Models (DreamerV2)*. ICLR 2021. [arXiv:2010.02193](https://arxiv.org/abs/2010.02193).
- Danijar Hafner, Jurgis Pasukonis, Jimmy Ba, Timothy Lillicrap. *Mastering Diverse Domains through World Models (DreamerV3)*. [arXiv:2301.04104](https://arxiv.org/abs/2301.04104). [Project page](https://danijar.com/project/dreamerv3/).
- Julian Schrittwieser, Ioannis Antonoglou, Thomas Hubert, Karen Simonyan, et al. *Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model (MuZero)*. Nature 2020. [arXiv:1911.08265](https://arxiv.org/abs/1911.08265).
- Nicklas Hansen, Hao Su, Xiaolong Wang. *TD-MPC: Temporal Difference Learning for Model Predictive Control*. ICML 2022. [arXiv:2203.04955](https://arxiv.org/abs/2203.04955).
- Nicklas Hansen, Hao Su, Xiaolong Wang. *TD-MPC2: Scalable, Robust World Models for Continuous Control*. ICLR 2024. [arXiv:2310.16828](https://arxiv.org/abs/2310.16828). [Project page](https://nicklashansen.com/td-mpc2/).
- Michael Janner, Justin Fu, Marvin Zhang, Sergey Levine. *When to Trust Your Model: Model-Based Policy Optimization (MBPO)*. NeurIPS 2019. [arXiv:1906.08253](https://arxiv.org/abs/1906.08253).
- Kurtland Chua, Roberto Calandra, Rowan McAllister, Sergey Levine. *Deep Reinforcement Learning in a Handful of Trials using Probabilistic Dynamics Models (PETS)*. NeurIPS 2018. [arXiv:1805.12114](https://arxiv.org/abs/1805.12114).
- Tingwu Wang, Xuchan Bao, Ignasi Clavera, Jerrick Hoang, et al. *Benchmarking Model-Based Reinforcement Learning*. [arXiv:1907.02057](https://arxiv.org/abs/1907.02057).
- Yarden As, Bhavya Sukhija, Lenart Treven, Carmelo Sferrazza, Stelian Coros, Andreas Krause. *ActSafe: Active Exploration with Safety Constraints for Reinforcement Learning*. 2024. Illustrates model-based active safe exploration in robotics.

## When model-based RL earns its slot

### Regime 1 — Sample efficiency is hard-bounded

On-robot training budgets are measured in minutes-to-hours, not millions of env-steps. If the hardware cannot survive one million model-free training transitions, MBRL is one of the few options. The engineering shape: a world model trained from a small number of real transitions provides the *imagination* budget the actor-critic learns from. DreamerV3 on Atari-100k and on the Crafter benchmark is the canonical demonstration.

### Regime 2 — Partial observability is first-class

The world model's recurrent latent state is a belief state — a learned sufficient statistic of history. Tasks that are POMDPs by construction (the camera alone does not reveal the full state; tactile sensing is noisy; sensor latencies hide the moment-of-contact) are modelled naturally by a recurrent world model. Model-free actor-critic can learn this (with a GRU / LSTM / Transformer), but the world model's auxiliary losses (reconstruction / reward prediction) *force* the latent to be informative, which is the key engineering property.

### Regime 3 — Configuration-robustness is bounded

DreamerV3's headline property: **one hyperparameter configuration works across dense, sparse, discrete, continuous, pixel-based, and proprio-only tasks**. That property is why it is the model-based default in this module. In a research setting you might tune PPO per task; in a *production* setting the engineer who maintains ten different policies cannot afford ten different hyperparameter configs. DreamerV3 reduces the maintenance surface area at the cost of raw peak performance on any individual task.

### Three regimes where MBRL *does not* earn its slot

- **Massively-parallel-sim locomotion** (mod-110). PPO at `num_envs = 4096` reaches peak performance before DreamerV3 finishes learning its world model.
- **Clean pseudo-markov tasks** where the observation is the state. The world model's latent machinery is overhead.
- **Deployment-interpretability-critical settings** where a safety reviewer will ask "what is the model predicting?" The world model is a learned black box; the mitigation is auxiliary metrics (below), but they are not free.

## The world-models architecture lineage

- **2018 — Ha & Schmidhuber *World Models*.** VAE encoder; MDN-RNN forward model; small evolution-strategies-trained controller. First demonstration that imagination training outperformed model-free RL on a (specific, pixel-based) task.
- **2019 — PlaNet.** Hafner et al. — the **Recurrent State-Space Model (RSSM)**: a latent with a *stochastic* and a *deterministic* component. Planning via Cross-Entropy Method (CEM) in latent space. No learned actor yet.
- **2019 — PETS.** Chua et al. — probabilistic ensemble dynamics + MPC with trajectory sampling. Non-latent (observation-space) MBRL; the sample-efficiency champion at the time on MuJoCo.
- **2019 — MBPO.** Janner et al. — the "when to trust your model" result: short-horizon model rollouts + SAC in rollouts; the model's error over horizon is the governing factor.
- **2020 — Dreamer / DreamerV1.** Hafner et al. — replaced PlaNet's CEM with an **actor-critic trained in latent imagination**. First competitive MBRL on DMC.
- **2020 — MuZero.** Schrittwieser et al. — model + MCTS in latent space. Headline on Atari / Go / Chess / Shogi. Expensive to run; chapter 09 does not pick it as the default, but it is the planning-centric counterpoint.
- **2021 — DreamerV2.** Discrete latents, categorical VAE. First to beat model-free on Atari at human-level.
- **2022 — TD-MPC.** Hansen et al. — joint learning of a dynamics model and a value function; planning via MPC in latent space. The planning-first alternative to Dreamer.
- **2023 — DreamerV3.** The one-config-works-everywhere result. Three engineering changes mattered:
    - **Symlog transformation** on inputs / targets (`symlog(x) = sign(x) · log(|x| + 1)`), which keeps the network stable across widely-varying reward scales.
    - **Two-hot encoding** on reward / value targets (the bin-softmax trick from Schrittwieser et al.'s MuZero reward head), which decouples target representation from magnitude.
    - **Larger latent + stronger regularisation** that stabilises imagination at longer horizons.
- **2024 — TD-MPC2.** Scaled TD-MPC to multi-task continuous control at 300M parameters.

The field is still moving, but **DreamerV3 is stable enough to standardise on**; TD-MPC2 is the alternative when planning (MPC) is explicitly wanted.

## DreamerV3 — the recipe

### Components

Five learned networks share a latent space:

1. **Encoder** `h_t = Encoder(x_t)` — image / proprio → features.
2. **RSSM** — recurrent state space model with:
    - Deterministic state `h_t` from a GRU conditioned on action and prior state.
    - Stochastic latent `z_t ~ Categorical(logits(h_t))`.
    - **Prior:** `p(z_t | h_t)` (the world model's belief before seeing `x_t`).
    - **Posterior:** `q(z_t | h_t, x_t)` (the world model's belief after seeing `x_t`). Trained to match the prior via KL.
3. **Decoder heads:**
    - **Image / obs decoder** `p(x_t | h_t, z_t)`.
    - **Reward head** `p(r_t | h_t, z_t)` with the two-hot encoding.
    - **Continue head** `p(c_t | h_t, z_t)` (discount / termination).
4. **Actor** `π_θ(a_t | h_t, z_t)`.
5. **Critic** `V_φ(h_t, z_t)` with two-hot regression.

### Training loop

```
# every training step:
# 1. collect a short rollout in the real env with π_θ
#    (first N steps use a random policy to seed the buffer)
# 2. sample a batch of sequences from the replay buffer
# 3. train the world model on reconstruction + reward + KL losses
# 4. sample a batch of starting latents from the buffer
# 5. unroll the world model with π_θ for H steps (imagination)
# 6. compute λ-returns using the critic + reward head in imagination
# 7. update the actor to maximise the λ-return (policy gradient
#    through the world model via reparameterised actions +
#    straight-through gradients for discrete latents)
# 8. update the critic via regression to the λ-return targets
```

Imagination horizon `H = 15` is the DreamerV3 default. The critic sees targets that use its own prior values at the end of the imagined trajectory; the `λ = 0.95` TD(λ) return trades off bias and variance in imagination.

### Key hyperparameters (DreamerV3 defaults)

- **Imagination horizon:** `H = 15`.
- **Replay batch:** `B = 16` sequences of `L = 64` steps.
- **Train ratio:** 16 updates per env step (very high; cheap because they are in imagination, not env).
- **Learning rate:** `1e-4` across all heads (a single LR, by design).
- **Symlog + two-hot encoding** on reward and value heads.
- **KL weight schedule:** small `β_KL` to prevent latent collapse; the symmetric prior-posterior KL is the key regulariser.

The point of the defaults: **do not retune per task**. The paper documents this across 150+ tasks. Hitting the defaults with a new task and watching the W&B curve is the first debugging step; chasing the hyperparameters is almost always a different bug.

### Reference implementations

- **`dreamerv3`** — the authors' reference JAX implementation. [github.com/danijar/dreamerv3](https://github.com/danijar/dreamerv3).
- **`DreamerV3-torch`** — PyTorch ports maintained by third parties; evaluate carefully.
- **RLlib's DreamerV3.** (Chapter 04.) Useful when you already run a Ray cluster.

The organisation's reference pick (chapter 09) is the authors' JAX implementation for correctness, with a PyTorch-port permitted when the training-pipeline-engineer peer's cluster is PyTorch-only.

## Defending model-based vs model-free per task

A staff engineer walks a reviewer through the decision with four questions.

### Question 1 — What is the sample-efficiency ceiling?

- **Millions of env-steps available (cheap sim):** model-free wins. PPO at `num_envs = 4096` is a 20-minute training run.
- **Hundreds of thousands:** SAC is viable; DreamerV3 competitive; TD-MPC2 competitive.
- **Tens of thousands or fewer (real robot, slow sim):** DreamerV3 / TD-MPC2 dominate. Model-free is intractable.

### Question 2 — Is the task a POMDP?

- **Fully observable** (joint angles directly, no occlusion): either paradigm fits; pick on sample efficiency.
- **Partially observable** (camera-only, occluded object, latent task parameter): the world model's recurrent latent is a first-class belief state. Dreamer is better-matched than PPO-with-GRU for learning the belief.

### Question 3 — Multi-task or single-task?

- **Many tasks, same embodiment:** DreamerV3's config robustness is a maintenance win. TD-MPC2 is a research alternative at 300M params.
- **Single task, cheap sim:** model-free's tuned peak performance can beat DreamerV3 on the task.

### Question 4 — Interpretability / safety-review requirement

- **No safety reviewer; sim-only:** DreamerV3 is fine. The world model is a black box; the headline metrics are in imagination.
- **Real-robot deployment, safety case required (mod-111):** the safety reviewer will ask "what does the world model predict?" The mitigation: **imagination-quality metrics** (reconstruction MSE on held-out trajectories; reward-head calibration; prior-posterior KL at the latent). These are the auxiliary metrics every DreamerV3 run tags alongside policy return. Mod-111's safety case builds on them.

## Imagination-quality metrics — the engineer's diagnostic kit

A world model that predicts well is not the same as a world model the actor learns a good policy in. Three diagnostics:

- **Reconstruction loss on a held-out validation set** of real rollouts. A rising reconstruction loss while policy returns are up-and-to-the-right is a reward-hacking signature: the actor is exploiting a modelling error.
- **Reward head calibration.** For a held-out batch of transitions, plot predicted reward vs. true reward; a strong miscalibration (especially a bimodal predicted distribution) predicts policy instability under distribution shift.
- **Imagination-return vs. real-return gap.** During evaluation, compare the imagined return (the policy's λ-return under the model) with the real return (actual env rollout). A widening gap flags that the world model is diverging from the environment.

The chapter-08 reporting standard folds these into the DreamerV3 run's reported metrics.

## TD-MPC2 — the planning-first alternative

When the engineer explicitly wants MPC — e.g. inherit a model-predictive-control pipeline from the dynamics-and-control team (mod-102) — TD-MPC2 is the equivalent-maturity choice.

- **Model-based + value function** jointly learned.
- **Planning via sampling-based MPC** in latent space (MPPI-flavoured).
- Scales to multi-task continuous control at 300M parameters.
- Has the single-config-across-tasks property similar to DreamerV3.

Rule of thumb: Dreamer when you want a *policy*; TD-MPC2 when you want an MPC with a learned model.

## Safety-review cost of MBRL (and the mitigations)

- **The world model is a learned black box.** The safety reviewer's question "what will the robot do in state X?" cannot be answered by reading the policy weights; the answer depends on the world model's prediction in X.
- **Mitigation 1 — restrict deployment to in-distribution states.** The safety case enumerates the real-world state distribution; the world model's prior-posterior KL on test rollouts is monitored as a distribution-shift signal. Mod-111's safety case consumes this.
- **Mitigation 2 — safety shield at deployment.** The policy's action is overridden by a safe controller when a safety-envelope monitor triggers. This is mod-111 territory; the DreamerV3 policy is not safety-authorative.
- **Mitigation 3 — report imagination quality alongside policy return.** The chapter-08 reporting standard writes this down as a DreamerV3-specific addition.
- **Mitigation 4 — offline-trained world models with real-robot evaluation only.** Common pattern for safety-critical first deployments: train the world model from a logged corpus (mod-106's demonstration + exploration data), evaluate on real robot without further online fine-tune, ship behind the shield.

## Common bugs

- **"World model's reconstruction loss plateaus high; policy returns are flat."** The encoder / decoder is undersized for the pixel input. Scale the vision heads per the DreamerV3 paper's Atari-100k config.
- **"Actor returns are great in imagination; real-robot return is near-zero."** The world model is diverging from the environment; the actor is reward-hacking the model. Monitor imagination-vs-real return; shrink imagination horizon; add KL penalty.
- **"DreamerV3 training is unstable at the KL floor."** Lower the free-bits KL floor; the paper's defaults are robust but can be too aggressive on very-simple tasks.
- **"Discrete-latent collapse."** The posterior collapses to a uniform; the prior cannot be learned. Raise `β_KL`; reduce latent dimension.
- **"TD-MPC2 training requires per-task tuning."** Matches the paper's finding that at 300M params it is robust; at smaller sizes it is more sensitive than DreamerV3. Prefer DreamerV3 unless MPC is required.
- **"A sparse-reward task worked in Dreamer in sim but not real."** The reward head may have overfit to the sim's reward distribution; use the chapter-07 shaping discipline + the chapter-05 offline-to-online fine-tune pattern.

## Summary

- **Model-based RL** amplifies limited real-world experience by learning a model and training a policy in imagination. It earns its slot where **sample efficiency is hard-bounded**, the task is a **POMDP**, or **single-config robustness** matters.
- **DreamerV3** is the 2024–2026 default — RSSM world model, symlog two-hot heads, actor-critic in latent imagination, one hyperparameter configuration across tasks.
- **TD-MPC2** is the planning-first alternative — a learned model + MPPI MPC.
- Defend the choice per task using **sample-efficiency ceiling**, **observability**, **task count**, and **interpretability bar**. Mod-110 locomotion sticks with PPO; sample-efficient real-robot training picks DreamerV3.
- **Imagination-quality metrics** — reconstruction loss, reward-head calibration, imagination-vs-real return gap — are the diagnostic kit every DreamerV3 run reports, and the first input to mod-111's safety case.
- Reference implementations: the authors' JAX code; a PyTorch port if needed; RLlib's DreamerV3 for Ray integration. Chapter 09's standard names the picks.

Chapter 07 picks up **reward engineering** at staff altitude — the discipline that keeps every recipe in chapters 03 / 05 / 06 from reward-hacking itself into a useless deployment.
