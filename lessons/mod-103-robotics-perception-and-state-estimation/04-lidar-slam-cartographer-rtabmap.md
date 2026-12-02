# 2-D and 3-D LiDAR SLAM — Cartographer and RTAB-Map

## Motivation

Visual-inertial SLAM (chapter 03) wins on a budget-friendly sensor stack and on scenes with rich texture. It loses in low-texture corridors, dust, direct sun on dark surfaces, aggressive lighting change, and in any environment where sub-centimetre metric accuracy is required at range. LiDAR SLAM wins exactly those environments. Mobile robots in warehouses, automated forklifts, AMRs, agricultural robots, autonomous shuttles, and most indoor delivery platforms are LiDAR-first. Many outdoor legged robots and ADAS stacks are LiDAR + vision + IMU fused.

This chapter opens the two reference LiDAR SLAM systems the engineer should ship end-to-end:

- **Google Cartographer** — the canonical 2-D (and 3-D) real-time LiDAR SLAM with sub-map-based pose-graph optimisation. The production default for 2-D warehouse-style robots and RGB-D hand-held mapping.
- **RTAB-Map** — Mathieu Labbé's appearance-based LiDAR + RGB-D SLAM with memory-managed long-term operation. Preferred when you need a large-scale, mixed RGB-D / LiDAR / stereo stack and a long-horizon memory model.

The chapter also tours the LOAM / LeGO-LOAM / LIO-SAM / FAST-LIO lineage so the engineer recognises what state-of-the-art 3-D LiDAR SLAM looks like in current research, and closes with a platform-selection table and a feature-fusion note for the next chapter.

## Learning objectives

- Build, calibrate, and run **Cartographer** on a 2-D LiDAR + IMU + odometry mobile base; understand the local sub-map SLAM, the global pose-graph with branch-and-bound scan matching, and how to tune `MAP_BUILDER` / `TRAJECTORY_BUILDER` Lua options.
- Build, calibrate, and run **RTAB-Map** on a stereo or RGB-D-inertial rig with optional LiDAR; understand the short-term, working, and long-term memory separation and the appearance-based loop closure.
- Understand **scan matching** (ICP, point-to-plane ICP, correlative scan matching, NDT); know when each is used.
- Know the current open-source 3-D LiDAR SLAM landscape — LOAM, LeGO-LOAM, LIO-SAM, FAST-LIO (1, 2) — and recognise their place in the research-to-production spectrum.
- Pick a SLAM system per platform (warehouse AMR, legged outdoor robot, drone with LiDAR, indoor mobile manipulator) against the vision stack of chapter 03 with a written one-paragraph justification.

## Reading pointers

- Wolfgang Hess, Damon Kohler, Holger Rapp, Daniel Andor. *Real-Time Loop Closure in 2D LIDAR SLAM*. ICRA 2016. The Cartographer paper. [Open-source code](https://github.com/cartographer-project/cartographer) (Google-archived; community-maintained forks on `cartographer-project` are the production branch).
- Mathieu Labbé, François Michaud. *RTAB-Map as an open-source lidar and visual simultaneous localization and mapping library for large-scale and long-term online operation*. Journal of Field Robotics 36(2), 2019. [Project page](http://introlab.github.io/rtabmap/).
- Mathieu Labbé, François Michaud. *Appearance-Based Loop Closure Detection for Online Large-Scale and Long-Term Operation*. IEEE T-RO 29(3), 2013. The memory-management + loop-closure foundation of RTAB-Map.
- Ji Zhang, Sanjiv Singh. *LOAM: Lidar odometry and mapping in real-time*. RSS 2014. The feature-based 3-D LiDAR odometry lineage.
- Tixiao Shan, Brendan Englot, Drew Meyers, Wei Wang, Carlo Ratti, Daniela Rus. *LIO-SAM: Tightly-coupled Lidar Inertial Odometry via Smoothing and Mapping*. IROS 2020. The factor-graph-tight LiDAR-inertial baseline.
- Wei Xu, Yixi Cai, Dongjiao He, Jiarong Lin, Fu Zhang. *FAST-LIO2: Fast Direct LiDAR-inertial Odometry*. IEEE T-RO 38(4), 2022. The current compute-efficient state-of-the-art for embedded LiDAR-inertial.
- Peter Biber, Wolfgang Straßer. *The Normal Distributions Transform: A new approach to laser scan matching*. IROS 2003. The NDT canonical reference.
- Aleksandr Segal, Dirk Hähnel, Sebastian Thrun. *Generalized-ICP*. RSS 2009. The point-to-plane / GICP lineage.
- Edwin B. Olson. *Real-time correlative scan matching*. ICRA 2009. The scan-matching method Cartographer uses in its local SLAM and in its global branch-and-bound.

## Core concepts

### Scan matching — the LiDAR counterpart to feature matching

Where visual SLAM minimises re-projection error of 2-D features against 3-D landmarks, LiDAR SLAM minimises **geometric error between two scans**. Four algorithms the engineer should recognise:

- **ICP (Iterative Closest Point).** Associate each point in scan `A` with its nearest neighbour in scan `B`; solve for the `SE(3)` that minimises the sum of squared point-to-point distances; iterate. Simple, slow to converge, sensitive to outliers.
- **Point-to-plane ICP.** Uses the surface-normal of the target scan's point. Converges in far fewer iterations and is robust to small misalignment on planar surfaces. Preferred for structured indoor environments.
- **GICP (Generalised ICP).** Treats both scans as distributions; combines point-to-point and point-to-plane as a Gaussian-on-Gaussian match. Default in `small_gicp` / `fast_gicp` libraries.
- **Correlative scan matching (Olson 2009).** Grid-based maximum-likelihood match of a scan against a probability map; globally searchable via branch-and-bound. This is what Cartographer uses for its local scan matcher and (in branch-and-bound form) for its global loop closure.
- **NDT (Normal Distributions Transform).** Partition the reference scan into a voxel grid; each voxel holds a Gaussian over the points inside; match the next scan by maximising the log-likelihood of its points under the voxelised Gaussian mixture. Used in autoware and some outdoor stacks.

For 2-D warehouse robots the correlative + NDT family is the production default; for 3-D outdoor LiDAR the GICP + point-to-plane family is the default.

### Cartographer — 2-D and 3-D SLAM

Cartographer separates **local SLAM** from **global SLAM** (Hess et al. §III):

- **Local SLAM.** Scans are inserted into a **sub-map** (a probability grid) via correlative scan matching + Ceres-based pose refinement. Each sub-map accumulates ~100 scans before it is "finished"; sub-maps overlap by design.
- **Global SLAM.** A pose-graph optimisation over **sub-map poses** + **scan poses** with **inter-sub-map constraints** discovered by branch-and-bound scan matching. Loop closures become new constraint edges; the graph is re-solved (sparse Levenberg-Marquardt via Ceres) in a background thread.

Key points to internalise:

- **Sub-maps, not scans, are the global-map primitive.** This is what keeps the global optimisation tractable over a kilometre-scale map.
- **Branch-and-bound scan matching** (Hess et al. §IV-C) is the engineering contribution that makes real-time global loop closure affordable on 2-D LiDAR.
- **Odometry and IMU are optional but hugely helpful.** Cartographer can run on LiDAR alone, but an IMU-stabilised pose estimate collapses the search space for scan matching and lets a 3-D configuration work at all.
- **The Lua configuration is the UI.** Production tuning — `MAP_BUILDER.use_trajectory_builder_2d`, `TRAJECTORY_BUILDER_2D.min_range` / `max_range`, `TRAJECTORY_BUILDER_2D.use_imu_data`, `TRAJECTORY_BUILDER_2D.submaps.num_range_data`, `POSE_GRAPH.optimize_every_n_nodes` — all live in a single Lua file and are the first thing a reviewer reads.

**Platform guidance:**

- **2-D LiDAR + wheel odometry + IMU + flat floor**: `use_trajectory_builder_2d = true`, `submaps.num_range_data = 90`, `optimize_every_n_nodes = 90`. This is the warehouse AMR / mobile-base recipe.
- **3-D LiDAR + IMU** (hand-held scanner, drone with Velodyne / Ouster): `use_trajectory_builder_3d = true`; expect to tune `TRAJECTORY_BUILDER_3D.submaps.num_range_data` lower (~ 50–80) and to raise `TRAJECTORY_BUILDER_3D.ceres_scan_matcher`'s translation / rotation weights significantly.
- **ROS 2 integration**: the `cartographer_ros` package is the canonical wrapper and expects `/scan`, `/imu`, and (optionally) `/odom` topics with tight timing. Chapter 05 is where the timing story is paid for.

### RTAB-Map — long-term + mixed-sensor SLAM

RTAB-Map (Labbé & Michaud 2013, 2019) is architecturally orthogonal: appearance-based loop closure with explicit **memory management**. The engineer should know its three memory tiers:

- **Short-Term Memory (STM).** The last ~30 nodes. Always considered for local pose-graph refinement.
- **Working Memory (WM).** Older nodes that remain candidate-worthy for loop closure.
- **Long-Term Memory (LTM).** Nodes serialised to disk; swapped back into WM only when the robot revisits an area with similar bag-of-words signature. This is what lets RTAB-Map run for days without the loop-closure search growing without bound.

Loop-closure detection is a Bayesian filter over a bag-of-visual-words signature of each node (similar in spirit to DBoW2 but with the memory-tier update rule). Verified loops become constraints on an underlying pose-graph (TORO / GTSAM / g2o selectable backends — GTSAM is the current default).

RTAB-Map accepts an unusually wide variety of sensor combinations: RGB-D, stereo, monocular, 2-D LiDAR, 3-D LiDAR, RGB-D + LiDAR + wheel odometry + IMU, with the fusion done via the same pose-graph structure. The library's RViz plugin (`rtabmap_viz`) is one of the best-in-class SLAM inspection UIs — the engineer should build muscle memory for it in exercise 03.

**When to choose RTAB-Map over Cartographer:**

- Multi-session / long-term operation where you need a robot that remembers maps across power cycles.
- Mixed-sensor rigs where you want *one* SLAM backend taking RGB-D + LiDAR + odometry.
- 3-D photogrammetric reconstructions — RTAB-Map's output mesh / point cloud is straightforward to export.

**When Cartographer wins:**

- Pure 2-D LiDAR warehouse / AMR.
- You want a single-purpose, well-tuned pose-graph SLAM with no memory tiering, and the extra RGB-D features of RTAB-Map are overkill.
- You trust Google's upstream (or a community fork) more than the RTAB-Map single-maintainer model for your risk profile.

### The 3-D LiDAR-inertial lineage

For dense outdoor 3-D mapping (legged robots, drones with LiDAR, autonomous vehicles), the production research lineage runs:

- **LOAM** (Zhang & Singh 2014). Feature-based (edge + plane features), split high-frequency odometry + low-frequency mapping. The ancestor of the family. Non-permissive license; the community has moved on but the paper is still the clearest conceptual ancestor.
- **LeGO-LOAM** (Shan & Englot 2018). LOAM with ground-segmentation and a lighter-weight back-end for ground vehicles.
- **LIO-SAM** (Shan et al. 2020). Tightly-coupled LiDAR + IMU + GPS factor-graph on GTSAM. The strongest "textbook" LiDAR-inertial baseline — reads the IMU pre-integration story of chapter 03 in LiDAR's measurement model.
- **FAST-LIO / FAST-LIO2** (Xu & Zhang 2021; Xu, Cai, et al. 2022). An iterated-EKF-based LiDAR-inertial odometry with the key engineering trick that point-to-plane residuals are evaluated against an incremental **ikd-tree**; dramatically faster than GICP-based baselines. The current default for embedded LiDAR-inertial SLAM.
- **Open3D-SLAM** (ETH Legged Robotics), **DLO / DLIO** (Chen et al.), **Point-LIO** (Zhang et al.) — current active variations worth being aware of.

These systems are closer to research code than Cartographer / RTAB-Map — the engineer should read LIO-SAM and FAST-LIO2 as reference implementations of the factor-graph and iterated-EKF depth chapter 02 opened, and adopt them by preference when the platform has a 3-D LiDAR and the application is outdoor / unstructured.

### The vision-vs-LiDAR platform decision

A one-table summary the engineer should internalise and be able to justify in a paragraph:

| Platform | Primary SLAM stack | Secondary | Notes |
| --- | --- | --- | --- |
| Warehouse 2-D AMR | Cartographer 2-D | AMCL on a pre-built map | Prefer a pre-built map in production; Cartographer for the one-shot map-making run |
| Outdoor legged / quadruped | FAST-LIO2 / LIO-SAM | Kimera-VIO (chapter 03) for texture-rich fallback | Many outdoor platforms run both and compare |
| Indoor mobile manipulator | RTAB-Map (RGB-D + LiDAR) or Cartographer 2-D | ORB-SLAM3 RGB-D-inertial for VIO | Mod-109 context |
| Drone (indoor) | ORB-SLAM3 monocular-inertial | VINS-Fusion | Payload budget wins over LiDAR |
| Drone (outdoor, mapping) | FAST-LIO2 | LIO-SAM | Payload headroom for LiDAR; outdoor VIO is harder |
| Humanoid | Kimera-VIO + proprioception; or LIO-SAM if LiDAR present | Invariant-EKF on IMU + contact (ch. 02) | Dual-use base-state estimator |
| Automotive / ADAS | Vendor stack (cf. Autoware); LIO-SAM or Nav2's sensors| — | Deferred; the full ADAS stack is outside this track |

Chapter 05 opens the sensor-fusion engineering that often makes "primary + secondary + fusion" better than either alone.

### Where LiDAR SLAM hands off to the policy / controller

Both Cartographer and RTAB-Map publish:

- A **pose** at ~10–50 Hz in an inertial frame (`map` → `base_link`).
- A **map** — occupancy grid (2-D) or point cloud / mesh (3-D) — plus a **submap set** or a **pose-graph** that is being refined in the background.

The downstream navigation / planning layer (Nav2, MoveIt, planners in the controller track) reads the pose and the map through the TF2 tree and the costmap plugins. Chapter 07 writes the output contract the policy layer consumes; this chapter notes that the map layer is where loop closures introduce *discrete jumps* — a published map pose can shift by tens of centimetres on a verified loop. Any policy or controller that integrates the map pose over time needs to tolerate this jump (common fix: use `odom` → `base_link` for high-rate control and `map` → `odom` corrections at lower rate; the `nav2` stack is architected around this split).

## Concrete example — minimal Cartographer config (2-D)

The following Lua file is a usable baseline for a differential-drive base with a 2-D LiDAR + IMU + wheel odometry. Exercise 03 extends it.

```lua
include "map_builder.lua"
include "trajectory_builder.lua"

options = {
  map_builder = MAP_BUILDER,
  trajectory_builder = TRAJECTORY_BUILDER,

  map_frame = "map",
  tracking_frame = "imu_link",
  published_frame = "odom",
  odom_frame = "odom",
  provide_odom_frame = false,
  publish_frame_projected_to_2d = true,
  use_odometry = true,
  use_nav_sat = false,
  use_landmarks = false,
  num_laser_scans = 1,
  num_multi_echo_laser_scans = 0,
  num_subdivisions_per_laser_scan = 1,
  num_point_clouds = 0,

  lookup_transform_timeout_sec = 0.2,
  submap_publish_period_sec = 0.3,
  pose_publish_period_sec = 5e-3,
  trajectory_publish_period_sec = 30e-3,

  rangefinder_sampling_ratio = 1.,
  odometry_sampling_ratio = 1.,
  fixed_frame_pose_sampling_ratio = 1.,
  imu_sampling_ratio = 1.,
  landmarks_sampling_ratio = 1.,
}

MAP_BUILDER.use_trajectory_builder_2d = true

TRAJECTORY_BUILDER_2D.min_range = 0.3
TRAJECTORY_BUILDER_2D.max_range = 25.
TRAJECTORY_BUILDER_2D.missing_data_ray_length = 5.
TRAJECTORY_BUILDER_2D.use_imu_data = true
TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching = true
TRAJECTORY_BUILDER_2D.motion_filter.max_distance_meters = 0.1
TRAJECTORY_BUILDER_2D.motion_filter.max_angle_radians = math.rad(0.5)
TRAJECTORY_BUILDER_2D.submaps.num_range_data = 90

POSE_GRAPH.optimize_every_n_nodes = 90
POSE_GRAPH.constraint_builder.min_score = 0.65
POSE_GRAPH.constraint_builder.global_localization_min_score = 0.7

return options
```

Three things to study:

1. **Frame tree** (`map_frame`, `tracking_frame`, `published_frame`, `odom_frame`) is the contract with the rest of the ROS 2 TF2 tree. Getting it wrong is the top class of Cartographer bug reports.
2. **Motion filter thresholds** control when a new scan enters a sub-map; tune them with the sensor's real noise floor, not from folklore.
3. **`POSE_GRAPH.constraint_builder.min_score` + `global_localization_min_score`** govern false-loop-closure suppression. Raising them trades recall for precision; a false loop can corrupt the whole global map.

## Common bugs the engineer debugs quarterly

- **TF tree inconsistency.** Multiple SLAM nodes publishing to `map` → `odom` simultaneously, or `odom_frame`'s rate not keeping up with the controller. Fix: single-publisher invariant, log `tf2_echo map odom` periodically.
- **IMU biases not pre-calibrated.** Both Cartographer and Kimera assume the IMU is roughly bias-stable at launch. Fix: a short stationary window pre-flight, or integrate IMU pre-calibration via `imu_filter_madgwick` or `allan_variance_ros`.
- **LiDAR time-stamp bug.** The LiDAR driver publishes scans timestamped at the end of the sweep while the IMU is time-stamped at the midpoint, introducing a scan-period offset. Fix: deskew explicitly (the LIO-SAM / FAST-LIO2 way) or set the driver's time-stamp policy to the sweep midpoint.
- **Loop closures corrupt the map.** Two hallways look alike; branch-and-bound finds a false match. Fix: raise `min_score`, pre-build landmark fiducials, or switch to RTAB-Map's appearance-based loop closure which typically has better precision.
- **Map holes.** A moving object (person walking across the LiDAR) is baked into the map. Fix: Cartographer's probability grid naturally decays, but explicit dynamic-object masking (see Removert, DynaMap) is the production answer for dense environments.
- **Memory grows without bound in RTAB-Map.** STM / WM thresholds not configured; LTM is not being flushed. Fix: `Mem/STMSize`, `Mem/UseIncrementalMemory`, `Mem/ImagePreDecimation` — see RTAB-Map parameter docs.

## Summary

- **Cartographer** and **RTAB-Map** are the two reference open-source SLAM systems this track adopts; Cartographer wins 2-D warehouse / AMR scale, RTAB-Map wins mixed-sensor / long-term operation.
- **Scan matching** — ICP, point-to-plane ICP, GICP, correlative, NDT — is the LiDAR analogue of feature matching; Cartographer uses correlative + branch-and-bound, most 3-D LiDAR stacks use GICP / point-to-plane variants.
- The **3-D LiDAR-inertial lineage** — LOAM → LeGO-LOAM → LIO-SAM → FAST-LIO2 — is the current research-to-production state-of-the-art for outdoor 3-D LiDAR SLAM and is worth adopting on legged / drone platforms with a LiDAR.
- **Platform selection** between the vision stack (chapter 03) and the LiDAR stack is a textured-vs-structured-environment question; many production platforms run both and fuse.
- **Loop closures** are the mechanism that keeps global maps consistent and *also* the mechanism that corrupts a map when they fire falsely — min-score thresholds, robust pose-graph (Kimera-RPGO, chapter 03), and appearance verification (DBoW2, RTAB-Map) are the production defences.

Chapter 05 zooms out from any single SLAM system to the multi-sensor fusion pipeline the SLAM backends sit inside — calibration, time synchronisation, and latency budgets across RGB / depth / LiDAR / IMU / tactile / force-torque / joint-encoder modalities.
