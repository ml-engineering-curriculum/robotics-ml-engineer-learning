# OpenVLA — The Llama-Based VLA Fine-Tune on Open X-Embodiment

## Motivation

The chapter-01 rubric picks OpenVLA as the fallback for mobile-manipulation (behind π₀.₅) and the first-choice for surgical surfaces where a specific in-house corpus is needed. More importantly for this module, OpenVLA is the **reference recipe** for fine-tuning a VLA on a subset of Open X-Embodiment that generalises to a new embodiment. Every learning objective of this module touches OpenVLA: the fine-tune is the "ship a VLA fine-tune" deliverable; the architecture is the clearest open reproduction of RT-2's recipe; the LoRA + full-fine-tune choices define the hand-off to the `fine-tuning-engineer` peer; the eval slices feed chapter 09's evaluation plan.

This chapter walks the OpenVLA architecture, the Prismatic VLM backbone that it uses, the published 7-day 64-A100 pretraining recipe, the fine-tune recipes (full, LoRA, quantised), the deployment-side action chunking and interpolation, and the common failure modes and fixes. It closes with the hand-off to the paired exercise-02 (the practical "fine-tune OpenVLA on an OXE subset" drill).

## Learning objectives

- Describe the **OpenVLA architecture** — Prismatic VLM (Llama-2-7B + SigLIP + DINOv2 concatenated vision tower) + token-as-action head — and the design decisions where it faithfully inherits from RT-2 vs where it diverges.
- Reproduce the **published fine-tune recipe** — the OXE subset selection, the data preprocessing, the training config, the eval loop — on a single-GPU or multi-GPU cluster.
- Choose between **full fine-tune, LoRA, QLoRA, and parameter-frozen fine-tune** per demo budget and compute ceiling, and defend the choice.
- Deploy the fine-tuned model on a real-robot stack with the correct **action-decoding, action-interpolation, and camera-stream** plumbing.
- Diagnose the **eight OpenVLA-specific failure modes** — action jitter, instruction brittleness, zero-shot OOD collapse, LoRA merge failures, quantisation drift, chunking seams, camera-ordering mismatch, and tokeniser-vocab mismatch.
- Hand off the deep SFT / PEFT / LoRA / RLHF / DPO recipe design to the `fine-tuning-engineer` peer with the **robotics-side input contract** this chapter writes.

## Reading pointers

### Primary

- Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti, et al. *OpenVLA: An Open-Source Vision-Language-Action Model*. CoRL 2024. [arXiv:2406.09246](https://arxiv.org/abs/2406.09246). [openvla.github.io](https://openvla.github.io/). [github.com/openvla/openvla](https://github.com/openvla/openvla).

### Backbone components

- Siddharth Karamcheti, Suraj Nair, Ashwin Balakrishna, Percy Liang, Thomas Kollar, Dorsa Sadigh. *Prismatic VLMs: Investigating the Design Space of Visually-Conditioned Language Models*. ICML 2024. [arXiv:2402.07865](https://arxiv.org/abs/2402.07865). The VLM backbone OpenVLA starts from.
- Hugo Touvron et al. *Llama 2: Open Foundation and Fine-Tuned Chat Models*. 2023. [arXiv:2307.09288](https://arxiv.org/abs/2307.09288). OpenVLA's language tower.
- DINOv2 and SigLIP primary references (chapter 07 of this module and mod-106 ch 08 cover them).

### Fine-tune and deployment tooling

- Edward J. Hu, Yelong Shen, Phillip Wallis, et al. *LoRA: Low-Rank Adaptation of Large Language Models*. ICLR 2022. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685). The LoRA recipe the OpenVLA fine-tune uses.
- Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, Luke Zettlemoyer. *QLoRA: Efficient Finetuning of Quantized LLMs*. NeurIPS 2023. [arXiv:2305.14314](https://arxiv.org/abs/2305.14314). The 4-bit fine-tune variant.
- Hugging Face `peft`, `trl`, `accelerate`, `bitsandbytes`, `transformers` — the stack OpenVLA's fine-tune code depends on.

### Cross-reference to other chapters

- Open X-Embodiment paper (chapter 02 of this module) — the data substrate.
- Mod-106 ch 07 — LeRobot + HF Hub dataset versioning that the OpenVLA fine-tune's dataset release conforms to.
- Mod-106 ch 08 — the robotics visual-encoder standard the OpenVLA vision tower slots into.
- Mod-107 ch 09 — the training-job contract the OpenVLA training job runs under.

## The OpenVLA architecture at engineer depth

### Overall shape

OpenVLA takes a **Prismatic VLM** (a visually-conditioned Llama-2-7B) and fine-tunes it on robot trajectory data by **adding an action-token vocabulary to Llama's tokeniser** and training to predict action tokens as the next-token prediction task, co-training on robot data pulled from Open X-Embodiment.

```
                      +-----------------------+
     image frames --> | SigLIP ViT (patch tok)|---+
                      +-----------------------+   |
                                                  +--> MLP projector --> language-space tokens
                      +-----------------------+   |
     image frames --> | DINOv2 ViT (patch tok)|---+
                      +-----------------------+
     instruction text --> Llama tokeniser --> text tokens

            [image tokens | text tokens] --> Llama-2-7B decoder --> [action tokens]

            action tokens --> 256-bin dequantisation --> 7-dim action vector (per step)
```

### Why two vision towers (DINOv2 + SigLIP)

Prismatic established that concatenating features from a **spatially-structured self-supervised backbone (DINOv2)** and a **language-aligned backbone (SigLIP)** outperforms either alone on visually-grounded language tasks. OpenVLA inherits the choice; chapter 07 of this module makes the per-surface DINOv2-vs-SigLIP-vs-concat decision explicit.

Patch tokens from each backbone (14 × 14 × 2 = 392 tokens at 224² input) are projected to Llama's embedding dim (4096) through a small MLP and concatenated with the text tokens.

### The action vocabulary

- Each of the 7 action dimensions (6-DoF end-effector pose delta + 1-DoF gripper) is **uniformly discretised into 256 bins** (following RT-2's recipe).
- 256 × 7 = 1792 new tokens added to Llama's tokeniser.
- The tokeniser is **not retrained**; it is extended with 1792 new embeddings that are learned during the robot-data fine-tune.
- At inference, Llama autoregressively emits 7 action tokens; each is dequantised back to a continuous action value; the 7-vector is sent to the base controller.

### Single-step vs chunked

OpenVLA is **single-step by default** (one action per inference call). Chunked variants exist (`openvla-oft` with action chunking is a post-publication variant); the base recipe does not chunk. This is a design decision chapter 04's Octo and chapter 05's π₀ break from.

### Inference latency

On a single A100 at bf16: ~5–8 Hz. On consumer hardware (RTX 4090) with 4-bit quantisation: ~3–5 Hz. Both are *below* the 10 Hz that most manipulation base controllers want; action interpolation is mandatory (see the deployment section).

## The published fine-tune recipe on a subset of OXE

### Step 1 — Pick the OXE subset

OXE is heterogeneous. For a fine-tune aimed at a specific deployment surface, pick an OXE subset that matches the embodiment class, camera count, and gripper geometry. The OpenVLA paper's "Prismatic-Fine-Tuned" model mixture is a reasonable starting point; your deployment-specific subset is usually a filtered version.

Rule-of-thumb per surface:

| Surface | OXE slice |
|---|---|
| Single-arm Franka | `fractal20220817_data`, `jaco_play`, `berkeley_cable_routing`, `austin_buds_dataset_converted_externally_to_rlds`, `kuka` |
| Mobile Stretch | `stanford_hydra_dataset_converted_externally_to_rlds`, `austin_sirius_dataset_converted_externally_to_rlds`, Stretch-specific datasets published after OXE v1 |
| Bimanual | ALOHA-flavoured sub-datasets (added post-OXE-v1), `bridge` subset |
| Humanoid | Not in OXE v1 at the scale needed; GR00T (chapter 06) is the right starting point |

The post-v1 additions (Stretch, ALOHA-flavoured, and later contributions) are tracked on the OXE project page — [robotics-transformer-x.github.io](https://robotics-transformer-x.github.io/) — which the engineer should re-check before committing to a subset.

### Step 2 — Preprocess

- **Resample every trajectory to the target control frequency** (10 Hz is the OpenVLA default).
- **Rescale actions to the model's action normalisation** (per-dim 1st / 99th percentile from the subset).
- **Pick the camera convention** — OpenVLA's default is the third-person over-the-shoulder camera; many deployments have a wrist camera too. The published model uses one camera; multi-camera fine-tunes require code changes (project the second camera's tokens into the same stream).
- **Package as RLDS or LeRobot format.** OpenVLA's training script consumes RLDS (TensorFlow Dataset) natively; LeRobot ingestion is a bridge.

### Step 3 — Training config

The published fine-tune config (see `openvla/scripts/finetune.py`):

- **Batch size** 32 per GPU; **gradient accumulation** 1; **per-step tokens** ~8k.
- **Optimizer** AdamW, cosine schedule, peak LR `2e-5`, 10-step warmup.
- **Training steps** 50k–150k depending on dataset size; the paper reports convergence inside 150k.
- **Mixed precision** bf16.
- **Hardware** 8 × A100 80GB for the full fine-tune; the paper's headline result uses this shape. On smaller hardware, LoRA or QLoRA (below).
- **Checkpoint cadence** every 5k steps.
- **Eval cadence** every 10k steps on a small held-out eval set.

### Step 4 — Eval the fine-tune

- **In-distribution rollout** on the held-out portion of the fine-tune's OXE subset. Target: match or exceed the Prismatic baseline.
- **New-embodiment rollout** on an embodiment the fine-tune has partially-seen data for (e.g. fine-tune on Franka subset; eval on a different Franka deployment).
- **LIBERO-eval** — the LIBERO benchmark suite is the standard OpenVLA eval chapter 09 adopts.
- **Grounding eval** — chapter 09's instruction-vs-execution eval.

## Fine-tune variants — full, LoRA, QLoRA, frozen

The four options the rubric picks between.

### Full fine-tune

- **Updates** every parameter of OpenVLA (~7 B).
- **Memory** ~160 GB during training; requires 8 × A100 80 GB or equivalent.
- **Wall-clock** ~24 hours for 100k steps on 8 × A100.
- **Earns its slot** when the deployment corpus is large (≥ 1k demos) and the compute budget permits.

### LoRA fine-tune

- **Updates** LoRA adapters on the Llama attention projections (rank 32 is the OpenVLA paper's default); frozen vision towers and frozen Llama base.
- **Memory** ~40 GB; a single A100 40 GB or A6000 is sufficient.
- **Wall-clock** ~12 hours for 50k steps on a single A100.
- **Earns its slot** when the deployment corpus is small (100–1000 demos) and multi-GPU is not available. **Default for new deployments** in 2026.
- **Caveat** — LoRA's expressive ceiling is lower than full fine-tune; if the deployment embodiment is very OOD from the pretraining distribution (new gripper geometry, new wrist camera), LoRA plateaus earlier.

### QLoRA (4-bit base + LoRA)

- **Updates** LoRA adapters; base model quantised to 4-bit.
- **Memory** ~16 GB during training; a single RTX 4090 is sufficient.
- **Wall-clock** ~20 hours for 50k steps on an RTX 4090.
- **Earns its slot** when training compute is tight; useful for prototyping and homelab-scale work.
- **Caveat** — 4-bit base quantisation introduces action drift; always eval against the full-precision baseline before deploying.

### Frozen fine-tune (action head only)

- **Updates** only the action-token embeddings (1792 learned embeddings); everything else frozen.
- **Memory** < 16 GB.
- **Wall-clock** < 4 hours on a single GPU.
- **Earns its slot** when the deployment is an "action-decoding adapter" over an otherwise-matched pretrain embodiment.
- **Caveat** — frozen fine-tune is a weak baseline; useful as a diagnostic of how much the pretrain already covers your deployment.

### The decision table

| Demo budget | Compute | Recipe | Rationale |
|---|---|---|---|
| < 100 demos | Any | Frozen or QLoRA | Insufficient data to risk the full-model update; use pretrain as-is |
| 100–1000 demos | Single-GPU | LoRA (rank 32) | Default new-deployment recipe |
| 100–1000 demos | Multi-GPU | LoRA or full | LoRA still often wins; sanity-check against full on a slice |
| 1000+ demos, OOD embodiment | Multi-GPU | Full fine-tune | LoRA plateaus; pay the compute |
| 1000+ demos, in-distribution | Multi-GPU | LoRA (rank 64) | LoRA still works at this scale with higher rank |

## Deploying a fine-tuned OpenVLA

The deployment plumbing is where most failed launches go wrong.

### Action decoding

1. Model emits 7 action tokens per inference step.
2. Each token → bin index (0–255) → dequantised value via the per-dim bin edges from the fine-tune's normalisation.
3. The resulting 7-vector is a **delta** in the action convention your fine-tune used — typically end-effector delta pose (6D) + absolute gripper (1D). Confirm the convention in the fine-tune's dataset preprocessing; getting delta-vs-absolute wrong is the single most common deployment bug.

### Action interpolation

OpenVLA runs at 3–8 Hz; manipulation base controllers want 10–100 Hz. Fill the gap with:

- **Linear interpolation** in task space between consecutive inference outputs.
- **Low-pass filter** on the task-space command stream.
- **Trajectory generator** (e.g. Ruckig, Reflexxes) that respects jerk / acceleration limits and smooths the raw sequence into an achievable base-controller command. Ruckig is the 2026 open default.

The chapter-01 note stands: the VLA is a policy, not a controller. The base controller (mod-102 territory) handles the inner loop.

### Camera-stream plumbing

- **Camera ordering must match the fine-tune.** OpenVLA takes (image_1, [image_2, ...]) in a fixed order; swapping the primary and wrist camera at deployment produces silent mis-grounding.
- **Camera intrinsics and extrinsics should match.** Within reason; the model is robust to small changes, but a different focal length or mount angle pushes the input OOD.
- **Image preprocessing** must match the fine-tune — resize (224², bilinear), normalisation (ImageNet stats), channel order (RGB).

### Instruction plumbing

- **Instructions should match the distribution the fine-tune saw.** "pick up the red block" — short, imperative, object + attribute. Long or ambiguous instructions push the model OOD.
- **No chat-template framing.** Unlike Llama-2-chat, OpenVLA is trained on bare instructions, not chat-wrapped inputs.

## The eight OpenVLA-specific failure modes

1. **Action jitter.** Single-step inference + no interpolation → visibly jittery robot. Fix: Ruckig / low-pass filter.
2. **Instruction brittleness.** Model fails on phrasings it did not see. Fix: augment the fine-tune with paraphrases; hand off to the `nlp-engineer` peer for an instruction-augmentation pass.
3. **Zero-shot OOD collapse.** Pretrained-only model fails on your embodiment at 10 % success. Fix: fine-tune on 50–500 demos; expect the jump to 70–90 %.
4. **LoRA merge failures.** Merging LoRA adapters back into the base and then quantising later can break; keep LoRA unmerged at deployment if you plan to quantise.
5. **Quantisation drift.** 4-bit quantisation shifts action distributions; eval the quantised model against the full-precision baseline before deploying.
6. **Chunking seams.** If you post-publication add action chunking, seams between chunks produce jitter. Use a longer chunk or a half-chunk overlap.
7. **Camera-ordering mismatch.** Swapping (primary, wrist) order at deployment produces silent failures.
8. **Tokeniser-vocab mismatch.** If you serialise the fine-tuned model without the extended action-token vocab, inference silently emits garbage; the HF `tokenizer` must be saved alongside the model weights.

## The hand-off to `fine-tuning-engineer` (peer, level 30)

The peer owns the deep post-training recipe design. This module owns the robotics-side inputs. The contract:

### What this module hands off

- **The robot dataset** — LeRobot-formatted, with Datasheet (mod-106 ch 07).
- **The target OXE subset** — explicit list of OXE dataset IDs + revisions, with the rationale.
- **The robotics eval harness** — the LIBERO / SimplerEnv / in-house eval set with per-task success-rate reporting and chapter 09 grounding / hallucination / constraint-violation metrics.
- **The action-decoding spec** — the exact action convention the base controller expects.
- **The reward or preference model** (if RLHF / DPO is in scope) — co-authored with mod-107 ch 07 reward engineering.

### What the peer hands back

- **The fine-tune recipe choice** — full / LoRA / QLoRA / full-then-DPO / RLHF — with a defended rationale.
- **The hyperparameter sweep results** — the peer runs the sweep, this module consumes the recommendation.
- **The quantisation recipe** for deployment, if applicable.
- **The post-training eval report** against both the peer's generic eval harness and this module's robotics eval harness.

### What crosses the boundary

- The **W&B / MLflow run metadata** for every fine-tune, tagged with chapter-10 provenance keys.
- The **dataset revision pointer** (HF Hub tag or S3 key) that both sides reference.
- The **eval report** — this module's robotics eval is authoritative for deployment; the peer's generic eval is authoritative for the recipe-choice justification.

Chapter 10 writes the full contract. This section is the sketch.

## Common bugs the engineer debugs quarterly

- **"Our LoRA fine-tune beats the full fine-tune on LIBERO."** Not surprising — LIBERO's distribution is close to the OpenVLA pretrain; LoRA's regularisation is a feature. Confirm on your deployment eval before concluding LoRA is better everywhere.
- **"Pretrained OpenVLA on our arm is 40 % success; LoRA-fine-tuned is 45 %."** Fine-tune did not help. Either the demo budget is too small (increase it) or the fine-tune hyperparameters are mis-tuned (hand off to the peer for a sweep).
- **"Fine-tuned OpenVLA succeeds in sim; fails on real."** Classic sim-to-real; mod-105's domain randomisation + mod-105 ch 07 transfer-eval contract are the remediation.
- **"The fine-tune corrupted the pretrain."** You updated the Llama base without co-training on a slice of the pretrain data. For a short fine-tune, this is usually fine; for a long fine-tune (> 20k steps), mix in 5–10 % of the pretrain data.
- **"We can't get the OpenVLA action convention matched to our base controller."** You are deploying delta-end-effector-pose into an absolute-joint-position controller. Add the IK layer (mod-102) and convert explicitly.

## Summary

- **OpenVLA** is Prismatic VLM (Llama-2-7B + DINOv2 + SigLIP) + a 1792-token action vocabulary; the open reproduction of RT-2's recipe.
- The **published fine-tune recipe** picks a subset of OXE matched to the deployment surface, preprocesses to 10 Hz with per-dim action normalisation, and trains with AdamW at `2e-5` for 50k–150k steps.
- **Four fine-tune variants** — full, LoRA, QLoRA, frozen — pick between on demo budget × compute; **LoRA is the 2026 default** for new deployments.
- **Deployment plumbing** matters more than training — action-decoding convention, action interpolation (Ruckig / low-pass), camera ordering, instruction framing. Most launch failures are plumbing bugs.
- **Eight failure modes** every engineer learns to debug — jitter, instruction brittleness, OOD collapse, LoRA merge, quantisation drift, chunking seams, camera order, tokeniser-vocab mismatch.
- The **`fine-tuning-engineer` peer hand-off** sketches the division: this module owns the dataset / eval / action-decoding; the peer owns the recipe choice and hyperparameter sweep.

Chapter 04 walks Octo — the transformer-decoder generalist that chooses continuous action regression (and chunking) where OpenVLA chose discrete tokens.
