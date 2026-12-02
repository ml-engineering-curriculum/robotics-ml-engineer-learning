# exercise-04: H2O / OmniH2O Motion Retargeting

**Estimated effort:** 3 hours

## Objective

Reproduce the **AMASS → humanoid** motion retargeting pipeline used by H2O and OmniH2O (chapter 04) end-to-end, and build the feasibility-filtered training corpus a whole-body policy would train on. The exercise focuses on **the retargeting + feasibility-filtering steps**, because this is where chapter 04's "most reproduction failures live" claim is grounded — the step everyone wants to skip.

By the end you have:

1. A working AMASS loader that extracts SMPL-based motions.
2. A retargeted motion set on a reference humanoid URDF (Unitree H1 or an equivalent).
3. A **feasibility-filtered** training corpus — the subset that the humanoid can plausibly balance through.
4. A quantitative report on what fraction of raw AMASS survives, and why.

Training a full H2O / OmniH2O policy from the retargeted corpus is a stretch goal, not the primary deliverable — the exercise is about the pipeline that **precedes** training.

## Prerequisites

- Chapter 04 (humanoid whole-body section).
- Chapter 07 (reporting standard — the terrain-diversity axis for the feasibility filter's output).
- Mod-103 (kinematics / SMPL body model background, if any).
- Python 3.10+ with `numpy`, `scipy`, `pytorch`, `trimesh`, SMPL-X Python tools.
- Access to a subset of **AMASS** (at least the CMU + HumanEva subsets — register and download from [amass.is.tue.mpg.de](https://amass.is.tue.mpg.de/)).
- A humanoid URDF — Unitree H1 is the chapter-04 reference; Berkeley Humanoid or a generic humanoid works.
- Wandb or local logging as per team conventions.

## Problem statement

### Part A — AMASS loader

1. Download a ≥ 100-motion subset of AMASS (CMU + HumanEva + TotalCapture is a reasonable start).
2. Build a loader that extracts each motion as SMPL body parameters at the source frame rate (120 Hz typical).
3. Resample to 50 Hz (the typical training rate).

Produce `amass-loader.md` with the motion count, total duration, and frame-rate conversion details.

### Part B — Retarget to the target humanoid

Implement a retargeting pipeline:

1. **Skeleton alignment** — map SMPL body model joints to the humanoid URDF's joints. For a non-trivial subset (hips, knees, ankles, spine, shoulders, elbows, wrists, pelvis) decide the SMPL↔URDF correspondence.
2. **IK to the humanoid** — solve for the humanoid joint angles that best match the SMPL end-effector positions (hands, feet, head, pelvis). Use a proper IK solver — Pinocchio's inverse kinematics, or a custom Jacobian-based solver, or an off-the-shelf retargeting toolkit.
3. **Joint-limit clamping** — enforce URDF joint ranges; log how many frames require clamping.
4. **Foot-contact repair** — detect expected contact phases from the SMPL motion and anchor the humanoid foot positions via IK during those phases (prevent foot-skating).
5. **Smoothing** — low-pass filter the retargeted joint trajectories.

Produce `retargeting-pipeline.md` describing each step + the IK solver choice + the solver's per-frame residual statistics.

### Part C — Feasibility filter

Implement the feasibility filter from chapter 04:

1. For each retargeted motion, run it in **kinematic mode** through MuJoCo or Isaac Sim — do not actuate; just let the humanoid traverse the retargeted joint trajectory.
2. At each frame, compute the **ground-reaction force** the motion would require to realise, using inverse dynamics (Pinocchio `rnea` or MuJoCo's analytic path).
3. Check against:
   - **Actuator torque limits** — if the inverse-dynamics torque exceeds the URDF's joint-torque limits, flag.
   - **Friction-cone feasibility** — the required tangential force must be within `μ * normal_force` at each contact point.
   - **Centre-of-pressure** must lie inside the support polygon.
4. Drop motions where ≥ 10% of frames fail any check.

Produce `feasibility-filter.md` reporting:

- Retargeted motion count before filter.
- Survivor count after filter.
- Per-reason drop rate (torque, friction, CoP).
- Three example motions that survived; three that did not; a plausibility note per example.

### Part D — Corpus report

In `corpus-report.md`:

1. Describe the final feasibility-filtered corpus — motion count, total duration, task diversity (walk / run / sit / lift / wave / etc. as labelled in AMASS).
2. Characterise the **retargeting error distribution** — the per-joint RMSE between SMPL target and humanoid realisation, aggregated over the corpus.
3. Flag which motion classes retarget cleanly (walk, stand) vs which retarget poorly (dance, floor-based motion).
4. Compare the retained fraction (yours) to the ~20–40% chapter 04 reports.

### Part E — H2O-style training feasibility check (no training required)

In `training-feasibility.md`, answer:

- Given the retained corpus and your Isaac Lab / MuJoCo training budget, how many training steps would you expect to need to reach H2O's published tracking accuracy? Cite the paper.
- Does the retained corpus cover the behaviours mod-108 / mod-109 upper-body policies would expect to compose with via EWBC? (Chapter 04's interface contract.)
- What is the **first motion you would train and test on** before training the full corpus?

## Requirements

- AMASS loader covers ≥ 100 motions.
- Retargeting pipeline is implemented end-to-end on at least one humanoid URDF.
- Feasibility filter implemented and run; per-reason drop rates reported.
- `retargeting-pipeline.md`, `feasibility-filter.md`, `corpus-report.md`, `training-feasibility.md` all written.
- The retained corpus is saved on disk in a documented format (joint-angle trajectories per motion, 50 Hz).

## Starter guidance

- **Do not try to implement SMPL from scratch**; use the SMPL-X Python tools or the AMASS-provided loader.
- **Pinocchio's IK** is the cleanest open-source option for the retargeting step; the SMPL-to-robot retargeting toolchains ("SMPL-to-robot", "PHC", "MotionLib") in the H2O / OmniH2O lineage are also worth citing.
- **The IK residual per frame matters** — a retargeting that leaves 10 cm of end-effector error per frame is not good enough; the policy will learn garbage. Aim for < 2 cm.
- **Foot-contact phases** can be detected from SMPL velocity dropping below a threshold; chapter 04's note on foot-skating is the warning.
- **Inverse-dynamics feasibility** needs the URDF's inertia parameters; if your URDF only has mass + CoM (common cheap version), you will need to approximate inertia from body dimensions. Flag this limitation.
- **Friction-cone check** is simplest as a linearised pyramid (μ = 0.7 is a common value); the chapter 05 whole-body QP writes the form.
- **~20–40% survival** is the chapter-04 expectation; if your rate is 90% or 5%, something is wrong — first suspect the feasibility thresholds.
- **Motion-class diversity matters**: a corpus of only walks will not produce an EWBC-grade policy. Include at least sit / reach / wave / step-up / step-down.

## Acceptance criteria

- [ ] AMASS subset downloaded; loader works on ≥ 100 motions.
- [ ] Retargeting pipeline runs end-to-end; per-frame IK residual statistics in the report.
- [ ] Feasibility filter runs; per-reason drop-rate statistics in the report.
- [ ] Retained-corpus fraction is in the chapter-04 expected range (or out-of-range with a documented reason).
- [ ] `corpus-report.md` and `training-feasibility.md` complete.
- [ ] Retained corpus saved on disk in a documented format.

## Stretch goals

- **Train an H2O-style whole-body tracking policy** on the retained corpus in Isaac Lab (the big one — this is the next ~10 hours of work beyond the exercise's 3-hour budget).
- **OmniH2O universal retargeting** — add a second humanoid URDF (e.g. Berkeley Humanoid) and retarget the same AMASS corpus to it. Produce a cross-platform feasibility comparison.
- **Compare to a published retargeted corpus** — if the OmniH2O / H2O authors release their retargeted set, diff yours against theirs and explain the gap.
- **Add perceptive motion tagging** — label each retained motion with the chapter-03 terrain-class vocabulary (flat, slope, stair, …). This labelling becomes the training-command distribution for a whole-body policy.
- **Build a motion viewer** — visualise before (SMPL) + after (URDF) retargeting side-by-side. Great for interpretability.
- **Author the EWBC interface mock** — for each retargeted motion, split the motion into a lower-body reference and an upper-body command stream. This is chapter 04's EWBC interface in reverse.
