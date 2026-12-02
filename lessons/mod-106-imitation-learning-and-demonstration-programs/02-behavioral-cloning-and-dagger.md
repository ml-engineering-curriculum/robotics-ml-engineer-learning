# Behavioral Cloning and DAgger — the Baseline and the On-Policy Fix

## Motivation

Every IL recipe in the rest of this module is built on top of two ideas that fit in a page each: **supervised regression from `obs → action`** (behavioral cloning, BC) and **on-policy data aggregation** (DAgger). BC is the baseline every staff engineer still runs first, because it tells you three things cheaply: whether the demonstrations contain enough signal to learn the task, whether the observation stream is adequate, and whether the labelling convention is self-consistent. DAgger is the textbook fix for the single failure mode BC has in common with every supervised method applied to control — **covariate shift**.

Neither recipe is the state of the art for 2026 bimanual or dexterous visuomotor tasks (chapters 03–05 pick those up). Both are mandatory vocabulary for every engineer on the team, and the covariate-shift argument from this chapter is the reason action-chunking, receding-horizon control, and residual-RL corrections exist in the recipes that follow.

## Learning objectives

- Derive **behavioral cloning** as maximum-likelihood regression on `(obs, action)` pairs and recognise its single failure mode (**compounding error from covariate shift**).
- Author a **production BC baseline** in the LeRobot framework — dataset loader, policy head, optimiser, action-space normalisation, evaluation loop.
- Derive **DAgger** and explain *why* on-policy data aggregation provably bounds the regret relative to BC.
- Choose between **DAgger, HG-DAgger, SafeDAgger, and EnsembleDAgger** based on operator availability and safety constraints.
- Diagnose the **four BC failure modes** that chapters 03–05 are each engineered around — covariate shift, mode collapse under multi-modal action distributions, state-only latency blind spots, and label noise from operator disagreement.

## Reading pointers

- Dean A. Pomerleau. *ALVINN: An Autonomous Land Vehicle in a Neural Network*. NIPS 1988. The BC origin paper.
- Stéphane Ross, Geoffrey J. Gordon, J. Andrew Bagnell. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning* (**DAgger**). AISTATS 2011. [arXiv:1011.0686](https://arxiv.org/abs/1011.0686). The covariate-shift fix.
- Michael Kelly, Chelsea Sidrane, Katherine Driggs-Campbell, Mykel J. Kochenderfer. *HG-DAgger: Interactive Imitation Learning with Human Experts*. ICRA 2019. [arXiv:1810.02890](https://arxiv.org/abs/1810.02890). Human-gated DAgger.
- Jonathan Zhang, Kris Cho. *SafeDAgger: Query-Efficient Imitation Learning for End-to-End Autonomous Driving*. AAAI 2017. [arXiv:1605.06450](https://arxiv.org/abs/1605.06450). Safety-filtered DAgger.
- Kunal Menda, Katherine Driggs-Campbell, Mykel J. Kochenderfer. *EnsembleDAgger: A Bayesian Approach to Safe Imitation Learning*. IROS 2019. [arXiv:1807.08364](https://arxiv.org/abs/1807.08364). Uncertainty-gated DAgger.
- Yunfei Bai, Pieter Abbeel. *DAgger By Example* — reference tutorial, in most modern IL courses.
- HuggingFace. [`lerobot`](https://github.com/huggingface/lerobot) — the reference framework; chapter 07 pins its dataset schema.
- Jonathan Ho, Stefano Ermon. *Generative Adversarial Imitation Learning (GAIL)*. NeurIPS 2016. [arXiv:1606.03476](https://arxiv.org/abs/1606.03476). Adversarial-IL counterpoint (not the default; useful boundary).

## Behavioral cloning, written as math

A demonstration dataset is a set of trajectories `D = {τ_i}` where each trajectory `τ_i = (o_0, a_0, o_1, a_1, …, o_T, a_T)` is produced by an **expert policy** `π_E` (the teleoperator). BC fits a parameterised policy `π_θ(a | o)` by maximum likelihood:

```
L_BC(θ) = − E_{(o, a) ~ D} [ log π_θ(a | o) ]
```

In practice the expert policy is deterministic to near-determinism (the operator has a single intended action per state); for a Gaussian head the negative log-likelihood collapses to mean-squared error on the action:

```
L_BC(θ) = E_{(o, a) ~ D} [ || a − μ_θ(o) ||² ]
```

For a discrete-action head it is cross-entropy; for a diffusion head (chapter 04) it is a denoising-score-matching loss; for a CVAE head (chapter 03) it is an ELBO. The structure — **supervised regression on observed `(o, a)` pairs** — is the same.

### Why BC alone fails on a robot

BC assumes `o` is drawn from the **expert's** state-visitation distribution `d_{π_E}`. At deployment, `o` is drawn from `d_{π_θ}` — the *policy's own* visitation distribution. These differ, because a tiny action error at step `t` moves the robot to a state the expert never visited, which produces a slightly worse action at step `t+1`, which compounds.

The compounding-error bound (Ross & Bagnell, AISTATS 2011): if the per-step BC error under `d_{π_E}` is `ε`, the policy's expected cost over a horizon `T` is bounded by `T² ε` — **quadratic in the horizon**. On a one-step task (`T=1`) BC is tight; on a hundred-step task (`T=100`) a 1 % per-step error can produce a 100 % total failure.

This is the single argument every IL engineer must be able to make on demand. Every recipe in chapters 03–09 is engineered to fight this bound one way or another:

- **ACT (chapter 03)** collapses `T` by predicting k-step **action chunks**; the effective horizon per policy call is `T/k`.
- **DAgger (below)** replaces the expert's visitation distribution with the policy's; the bound becomes linear in `T` (Ross et al., AISTATS 2011, Theorem 4.2).
- **Diffusion Policy (chapter 04)** uses receding-horizon control with a *multi-step action plan* that is re-planned every few steps, cutting compounding error the same way ACT does.
- **Hybrid BC + residual RL (chapter 09)** adds a thin learned corrector on top of the BC base that *fits* the gap on-policy.

### A production BC baseline

The LeRobot framework is this module's reference. A minimal BC policy on a LeRobot `LeRobotDataset`:

```python
from pathlib import Path
import torch
from torch.utils.data import DataLoader
from lerobot.datasets.lerobot_dataset import LeRobotDataset
from lerobot.policies.normalize import Normalize, Unnormalize

dataset = LeRobotDataset(
    repo_id="lerobot/pusht",
    delta_timestamps=None,
    revision="v2.1",          # pin — never a branch pointer
)
loader = DataLoader(dataset, batch_size=64, shuffle=True, num_workers=4)

obs_dim = dataset.features["observation.state"].shape[-1]
action_dim = dataset.features["action"].shape[-1]

normalize = Normalize({"observation.state": "mean_std",
                       "action":            "min_max"},
                      dataset.stats)
unnormalize = Unnormalize({"action": "min_max"}, dataset.stats)

policy = torch.nn.Sequential(
    torch.nn.Linear(obs_dim, 256), torch.nn.ReLU(),
    torch.nn.Linear(256, 256),     torch.nn.ReLU(),
    torch.nn.Linear(256, action_dim),
)
opt = torch.optim.AdamW(policy.parameters(), lr=1e-4, weight_decay=1e-4)

for epoch in range(100):
    for batch in loader:
        batch = normalize(batch)
        pred = policy(batch["observation.state"])
        loss = torch.nn.functional.l1_loss(pred, batch["action"])
        opt.zero_grad(); loss.backward(); opt.step()
```

Four production rules the snippet hints at and chapters 03–07 formalise:

1. **Pin the dataset revision.** `revision="v2.1"` not `revision="main"`. Chapter 07 enforces this at the dataset-versioning layer.
2. **Normalise observations *and* actions.** Action-space normalisation (min-max for bounded joint-pos actions, mean-std for velocity actions) stabilises training. Pulling the stats from `dataset.stats` (not recomputed per-run) is what keeps baselines reproducible.
3. **L1, not L2, is the IL default.** L2 is biased toward the mean of multi-modal expert actions; L1 is robust to label noise and to outlier demonstrations the adjudication loop (chapter 06) could not catch. ACT and Diffusion Policy use L1 for the same reason.
4. **Separate the policy class from the training loop.** The snippet's MLP is a placeholder; the loop is identical for ACT and Diffusion Policy with the head and loss swapped.

### What BC does *not* fix

- **Covariate shift** — the compounding-error bound above. The recipes in chapters 03–05 fight this; DAgger below is the vanilla fix.
- **Multi-modal action distributions** — BC with a Gaussian head averages modes and produces the "straight-down-the-middle" failure that is almost impossible to debug visually. Chapter 04 (Diffusion Policy) is the answer.
- **Operator disagreement / label noise** — two operators demonstrating the same task make different micro-choices; BC regresses to their mean. Chapter 06 (teleop + adjudication) is the dataset-side answer; the Datasheet for Datasets (chapter 07) is the provenance-side answer.
- **Observation-latency blind spots** — on a real robot the policy's observation at time `t` reflects the state at `t − δ` for some bus-roundtrip `δ`. BC on a dataset where this latency was different (e.g. recorded off-policy under different hardware) silently misaligns the `(o, a)` pairs.

## DAgger — the on-policy fix

DAgger (Ross, Gordon, Bagnell 2011) breaks the chicken-and-egg: the policy fails on states the expert never visited, so the expert needs to label those states, so the dataset must grow as the policy improves.

### The algorithm

```
D ← expert demonstrations
π_1 ← train BC on D
for i = 1 … N:
    τ_i ← roll out π_i  (on the real robot or in sim)
    D_i ← { (o_t, π_E(o_t)) for o_t in τ_i }   # expert labels the policy's states
    D ← D ∪ D_i
    π_{i+1} ← train on D   (from scratch or fine-tune; β-schedule mixes π_i and π_E rollouts)
```

The iterative label-the-policy's-own-states loop converts the compounding-error bound from `O(T² ε)` to `O(T ε)` (Ross et al., Theorem 4.2). **Linear in the horizon, not quadratic** — the single most important theoretical result in IL.

### The engineering problem: querying the expert at deployment time

DAgger's proof requires `π_E(o_t)` — the expert's action on a state the policy visited. On a video-game setting (the paper's Super Mario / Super Tux Kart demos), this is cheap: the expert program is available at inference. On a real robot, this is **expensive and sometimes dangerous**:

- The human teleoperator must sit at the console while the policy drives; the policy drives to an awkward state; the operator takes over and labels the correct action. Latency and attention are the bottlenecks.
- **Mixed-initiative** patterns need the human to decide *when* to intervene.
- Some states the policy gets to are unsafe to ask the operator to recover from — e.g. the policy is about to drive the gripper into the table.

The DAgger variants below address each of these.

### HG-DAgger — human-gated

Kelly et al., ICRA 2019. The human teleoperator watches the policy roll out. When the policy's behaviour looks wrong, the human takes over, finishes the sub-task, and the labels from the takeover window are added to `D`. The policy is retrained periodically.

- **Pros.** Maps to the natural teleop workflow — operator intervenes only when they see a problem.
- **Cons.** Needs an operator in the loop for the entire DAgger window. Only the states the human corrects enter the dataset, so systematic failures the operator is not watching for are missed.
- **When to use.** Early iterations of a new deployment; when the operator is on-site anyway for safety.

### SafeDAgger — safety-filtered

Jonathan Zhang, Kris Cho, AAAI 2017. A learned safety classifier decides, per state, whether the policy is likely to deviate significantly from the expert. If deviation is likely, the expert is queried; otherwise the policy acts. Reduces operator load by querying only on likely-risk states.

- **Pros.** Order-of-magnitude reduction in operator queries.
- **Cons.** The safety classifier can fail silently — states the classifier thinks are safe but are actually drifting are the policy's new blind spot. Treat the classifier as a *budget* for the operator's attention, not as a correctness guarantee.
- **When to use.** Mid-to-late iterations where operator time is the bottleneck.

### EnsembleDAgger — uncertainty-gated

Menda et al., IROS 2019. Train `N` BC policies (different seeds, data subsets); use the ensemble's action-disagreement as a proxy for epistemic uncertainty. Query the expert on high-disagreement states.

- **Pros.** No separate classifier; the uncertainty signal is derived from the policy itself. Plays cleanly with modern deep ensembles.
- **Cons.** `N`× training cost; for diffusion / transformer heads this is non-trivial. The disagreement metric does not catch *aleatoric* uncertainty (multi-modal expert).
- **When to use.** Research-grade; when the team has the compute to train the ensemble.

### Choosing a DAgger variant

| Constraint | Variant |
|---|---|
| Operator always in the loop for safety reasons | **HG-DAgger** |
| Operator attention is the budget bottleneck | **SafeDAgger** |
| Spare compute, no reliable safety classifier | **EnsembleDAgger** |
| Operator unavailable at deployment | DAgger is off the table — use **hybrid BC + residual RL** (chapter 09) instead |

## When BC / DAgger is the final answer, and when it is a baseline

BC is the **final answer** for:

- **Short-horizon, state-only tasks** with a large demo set. Example: a gripper-reach-to-pose where the entire task is < 30 steps.
- **Policy-head baselines** every other recipe is compared against. Chapters 03 / 04 report "ACT beats BC by X pp" and "Diffusion Policy beats BC by Y pp" against the baseline this chapter trains.

BC is a **baseline, not the final answer** for:

- **Visuomotor tasks** where a diffusion or transformer head is needed. Chapter 04.
- **Bimanual coordination tasks** where action chunking matters. Chapter 03.
- **Long-horizon tasks** where the compounding bound dominates. Chapters 03 / 05 / 09.
- **Tasks with multi-modal expert demos.** Chapter 04.
- **Contact-rich tasks** where residual RL closes the final gap. Chapter 09.

DAgger is the **final answer** when the expert is queryable and the task is otherwise BC-shaped. It is **not** the right answer for the majority of modern manipulation deployments — operator-in-the-loop training is expensive, and the recipes in chapters 03 / 04 offer better returns on demo budget for most cases. DAgger returns to relevance when you have a **cheap** simulated expert (e.g. a motion planner that works but is slow at deployment) and want to distil it into a learned policy that can run faster — that is the "distil the planner" pattern used in several published results.

## Common bugs the engineer debugs quarterly

- **"BC policy diverges after a few steps on-robot."** Covariate shift. If the task is short, try action chunking (chapter 03) first; if the task is long and the expert is queryable, DAgger.
- **"BC training loss is low but eval is random-policy level."** Action-space normalisation disagrees between train and eval. The `dataset.stats` used at train time must be the exact stats loaded at eval; the LeRobot framework handles this if you use its `Normalize` module, but hand-rolled normalisation silently diverges.
- **"BC policy ignores the camera observation."** The vision encoder is too heavy for the dataset size, and the state-only pathway has a shorter gradient. Freeze the vision encoder (chapter 08), shrink the state-only head, or add a camera-dropout augmentation during training.
- **"DAgger iterations stop improving after round 2."** The expert's labels disagree across rounds (operator fatigue; new operator rotated in; the "correct" action depends on hidden context). Fix: enforce a single-operator tag per DAgger round and compute inter-operator agreement across rounds (chapter 06).
- **"L2 BC head outputs the mean of two valid modes and misses both."** The classic multi-modal failure. Swap to L1 (small improvement), then to a CVAE (ACT, chapter 03) or diffusion head (chapter 04) for a real fix.
- **"Policy works in sim but not on robot despite identical observation spec."** Observation latency. Instrument the real-robot observation timestamp vs the action-apply timestamp; if they disagree with the sim's `(o, a)` pairing, pad the training data with a learnable action delay or re-record demos on the production hardware (chapter 06's rig standard).

## Summary

- **Behavioral cloning** is supervised regression from `(o, a)` pairs; the baseline every IL engineer still runs first. Its single failure mode is **covariate shift**, with a compounding-error bound `O(T² ε)` quadratic in the horizon.
- **DAgger** replaces the expert's visitation distribution with the policy's; the bound becomes linear. Needs expert-in-the-loop labelling, which is expensive on real robots.
- **HG-DAgger, SafeDAgger, EnsembleDAgger** address the operator-attention constraint — human-gated, safety-classifier-gated, ensemble-uncertainty-gated.
- BC's four failure modes — **covariate shift, multi-modal action distributions, operator disagreement, observation-latency blind spots** — are what chapters 03–09 are each engineered around. Chapter 03 picks up action-chunking and ACT, which addresses covariate shift *without* needing an on-policy expert.
- Build the BC baseline in the **LeRobot** framework with a pinned dataset `revision`, L1 loss, and dataset-driven normalisation — three details that keep baselines reproducible.

Chapter 03 opens the **Action Chunking Transformer + ALOHA** recipe — the first production IL recipe this module ships.
