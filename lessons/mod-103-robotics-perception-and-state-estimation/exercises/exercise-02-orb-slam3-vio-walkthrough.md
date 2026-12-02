# exercise-02: ORB-SLAM3 VIO Walkthrough (and a Kimera Scene-Graph Peek)

**Estimated effort:** 3 hours

## Objective

Build, calibrate, and run **ORB-SLAM3** on a public stereo-inertial dataset and (optionally, on hardware) a live stereo-inertial rig; evaluate the trajectory against ground truth with [`evo`](https://github.com/MichaelGrupp/evo). Then take a brief tour through the **Kimera + Hydra** metric-semantic SLAM pipeline on uHumans2 and inspect the published scene graph. By the end of this exercise the engineer is fluent reading an ORB-SLAM3 config, interpreting an APE / RPE report, and recognising the data products a semantic-SLAM pipeline hands downstream.

## Prerequisites

- Chapters 03 and 05.
- Ubuntu 22.04 or 24.04 host (or devcontainer) with CMake, GCC/Clang, Eigen, OpenCV ≥ 4.4, Pangolin, ROS 2 Humble/Iron recommended (not strictly required for the ORB-SLAM3 half).
- 30 GB of disk for datasets and build artefacts.
- A `python` env with `evo`.

## Problem statement

### Part A — Build ORB-SLAM3

1. Clone and build [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) (release mode). Use the current `master` or a tagged release; note the commit hash in your scratch repo's README.
2. Verify the build by running the monocular Example on a short EuRoC sequence. Confirm the Pangolin viewer renders.

### Part B — Stereo-inertial on EuRoC

3. Download EuRoC **MH_01_easy** (easy), **MH_03_medium** (medium), and **V2_02_medium** (fast-motion / aggressive) from the ASL dataset site.
4. Run the `stereo_inertial_euroc` example on each, using the shipped `EuRoC.yaml` config. Save the produced `*_f.txt` (per-frame trajectory) and `*_k.txt` (keyframe trajectory).
5. Re-format EuRoC's `state_groundtruth_estimate0` to the TUM format (`evo` reads it with `--t_offset` if needed).
6. Evaluate each run with `evo`:
   ```bash
   evo_ape tum gt_tum.txt orbslam3_traj.txt -a -s -p --plot_mode xy
   evo_rpe tum gt_tum.txt orbslam3_traj.txt -r trans_part -d 1 -u s
   ```
   Record **APE (RMSE)** and **RPE (per-second translational error)** for each sequence.

### Part C — Breaking and fixing ORB-SLAM3

7. Introduce three deliberate failures and record the behaviour:
   - Set `IMU.NoiseGyro` 10× too small. Does VI init still finish? How does trajectory RMSE change?
   - Set `IMU.NoiseGyro` 10× too large. Expect over-smoothing; measure.
   - Mis-specify the body-to-camera extrinsic by a 2 cm translation and 2° rotation. Measure the drift.
8. Restore the correct config and record the baseline numbers for the reference log.

### Part D — ORB-SLAM3 architecture inspection

9. Open the `Tracking.cc`, `LocalMapping.cc`, `LoopClosing.cc`, and `Atlas.cc` source files and answer in your write-up:
   - Which function in `Tracking.cc` fuses the IMU pre-integrated factor into the motion-only bundle adjustment?
   - Where does `LocalMapping.cc` call `Optimizer::LocalBundleAdjustment` and what keyframes does it include?
   - What is the structure of the Essential Graph used in `LoopClosing.cc`, and how does it relate to the covisibility graph?
   - What triggers map merging in `Atlas.cc` when place recognition succeeds against another map?
   - You do not need to trace every function — the goal is to be able to answer the above *from the source* in under 30 minutes.

### Part E — Kimera + Hydra on uHumans2 (reading tour)

10. Follow the Kimera-VIO-ROS build instructions (ROS 2 branch where available, else ROS 1 with the documented workflow) and build **Kimera-VIO**, **Kimera-Mesher**, **Kimera-Semantics**, and **Kimera-Multi** / **Hydra**.
11. Download a uHumans2 bag (the Kimera team documents the current download; follow the README).
12. Launch the pipeline on the bag. Inspect in RViz / Foxglove Studio:
    - `kimera/odom` — the VIO pose.
    - `kimera/mesh` — the sparse semantic mesh.
    - `kimera/semantic_map` — the TSDF voxel grid with per-voxel labels.
    - `hydra/scene_graph` — the dynamic scene graph, including layer labels (buildings → rooms → places → objects → agents).
13. Write a two-paragraph observation on (a) how the scene graph evolves as the robot moves and (b) which message type the robotics-engineer side would adopt to hand this graph to a downstream policy in chapter 07's output contract.

### Part F — Live stereo-inertial (optional)

If a stereo-inertial rig (e.g. RealSense D435i, ZED 2i + external IMU, Intel T265 — note the T265 is end-of-life) is available:

14. Calibrate with [Kalibr](https://github.com/ethz-asl/kalibr): AprilGrid, camera-IMU calibration mode, 30–60 s of excited motion. Produce the ORB-SLAM3 YAML directly from the Kalibr output.
15. Run ORB-SLAM3 live on the rig. Capture a 60 s walk and compare the published trajectory to a hand-measured room dimension or a motion-capture ground truth if available.
16. If live operation is not feasible, substitute a **re-recording** of ORB-SLAM3 on a self-captured rosbag; mark this clearly in your writeup.

## Requirements

- All build steps scripted (`build.sh`) so the exercise is reproducible.
- `evo` output saved as text + plot for every run.
- A `REPORT.md` writing up the three fault-injection experiments (Part C), the architecture inspection answers (Part D), and the scene-graph observations (Part E).
- All config files saved alongside the report; never edit `EuRoC.yaml` in-place without a copy.
- Log the ORB-SLAM3 commit hash and the exact Eigen / OpenCV / Pangolin versions used.

## Starter guidance

- Build ORB-SLAM3 **release** — the default Debug build is dramatically slower and you will mistake algorithmic issues for performance ones.
- EuRoC's stamp units are ns; convert to seconds before using `evo`.
- VI init takes 2–15 s depending on motion excitation. Expect no trajectory output at the start.
- When ORB-SLAM3 "loses tracking" mid-sequence, do not panic: the Atlas creates a new sub-map; the overall trajectory evaluation is still meaningful provided you align with `evo -a` or compare per-sub-map.
- For the fault injection experiments, change *one* parameter at a time and keep the rest at the baseline.
- The Kimera build is substantially heavier than ORB-SLAM3's; budget a solid hour for it first time, less thereafter.
- If Hydra / Kimera-DSG is not building cleanly, substitute inspection of `kimera/semantic_map` in RViz and write the scene-graph section conceptually — note explicitly in the report.

## Acceptance criteria

- [ ] ORB-SLAM3 built, running stereo-inertial on EuRoC MH_01 / MH_03 / V2_02.
- [ ] `evo` APE RMSE computed and reported per sequence; on MH_01 stereo-inertial, APE RMSE ≤ 15 cm (typical for a healthy ORB-SLAM3 run).
- [ ] Fault-injection experiments produce qualitatively expected results; writeup discusses why.
- [ ] Architecture-inspection answers written against the ORB-SLAM3 source.
- [ ] Kimera + (Hydra) pipeline inspected on uHumans2; scene-graph observations written.
- [ ] (Optional) Live stereo-inertial run produces a plausible trajectory on a 60 s walk; or re-recording is documented.
- [ ] `REPORT.md` is complete and legible.

## Stretch goals

- **Compare ORB-SLAM3 with VINS-Fusion.** Build both, run on the same sequence, measure APE / RPE, and write a one-paragraph comparison (feature-based vs. factor-graph loosely-coupled visual, with the engineering implications).
- **Replace DBoW2 with a learned place-recognition network** (NetVLAD, MixVPR). Compare loop-closure recall on a longer sequence.
- **Stress Kimera-RPGO.** Inject a false loop closure (two visually similar places far apart in `map` coordinates) and verify Kimera-RPGO rejects it where vanilla GTSAM would accept.
- **Allan-variance measurement.** Record a 4-hour stationary bag of your own IMU and compute Allan deviation; use the result to re-tune ORB-SLAM3's noise parameters and remeasure APE.
- **Scene-graph consumer prototype.** Build a tiny Python subscriber to the Hydra scene graph that prints the current room / place a given tracked agent is in; propose this as the shape of a chapter-07 contract field.
