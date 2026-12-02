# exercise-02: Transporter Networks Pick-and-Place Walkthrough

**Estimated effort:** 3 hours

## Objective

Train and evaluate a **Transporter Network** on at least 3 tasks from the **Ravens** benchmark (the Transporter paper's companion benchmark), then **extend to a language-conditioned variant** via **CLIPort**, and finally **compose with a VLA** (OpenVLA checkpoint from mod-108 exercise-02) to measure the chapter-03 composition patterns.

The exercise is the paired walkthrough for chapter 03. You will have experienced the data-efficiency advantage of a spatially-equivariant architecture first-hand (Transporter trained on 10 demos vs end-to-end BC baseline trained on the same), seen the CLIPort language-conditioning layer in action, and measured the composition pattern with a VLA. By the end you can defend the choice between "Transporter alone", "CLIPort", and "Transporter + VLA" with your own numbers.

## Prerequisites

- Chapter 03 of this module (mandatory).
- Chapter 01 for the decision rubric; chapter 08 of mod-108 (language-grounded planning) helps.
- Mod-106 exercise-02 for ACT baselines.
- Mod-108 exercise-02 if you want to use your own fine-tuned OpenVLA; otherwise use the public checkpoint.
- CUDA GPU ≥ 16 GB VRAM.
- Python 3.10+; `torch`, `pybullet`, `transporter-networks` or `cliport` repo cloned, `transformers`, `openvla` if composing.
- Wandb project `robotics-ml-mod-109-ex02`.

## Problem statement

### Part A — Train Transporter on the Ravens benchmark

1. Clone [github.com/google-research/ravens](https://github.com/google-research/ravens).
2. Pick **3 tasks** from the Ravens benchmark that span difficulty:
   - **block-insertion** (simplest).
   - **place-red-in-green** (colour-conditioned).
   - **stack-block-pyramid-seq** (multi-step).
3. Generate the demonstration set per task via the environment's scripted-demo collector: **10 demos** and **100 demos** per task.
4. Train Transporter Networks on each (task × demo-count) configuration.
5. Evaluate on the Ravens eval protocol (100 trials per task).

Record in `transporter-results.csv`: `task, demos, success_rate, training_time_min`.

### Part B — Train an end-to-end BC baseline

For each of the 3 tasks:

1. Train a simple **end-to-end BC baseline** (CNN encoder + MLP that regresses (pick_xy, place_xy, place_theta)) on the same 10 and 100 demos.
2. Evaluate on the same Ravens protocol.
3. Record in `bc-baseline-results.csv`.

### Part C — Compute the data-efficiency ratio

In `data-efficiency.md`, author a one-page defence of the Transporter's data-efficiency claim:

- For each task, report the Transporter and BC baseline success rates at 10 and 100 demos.
- Report the **approximate "BC-demos needed to match Transporter-at-10"** — i.e., where does BC catch up?
- Discuss where the equivariance helps most (which tasks exploit translation symmetry most strongly).

### Part D — CLIPort for language-conditioned pick-and-place

1. Clone [github.com/cliport/cliport](https://github.com/cliport/cliport).
2. Pick **2 language-conditioned tasks** from the CLIPort task set (e.g., **packing-boxes-pairs**, **put-block-in-bowl**).
3. Train CLIPort on 100 demos per task.
4. Evaluate on 100 eval trials with:
   - **Seen** instructions (same colour / shape words as in training).
   - **Unseen** instructions (held-out colour / shape words).
5. Record in `cliport-results.csv`: `task, instruction_type, success_rate`.

### Part E — Transporter + VLA composition (Pattern A or B)

Pick **one of the two patterns** from chapter 03 to implement:

- **Pattern A**: VLA (OpenVLA) emits sub-goal captions → Transporter / CLIPort executes.
- **Pattern B**: Transporter / CLIPort proposes top-5 candidates → VLA scores → winner executes.

Implement on **one task** that is harder for CLIPort alone (e.g., a task with novel objects not in the training set).

1. Load an OpenVLA checkpoint (public or your fine-tuned version from mod-108 ex-02).
2. For each test episode:
   - For Pattern A: feed the task instruction + scene to OpenVLA; parse its output into (pick object, place location) captions; feed to CLIPort's language head.
   - For Pattern B: get CLIPort's top-5 (pick, place) candidates; for each, generate a caption ("pick up the X and place on Y"); have OpenVLA score each; pick the winner.
3. Evaluate on 50 trials with novel objects.
4. Compare to CLIPort-alone success rate on the same test set.

Record in `composition-results.csv`.

### Part F — Camera-calibration contract test

The chapter-03 camera-calibration contract claim: Transporter's equivariance breaks when the deployment camera doesn't match the training camera.

1. Train Transporter on a Ravens task with the default camera.
2. At eval time, perturb the camera:
   - +5° / +10° / +15° pitch.
   - +10% / +20% intrinsic focal length.
3. Evaluate on each perturbed camera setting.
4. Plot success rate vs camera perturbation.

Produce `camera-calibration-contract.md` with the plot + a one-paragraph defence of why "match the training camera" is load-bearing.

### Part G — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A:

- "Why is Transporter's data efficiency advantage this large?"
- "When would you pick CLIPort over Transporter + VLA composition?"
- "Your camera-perturbation plot shows Transporter degrades at +5° pitch. Is that concerning for deployment?"
- "Your composition pattern (A or B) gave +12 pp over CLIPort alone. What's the latency cost and is it acceptable?"
- "Would RVT-2 beat Transporter here? What evidence do you have?"

## Requirements

- Transporter trained on 3 tasks × 2 demo counts (6 training runs).
- BC baseline trained on same 6 configurations.
- `data-efficiency.md` defends the data-efficiency claim with your measurements.
- CLIPort trained on 2 tasks; seen + unseen eval reported.
- Transporter + VLA composition implemented on 1 task; 50 trials reported.
- Camera-perturbation plot in `camera-calibration-contract.md`.
- `rehearsal-notes.md` has 5 Q&A pairs.
- All runs logged in wandb `robotics-ml-mod-109-ex02`.

## Starter guidance

- **The Ravens environment runs on PyBullet**, not Isaac Sim. If your team is Isaac-first, keep the Ravens runs isolated and don't try to port.
- **Transporter training is fast** — a few minutes per task at 10 demos; ~30 min at 100 demos on an RTX 4090. Budget time for CLIPort which is slower (~2 hours per task).
- **CLIPort uses CLIP as the vision-language tower**; the initial checkpoint download is ~1 GB. Cache it.
- **End-to-end BC baseline**: a vanilla CNN + MLP. Keep it simple; the point is to show how much worse it is at 10 demos. If it matches Transporter, either Transporter is broken or the baseline is way overparametrised.
- **Data efficiency ratio depends on task**: block-insertion will show the biggest gap; stack-block-pyramid-seq will show a smaller gap (sequence matters more than spatial symmetry).
- **For the VLA composition, Pattern A is simpler to implement**: just prompt OpenVLA for a sub-goal and feed it to CLIPort. Pattern B requires top-K extraction from CLIPort which is slightly more work.
- **The camera-perturbation test is a fast but surprising result**: expect ~20 pp drop at +10° pitch. The policy baked in the training camera's view.
- **Failure mode to watch**: CLIPort-trained-on-seen generalises surprisingly well to "unseen" colour combinations the CLIP backbone covers. Report the gap honestly.

## Acceptance criteria

- [ ] Transporter trained on 3 tasks × 2 demo counts; eval success rates recorded.
- [ ] BC baseline trained on same configurations; data-efficiency ratio reported in `data-efficiency.md`.
- [ ] CLIPort trained on 2 tasks; seen vs unseen eval reported.
- [ ] Transporter + VLA composition on 1 task × 50 trials; comparison to CLIPort-alone reported.
- [ ] Camera-perturbation plot shows Transporter degradation at +5 / +10 / +15° pitch.
- [ ] `rehearsal-notes.md` has 5 Q&A pairs.
- [ ] All runs in wandb project `robotics-ml-mod-109-ex02`.

## Stretch goals

- **Train RVT-2 on one of the CLIPort tasks** and compare to CLIPort. Does RVT-2's multi-view projection give a measurable advantage?
- **Measure PerAct's voxelisation overhead**. Run PerAct on one task and report voxel-resolution → pose-precision trade-off.
- **Test Equivariant Transporter** (Huang et al. 2022) on the perturbed-camera test. Does explicit SE(2)-equivariance degrade more gracefully than vanilla Transporter?
- **Pattern A vs Pattern B composition**: implement both and compare. Which pattern wins on novel objects? Which has lower latency?
- **Sim-to-real pilot**: pick one task; transfer the Transporter policy to a real robot (Franka or UR5); report the sim-to-real gap.
- **Extend to the real deployment camera**: calibrate your deployment camera; retrain Transporter with the deployment-camera parameters; measure the lift over the default Ravens-camera training.
