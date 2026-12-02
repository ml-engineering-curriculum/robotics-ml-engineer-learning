# RT-1, RT-2, and the Open X-Embodiment / RT-X Foundational Read

## Motivation

Every open VLA family the module compares in chapters 03–06 — OpenVLA, Octo, π₀, GR00T N1, RDT-1B — traces its recipe back to three Google-and-collaborators papers published between late 2022 and late 2023: **RT-1** (Robotics Transformer 1), **RT-2** (Robotics Transformer 2), and the **Open X-Embodiment / RT-X** cross-institution collaboration. Reading those three papers at engineer depth is non-negotiable for the staff robotics-ML engineer. They define the vocabulary (action tokenisation, discretisation bin count, task token, image token stream, cross-embodiment transfer) the open models inherit, they reveal the design decisions the later open models either copy or deliberately break from, and they establish the benchmark distribution against which OpenVLA and the rest are measured.

This chapter is not a replacement for the papers — it is a *reading pointer* that calls out the specific sections, tables, and ablations the engineer should study, framed by the decisions the rest of the module makes. The paired exercise-01 is the active reading guide; this chapter supplies the context.

## Learning objectives

- Name the **three model shapes** the papers establish — RT-1's EfficientNet + Transformer + discretised action head; RT-2's VLM-co-fine-tune (PaLI-X / PaLM-E) + action-as-extra-token; RT-X's shared-embodiment RT-1/RT-2 retraining on the OXE corpus — and the lineage each 2024 open VLA draws from.
- Name the **two key design decisions** every subsequent VLA inherits or breaks from — action-space tokenisation (256 bins per action dim is the RT-1/RT-2 default) and the chunk size (RT-1 single-step; RT-2 single-step; π₀/Octo multi-step action chunks of 8–50).
- Name the **three generalisation claims** RT-2 is famous for — chain-of-thought reasoning on robot tasks, symbol-grounding on novel objects, and emergent semantic generalisation — and the evidence for each in the paper's eval.
- State the **Open X-Embodiment corpus** structure — 22 embodiments, ~1 M trajectories, 60 datasets as of the v1 release — and the embodiment slices that matter for your deployment surface.
- State the **three limits** RT-2 explicitly declines to solve that later open VLAs tackle — open-weights, flow-matching / diffusion action heads, dexterous bimanual.
- Produce the one-page foundational-read summary the engineer cites at design review as "I have read RT-1, RT-2, and RT-X at depth."

## Reading pointers

### Primary papers

- Anthony Brohan, Noah Brown, Justice Carbajal, et al. *RT-1: Robotics Transformer for Real-World Control at Scale*. RSS 2023. [arXiv:2212.06817](https://arxiv.org/abs/2212.06817). [robotics-transformer.github.io](https://robotics-transformer.github.io/).
- Anthony Brohan, Noah Brown, Justice Carbajal, et al. *RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control*. CoRL 2023. [arXiv:2307.15818](https://arxiv.org/abs/2307.15818). [robotics-transformer2.github.io](https://robotics-transformer2.github.io/).
- Open X-Embodiment Collaboration. *Open X-Embodiment: Robotic Learning Datasets and RT-X Models*. ICRA 2024. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864). [robotics-transformer-x.github.io](https://robotics-transformer-x.github.io/).

### Background the reading assumes

- Jean-Baptiste Alayrac et al. *Flamingo: a Visual Language Model for Few-Shot Learning*. NeurIPS 2022. [arXiv:2204.14198](https://arxiv.org/abs/2204.14198). The VLM paradigm RT-2 adapts.
- Danny Driess et al. *PaLM-E: An Embodied Multimodal Language Model*. ICML 2023. [arXiv:2303.03378](https://arxiv.org/abs/2303.03378). The embodied-VLM predecessor that RT-2 builds on in one of its backbones.
- Xi Chen et al. *PaLI-X: On Scaling up a Multilingual Vision and Language Model*. [arXiv:2305.18565](https://arxiv.org/abs/2305.18565). RT-2's larger backbone.
- Mingxing Tan, Quoc V. Le. *EfficientNet: Rethinking Model Scaling for CNNs*. ICML 2019. [arXiv:1905.11946](https://arxiv.org/abs/1905.11946). RT-1's visual backbone family.
- Michael S. Ryoo et al. *TokenLearner: Adaptive Space-Time Tokenization for Videos*. NeurIPS 2021. [arXiv:2106.11297](https://arxiv.org/abs/2106.11297). RT-1's token-compression trick.

### Later papers the chapter 03–06 recipes draw from, cited here for the lineage

- OpenVLA, Octo, π₀, GR00T N1, RDT-1B — each of their papers has a "related work" section that cites RT-1 / RT-2 / RT-X; reading the section of each is a cheap second pass on the foundational read.

## RT-1 (2022) — the transformer baseline

### What RT-1 is

A single transformer policy that maps `(image_history_6, instruction_text) → action_7_dim_at_t` for 744 task families on 13 robot manipulators, trained on 130k teleoperator demonstrations collected over 17 months.

The network:

- **Vision tower** — EfficientNet-B3 pre-trained on ImageNet. Image history of 6 frames → feature tensor.
- **Language tower** — Universal Sentence Encoder encoding the instruction; FiLM-conditioned into the vision tower so the vision features are instruction-aware.
- **Token learner** — adaptive token compression from the FiLM-conditioned vision features to 48 tokens per frame × 6 frames = 288 tokens.
- **Transformer decoder** — 8-layer decoder-only transformer over the 288 tokens.
- **Action head** — 11-dim action (7 arm + 3 base + 1 mode switch), each dim discretised into 256 bins. Output is one token per action dimension per inference step.

Model size: 35 M parameters. Inference at 3 Hz on a single TPU V3 (or equivalent).

### What to read in the paper

- **§3 Model.** The architecture diagram and the three-stream input description. The 256-bin discretisation is the "action tokenisation" the rest of the module inherits.
- **§4 Data.** The 130k-demo, 744-task dataset breakdown. The task coverage is heavier on pick-and-place than on anything else; the imbalance predicts downstream VLA generalisation shape.
- **§5.1 Generalization.** Novel-object, novel-distractor, novel-background slices. The gap between seen and unseen conditions in this table is the baseline every VLA paper tries to close.
- **§5.2 Long-horizon.** SayCan-composed long-horizon result: RT-1 as the low-level executor under a SayCan high-level planner. This is the first published instance of the chapter-08 composition recipe.
- **§5.4 Cross-embodiment.** The pilot cross-embodiment experiment on Kuka IIWA data. Small-scale but establishes the shape of what Open X-Embodiment would scale to.

### What to take away

- **Action tokenisation works.** Discretising continuous actions into per-dimension tokens lets you reuse the transformer-decoder autoregressive machinery; the quality loss is small.
- **FiLM-conditioned vision is the instruction-fusion trick.** Instruction injection at vision-tower depth, not just at the decoder, is what makes the model instruction-aware rather than instruction-ignorant.
- **Scale matters.** The generalisation table's slope with dataset size is the first evidence that robot policies, like LLMs, scale with data; RT-2 cashes in on that.
- **The model is small by 2026 standards** (35 M params). The jump to 7 B in RT-2 / OpenVLA is the headline change.

## RT-2 (2023) — the VLM-co-fine-tune breakthrough

### What RT-2 is

**Co-fine-tune a large pretrained VLM** (PaLI-X at 55 B params or PaLM-E at 12 B params) **on web-scale VQA + robot trajectory data simultaneously**, representing actions as additional tokens in the VLM's vocabulary. The resulting model answers "what action should the robot take?" the same way it answers "what is in this image?" — with an autoregressive token prediction.

The key tricks:

- **Action as token.** Each of 8 action dimensions is discretised to 256 bins; each bin is mapped to one of the least-used tokens in the VLM's vocabulary (e.g. German umlauts, rare Unicode). The VLM is co-fine-tuned to predict those tokens on robot data while continuing VQA training to preserve web knowledge.
- **Chain-of-thought at inference.** For a non-trivial subset of eval tasks, RT-2 is prompted to first emit a short natural-language reasoning trace ("I see a hammer and three objects; the task is to pick up what I could use for a nail, so I pick the hammer") then the action tokens. The reasoning trace improves semantic-generalisation success rates.
- **Co-fine-tune, not fine-tune-then-finetune.** Robot data is mixed into the VLM's training batch, not sequentially trained after VQA. This is the detail every open-weights recipe either faithfully copies (OpenVLA keeps VQA in the mix) or drops (π₀'s PaliGemma start plus robot-only post-training is the clean split).

### What to read in the paper

- **§3.1 Architecture.** The co-fine-tune diagram and the token-mapping scheme. Note the specific choice of "rare tokens" — this detail matters because it affects downstream tokeniser choice in open reproductions.
- **§4.1 Generalization eval.** The paper's famous eval table: novel objects, novel backgrounds, novel instructions. RT-2 beats RT-1 by 20+ percentage points on novel conditions; that delta is the main argument for scaling to VLM-size models.
- **§4.2 Emergent capabilities.** The three claims: chain-of-thought reasoning, symbol grounding on new objects, mathematical and geometric reasoning. Read the examples critically — the sample size is small; these claims are *existence proofs* on cherry-picked tasks, not benchmark averages.
- **§4.3 RT-2 + SayCan.** The long-horizon composition updated from RT-1; SayCan with RT-2 is more robust than SayCan with RT-1.
- **§5 Limitations.** Latency (1–3 Hz at inference on TPU), closed-weights, no bimanual, no dexterous hand, and the dependence on PaLI-X / PaLM-E as closed backbones.

### What to take away

- **VLM pretraining transfers to robotics.** The semantic knowledge PaLI-X and PaLM-E carry — object categories, geometric reasoning, physical common-sense — survives the co-fine-tune and shows up as better generalisation.
- **Token-as-action is the recipe to beat.** OpenVLA faithfully inherits this; π₀ breaks from it (flow-matching continuous actions); Octo offers both. The choice matters for action smoothness (chapter 04 is explicit).
- **Chain-of-thought is a hypothesis, not a settled technique.** RT-2's examples are suggestive; the 2024 open-reproduction attempts find smaller, mixed effects. Treat CoT on robot tasks as an active research area, not a production recipe.
- **RT-2 is unreproducible as-is.** PaLI-X is closed. OpenVLA is the "RT-2 you can actually run."

## Open X-Embodiment + RT-X (2023) — the cross-embodiment corpus

### What Open X-Embodiment is

A collaborative corpus pooled across 34 institutions (21 publishing in v1) spanning 22 robot embodiments: single-arm Franka Panda, dual-arm bimanual, mobile manipulators, Google RT-1 robot, UR5, Kuka IIWA, Allegro hand, and more. **~1 M trajectories, ~60 datasets** as of the v1 release. Each trajectory has synchronised images + actions + instruction + proprio.

The RT-X paper trained **RT-1-X** (RT-1 architecture) and **RT-2-X** (RT-2 architecture) on the pooled corpus; the result is better-than-per-dataset baselines on held-out embodiments.

### What to read in the paper

- **§3 Dataset.** The embodiment table and the dataset list. For each deployment surface, identify which datasets in OXE match your embodiment class (chapter 03's fine-tune exercise picks a subset of OXE for pretraining).
- **§4.1 Positive transfer.** The table showing RT-1-X outperforming per-dataset baselines on held-out tasks. The positive-transfer claim is the central evidence for cross-embodiment pretraining.
- **§4.2 Emergent skills.** RT-2-X on novel embodiments — e.g. the Kuka trained RT-2-X showing capability on a Google robot task without Google-robot data.
- **§5 Open resources.** The GitHub, the dataset viewer, the pre-trained checkpoints. OXE is the data substrate chapter 03's fine-tune exercise builds on.

### What to take away

- **Cross-embodiment pretraining is positive-sum.** The pooled corpus trains a better per-dataset model than the per-dataset-alone baselines. This is the empirical claim every open VLA takes as given.
- **The embodiment coverage is broad but shallow.** Many datasets are < 10k trajectories. For a serious fine-tune, your embodiment slice may be only 2–5 % of the corpus — plan the fine-tune accordingly.
- **The corpus is versioned and growing.** OXE v1 is not the final version; the DROID dataset (chapter 06 of mod-106) joined after v1; RoboCasa and others followed. Pin the OXE revision in any fine-tune's dataset provenance.
- **OXE is the common denominator the module standardises on.** Every open VLA pretrains on some slice of OXE. The chapter 09 eval plan requires an OXE-held-out slice for cross-embodiment generalisation measurement.

## The three design decisions the module tracks

These are the knobs every chapter 03–06 recipe is a specific choice on. Reading RT-1 / RT-2 / RT-X is reading the starting values of the knobs.

### Knob 1 — Action-space tokenisation

- **256-bin uniform discretisation per action dimension.** The RT-1 / RT-2 default. Simple; forces action smoothing to live in a post-processing low-pass filter; limits action bandwidth to 8 bits per dim per inference step.
- **Continuous action regression.** Octo's default head. Smooth; needs an explicit smoothing-vs-expressiveness trade-off in the loss.
- **Diffusion action head.** RDT-1B's default. Handles multi-modal action distributions but costs sampling time at inference.
- **Flow-matching action head.** π₀'s default. Faster than diffusion at comparable quality.

### Knob 2 — Action chunking

- **Single-step.** RT-1 / RT-2 default. Low latency per step; re-plans every step; action-smoothness is the post-processing filter's problem.
- **Chunked action (8–50 steps).** ACT / Octo / π₀ default. Higher per-inference latency but amortised across a chunk; much smoother actions out of the box; standard in 2026 open VLAs.

### Knob 3 — Backbone

- **From-scratch transformer.** RT-1's choice; Octo inherits.
- **Pretrained VLM co-fine-tune.** RT-2 and OpenVLA's choice.
- **Pretrained VLM post-training.** π₀ (PaliGemma) and GR00T N1's choice.
- **From-scratch diffusion with vision tower.** RDT-1B's choice.

The knob values determine the trade-off per surface. The chapter 03–06 walk-throughs make the choice explicit per family; the rubric in chapter 01 picks a family per surface.

## What RT-2 explicitly declined to solve

The RT-2 limitations §5 is a reading list for the rest of this module:

- **Open-weights.** RT-2 is closed; OpenVLA (chapter 03) solves this.
- **Bimanual.** RT-2 is single-arm; RDT-1B (chapter 06), π₀ (chapter 05), ALOHA Unleashed (mod-106) tackle bimanual.
- **Dexterous hand.** RT-2 is parallel-jaw gripper; RDT-1B's bimanual pretrain covers some multi-finger data; the surface remains thin in 2026.
- **High-frequency control.** RT-2 inference is 1–3 Hz; π₀'s flow-matching head targets 10–50 Hz.
- **Humanoid.** RT-2 does not touch bipedal; GR00T N1 (chapter 06) is the humanoid-surface response.
- **Continuous (non-tokenised) action.** Octo, π₀, RDT-1B all break this constraint.

Every one of those unaddressed limitations is a chapter in this module.

## The one-page foundational-read summary

The deliverable the engineer produces after exercise-01. A single page that:

1. **States the three models** in two sentences each. (Not the architecture diagrams; the one claim and the one design decision of each.)
2. **Names the three design knobs** (tokenisation, chunking, backbone) and the RT-1 / RT-2 / RT-X value of each.
3. **Names the three generalisation claims** of RT-2 and the strength of evidence per claim (small-sample existence proof vs benchmark average).
4. **Names the OXE corpus shape** (22 embodiments, ~1 M trajectories, 60 datasets) and the engineer's deployment-surface slice.
5. **Names the three RT-2 limitations** chapters 03–06 address.
6. **Lists the three ablations** the engineer specifically understood and could defend at a design review.

This one-pager is the artefact the rest of the module stands on. Every subsequent chapter assumes the engineer has written it.

## Common bugs the engineer debugs quarterly (from the foundational-read lens)

- **"I read RT-2 but keep conflating it with OpenVLA."** They share the architecture pattern; they differ on backbone (PaLI-X vs Llama-2 + Prismatic VLM), scale (55 B vs 7 B), and openness (closed vs open). Exercise-01 forces you to distinguish them explicitly.
- **"I quoted RT-2's emergent-capabilities numbers in a design review; a reviewer called them cherry-picked."** The reviewer was right — RT-2's chain-of-thought and symbol-grounding evidence is on small, curated eval slices. Treat them as hypotheses to test, not benchmarks to cite.
- **"I pretrained on 'all of OXE' and got worse than per-dataset."** OXE is heterogeneous; naive pooling is often worse than a filtered slice tailored to your deployment surface. Chapter 03's fine-tune exercise is explicit about the subset-selection discipline.
- **"The model trained on OXE outputs discrete tokens my robot cannot execute."** Action-space discretisation in RT-1 / RT-2 is 256 bins per dim; a 6-DoF arm at 10 Hz is 60 symbols per second. Your low-level controller needs an action-interpolation layer. Chapter 03's deployment section walks this.
- **"We re-ran RT-X's cross-embodiment transfer claim and got no transfer."** Positive transfer is sensitive to embodiment proximity — a Kuka-to-Franka transfer is easy, a mobile-manipulation-to-dexterous-hand transfer is near-zero. Read §4.1 carefully for the specific pairs the paper tested.

## Summary

- **RT-1** is the transformer baseline — EfficientNet + Universal Sentence Encoder + FiLM + TokenLearner + decoder + discretised actions. Small (35 M), 3 Hz, 744 tasks, 13 robots.
- **RT-2** is the VLM co-fine-tune — PaLI-X or PaLM-E as the backbone, actions-as-rare-tokens, chain-of-thought at inference, closed-weights, 1–3 Hz. The jump to 7B+ sized models and the claim that VLM pretraining transfers to robotics.
- **Open X-Embodiment + RT-X** is the pooled cross-embodiment corpus — 22 embodiments, ~1 M trajectories, ~60 datasets — and the retrainings (RT-1-X, RT-2-X) that show positive cross-embodiment transfer.
- The **three design knobs** (tokenisation, chunking, backbone) have RT-1 / RT-2 values the module tracks against chapters 03–06.
- **RT-2's limitations §5** is a reading list for the rest of the module: open-weights (ch 03), chunking + flow-matching (ch 04, 05), bimanual + dexterous (ch 05, 06), humanoid (ch 06), continuous action (ch 04–06).
- The engineer produces a **one-page foundational-read summary** as the artefact of exercise-01; every subsequent chapter assumes the engineer wrote it.

Chapter 03 walks the OpenVLA fine-tune recipe on a subset of OXE — the first hands-on recipe the module ships.
