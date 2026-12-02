# exercise-02: OpenVLA Fine-Tune on a Subset of Open X-Embodiment

**Estimated effort:** 10 hours

## Objective

Ship a **working OpenVLA fine-tune** on a filtered subset of Open X-Embodiment, evaluate it with the chapter 09 eval plan, and produce the fine-tune provenance artefacts chapter 10's standard requires. This is the module's headline hands-on deliverable — the "ship a VLA fine-tune that generalises to a new embodiment" learning objective.

You are **not** training OpenVLA from scratch and you are **not** chasing state-of-the-art numbers. You are completing the full loop — subset selection, preprocessing, fine-tune, eval, report — so that when a new deployment arrives in production, you can run this loop on new data without re-reading chapter 03.

## Prerequisites

- Chapter 03 of this module (mandatory) and chapter 02 for the OXE background.
- Chapter 07 for the encoder decision; chapter 09 for the eval plan.
- A Linux workstation with a CUDA-capable NVIDIA GPU: ≥ 24 GB VRAM for LoRA; multi-GPU access (≥ 8 × A100 80 GB locally or on a cluster) for a full fine-tune.
- Python 3.10+ with a clean environment.
- A Hugging Face account; agreement to the OpenVLA license.
- A Weights & Biases account; create a project `robotics-ml-mod-108`.
- Working install of `openvla` ([github.com/openvla/openvla](https://github.com/openvla/openvla)), `transformers`, `peft`, `bitsandbytes`, `accelerate`, `rlds`, `tensorflow`, `wandb`.
- Optional but recommended: access to a real or simulated robot for deployment validation (LeRobot's simulated ALOHA, Isaac Lab, or a Franka in sim/real).

## Problem statement

### Part A — Pick the OXE subset

Pick a **target deployment surface** and defend an OXE subset for it. The three recommended surface options (pick one):

1. **Single-arm Franka manipulation** (easiest).
2. **Mobile Stretch household manipulation** (moderate difficulty).
3. **Bimanual table-top manipulation** (harder; smaller OXE slice).

For your chosen surface:

- Produce `oxe-subset-manifest.md` listing the specific OXE dataset IDs + revisions you will pretrain / fine-tune on.
- Defend the selection with one paragraph: what's in / what's out / why.
- Estimate total trajectory count and total disk size.

### Part B — Preprocess

Using the published `openvla` scripts (or an equivalent LeRobot bridge):

1. Download the OXE subset using the `dlimp` / `rlds_dataset_builder` path the repo's README specifies.
2. Resample every trajectory to 10 Hz (OpenVLA's convention).
3. Compute per-dim action normalisation (1st / 99th percentile) over your subset.
4. Package as RLDS (or convert to LeRobot format via the published bridge).
5. Fill a `datasheet.md` for the fine-tune corpus (mod-106 ch 07's template).

### Part C — Fine-tune

Two recipes (pick one; do both as stretch):

**Recipe C1 — LoRA fine-tune (default; single-GPU)**

- Load the OpenVLA-7B base from the Hugging Face Hub.
- Configure LoRA with rank 32 on the Llama attention projections; freeze vision towers.
- Train for 50k steps with the chapter 03 config (AdamW, cosine schedule, peak LR `2e-5`, bf16, batch size 32, gradient accumulation as needed).
- Checkpoint every 5k steps; eval every 10k steps on a held-out slice.
- Log to W&B with all chapter-10 provenance keys (`family`, `pretrain_revision`, `encoder_id`, `dataset_repo_id`, `dataset_revision`, `oxe_subset_hash`, `fine_tune_recipe=lora_r32`, `seed`, `hardware`).

**Recipe C2 — Full fine-tune (multi-GPU; cluster-only)**

- Same base; full fine-tune on 8 × A100 80 GB (or your cluster's equivalent).
- Chapter 03 config; 150k steps.
- Same provenance logging; `fine_tune_recipe=full`.

### Part D — Evaluate

Run the **chapter 09 eval plan** at its minimum viable scope:

1. **In-distribution eval** — pick 10 tasks from LIBERO (or your subset's natural eval), run ≥ 50 trials per task, compute per-task success rate + Wilson CI, aggregate IQM + 95 % stratified bootstrap CI via `rliable`.
2. **Cross-embodiment eval** — pick one embodiment from OXE that is **not** in your fine-tune subset but is close to it; eval ≥ 30 trials per task. Report in-distribution vs held-out gap.
3. **Grounding eval** — author a small grounding scene set (≥ 5 scenes, each with ≥ 2 distractors sharing an attribute with the target) and evaluate ≥ 50 trials per scene. Report grounding rate + Wilson CI; confusion matrix.
4. **Constraint-violation sanity** — run ≥ 100 trials on one or two stress-test scenes (close-to-edge workspace, cluttered). Report per-dimension violation rate.

The hallucination eval is a stretch goal in this exercise; chapter 09's full standard is covered by exercise-08.

### Part E — Author the eval report

Produce `openvla-ft-eval-report.md` using chapter 09's one-page template. Fill every section. Link to the W&B run; link to the dataset revision; link to the Hugging Face checkpoint upload.

Upload the fine-tuned checkpoint (LoRA adapters only or merged; your choice) to a Hugging Face organisation repo or your personal account. Pin the revision in the report.

### Part F — Deployment plumbing contract

Author `deployment-plumbing.md` that specifies:

- The action-decoding convention (delta end-effector pose + absolute gripper).
- The action-interpolation layer (Ruckig / low-pass / linear) you would deploy.
- The camera order (primary + wrist or equivalent).
- The instruction-framing convention.
- The latency budget and the base controller's target rate.

This document is the artefact chapter 10's standard requires the engineer to hand to the deployment / robotics-infra team.

## Requirements

- OXE subset manifest documents dataset IDs + revisions + rationale.
- Dataset preprocessed; Datasheet filled.
- Fine-tune run completed; checkpoint reachable (Hugging Face, S3, or org registry).
- W&B run tagged with all chapter-10 provenance keys.
- Eval report completed with all four eval sections (in-distribution, cross-embodiment, grounding, constraint-violation sanity).
- Deployment plumbing contract documented.
- Reproducibility: another engineer could re-run your fine-tune from your config + dataset-revision pin + eval harness without additional explanation.

## Starter guidance

- **Start with LoRA.** Full fine-tune is a cluster-only recipe; LoRA is your default. Switch to full only if LoRA plateaus clearly below your target.
- **Pin OXE dataset revisions early.** OXE datasets are updated post-publication; a revision-pin in the manifest avoids silent drift.
- **Expect the first run to fail.** Common first-run failures: tokeniser-vocab not saved, action-normalisation mismatch, camera-ordering mismatch at eval time. Chapter 03's eight-failure-mode list is your debug checklist.
- **The eval harness is the hard part, not the fine-tune.** The training loop is straightforward; getting the grounding and cross-embodiment eval set up correctly takes the most careful thinking.
- **Do not cheat on the deployment-mirror slice.** The point of this exercise is to produce an eval you can defend as "this predicts deployment." A LIBERO-only eval misses that bar.
- **Common pitfall**: forgetting to save the extended tokeniser with the fine-tuned model. The HF `tokenizer` must be saved alongside; otherwise inference silently emits garbage.
- **Memory tips**: `gradient_checkpointing=True`, `optim="adamw_8bit"` (from `bitsandbytes`), and a careful `per_device_train_batch_size × gradient_accumulation_steps` combination make LoRA fit on a single 24 GB GPU.
- **Latency tip**: run one inference end-to-end on the base model before training anything. If the base model does not run on your hardware, no fine-tune will.
- **Stretch**: if you do not have a real robot, run the deployment-plumbing step in LeRobot's simulated ALOHA or Isaac Sim. The point is to prove the plumbing works, not to deploy on hardware.

## Acceptance criteria

- [ ] `oxe-subset-manifest.md` lists dataset IDs + revisions + rationale.
- [ ] Dataset preprocessed; Datasheet filled.
- [ ] Fine-tune completed; checkpoint pushed to a reachable location.
- [ ] W&B run tagged with chapter-10 provenance keys.
- [ ] `openvla-ft-eval-report.md` filled in all sections; aggregate IQM + bootstrap CI computed via `rliable`.
- [ ] In-distribution eval has ≥ 10 tasks × ≥ 50 trials.
- [ ] Cross-embodiment eval has ≥ 30 trials on an OXE-held-out slice.
- [ ] Grounding eval has ≥ 5 scenes with distractors; grounding rate + Wilson CI reported.
- [ ] Constraint-violation sanity reports per-dim rate on ≥ 100 trials.
- [ ] `deployment-plumbing.md` names action convention, interpolation, camera order, instruction framing, latency budget.
- [ ] The whole thing is reproducible from the provenance keys alone.

## Stretch goals

- **Full fine-tune on multi-GPU.** Recipe C2 above. Compare final numbers to LoRA; explain any gap.
- **QLoRA variant.** Fine-tune with the 4-bit base + LoRA; eval against LoRA; report the drift.
- **Encoder ablation.** Re-fine-tune with SigLIP-only (drop DINOv2); compare eval numbers. Chapter 07 predicts a regression on novel scenes; measure it.
- **Chunked variant (OpenVLA-OFT).** Port the single-step base to a chunked variant; measure chunk-boundary jitter.
- **Second-embodiment zero-shot.** Pick a third embodiment not seen at pretrain or fine-tune; run eval; report. This is the generalisation-ceiling diagnostic.
- **Deploy on real hardware.** If you have a Franka or an ALOHA, run the fine-tuned model through the action-decoding + interpolation + camera plumbing on the real robot. Report latency, jitter, and success rate.
- **Hallucination eval.** Author 5–10 **infeasible** scenes (task cannot be done; object not present) and measure fabrication rate. Chapter 09 defines the metric; this stretch is the practical application.
