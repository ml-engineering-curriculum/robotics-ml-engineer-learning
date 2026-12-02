# exercise-06: Visual-Encoder Standard — DINOv2, SigLIP, R3M, VIP, Voltron, MVP

**Estimated effort:** 4 hours

## Objective

Produce the **VLA visual-encoder decision grid** (chapter 07's deliverable) for your team's deployment surfaces, with evidence from a small comparison you run yourself on a shared fine-tune task. The exercise forces you to **measure**, not just cite, the DINOv2-vs-SigLIP-vs-concat question at VLA scale; the result is the artefact you co-sign with the `computer-vision-engineer` peer and attach to the chapter-10 VLA standard.

## Prerequisites

- Chapter 07 of this module (mandatory); chapter 03 (OpenVLA) and chapter 04 (Octo) for the VLA integrations.
- Mod-106 ch 08 for the IL-scale visual-encoder standard this exercise extends.
- Linux workstation with ≥ 24 GB VRAM.
- `transformers`, `peft`, `octo` or `openvla` (one of the two), the DINOv2 and SigLIP checkpoints from the Hugging Face Hub, at least one of R3M / VIP / Voltron / MVP from its published checkpoint.
- W&B project `robotics-ml-mod-108`.

## Problem statement

### Part A — Encoder sanity-check

For each of the following encoders, load the published checkpoint and run a forward pass on a sample image:

1. **DINOv2** ViT-L/14 (`facebook/dinov2-large`).
2. **SigLIP** ViT-SO/14 (`google/siglip-so400m-patch14-384` or a convenient SigLIP variant).
3. **R3M** ViT-S/16 or ResNet-50 (from the R3M project page).
4. **VIP** ViT-S/16 (from the VIP project page).
5. **Voltron** (`vcond` or `vgen` variant).
6. **MVP** ViT-S/16 (from the MVP project page).

For each encoder:

- Print the output shape (patch count, feature dim).
- Measure per-image inference latency on your GPU.
- Save a sample of patch-token features for one image for later comparison.

Produce `encoder-sanity.md` with:

- Install + checkpoint pin per encoder.
- Output shape + latency per encoder.
- One qualitative remark on each — "DINOv2's patch tokens visually align with object boundaries"; "R3M is tiny; latency is 10× lower"; etc.

### Part B — Swap-in regression on one VLA

Pick **OpenVLA** or **Octo** (your call). Reproduce a small fine-tune (from exercise-02 or exercise-03) with each of the following encoder configurations:

1. **Baseline** — the VLA's default encoder (DINOv2+SigLIP concat for OpenVLA; SigLIP for Octo).
2. **Alt-A** — drop one side of the concat (SigLIP-only for OpenVLA; swap in DINOv2 for Octo).
3. **Alt-B** — swap in a robotics-specific encoder (R3M or VIP).

For each configuration:

- Fine-tune for 5k–10k steps on the same dataset (keep this small; the point is the encoder comparison, not the final success rate).
- Eval on an in-distribution held-out slice.
- Eval on a **novel-scene slice** (different lighting, background, or a distractor-populated scene).

Produce `encoder-swap-in-regression.md` with:

- A table: configuration × in-distribution success × novel-scene success × fine-tune wall-clock × inference latency.
- A one-paragraph conclusion: chapter 07's claim is DINOv2+SigLIP concat wins at VLA scale; does your measurement agree?

### Part C — Author the per-surface grid

Produce `vla-visual-encoder-grid.md` reproducing chapter 07's decision table, with:

- Each cell defended by a one-paragraph rationale.
- At least one cell populated by your own measurement from Part B.
- At least two cells citing published evidence (OpenVLA paper, Prismatic paper, R3M / VIP / Voltron comparative papers).
- The co-sign line at the top: "Co-authored with: <CV peer's name or placeholder>."

### Part D — Rehearse the CV-peer handshake

In `cv-peer-handshake.md`, author a 4-exchange dialogue with the `computer-vision-engineer` peer (level 40) covering:

- One request from them to you (e.g. "We want to upgrade to SigLIP 2; can you run the swap-in regression?").
- One request from you to them (e.g. "DINOv2-L is heavy; is there a smaller DINOv2 you've validated?").
- One disagreement resolved with a chapter citation (e.g. "I don't think R3M is worth maintaining." → cite chapter 07's three regimes where R3M still earns its slot).
- One "defer to v2" item.

### Part E — Cross-link to the chapter-10 standard

In `cross-link-to-standard.md`, list:

- Which section of chapter 10's VLA standard template this grid plugs into (hint: section 2 decision rubric + section 4 hyperparameter defaults + section 6e CV peer hand-off).
- Which section of mod-106 ch 08's IL standard this grid extends.
- The provenance keys (chapter 10 section 7) that must be tagged per fine-tune to make the grid auditable.

## Requirements

- All six encoders loaded and sanity-checked.
- Swap-in regression on OpenVLA or Octo with 3 encoder configurations × in-distribution + novel-scene eval.
- Per-surface grid filled with at least one measurement and two cited claims.
- CV-peer handshake dialogue with 4 substantive exchanges.
- Cross-link to chapter 10's standard documented.

## Starter guidance

- **The encoder sanity-check is quick; the swap-in regression is slow.** Budget: 1 hour for Part A, 3–4 hours for Part B, 1 hour for Parts C–E.
- **For Octo swap-ins**, the `octo` repo supports encoder swaps via config; for OpenVLA, you may need a small code patch to drop one tower.
- **Keep the fine-tune small** (5k–10k steps). The point is to see the encoder gap; longer fine-tunes dilute it.
- **The novel-scene slice is the critical signal.** On in-distribution eval, all encoders look similar; on novel-scene, DINOv2+SigLIP concat typically pulls ahead. If your measurements do not show this, review your novel-scene eval design.
- **For R3M vs VIP vs Voltron**, pick one. Doing all three is a stretch goal, not an acceptance requirement.
- **Common pitfall**: the encoder's input-image resolution. DINOv2 is pretrained at 224² and 518²; SigLIP at 224² and 384². Use the pretrained resolution the authors recommend; resizing to the wrong resolution silently degrades features.
- **Patch-token count matters** — DINOv2+SigLIP concat roughly doubles the patch tokens the VLA backbone consumes. If you OOM, drop to a smaller ViT (e.g. DINOv2-B instead of L).

## Acceptance criteria

- [ ] `encoder-sanity.md` reports shape + latency for all six encoders.
- [ ] `encoder-swap-in-regression.md` reports 3 encoder configurations × 2 eval slices with success rates and latency.
- [ ] `vla-visual-encoder-grid.md` is filled with per-surface rationale and at least one own-measurement cell.
- [ ] `cv-peer-handshake.md` has 4 substantive exchanges.
- [ ] `cross-link-to-standard.md` references chapter 10 and mod-106 ch 08.
- [ ] All fine-tune runs tagged with chapter-10 provenance keys including `encoder_id` + `encoder_revision`.

## Stretch goals

- **Full six-encoder sweep.** Run the swap-in regression with all six encoders, not three. The result is the empirical basis for the complete grid.
- **SigLIP 2 upgrade.** Compare SigLIP vs SigLIP 2 at the same integration mode. Confirm whether the VLA swap-in regression also sees the SigLIP 2 improvements.
- **Encoder-size ablation.** DINOv2-S vs B vs L at the same integration. Which size earns the extra compute?
- **Patch-resolution ablation.** 224² vs 384² vs 518². Report the latency / quality trade-off.
- **Encoder-LR ablation.** For the two-LR recipe, sweep the encoder LR (`1e-7`, `1e-6`, `1e-5`). Chapter 07 predicts a sweet spot at `1e-6`; measure it.
- **Camera-stream ablation.** OpenVLA's default is one camera; try a two-camera variant (primary + wrist). Report the generalisation gap.
- **Robotics-specific encoder slot defence.** Pick one of chapter 07's three regimes (small-model, dexterous in-hand, sim-only) and ship a measurement proving R3M or VIP earns its slot there.
