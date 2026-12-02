# The Robotics-Specific Visual-Encoder Standard

## Motivation

Every visuomotor IL recipe in chapters 03–05 — ACT, Diffusion Policy, ALOHA Unleashed — contains the same decision as a hyper-parameter: *which image encoder produces the tokens the policy conditions on?* The default in each published paper (ResNet-18 pretrained on ImageNet, fine-tuned per task) was defensible in 2023 and is underpowered in 2026. Over the last three years the field has produced a set of encoder options the community has validated on robotics tasks: **DINOv2**, **SigLIP**, **R3M**, **VIP**, **Voltron**, **MVP**. Each represents a different pre-training objective and a different trade-off at deployment.

The `computer-vision-engineer` peer (level 40) owns the organisation's **backbone portfolio** — they curate and maintain the pretrained encoders the organisation relies on across vision applications. The robotics-ML engineer authors the **robotics-specific decision grid** on top of that portfolio: which encoder the IL recipe plugs in, how it is used (frozen vs fine-tuned), and what the ablation evidence says per task family. This chapter writes that grid.

The chapter is deliberately shorter than the recipe chapters — the encoder choice is one hyperparameter decision, not a multi-stage pipeline. What matters is that the decision is made explicitly, with the right evidence, and is co-authored with the CV peer so it survives review.

## Learning objectives

- Name the **six visual-encoder options** every staff-level robotics-ML engineer defends by name: **DINOv2, SigLIP, R3M, VIP, Voltron, MVP**.
- Separate the two concerns that determine encoder choice: **pre-training objective** (internet-scale self-supervised vs robotics-video self-supervised) and **integration mode** (frozen vs fine-tuned, global pool vs patch tokens).
- Author the **encoder decision grid** — (task family × demo budget × control budget) → encoder + integration mode.
- Pin the **co-authored artefact with the CV peer** — who owns what, how new encoders enter the grid, what evidence is required to swap one.
- Diagnose the **four encoder-level failure modes** — frozen vs fine-tuned mismatch at deployment, patch-token vs pooled-feature confusion, encoder-dropout training bugs, and the "encoder improves on Push-T but regresses on the real robot" OOD trap.

## Reading pointers

### Internet-scale vision backbones

- Maxime Oquab, Timothée Darcet, Théo Moutakanni, et al. *DINOv2: Learning Robust Visual Features without Supervision*. TMLR 2024. [arXiv:2304.07193](https://arxiv.org/abs/2304.07193). [github.com/facebookresearch/dinov2](https://github.com/facebookresearch/dinov2).
- Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov, Lucas Beyer. *Sigmoid Loss for Language Image Pre-Training* (**SigLIP**). ICCV 2023. [arXiv:2303.15343](https://arxiv.org/abs/2303.15343). [github.com/google-research/big_vision](https://github.com/google-research/big_vision).

### Robotics-video-pretrained encoders

- Suraj Nair, Aravind Rajeswaran, Vikash Kumar, Chelsea Finn, Abhinav Gupta. *R3M: A Universal Visual Representation for Robot Manipulation*. CoRL 2022. [arXiv:2203.12601](https://arxiv.org/abs/2203.12601).
- Yecheng Jason Ma, Shagun Sodhani, Dinesh Jayaraman, Osbert Bastani, Vikash Kumar, Amy Zhang. *VIP: Towards Universal Visual Reward and Representation via Value-Implicit Pre-Training*. ICLR 2023. [arXiv:2210.00030](https://arxiv.org/abs/2210.00030).
- Siddharth Karamcheti, Suraj Nair, Annie Chen, Thomas Kollar, Chelsea Finn, Dorsa Sadigh, Percy Liang. *Language-Driven Representation Learning for Robotics* (**Voltron**). RSS 2023. [arXiv:2302.12766](https://arxiv.org/abs/2302.12766).
- Tete Xiao, Ilija Radosavovic, Trevor Darrell, Jitendra Malik. *Masked Visual Pre-training for Motor Control* (**MVP**). 2022. [arXiv:2203.06173](https://arxiv.org/abs/2203.06173).

### Comparative studies

- Simone Parisi, Aravind Rajeswaran, Senthil Purushwalkam, Abhinav Gupta. *The (Un)Surprising Effectiveness of Pre-Trained Vision Models for Control*. ICML 2022. [arXiv:2203.03580](https://arxiv.org/abs/2203.03580). Comparison of ImageNet / MoCo / etc. for control.
- Sudeep Dasari, Mohan Kumar Srirama, Unnat Jain, Abhinav Gupta. *An Unbiased Look at Datasets for Visuo-Motor Pre-Training*. CoRL 2023. [arXiv:2310.09289](https://arxiv.org/abs/2310.09289). Side-by-side comparison of R3M, VIP, MVP on downstream IL.

### CV-peer-track overlap

- Alexander Khazatsky et al. DROID (chapter 06) — one of the primary datasets robotics-side encoders are evaluated against.
- Open X-Embodiment (chapter 06) — cross-embodiment reference the encoder grid must support.
- `computer-vision-engineer-learning` (peer track, level 40) — backbone portfolio authority.

## The two concerns that determine encoder choice

The encoder decision has two orthogonal axes.

### Concern 1 — Pre-training objective

**Internet-scale self-supervised** — DINOv2, SigLIP.

- Pre-trained on web-scale image corpora, zero robotics bias.
- Strong zero-shot generalisation across backgrounds, lighting, novel objects.
- Weak on *motion-aware* structure — these models have never seen video sequences of robot arms.

**Robotics-video self-supervised** — R3M, VIP, Voltron, MVP.

- Pre-trained on egocentric / robotics video (Ego4D, DROID, Kitchen Tasks) with objectives aimed at temporal consistency and value-implicit structure.
- Strong on manipulation-adjacent inductive bias — the features already encode "what moves when the gripper closes."
- Weaker on arbitrary novel-domain generalisation than DINOv2 / SigLIP.
- Smaller models than the internet-scale encoders (ViT-S / ViT-B typical).

The pre-training-objective choice is a **task-family** decision: tasks dominated by novel-scene generalisation lean on DINOv2 / SigLIP; tasks dominated by fine motion on familiar scenes lean on R3M / VIP / Voltron / MVP.

### Concern 2 — Integration mode

Three sub-choices here.

**Integration A — Frozen vs fine-tuned.**

- **Frozen**: load pretrained weights, forward-only, cheap, no risk of destroying pre-training. Default for small demo budgets (< 500).
- **Fine-tuned**: let the encoder learn task-specific adaptation; needs larger demo budgets (> 1000) to avoid destroying the pretraining. Diffusion Policy / ACT papers' default on their task sizes.
- **Partial fine-tune (PEFT)**: LoRA adapter on the encoder; lets a 300 M-parameter encoder be adapted with a 1 % parameter cost. This is the `fine-tuning-engineer` peer's PEFT territory; the IL recipe cites it and uses their adapter output.

**Integration B — Patch tokens vs pooled feature.**

- **Pooled (`[CLS]` or GAP)**: one vector per image per camera. Smaller downstream head; faster inference. Loses spatial detail.
- **Patch tokens**: a sequence of ~196 tokens per image (ViT-B/16 at 224² gives 14×14 tokens). Needed for cross-attention-based policy heads (transformer-based Diffusion Policy, VLA backbones in mod-108).

**Integration C — Multi-camera fusion.**

- **Early fusion**: encode each camera independently, concatenate tokens, pass to the policy. Standard pattern.
- **Shared-encoder**: one encoder processes all cameras with a positional embedding per camera. Cheaper; some published ablations show no quality loss.
- **Late fusion**: encode each camera, pool each independently, concatenate vectors. Used in BC and CNN-based Diffusion Policy.

## The six encoders in one page

### DINOv2

- **Pre-training.** Self-supervised distillation on LVD-142M (web-scale, deduplicated).
- **Architecture.** ViT-S / B / L / g (21M–1.1B params).
- **Strengths for robotics.** Strong patch-level representations; the features transfer to dense prediction (depth, segmentation) *for free*; excellent zero-shot OOD on novel scenes.
- **Use for.** Generalist visuomotor policies, long-term pre-training substrate, VLA backbones (mod-108). The CV-peer's typical default for the organisation's encoder portfolio.
- **Integration default.** Frozen or LoRA-adapted; patch tokens; multi-camera independent encoding.
- **Downsides.** No motion bias; slightly heavier inference than ResNet-18.

### SigLIP

- **Pre-training.** Image–text contrastive with a sigmoid loss (replaces CLIP's softmax).
- **Architecture.** ViT-B / L / So400m (90M–400M params).
- **Strengths for robotics.** Strong language-alignment — the feature space is semantically meaningful. Fast fine-tuning; cheaper than full CLIP.
- **Use for.** Language-conditioned visuomotor policies; VLA backbones (mod-108). Primary choice when the task is naturally described with language.
- **Integration default.** Frozen; pooled or patch tokens; often paired with a language-token stream.
- **Downsides.** Trained on image-caption pairs; motion-aware structure is weaker than robotics-video encoders.

### R3M

- **Pre-training.** Ego4D (first-person human video), time-contrastive + language-aligned objectives.
- **Architecture.** ResNet-18 / 34 / 50.
- **Strengths for robotics.** First encoder with an explicit "robotics" objective; still a reasonable choice for smaller-scale projects.
- **Use for.** Small-dataset IL where a strong motion bias helps (< 100 demos per task).
- **Integration default.** Frozen; pooled feature; multi-camera independent.
- **Downsides.** ResNet-era architecture; weaker OOD generalisation than DINOv2 on novel scenes. Dasari et al. CoRL 2023 report that some newer encoders have overtaken it on some benchmarks; keep R3M as a baseline, not a default, in 2026.

### VIP (Value-Implicit Pre-training)

- **Pre-training.** Ego4D + value-implicit objective (learned goal-conditioned value function from human videos).
- **Architecture.** ResNet-50 or ViT-B.
- **Strengths.** Learned reward / value signal from the encoder — useful for reward shaping *and* IL representation.
- **Use for.** Tasks where a value-implicit reward is needed (small demo budget + optional reward-based fine-tuning).
- **Integration default.** Frozen; pooled feature.
- **Downsides.** The value-implicit objective is less useful on large-demo-budget IL; R3M / DINOv2 may be cheaper defaults.

### Voltron

- **Pre-training.** Ego4D with a language-driven representation objective. Adds explicit alignment between video frames and natural-language descriptions.
- **Architecture.** ViT-S / B.
- **Strengths.** Language-aware robotics features — well-suited to multi-task / language-conditioned IL.
- **Use for.** Multi-task language-conditioned IL where the demo budget per task is small.
- **Integration default.** Frozen; patch tokens; language-conditioned cross-attention.
- **Downsides.** Pre-training data is Ego4D-biased (kitchens, homes); less useful on industrial / warehouse domains.

### MVP (Masked Visual Pre-training for Motor Control)

- **Pre-training.** Masked autoencoder on human / robotics video.
- **Architecture.** ViT-B.
- **Strengths.** Dense features from masked reconstruction; strong on tasks with heavy occlusion.
- **Use for.** Tasks with significant occlusion (gripper occludes target; object partially hidden).
- **Integration default.** Frozen; patch tokens.
- **Downsides.** The MAE objective can produce features that are less semantically aligned than DINOv2 on OOD objects.

## The decision grid

The grid below is the staff-level default. A deviation is a design review; the deviation goes into the dataset Datasheet (chapter 07).

| Task family | Demo budget | First-choice encoder | Integration |
|---|---|---|---|
| Single-arm visuomotor, fixed scene | 50–500 | **DINOv2 ViT-S** or **R3M** | Frozen, pooled |
| Single-arm visuomotor, novel-scene generalisation | 500+ | **DINOv2 ViT-B** | Frozen, patch tokens |
| Bimanual ACT (chapter 03), ALOHA-class | 50–500 | ResNet-18 (paper default) *or* **DINOv2 ViT-S** | Fine-tuned ResNet, or frozen DINOv2 |
| Bimanual ALOHA Unleashed scaled-IL | 10 000+ | **DINOv2 ViT-B** or **SigLIP ViT-B** | Frozen or LoRA; patch tokens |
| Language-conditioned visuomotor | any | **SigLIP ViT-B** or **Voltron** | Frozen, patch + language tokens |
| Heavy occlusion (gripper-occluded tasks) | any | **MVP** or **DINOv2 ViT-B** with occlusion-aware fine-tune | Frozen, patch tokens |
| Value-implicit task (need reward signal) | small | **VIP** | Frozen, pooled |
| VLA fine-tune (mod-108) | 100 000+ | **SigLIP** or **DINOv2** | Frozen, patch tokens, paired with VLM |

Two clauses the staff standard keeps as always-true:

- **Match the deployment encoder to the training encoder exactly.** Same checkpoint hash, same input preprocessing, same output interface. "I switched to a smaller DINOv2 for inference" is a common silent-failure introduction. The deployment image pins the encoder's checkpoint hash.
- **Report encoder choice in the training run's provenance.** Chapter 07's `visual_encoder_id` key is the one that holds this; the eval contract (mod-105 ch 07) fails a checkpoint missing it.

## The CV-peer overlap artefact

The visual encoder is the one piece of the IL recipe where the robotics-ML engineer **does not act alone**. A co-authored, versioned document pins the overlap.

### What the CV peer owns

- The organisation's **backbone portfolio** — which pretrained encoders the organisation maintains (download, caching, version-pin infrastructure).
- The **evaluation harness** for encoders on CV-shape benchmarks (ImageNet, COCO, ADE20K, etc.). This is how the portfolio stays current.
- The **engineering cost model** — latency / memory / throughput per encoder on the production deployment hardware.

### What the robotics-ML engineer owns

- The **robotics evaluation harness** — DROID, BridgeData, LIBERO, COLOSSEUM success-rate comparisons when an encoder is swapped.
- The **decision grid** in this chapter.
- The **integration-mode defaults** — frozen vs fine-tuned, patch vs pooled, multi-camera fusion pattern.
- The **in-house benchmark sweep** that is run whenever a new encoder enters the portfolio — the sweep decides whether it enters the decision grid above.

### The co-authored artefact (template)

A one-page document, in the repo alongside the IL-recipe standard (chapter 09), signed by both engineers.

```markdown
# Robotics-IL Visual-Encoder Standard — v<n>

## Portfolio (maintained by the CV peer)
- DINOv2 ViT-S, ViT-B, ViT-L — <hash>
- SigLIP ViT-B — <hash>
- R3M ResNet-50 — <hash>
- VIP ViT-B — <hash>
- Voltron ViT-S — <hash>
- MVP ViT-B — <hash>

## Decision grid (maintained by the robotics-ML engineer)
<the table from this chapter, adapted to the team's task families>

## Entry-into-grid criteria
- Pass CV portfolio criteria (CV-peer sign-off).
- Pass the robotics eval harness: must not regress by more than 3 pp on any task family in the grid.
- Datasheet filled in: pre-training data, objective, licence, params, input preprocessing.

## Change log
- 2026-07-01: SigLIP ViT-B added for language-conditioned tasks (regression on non-language tasks: none).
- 2026-10-01: DINOv2 ViT-B replaces ViT-S as default for novel-scene generalisation.
- 2026-11-15: ResNet-18 removed from grid; kept available for legacy reproducibility.
```

Both engineers sign; neither engineer swaps encoders on a production policy without the artefact being updated. Chapter 09's IL-recipe standard references this artefact as a required co-signature.

## Common bugs the engineer debugs quarterly

- **"Trained with fine-tuned encoder; deployed with frozen (or different) encoder weights."** The training image and the deployment image reference different checkpoint hashes. Fix: the `visual_encoder_id` provenance key must match between training and deployment; CI blocks the mismatch.
- **"Trained on patch tokens but the policy head expects pooled features."** Interface drift when upgrading the policy head. Fix: a `policy.input_spec` contract on the head that the encoder's output is asserted against at training start.
- **"Policy improves on Push-T benchmark when encoder is swapped; regresses on the real robot."** The encoder was benchmarked only on CV-shape metrics; the robotics eval harness was not re-run. Fix: entry-into-grid criteria require both evals.
- **"DINOv2 produces features that are robust to lighting; policy still fails under warehouse LEDs."** Encoder is robust; the rest of the input pipeline isn't (exposure, resize, crop). Audit the full observation pipeline, not just the encoder.
- **"Multi-camera fusion accidentally dropped a camera stream."** A refactor removed a camera from the encoder input; the dataset still has the stream. Fix: observation-shape assertions on each training run; the Datasheet's camera list is the source of truth.
- **"LoRA-adapted encoder diverges when training resumes from checkpoint."** Adapter-weight storage separate from the base encoder; a reload mismatched versions. Fix: the `fine-tuning-engineer` peer's PEFT contract — bundle base + adapter + merge recipe in one artefact.

## Summary

- The **six visual encoders** a staff engineer defends by name are **DINOv2, SigLIP, R3M, VIP, Voltron, MVP**. DINOv2 and SigLIP are the 2026 defaults for most robotics IL; R3M / VIP / Voltron / MVP keep niches for small-data, language-conditioned, occlusion-heavy, and value-implicit settings.
- The **two concerns** are **pre-training objective** (internet-scale self-supervised vs robotics-video self-supervised) and **integration mode** (frozen vs fine-tuned, patch vs pooled, multi-camera fusion pattern).
- The **decision grid** maps (task family × demo budget) to encoder + integration mode. Deviations are design reviews and travel in the dataset Datasheet (chapter 07).
- The **CV-peer overlap artefact** is a co-authored, signed, versioned document that pins who owns what: the CV peer maintains the backbone portfolio; the robotics-ML engineer maintains the decision grid and the robotics eval harness.
- Common bugs are **train/deploy encoder mismatch**, **interface drift**, **CV-metric-only benchmarking**, and **adapter-reload mismatch**. Provenance keys and contract assertions block most of them.

Chapter 09 pins the **staff-level IL-recipe standard** — how all of this comes together as an organisation-wide choice, and the hand-off to the `fine-tuning-engineer` peer for deep post-training.
