# 6-DoF Grasp Planning — Dex-Net, GraspNet-1Billion, AnyGrasp, Contact-GraspNet

## Motivation

Grasping is the one manipulation subroutine every production stack calls — warehouse bin picking, kitting, sorting, feeding assembly lines, clearing-the-table home robots, every teleoperation-assisted manipulation that allows an operator to "click a grasp." Four model families define the 2024–2026 state of the art: **Dex-Net** (Berkeley, 2017–2019) with its Dex-Net 2.0 parallel-jaw and Dex-Net 4.0 dual-gripper (parallel-jaw + suction) variants; **GraspNet-1Billion** (Shanghai Jiao Tong, 2020) — the first large-scale annotated grasp dataset and the baseline model trained on it; **AnyGrasp** (Fang et al., 2023) — the SE(3)-equivariant extension that moved grasping into the 7-DoF regime; and **Contact-GraspNet** (NVIDIA, 2021) — the point-cloud-first contact-based grasp planner.

This chapter walks each family at engineer depth, writes the per-sensor-input decision (RGBD, point cloud, tactile), and defends the portfolio choice per use case. The exercise-01 drill reproduces each family on a shared test scene; this chapter writes the theory the drill measures against.

## Learning objectives

- Define the **6-DoF grasp representation** — pose + gripper width + grasp score — and the two major variants (centre-contact vs full-gripper pose).
- Walk **Dex-Net 2.0, 4.0** at engineer depth — the GQ-CNN scoring architecture, the suction-plus-parallel-jaw dual-gripper design, the known-CAD assumption.
- Walk **GraspNet-1Billion** at engineer depth — the dataset (1.1 billion annotated grasps on 190 scenes), the baseline model's PointNet++ backbone, and the open-set generalisation gap.
- Walk **AnyGrasp** at engineer depth — the SE(3)-equivariant extension, the temporal tracking variant, and the "any object, any scene" positioning.
- Walk **Contact-GraspNet** at engineer depth — the contact-point-centric parameterisation, the collision-aware filtering, the point-cloud-only input.
- State the **sensor-input decision** — RGBD vs point-cloud vs tactile — per use case.
- Defend the **portfolio choice** per use case at a design review.

## Reading pointers

### Primary

- Jeffrey Mahler et al. *Dex-Net 2.0: Deep Learning to Plan Robust Grasps with Synthetic Point Clouds and Analytic Grasp Metrics*. RSS 2017. [arXiv:1703.09312](https://arxiv.org/abs/1703.09312). The founding paper.
- Jeffrey Mahler et al. *Learning Ambidextrous Robot Grasping Policies* (Dex-Net 4.0). Science Robotics 2019. [doi:10.1126/scirobotics.aau4984](https://www.science.org/doi/10.1126/scirobotics.aau4984).
- Hao-Shu Fang, Chenxi Wang, Minghao Gou, Cewu Lu. *GraspNet-1Billion: A Large-Scale Benchmark for General Object Grasping*. CVPR 2020. [graspnet.net](https://graspnet.net/). [arXiv:1912.13470](https://arxiv.org/abs/1912.13470).
- Hao-Shu Fang, Chenxi Wang, Hongjie Fang, Minghao Gou, Jirong Liu, Hengxu Yan, Wenhai Liu, Yichen Xie, Cewu Lu. *AnyGrasp: Robust and Efficient Grasp Perception in Spatial and Temporal Domains*. T-RO 2023. [arXiv:2212.08333](https://arxiv.org/abs/2212.08333).
- Martin Sundermeyer, Arsalan Mousavian, Rudolph Triebel, Dieter Fox. *Contact-GraspNet: Efficient 6-DoF Grasp Generation in Cluttered Scenes*. ICRA 2021. [arXiv:2103.14127](https://arxiv.org/abs/2103.14127).

### Encoders and auxiliary

- Charles R. Qi, Hao Su, Kaichun Mo, Leonidas J. Guibas. *PointNet*. CVPR 2017. [arXiv:1612.00593](https://arxiv.org/abs/1612.00593). The point-cloud backbone most grasp planners use.
- Charles R. Qi, Li Yi, Hao Su, Leonidas J. Guibas. *PointNet++*. NeurIPS 2017. [arXiv:1706.02413](https://arxiv.org/abs/1706.02413).
- Fabian Fuchs, Daniel Worrall, Volker Fischer, Max Welling. *SE(3)-Transformers*. NeurIPS 2020. [arXiv:2006.10503](https://arxiv.org/abs/2006.10503). The equivariance pattern AnyGrasp inherits.

## The 6-DoF grasp representation

A **6-DoF grasp** specifies the end-effector pose required to grasp an object:

```
  g = (position (x, y, z), orientation (roll, pitch, yaw), gripper_width, score)
```

Two parameterisation styles dominate:

1. **Full gripper pose.** The grasp is the full SE(3) transform of the gripper's reference frame. Used by Dex-Net, GraspNet-1Billion.
2. **Contact-point centric.** The grasp is the contact point(s) on the object + approach direction + gripper width. Used by Contact-GraspNet. Tighter parameterisation when the gripper is parallel-jaw.

The **grasp score** is the model's predicted success probability. Thresholding at ~0.7 is the common production filter.

### Suction vs parallel-jaw

- **Parallel-jaw**: two fingertips close around the object. Dex-Net 2.0, GraspNet, AnyGrasp, Contact-GraspNet all ship parallel-jaw-first.
- **Suction**: a suction cup pressed against the object's surface. Grasp representation reduces: position + surface-normal direction + suction score. Dex-Net 4.0's contribution is a **dual-gripper policy** that picks whichever has the higher score.
- **Multi-fingered dexterous**: a Shadow / Allegro / LEAP hand with 15–20 DoF. Chapter 04's dexterous recipe handles this; grasp planners from this chapter do not.

## Dex-Net 2.0 — the founding paper

### Idea

Train a **Grasp Quality CNN (GQ-CNN)** to score candidate grasps from depth images, trained on synthetic data (3D meshes rendered to depth images + analytic grasp quality labels from mechanics-of-grasping theory).

### Pipeline

1. Sample grasp candidates on an object (sampled from the depth-image mask).
2. Crop a depth-image patch aligned with each candidate.
3. GQ-CNN predicts the robustness of each grasp.
4. Pick the max-score grasp.

### Key design decisions

- **Synthetic training** — the Dex-Net 2.0 Object dataset contains 1500 3D models, rendered to 6.7M depth images with analytic grasp labels. No real-world grasps required for training.
- **Analytic labels** — the grasp-quality ground truth is a mechanics-of-grasping computation (force closure under uncertainty), not a human annotation.
- **Depth-image input, not point cloud** — Dex-Net works on a single depth image, which is what a bin-picking cell camera produces.

### Limitations

- **Parallel-jaw only** in 2.0; 4.0 extends to parallel-jaw + suction.
- **CAD-model dependency for the training synthetic set** — requires a mesh library. For unknown-object bin picking, generalisation depends on mesh-library coverage.
- **Top-down approach heavy** — Dex-Net was tuned on top-down bin picking; side-grasp performance is weaker.

### Dex-Net 4.0 extension

Dex-Net 4.0 adds a **dual-gripper ambidextrous policy**: parallel-jaw + suction. The policy scores both grasp types for a given scene and picks the winner. Deployed by Ambi Robotics, Dexterity, Covariant, OSARO — the warehouse-bin-picking commercial stack of 2019–2024.

## GraspNet-1Billion — the dataset turning point

### Idea

Collect a **large-scale annotated grasp dataset** so that grasp-planning research is no longer dependent on each lab's bespoke training set.

### Dataset

- **190 cluttered scenes** (97 training + 30 validation + 30 novel + 33 similar object).
- **88 objects** of varied shapes and materials.
- **256 RGBD views** per scene from two depth sensors (Kinect, Intel RealSense).
- **1.1 billion grasp annotations** (positions + orientations + score) generated by a semi-automatic pipeline (analytic grasp sampling + collision filtering).

### Baseline model

- PointNet-based encoder → approach-direction classifier + grasp-rotation regressor + grasp-width regressor + score head.
- Training on the 1.1B annotations; inference on a new scene's point cloud.

### Significance

- **Shared benchmark**: GraspNet is now the **de-facto bin-picking benchmark**. Every subsequent grasp planner reports GraspNet numbers.
- **Cross-sensor evaluation**: the dual Kinect + RealSense setup lets grasp papers report sensor generalisation.
- **Open-set evaluation**: the 30 novel objects let papers report true generalisation, not just in-distribution.

### Limitations

- **Cluttered-scene bias**: GraspNet scenes are cluttered, piled objects. Isolated-object grasping is under-represented.
- **Table-top only**: no bin-walls, no shelves, no overhangs.
- **Depth-sensor-specific**: the two depth sensors were commercial models from a specific year; sim-to-real with a different depth sensor is a recurring problem.

## AnyGrasp — the SE(3)-equivariant extension

### Idea

Build a grasp planner that is **SE(3)-equivariant** — rotating the input scene rotates the predicted grasps by the same rotation — and that works on any scene with any object without per-object fine-tuning.

### Architecture

- **Encoder**: SE(3)-equivariant point-cloud backbone (sparse-convolution based).
- **Grasp decoder**: rotation-equivariant grasp heads.
- **Temporal variant**: tracks grasp quality across time (for moving objects on a conveyor).

### Significance

- **2026 default for unknown-object bin picking.** Published numbers: ~93% success rate on the GraspNet benchmark novel objects, outperforming the GraspNet-1Billion baseline by 10+ pp.
- **Real-time** (~5 Hz on a consumer GPU).
- **Commercial deployment** at scale (the paper's authors spun out an AnyGrasp commercial product).

### Limitations

- **Closed-source weights** — the GraspNet team ships AnyGrasp as a commercial SDK with weights available for academic use. The open-source community cannot fully reproduce all claims.
- **Depth-sensor-specific** — like GraspNet, the depth sensor used at training time influences real-world performance.
- **Open-set grasping is better; perfect it is not** — scenes with transparent, reflective, or highly-deformable objects still fail.

## Contact-GraspNet — the point-cloud-first family

### Idea

Parameterise grasps by their **contact points** on the object rather than by the full gripper pose, which cuts the search space dimensionality and naturally handles collisions.

### Representation

A parallel-jaw grasp is defined by:

- **Contact point c** (3D) — where the fingertip contacts the object.
- **Grasp baseline b** — the direction between the two fingertip contacts.
- **Approach direction a** — perpendicular to b.
- **Grasp width w** — the fingertip separation.

This is 7-DoF total (3 for c, 3 for (a, b) orthonormal frame, 1 for w).

### Architecture

- PointNet++ encoder over the scene point cloud.
- Per-point classification: "is this point a viable contact?"
- Per-contact-point regression: (a, b, w).
- Collision-aware filtering: candidate grasps are filtered against the scene point cloud.

### Significance

- **Point-cloud-first.** No RGB needed; useful for domains with poor RGB (dim warehouse, infrared sensing).
- **Collision-aware by construction.** The scene point cloud serves as both input and collision check.
- **Open-source, reproducible.** Shipping as NVIDIA's reference grasp planner, integrated with Isaac Sim.

### Limitations

- **No RGB → no semantic info.** Cannot distinguish "the red cup" from "the blue cup".
- **Point-cloud quality dependent.** Noisy point clouds (reflective / transparent / dark objects) degrade performance.

## The sensor-input decision

Which sensor input the grasp planner consumes is as load-bearing as which model family. The decision grid:

| Sensor input | Grasp planners that natively consume it | Pros | Cons |
|---|---|---|---|
| **RGBD (RGB + depth, single view)** | Dex-Net 2.0 / 4.0 (depth-only), GraspNet-1Billion (RGBD), AnyGrasp (RGBD) | Common hardware; semantic info from RGB; depth gives geometry | Depth-sensor-specific; transparent / reflective objects fail |
| **Point cloud (from stereo, LiDAR, or depth-fused multi-view)** | Contact-GraspNet, GraspNet-1Billion (optional), AnyGrasp (optional) | View-independent; multi-view fusion possible; works where RGB is bad | Point-cloud quality dependent; no semantic info |
| **Multi-view RGB (no depth)** | Not a standard grasp-planner input, but a candidate for research (NeRF-grasping) | Resilient to depth-sensor failure | Requires camera calibration; slower |
| **Tactile (fingertip-only)** | None natively; chapter 06 writes the re-grasp recipe | Resilient to vision failure during close; detects slip | Only useful post-contact; not for initial pose |

### The per-use-case choice

| Use case | Recommended input | Recommended model | Why |
|---|---|---|---|
| Warehouse bin picking (unknown objects) | RGBD | **AnyGrasp** | Strongest open-set performance; SE(3)-equivariance helps with scene variation |
| Warehouse kitting (known objects, CAD available) | RGBD | **Dex-Net 4.0** | Dual-gripper advantage; CAD-based training matches use case |
| Warehouse bin picking in low-light / dusty | Point cloud | **Contact-GraspNet** | RGB is unreliable; point cloud degrades more gracefully |
| Lab research, general | RGBD | **GraspNet-1Billion baseline** | Reproducible; the field's baseline |
| Fine assembly, contact-rich | RGBD + tactile | AnyGrasp **initial grasp** + chapter-06 tactile re-grasp | Vision for pose, tactile for close |
| Transparent / reflective objects | Multi-view RGB + inferred depth | Research territory; no production recommendation yet | Depth sensors fail on these |

## Common failure modes

- **"Sim-to-real grasp success drops 30 pp."** Depth-sensor domain gap. The fix is chapter 05 of mod-105: regenerate the training synthetic data with a depth-noise model that matches your deployment sensor.
- **"GraspNet trained on my dataset but still picks invalid grasps."** Collision filtering is not strict enough. All four families produce grasps that collide with the environment at a rate inversely proportional to the collision margin. Chapter 06 of mod-104 (digital-twin collision checking) is the fix.
- **"AnyGrasp works on singulated objects but fails in clutter."** The equivariance helps; it does not solve clutter. Dex-Net 4.0 or GraspNet baseline with dense clutter training may be better; or, upstream, add a de-clutter action to the policy.
- **"Dex-Net CAD coverage misses objects."** Known problem. The industry fix is to augment the CAD library quarterly with scanned objects from the deployment line. Capex but linear in coverage.
- **"Contact-GraspNet works in sim but point-cloud quality is too low on our setup."** The point-cloud quality is the gating factor. Either (a) upgrade the depth sensor (Intel RealSense D455 or Zivid is common), (b) use multi-view fusion, or (c) switch to an RGBD-based planner.
- **"Grasping succeeds, placement fails."** Grasping is not placing. Chapter 03's Transporter architecture is the place-aware extension; a grasp planner alone does not solve pick-and-place.

## The hand-off to the CV peer

The **RGBD / point-cloud encoder** choice for grasp planning overlaps with the `computer-vision-engineer` peer's backbone portfolio. The split:

- **This module (robotics-ML) owns**: the grasp-planner model choice (Dex-Net / GraspNet / AnyGrasp / Contact-GraspNet), the depth-noise model, the sim-to-real contract.
- **CV peer owns**: the backbone architecture choice (PointNet / PointNet++ / sparse convolutional nets / SE(3)-equivariant backbones), the depth-sensor calibration pipeline, the depth-to-point-cloud fusion recipe.

Chapter 08 writes the hand-off contract.

## Summary

- **Four model families** define 2024–2026 6-DoF grasp planning: Dex-Net (2.0 and 4.0), GraspNet-1Billion, AnyGrasp, Contact-GraspNet.
- **Three sensor-input modes** matter: RGBD, point cloud, and tactile (post-contact). The choice is as important as the model.
- The **per-use-case portfolio**: AnyGrasp for unknown-object bin picking; Dex-Net 4.0 for CAD-available kitting; Contact-GraspNet for low-light / point-cloud-first; GraspNet-1Billion as the research baseline.
- **Tactile** is never the initial grasp input; chapter 06 integrates it as a re-grasp signal post-contact.
- Hand off the encoder architecture choice to the **`computer-vision-engineer` peer** (level 40).

Chapter 03 opens the Transporter-Networks + VLA composition — the next layer above the grasp planner.
