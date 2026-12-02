# Ray RLlib and Tianshou — When to Escalate Past SB3 and CleanRL

## Motivation

Chapter 03 pinned **Stable-Baselines3** as the production reference and **CleanRL** as the debugging reference for PPO / SAC / TD3. Those two cover the overwhelming majority of RL work the organisation ships. A staff engineer still needs to know when they *do not* cover it — and what to reach for next. Two libraries earn the escalation slot:

- **Ray RLlib** — when **distribution at scale** is the bottleneck: multi-node, multi-agent, or multi-task RL where SB3's `SubprocVecEnv` hits its ceiling and the Ray cluster is the smaller lift.
- **Tianshou** — when **algorithm breadth** is the bottleneck: the algorithm you need (e.g. QR-DQN, Rainbow, REDQ, PSRL, PETS, ICM / RND exploration) is first-class in Tianshou and absent or dated in SB3.

This chapter writes the escalation rubric, the migration cost per library, and the specific research-velocity cases where each one earns its slot. The default is still SB3 + CleanRL — this chapter does not relax that.

## Learning objectives

- Defend when to **escalate to Ray RLlib** and when to **escalate to Tianshou** against an "always-SB3" default.
- Describe RLlib's **IMPALA / APPO / Ape-X** distributed architecture and when its architecture (not just its scale) matters.
- Describe Tianshou's unified **off-policy / on-policy / offline / model-based** policy API and the algorithms that live there but not in SB3.
- Write the **migration-cost checklist** every escalation passes before it is adopted into the algorithm library.
- Identify the **three anti-patterns** engineers invoke to justify a library switch (chasing a paper, chasing a flashy benchmark number, chasing a feature SB3 has in a contrib package) and how to push back.

## Reading pointers

- Eric Liang, Richard Liaw, Robert Nishihara, Philipp Moritz, Roy Fox, Ken Goldberg, Joseph E. Gonzalez, Michael I. Jordan, Ion Stoica. *RLlib: Abstractions for Distributed Reinforcement Learning*. ICML 2018. [arXiv:1712.09381](https://arxiv.org/abs/1712.09381).
- Ray Team. [*RLlib documentation*](https://docs.ray.io/en/latest/rllib/index.html).
- Lasse Espeholt, Hubert Soyer, Remi Munos, et al. *IMPALA: Scalable Distributed Deep-RL with Importance Weighted Actor-Learner Architectures*. ICML 2018. [arXiv:1802.01561](https://arxiv.org/abs/1802.01561).
- Dan Horgan, John Quan, David Budden, et al. *Distributed Prioritized Experience Replay (Ape-X)*. ICLR 2018. [arXiv:1803.00933](https://arxiv.org/abs/1803.00933).
- Lasse Espeholt, Raphaël Marinier, Piotr Stanczyk, Ke Wang, Marcin Michalski. *SEED RL: Scalable and Efficient Deep-RL with Accelerated Central Inference*. ICLR 2020. [arXiv:1910.06591](https://arxiv.org/abs/1910.06591).
- Jiayi Weng, Huayu Chen, Dong Yan, Kaichao You, Alexis Duburcq, Minghao Zhang, Yi Su, Hang Su, Jun Zhu. *Tianshou: A Highly Modularized Deep Reinforcement Learning Library*. JMLR 23(267), 2022. [JMLR link](https://jmlr.org/papers/v23/21-1127.html). [Tianshou code](https://github.com/thu-ml/tianshou).
- Matteo Hessel, Joseph Modayil, Hado van Hasselt, Tom Schaul, Georg Ostrovski, Will Dabney, Dan Horgan, Bilal Piot, Mohammad Azar, David Silver. *Rainbow: Combining Improvements in Deep Reinforcement Learning*. AAAI 2018. [arXiv:1710.02298](https://arxiv.org/abs/1710.02298).
- Xinyue Chen, Che Wang, Zijian Zhou, Keith Ross. *Randomized Ensembled Double Q-Learning: Learning Fast Without a Model (REDQ)*. ICLR 2021. [arXiv:2101.05982](https://arxiv.org/abs/2101.05982).
- Will Dabney, Mark Rowland, Marc G. Bellemare, Rémi Munos. *Distributional Reinforcement Learning with Quantile Regression (QR-DQN)*. AAAI 2018. [arXiv:1710.10044](https://arxiv.org/abs/1710.10044).

## When to escalate to Ray RLlib

### The distribution ceilings SB3 hits

SB3's vector-env abstractions (`SubprocVecEnv`, `DummyVecEnv`) scale to the parallelism of a single machine. The hard ceilings:

- **Single-node CPU count** on `SubprocVecEnv`. 64–128 envs per node is a common wall; at 256+ the inter-process communication dominates.
- **Single-node memory** for the replay buffer. `1M × obs_dim × float32` at `obs_dim = 1024` is 4 GB; multiply by multiple critics and target nets; a 24 GB-RAM node tops out quickly.
- **Single-model-size.** Large transformer policies or shared large encoders cannot be stepped through a single GPU at `num_envs = 4096`.
- **Single-dataset-size.** A few billion env-steps of offline data cannot be streamed from a single-node replay.

If the task is at those ceilings, the question is "RLlib on Ray, or hand-roll `torch.distributed` on a Slurm cluster?" RLlib exists because the second option is a large engineering project; RLlib gives you the distribution abstractions for roughly the cost of its API.

### RLlib's distributed architectures

Four architectures RLlib ships that matter for robotics:

1. **PPO with distributed rollout workers.** The default on-policy RLlib setup. Each worker runs a copy of the policy, collects a shard of the rollout, pushes gradients (or activations, SEED-RL style) to a central learner. Scale: hundreds of rollout workers.
2. **IMPALA** (Espeholt et al. 2018). Actor-learner with V-trace off-policy correction. Scales on-policy-flavoured training to cluster scale by relaxing the on-policyness.
3. **APPO** (Asynchronous PPO; RLlib's variant). PPO with lagged-worker tolerance; a practical IMPALA with the PPO-clip objective engineers already know.
4. **Ape-X** (Horgan et al. 2018). Distributed off-policy with prioritised replay; many actors push to a central replay buffer; a learner trains from the buffer. Scales DQN-style and SAC-style training horizontally.

Use these when **the number of env-steps per unit wall-clock on a single node is the bottleneck** and the task is not visual-sim-fidelity-bounded. Isaac Lab's PhysX-on-GPU harness (mod-105 ch 05) already pushes a single GPU to huge env throughput; RLlib is the right tool when you need *more nodes*, not more env-steps-per-node.

### What RLlib buys that SB3 does not

- **Multi-node distribution** out of the box via Ray.
- **Multi-agent RL** first-class — the `MultiAgentEnv` abstraction and shared / parameter-sharing policies. SB3's multi-agent story is a thin contrib layer.
- **Curriculum** via `set_task` callbacks across all workers in lockstep.
- **Checkpointed, resume-able jobs** via Ray's object store; important for cluster pre-emption.
- **Algorithms not in SB3 at all:** APPO, IMPALA, Ape-X, DreamerV3 (RLlib has a reference implementation), Decision Transformer, MARWIL.

### What RLlib charges

- **API surface area.** The config is deep; the API changes across major versions (the 2024 "new API stack" is a non-trivial migration from 2023). Pin the version in the organisation standard.
- **Debugging difficulty.** When a run is wrong, bisecting across Ray's actor model is harder than bisecting a single-file CleanRL script.
- **Ray cluster ownership.** Someone owns the cluster (your `training-pipeline-engineer` peer; chapter 09 writes the contract). You are consuming it, not running it.
- **Dependencies.** RLlib's TF / PyTorch / JAX matrix is large; a pinned Python environment is required.

Cost roughly: if SB3 suffices, use SB3. If you need multi-node distribution, multi-agent, or a specific RLlib algorithm, the escalation is justified.

## When to escalate to Tianshou

### The algorithm-breadth problem

SB3 supports **PPO, A2C, DDPG, TD3, SAC, DQN**, and a handful of contrib-package algorithms. Tianshou supports those plus:

- **QR-DQN** (distributional DQN, Dabney et al. 2018) and **C51** (Bellemare et al. 2017) — distributional value learning.
- **Rainbow** — the composite DQN.
- **REDQ** (Chen et al. 2021) — randomised ensembled double-Q, sample-efficient off-policy.
- **DroQ** — dropout-regularised Q.
- **PSRL / PETS** — model-based planning.
- **ICM**, **RND** — curiosity-driven exploration, first-class policy wrappers.
- **PPO / SAC / TD3** — the same recipes SB3 ships, with a different abstraction.
- **Offline RL** — the Tianshou offline module includes **IQL, CQL, BCQ, TD3+BC, Decision Transformer** (chapter 05's territory).

### Tianshou's unified policy API

Every Tianshou policy inherits from `BasePolicy` and exposes `.forward`, `.learn`, `.exploration_noise`. Trainers (`OffpolicyTrainer`, `OnpolicyTrainer`, `OfflineTrainer`) are agnostic to the policy. The practical effect: swapping algorithms is a config change, not a rewrite. For experimentation across the algorithm catalogue this is a 2–5× speed-up over SB3 + contrib.

### What Tianshou buys that SB3 does not

- **Algorithm breadth** — the full list above, under one API.
- **Modularity** — the policy / trainer / collector / buffer separation is cleaner than SB3's. Custom policies drop in more easily.
- **PettingZoo multi-agent** support out of the box.
- **Offline-RL first-class** — Tianshou's `OfflineTrainer` + the `tianshou.data` buffer abstractions are what chapter 05's recipes target.

### What Tianshou charges

- **Smaller user base than SB3.** When an SB3 bug has a thread on Stack Overflow, Tianshou's equivalent might not.
- **Faster API churn.** The 1.0 release in 2024 is a breaking change from the 0.4-series.
- **Fewer pretrained reference runs.** SB3's zoo publishes hyperparameters + runs for 200+ environments. Tianshou's examples are thinner.

Cost: use Tianshou when the algorithm you need is first-class there and not in SB3. Keep SB3 for the defaults.

## The escalation rubric

| Trigger | Escalate to | Rationale |
|---|---|---|
| Need multi-node distributed PPO at ≥ 32 workers | **RLlib (APPO / IMPALA)** | SB3 single-node ceiling |
| Need multi-agent RL (cooperative or competitive) | **RLlib** | First-class `MultiAgentEnv` |
| Need distributed off-policy (Ape-X-style) | **RLlib (Ape-X)** | Not in SB3 at all |
| Need offline-RL recipes (IQL, CQL, BCQ) in-production | **Tianshou** or **d3rlpy** (ch 05) | SB3's offline story is thin |
| Need distributional RL (C51, QR-DQN, IQN) | **Tianshou** | Not in SB3 core |
| Need curiosity exploration (ICM, RND) wrapper | **Tianshou** | SB3 contrib exists but less polished |
| Need REDQ / DroQ for sample-efficient off-policy | **Tianshou** | Not in SB3 |
| Researching a new algorithm; want fast iteration | **CleanRL** → **Tianshou** | Single-file → modular class, not a jump to RLlib |
| None of the above | **SB3** | Don't pay the migration cost |

The rubric is intentionally conservative. Chapter 09's standard requires every escalation to cite a row of this table.

## The migration-cost checklist

Any switch from the default library passes:

- [ ] **The row of the escalation rubric** the switch is justified by is cited.
- [ ] **A side-by-side run** on a canonical task (`HalfCheetah-v4` for continuous control, `CartPole-v1` for discrete) reproduces SB3's result in the new library before the switch. This catches wiring bugs.
- [ ] **Hyperparameters** are translated with explicit mapping; the config-translation is reviewed.
- [ ] **Provenance keys** (chapter 09) are logged in the new library with the same W&B conventions.
- [ ] **Evaluation harness** is unchanged — the eval env, the seed set, the success predicate are the SB3 ones. Only the trainer changed.
- [ ] **Rollback path** — the SB3 config and the new-library config are both committed; either one reproduces the prior result in a sprint.

Without the checklist, "we switched to RLlib for Reason X" quietly becomes "we now maintain two incompatible recipes and nobody remembers why."

## Three anti-patterns

The engineer sees these quarterly. All three are "escalate" asks that should be denied:

### "The paper uses RLlib / Tianshou, so we should too."

A paper's library choice optimises for the *paper's* goals (reviewer convention, author's existing code). Your library choice optimises for maintainability. Reproduce the paper's result in SB3 unless one of the escalation-rubric rows applies.

### "Library X has a new flashy benchmark number on task Y."

Benchmark numbers come and go. A library's **long-term maintainability**, **documentation quality**, and **test coverage** are what you ship on. SB3 wins all three and stays current with PyTorch versions; many research libraries do not.

### "SB3 has it in a contrib / experimental package."

SB3 Contrib is first-party enough. A contrib algorithm (QR-DQN, TQC, Maskable PPO) in SB3 is usually a better bet than the equivalent in a less-maintained library.

## A note on the mod-105 harness

The massively-parallel RL harness mod-105 chapter 05 ships (MJX + Isaac Lab) is **independent of the algorithm library**. The pattern:

- **MJX + `rsl_rl` or `brax`-native PPO** — the JAX-first stack; MJX handles env, `rsl_rl`-style loops handle PPO. SB3 does not plug into MJX directly.
- **Isaac Lab + `rsl_rl` or `rl_games`** — the PyTorch-first stack; Isaac Lab ships the env, `rsl_rl` or `rl_games` handles PPO at Isaac-Lab-scale.
- **Isaac Lab + SB3** — works for small `num_envs`; does not scale to Isaac's `num_envs = 4096` without adapters.
- **Isaac Lab + RLlib** — works and scales, at the RLlib configuration cost.

Chapter 09's algorithm-library standard names `rsl_rl` and `rl_games` explicitly for the massively-parallel-sim case and keeps SB3 / CleanRL / RLlib / Tianshou as the broader catalogue.

## Summary

- **Default:** SB3 for production, CleanRL for debugging.
- **Escalate to RLlib** for multi-node distribution, multi-agent, or distributed off-policy (Ape-X-style).
- **Escalate to Tianshou** for algorithm breadth — distributional RL, REDQ, offline-RL recipes, curiosity exploration.
- Every escalation cites a row of the rubric, passes the migration-cost checklist, and keeps a rollback path to SB3.
- The **massively-parallel-sim** case (mod-105 ch 05) runs on `rsl_rl` / `rl_games` native, not on SB3; chapter 09 names them.
- The three "escalate" anti-patterns — chasing a paper, chasing a benchmark number, chasing a feature SB3 has in contrib — are denied by default.

Chapter 05 opens the offline-RL regime — **IQL, CQL, BCQ** — the one place where SB3 is weakest and the recipe set this module takes most seriously.
