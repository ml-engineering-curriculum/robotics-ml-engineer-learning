# Offline RL — IQL, CQL, BCQ, and the Offline-to-Online Fine-Tune

## Motivation

Mod-106 shipped the demonstration-collection program and the LeRobot-schema dataset-versioning convention. Every organisation that runs that program accumulates a large, adjudicated, versioned corpus of demonstration trajectories. Behavioral cloning (mod-106 ch 02) uses that corpus as a supervised regression dataset. **Offline RL** uses the same corpus as the training distribution for an RL update that, when it works, produces a policy better than any demonstrator in the corpus.

That "when it works" is load-bearing. Offline RL is notoriously brittle: a vanilla Q-learning update on logged data overestimates values on actions the data distribution does not support, and the policy exploits the bogus values at deployment. Three recipes — **BCQ** (2019), **CQL** (2020), **IQL** (2021) — are the production-sturdy answers. Each one encodes **conservatism** or **pessimism** against unseen actions differently, and the trade-offs between them are what a staff engineer defends at design review.

This chapter writes the three recipes, the conservatism / pessimism / exploration trade-off, and the offline-to-online fine-tune pattern that ships safety-critical policies in production.

## Learning objectives

- State the **distribution-shift problem** in offline RL — why a standard actor-critic update applied to logged data diverges — and the two mechanisms (overestimation of OOD actions; action-distribution drift in the actor) that cause it.
- Ship **BCQ** (perturbation + VAE-conditioned action candidates), **CQL** (conservative Q learning with an explicit penalty on OOD Q), and **IQL** (implicit Q learning with expectile regression and advantage-weighted policy extraction); write the code paths and defend the choice per task.
- State the **conservatism / pessimism / exploration** trade-off and where each recipe sits on it.
- Ship the **offline-to-online fine-tune** pattern — pretrain offline (IQL / CQL), warm-start the online actor-critic, carefully managed exploration in the online phase — for safety-critical deployment.
- Use the **D4RL** and **Open X-Embodiment / LeRobot** benchmark suites; evaluate with the chapter-08 reporting discipline.
- Describe **d3rlpy** and **Tianshou**'s offline modules as the reference implementations the organisation uses; defend the escalation past SB3 (which does not ship these natively).

## Reading pointers

- Sergey Levine, Aviral Kumar, George Tucker, Justin Fu. *Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems*. [arXiv:2005.01643](https://arxiv.org/abs/2005.01643). The canonical survey.
- Scott Fujimoto, David Meger, Doina Precup. *Off-Policy Deep Reinforcement Learning without Exploration (BCQ)*. ICML 2019. [arXiv:1812.02900](https://arxiv.org/abs/1812.02900).
- Aviral Kumar, Aurick Zhou, George Tucker, Sergey Levine. *Conservative Q-Learning for Offline Reinforcement Learning (CQL)*. NeurIPS 2020. [arXiv:2006.04779](https://arxiv.org/abs/2006.04779).
- Ilya Kostrikov, Ashvin Nair, Sergey Levine. *Offline Reinforcement Learning with Implicit Q-Learning (IQL)*. ICLR 2022. [arXiv:2110.06169](https://arxiv.org/abs/2110.06169).
- Scott Fujimoto, Shixiang Shane Gu. *A Minimalist Approach to Offline Reinforcement Learning (TD3+BC)*. NeurIPS 2021. [arXiv:2106.06860](https://arxiv.org/abs/2106.06860). The baseline every CQL / IQL paper compares against.
- Yifan Wu, George Tucker, Ofir Nachum. *Behavior Regularized Offline Reinforcement Learning*. [arXiv:1911.11361](https://arxiv.org/abs/1911.11361). The policy-constraint framing.
- Rafael Rafailov, Kyle Beltran Hatch, Victor Kolev, John D. Martin, Mariano Phielipp, Chelsea Finn. *RvS: What is Essential for Offline RL via Supervised Learning?*. ICLR 2022. [arXiv:2112.10751](https://arxiv.org/abs/2112.10751). The upside-down-RL / supervised-offline-RL counterpoint.
- Lili Chen, Kevin Lu, Aravind Rajeswaran, Kimin Lee, Aditya Grover, Michael Laskin, Pieter Abbeel, Aravind Srinivas, Igor Mordatch. *Decision Transformer: Reinforcement Learning via Sequence Modeling*. NeurIPS 2021. [arXiv:2106.01345](https://arxiv.org/abs/2106.01345). The seq-model offline-RL point of comparison.
- Justin Fu, Aviral Kumar, Ofir Nachum, George Tucker, Sergey Levine. *D4RL: Datasets for Deep Data-Driven Reinforcement Learning*. [arXiv:2004.07219](https://arxiv.org/abs/2004.07219). [Project page](https://sites.google.com/view/d4rl/home).
- Takuma Seno, Michita Imai. *d3rlpy: An Offline Deep Reinforcement Learning Library*. JMLR 23(315), 2022. [JMLR link](https://jmlr.org/papers/v23/22-0193.html). [d3rlpy code](https://github.com/takuseno/d3rlpy).
- Open X-Embodiment Collaboration. *Open X-Embodiment: Robotic Learning Datasets and RT-X Models*. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864). The cross-embodiment logged corpus the robotics offline-RL recipes train on.
- Ashvin Nair, Murtaza Dalal, Abhishek Gupta, Sergey Levine. *AWAC: Accelerating Online Reinforcement Learning with Offline Datasets*. [arXiv:2006.09359](https://arxiv.org/abs/2006.09359). The offline-to-online precursor.
- Yi Zhao et al. *Finetuning Offline World Models in the Real World*. CoRL 2023 / 2024. Offline-to-online in the robotics setting.

## The distribution-shift problem, written down

A standard off-policy update (DQN / SAC / TD3; chapter 03) iterates:

```
Q(s, a) ← r + γ max_{a'} Q(s', a')            # (Q-learning; off-policy)
Q(s, a) ← r + γ E_{a' ~ π}[ Q(s', a') ]       # (actor-critic; off-policy)
```

In both updates the target queries `Q` at an action `a'` sampled from the *current policy*, which can lie outside the support of the dataset. The Q network, being a function approximator with no incentive to be calibrated off-distribution, **overestimates** on those actions. The actor, optimising `argmax_a Q(s, a)`, is pulled toward them. The next iteration's target query is further off-distribution. The feedback loop is called the **distribution-shift problem** or the **extrapolation problem**.

Under online RL the feedback loop self-corrects — the policy tries the action, the env returns a low reward, Q is updated. Under offline RL there is no interaction; the loop runs to divergence.

Three structural fixes exist, each one recipe:

1. **Constrain the policy to the data distribution.** BCQ: generate action candidates from a VAE trained on the dataset; choose the best among them (with a small learned perturbation). The actor cannot propose OOD actions by construction.
2. **Penalise Q on OOD actions.** CQL: add a regulariser `α · (E_{a ~ μ}[Q(s, a)] − E_{(s, a) ~ D}[Q(s, a)])` to the critic loss. Q is pushed down on actions sampled from a wide proposal `μ` (e.g. uniform + current policy) and pushed up on dataset actions. The resulting Q is a lower bound on the true Q over the data support.
3. **Avoid queries at OOD actions.** IQL: never query `Q(s, π(s))` during training; use **expectile regression** on `(s, a) ∈ D` to estimate `V(s) = Q^*(s, a^*)` where `a^*` is the "best action the data shows us in state `s`." The actor is extracted by advantage-weighted regression on dataset actions only.

The three recipes trade off expressiveness (how much the policy can improve over the dataset) against stability (how resistant the recipe is to distribution-shift collapse).

## BCQ — constrain by generative sampling

### The algorithm

- Train a **conditional VAE** `G(s) → a` on dataset transitions.
- Train two Q critics on target `r + γ max_{a' ~ G(s') + ξ_perturb} Q'(s', a')`, where `ξ_perturb` is a small learned perturbation network.
- At deployment: sample `N` actions from `G(s)`, perturb each, pick the one with the highest `Q`.

The key invariant: every action the critic queries lies within the VAE's support, which is the dataset's support.

### Where BCQ wins

- **Discrete-action or low-dimensional-continuous action spaces** where the VAE fits well.
- **Datasets with clear multi-modal structure** — the VAE captures the modes.
- **Simpler datasets** (D4RL MuJoCo medium / medium-replay) — BCQ was competitive with CQL at release.

### Where BCQ loses

- **High-dimensional action spaces** where the VAE fits poorly.
- **Narrow / expert-only datasets** — the VAE collapses to a single mode and the critic sees no exploration signal.
- **Robot tasks with 7–14 DoF** — BCQ's VAE is harder to tune than CQL's single `α` hyperparameter.

### d3rlpy reference

```python
import d3rlpy
from d3rlpy.algos import BCQConfig
from d3rlpy.dataset import MDPDataset

dataset = MDPDataset(observations=obs, actions=acts, rewards=rews, terminals=dones)

bcq = BCQConfig(
    actor_learning_rate=1e-3,
    critic_learning_rate=1e-3,
    imitator_learning_rate=1e-3,  # the VAE
    batch_size=100,
    rl_start_step=0,
    beta=0.5,                      # weight on BC loss in the perturbation network
    n_action_samples=100,          # N candidates at deployment
).create()

bcq.fit(dataset, n_steps=500_000)
```

## CQL — penalise Q on OOD actions

### The algorithm

A standard off-policy actor-critic (TD3- or SAC-style) with an added **conservative penalty** on the critic:

```
L_Q^CQL(φ) = L_Q^TD(φ)
           + α · ( log sum_{a} exp(Q_φ(s, a)) − E_{(s, a) ~ D}[Q_φ(s, a)] )
```

The `log sum exp` is the LogSumExp over actions sampled from a wide proposal (uniform + current policy); it pushes Q down on sampled actions and up on dataset actions. `α` is the conservatism weight; too small → divergence; too large → over-conservative, no policy improvement over the dataset.

Automatic `α` tuning is standard: `α` is adjusted so the OOD overestimate stays within a target budget (`log(10)`-style).

### Where CQL wins

- **Narrow or expert-only datasets** — the conservatism prevents collapse where BCQ's VAE fails.
- **Datasets where the demonstrator is weak** — CQL can extract policies better than the dataset's average behaviour.
- **Robot manipulation on 7-DoF arms** — the per-dim scale CQL cares about is small.

### Where CQL loses

- **High-stakes deployments where `α` is hard to tune.** A bad `α` is silent — the policy underperforms but doesn't fail visibly.
- **Datasets with very sparse rewards** — CQL's pushed-down Q compresses the advantage; policy extraction becomes noisy.

### d3rlpy reference

```python
from d3rlpy.algos import CQLConfig

cql = CQLConfig(
    actor_learning_rate=3e-4,
    critic_learning_rate=3e-4,
    temp_learning_rate=3e-4,       # entropy temp (SAC-style)
    alpha_learning_rate=1e-4,      # conservatism weight
    conservative_weight=5.0,
    n_action_samples=10,           # LogSumExp proposal samples
    batch_size=256,
).create()

cql.fit(dataset, n_steps=1_000_000)
```

## IQL — avoid OOD queries entirely

### The algorithm

Three networks: `V_ψ(s)`, two `Q_φ(s, a)` critics, a stochastic actor `π_θ(a | s)`. The three losses are:

1. **Expectile regression for `V`** on dataset transitions:
    ```
    L_V = E_{(s, a) ~ D}[ L_2^τ( Q_{φ'}(s, a) − V_ψ(s) ) ]
    ```
   where `L_2^τ(u) = |τ − 𝟙(u < 0)| · u²` is the asymmetric expectile loss. For `τ > 0.5` the loss biases `V` toward higher Q values in the state's action distribution — effectively estimating `max_a Q(s, a)` restricted to the data support. Typical `τ = 0.7`.
2. **Q loss** on dataset transitions:
    ```
    L_Q = E_{(s, a, r, s') ~ D}[ (Q_φ(s, a) − (r + γ V_ψ(s')))² ]
    ```
   The Q target uses `V_ψ(s')` — no query at `π(s')`. **This is the trick.** No OOD queries.
3. **Advantage-weighted policy extraction:**
    ```
    L_π = E_{(s, a) ~ D}[ exp(β · (Q − V)) · log π_θ(a | s) ]
    ```
   The policy is trained to imitate dataset actions, up-weighted by the advantage. `β` controls how aggressively the policy prefers high-advantage actions. The actor only sees dataset actions.

### Why IQL is the 2024–2026 default

- **No OOD query at any training step.** Distribution shift is structurally impossible to amplify.
- **Single `τ`, single `β` hyperparameters.** Easier to tune than CQL's `α` auto-tuner.
- **Clean separation of value estimation and policy extraction.** The two phases can be inspected independently.
- **Offline-to-online fine-tune pattern is cleanest with IQL** — the actor is extracted by AWR, which has a known online analogue (Peng et al. 2019 AWR; Nair et al. 2020 AWAC).

### Where IQL may underperform

- **Datasets with long-tail multi-modal actions** — the expectile biases `V` to the high end, but the AWR can still regress on the modes' center; a hybrid with a more expressive actor (diffusion, transformer) is a research direction.
- **Tiny datasets** — AWR can be noisy; BCQ's generative modeling might fit better.

### d3rlpy reference

```python
from d3rlpy.algos import IQLConfig

iql = IQLConfig(
    actor_learning_rate=3e-4,
    critic_learning_rate=3e-4,
    value_learning_rate=3e-4,
    batch_size=256,
    expectile=0.7,                 # τ
    weight_temp=3.0,                # β in exp(β · A)
    max_weight=100.0,
    n_critics=2,
).create()

iql.fit(dataset, n_steps=1_000_000)
```

## The conservatism / pessimism / exploration triangle

| Recipe | Primary mechanism | Best dataset shape | Primary tuning knob |
|---|---|---|---|
| **BCQ** | Policy constrained by generative model | Multi-modal, moderate dim | `n_action_samples`, VAE capacity |
| **CQL** | Pessimistic Q (pushed-down OOD) | Narrow expert; weak-demo; broad behaviour | Conservatism weight `α` |
| **IQL** | No OOD queries (expectile + AWR) | Any dataset with enough diversity in actions per state | Expectile `τ`, AWR temperature `β` |
| **TD3+BC** | Actor BC-regularised | Simple baseline; near-expert data | BC weight |
| **AWAC** | AWR-extracted actor with online fine-tune | Offline pretrain → online | AWR β |

Two secondary axes a staff engineer cares about:

- **Policy expressiveness.** Vanilla IQL uses a Gaussian actor; AWR regression collapses on strong multi-modality. Diffusion-policy actors trained with AWR (IDQL, Diffusion-QL) address this; chapter 06 and mod-106 chapter 04 are the substrate.
- **Robot-safety-adjacent exploration.** The offline policy must not be *too* exploitative off-distribution even at deployment. Safety-shielding at deployment (mod-111) and online fine-tune with bounded exploration (below) are the standard mitigations.

## The offline-to-online fine-tune pattern

Offline pretraining followed by online fine-tune is how safety-critical robot RL ships in 2026. The pattern:

1. **Offline pretrain** (IQL or CQL) on the logged demonstration + exploration corpus. Train for the full offline budget — do not stop early.
2. **Warm-start** the online actor-critic. The pretrained actor / critic (/ `V` in IQL) is loaded. The replay buffer is initialised with the offline dataset (or a prioritised subsample).
3. **Online fine-tune** with a **conservative algorithm** (AWAC; CQL with `α → α_small`; IQL kept frozen during initial online phase). Exploration is bounded (reduced entropy coefficient; action-space-size-proportional noise; `ε`-decay from a small initial value).
4. **Safety shielding** at deployment (mod-111). The fine-tuned policy's action can be overridden by a safe-controller when it violates a monitored envelope.
5. **Evaluation** per the chapter-08 reporting standard: pretrained policy, fine-tuned policy, and a from-scratch online baseline all evaluated on the same seed set and eval tasks.

### Why not just "online RL from scratch with the offline data in the replay"

Three reasons:

- **Cold-start divergence.** From-scratch actor-critic on the offline buffer re-runs the distribution-shift problem offline-RL recipes exist to prevent.
- **Sample wastage.** The offline corpus is expensive to collect; starting from scratch throws away the pretraining signal.
- **Safety at step 1.** The first on-robot step of fine-tuning is the pretrained policy's action; the first step of "from-scratch online RL" is random. On a real robot this matters.

### AWAC — the canonical offline-to-online bridge

Nair et al. 2020 AWAC was the first recipe to make this pattern work cleanly: the actor is advantage-weighted during both the offline phase and the online phase; the critic is a TD3 / SAC-style off-policy critic. The transition from offline to online is a single buffer-mix hyperparameter: `p_offline` → decays from 1.0 to 0.1 over the online phase. IQL + a short AWAC-style online tail is a 2024 production pattern.

## Robotics-specific gotchas

- **Observation-space skew.** The offline corpus came from one teleop rig; the online fine-tune runs on a different one (new camera calibration, new encoder choice). Chapter 09's provenance keys must include the rig / encoder / dataset revision; a silent rig change invalidates the offline pretraining.
- **Action-space mismatch.** The offline data is joint-position; the online controller is joint-torque. The two are not interchangeable without a kinematic inversion (mod-102 territory). Chapter 05's pretraining assumes action-space identity.
- **Horizon mismatch.** Offline episodes are typically shorter than online eval episodes; `γ`-discounting changes behaviour at different horizons. Keep `γ` and `max_episode_steps` consistent across the pretrain → fine-tune → eval chain.
- **Reward normalisation.** Offline rewards are frequently clipped or binarised (success / fail per episode); online rewards may be dense. Keep both consistent; log both scales.
- **DR mismatch.** The offline corpus was collected under a specific environmental distribution; the online fine-tune runs under a different DR schedule. Keep the DR configs explicit; log the DR config hash per run.

## Benchmarks and evaluation

- **D4RL** (Fu et al. 2020) — the standard offline-RL benchmark suite. MuJoCo tasks (medium, medium-replay, medium-expert, expert, random splits); AntMaze (sparse-reward long-horizon); Adroit (manipulation). Every offline-RL paper reports here; so do you.
- **Open X-Embodiment + LeRobot** (Open X-Embodiment, 2023; HuggingFace LeRobot, 2024) — cross-embodiment logged robot manipulation data; the robotics-flavoured D4RL. For a robotics IQL run, pick a LeRobot task with an available D4RL-equivalent split, or construct one from the RLDS schema.
- **Chapter-08 reporting standard** applies: 5+ seeds, IQM + bootstrap CI via `rliable`, ablation on the primary conservatism hyperparameter. CQL's `α`, BCQ's `n_action_samples`, IQL's `τ` are the ablations design-review asks for.

## Library choice

- **d3rlpy** (Seno, Imai, 2022). First-class offline-RL library. Ships BCQ, CQL, IQL, TD3+BC, DT, PLAS, AWAC, and the trainers. d3rlpy is the organisation's reference for offline-RL recipes.
- **Tianshou** (chapter 04). Offline module ships the same recipes under a unified API; use it when you also need Tianshou's online algorithms.
- **SB3 contrib** has a thin offline-RL story; not the first pick.
- **CleanRL** has single-file IQL and AWAC; use for debugging.

Chapter 09's algorithm-library standard picks **d3rlpy** as the offline-RL default and **Tianshou** as the escalation for breadth.

## Common bugs

- **"CQL `α` auto-tunes to zero, policy explodes."** The auto-tuner's budget is wrong. Set a floor; monitor the OOD-vs-ID Q gap directly as a metric.
- **"IQL policy plateaus below the dataset's average."** `β` too small; AWR not exploiting advantages. Raise `β` carefully; at very high `β` the regression collapses to the top-`k` actions.
- **"BCQ VAE converges but critic doesn't."** VAE generation is too narrow; the critic never sees enough action diversity. Raise `n_action_samples`; widen the perturbation noise.
- **"Offline-to-online fine-tune regresses on the pretrained task."** Online exploration is too aggressive early. Start with the pretrained actor's exploration noise reduced by 2–5×; raise over the fine-tune.
- **"Offline RL is better than BC on D4RL but worse than BC on our logged corpus."** The corpus is near-expert; BC is strong; offline RL's conservatism costs more than it gains. Measure BC-vs-offline-RL per task, not per benchmark.
- **"Reward model used for offline RL was shaped for the demo collection, not for policy evaluation."** Shift reality to the shaped reward or re-label the dataset. Mixing the two silently is the most common offline-RL failure.
- **"OpenX data loaded with the wrong action coordinate frame."** Cross-embodiment data has per-dataset action conventions. Normalise at load; include the normalisation in the provenance keys.

## Summary

- **Offline RL** turns a logged corpus into an RL-trained policy; the core difficulty is **distribution shift** in the critic's target.
- **Three recipes** handle it: **BCQ** (constrain policy to data support), **CQL** (pessimistic Q penalty), **IQL** (no OOD queries via expectile + AWR).
- **IQL is the 2024–2026 default** — single-hyperparameter stability, cleanest offline-to-online bridge, structurally safe against the distribution-shift blow-up.
- The **offline-to-online fine-tune** pattern is the safety-critical production shape: offline pretrain (IQL / CQL), warm-start, bounded-exploration online fine-tune, shielded deployment.
- **d3rlpy** is the reference library; **Tianshou** is the escalation; **SB3** is not the pick here.
- **D4RL** is the offline-RL benchmark; **Open X-Embodiment / LeRobot** are the robotics corpora.
- Robotics-specific gotchas — rig skew, action-space mismatch, horizon mismatch, DR mismatch — are a frequent cause of silent regression; chapter 09's provenance keys catch them.

Chapter 06 opens the **model-based RL** regime — **DreamerV3** and the world-models line — the sample-efficient alternative when neither online nor offline model-free RL is tractable.
