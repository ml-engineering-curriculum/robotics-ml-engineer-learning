# Visual-Inertial Odometry and Metric-Semantic SLAM

## Motivation

A controlled, lab-only robot can live on a motion-capture ground truth or on wheel odometry that drifts a few centimetres per metre. A field robot cannot. The embodied-AI stack this track ships — a bimanual ALOHA cell, a mobile-manipulation platform, a legged robot in an outdoor environment, a drone — needs a *self-contained* pose estimate from cameras + IMU + (optionally) LiDAR, with loop closure, and with enough semantic awareness to label the map with navigation-relevant objects. That stack is **Visual-Inertial Odometry (VIO) and SLAM**.

This chapter opens the two reference systems the engineer should ship end-to-end on this track:

- **ORB-SLAM3** (Campos, Elvira, Gómez-Rodríguez, Montiel, Tardós — IEEE Transactions on Robotics 2021) — a feature-based, tightly-coupled visual-inertial SLAM system. It is the engineering backbone of a huge fraction of research and production monocular / stereo / RGB-D autonomy stacks.
- **Kimera** (Rosinol, Abate, Chang, Carlone — ICRA 2020, IJRR 2021) — a *metric-semantic* SLAM pipeline on top of a VIO front-end, fusing dense semantic segmentation into a 3-D mesh + a *dynamic scene graph* (Kimera-DSG / Hydra). This is the system the policy stack in mod-107 / mod-108 benefits from most directly: it hands downstream policies labelled 3-D geometry, not pixels.

LiDAR-first SLAM (Cartographer, RTAB-Map) is chapter 04; this chapter is the vision + IMU story.

## Learning objectives

- Build, calibrate, and run ORB-SLAM3 on a stereo-inertial dataset (EuRoC) and on a live stereo rig; export the trajectory and the map and measure drift against a benchmark.
- Read ORB-SLAM3's architecture — **Atlas** of multiple maps, tracking thread, local-mapping thread, loop-closing thread, place-recognition via DBoW2 — and know what each thread owns.
- Derive and understand **IMU pre-integration** (Forster et al., RSS 2015 / T-RO 2017) and the *maximum-a-posteriori* IMU initialisation ORB-SLAM3 performs.
- Build, run, and inspect **Kimera-VIO + Kimera-Mesher + Kimera-Semantics** (and / or **Hydra / Kimera-DSG**) on uHumans2; understand how 2-D semantic segmentations propagate to a 3-D metric-semantic mesh and a scene graph.
- Pick a VIO / SLAM system per platform (monocular, stereo, stereo-inertial, RGB-D, RGB-D-inertial) with an informed one-paragraph justification.

## Reading pointers

- Campos, Elvira, Gómez Rodríguez, Montiel, Tardós. *ORB-SLAM3: An accurate open-source library for visual, visual-inertial and multi-map SLAM*. IEEE T-RO 37(6), 2021. [paper + code](https://github.com/UZ-SLAMLab/ORB_SLAM3).
- Mur-Artal, Montiel, Tardós. *ORB-SLAM: a versatile and accurate monocular SLAM system*. IEEE T-RO 31(5), 2015. The lineage paper — read §III for the core ORB front-end still used.
- Mur-Artal, Tardós. *Visual-Inertial Monocular SLAM with Map Reuse*. IEEE RA-L 2017. Pre-cursor to ORB-SLAM3's VI initialisation.
- Forster, Carlone, Dellaert, Scaramuzza. *On-Manifold Preintegration for Real-Time Visual-Inertial Odometry*. IEEE T-RO 2017 (full) and RSS 2015 (short). The IMU pre-integrated factor every modern VIO is built on.
- Rosinol, Abate, Chang, Carlone. *Kimera: an open-source library for real-time metric-semantic localization and mapping*. ICRA 2020 and IJRR 2021. [paper + code](https://github.com/MIT-SPARK/Kimera).
- Hughes, Chang, Carlone. *Hydra: A real-time spatial perception system for 3D scene graph construction and optimization*. RSS 2022. The scene-graph layer on top of Kimera.
- Dellaert, Kaess. *Factor Graphs for Robot Perception*. Foundations and Trends in Robotics 6:1-2, 2017. The data-structure reference.
- Davide Scaramuzza's online lecture series on VIO (ETH VNAV / Zurich). Free; has the clearest IMU pre-integration intuition.

## Core concepts

### The VIO / SLAM problem statement

Given a sequence of image frames `Iₜ` (monocular, stereo, or RGB-D) and inertial measurements `(aₜ, ωₜ)` from an IMU rigidly attached to the same body frame, plus a calibration `T_bc` and intrinsics `K`, jointly estimate:

- the body trajectory `T_wb(t) ∈ SE(3)` at every keyframe,
- the IMU biases `b_a(t), b_ω(t) ∈ ℝ³`,
- a map of 3-D landmarks `p_k ∈ ℝ³` (feature-based) or a dense / semi-dense representation (mesh, TSDF, OctoMap).

The MAP objective is:

```
min  Σ_IMU  ‖pre_integrated(Tₖ₋₁, Tₖ, bₖ, uₖ₋₁:ₖ)‖_{Σ_IMU}²
   + Σ_vis  Σ_{k, l visible} ‖π(K, Tₖ, p_l) − zₖ,l‖_{Σ_vis}²
   + Σ_bias ‖bₖ − bₖ₋₁‖_{Σ_b}²
   + loop-closure factors, prior factors, GPS / wheel-odometry factors …
```

Three structural choices separate VIO systems:

1. **Loosely vs. tightly coupled.** Loose = IMU and vision are fused at the pose level (one feeds the other's estimate). Tight = the IMU raw measurements and vision re-projections sit as factors in the same optimisation. Tight is strictly more accurate — all production VIO is tight.
2. **Filter vs. optimisation.** MSCKF / OpenVINS keep an EKF-style belief with stochastic cloning of past poses. ORB-SLAM3 / Kimera-VIO / VINS-Fusion / OKVIS keep a factor graph with a fixed-lag window and a global pose-graph for loop closure. Optimisation-based wins on long trajectories once loops close; filter-based wins on CPU budget.
3. **Feature-based vs. direct vs. semi-direct.** ORB-SLAM3 is feature-based (ORB keypoints, descriptor matching). DSO (Engel, Koltun, Cremers) and LSD-SLAM are direct (minimise photometric error). SVO is semi-direct. Feature-based is the production default — it is the most robust to lighting change and the easiest to debug.

### ORB-SLAM3 architecture

ORB-SLAM3 keeps three threads plus persistent map data structures (Campos et al. §III). Internalise this diagram — it is what you will stare at in exercise 02:

- **Tracking thread** (per frame). Extract ORB features, match to the local map via DBoW2 bag-of-words + spatial constraints, estimate the current pose by minimising re-projection error against the local map + the pre-integrated IMU factor from the previous keyframe. Decide whether to insert a new keyframe.
- **Local-mapping thread** (per keyframe). Insert new keyframe into the covisibility graph, triangulate new map points from stereo / RGB-D or from past keyframes (monocular), run **local bundle adjustment** over the covisible keyframes + landmarks + IMU biases, cull redundant keyframes and low-quality map points.
- **Loop-closing + full BA thread** (background). Detect candidate loops with DBoW2 place recognition; verify geometrically with a Sim(3) solve (monocular has unknown scale; stereo / RGB-D have metric scale). On a verified loop, run **pose-graph optimisation** on the Essential Graph (a subset of the covisibility graph) and then a slower **full bundle adjustment** in a background thread.
- **Atlas (map database).** Multiple active and inactive maps. When tracking is lost, ORB-SLAM3 starts a new map and attempts place recognition against every map in the Atlas; successful recognition merges the maps with a Sim(3) alignment. This is the feature that distinguishes ORB-SLAM3 from ORB-SLAM2 — it is what lets the robot recover from kidnapping across a session.

**Place recognition — DBoW2 / bag-of-words.** Each keyframe's ORB descriptors are quantised against an offline-trained vocabulary (`ORBvoc.txt`); a keyframe is then a sparse histogram over visual words. Candidate loops are those whose histogram cosine similarity with the current keyframe exceeds a threshold; candidates are then geometrically verified. Scaling to multi-kilometre trajectories benefits from re-training the vocabulary on domain images, but the shipped `ORBvoc.txt` works for most indoor / outdoor scenes.

**Monocular scale.** A monocular VIO has an unobservable global scale until the IMU accelerometer provides gravity-aligned specific force over a motion with enough **excitation** (non-constant acceleration, non-trivial rotation). ORB-SLAM3 runs a *dedicated IMU initialisation* that is a MAP problem over scale, gravity direction, and biases from the first 2–10 s of data; it refines initialisation twice more during the first ~15 s. If you launch with a stationary robot and never move, VI initialisation never finishes — a classic bug.

### IMU pre-integration (Forster et al.)

Between two keyframes `i` and `j` separated by Δt and many IMU samples, the IMU observation is a relative-motion constraint on `(Rᵢ, pᵢ, vᵢ, bᵢ)` and `(Rⱼ, pⱼ, vⱼ, bⱼ)`. The naïve approach integrates raw IMU samples from scratch every time you re-linearise `bᵢ` — unaffordable. Forster et al. construct a *pre-integrated* quantity (ΔRᵢⱼ, Δvᵢⱼ, Δpᵢⱼ) that depends on the IMU samples and on the **bias at linearisation time** `b̃ᵢ`, with explicit Jacobians `∂Δ/∂b` so that when you re-linearise `b` you *correct* the pre-integrated value instead of re-integrating.

Four engineering consequences:

1. **IMU sample rate matters.** Below ~100 Hz the pre-integrated noise covariance grows too fast and the gain over pure visual SLAM evaporates. ORB-SLAM3 expects ≥ 200 Hz on the IMU.
2. **Bias random walk is a hyper-parameter.** `(σ_a, σ_ω, σ_ba_rw, σ_bω_rw)` comes from the IMU datasheet or from an Allan variance measurement. Hand-rolled "seems fine" values are the single most common cause of divergent VIO.
3. **Gravity direction has to be initialised.** ORB-SLAM3 solves for it in its VI initialisation; Kimera-VIO expects a `lower_mag_cov` trick or an initial stationary window.
4. **IMU biases drift slowly.** The factor graph keeps them as state variables with a Gauss-Markov random walk prior; expect them to vary ± a few mg / a few mrad/s over a session.

Pre-integration is derivable from the IMU kinematic equations — Forster et al. derive it in SO(3) (right-trivialisation, Lie-algebra right-Jacobians) and extend to a bias-aware form. Read §IV of the T-RO paper slowly; it is the dense but foundational piece.

### Platform recipe for ORB-SLAM3

| Sensor configuration | ORB-SLAM3 mode | Scale | Notes |
| --- | --- | --- | --- |
| Monocular camera | `monocular` | unknown | Shape-only; good for indoor rooms, not for metric navigation |
| Stereo camera | `stereo` | metric | Robust baseline; needs calibration ≤ 1 pixel RMS |
| RGB-D | `rgbd` | metric | Depth noise model matters at > 3 m |
| Monocular + IMU | `monocular-inertial` | metric (after VI init) | Needs motion excitation to initialise |
| Stereo + IMU | `stereo-inertial` | metric | Most robust combination for ground / air platforms |
| RGB-D + IMU | `rgbd-inertial` | metric | Preferred for indoor mobile manipulation |

Tuning knobs that matter in production:

- `ORBextractor.nFeatures` — 1200 for 640×480 live, 2000 for datasets or 1280×720.
- `ORBextractor.scaleFactor` / `nLevels` — 1.2 and 8 are canonical; raise `nLevels` for high-resolution images.
- `IMU.NoiseGyro`, `IMU.NoiseAcc`, `IMU.GyroWalk`, `IMU.AccWalk` — from Allan variance; wrong values here fail VI init silently.
- `IMU.T_b_c1` — extrinsic from body / IMU to camera 1. Use Kalibr or allan_variance_ros to get this to < 1 mm / < 0.1° accuracy.

### Kimera and the metric-semantic layer

Kimera is a *pipeline* on top of a VIO front-end:

1. **Kimera-VIO** — a GTSAM-backed, tightly-coupled visual-inertial odometry module using IMU pre-integration and sparse ORB-like landmarks; conceptually similar to ORB-SLAM3's local-BA window but structured around GTSAM factor graphs so the rest of Kimera can plug its own factors in.
2. **Kimera-RPGO (Robust Pose Graph Optimisation).** Dynamic covariance scaling + incremental consistent-measurement-set (ICMS) selection to reject false loop closures. Kimera's answer to the "a wrong loop makes the whole map inconsistent" failure mode in vanilla SLAM.
3. **Kimera-Mesher.** Takes VIO keyframes + sparse 3-D landmarks and builds a *fast 3-D mesh* (Delaunay on landmark projections). The mesh is what makes Kimera *metric* in a way raw landmarks aren't.
4. **Kimera-Semantics.** A dense 3-D TSDF (Truncated Signed Distance Field) with per-voxel semantic labels fused from 2-D semantic segmentation of the keyframes. Uses Voxblox as the TSDF backbone. You **bring your own 2-D semantic segmentor** — chapter 06's handoff from the `computer-vision-engineer` track supplies it (SAM 2 masks, CV-grade semantic segmentation, SegFormer / Mask2Former, etc.).
5. **Kimera-DSG / Hydra.** A *3-D dynamic scene graph* — a hierarchical representation with layers for buildings, rooms, places, objects, agents — maintained in real-time as the robot moves. This is the data structure the mod-108 VLA policies and mod-107 long-horizon RL policies most readily consume.

Kimera's value for this track is that it packages the *perception-to-semantic-map* loop as a single system the policy layer can treat as an upstream module. It is the closest off-the-shelf implementation of the "perception + state estimation output contract" chapter 07 defines.

### Platform recipe for Kimera / Hydra

- Needs a **stereo-inertial** (or RGB-D-inertial) rig plus a 2-D semantic segmentor on each keyframe. `realsense` D435i + a GPU running a small SegFormer or Mask2Former is a working minimum.
- Expect **2–4× the compute** of ORB-SLAM3 — Kimera-Semantics runs a per-voxel TSDF fusion and Hydra maintains the scene graph.
- Validate against **uHumans2** (the Kimera team's indoor simulation benchmark with ground-truth trajectory and semantic labels) before porting to a real robot.
- For outdoor / larger-scale, Kimera-Multi (Tian et al. 2022) extends to decentralised multi-robot operation; it is cited in resources but not required reading.

### Non-ORB-SLAM3 alternatives you should know exist

- **VINS-Mono / VINS-Fusion** (Qin et al., HKUST). Monocular / stereo-inertial, factor-graph-based, strong on drones. Widely used in open-source autopilots.
- **OpenVINS** (Geneva et al., RPNG UDel). MSCKF-family filter-based VIO; very CPU-cheap and used on compute-constrained platforms.
- **OKVIS / OKVIS2** (Leutenegger et al., ETH / Smarter-robotics). Stereo-inertial factor-graph, a lineage the engineer should recognise.
- **DSO / DSO + IMU, LSD-SLAM, SVO 2** — direct / semi-direct methods. More accurate in texture-poor scenes, less robust to lighting changes.
- **DROID-SLAM** (Teed & Deng, NeurIPS 2021) — deep-learning-based dense SLAM; emerging research direction, not yet production.

Pick ORB-SLAM3 as the default on this track; justify any alternative in writing.

## Concrete example — running ORB-SLAM3 on EuRoC MH_01

The quickest reproducible loop is the EuRoC MH_01_easy stereo-inertial sequence:

```bash
# Build ORB-SLAM3 (release)
git clone --recursive https://github.com/UZ-SLAMLab/ORB_SLAM3.git
cd ORB_SLAM3 && ./build.sh

# Download EuRoC MH_01_easy (ASL dataset)
mkdir -p ../datasets && cd ../datasets
wget http://robotics.ethz.ch/~asl-datasets/ijrr_euroc_mav_dataset/machine_hall/MH_01_easy/MH_01_easy.zip
unzip MH_01_easy.zip

# Run stereo-inertial
cd ../ORB_SLAM3/Examples/Stereo-Inertial
./stereo_inertial_euroc \
    ../../Vocabulary/ORBvoc.txt \
    ./EuRoC.yaml \
    ../../../datasets/MH_01_easy \
    ./EuRoC_TimeStamps/MH01.txt \
    MH_01_stereo_inertial
```

The expected trajectory is saved to `MH_01_stereo_inertial_f.txt` and `_k.txt` (frame and keyframe). Score against EuRoC's Vicon ground truth (`state_groundtruth_estimate0`) using [`evo`](https://github.com/MichaelGrupp/evo):

```bash
pip install evo
evo_ape tum MH_01_stereo_inertial_f.txt mh_gt.tum -a -s -p --plot_mode xy
```

A healthy stereo-inertial run on MH_01 should deliver sub-10 cm **RMSE Absolute Pose Error (APE)** over the ~80 m trajectory. If it is > 30 cm, suspect: (a) calibration drift — rerun with the ORB-SLAM3-provided `EuRoC.yaml`, (b) IMU noise parameters — check against the IMU datasheet, (c) initialisation — confirm the IMU init completed before trusting the output.

## Concrete example — Kimera on uHumans2

```bash
# Clone + build Kimera-VIO + Kimera-Semantics + friends (see the Kimera-VIO-ROS README)
git clone --recursive https://github.com/MIT-SPARK/Kimera-VIO-ROS.git
# ... follow the ROS 2 build instructions in the repo (long-form) ...

# Download uHumans2 (Kimera team's semantic benchmark)
# (See https://github.com/MIT-SPARK/Kimera for current download link.)

# Launch (Kimera-VIO + Mesher + Semantics + RPGO) on a uHumans2 rosbag
ros2 launch kimera_vio_ros kimera_vio_ros_uhumans2.launch.yaml \
    rosbag_path:=./uHumans2_apartment_scene.bag
```

The system publishes:

- `kimera/odom` — VIO pose at ~10 Hz.
- `kimera/mesh` — sparse semantic mesh.
- `kimera/map` — semantic TSDF-backed voxel grid.
- `hydra/scene_graph` — Hydra's layered scene graph.

Exercise 02 fleshes this out and asks the engineer to inspect the scene graph.

## Common bugs the engineer debugs quarterly

- **Pre-integrated IMU covariance explodes.** IMU noise σ's too small, or integration window too long between keyframes. Fix: re-measure Allan variance; keep keyframe spacing below ~0.5 s under aggressive motion.
- **Monocular VI init never finishes.** Robot is stationary during startup; the accelerometer never sees enough excitation to resolve scale + gravity + biases. Fix: move the robot in a figure-eight for 10 s before expecting a map.
- **Loop closures corrupt the global map.** False positives from DBoW2. Fix: raise `ORBSLAM3.LoopConfidenceThreshold`, or use Kimera-RPGO's robust pose-graph (dynamic covariance scaling + ICMS) instead of vanilla GTSAM `LevenbergMarquardtOptimizer`.
- **Tracking lost in a corridor.** Texture-poor environment — feature-based SLAM dies. Fix: add markers (ArUco, April-Tag) as fallback measurements, switch to direct / semi-direct methods, or add a LiDAR (chapter 04).
- **Scale drift on monocular.** VI initialisation under-constrained scale; the IMU biases absorbed some of the scale error. Fix: ensure VI init completes (ORB-SLAM3 runs three phases — wait for all three before publishing poses), or switch to stereo.
- **Extrinsic calibration bias.** Body-to-camera extrinsic off by 1–2 cm → persistent re-projection residual that the filter interprets as drift. Fix: Kalibr (ETH), with chequerboard + IMU-shake sequence; verify `T_b_c` to < 3 mm / < 0.1° RMS before shipping.
- **ROS 2 time sync.** The IMU and camera timestamps drift. Chapter 05 opens hardware triggering and PTP; before then, suspect this on every unreasonable VIO failure.

## Summary

- **ORB-SLAM3** is the engineering-depth reference for feature-based tightly-coupled visual-inertial SLAM across monocular / stereo / RGB-D, with or without IMU; its Atlas and local-/full-BA architecture are what every working-depth engineer in this field knows.
- **IMU pre-integration (Forster et al.)** is the mechanism that makes tight VIO affordable; the engineer must know its state augmentation (bias terms) and its sensitivity to IMU noise parameters.
- **Kimera + Hydra** lift VIO into a metric-semantic SLAM + dynamic scene graph pipeline consumable by downstream policies; Kimera is the closest off-the-shelf "perception-plus-state-estimation output contract" for mod-107 / mod-108.
- Platform choice: stereo-inertial is the default on wheels / legs; monocular-inertial on drones with aggressive motion; RGB-D-inertial on indoor mobile manipulation.
- Deep dense-direct / learning-based SLAM (DROID-SLAM, deep feature matchers, neural-radiance-field SLAM) is research-adjacent; the `computer-vision-engineer` peer owns that depth (chapter 06 closes this boundary).

Chapter 04 switches sensor modality: 2-D and 3-D LiDAR SLAM with Cartographer and RTAB-Map, and how to pick between the vision stack of this chapter and the LiDAR stack of the next one per platform.
