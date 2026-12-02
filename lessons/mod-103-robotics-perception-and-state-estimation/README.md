# mod-103-robotics-perception-and-state-estimation: Robotics Perception, State Estimation, and Sensor Fusion

**Estimated effort:** 12 hours

## What this module does

Opens implementation depth on the perception and state-estimation substrate that sits between the classical-control stack of mod-102 and the learned-policy stack of mod-106 / mod-107 / mod-108. The engineer leaves this module able to ship a recursive Bayes-filter stack (EKF / UKF / particle filter) for robot localisation, run visual-inertial SLAM (ORB-SLAM3) and metric-semantic SLAM (Kimera + Hydra), run 2-D / 3-D LiDAR SLAM (Google Cartographer, RTAB-Map), pick between these per platform, fuse multi-modal sensors (RGB / depth / LiDAR / IMU / tactile / force-torque / joint-encoder) with explicit calibration + time-synchronisation + latency budgets, consume the deep-CV perception layer the `computer-vision-engineer` peer owns via a published contract, and author the perception + state-estimation output contract the downstream policy / controller stack consumes.

Deep CV depth — detector / segmentor / tracker / VLM-grounded detection / SAM 2 internals and training — is the scope of the `computer-vision-engineer` peer track and is explicitly deferred. Formal control-theory proofs on the composite perception-in-the-loop system (Lyapunov / passivity / CBF syntheses) are the scope of the planned `robotics-controls-engineer` track.

## Learning objectives

- Ship a Bayes-filter stack — EKF / UKF / particle filter — for robot localisation and state estimation; read Thrun / Burgard / Fox *Probabilistic Robotics* chapters 1–9 at engineer depth.
- Ship visual-inertial odometry with ORB-SLAM3 and metric-semantic SLAM with Kimera; ship 2D/3D LiDAR SLAM with Google Cartographer / RTAB-Map; pick between them per platform.
- Ship multi-modal sensor fusion in-the-loop — RGB / depth / LiDAR / IMU / tactile / force-torque / joint-encoder — with explicit calibration + time-synchronisation + latency budgets.
- Consume the deep-CV perception layer (detection, segmentation, tracking, VLM-based grounding, SAM 2 promptable segmentation) authored by `computer-vision-engineer` (peer) via a published perception-contract (bounding boxes / masks / grasps / object keypoints / scene graphs).
- Author the perception + state-estimation output contract that mod-106 / mod-107 / mod-108 policies consume.
- Cite the boundary to `computer-vision-engineer` on deep CV depth and to a future `robotics-controls-engineer` track on the downstream planner / controller.

## Lecture chapters

1. [01 — Probabilistic robotics and the recursive Bayes filter](01-probabilistic-robotics-and-bayes-filters.md)
2. [02 — EKF, UKF, and particle filter at engineering depth](02-ekf-ukf-particle-filter.md)
3. [03 — Visual-inertial odometry and metric-semantic SLAM (ORB-SLAM3, Kimera, Hydra)](03-visual-inertial-odometry-and-semantic-slam.md)
4. [04 — 2-D and 3-D LiDAR SLAM — Cartographer and RTAB-Map](04-lidar-slam-cartographer-rtabmap.md)
5. [05 — Multi-modal sensor fusion — calibration, time synchronisation, latency budgets](05-multi-modal-sensor-fusion-calibration-sync-latency.md)
6. [06 — Consuming the deep CV perception contract](06-consuming-the-cv-perception-contract.md)
7. [07 — The perception + state-estimation output contract](07-perception-state-output-contract.md)

## Exercises

1. [exercise-01 — EKF / UKF / particle filter localisation drill](exercises/exercise-01-ekf-ukf-particle-filter-localisation-drill.md)
2. [exercise-02 — ORB-SLAM3 VIO walkthrough (and Kimera scene-graph peek)](exercises/exercise-02-orb-slam3-vio-walkthrough.md)
3. [exercise-03 — LiDAR SLAM with Cartographer and RTAB-Map](exercises/exercise-03-lidar-slam-with-cartographer-or-rtabmap.md)
4. [exercise-04 — Multi-modal fusion with calibration, sync, latency](exercises/exercise-04-multi-modal-fusion-rgb-depth-imu-tactile.md)
5. [exercise-05 — Perception + state contract handoff to the policy layer](exercises/exercise-05-perception-contract-handoff-to-policy-layer.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- Mod-101 (role positioning, embodied-AI stack vocabulary).
- Mod-102 (robot kinematics, dynamics, control foundations — the downstream consumer of this module's output and the upstream source of forward-kinematics + Jacobians this module's state estimator uses).
- Thrun, Burgard, Fox *Probabilistic Robotics* chapters 1–4 as a parallel read for chapters 01–02 here; chapters 5–9 for chapters 02–04 here.
- Working Python + NumPy; ability to build C++ + ROS 2 packages (ORB-SLAM3, Kimera, Cartographer, RTAB-Map); access to Ubuntu 22.04 / 24.04 (or devcontainer). Mod-104 ships the reference ROS 2 devcontainer.
- Familiarity with `pinocchio` and `SE(3)` from mod-102 chapters 01–02.

## Structure

- `01-…md` … `07-…md` — lecture chapters.
- `exercises/` — hands-on prompts (solutions live in the paired `robotics-ml-engineer-solutions` repo).
- `labs/` — long-form hands-on labs (none in this module; longer labs open in mod-104 and mod-109).
- `quizzes/` — knowledge checks (opens in subsequent modules; this module's self-assessment lives inside the exercises).
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-104** — ROS 2 and the robotics simulation / developer stack. Wraps the perception + state-estimation stack in production middleware; ships the reference devcontainer.
- **Mod-105** — Sim-to-real and synthetic-data programs. Takes the perception stack of this module through the sim-to-real transfer loop.
- **Mod-106 / mod-107 / mod-108** — Imitation, RL, and VLA policy stacks. The direct consumers of this module's output contract (chapter 07).
- **Mod-109** — Manipulation at production depth. Builds on the perception-plus-controller composition this module and mod-102 define.
- **Mod-110** — Locomotion and whole-body control. Consumes the base-state estimator of chapter 02 and the LiDAR-inertial stack of chapter 04 for outdoor legged robots.
- **Mod-111** — Deployment and robot safety engineering. Wraps the composite stack in the production monitoring + safety case the contract of chapter 07 hooks into.
