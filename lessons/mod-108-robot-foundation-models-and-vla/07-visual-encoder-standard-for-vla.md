# The Visual-Encoder Standard for VLA

## Motivation

Every VLA in chapters 03–06 shares the same input layer: a pretrained visual encoder that turns camera streams into tokens. OpenVLA uses DINOv2 + SigLIP concatenated. Octo uses a swappable ViT (SigLIP by default). π₀ inherits SigLIP via PaliGemma. GR00T N1 uses SigLIP-flavoured vision. RDT-1B uses SigLIP as its vision tower. Mod-106's IL program authored the robotics-specific visual-encoder *standard* (mod-106 ch 08) for IL policies — DINOv2, SigLIP, R3M, VIP, Voltron, MVP — and handed the backbone portfolio to the `computer-vision-engineer` peer. This chapter does not re-author that standard. It extends it: *which of those options wins at VLA scale*, when the downstream consumer is a pretrained VLM backbone rather than a from-scratch IL head.

Three claims shape the extension:

1. **At VLA scale, the DINOv2 / SigLIP axis dominates.** R3M / VIP / Voltron / MVP were sized and trained for small IL policies; at VLA scale they are consistently out-performed by internet-scale backbones. Mod-106's balance (robotics-specific encoders have a slot) does not carry over.
2. **The concat trick (DINOv2 + SigLIP) is the 2026 default.** OpenVLA formalised it; Prismatic validated it; the subsequent open VLAs that do not concat (Octo-default, π₀ via PaliGemma's SigLIP-only) can be improved by switching to a concat variant.
3. **Frozen vs fine-tuned is still the engineer's call.** The VLA fine-tune's two-LR pattern (low-LR backbone, high-LR action head) is the production default; it is neither "frozen" nor "fully fine-tuned" but somewhere in between.

This chapter writes the VLA-scale visual-encoder grid, defends it against the IL-scale grid from mod-106, and pins the co-authored boundary with the CV peer.

## Learning objectives

- Name the **two axes** of the VLA visual-encoder decision — **pre-training objective** (DINOv2 vs SigLIP vs concat vs robotics-specific) and **integration mode** (frozen vs two-LR vs full-fine-tune vs LoRA-adapter).
- Defend **DINOv2 + SigLIP concatenation** as the VLA-scale default, citing OpenVLA / Prismatic evidence.
- State the three regimes where **a robotics-specific encoder (R3M / VIP / Voltron / MVP) is still earn its slot** inside a VLA — small-model deployment variants, dexterous in-hand surfaces, and sim-only training.
- Pick the **integration mode** per fine-tune recipe (OpenVLA vs Octo vs π₀ vs GR00T vs RDT-1B).
- Author the **co-authored artefact with the CV peer** — the VLA extension to mod-106's standard, who owns what, how new encoders enter the grid.
- Diagnose the **five encoder-level VLA failure modes** — missing concat, SigLIP-only OOD collapse, R3M ceiling, patch-resolution mismatch, and camera-tower-vs-backbone-fine-tune imbalance.

## Reading pointers

### Primary (encoders)

- Maxime Oquab, Timothée Darcet, Théo Moutakanni, et al. *DINOv2: Learning Robust Visual Features without Supervision*. TMLR 2024. [arXiv:2304.07193](https://arxiv.org/abs/2304.07193). [github.com/facebookresearch/dinov2](https://github.com/facebookresearch/dinov2).
- Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov, Lucas Beyer. *SigLIP: Sigmoid Loss for Language Image Pre-Training*. ICCV 2023. [arXiv:2303.15343](https://arxiv.org/abs/2303.15343). [github.com/google-research/big_vision](https://github.com/google-research/big_vision).
- Michael Tschannen, André Susano Pinto, et al. *SigLIP 2: Multilingual Vision-Language Encoders with Improved Semantic Understanding, Localization, and Dense Features*. 2025. [arXiv:2502.14786](https://arxiv.org/abs/2502.14786).
- Suraj Nair, Aravind Rajeswaran, Vikash Kumar, Chelsea Finn, Abhinav Gupta. *R3M: A Universal Visual Representation for Robot Manipulation*. CoRL 2022. [arXiv:2203.12601](https://arxiv.org/abs/2203.12601).
- Yecheng Jason Ma, Shagun Sodhani, Dinesh Jayaraman, Osbert Bastani, Vikash Kumar, Amy Zhang. *VIP: Towards Universal Visual Reward and Representation via Value-Implicit Pre-Training*. ICLR 2023. [arXiv:2210.00030](https://arxiv.org/abs/2210.00030).
- Siddharth Karamcheti, Suraj Nair, Annie Chen, Thomas Kollar, Chelsea Finn, Dorsa Sadigh, Percy Liang. *Voltron: Language-Driven Representation Learning for Robotics*. RSS 2023. [arXiv:2302.12766](https://arxiv.org/abs/2302.12766).
- Tete Xiao, Ilija Radosavovic, Trevor Darrell, Jitendra Malik. *MVP: Masked Visual Pre-training for Motor Control*. 2022. [arXiv:2203.06173](https://arxiv.org/abs/2203.06173).

### Primary (VLA integrations)

- Siddharth Karamcheti, Suraj Nair, Ashwin Balakrishna, Percy Liang, Thomas Kollar, Dorsa Sadigh. *Prismatic VLMs*. ICML 2024. [arXiv:2402.07865](https://arxiv.org/abs/2402.07865). The DINOv2+SigLIP concat validation.
- Moo Jin Kim et al. *OpenVLA*. CoRL 2024. [arXiv:2406.09246](https://arxiv.org/abs/2406.09246).
- Octo, π₀, RDT-1B primary refs (chapters 04, 05, 06 of this module).
- PaliGemma primary ref (chapter 05).

### Comparative

- Simone Parisi et al. *The (Un)Surprising Effectiveness of Pre-Trained Vision Models for Control*. ICML 2022. [arXiv:2203.03580](https://arxiv.org/abs/2203.03580).
- Sudeep Dasari et al. *An Unbiased Look at Datasets for Visuo-Motor Pre-Training*. CoRL 2023. [arXiv:2310.09289](https://arxiv.org/abs/2310.09289).

### Cross-reference

- Mod-106 ch 08 — the IL-scale visual-encoder standard this chapter extends.
- `computer-vision-engineer` peer track — the backbone-portfolio authority.

## The two axes, VLA-scale

### Axis 1 — Pre-training objective

The four options for a VLA visual encoder:

1. **DINOv2** — self-supervised spatial-feature backbone trained at internet scale. Strong patch-level features; strong novel-scene generalisation. Weak on language alignment (no language signal in pretraining).
2. **SigLIP (or SigLIP 2)** — language-aligned contrastive backbone. Strong semantic alignment with language; weaker spatial detail than DINOv2.
3. **DINOv2 + SigLIP concat** — concatenate patch tokens from both backbones. Prismatic / OpenVLA validated. **2026 VLA-scale default.**
4. **Robotics-specific encoder (R3M, VIP, Voltron, MVP)** — pretrained on egocentric / robotics video. Smaller models; strong manipulation inductive bias; weaker on generalisation.

### Axis 2 — Integration mode

The four options for how the encoder interacts with the VLA backbone:

| Mode | What trains | When |
|---|---|---|
| **Frozen** | Nothing in the encoder | Zero-shot eval; frozen baseline; small-demo fine-tune |
| **Two-LR** | Encoder at low LR (`1e-6`–`1e-5`), action head at higher LR (`1e-4`–`3e-4`) | **Default** for 2026 fine-tunes |
| **Full fine-tune** | Encoder at the same LR as the backbone | Large deployment corpus; OOD embodiment |
| **LoRA adapter on encoder** | Low-rank adapter on encoder attention | Ultra-small compute; rare |

The two axes are orthogonal. The 4×4 grid is the full design space; most VLAs pick a diagonal cell.

## The 2026 default — DINOv2 + SigLIP concat at two-LR

Per OpenVLA's empirical result (and Prismatic's broader VLM study):

- **DINOv2 alone** — strong spatial detail; the VLA's language grounding is weaker because the encoder has no language-alignment signal.
- **SigLIP alone** — strong language grounding; the VLA's spatial precision is weaker, especially for fine manipulation.
- **Concat** — strictly beats either alone on OpenVLA / Prismatic's eval. The patch-token count roughly doubles (two ~196-token streams), which costs the VLA backbone some attention compute, but the quality jump justifies it.

Two-LR fine-tune: let the encoder adapt a little (so the deployment-specific camera intrinsics and lighting bake into the features) without destroying the pretraining. The empirical evidence from the OpenVLA, π₀, and RDT-1B papers all converges on this pattern.

**The chapter's 2026 default: DINOv2 (ViT-L/14) + SigLIP-SO/14 concat, two-LR fine-tune.**

## Where the robotics-specific encoders still earn a slot

The three regimes R3M / VIP / Voltron / MVP are still the right pick for a VLA:

### Regime 1 — Small-model deployment variants

When a deployment demands a small visual encoder (Octo-small-shaped deployments; edge-GPU constraints; Jetson Orin NX inference budgets), the internet-scale DINOv2 / SigLIP backbones are too big. A ViT-S/16-sized R3M or MVP is the right encoder for the Octo-small-class VLA at that compute envelope.

### Regime 2 — Dexterous in-hand surfaces

Dexterous in-hand manipulation is a visually-narrow task: the "scene" is a glove or hand holding a small object with a close-up view. R3M and VIP's pretraining — egocentric robotics video — biases exactly this view. Reported on CoRL 2023 / 2024 benchmarks, R3M and VIP still match or beat DINOv2 on dexterous in-hand benchmarks at the small-model scale.

### Regime 3 — Sim-only training

When the entire fine-tune is simulation data (GR00T-Mimic / GR00T-Dreams synthetic data; Isaac-Lab-generated corpus), the robotics-specific encoders' video-pretraining distribution is a closer match to the sim-rendered observations than internet-scale encoders are. The gap closes with domain randomisation (mod-105), but it is a non-zero effect. Many sim-only ablation studies find a small but consistent win for R3M-class encoders.

Outside those three regimes, **DINOv2 + SigLIP concat wins at VLA scale**.

## Per-family integration

How each VLA in the module is integrated with its encoder, and what the engineer can change:

### OpenVLA

- Default: DINOv2 (ViT-L/14) + SigLIP-SO/14 concat.
- Fine-tune: two-LR by default; the LoRA variant freezes both towers.
- Swap-in option: the Prismatic family makes other encoder swaps straightforward in principle; in practice stick with the published default.

### Octo

- Default: ViT-small from scratch (one encoder, no concat).
- Swap-in: SigLIP or DINOv2 as a replacement at fine-tune time. The Octo repo supports it; a slightly larger action head is usually needed to consume the richer features.
- Concat variant: non-default; a minor code patch; worth trying on a dexterous or long-horizon deployment.

### π₀

- Default: SigLIP (via PaliGemma); SigLIP alone.
- Swap-in: non-trivial because the backbone (PaliGemma) was pretrained with SigLIP. A DINOv2 add-on as a concat is possible but requires a separate projection into the Gemma embedding dim; most deployments stick with SigLIP.
- Fine-tune: two-LR by default (`2e-5` action expert, `2e-6` backbone).

### GR00T N1

- Default: NVIDIA's **Eagle-2** VLM as the System-2 backbone — a SigLIP-2 ViT-L/14 image encoder feeding a SmolLM2 language model (GR00T N1 whitepaper, [arXiv:2503.14734](https://arxiv.org/abs/2503.14734)). N1.5 keeps the same shape but **freezes** the Eagle (upgraded to Eagle-2.5) during post-training (see the [`nvidia/GR00T-N1.5-3B`](https://huggingface.co/nvidia/GR00T-N1.5-3B) model card).
- Swap-in: constrained by the Isaac stack's expectations; outside the Isaac ecosystem, a DINOv2 concat requires custom integration.

### RDT-1B

- Default: SigLIP; multi-camera-native.
- Swap-in: DINOv2 concat is straightforward in the repo's architecture; the published default is SigLIP for the compute budget.

## The decision grid

| Surface | Encoder | Integration | Rationale |
|---|---|---|---|
| Mobile manipulation | DINOv2 + SigLIP concat | Two-LR | OpenVLA / π₀ pattern; novel-scene generalisation matters |
| Humanoid (GR00T) | Keep GR00T's SigLIP default | Two-LR | Fighting the Isaac stack is not worth the gain |
| Bimanual dexterous | DINOv2 + SigLIP concat | Two-LR | Fine-detail matters; spatial-rich DINOv2 helps |
| Dexterous in-hand | R3M (ViT-S/16) | Frozen or LoRA | In-hand pretraining is advantageous; small model |
| Surgical | DINOv2 + SigLIP concat | Full fine-tune | OOD domain; need the encoder adaptation |
| Latency-critical | SigLIP (single tower) | Frozen | Halve the patch-token count; accept the quality drop |
| Sim-only | VIP or R3M (ViT-S) | Frozen or LoRA | Robotics-video pretraining closer to sim-render distribution |
| Language-flexible | SigLIP or SigLIP 2 | Two-LR | Language-aligned encoder matters; concat is nice-to-have |

Chapter 10 pins this table in the VLA standard.

## The co-authored artefact with the CV peer

The `computer-vision-engineer` peer owns the backbone portfolio. This module co-authors the robotics-side selection and maintenance.

### Who owns what

- **CV peer owns**: the DINOv2 / SigLIP / SigLIP 2 / R3M / VIP / Voltron / MVP checkpoints the organisation uses (downloads, versioning, provenance), the generic backbone-eval harness, the per-release regression test against ImageNet / VQA / robotics IL benchmarks.
- **This module (robotics-ML engineer) owns**: the robotics-specific grid (this chapter's table), the per-VLA integration convention, the VLA-scale fine-tune recipe (two-LR config), the swap-in regression tests on VLA eval benchmarks.

### New-encoder entry process

When a new encoder is proposed for the VLA grid (either CV peer pushes it in or this module requests it):

1. CV peer runs the backbone-eval harness and reports the generic numbers.
2. This module runs the VLA-swap-in regression on the published fine-tune recipes (OpenVLA + Octo + π₀ at minimum).
3. If VLA-regression numbers meet or beat the current grid entry on the target cell, the grid is updated with the new encoder.
4. Both sides co-sign the grid change; chapter 10's standard revision notes the change.

### Swap-in regression tests

At minimum:

- **OpenVLA fine-tune on LIBERO + in-house eval** — regression within 2 pp on the headline metric.
- **Octo fine-tune on the Octo eval suite** — regression within 2 pp.
- **π₀ post-train on a bimanual slice + grounding eval** — regression within 2 pp.

If any of the three regresses by > 2 pp, the encoder does not enter the grid without a surface-specific rationale.

## Common bugs the engineer debugs quarterly

- **"OpenVLA fine-tune with SigLIP-only beats concat on our eval."** Possible — some eval sets are language-heavy. Re-eval on a novel-scene slice; the concat should win on OOD scenes.
- **"DINOv2 + SigLIP concat doubled the patch-token count; my fine-tune is OOM."** Expected. Options: reduce the concat to DINOv2's `[CLS]` + SigLIP's patch tokens; subsample tokens (TokenLearner-style); or move to a smaller DINOv2 (ViT-B/14).
- **"We froze the encoder because the fine-tune corpus is small; it plateaus."** Frozen baseline is a diagnostic, not a destination. Two-LR with a tiny backbone LR (`1e-6`) unlocks more without destroying the pretrain.
- **"R3M on our general mobile-manipulation deployment underperforms DINOv2."** Expected. R3M earns its slot on dexterous in-hand and small-model variants; mobile manipulation is DINOv2+SigLIP territory.
- **"We swapped SigLIP for SigLIP 2 and action smoothness changed."** The feature distribution changed; the two-LR schedule may need re-tuning. Treat an encoder swap as a fine-tune hyperparameter-sweep event, not a drop-in.
- **"Patch resolution mismatch between our camera and the encoder's training resolution."** Resize camera inputs to the encoder's training resolution (DINOv2 at 224² or 518²; SigLIP at 224² or 384²). Do not stretch; crop to preserve aspect ratio.
- **"Camera tower overfits in the two-LR fine-tune."** Reduce the encoder's LR further (`1e-7`); add image-space augmentations (random crop, colour jitter) at training.

## Summary

- The **VLA-scale visual-encoder grid** is a narrower space than mod-106's IL-scale grid: at VLA scale, **DINOv2 + SigLIP concat is the 2026 default**, integrated via a **two-LR fine-tune**.
- **Robotics-specific encoders (R3M, VIP, Voltron, MVP)** still earn their slot for small-model deployment variants, dexterous in-hand surfaces, and sim-only training. Outside those three regimes, internet-scale encoders win.
- **Per-family integration**: OpenVLA defaults to concat; Octo swaps in SigLIP; π₀ inherits SigLIP from PaliGemma; GR00T inherits SigLIP from Isaac; RDT-1B defaults to SigLIP.
- The **co-authored artefact** with the CV peer pins ownership: the peer owns the backbone portfolio; this module owns the VLA-scale grid and the swap-in regression suite.
- **Five failure modes** (missing concat, SigLIP-only OOD collapse, R3M ceiling, patch-resolution mismatch, encoder-tower overfit) are the encoder-layer debug checklist.

Chapter 08 shifts up a layer — from the VLA policy to the language-grounded planner (SayCan, Code-as-Policies, ReKep) that composes a VLA into long-horizon behaviour.
