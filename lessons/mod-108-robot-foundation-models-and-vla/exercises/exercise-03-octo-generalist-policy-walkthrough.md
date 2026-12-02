# exercise-03: Octo Generalist Policy Walkthrough

**Estimated effort:** 5 hours

## Objective

Reproduce the **Octo-base fine-tune recipe** on a small dataset, run a receding-horizon chunked-action rollout, and produce the **Octo-vs-OpenVLA design-review table** (chapter 04's deliverable). The exercise gives you first-hand evidence for the chapter 04 claims — chunked continuous actions are smoother, Octo-base is 3–5× faster than OpenVLA-7B, the language flexibility is narrower — so that at your next design review you are not quoting a paper, you are quoting your own measurements.

## Prerequisites

- Chapter 04 of this module (mandatory); chapter 03 for comparison.
- Chapter 07 for the encoder decision.
- A Linux workstation with ≥ 24 GB VRAM for Octo-base; a 12–16 GB GPU is enough for Octo-small.
- Python 3.10+; working install of `octo` ([github.com/octo-models/octo](https://github.com/octo-models/octo)), `jax`, `flax`, `tensorflow`, `rlds`, `wandb`.
- Optional: a simulated environment for rollouts (LIBERO or SimplerEnv via the Octo repo's integration).

## Problem statement

### Part A — Stand up the Octo base model

1. Install the `octo` repo following the published setup.
2. Load the published `octo-base-1.5` (or current base) checkpoint from the Hugging Face hub (`rail-berkeley/octo-base-1.5`).
3. Run inference on a sample image + instruction and verify the output action chunk shape (`(chunk_length, action_dim)`).
4. Measure per-chunk inference latency on your GPU; divide by chunk length to get effective control rate.

Produce `octo-base-sanity.md` with:

- Model load + inference log.
- Observed inference latency and effective control rate.
- The action-chunk shape and action-dim confirmed.

### Part B — Fine-tune on a small dataset

Pick a small-scale dataset (the Octo repo's `aloha_sim_transfer_cube` or a comparable single-task RLDS dataset; alternatively, a small LeRobot slice converted via the bridge).

1. Configure the Octo fine-tune script with the **two-LR recipe** from chapter 04 — action head + readouts at peak LR `3e-4`, backbone at `1e-5`.
2. Fine-tune for 10k steps on a single GPU.
3. Log to W&B with the chapter 10 provenance keys (`family=octo@octo=1.5`, `fine_tune_recipe=two_lr`, `encoder_id`, `dataset_repo_id`, `dataset_revision`, `seed`, `hardware`).

Produce `octo-ft-run.md` with:

- The run config (hyperparameters, dataset, steps).
- The W&B run link.
- The final-step loss and the eval metric at the end of training.

### Part C — Rollout and the receding-horizon pattern

1. Deploy the fine-tuned Octo in a simulated rollout environment (LIBERO or SimplerEnv — the Octo repo integrates both).
2. Implement the receding-horizon chunk execution pattern from chapter 04 — execute `chunk_size / 2` steps then replan.
3. Run 50 rollouts on a single task. Record success rate + per-chunk latency.

Produce `octo-rollout.md` with:

- The receding-horizon code snippet you used.
- The 50-rollout success rate + Wilson CI.
- A chart or log showing the chunk-boundary action profile (plot `action_dim_0` over 100 steps; the chunk seams should be visible or hidden depending on whether you added a blend).

### Part D — Octo-vs-OpenVLA design-review table

Using the exercise-02 OpenVLA numbers (if you ran exercise-02) **or** published OpenVLA numbers:

Author `octo-vs-openvla-design-review.md` reproducing chapter 04's decision table with **your own measurements**:

| Axis | Octo-base (your run) | OpenVLA-7B (exercise-02 or published) | Winner |
|---|---|---|---|
| Inference latency | <ms per chunk / effective Hz> | <ms per inference / Hz> | ? |
| Memory footprint at inference | <GB> | <GB> | ? |
| Fine-tune wall-clock | <hours> | <hours> | ? |
| Success rate on the fine-tune task | <%> | <%, matched task if possible> | ? |
| Chunk-boundary jitter | <qualitative + plot> | N/A (single-step) | Octo if hidden; OpenVLA if Octo's seams are visible |

Defend the table's per-row rationale with one paragraph each.

### Part E — One language-brittleness test

- Author 5 paraphrases of the fine-tune task's instruction (e.g. "pick up the red block" → "grasp the red cube"; "lift the red object"; ...).
- Run 10 rollouts per paraphrase.
- Report which paraphrases degrade success rate noticeably.
- Repeat the same test on OpenVLA (if available) for comparison.

Produce `language-brittleness.md`.

## Requirements

- Octo-base inference confirmed on your hardware.
- Fine-tune run completed; W&B run with chapter-10 provenance keys.
- 50 rollouts on a fine-tune task with receding-horizon execution; success rate + Wilson CI.
- Design-review table filled with your measurements.
- Language-brittleness test reports paraphrase impact.

## Starter guidance

- **Octo uses JAX/Flax.** If you are a PyTorch-primary engineer, the first-time setup takes extra time; budget for it.
- **The two-LR recipe is critical.** A single-LR fine-tune often collapses either the backbone (too-high LR) or the action head (too-low LR).
- **Receding-horizon implementation**: the simplest version is a `deque` of pending actions; pop one per control step; trigger a new Octo call when the deque is half-empty.
- **Chunk-boundary blending**: linear blend between the tail of the previous chunk and the head of the new chunk for ~2–3 steps is enough to hide most seams.
- **Common pitfall**: camera-slot mismatch. Octo has a fixed slot order; confirm the fine-tune config's slot assignment matches both the dataset and the rollout environment.
- **Latency measurement**: warm up the GPU for 10 inferences before measuring; otherwise the first call includes JIT compilation.
- **If Octo-base OOMs on your GPU**, drop to Octo-small. The chapter 04 claims hold at both scales; just note the scale in your report.

## Acceptance criteria

- [ ] `octo-base-sanity.md` reports inference latency and effective control rate.
- [ ] `octo-ft-run.md` reports the fine-tune run with W&B link and provenance keys.
- [ ] `octo-rollout.md` reports 50 rollouts with receding-horizon execution; success rate + Wilson CI; action-profile plot.
- [ ] `octo-vs-openvla-design-review.md` is a filled table with your measurements and per-row rationale.
- [ ] `language-brittleness.md` reports paraphrase-degradation measurements.
- [ ] All W&B runs tagged with chapter-10 provenance keys.

## Stretch goals

- **Octo-diffusion variant.** Fine-tune the diffusion-head variant on the same dataset; compare success rate and latency to the MSE variant.
- **Encoder swap.** Swap Octo's default ViT with SigLIP via the repo's config; re-fine-tune; compare numbers.
- **Chunk-size ablation.** Try chunk sizes 2, 4, 8, 16, 32; plot success rate × chunk-boundary jitter × effective control rate.
- **Goal-image conditioning.** Octo supports goal-image task tokens. Fine-tune a goal-image variant; compare to language-conditioning on your dataset.
- **Deploy on real hardware.** Run the fine-tuned Octo on a real robot (Franka, ALOHA, Stretch). Report latency and success rate; most teams find Octo's latency is a production win over OpenVLA.
- **Small-model saturation diagnostic.** If Octo-small's dev loss flatlines, add data or scale to Octo-base; report which was more effective.
