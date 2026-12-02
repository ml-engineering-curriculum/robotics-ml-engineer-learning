# exercise-04: Tactile-Guided Manipulation at Working Depth

**Estimated effort:** 3 hours

## Objective

Reproduce the **chapter 06 tactile consumption recipe** on a published tactile dataset (GelSight or DIGIT), extract the three canonical signals (contact map, slip, normal force), and integrate the signals as a **re-grasp loop** on top of one of the exercise-01 grasp planners. Optionally integrate tactile as an observation input to a dexterous RL policy (chapter 04 Option D.1 extension).

The exercise is the paired walkthrough for chapter 06. You will see what a real tactile image looks like, train a small consumer model to extract the canonical signals, and plug the signals into a manipulation loop so that your grasp planner becomes closed-loop at the end-effector.

## Prerequisites

- Chapter 06 of this module (mandatory); chapter 02 for the grasp-planner context.
- Mod-104 for Isaac Sim basics (if you want to do the integration in sim).
- Mod-102 chapter 02 for impedance / admittance control.
- Python 3.10+; `torch`, `tacto` (Meta's DIGIT simulator), `digit-interface` if you have hardware.
- Optional: a physical DIGIT or GelSight sensor; otherwise use the TACTO simulator + a published tactile dataset.
- Wandb project `robotics-ml-mod-109-ex04`.

## Problem statement

### Part A — Explore a published tactile dataset

1. Download one of:
   - The **GelSight Robotics / MIT dataset** (various sources; see chapter 06 resources).
   - The **DIGIT `touch-and-go` dataset** or similar.
   - If no public dataset is accessible, generate your own via **TACTO** in Isaac Sim / PyBullet.
2. Visualise 20 tactile images spanning: no contact, light contact, firm contact, slip event, varied object geometries.
3. Write `dataset-overview.md`: dataset size, sensor model, rendering parameters (if TACTO), object set, labelling convention (what ground truth is available).

### Part B — Train a contact-map model

Train a small CNN or lightweight transformer that predicts **per-pixel contact probability** from a raw tactile RGB image.

1. Use the published dataset's contact-map ground truth (if available). If not, synthesise the ground truth: for TACTO-rendered images, the contact map is the depth-difference between the pre-contact and current image; for hardware, use a heuristic (RGB-difference > threshold).
2. Train a ResNet-18 or lightweight U-Net on 1000+ frames; validate on 200+.
3. Report precision / recall / F1 on the validation split.

Produce `contact-map-model/` with the training script, weights, and `training-report.md`.

### Part C — Train a slip-detection model

Train a temporal model that classifies two consecutive tactile frames as **(no-slip, slip)**:

1. Use the published slip-detection split, or synthesise labels: in TACTO, tag a frame as slip if the object's grasped pose changes > threshold between frames.
2. Model: a simple two-frame CNN that concatenates frame-pair features, or a 3-frame LSTM / transformer.
3. Report classification accuracy; especially the false-positive rate (false slip on legitimate motion).

Produce `slip-model/` with the training script, weights, and training report.

### Part D — Normal-force estimate

Build a calibration curve between the tactile image's visual features and a ground-truth normal-force measurement.

1. If using real hardware: mount the tactile sensor against an ATI or Robotiq FT sensor; record paired (tactile image, force reading) data.
2. If simulated: TACTO can produce ground-truth normal force; use that.
3. Train a regression head on top of the Part B CNN that outputs normal force in Newtons.
4. Report RMSE on a validation set; especially at low force (< 2N) where the tactile deformation is minimal.

Produce `force-model/` with the training script, weights, and report.

### Part E — Integrate tactile as a re-grasp loop (chapter 02 × chapter 06)

Build the closed-loop grasp-plus-verify pipeline from chapter 06:

```
  Grasp planner (from exercise-01) -> candidate grasp pose
    |
    v
  Execute grasp in Isaac Sim
    |
    v
  Tactile model reads simulated tactile image (via TACTO)
    |
    v
  If contact-map coverage < threshold:
    perturb grasp pose by +/- 2mm/2deg; retry
  If slip detected:
    tighten grip (reduce gripper width by 2mm); retry
  Else:
    proceed with lift
```

Implement in Isaac Sim or PyBullet with the TACTO renderer; use any one of the exercise-01 grasp planners (AnyGrasp, GraspNet, Dex-Net, Contact-GraspNet).

Measure:

- Baseline grasp success (grasp planner → close → lift, no tactile loop).
- Tactile-loop grasp success (grasp planner → close → tactile verify → re-grasp if needed → lift).
- Latency overhead of the tactile loop.

Produce `tactile-regrasp-results.md`.

### Part F — Author the compliant-contact strategy

Produce `compliant-contact-strategy.md` that specifies, for a specific task (pick-up-mug or peg-in-hole), the control-mode schedule:

| Phase | Control mode | Tactile condition that triggers phase transition |
|---|---|---|
| Approach | Position | — |
| Final approach | Impedance (stiff) | Distance to object < 2cm |
| Contact | Impedance (compliant) | Tactile contact map nonempty |
| ... | ... | ... |

Follow the chapter 06 "compliant contact strategies" table; specialise to your task.

### Part G — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A:

- "Your tactile re-grasp loop added 80 ms latency. Is that acceptable for your deployment?"
- "The slip detector has 5% false positive rate — how do you prevent slip-triggered oscillation?"
- "You trained on TACTO-rendered images; does the sim-to-real gap break the models on real DIGIT?"
- "Which grasp planner saw the biggest lift from adding the tactile re-grasp loop?"
- "Why skip tactile for warehouse bin picking but keep it for fine assembly?"

## Requirements

- `dataset-overview.md` describes the tactile dataset.
- Contact-map model trained; F1 reported.
- Slip detector trained; FP-rate reported.
- Force estimate trained; RMSE reported.
- Tactile re-grasp loop implemented; grasp success rate comparison recorded in `tactile-regrasp-results.md`.
- `compliant-contact-strategy.md` specifies a phase-by-phase control schedule.
- `rehearsal-notes.md` has 5 Q&A pairs.
- All in wandb project `robotics-ml-mod-109-ex04`.

## Starter guidance

- **TACTO is the easiest path** if you do not have hardware access. It is Meta's open-source DIGIT simulator; integrates with PyBullet.
- **Dataset reality**: public tactile datasets are smaller and messier than you expect. 10k images is a large tactile dataset; the published public GelSight datasets are in that range. Budget for small-data training recipes.
- **Contact-map ground truth** is the hardest to get. If you are generating from TACTO, the depth-difference heuristic is good enough. For hardware, a thresholded RGB-difference against a reference "no-contact" image works for a baseline.
- **Slip is temporal** — a single frame cannot detect slip. The model must take at least 2 consecutive frames.
- **False-positive slip** is the common failure: the slip model fires during intentional motion. The fix is to only trust slip during grip-hold phases (chapter 06 explicit guidance).
- **For Part E, pick the grasp planner your exercise-01 showed had the lowest baseline success** — that's the one with the most room to improve from the tactile loop.
- **The tactile re-grasp loop adds latency** — the tactile model inference (10–30ms) + the re-grasp retry (a few hundred ms). This is consistent with chapter 06's "loop-rate contract" caution.
- **Compliant-contact strategy** is a design artefact; it does not need to be implemented end-to-end. But specify it in enough detail that a mod-102 engineer could implement it.

## Acceptance criteria

- [ ] Tactile dataset explored; `dataset-overview.md` has the overview.
- [ ] Contact-map model trained with F1 reported.
- [ ] Slip detector trained with false-positive rate reported.
- [ ] Normal-force estimator trained with RMSE reported.
- [ ] Tactile re-grasp loop integrated with an exercise-01 grasp planner; `tactile-regrasp-results.md` shows the comparison.
- [ ] `compliant-contact-strategy.md` specifies a phase-by-phase schedule for one task.
- [ ] `rehearsal-notes.md` has 5 Q&A pairs.
- [ ] All runs in wandb project `robotics-ml-mod-109-ex04`.

## Stretch goals

- **Add tactile as an observation to a dexterous RL policy** (chapter 04 D.1 extension). Train the Isaac Lab in-hand reorientation with and without DIGIT observation; measure the lift.
- **Transfer the models to real hardware**. Replace TACTO's rendered images with real DIGIT frames; measure the sim-to-real gap.
- **Add a force-closure runtime check**. After each grasp, run the chapter-06 force-closure heuristic on the tactile contact points; compare the predictive value of force-closure vs the simpler coverage threshold.
- **Fuse tactile + FT sensor**. Wrist-mount an FT sensor alongside the DIGIT fingertips; train a model that fuses both signals; measure the lift over tactile-only.
- **Compliant-contact pilot on hardware**. Pick a simple peg-in-hole task; implement the chapter-06 control schedule on a Franka or UR5; measure the sub-mm precision reached.
- **Author a sensor-agnostic tactile encoder**. Train a model that generalises between GelSight and DIGIT images (or between TACTO and hardware). Hand off to the CV peer for the backbone-portfolio review.
