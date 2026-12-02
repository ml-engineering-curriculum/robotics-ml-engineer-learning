# exercise-04: π₀ Flow-Matching VLA Walkthrough

**Estimated effort:** 6 hours

## Objective

Internalise the π₀ (and π₀.₅) architecture, run a **post-training** on a small deployment-shaped dataset using the `openpi` repository, and measure the flow-matching action head's **sampling-step vs quality trade-off**. The exercise sharpens the chapter 05 claims — flow matching is competitive with diffusion at ~5× fewer sampling steps; the two-LR recipe is the production default; PaliGemma's language flexibility is below Llama but above Octo — into first-hand measurements you cite at design review.

## Prerequisites

- Chapter 05 of this module (mandatory); chapters 03 and 04 for comparison.
- A Linux workstation with ≥ 40 GB VRAM for comfortable post-training; 24 GB is possible with careful config.
- Python 3.10+; working install of `openpi` ([github.com/Physical-Intelligence/openpi](https://github.com/Physical-Intelligence/openpi)); PyTorch-primary stack.
- Hugging Face access to the π₀ / π₀.₅ checkpoint.
- A Weights & Biases account; `robotics-ml-mod-108` project.
- Optional: a LeRobot-formatted bimanual or mobile-manipulation dataset for the post-training (ALOHA sim, DROID subset, your in-house corpus).

## Problem statement

### Part A — Stand up π₀ (or π₀.₅)

1. Install `openpi` following the published setup.
2. Load the `pi0` or `pi0.5` checkpoint (per the repo's instructions) and run inference on a sample observation.
3. Measure per-chunk inference latency at the default number of flow-matching ODE steps (10).
4. Measure latency at 5, 10, 20, and 50 ODE steps.

Produce `pi0-sanity.md` with:

- Model-load and inference log.
- Per-chunk latency at each ODE-step count.
- Effective control rate (chunk size / per-chunk latency).

### Part B — Flow-matching sampling-step vs quality trade-off

For the π₀ model loaded in Part A:

1. Run the same scene / instruction 20 times at each of **{5, 10, 20, 50} ODE steps**.
2. Compare the sampled action chunks: compute per-step action variance across the 20 samples at each step count.
3. (Optional if you have an evaluator) Compute success rate at each step count in a rollout environment.

Produce `flow-matching-steps-tradeoff.md` with:

- A plot or table of action-variance vs ODE steps.
- A plot of latency vs ODE steps.
- One paragraph on where you'd set the step count for a production deployment and why.

### Part C — Post-training on a small dataset

Using the `openpi` post-training path:

1. Prepare a small LeRobot-formatted dataset for your deployment surface — ideally bimanual or mobile (where π₀ pretraining is strongest). 50–500 episodes is appropriate.
2. Configure the **two-LR** post-training recipe from chapter 05 — action expert at `2e-5`, PaliGemma backbone at `2e-6`.
3. Post-train for 10k steps on a single GPU.
4. Log to W&B with chapter-10 provenance keys (`family=pi0.5@openpi=<version>`, `fine_tune_recipe=two_lr`, etc.).

Produce `pi0-post-train-run.md` with:

- Dataset summary + conversion notes.
- Post-training run log + W&B link.
- Before / after eval on a held-out slice (≥ 20 trials).

### Part D — Inference-time VLM-prior-preservation check

The chapter-05 failure mode "VQA-slice loss on post-train" is worth verifying:

1. On the base π₀, prompt PaliGemma's VLM with a VQA-style question about the scene image (e.g. "What object is the robot holding?").
2. On the post-trained π₀, prompt the same question on the same scene.
3. Compare responses. If the post-trained model lost semantic awareness (confused objects, generic / generic-action-like responses), flag it.

Produce `vlm-prior-check.md` with:

- The 5 VQA-style questions you tested.
- Side-by-side responses (base vs post-trained).
- Qualitative assessment — did the post-train degrade the VLM prior?

### Part E — π₀ vs Octo vs OpenVLA mini-summary

Author `pi0-vs-portfolio.md` extending the exercise-03 Octo-vs-OpenVLA table with a third column for π₀:

| Axis | OpenVLA-7B | Octo-base | π₀ / π₀.₅ |
|---|---|---|---|
| Backbone size | 7 B | 93 M | 3 B (PaliGemma) |
| Action head | Discrete tokens | Chunked continuous (MSE / diffusion) | Chunked continuous (flow-matching) |
| Inference latency (your hardware) | <...> | <...> | <...> |
| Multi-modal action distribution | Weak | Moderate (diffusion variant) | Strong (flow-matching) |
| Language flexibility | Strong (Llama) | Weak (T5-small) | Moderate (Gemma-2B) |
| Pretrain distribution | OXE-only | OXE-only | 10k hr real + OXE slice |
| Fine-tune compute | 24 GB (LoRA) – 8×A100 (full) | 24 GB single | 40 GB single |

Fill with your measurements where possible; cite the papers where you cannot measure.

## Requirements

- π₀ (or π₀.₅) base inference confirmed on your hardware.
- Flow-matching ODE-step trade-off measured at 4 step counts.
- Post-training run completed on a small dataset with W&B logging.
- VLM-prior-preservation check documented.
- Portfolio summary table extended with π₀.

## Starter guidance

- **The openpi repo moves fast.** Pin your checkpoint by revision and your repo by commit SHA; capture both in your W&B run.
- **Memory tip**: the action-expert-only post-training variant (PaliGemma frozen) fits in 24 GB. Use it if your GPU is tight; the two-LR variant needs more.
- **Common pitfall**: π₀'s action normalisation is per-embodiment. If your dataset's action convention does not match the pretrain's, the action-expert output is plausible-looking but wrong. Validate normalisation against a known-good teleop trace before training.
- **Flow-matching step-count rule-of-thumb**: 5 steps works for many deployments; 10 is the published default; 20+ is wasteful latency except in high-precision contact-rich cases.
- **The VLM-prior check is qualitative but important.** A post-trained π₀ whose PaliGemma side has been wrecked will fail on long-horizon tasks even if its short-horizon success rate looks fine. The hallucination eval (chapter 09) is the quantitative version; this exercise is the quick sanity check.
- **Latency variance**: PaliGemma's forward pass is cached across inferences with the same prefix. If you are measuring latency, make sure to measure the actual per-step cost, not the warm-started one.

## Acceptance criteria

- [ ] π₀ base inference confirmed; per-chunk latency measured at 4 ODE-step counts.
- [ ] Action-variance vs ODE-steps trade-off documented.
- [ ] Post-training run completed; W&B run tagged with chapter-10 provenance keys.
- [ ] Before / after eval reported on ≥ 20 trials.
- [ ] VLM-prior-preservation check reports 5 VQA responses before / after.
- [ ] Portfolio summary table filled with π₀ measurements alongside OpenVLA and Octo.

## Stretch goals

- **π₀ vs π₀.₅ A/B.** Run the same post-training on both base checkpoints; compare in-distribution success and generalisation.
- **Action-expert-only post-train.** Freeze PaliGemma; post-train only the action expert; compare to two-LR.
- **Bimanual deployment.** If you have access, deploy the post-trained π₀ on a bimanual rig (ALOHA / UMI). Report success rate on a specific bimanual task.
- **Flow-matching distillation.** Attempt to distil the 10-step model into a 1–2-step model (consistency-style). Report quality and latency.
- **Mix in VQA preservation data.** Add a small VQA slice (5–10 %) to the post-training batch and re-measure VLM-prior preservation. Does it close the degradation gap observed in Part D?
- **Compare the paper's eval slice to your in-house eval.** π₀ / π₀.₅ reports success rates on specific tasks; if any of those match your deployment, re-run the paper's eval and compare.
