# Octo — The Transformer-Decoder Generalist Policy

## Motivation

OpenVLA is the "RT-2 you can run." **Octo** is the other answer to "a generalist policy you can run": a smaller transformer-decoder, from-scratch-pretrained on OXE, that chooses **continuous action regression with chunking** where OpenVLA chose discrete action tokens and single-step. The two choices make Octo faster (both wall-clock to pretrain and inference latency) and smoother at the action level. They also make Octo less of a "Llama for robots" and more of a "generalist robotics transformer" — it does not inherit Llama's semantic prior and cannot be prompted with the open-ended language the OpenVLA fine-tune responds to.

For a staff robotics-ML engineer, Octo is important on three grounds: it is the clearest ablation partner against OpenVLA on the exact same OXE corpus (so the architectural trade-offs are measurable); it is a credible production choice for latency-sensitive or small-GPU deployments; and its chunked continuous-action head is the design pattern mod-109 (manipulation at depth) consumes for the specific contact-rich precision stages where OpenVLA's tokenised actions misbehave.

This chapter walks the Octo architecture, the three published sizes (small / base; plus the diffusion-head variant), the fine-tune and deployment paths, and the Octo-vs-OpenVLA decision table that chapter 10's standard pins.

## Learning objectives

- Describe the **Octo architecture** — small transformer-decoder-only backbone, multi-camera patch tokens, flexible "readout" tokens, modular action head — and its choice of **continuous action regression with chunking** over discrete action tokens.
- State the **three model sizes** the Octo release ships (small 27 M, base 93 M, plus the diffusion-head variant) and defend the per-deployment-surface size choice.
- Reproduce the **Octo fine-tune recipe** on a new dataset / embodiment using the published `octo` repo scripts.
- Deploy Octo on a real robot with the correct **chunked-action rolling execution** and the "receding-horizon" inference pattern.
- Defend **Octo vs OpenVLA** at a design review per deployment surface, with specific trade-offs on latency, inference compute, demo budget, action smoothness, and language flexibility.
- Diagnose the **six Octo-specific failure modes** — chunk-boundary jitter, readout-token mis-selection, camera-slot mismatch, diffusion-head sampling cost, language-brittleness-worse-than-OpenVLA, and small-model saturation.

## Reading pointers

### Primary

- Octo Model Team: Dibya Ghosh, Homer Walke, Karl Pertsch, et al. *Octo: An Open-Source Generalist Robot Policy*. RSS 2024. [arXiv:2405.12213](https://arxiv.org/abs/2405.12213). [octo-models.github.io](https://octo-models.github.io/). [github.com/octo-models/octo](https://github.com/octo-models/octo).

### Backbone + action-head components

- Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (**ACT**). RSS 2023. [arXiv:2304.13705](https://arxiv.org/abs/2304.13705). The chunked-action convention Octo adopts, originating in ACT.
- Cheng Chi, Zhenjia Xu, Siyuan Feng, et al. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*. RSS 2023. [arXiv:2303.04137](https://arxiv.org/abs/2303.04137). The diffusion-head reference for Octo's diffusion variant.
- SigLIP and DINOv2 primary references (chapter 07 of this module).
- T5 encoder (if used in a fine-tune for language-tower swap — Octo's base uses a smaller text encoder than Llama).

### Cross-reference

- RT-1 / RT-2 / RT-X (chapter 02) — the baseline Octo compares against.
- Open X-Embodiment paper (chapter 02) — Octo's pretraining corpus.
- Mod-106 ch 03 (ACT) and ch 04 (Diffusion Policy) — the IL-side origin of the chunked-action pattern Octo imports.
- Mod-107 ch 05 (offline RL) — the recipe for value-pretraining Octo's action head on logged corpora.

## The Octo architecture at engineer depth

### Overall shape

Octo is a **small transformer decoder** (27 M or 93 M parameters) that takes **a stream of observation tokens** (camera patches, proprio, language) and emits **chunked action predictions** through a modular action head.

```
             +------------------+
   RGB cam 1 | ViT patch encoder|---+
             +------------------+   |
             +------------------+   +--> observation-token stream
   RGB cam 2 | ViT patch encoder|---+        + task-token stream
             +------------------+   |              (language / goal-image)
   proprio   | linear projector |---+              + readout tokens
             +------------------+                           |
   language  | T5 small text enc|---+                       v
             +------------------+   +-----> transformer decoder --> action head
                                                      (small / base)              |
                                                                                   v
                                                                   chunked actions (8–50 steps × 7 dim)
```

### Observation tokens

- **Camera tokens** — patch tokens from a small ViT per camera (usually ViT-S/16 at 256²; the Octo model can be swapped to SigLIP or DINOv2 at fine-tune time).
- **Proprio tokens** — a small MLP projecting the proprio vector into the embedding dim; prepended to the sequence.
- **Task tokens** — a language instruction encoded by a small text encoder (T5-small or similar), **or** a goal image encoded by the same visual tower. Octo is **goal-conditioned-OR-language-conditioned** at the level of the task token.

### Readout tokens — the design knob that matters

Octo introduces **readout tokens** — learned tokens that are inserted into the input sequence at specific positions and whose decoder outputs are the "handles" the action head reads from. This is the trick that lets a single transformer support multiple action-head options (continuous, diffusion, discrete) and multiple downstream tasks without changing the backbone. When you fine-tune Octo for a new action head, you train the action head and the readout tokens, leaving the backbone's attention largely intact.

### Action head options

1. **Continuous MSE** — default in the base model. L2 regression on chunked action predictions. Fast inference, smooth actions, requires low-noise demonstrations.
2. **Diffusion** — the diffusion-head variant. Multi-modal action distributions; the Diffusion Policy recipe (mod-106 ch 04) ported into the generalist setting.

The engineer chooses the action-head variant at fine-tune time; the pretrained backbone is shared.

### Chunk size

Octo chunks **~4 actions per inference** (the published default; configurable up to ~50 in the released code). The transformer predicts the chunk in a single forward pass; the executor pops one action per control step and triggers a new inference when the chunk is exhausted — the "receding-horizon" pattern.

### Inference latency

- **Octo-small** (27 M) at bf16 on a consumer GPU (RTX 3090 / 4070): ~30–50 Hz effective control rate after chunking.
- **Octo-base** (93 M) at bf16 on an A100 or 4090: ~20–30 Hz effective.
- Both are a **5–10× speedup over OpenVLA at comparable task scope**, mostly because of the smaller backbone and the chunking amortisation.

## The three model sizes

### Octo-small (27 M)

- **Target** — latency-sensitive deployments; edge GPUs (Jetson Orin NX / AGX); the Octo-vs-small-IL baseline comparison.
- **Compute** — fine-tunable on a single consumer GPU in hours.
- **Caveat** — the small backbone has a hard ceiling on multi-task generalisation; it is closer to a "generalist IL policy" than a "foundation model."

### Octo-base (93 M)

- **Target** — the default when the deployment permits an RTX 4090-class GPU in the stack.
- **Compute** — fine-tunable on a single A100 or 2× consumer GPU in hours-to-days.
- The **production-ready size** for most 2026 Octo deployments.

### Octo-diffusion (variant)

- A diffusion action head on top of Octo-base.
- **Target** — multi-modal action distributions (precise grasping, bimanual coordination where multiple action modes solve the task).
- **Caveat** — sampling cost. Diffusion heads need 10–50 denoising steps per chunk; the effective control rate drops by that factor. At 10 denoising steps on an A100, Octo-diffusion is around 5–10 Hz — worse than Octo-base.

## The published fine-tune recipe on a new dataset

### Step 1 — Prepare the dataset

- Convert to RLDS (Octo's native format) or feed via the LeRobot bridge.
- Resample to Octo's control-frequency convention (usually 5–10 Hz pre-chunking; chunking turns that into effective 20–50 Hz).
- Normalise actions per-dim (Octo expects actions in `[-1, 1]` with per-dataset normalisation).

### Step 2 — Fine-tune config

Published defaults in `octo/scripts/finetune.py`:

- **Batch size** 128 (per device).
- **Optimizer** AdamW, cosine LR with warmup, peak LR `3e-4` for the action head + readouts, `1e-5` for the backbone (two-LR fine-tune, the common recipe).
- **Training steps** 10k–50k — much shorter than OpenVLA because Octo is smaller.
- **Mixed precision** bf16.
- **Hardware** single A100 80 GB is sufficient for Octo-base; Octo-small fine-tunes on a consumer 24 GB GPU.
- **Camera slot assignment** — Octo has a fixed "camera slot" convention; the fine-tune config maps your cameras to the slots. Getting this wrong is the single most common Octo fine-tune bug.

### Step 3 — Eval

- **In-distribution rollout** on a held-out fine-tune slice.
- **Open-ended eval** on the Octo-provided SimplerEnv suite (see chapter 09).
- **Chunk-boundary eval** — a specific eval that measures jitter at chunk boundaries (chapter 09's robotics-specific grounding / smoothness metrics).

## The deployment-side chunked-action rolling execution

The receding-horizon pattern:

```
state s_0 --> Octo --> chunk a_0, a_1, a_2, a_3
                              |
             execute a_0;    s_1 = step(s_0, a_0);    pop
             execute a_1;    s_2 = step(s_1, a_1);    pop
             ...
             when chunk is halfway consumed:
                  state s_2 --> Octo --> chunk a_2', a_3', a_4', a_5'
                                         (replan; overwrite rest of previous chunk)
```

Three knobs:

1. **Chunk size.** 4 is the published default; 8–16 is common in open reproductions. Larger chunks amortise inference cost but react slower to perturbations.
2. **Replan cadence.** Replan every `k` executed actions (not every step). Setting `k = chunk_size / 2` is a reasonable default — chunks overlap by half.
3. **Chunk blending at the seam.** Linear or exponential blend between the tail of the previous chunk and the head of the new chunk to avoid jitter.

The combination of chunk size + replan cadence is a *control* decision as much as a *model* decision; chapter 09 cross-references mod-102's inner-loop controller for the detail.

## Octo vs OpenVLA — the design-review decision

The chapter-10 standard pins this table. Reviewers will push on specific rows.

| Axis | Octo-base | OpenVLA-7B | Winner |
|---|---|---|---|
| Backbone size | 93 M | 7 B | Octo (compute) |
| Inference latency on A100 | 20–30 Hz (chunked) | 5–8 Hz (single-step) | Octo (3–5× faster) |
| Latency-sensitive manipulation | ✔ | Requires interpolation | Octo |
| Language flexibility | T5-small; narrow | Llama-2-7B; broad | OpenVLA |
| Zero-shot semantic generalisation | Weak | Moderate (via Llama prior) | OpenVLA |
| Action smoothness (out-of-box) | ✔ (chunked continuous) | Needs post-filter | Octo |
| Multi-modal action distribution | Diffusion variant | Token distribution (discrete) | Octo (clean), OpenVLA (via temperature sampling) |
| Multi-camera | Native (multi-slot) | One-camera default; multi-cam requires custom code | Octo |
| Fine-tune compute | Single 24–80 GB GPU | 8× A100 for full; single for LoRA | Tie (LoRA closes the gap) |
| Production deployments in 2026 | Real | Real; slightly more common | Tie |

**Rubric rule:** latency-sensitive manipulation with fixed-phrasing instructions → **Octo**. Language-flexible multi-task → **OpenVLA**. The two are not strict substitutes; most deployments pick one and defend.

## Fine-tune variants

Octo's design makes fine-tuning cheap in several ways:

1. **Backbone-frozen, action-head + readout-token-trainable.** The lightest fine-tune. 1–2 hours on a single consumer GPU for a small dataset.
2. **Backbone-low-LR + action-head-high-LR.** The two-LR recipe above; the default.
3. **Full fine-tune of a pretrained checkpoint.** Straightforward because the model is small.
4. **Pretraining from scratch on your own OXE subset.** Feasible on single-digit GPUs over 1–2 days; the Octo repo publishes the pretraining script. This is the recipe for teams that want to swap the camera convention or the text encoder entirely.

## The six Octo-specific failure modes

1. **Chunk-boundary jitter.** Overlap or blend chunks; or shrink the chunk; or replan more often.
2. **Readout-token mis-selection.** If you fine-tune on an action convention that differs from the pretraining convention's readout layout, the model writes to the wrong readout. Confirm the readout schema in the fine-tune config.
3. **Camera-slot mismatch.** Octo has fixed camera slots (slot 0 = primary, slot 1 = wrist, etc.). Deploying with cameras in the wrong slot fails silently.
4. **Diffusion-head sampling cost.** The diffusion variant is 5–10× slower per chunk than the MSE variant. If you promised latency, do not switch to the diffusion head without re-budgeting.
5. **Language brittleness worse than OpenVLA.** Octo's T5-small text encoder is much smaller than Llama; paraphrases that OpenVLA handles may fail with Octo. Instruction-paraphrase augmentation at fine-tune time is mandatory.
6. **Small-model saturation.** Octo-small plateaus on multi-task fine-tunes that Octo-base continues to improve on. If Octo-small's dev-set loss flatlines, upgrade to Octo-base rather than piling more data.

## When to escalate from Octo

- To **OpenVLA** — when language flexibility or Llama-level semantic reasoning is needed.
- To **π₀** — when flow-matching's efficient continuous-action sampling at bimanual + mobile scale is needed.
- To **RDT-1B** — when a diffusion head is required at bimanual-dexterous scale and the Octo-diffusion variant does not scale.
- To **GR00T N1** — when the deployment is humanoid.

Octo is deliberately small. It is the right default for "a chunked continuous-action generalist I can afford to run"; it is not the right default for "the biggest open VLA I can get."

## Summary

- **Octo** is the small (27 M / 93 M) transformer-decoder generalist policy with a **chunked continuous-action head**, pretrained on OXE, and designed to be fine-tuned cheaply on new datasets.
- It chooses **continuous action regression + chunking** where OpenVLA chose discrete action tokens + single-step; the result is faster inference and smoother actions, at the cost of weaker language flexibility.
- The **three sizes** (small, base, diffusion) map to deployment surfaces on compute budget and action-distribution complexity; **Octo-base is the 2026 default**.
- The **fine-tune recipe** is the two-LR pattern (high-LR action head + readouts, low-LR backbone); the deployment pattern is **receding-horizon chunk execution** with overlap or blend at the seam.
- The **Octo-vs-OpenVLA table** is the design-review artefact: pick Octo for latency-sensitive manipulation with fixed-phrasing instructions; pick OpenVLA for language-flexible multi-task.
- The **six failure modes** — chunk seams, readout mis-selection, camera slots, diffusion cost, language brittleness, small-model saturation — are the Octo-specific debugging checklist.

Chapter 05 walks π₀ — the flow-matching VLA that Physical Intelligence shipped, the other continuous-action family in the comparison portfolio.
