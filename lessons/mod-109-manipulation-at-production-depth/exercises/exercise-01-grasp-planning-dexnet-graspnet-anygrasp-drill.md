# exercise-01: Grasp Planning Drill — Dex-Net, GraspNet, AnyGrasp, Contact-GraspNet

**Estimated effort:** 3 hours

## Objective

Reproduce each of the four chapter-02 grasp planners — **Dex-Net 2.0 / 4.0**, **GraspNet-1Billion baseline**, **AnyGrasp**, **Contact-GraspNet** — on a shared test scene; measure their success rates and runtime; and defend the per-use-case portfolio choice from chapter 02 with your own measurements as evidence.

The exercise is a **comparison drill**, not a training drill — you are reproducing published inference pipelines on the same scene, not training new weights. The point is to internalise what each family's output looks like, where each fails, and how the sensor-input choice (RGBD vs point cloud) interacts with each.

## Prerequisites

- Chapter 02 of this module (mandatory); chapter 01 for the decision rubric context.
- Mod-104 for Isaac Sim or Gazebo basics.
- A CUDA-capable GPU (≥ 8 GB VRAM); the AnyGrasp SDK requires NVIDIA with recent CUDA.
- Python 3.10+ with `torch`, `open3d`, `numpy`, `trimesh`.
- Approved access to the AnyGrasp commercial SDK for academic use (apply via [graspnet.net/anygrasp.html](https://graspnet.net/anygrasp.html)) — if access is blocked, use the open weights where available and document the gap.
- A shared Weights & Biases project (`robotics-ml-mod-109-ex01`) for logging.

## Problem statement

### Part A — Build the shared test scene

Build a shared evaluation scene that all four grasp planners can be run against:

1. In **Isaac Sim** (or Gazebo if the team's cluster is Gazebo-first), create 5 tabletop scenes:
   - Scene 1: **singulated**: 3 objects well-separated on a table.
   - Scene 2: **lightly cluttered**: 5–8 objects in loose piles.
   - Scene 3: **heavily cluttered bin**: 15–20 mixed objects in a shallow bin.
   - Scene 4: **thin / flat objects**: cards, pages, flat tools.
   - Scene 5: **reflective / transparent objects**: glass, chrome, clear plastic.
2. For each scene, render **RGBD** (640×480) from a top-down camera at 0.6 m above the table, and **point cloud** (fused from 2 viewpoints at 45° off-nadir).
3. Save the RGBD, point cloud, and camera calibration (intrinsics + extrinsics) to disk in a consistent format: `scene-<id>/{rgb.png, depth.png, pointcloud.ply, calibration.json}`.

Produce `scene-catalogue.md` listing the 5 scenes and their contents.

### Part B — Run each grasp planner

For each of the four families, run inference on each of the 5 scenes:

1. **Dex-Net 2.0 (parallel-jaw)** — clone [github.com/BerkeleyAutomation/dex-net](https://github.com/BerkeleyAutomation/dex-net). Use the pretrained GQ-CNN on each scene's depth image. Record: per-scene top-5 grasps (pose + score + width).
2. **Dex-Net 4.0 (dual-gripper)** — clone the referenced Dex-Net 4.0 repo. Run on the depth input; record parallel-jaw vs suction winner and per-scene top-5 grasps.
3. **GraspNet-1Billion baseline** — clone [github.com/graspnet/graspnet-baseline](https://github.com/graspnet/graspnet-baseline). Run on the RGBD input; record top-5 grasps per scene.
4. **AnyGrasp** — install the AnyGrasp SDK (academic license). Run on the RGBD input; record top-5 grasps per scene.
5. **Contact-GraspNet** — clone [github.com/NVlabs/contact_graspnet](https://github.com/NVlabs/contact_graspnet). Run on the point-cloud input; record top-5 grasps per scene.

For each (family, scene), record:

- Inference latency (ms).
- Top-1 grasp score.
- Top-5 grasp pose list.

### Part C — Evaluate in simulation

For each (family, scene) run the top-1 grasp in simulation:

1. Load the scene into Isaac Sim or Gazebo.
2. Teleport the arm's end effector to the planner's grasp pose.
3. Close the gripper.
4. Lift 10 cm; check if the object is still gripped.

Success = object remains in grasp after lift. Run **10 trials per (family, scene) tuple** to account for simulation stochasticity (object initial jitter).

Produce `grasp-eval-results.csv` with columns: `family,scene,trial,success,latency_ms,score`.

### Part D — Defend the portfolio choice

In `portfolio-defence.md`, reproduce chapter 02's per-use-case portfolio recommendation table — then **replace each row's recommendation with your empirical measurement**:

| Use case | Chapter 02 pick | **Your top-performing family on this use case** | Delta (pp) | Caveats |
|---|---|---|---|---|

- The top-performing family is the one with the highest success rate on the scene that corresponds to the use case (Scene 3 ≈ bin picking, Scene 4 ≈ thin objects, Scene 5 ≈ reflective, etc.).
- **If your measurement disagrees with chapter 02's recommendation**, defend which one is correct — the published claim or your measurement — and why.

### Part E — Sensor-input ablation

For **AnyGrasp** and **GraspNet-1Billion**, which support both RGBD and point-cloud inputs, run the same scenes with both input modes. Report:

- The input-mode delta (pp) per scene.
- Which input mode wins for each scene type.

Add results to `portfolio-defence.md`.

### Part F — Failure-mode gallery

In `failure-modes.md`, capture **at least 5 specific failure modes** you observed — one per scene if possible. Each entry includes:

- A screenshot of the scene + the failing grasp (visualised).
- The family + input mode.
- The hypothesis (why it failed: collision, pose offset, object property, depth noise, …).
- The fix (which other family in the portfolio would have handled it, or whether tactile would help — chapter 06).

### Part G — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A you would use to defend the portfolio at a design review:

- "Why did AnyGrasp win on the reflective-objects scene even though you said it's weak on reflective?"
- "Your Dex-Net 2.0 measurement is 10 pp below the published number — why?"
- "Contact-GraspNet's point-cloud input helped on scene 3 but hurt on scene 4 — explain."
- "Which family would you ship on a warehouse-floor deployment with poor lighting, and why?"
- "What's the sim-to-real gap you would expect on each of these numbers?"

## Requirements

- `scene-catalogue.md` lists 5 scenes with contents.
- All 4 grasp planners run on all 5 scenes; data in `grasp-eval-results.csv` (20 or 21 family-scene pairs depending on Dex-Net coverage × 10 trials = 200+ rows).
- Inference latency measured and logged per family × scene.
- `portfolio-defence.md` includes the per-use-case empirical comparison and the sensor-input ablation.
- `failure-modes.md` catalogues ≥ 5 failure modes.
- `rehearsal-notes.md` has 5 Q&A pairs.
- Wandb project `robotics-ml-mod-109-ex01` has run history for each (family, scene).
- The AnyGrasp step may be partially blocked by SDK access; if so, document and continue.

## Starter guidance

- **Isaac Sim's Isaac Lab examples include tabletop scenes**; start from those rather than building from scratch. The Franka tabletop scene in Isaac Lab is a good baseline.
- **Camera calibration matters** — the planners' depth-interpretation depends on it. Use the published Isaac Sim intrinsics (or your deployment's camera's) and record them.
- **Normalise the output format**: each family's grasp representation is slightly different. Write a conversion layer that puts every grasp into (position, quat, width, score) before running the evaluation.
- **GraspNet-1Billion baseline is the slowest** on CPU; budget time or use GPU for its inference.
- **Reflective / transparent objects** are the universal failure mode — do not expect any family to score > 40% on Scene 5. The exercise is measuring where the failure occurs, not fixing it.
- **The AnyGrasp SDK may require Linux + specific CUDA**; if your platform does not match, use the published GraspNet-1Billion weights as the AnyGrasp stand-in and document the gap.
- **Dex-Net 2.0 is depth-only**; its performance on scenes where depth is poor (transparent objects) is the published weakness. Expected.
- **Dex-Net 4.0's suction grasp** is the one that will win on flat objects (Scene 4) — predict this before running.
- **Trial count matters**: 1 trial per scene is noise. 10 trials captures the simulation stochasticity.

## Acceptance criteria

- [ ] 5 scenes built, documented in `scene-catalogue.md` with RGB + depth + pointcloud + calibration saved.
- [ ] All 4 grasp planners run on all 5 scenes; 10 trials per (family, scene) tuple in simulation.
- [ ] `grasp-eval-results.csv` has 200+ rows with latency, score, success.
- [ ] `portfolio-defence.md` includes the per-use-case empirical comparison AND the sensor-input ablation.
- [ ] Each disagreement with chapter 02 is defended with a measurement + hypothesis.
- [ ] `failure-modes.md` catalogues ≥ 5 failure modes with screenshots.
- [ ] `rehearsal-notes.md` has 5 substantive Q&A pairs.
- [ ] If the AnyGrasp SDK is blocked, the blocked status is documented and the exercise is still completable.

## Stretch goals

- **Run on your own deployment's depth sensor.** Replace the Isaac-Sim-rendered depth with depth from a Zivid, RealSense, or deployment-matched sensor. Compare the gap between sim-depth and real-depth results — this is the sim-to-real reality.
- **Add Equivariant Transporter-grasp** or another SE(3)-equivariant grasp planner from the research literature to the portfolio. Does equivariance actually help on your scenes? Measure.
- **Measure the "run the top-5 if top-1 fails" fallback** — does trying the top-5 sequentially improve success by 10 pp? 20 pp? This is the production fallback pattern most teams use.
- **Test with a tactile re-grasp signal** (chapter 06 preview). If the gripper closes on the top-1 grasp and tactile reports weak contact, re-attempt with top-2. Measure the lift from this closed-loop pattern.
- **Reproduce a published benchmark number.** Pick one GraspNet-1Billion published number; reproduce it on their held-out scenes. Report the exact gap and hypothesise the cause.
- **Author a "when to use each family" one-pager** suitable for pinning in the manipulation standard (chapter 08 section 4). Compress the exercise's findings into decision-grid format.
