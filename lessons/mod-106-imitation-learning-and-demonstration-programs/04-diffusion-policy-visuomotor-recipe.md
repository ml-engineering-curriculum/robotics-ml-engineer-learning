# Diffusion Policy — the Visuomotor Diffusion-Head Recipe

## Motivation

Before diffusion-based image generators landed, **multi-modal expert actions** were the quiet killer of every visuomotor IL deployment. A Gaussian / L2 head averages the two valid grasp approaches and mis-grasps; an L1 / CVAE head (chapter 03) handles mild multimodality but struggles when the branching happens at almost every state. **Diffusion Policy** (Chi, Feng, Du, Xu, Cousineau, Burchfiel, Song — RSS 2023 / IJRR 2024) adapted the denoising-diffusion head from image generation to the action-chunk output of a visuomotor policy, and became the state of the art on single-arm dexterous visuomotor tasks across LIBERO, Push-T, RoboMimic, and real-world hardware.

In 2026 the visuomotor diffusion head is the **staff-level default** for single-arm dexterous visuomotor tasks, and is the head many of the newer scaled-IL recipes (ALOHA Unleashed, Octo, π0) adopt on top of their own backbone. This chapter writes the recipe.

## Learning objectives

- Derive the **denoising-diffusion action head** — forward noising, reverse denoising, score-matching objective — in the specific form that produces multi-step action chunks from a visuomotor observation.
- State the **two Diffusion Policy variants** — **CNN-based** (U-Net 1-D over the action chunk; the default) and **transformer-based** (self-attention over the chunk, cross-attention to observation tokens).
- Author a **receding-horizon control** loop: predict an action chunk with `T_p = 16`, execute the next `T_a = 8`, re-plan from a fresh observation.
- Compare **DDPM, DDIM, and consistency-model** denoising schedules and pick the inference schedule that fits the control-rate budget (e.g. 10-step DDIM for 10 Hz control; 1-step consistency distillation for 30 Hz+).
- Reproduce the recipe on LeRobot's reference implementation.
- Diagnose the **four Diffusion Policy failure modes** — mode-coverage collapse under under-training, inference latency over the control budget, EMA mis-sync between train and eval, action-chunk horizon mis-sizing.

## Reading pointers

- Cheng Chi, Siyuan Feng, Yilun Du, Zhenjia Xu, Eric Cousineau, Benjamin Burchfiel, Shuran Song. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*. RSS 2023 / IJRR 2024. [arXiv:2303.04137](https://arxiv.org/abs/2303.04137). The reference paper.
- Diffusion-Policy [codebase](https://diffusion-policy.cs.columbia.edu/) and [GitHub](https://github.com/real-stanford/diffusion_policy).
- HuggingFace. [LeRobot `diffusion` policy](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/diffusion). The LeRobot implementation this module uses.
- Jonathan Ho, Ajay Jain, Pieter Abbeel. *Denoising Diffusion Probabilistic Models (DDPM)*. NeurIPS 2020. [arXiv:2006.11239](https://arxiv.org/abs/2006.11239). The scheduler.
- Jiaming Song, Chenlin Meng, Stefano Ermon. *Denoising Diffusion Implicit Models (DDIM)*. ICLR 2021. [arXiv:2010.02502](https://arxiv.org/abs/2010.02502). The fewer-step deterministic sampler.
- Yang Song, Prafulla Dhariwal, Mark Chen, Ilya Sutskever. *Consistency Models*. ICML 2023. [arXiv:2303.01469](https://arxiv.org/abs/2303.01469). The 1-step distillation reference.
- Robotics Transformer 2 (**RT-2**), Octo, π0, GR00T — downstream VLAs (mod-108) that put a diffusion head on a vision-language backbone.

## The denoising-diffusion action head, written as math

Represent an action chunk of length `T_p` as `A = (a_t, a_{t+1}, …, a_{t+T_p−1})`. The policy learns the conditional distribution `p(A | O)` where `O` is the observation stack (image history + state history over `T_o` steps).

### Forward noising

Define a variance schedule `β_1, …, β_K` and the cumulative `ᾱ_k = ∏_i (1 − β_i)`. Construct a noised chunk at diffusion step `k`:

```
A_k = √ᾱ_k · A + √(1 − ᾱ_k) · ε,    ε ~ N(0, I)
```

### Reverse denoising

Train a network `ε_θ(A_k, k, O)` to predict the noise `ε`. The DDPM loss (Ho, Jain, Abbeel 2020):

```
L(θ) = E_{k, ε, (A, O)} [ || ε − ε_θ(A_k, k, O) ||² ]
```

Diffusion Policy uses this plain DDPM form; the engineering interest is in what `ε_θ`, `K`, and the sampler are.

### Inference

Sample `A_K ~ N(0, I)`; iterate the reverse process to recover `A_0`, which is the policy's predicted action chunk. With DDPM, `K` is 100 — too slow for most control rates. With DDIM (deterministic, few-step), `K` can be 10–50. With a consistency-distilled student, `K = 1`. Choice drives the control-rate budget below.

### Why diffusion vs CVAE / L1

A diffusion head *models the distribution of action chunks* rather than compressing it. If the expert's data contains two modes from the same observation, both end up as modes of `p(A | O)`; sampling picks one. A CVAE (chapter 03) handles this at a single latent-vector granularity; a diffusion head handles it at the chunk level. The IJRR 2024 paper's Push-T figure (training trajectories with two valid "push from either side" modes, tested against ACT and BC) is the canonical visualisation.

## Architecture variants

### CNN-based Diffusion Policy (the default)

- **`ε_θ` is a 1-D U-Net over the action-chunk axis.** Each layer has temporal convolutions (kernel 5), GroupNorm, Mish, and a FiLM-conditioned bias from the observation / diffusion-step embedding.
- **Observation conditioning.** Each camera is encoded by a ResNet-18 (ImageNet-init, fine-tuned); features are flattened and concatenated with the state history. The resulting observation vector is injected per layer via **FiLM** (feature-wise affine modulation).
- **Diffusion-step conditioning.** A sinusoidal timestep embedding passed through a small MLP; also injected via FiLM.

The paper's default; the LeRobot reference uses it. Strengths: easy to train, stable, scales to long chunks (`T_p = 16`+).

### Transformer-based Diffusion Policy

- **`ε_θ` is a transformer** with self-attention across the chunk axis and cross-attention to observation tokens.
- **Observation tokens.** Each camera's CNN features are split into tokens; the state is a token; the diffusion-step embedding is a token. All cross-attended to by the chunk-side queries.
- **When to pick it.** Longer chunks (`T_p > 32`); high-dimensional observations (multi-cam + proprioception + language); paired with VLA backbones (mod-108).

The IJRR 2024 paper's result: transformer-based is competitive with CNN-based on most tasks and is slightly better on language-conditioned ones. For a pure visuomotor single-arm deployment, CNN-based is the default; transformer-based becomes the right choice when the head will be fine-tuned under a VLA backbone (mod-108).

## Receding-horizon control

The inference loop is **not** "predict `T_p` actions, execute all of them." It is:

```
loop:
    O_t      ← pop current observation stack  (T_o steps)
    A_hat    ← sample chunk from π(A | O_t)   (T_p steps)
    execute   A_hat[0 : T_a]                   (T_a < T_p)
    advance   time by T_a steps
```

Three horizons:

- **`T_o`** — observation history. Paper default: 2 steps. The network consumes `T_o × n_cam` feature maps plus `T_o × state_dim` scalars.
- **`T_p`** — predicted action chunk. Paper default: 16 steps.
- **`T_a`** — executed slice of the chunk. Paper default: 8 steps.

Executing fewer actions (`T_a = 8` out of `T_p = 16`) is the **receding-horizon** pattern. The last `T_p − T_a` actions of the chunk are never executed; they exist to give the network temporal context across the chunk. Moving to `T_a = T_p` (execute all predicted actions) *does* work but is more jittery at the chunk boundary — the horizon trade is the same one ACT's temporal-ensembling addresses by a different mechanism.

### Picking `T_p` and `T_a`

| Control rate | `T_p` default | `T_a` default |
|---|---|---|
| 5–10 Hz | 16 | 8 |
| 10–20 Hz | 16 | 8 |
| 20–50 Hz | 16 | 4 |
| 50–100 Hz | 8–16 | 2–4 |

The guiding rule is **`T_a × control period ≈ 0.4–0.8 s`** — one open-loop "beat" of a human demonstration. Shorter `T_a` means more re-plans per second (more compute), bigger `T_a` means more open-loop execution (more jitter on perturbations).

## The denoising scheduler and the inference budget

The denoising-step count `K` is the dominant cost of Diffusion Policy inference.

### DDPM — 100 steps, the training-time schedule

Stable, high quality, too slow for real-time. Only used at training.

### DDIM — 10–50 steps, deterministic, the production inference default

Jiaming Song, Meng, Ermon (ICLR 2021). A deterministic sampler that admits far fewer denoising steps at nearly the same quality.

| DDIM steps | Approx. relative quality | 10 Hz control viable? |
|---|---|---|
| 50 | ~DDPM-100 | On a 4090; borderline on a Jetson |
| 20 | 95–98 % of DDPM-100 | Yes |
| 10 | 85–95 % of DDPM-100 | Yes |
| 5 | 70–85 % | Only for easy tasks |

A production rule: **start at DDIM-20**, drop to DDIM-10 when the control budget demands it, and only go lower with a consistency-distilled student.

### Consistency models — 1-step, the fast-inference default

Yang Song et al. (ICML 2023). Distil the denoising process into a student that can produce a sample in 1 (or 2) steps. On a 50 Hz control loop with a 400 M-parameter head, this is usually the only way to fit inference in budget. The engineering cost is **distillation infra** — you need the teacher (full DDIM) and the student training loop.

### A latency budget worksheet

For a 10 Hz control loop on a Jetson Orin:

- CNN encoders (4 cameras): ~5 ms
- Policy U-Net forward pass (one step): ~3 ms
- DDIM-10 total: 10 × 3 ms = 30 ms
- Observation copy + action post-processing: ~5 ms
- **Total: ~40 ms** of a 100 ms budget → fits.

For a 30 Hz loop:
- Same encoders: ~5 ms
- DDIM-10: 30 ms → **blows the 33 ms budget**.
- Fix: DDIM-5 (15 ms, acceptable on easy tasks) or distil to a 1-step consistency student (3 ms).

## The training recipe

Reference: LeRobot `diffusion` policy, Chi et al. paper hyperparameters.

### Dataset

- **Shape.** `{obs.images.<cam>, obs.state, action}` per step; chunks of `T_p` sampled at random offsets within each episode.
- **Normalisation.** Observations: per-channel mean-std; state: mean-std; action: min-max to `[-1, 1]`.
- **Augmentation.** Random crops on each camera (+5 % pixel jitter); colour jitter. Disabled on the state and action streams.

### Hyperparameters

| Hyper | Default | Notes |
|---|---|---|
| Vision backbone | ResNet-18 per cam, ImageNet-init | Fine-tuned end-to-end |
| Chunk `T_p` | 16 | Observation `T_o = 2`, execute `T_a = 8` |
| Diffusion steps `K` (train) | 100 (DDPM) | |
| Noise schedule | squared-cosine | More graceful than linear on action data |
| ε-prediction vs sample-prediction | **ε-prediction** | DDPM default; standard across the field |
| Optimiser | AdamW, lr `1e-4`, wd `1e-6` | |
| EMA | required | decay `0.9999` |
| Batch | 64 | Scales linearly across GPUs |
| Steps | 200k–1M | 1–3 days on one A100 per task |

### EMA is load-bearing

The exponential-moving-average of weights is the model used at inference. Training-step weights at eval produce 10–30 pp worse success rates in the paper's ablation. LeRobot handles the EMA tracker correctly; hand-rolled training loops frequently miss it.

### Loss

```
L = E_{k, ε, (A, O)} [ || ε − ε_θ(√ᾱ_k A + √(1 − ᾱ_k) ε, k, O) ||² ]
```

Single term; no auxiliary losses on observations.

## A production inference stub

```python
from lerobot.policies.diffusion.modeling_diffusion import DiffusionPolicy
from lerobot.policies.diffusion.configuration_diffusion import DiffusionConfig

cfg = DiffusionConfig.from_pretrained("lerobot/diffusion_pusht")
policy = DiffusionPolicy.from_pretrained("lerobot/diffusion_pusht").eval().cuda()
policy.set_num_inference_steps(10)         # DDIM-10

obs_buf = deque(maxlen=cfg.n_obs_steps)     # T_o = 2
act_buf = []

while deploying:
    obs = robot.observation()
    obs_buf.append(obs)
    if len(act_buf) == 0:                   # need a new chunk
        with torch.inference_mode():
            A_hat = policy.select_action({"observation.state":  stack(obs_buf.state),
                                          "observation.images": stack(obs_buf.images)})
        act_buf.extend(A_hat[:cfg.n_action_steps])   # T_a = 8
    robot.apply(act_buf.pop(0))
```

Two things to confirm in review: (a) `policy.set_num_inference_steps` matches the control-rate budget; (b) the observation buffer is populated with `T_o` steps before the first inference call.

## Benchmark results (reference)

The IJRR 2024 paper's headline tables. Numbers are from the paper; use them as a sanity-check against your own runs, not as a target to hit on a different hardware.

| Task set | BC baseline | ACT | Diffusion Policy |
|---|---|---|---|
| Push-T (image) | ~55 % | ~75 % | ~90 % |
| RoboMimic Transport (image) | ~5 % | ~55 % | ~75 % |
| Franka Kitchen (abs state) | ~30 % | — | ~80 % |

The pattern: on strongly multi-modal tasks (Push-T) Diffusion Policy opens a double-digit gap; on single-mode tasks ACT and Diffusion Policy converge; on both, BC is left behind.

## Common bugs the engineer debugs quarterly

- **"Policy is good on train, random on eval."** EMA weights are not being used at eval. Promote the EMA state to the eval checkpoint.
- **"Policy jitters at the chunk boundary."** `T_a = T_p` (executing the entire chunk instead of a receding horizon). Shrink `T_a` to 4–8.
- **"Inference blows the control budget."** DDIM-step count too high. Drop to DDIM-10; if still over, distil to a 1-step consistency student.
- **"Trained for 200 k steps on 50 demos — policy is unimodal."** Mode-coverage collapse from under-training on a small dataset. Either widen the dataset (chapter 06) or add noise-schedule augmentation (`k` sampled from a wider distribution at training) — the paper's schedule-sweep ablation.
- **"Policy works on indoor lab lighting; fails under warehouse LEDs."** Visual gap. Fine-tune a frozen DINOv2 encoder (chapter 08) in place of the per-camera ResNet; the ImageNet-init ResNet overfits to lab textures on small datasets.
- **"Policy's action chunk is correct in distribution but offset by one timestep on hardware."** Observation-latency mismatch between demo rig and deployment rig. Re-record a small calibration set on the deployment hardware (chapter 06) and resume training.
- **"Diffusion head trained fine on CPU, broken on TPU / silicon."** Noise schedule constants must be stored in the same dtype as the network; mixed-precision bugs in the scheduler constants (e.g. bfloat16 `sqrt(ᾱ)`) produce silent corruption. LeRobot's implementation handles this; hand-rolled schedulers frequently do not.

## Where Diffusion Policy stops being the right answer

- **Very-short-horizon state-only tasks.** The diffusion-head overhead buys nothing. BC is fine (chapter 02).
- **Bimanual coordinated tasks on the ALOHA form factor.** ACT with temporal ensembling is simpler, faster to deploy, and competitive. Chapter 03.
- **Language-conditioned generalist policies.** The head is right; the backbone is wrong. Use a diffusion-head on a VLA backbone (mod-108), not a plain ResNet18-per-camera.
- **Contact-rich fine insertion.** Diffusion-policy base + residual-RL correction (chapter 09) is the production pattern; diffusion alone is close but not precise enough.

## Summary

- **Diffusion Policy** uses a denoising-diffusion head over the action chunk; it models the full `p(A | O)` distribution rather than compressing it, which is the single reason it beats BC / L1 / CVAE heads on multi-modal tasks.
- **CNN-based** (1-D U-Net over the chunk, FiLM-conditioned by observation) is the default; **transformer-based** is the right choice for long chunks and VLA-backbone integration (mod-108).
- **Receding-horizon control**: predict `T_p = 16` actions, execute `T_a = 8`, re-plan at every slice. `T_a × control period ≈ 0.4–0.8 s` is the production sweet spot.
- **Inference-step budget**: DDPM-100 for training only; DDIM-10 or DDIM-20 for production inference; consistency-distilled 1-step students for 30 Hz+ control. EMA is not optional.
- Reference implementation: LeRobot `diffusion` policy. Hyperparameters per task: Chi et al. IJRR 2024 appendix.
- Diffusion Policy is the 2026 staff-level default for **single-arm dexterous visuomotor tasks**; ACT holds for bimanual (chapter 03); mobile and dexterous-scaled tasks pick up ALOHA-family variants (chapter 05); hybrid with residual RL closes the contact-rich gap (chapter 09).

Chapter 05 picks up the **scaled-IL variants of the ALOHA-family recipe** — Mobile ALOHA for mobile manipulation and ALOHA Unleashed for dexterous tasks under large demo budgets.
