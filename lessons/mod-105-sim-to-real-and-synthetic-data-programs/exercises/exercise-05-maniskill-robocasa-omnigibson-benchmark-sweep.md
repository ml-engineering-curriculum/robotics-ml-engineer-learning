# exercise-05: ManiSkill / RoboCasa / OmniGibson Benchmark Sweep

**Estimated effort:** 3 hours

## Objective

Run **three benchmarks** (ManiSkill3, RoboCasa, and one of OmniGibson / LIBERO / RLBench) against a single behaviour-cloning policy; add a **COLOSSEUM-style perturbation sweep** on one of them; produce the **cross-benchmark generalisation report** the chapter-07 eval contract consumes. The exercise's real goal is the engineering of *comparable* numbers across benchmarks whose observation / action / success conventions disagree.

## Prerequisites

- Chapter 06 of this module.
- A working IL policy (behaviour cloning or ACT). If you have not completed mod-106 yet, use Hugging Face LeRobot's stock BC baseline against a public demo set.
- ManiSkill3 installed (`pip install mani-skill`); RoboCasa (via Robosuite) installed; one of {OmniGibson (Isaac Sim-backed), LIBERO, RLBench} installed.
- CUDA GPU with ≥ 12 GB VRAM for ManiSkill3 / OmniGibson; LIBERO and RLBench can run on more modest hardware.
- A W&B project for logging.

## Problem statement

### Part A — Pick the common ground

1. Choose a *task class* that all three benchmarks have — tabletop pick-and-place is the safe bet.
2. Identify how each benchmark represents:
   - Observation (RGB? state? point cloud? what shape?)
   - Action (joint pos? end-effector pose? delta pose?)
   - Success (dense predicate? binary task-complete? step-based?)
   - Episode length and max steps.
3. Produce `BENCHMARK_SCHEMAS.md` — a one-page table comparing the three. This is the deliverable that will prevent the gen-gap report from being apples-to-oranges.

### Part B — Train one policy

4. Train a single behaviour-cloning policy on demonstrations from **one** benchmark (ManiSkill3 is the easiest — its tasks ship with a scripted expert). 10k–50k demonstrations is enough.
5. Record the final policy and its training-time W&B run with full provenance tags.

### Part C — Evaluate on all three

6. Author a **thin eval wrapper per benchmark** that:
   - Converts the benchmark's observation into the policy's expected shape (normalise, reshape, re-camera if needed).
   - Clips / scales the policy's action to the benchmark's action space.
   - Runs 100 episodes per task × 3 tasks × 3 benchmarks.
   - Reports the benchmark's native success rate *and* a normalised success rate (binary task-complete).
7. Log success rates to W&B under `eval/*` with benchmark + task tags.

### Part D — Perturbation sweep on one benchmark

8. Pick **COLOSSEUM** (if you can install it; it is RLBench-based) or **COLOSSEUM-style** axes on RoboCasa / ManiSkill3.
9. Vary four perturbation axes one at a time, each at five points spanning *and exceeding* the training distribution:
   - Object texture.
   - Lighting intensity.
   - Camera pose offset.
   - Distractor-object count.
10. Record success rate per (axis, point); plot a 2 × 2 grid of success-rate-vs-axis curves.
11. Report the operating-boundary point per axis (where success drops by > 20 pp).

### Part E — The cross-benchmark gen-gap report

12. Produce `GEN_GAP_REPORT.md`:
    - Table 1: raw success rate per task × per benchmark.
    - Table 2: normalised success rate per task × per benchmark (same success definition across the three).
    - Table 3: perturbation-axis success curves (one plot per axis) with operating boundaries.
    - Paragraph 1: Explain any big delta between the training benchmark's number and the other two benchmarks' numbers — is it the observation gap, the action gap, or the task-definition gap?
    - Paragraph 2: Explain the perturbation report — which axis has the tightest operating boundary and why?
    - Paragraph 3: What DR axis (chapter 02) corresponds to each perturbation axis, and would adding that DR likely close the gap?

## Requirements

- All three benchmarks running end-to-end against your trained policy.
- `BENCHMARK_SCHEMAS.md` exists and is non-trivial — do not just re-copy each benchmark's README.
- Eval wrapper handles observation-space normalisation; policy weights are unchanged across the three benchmarks.
- 100 episodes × 3 tasks × 3 benchmarks are actually run (not asserted).
- `GEN_GAP_REPORT.md` covers all three tables and all three paragraphs.
- All eval runs are W&B-logged with benchmark + task + policy-hash tags.
- No cherry-picking — if a benchmark's policy fails at 0 % success, report 0 %; do not drop it from the report.

## Starter guidance

- The action-space mismatch is the single most common source of apples-to-oranges reports. Robosuite uses end-effector delta pose by default; ManiSkill uses joint control by default. Pin *one* action convention, write wrappers, do not retrain.
- For observation normalisation: compute the policy's observation mean / std at training time, save as a `.pt` file, apply in the eval wrapper. Mismatch here invisibly tanks evaluation.
- RoboCasa is Robosuite-backed; the Robosuite controller stack is non-trivial. Expect first-attempt RoboCasa numbers to be low until you confirm the controller is matched.
- LIBERO is the easiest of the three "third" benchmarks — it ships four suites (Spatial, Object, Goal, 100) which give you a built-in generalisation story.
- COLOSSEUM is RLBench-based; installing it is non-trivial if you are not already on RLBench. If it is too much friction, do COLOSSEUM-style perturbations manually in RoboCasa (mesh texture swap + light perturbation + camera jitter + distractor spawn).
- If one benchmark returns 0 % and one returns 80 %, do not panic — the number is informative. The 0 % is the *task-definition* gap or the *action-space* gap. Localise before retraining.

## Acceptance criteria

- [ ] Three benchmarks running; one trained BC policy; W&B provenance on every run.
- [ ] `BENCHMARK_SCHEMAS.md` covers observation, action, success definition, episode length per benchmark.
- [ ] 100 episodes × 3 tasks × 3 benchmarks completed.
- [ ] Perturbation sweep on four axes × five points on one benchmark.
- [ ] `GEN_GAP_REPORT.md` has three tables and three paragraphs; each paragraph is specific (axis names, success numbers, DR mapping).
- [ ] No cherry-picking — every evaluated task is reported.

## Stretch goals

- **Fair-play retraining.** Retrain the policy on demonstrations from *all three* benchmarks; show whether cross-benchmark training beats single-benchmark training.
- **Evaluate a VLA baseline.** Instead of a BC policy, evaluate a stock VLA baseline (Octo, RT-2, OpenVLA — the ones mod-108 covers) across the three benchmarks; report the cross-benchmark gen-gap.
- **Add a fourth benchmark.** BEHAVIOR-1K is the natural fourth; it adds the long-horizon axis.
- **Perturbation hypercube.** Beyond one-axis-at-a-time, do a 4-dim perturbation hypercube (4 axes × 5 points = 625 configurations). Report a 2D projection of the success surface.
- **CI benchmark harness.** Write a GitHub Action that runs a 10-episode subset of this eval on every PR to the policy repo; any regression > 5 pp blocks merge.
- **CSV / Parquet export of results.** Beyond the Markdown report, publish machine-readable results so downstream dashboards can consume them.
