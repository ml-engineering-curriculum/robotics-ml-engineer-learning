# exercise-03: Diffusion Policy Visuomotor Recipe

**Estimated effort:** 4 hours

## Objective

Reproduce the **Diffusion Policy** recipe from chapter 04 on the LeRobot `pusht` task (the canonical multi-modal benchmark from Chi et al., IJRR 2024), produce the ACT-vs-Diffusion Policy comparison on multi-modal data, and run the **inference-latency budget** sweep across DDPM / DDIM-{10, 20} / consistency-distilled students.

By the end you should be able to defend — with your own numbers — chapter 04's three key claims: (1) a diffusion head beats an L1 / CVAE head on multi-modal tasks, (2) DDIM at `K = 10–20` is production-ready, (3) EMA weights are not optional.

## Prerequisites

- Chapters 01, 02, 03, 04 of this module.
- Completed exercise-02 (you will reuse the ACT baseline for the comparison).
- A workstation with a CUDA GPU ≥ 16 GB VRAM.
- `lerobot` with the `diffusion` policy module installed.
- An edge-class device (Jetson Orin / Apple-silicon MLX / older laptop GPU) is a nice-to-have for the inference-latency part; a workstation GPU with manual clock-rate limiting is a substitute.
- W&B project `robotics-ml-mod-106`.

## Problem statement

### Part A — Baseline Diffusion Policy on PushT

1. Train LeRobot's **CNN-based** Diffusion Policy on `lerobot/pusht` (pin `revision`) with the chapter-04 defaults:
   - Chunk `T_p = 16`; observation history `T_o = 2`; executed slice `T_a = 8`.
   - DDPM, `K = 100`, squared-cosine noise schedule.
   - AdamW, lr `1e-4`, wd `1e-6`, batch 64, 200k steps.
   - **EMA with decay 0.9999 — not optional.**
2. Log full provenance (chapter 07 keys, including `visual_encoder_id`).
3. Evaluate for 50 episodes with DDIM-10 inference.

### Part B — Multi-modality comparison vs ACT

4. Re-use the ACT baseline from exercise-02 trained on PushT (train one if you did not — PushT is single-arm, so adapt the ACT config's action dimension).
5. Report success rate for BC, ACT, and Diffusion Policy on PushT, 50 episodes each.
6. For failed episodes on each policy, collect videos; count how many are *mode-averaging* failures (policy picks a trajectory between two valid push directions). This qualitative check is the chapter-04 argument.

### Part C — Inference-step schedule sweep

7. Load the EMA checkpoint and evaluate at **DDIM-{5, 10, 20, 50}** and at **DDPM-100**. Record success rate and per-call inference latency (median, p95) on your target hardware.
8. Produce a success-vs-latency plot. Identify the knee of the curve — the minimum `K` that is within 2 pp of DDPM-100's success rate.

### Part D — EMA ablation

9. Evaluate the **non-EMA** checkpoint (the training-step weights at the end of training). Compare against the EMA eval. Expectation: a double-digit pp drop. If you see < 5 pp, verify the EMA was actually tracking (chapter 04 bug list).

### Part E — Receding-horizon ablation

10. Evaluate `T_a ∈ {1, 4, 8, 16}` (same `T_p = 16`). Report success rate and action-jitter. Expectation: `T_a = 16` (open-loop execution) has visible jitter; `T_a = 4` is smoothest; `T_a = 8` is a close second and halves the inference frequency relative to `T_a = 4`.

### Part F — Report

11. Produce `REPORT.md`:
    - Diffusion Policy baseline config + eval.
    - BC / ACT / Diffusion Policy headline comparison with video evidence of mode-averaging failures (or the absence thereof).
    - DDIM step-count sweep plot (success vs latency); identified knee.
    - EMA ablation (one table).
    - Receding-horizon ablation table + jitter metric.
    - One-paragraph defence: *"For single-arm dexterous visuomotor tasks, Diffusion Policy with DDIM-X at `T_a = Y` is the right default because …"* — fill in X and Y from your sweep.

## Requirements

- Diffusion Policy baseline trained with EMA; full provenance logged.
- ACT and (BC from exercise-01) numbers available for the comparison.
- DDIM step sweep across at least 4 step counts with latency metrics.
- `T_a` ablation across 4 values.
- EMA on/off ablation with a clear gap.
- `REPORT.md` contains every plot, every ablation, and the defence paragraph.

## Starter guidance

- The LeRobot `diffusion_pusht` checkpoint can be used as a sanity reference — if your reproduction's success rate on PushT is wildly different from the shipped checkpoint, something is wrong with your preprocessing or the EMA tracker.
- EMA bugs are quiet: if the training loss is smooth but eval is noisy and bad, check that the eval loader is actually reading the EMA state dict.
- DDIM step counts below 5 are tempting for latency but can collapse the policy's multi-modality. Prefer DDIM-10 as a floor unless you have a consistency-distilled student.
- If your inference latency measurement is dominated by Python overhead (observation copy, tensor conversion), isolate the forward-pass time by pre-building the input tensors.
- A common pitfall: forgetting to update the scheduler's `set_timesteps` when switching from DDPM to DDIM in the LeRobot API. Follow the project's `set_num_inference_steps` idiom from chapter 04's inference stub.

## Acceptance criteria

- [ ] Diffusion Policy trained with EMA on PushT, full provenance.
- [ ] BC / ACT / Diffusion Policy headline table with 50-episode evaluations each.
- [ ] DDIM step-sweep plot with latency.
- [ ] `T_a` receding-horizon ablation.
- [ ] EMA ablation table with a visible gap.
- [ ] `REPORT.md` with every ablation and the closing paragraph.

## Stretch goals

- **Transformer-based Diffusion Policy.** Train the transformer variant from chapter 04 on PushT. Compare against the CNN baseline. Document which is faster and which generalises better to new initial conditions.
- **Consistency-distillation.** Distil a 1-step consistency student from the DDPM teacher. Measure the latency and the success-rate gap on PushT.
- **Diffusion Policy on an ALOHA task.** Reuse the exercise-02 ALOHA dataset; train Diffusion Policy with `T_p = 50`, `T_a = 25` (ALOHA-Unleashed-like); compare against ACT on the same data. Preview of exercise-04.
- **Encoder swap.** Train the same Diffusion Policy with DINOv2 ViT-S (frozen, patch tokens) in place of the per-camera ResNet-18 (chapter 08). Measure success rate under a fresh set of initial conditions outside the training distribution.
- **Edge-latency budget.** Export the trained policy to TorchScript / ONNX and measure latency on a Jetson Orin NX / AGX. Identify the step count that lands under a 30 Hz (33 ms) control budget on that device.
