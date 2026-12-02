# π₀ — The Flow-Matching VLA from Physical Intelligence

## Motivation

The chapter-01 rubric picks **π₀.₅** as the first-choice VLA for mobile-manipulation surfaces and the fallback for humanoid, dexterous, and surgical surfaces. That makes π₀ (and its successor π₀.₅) the most-cited open VLA in the module. It is also the design the engineer should understand in the most detail — not because π₀ is the newest (it is not; the field moves fast) but because π₀ is the clearest example of two trends every subsequent VLA builds on:

1. **Flow matching as an action head.** π₀ picks flow matching over diffusion for the action head. Flow matching's advantages — cheaper sampling at comparable multi-modality coverage — predict what most 2025–2026 production VLAs adopt as their default.
2. **VLM-post-training rather than VLM-co-fine-tune.** π₀ starts from a pretrained VLM (PaliGemma) and *post-trains* on robot data, rather than *co-fine-tuning* on robot + VQA simultaneously (the RT-2 / OpenVLA recipe). The simpler recipe trades a small amount of semantic preservation for a much cleaner engineering story.

This chapter walks the π₀ architecture, the flow-matching head at engineer depth, the published training recipe at Physical Intelligence scale, the open-weights post-training path the community actually runs, the π₀ → π₀.₅ update and what it changed, and the mobile-manipulation deployment recipe this module scopes.

## Learning objectives

- Describe the **π₀ architecture** — PaliGemma VLM backbone + flow-matching action expert head + chunked action output — and the three design decisions it makes differently from RT-2 / OpenVLA.
- Explain **flow matching at engineer depth** — the ODE-based continuous-time generative model, its training-time regression objective, its inference-time ODE integration, and the sampling-step choice that trades quality for latency.
- Reproduce the **π₀ post-training recipe** on a new dataset / embodiment using the `openpi` repo.
- Deploy π₀ on a bimanual + mobile-base stack with the correct chunked-action execution and the π₀-specific action-horizon trade-off.
- State the **π₀ → π₀.₅ delta** — what changed in the update and when the engineer should pick one over the other.
- Diagnose the **six π₀-specific failure modes** — flow-step mis-tuning, PaliGemma language brittleness, VQA-slice loss on post-train, chunk horizon over-reach, action-normalisation drift, and the bimanual-coordination collapse on OOD arms.

## Reading pointers

### Primary

- Kevin Black, Noah Brown, Danny Driess, et al. (Physical Intelligence). *π₀: A Vision-Language-Action Flow Model for General Robot Control*. 2024. [arXiv:2410.24164](https://arxiv.org/abs/2410.24164). [physicalintelligence.company/blog/pi0](https://www.physicalintelligence.company/blog/pi0). [github.com/Physical-Intelligence/openpi](https://github.com/Physical-Intelligence/openpi).
- Physical Intelligence. *π₀.₅: A VLA Model with Open-World Generalization*. 2025. [physicalintelligence.company/blog/pi05](https://www.physicalintelligence.company/blog/pi05). <!-- needs-research: the π₀.₅ paper's exact arXiv / release URL; confirm on the openpi repo before publishing -->

### Backbone component

- Lucas Beyer, Andreas Steiner, André Susano Pinto, et al. (Google). *PaliGemma: A versatile 3B VLM for transfer*. 2024. [arXiv:2407.07726](https://arxiv.org/abs/2407.07726). π₀'s backbone.

### Flow matching

- Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, Maximilian Nickel, Matt Le. *Flow Matching for Generative Modeling*. ICLR 2023. [arXiv:2210.02747](https://arxiv.org/abs/2210.02747). The canonical flow-matching paper the π₀ action head is a conditional application of.
- Xingchao Liu, Chengyue Gong, Qiang Liu. *Rectified Flow: A Marginal Preserving Approach to Optimal Transport*. ICLR 2023. [arXiv:2209.03003](https://arxiv.org/abs/2209.03003). A related flow-matching variant.
- Alexander Tong, Nikolay Malkin, Guillaume Huguet, et al. *Conditional Flow Matching: Simulation-Free Dynamic Optimal Transport*. [arXiv:2302.00482](https://arxiv.org/abs/2302.00482). Another reference the engineer will encounter.

### Cross-reference

- RT-2 (chapter 02) — the architecture family π₀ breaks from (co-fine-tune → post-train).
- Octo (chapter 04) — the other chunked-continuous-action generalist; π₀ is the "VLM-backed" version.
- Diffusion Policy (mod-106 ch 04) — the diffusion-head alternative π₀'s flow-matching head is a cheaper substitute for.
- Mod-105 ch 07 — the sim-to-real transfer-eval contract any π₀ deployment passes.

## The π₀ architecture at engineer depth

### Overall shape

π₀ takes **PaliGemma-3B** (a small VLM with a SigLIP vision tower and a Gemma-2B language tower) and adds a **flow-matching action expert** — a separate transformer that is cross-attended into PaliGemma's representations and whose output is a denoised action chunk.

```
   image frames --> SigLIP ViT --> patch tokens --+
                                                  +--> PaliGemma Gemma-2B decoder
   instruction --> Gemma tokeniser --> text tokens-+        (shared backbone)
                                                                    |
                                                                    v
                                                              hidden states
                                                                    |
                              +-------------------------------------+
                              |
                              v
            action expert (cross-attn into PaliGemma's hidden states + proprio + noise step)
                              |
                              v
                     flow-matching ODE step --> chunked action (50 steps × action_dim)
```

### Why "action expert" (separate transformer)

π₀ does not append action-prediction to the Gemma decoder's output as RT-2 / OpenVLA do with action tokens. Instead, it runs a **separate transformer (the "action expert")** whose attention cross-attends into PaliGemma's hidden states, takes proprio and the noise step as inputs, and regresses the flow vector field. The action expert is trained *jointly* with PaliGemma's residual streams but keeps the action-generation machinery architecturally separate from the language-generation machinery.

The practical consequence: the action distribution lives in continuous action space (never discretised to tokens), the language behaviour of PaliGemma is approximately preserved under post-training, and inference-time latency is dominated by a few flow-matching sampling steps rather than autoregressive token emission.

### Chunk size

π₀ predicts a **long action chunk (50 steps at ~50 Hz = 1 second of robot time)** per inference. This is much longer than Octo's 4–8 or OpenVLA's 1. The flow-matching head can represent the chunk as a single continuous object; the inference cost is a fixed small number of ODE steps per chunk.

### Inference latency

- Flow-matching sampling: **~10 ODE steps** per chunk at the published default.
- Per step: one forward pass of the action expert (small) plus the backbone's hidden states (cached from the shared prefix).
- Effective control rate: **~50 Hz** control after chunking amortisation on an A100; **~20–30 Hz** on a 4090.

## Flow matching at engineer depth

The chapter deliberately keeps this short. The reader is expected to study Lipman et al. 2023 for the theory; this section is the engineer-level mental model.

### What flow matching is

Flow matching is a continuous-time generative model that learns a **vector field** `v_θ(x, t)` such that integrating an ODE `dx/dt = v_θ(x, t)` from `t = 0` (noise) to `t = 1` (data) produces samples from the data distribution.

- **Training objective**: regress the model's vector field onto a target vector field that interpolates noise → data (e.g. the optimal-transport linear interpolation, which is the "conditional flow matching" recipe).
- **Training step cost**: one forward + one L2-regression backward per sample. Simulation-free; no sampling in the loop.
- **Inference**: integrate the ODE with Euler or RK4 for ~10 steps.

### Why π₀ picks flow matching over diffusion

| Axis | Diffusion (DDPM / DDIM) | Flow matching | Winner |
|---|---|---|---|
| Training objective | Predict noise or `x_0` with noise-schedule bookkeeping | Regress vector field to interpolation target | Flow (simpler) |
| Inference steps | 20–50 DDIM; 100+ DDPM | 5–20 Euler ODE | Flow (fewer steps) |
| Multi-modality coverage | Strong | Strong (comparable) | Tie |
| Open implementations | Ubiquitous | Fewer (growing) | Diffusion (ecosystem) |
| 2026 default for VLA action heads | RDT-1B uses | π₀ uses | Both are production-real |

### Conditioning π₀'s flow head

The action expert's vector field is conditioned on three inputs:

1. **PaliGemma hidden states** (via cross-attention).
2. **Proprio** (concatenated or projected token).
3. **ODE time step** (sinusoidal embedding).

The output is the velocity of a (chunk_length × action_dim) matrix under the flow; integrating from noise gives the chunked action.

## The published training recipe

Physical Intelligence trained π₀ on **~10k hours** of real robot data across ~68 embodiment / task variants (mobile manipulators, bimanual arms, etc.) plus **a slice of OXE**. The exact pretraining compute is not public at the time of writing. <!-- needs-research: the exact pretraining compute (GPU-hours, hardware) if ever disclosed by Physical Intelligence -->

The headline recipe the engineer actually runs is the **open-weights post-training** path: start from the released π₀ (or π₀.₅) checkpoint and post-train on the deployment corpus.

### Post-training config (from `openpi`)

- **Dataset format**: LeRobot-compatible, with the π₀-specific action convention (end-effector delta or joint delta; configurable).
- **Optimizer**: AdamW with cosine LR schedule.
- **Learning rate**: `2e-5` for the action expert; `2e-6` for the PaliGemma backbone (two-LR fine-tune).
- **Training steps**: 10k–30k for a 500-episode fine-tune (short because the post-train starts from a strong checkpoint).
- **Batch size**: 64 per device; the action expert is cheap enough that batch size is memory-limited by the backbone.
- **Mixed precision**: bf16.
- **Hardware**: single A100 80GB or H100; multi-GPU for larger fine-tunes.
- **Checkpoint cadence**: every 1k steps.

### Post-training variants

| Variant | What trains | Memory | When |
|---|---|---|---|
| **Action-expert-only** | Action expert; PaliGemma frozen | ~24 GB | Small fine-tune (100–500 demos); embodiment close to pretrain |
| **Two-LR post-train** | All; action expert at high LR, backbone at low | ~80 GB | Default (500–5000 demos) |
| **Full fine-tune** | All at single LR | ~80 GB | Larger corpus; backbone adaptation needed |
| **LoRA on action expert** | LoRA adapter on action expert | ~16 GB | Ultra-small compute; usually weaker than two-LR |

## π₀ → π₀.₅ — the delta

π₀.₅ is the post-training update to π₀ published by Physical Intelligence. The headline changes:

- **Better open-world generalisation** — adds a slice of non-robot data (web images, demonstrations in novel scenes) to the post-training mix to broaden the visual distribution.
- **Longer-horizon tasks** — improved behaviour on multi-minute tasks (prepare a meal, clean a space). The chunk is the same; the backbone is better at longer-range dependencies.
- **Open-world object understanding** — the PaliGemma backbone is a stronger reader of novel objects in context.
- **Same architecture** — π₀.₅ is a retraining, not an architecture change. The engineer's recipes port 1:1.

**Pick-one rule:** for new mobile-manipulation deployments, start with **π₀.₅**. Use **π₀** only if the π₀.₅ checkpoint is unavailable for your specific action convention or your team has already invested heavily in a π₀ post-training pipeline.

## The mobile-manipulation deployment recipe

The chapter 01 rubric's first-choice recipe for mobile manipulation. The specifics:

1. **Start from π₀.₅ pretrained checkpoint.**
2. **Collect 200–1000 demos on the deployment embodiment.** LeRobot format; Datasheet filled (mod-106 ch 07).
3. **Two-LR post-train** for 10k–20k steps on a single GPU.
4. **Eval on an in-house held-out slice + SimplerEnv + the mobile-manipulation grounding / constraint eval** from chapter 09.
5. **Deploy with 50-step chunks**; replan every 25 steps; linear blend at the seam.
6. **Base controller takes over** for inner-loop (~200 Hz joint-velocity and ~1 kHz joint-torque); π₀ emits task-space end-effector + base targets.

Expected success rate on a well-scoped mobile-manipulation task after this recipe: 70–90 % in distribution. Zero-shot on the pretrained checkpoint alone: 10–40 % depending on how OOD the embodiment is.

## The six π₀-specific failure modes

1. **Flow-step mis-tuning.** Dropping below ~5 ODE steps at inference produces bad action chunks; pushing above ~20 wastes latency. Use the published default (10) and only tune after measuring.
2. **PaliGemma language brittleness.** Gemma-2B is small by 2026 standards; paraphrases that Llama-sized OpenVLA handles may fail on π₀. Add instruction-paraphrase augmentation at fine-tune time; hand off to `nlp-engineer` for a broader augmentation pass.
3. **VQA-slice loss on post-train.** Aggressive backbone fine-tuning degrades PaliGemma's VQA / grounding capability. Mix a small slice of VQA or PaliGemma-pretrain data into the post-training batch (5–10 %) to preserve it.
4. **Chunk horizon over-reach.** 50-step chunks are long; if the scene changes within a chunk (e.g. the object moves), the executor commits to stale actions. Shorten the chunk or increase the replan cadence for highly-perturbed scenes.
5. **Action-normalisation drift.** The π₀ action convention needs per-dimension normalisation matched to the deployment; wrong normalisation produces plausible-looking-but-wrong actions. Validate normalisation against a known-good teleop trace on the real robot before training.
6. **Bimanual-coordination collapse on OOD arms.** The π₀ pretrain has bimanual data; a mobile-base + single-arm deployment on an OOD arm sometimes inherits bimanual-ghost artefacts (the model hallucinates a second arm). Zero the bimanual slot in the proprio and retrain; the openpi repo has the specific config.

## When to pick π₀ over Octo or OpenVLA

- Over **Octo**: when the PaliGemma language flexibility matters, or when flow-matching's action quality justifies the larger compute.
- Over **OpenVLA**: when inference latency matters and chunked continuous actions are preferable to tokenised single-step. Also the pre-training distribution of Physical Intelligence (10k hours of real robot data) is broader on bimanual + mobile than OpenVLA's OXE-only pretrain.
- Over **RDT-1B**: when flow-matching's sampling-cost win over diffusion is needed.

## Common bugs the engineer debugs quarterly

- **"π₀.₅ post-training works great in sim; fails on real."** The pretrained distribution covers a lot of real-robot data; a sim-only fine-tune drifts the model into sim-specific behaviours. Mix real demos into the post-training batch; mod-105's sim-to-real recipe applies.
- **"Flow-matching chunk is at 10 Hz but the base controller wants 1 kHz."** Correct — π₀ is a task-space planner; the base controller handles the inner loop. Use Ruckig or a comparable trajectory generator; see chapter 03's OpenVLA deployment plumbing.
- **"π₀ produces smooth actions in distribution; jittery on new scenes."** New scenes push the backbone's hidden states OOD, which cascades to the action expert. The fix is more diverse post-training data, not more flow-matching steps.
- **"PaliGemma can describe what it sees but π₀ ignores the description when choosing actions."** The action-expert cross-attention weights into the backbone may be under-trained for your corpus; the two-LR post-train is doing most of its work through the backbone-low-LR path. Consider the action-expert-only variant first as a diagnostic.

## Summary

- **π₀** is PaliGemma + flow-matching action expert + 50-step chunked actions. Physical Intelligence's open-weights 2024 VLA; the mobile-manipulation reference the rubric picks.
- **Flow matching** is a continuous-time generative model competitive with diffusion at ~5–10× fewer inference steps; π₀'s choice of it over diffusion is the key architectural lesson.
- The **open-weights post-training path** (from `openpi`) is the one engineers actually run — two-LR fine-tune on 200–1000 demos per deployment, converging in 10k–20k steps on a single GPU.
- **π₀.₅ is the production default** for mobile-manipulation in 2026; π₀ is the fallback.
- **Six failure modes** — flow-step tuning, language brittleness, VQA-slice loss, chunk horizon, action normalisation, bimanual ghosting — are the π₀-specific debug checklist.
- **Choose π₀ over Octo** when PaliGemma-level language matters; **over OpenVLA** when latency + chunked continuous actions matter; **over RDT-1B** when flow-matching's efficiency beats diffusion.

Chapter 06 walks NVIDIA Isaac GR00T N1 (humanoid-focused) and RDT-1B (bimanual-dexterous diffusion head) — the final two families in the comparison portfolio.
