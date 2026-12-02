# Action Chunking Transformer and the ALOHA Bimanual Recipe

## Motivation

The 2023 RSS paper **"Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware"** (Zhao, Kumar, Levine, Finn) shipped two things together: a $20k open-source bimanual teleop rig called **ALOHA**, and a policy class called the **Action Chunking Transformer (ACT)** that solved the compounding-error problem BC had on that rig. Within a year ACT + ALOHA was the recipe behind every bimanual IL deployment this track's graduates would touch — the paper is reproducible at a graduate-student budget, the hardware BOM is public, and the policy class is the right default for the overwhelming majority of fixed-base two-arm tasks.

This chapter writes the recipe. It assumes the reader has internalised the covariate-shift argument from chapter 02 — the whole point of **action chunking** is to collapse the horizon the compounding-error bound is quadratic in.

## Learning objectives

- Explain **action chunking** as a *horizon-shortening* technique and derive why predicting a `k`-step action chunk replaces the `O(T² ε)` bound with `O((T/k)² ε)` — the single engineering reason ACT works on bimanual teleop where BC does not.
- State the **ACT architecture** — a CVAE-encoded style latent, a transformer encoder over multi-view observations, a transformer decoder emitting the action chunk.
- State the **ALOHA hardware recipe** — leader–follower teleop, 4-camera observation stack, 14-DoF action space, ~50 Hz control, the BOM and the variants (ALOHA 2, Mobile ALOHA, ALOHA Unleashed; the latter two are chapter 05).
- Reproduce the **training recipe** on the LeRobot framework — dataset shape, hyper-parameters, temporal-ensemble inference, evaluation loop.
- Diagnose the **four ACT failure modes** — temporal-ensemble mismatch, CVAE posterior collapse, chunk length mis-sizing, operator-stuttering in the demo set.

## Reading pointers

- Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (**ACT + ALOHA**). RSS 2023. [arXiv:2304.13705](https://arxiv.org/abs/2304.13705).
- Tony Z. Zhao et al. [ALOHA codebase](https://github.com/tonyzhaozh/aloha) (hardware + firmware) and the [ACT codebase](https://github.com/tonyzhaozh/act) (policy).
- Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA*. CoRL 2024. [arXiv:2401.02117](https://arxiv.org/abs/2401.02117). (Chapter 05.)
- Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, et al. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity*. CoRL 2024. [arXiv:2410.13126](https://arxiv.org/abs/2410.13126). (Chapter 05.)
- Trossen Robotics. *ALOHA 2 Hardware* — the production-grade variant of the original ALOHA; BOM and commercial build.
- Diederik P. Kingma, Max Welling. *Auto-Encoding Variational Bayes*. ICLR 2014. [arXiv:1312.6114](https://arxiv.org/abs/1312.6114). The CVAE head's ancestor.
- HuggingFace. [`lerobot` ACT implementation](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/act). The reference implementation this module adopts.

## Action chunking — why it is the whole idea

A single-step BC policy predicts `a_t | o_t`. At every step, a small error moves the policy to a slightly off-distribution state; the next step's error compounds; the horizon-`T` error grows as `O(T² ε)` (chapter 02). An **action-chunking** policy instead predicts a `k`-step chunk:

```
(a_t, a_{t+1}, …, a_{t+k−1}) | o_t
```

and executes the entire chunk before re-planning. The effective policy horizon — the number of times covariate shift can bite — is `T / k`. The compounding-error bound becomes:

```
cost ≤ O( (T / k)² ε )
```

This is a *quadratic* reduction in compounding error, bought at the cost of `k`-steps of **open-loop** execution between re-plans. The engineering trade is between (1) open-loop robustness (big `k` means less reactivity to observation changes) and (2) compounding-error reduction (big `k` means fewer re-plans per episode).

For bimanual teleop at ~50 Hz, `k = 100` (two seconds of open-loop action, re-planned every 100 steps) was the ACT paper's default. For higher-frequency tasks a smaller `k` plus temporal-ensembling (below) is the production pattern.

### Temporal ensembling — the pattern that makes chunked execution work

Open-loop chunk execution is fragile at the chunk boundary — the first few actions of the new chunk can disagree with the last few of the previous one. ACT's **temporal ensembling** fixes this: at every timestep, emit a *new* chunk from the current observation, but execute the action that is the exponentially-weighted average of *all chunks that cover this timestep*:

```
a_t_executed = Σ_{i : t − k < i ≤ t}  w_i · chunk_i[t − i]
```

with `w_i ∝ exp(−m · (t − i))` for some decay `m`. The ensemble smooths out chunk-boundary jitter, and (importantly) lets the policy *replan at every step* under the hood while still enjoying the horizon-shortening benefit of the `k`-step chunk.

The practical knobs:

- **`chunk_size` = `k`.** ACT paper default `100`; LeRobot defaults `100` on ALOHA, `10` on PushT.
- **Temporal ensemble `m`.** ACT paper default `0.01` (soft averaging) — larger `m` = more weight on recent chunks.
- **Query every step vs every few steps.** Temporal ensembling needs per-step queries; the engineering cost is `k×` more forward passes.

## The ACT architecture

ACT is a **conditional variational autoencoder (CVAE)** on the action chunk. The structure (Zhao et al. 2023, figures 3–4):

```
             +-------------------+
   demo      | CVAE encoder      |------> z (style latent, trained-time only)
   action    | (transformer      |
   chunk --> | over (a_1..a_k)   |
             +-------------------+

             +-------------------+
   obs ----> | Transformer       |
   (multi-   | encoder           |
    cam +    | (DETR-style:      |
    state) ->| cam tokens +      |------> context
             | state tokens +    |
             | z token)          |
             +-------------------+

             +-------------------+
   query  -->| Transformer       |------> (â_1, â_2, …, â_k)  (predicted action chunk)
   tokens    | decoder           |
   (k of     | (DETR-style,      |
    them)    | cross-attention)  |
             +-------------------+
```

Three pieces:

1. **CVAE encoder.** A transformer over the training-time action chunk `(a_1, …, a_k)` plus a `[CLS]` token; outputs the parameters of a Gaussian posterior `q(z | chunk)`. **Trained-time only.** At inference `z` is set to the prior mean (zero).
2. **Observation transformer encoder.** A DETR-style stack that tokenises each camera's CNN feature map (one ResNet-18 per camera), concatenates the 14-DoF state, and the sampled `z`; the encoder's output is the context for the decoder.
3. **Action-chunk transformer decoder.** Learnable query tokens (one per step of the chunk); cross-attends to the context; produces `(â_1, …, â_k)` per step. **L1 loss** against the ground-truth chunk, plus the standard CVAE KL-regulariser on `q(z | chunk) || p(z)`.

### Why a CVAE head

A deterministic transformer head would mean-average multi-modal expert chunks — the same failure mode as BC's Gaussian head. The CVAE's `z` latent captures the **"style"** of a given demo chunk: for a task with two valid modes (grasp from left vs grasp from right), the two modes end up on opposite sides of the latent space; at inference the prior mean `z = 0` picks *a* consistent mode rather than averaging them. The paper's ablation shows a 10–20 pp drop in success rate without the CVAE latent on multi-modal tasks.

Chapter 04 (Diffusion Policy) is the newer answer to the same problem; the CVAE's main practical advantage is simpler inference (one forward pass, no denoising) and the paper's result that it is enough for ALOHA-shape bimanual teleop.

### Why multi-camera

ALOHA has four cameras: two overhead (left + right workspace), one wrist on each gripper. The transformer encoder takes all four as tokens. The paper's ablation: dropping the wrist cameras drops success by 20–50 pp depending on task — *wrist cameras are not optional for bimanual manipulation*. This is the single most load-bearing hardware recommendation in the paper.

## The ALOHA hardware recipe

**ALOHA — A Low-cost Open-source HArdware System for Bimanual Teleoperation.**

### The rig

- **4× WidowX 6-DoF arms** — two **leader** arms held by the human, two **follower** arms the robot drives.
- **4× RGB cameras** — two overhead (workspace left + right), two wrist (one per follower arm).
- **14-DoF action space** — 6 joints × 2 arms + 1 gripper command × 2 arms = 14.
- **Control rate** — ~50 Hz. Observations latched at the same rate.
- **Teleop mapping** — **joint-space, position-mode**: the leader's current joint angles are the follower's target joint angles. This is the key design choice: *no* end-effector-space mapping, *no* dynamics, *no* bilateral force feedback. The follower-tracks-leader controller is a stiff PD; the demonstration is literally "what joint angles did the human place the leader at over time."
- **Grippers** — simple parallel-jaw, driven by a single 1-DoF trigger on each leader.

The whole BOM in the 2023 paper was under $20k (hobbyist-grade); the 2024 ALOHA 2 variant from Trossen Robotics lists a commercial-grade build in the $30–50k range.

### Variants (recipe extensions, chapter 05)

- **Mobile ALOHA** — ALOHA 2 mounted on a mobile base with whole-body teleop. Adds 2-DoF base velocity to the action space (16-DoF total).
- **ALOHA Unleashed** — a 2024 Google DeepMind scaled-IL recipe (~26 k demos per task) that extends ACT with (a) a diffusion head replacing the CVAE on some tasks and (b) a much bigger demo budget. Chapter 05.

### Why joint-space, position-mode teleop

The design is counter-intuitive — most published teleop uses end-effector space. Joint-space wins for IL because the demonstrations become **stationary** in the policy's action space: the policy predicts joint angles, the controller runs at 50 Hz, the dynamics are the follower-side PD's responsibility. No inverse kinematics, no hand-engineered end-effector mapping, no coordinate-frame drift. This is the single biggest "why ALOHA works" design choice — it makes the IL problem a pure sequence-to-sequence problem on a fixed action space.

The trade-off: the human operator is controlling arms by moving physical copies of the same arms. Coordinated bimanual tasks work (the human has two hands); end-effector-level force-feedback does not transfer. That is the gap UMI fills in chapter 06.

## The training recipe

Reference implementation: LeRobot's `src/lerobot/policies/act/`. The recipe below matches the published RSS 2023 values with the minor adjustments LeRobot ships.

### Dataset

- **Shape.** `{obs.images.<cam>, obs.state, action}` per step, chunked into episodes.
- **Cameras.** 4 streams at 480×640 (resized to 480×640 → CNN input).
- **State.** 14-DoF joint vector.
- **Action.** 14-DoF joint target.
- **Count.** 50–200 demonstrations per task on the paper's six tasks; a Datasheet-for-Datasets slice (chapter 07) travels with each dataset.

### Model hyperparameters

| Hyper | Paper value | Notes |
|---|---|---|
| Vision backbone | ResNet-18, per-camera, ImageNet-init | Fine-tuned end-to-end |
| Hidden dim | 512 | |
| Encoder layers | 4 | DETR-style |
| Decoder layers | 7 | DETR-style |
| Heads | 8 | |
| Chunk size `k` | 100 | 2 seconds at 50 Hz |
| CVAE `z` dim | 32 | |
| KL weight | 10 | Trade-off for posterior collapse (below) |
| Optimiser | AdamW, lr `1e-5`, weight-decay `1e-4` | |
| Batch | 8 | Multi-GPU scaling is linear |
| Steps | ~100k | 10–20 hours on one A100 per task |

### Loss

```
L = L1(a_hat_chunk, a_chunk) + β · KL(q(z | chunk) || N(0, I))
```

with `β = 10` by default. Lowering `β` to 1 leads to **posterior collapse** on low-diversity datasets (the KL drops to zero, the CVAE learns to ignore `z`, the policy's multi-modal failure mode returns). The paper's ablation is the reference.

### Inference

- Query the policy at every control step (50 Hz).
- Emit a `k`-step chunk from the current observation with `z = 0`.
- Apply **temporal ensembling** (above) across all overlapping chunks at the current timestep.

### Evaluation

- Report success rate on held-out initial conditions. The paper's six tasks are the standard first-run comparison.
- Log a video per failure to the training tracker (chapter 07 formalises the convention).
- Compare against the BC baseline from chapter 02; ACT should beat BC by double-digit pp on all bimanual tasks.

## Common bugs the engineer debugs quarterly

- **"Policy is jittery at chunk boundaries."** Temporal ensembling is off, or the ensemble decay `m` is wrong. Enable ensembling; sweep `m ∈ {0.005, 0.01, 0.1}`.
- **"CVAE posterior collapse — KL loss near zero, policy is unimodal."** `β` too low. Raise to 10–50 and retrain; if the task is genuinely unimodal, `β` doesn't matter and you can remove the CVAE head entirely.
- **"Policy succeeds on train tasks, fails on new initial poses."** Chunk size too long — the policy committed to a plan from a stale observation. Shrink `k` to 20–40 for tasks with high observation-conditioned variability.
- **"Policy ignores one of the wrist cameras."** Per-camera ResNet gradients are imbalanced; the policy routes around the harder-to-predict stream. Add camera-dropout augmentation (randomly zero one of the four cameras per batch with `p = 0.1`) and the policy relearns to use the wrist cams.
- **"Demos were recorded on ALOHA v1, deployed on ALOHA 2 — policy is off."** Slight gearbox-ratio changes between leader-follower pairs shift the joint-space mapping. Re-record a small (~20) calibration set on the new hardware and fine-tune; the Datasheet (chapter 07) should flag the hardware variant.
- **"Training loss goes to zero but eval is poor."** Overfit. Shrink batch to 8, add dropout (`0.1`), or widen the dataset's initial-condition sampling.
- **"Operator stutter in the demo set — brief pauses the policy learns to reproduce."** Filter demonstrations in the adjudication loop (chapter 06) for action-norm minima; or lower-bound the chunk size so the policy cannot perfectly reproduce a sub-chunk pause.

## Where ACT stops being the right answer

ACT is the bimanual default *at the ALOHA form factor and demo budget*. Chapters 04 and 05 draw the boundaries:

- **Strongly multi-modal action distributions** — Diffusion Policy (chapter 04) tends to beat ACT when the same observation admits two very different valid futures, because the diffusion head models the full action distribution rather than compressing it to a CVAE latent.
- **Mobile manipulation** — Mobile ALOHA extends ACT with whole-body teleop; chapter 05.
- **Very large demo budgets (10k+ per task)** — ALOHA Unleashed is the scaled-IL extension that trades the CVAE head for a diffusion head and leans on the data budget; chapter 05.
- **Single-arm dexterous visuomotor** — Diffusion Policy is the direct comparison; ACT is competitive but the diffusion head is usually a modest improvement.
- **Contact-rich tasks** — a hybrid BC + residual-RL stack on top of an ACT base is the production pattern; chapter 09.

## Summary

- **Action chunking** collapses the IL horizon by predicting a `k`-step action plan per policy call; the compounding-error bound improves from `O(T² ε)` to `O((T/k)² ε)`. **Temporal ensembling** smooths chunk-boundary jitter while retaining the reduction.
- **ACT** is a **CVAE** on the action chunk, with a DETR-style transformer encoder over four camera streams and the 14-DoF state, and a transformer decoder emitting the chunk. The CVAE latent `z` captures multi-modal demonstration "style" — simpler at inference than the diffusion head of chapter 04 but less expressive.
- **ALOHA** is a $20k open-source 4-arm leader-follower teleop rig; **joint-space, position-mode** teleop at ~50 Hz is the design choice that makes the IL problem stationary. Wrist cameras are not optional. ALOHA 2 is the commercial variant from Trossen; Mobile ALOHA and ALOHA Unleashed are chapter 05.
- Reference recipe: LeRobot's `act` implementation, chunk `k = 100`, KL weight `β = 10`, ~100k training steps per task on one A100.
- **ACT stops being the right answer** on strongly multi-modal tasks (→ Diffusion Policy, chapter 04), mobile manipulation (→ Mobile ALOHA, chapter 05), very-high-demo-budget regimes (→ ALOHA Unleashed, chapter 05), and contact-rich tasks (→ hybrid BC + residual RL, chapter 09).

Chapter 04 opens **Diffusion Policy** — the current staff-level default for single-arm dexterous visuomotor tasks, and the head many ALOHA-family scaled-IL variants adopt.
