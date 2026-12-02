# Consuming the Deep CV Perception Contract

## Motivation

The robotics ML engineer owns geometry, state estimation, and the sensor fusion layer the previous chapters built. What this engineer does *not* own, at engineering depth, is the deep-CV perception layer — the detector, the segmentor, the tracker, the visual-language-model-based grounder, the SAM 2 promptable segmentor. That depth is the `computer-vision-engineer` peer's responsibility (level 40 within the broader organisation). The two roles meet at a **perception contract**: a published schema the CV side produces and the robotics side consumes, with latency, coordinate-frame, and uncertainty guarantees.

This chapter opens that contract: what the CV layer delivers, in what form, with what semantics, and how the robotics engineer *consumes* it inside the SLAM / state-estimation / policy pipeline. The chapter deliberately does **not** teach how to train a detector, build a SAM 2 server, or ship a VLM — that is the `computer-vision-engineer` track. The engineer should be able to recognise the primitives, integrate them, and debug them as a consumer.

## Learning objectives

- Name the **primitives** the CV layer publishes on this track — bounding boxes, instance masks, semantic masks, SAM 2 promptable masks, 6-DoF grasps, object keypoints, dynamic scene graphs — and the ROS 2 / message-type conventions they ride on (`vision_msgs`, `tf2`, `foxglove_msgs`, Kimera-DSG / Hydra graph payloads).
- Read and ship the **schema** for a perception message that the policy layer can consume without ambiguity: sensor source, header stamp, frame of reference, intrinsics reference, class label vocabulary + version, score / uncertainty, tracking ID lifecycle.
- Use **SAM 2** (promptable segmentation; Ravi et al. Meta FAIR 2024) as a downstream consumer — taking masks initialised from a detector / scene-graph node and propagating them across frames.
- Understand **detection + tracking + Re-ID** depth at the level of knowing what a Deep-SORT / ByteTrack / BoT-SORT tracker outputs vs. a Kalman-filter base tracker and why the two meet in a shared schema.
- Understand **VLM-grounded detection** (GroundingDINO, OWLv2, Florence-2, PaliGemma grounded) as an upstream producer of "detections with language labels" the policy layer uses for open-vocabulary tasks; know its latency and failure modes as a consumer.
- Draw the boundary the mod-103 engineer does and does not own and cite the `computer-vision-engineer` track for depth.

## Reading pointers

- Alexander Kirillov, Eric Mintun, Nikhila Ravi, et al. *Segment Anything*. ICCV 2023 (SAM 1). [SAM project](https://segment-anything.com/).
- Nikhila Ravi, Valentin Gabeur, Yuan-Ting Hu, et al. *SAM 2: Segment Anything in Images and Videos*. Meta FAIR technical report, 2024. [SAM 2 project](https://ai.meta.com/sam2/).
- Shilong Liu, Zhaoyang Zeng, Tianhe Ren, et al. *Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection*. ECCV 2024.
- Matthias Minderer, Alexey Gritsenko, Neil Houlsby. *OWL-ViT / OWLv2: Scaling Open-Vocabulary Object Detection*. NeurIPS 2023.
- Nicolai Wojke, Alex Bewley, Dietrich Paulus. *Simple online and realtime tracking with a deep association metric*. ICIP 2017 (Deep-SORT).
- Yifu Zhang, Peize Sun, Yi Jiang, et al. *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*. ECCV 2022.
- Nir Aharon, Roy Orfaig, Ben-Zion Bobrovsky. *BoT-SORT: Robust Associations Multi-Pedestrian Tracking*. arXiv:2206.14651, 2022.
- Rosinol, Chang, Hughes, Carlone. *Dynamic Scene Graphs for Robotics*. Trends in Cognitive Sciences cross-pollination; the Kimera-DSG / Hydra papers in chapter 03 resources are the primary source.
- Yuxuan Liu, Lin Shao, et al. *Grasp Pose Detection in Point Clouds* (GPD) and *Contact-GraspNet* (Sundermeyer et al. CVPR 2021) — the grasp-primitive producers downstream manipulation stacks consume.
- ROS 2 [`vision_msgs`](https://github.com/ros-perception/vision_msgs) — standard message types for detection / recognition / mask outputs.
- ROS 2 [`foxglove_msgs`](https://github.com/foxglove/ros_foxglove_msgs) — scene-entity / annotation messages for visualisation.

## Core concepts

### The CV-engineer-to-robotics-engineer boundary

The `computer-vision-engineer` track (a peer at level 40 in the broader organisation) is responsible for depth on:

- Image classification, object detection, instance segmentation, semantic segmentation; training pipelines, architecture choices, data engineering.
- Multi-object tracking (motion models + Re-ID embeddings); tracker evaluation benchmarks (MOTA / IDF1 / HOTA).
- Promptable segmentation (SAM 1 / SAM 2), text-grounded detection (Grounding DINO / OWLv2), VLM / multi-modal pre-training (Florence-2, CLIP, SigLIP, PaliGemma).
- 6-DoF grasp detection networks (Contact-GraspNet, GraspNet 1Billion, AnyGrasp) — from the data-driven side.
- 3-D object pose estimation (FoundationPose, CosyPose, MegaPose) — from the data-driven side.
- Dataset curation, auto-labelling, synthetic data, and the CV-train / CV-eval / CV-deploy loop.

The `robotics-ml-engineer` (this track) is responsible for:

- Consuming the CV layer's outputs in a time- and frame-correct way.
- Fusing them with geometry (SLAM, factor-graph), proprioception (joint encoders, F/T, tactile), and the robot's forward kinematics.
- Publishing a stable **output contract** to the policy / controller layer (chapter 07).

The contract is the *interface*: a documented message schema, a latency SLO, a coordinate-frame conventions doc, a dropped-message policy, and a versioning scheme. Chapter 07 writes the second half of the contract (perception + state → policy); this chapter writes the first half (CV → perception + state).

### The primitive shapes

A working-depth list of the primitives the CV side produces and the robotics side consumes:

- **2-D detections.** `vision_msgs/Detection2DArray` — per-detection: bounding box (center + size, or min + max corner), score, class label, optional tracking ID. One message per image frame. Latency 15–50 ms on a Jetson-class edge box; 5–15 ms on a desktop GPU.
- **Instance masks.** `vision_msgs/Detection2D` + `sensor_msgs/Image` (single-channel, run-length encoded or a boolean tensor per mask) + a palette. Latency similar to detection + ~10 ms per mask.
- **Semantic masks.** `sensor_msgs/Image` with a label index per pixel, plus a label-palette config (version-hashed). Used by Kimera-Semantics (chapter 03).
- **SAM 2 promptable masks.** Point / box prompts travel from the robotics side (e.g. "segment the object inside this tracking box") to the CV service; a mask video stream comes back at ~2–10 Hz depending on hardware. SAM 2 maintains a mask memory bank so masks persist across frames under occlusion.
- **Keypoints.** `vision_msgs/Detection3D` or object-specific keypoint arrays (human pose: COCO 17 keypoints; hand pose: 21 keypoints; object keypoints: object-specific, often 4–16 points).
- **6-DoF grasps.** Vendor-specific; the Contact-GraspNet / AnyGrasp family outputs a list of (grasp pose in sensor frame, width, score). Standard shape: `geometry_msgs/PoseArray` + a sidecar score / width array; most teams define a bespoke `GraspArray` message.
- **3-D object poses.** `vision_msgs/Detection3DArray` with full `PoseWithCovariance` per detection and a class / category label. FoundationPose / MegaPose outputs land here.
- **Scene graphs.** Not natively in `vision_msgs`. Kimera-DSG / Hydra ship their own graph type; most production stacks define a bespoke message around nodes (place / object / agent) with layer + label + pose and edges (containment, connectivity, support).
- **Text-grounded detections.** Open-vocabulary detectors output `(class_name_string, box, score)` tuples instead of a fixed class index. The CV engineer specifies the vocabulary and the robotics engineer treats it as free-form strings handled by the policy layer.

The robotics engineer rarely needs to invent any of these shapes — `vision_msgs` plus a bespoke project message or two is usually sufficient. What the robotics engineer **does** invent is the *contract* pinning each message's semantics.

### What "pinning the contract" means

A perception contract has the following fields, every one of which has bitten a team somewhere:

- **`header.frame_id`** — the ROS 2 frame of reference for 3-D coordinates in the message. For a 2-D bounding box the frame is the camera's optical frame; for a 6-DoF grasp pose or an object pose it is explicitly named (e.g. `camera_color_optical_frame`). TF2 is responsible for transforming to `base_link` or `world` downstream.
- **`header.stamp`** — the sensor's capture time, not the message's publish time. Chapter 05 opened this; the CV side must respect it.
- **`source_sensor_id`** — which camera / modality produced the detection. A left-stereo detection fused with a right-stereo detection must know which was which.
- **`intrinsics_ref`** — a hash or version id of the intrinsic calibration the CV side projected against. If the robotics engineer re-calibrates and the CV side has not yet re-ingested, every unprojection is biased.
- **`class_label` + `class_vocab_version`** — a string + a version. Opening a VLM detector changes the label string; a classic bug is a downstream policy keyed on `"mug"` suddenly receiving `"coffee_mug"`.
- **`score`** — a confidence in [0, 1] or a vendor-specific scale with units documented. Some detectors output softmax probabilities, others output objectness * class scores, others output per-anchor logits.
- **`tracking_id`** — a persistent integer across frames if tracking is applied upstream. The lifecycle (born, matched, stale, lost, re-associated) is a contract item the CV side is responsible for, but the robotics side must cope with its violations.
- **`uncertainty` / `covariance`** — a per-primitive covariance if available (6-DoF pose detections usually have one). Non-trivial uncertainty quantification on 2-D detections is an active research topic; usually only score is available.
- **Message cadence** — the CV side publishes every frame, every detection-changed frame, or a keyed cadence. The robotics side's policy / controller downstream needs a stable rate; if the CV side is bursty, the robotics engineer buffers.
- **Dropped-message policy** — what happens when the GPU hiccups? Does the CV side drop frames silently or does it publish a "no detections" marker? The policy layer behaves differently in each case.
- **Latency SLO** — the CV side commits to a 95th-percentile latency (sensor-stamp to publish) that the robotics engineer builds the budget of chapter 05 around.
- **Schema version** — bumped whenever the message shape changes. Policy nodes refuse to subscribe to incompatible versions.

The contract lives as a markdown spec in the repo and, ideally, a `vision_msgs`-extending `.msg` / `.srv` / `.action` file with CI on `ros2 interface show`. Treat it as a stable interface; break it with a major version bump + a migration plan the policy team signs off on.

### SAM 2 as a consumer-side amplifier

SAM 2 is interesting because the robotics engineer *provides* a substantial part of the prompt. The flow:

1. The CV layer (or the robotics layer's tracker) identifies an object of interest with a bounding box or a point prompt.
2. The robotics layer sends a prompt (point / box) + frame to a SAM 2 service.
3. SAM 2 returns a mask for the current frame **and** maintains a mask memory bank that persists across frames.
4. The robotics layer either (a) projects the mask into 3-D using the depth / LiDAR to get a point-cloud mask for a downstream grasping / manipulation step, or (b) uses the mask as an attention / segmentation signal for a policy (mod-108 VLAs consume this heavily).

Three engineering details the consuming engineer owns:

- **Prompt latency.** SAM 2 runs at ~6–30 FPS on a modern GPU for 1024² input; sending a prompt from the robot to a remote server adds round-trip latency. The robotics side designs around 100–200 ms end-to-end if the server is co-located, 300–500 ms if remote.
- **Memory bank reset.** SAM 2's video memory can drift if the object is occluded for too long. The robotics side owns the "re-prompt SAM 2 with a fresh box" trigger (usually from the tracker).
- **Mask-to-point-cloud projection.** `(u, v)` pixels are back-projected through the intrinsics + depth channel to get 3-D points in the camera frame; TF2 transports to any downstream frame. The depth noise model of chapter 05 is what drives the masked-point-cloud uncertainty.

### The tracker layer (Deep-SORT / ByteTrack / BoT-SORT)

A tracker binds per-frame detections into tracked instances with persistent IDs. Three canonical trackers you will consume:

- **Deep-SORT** (Wojke et al. 2017). Kalman filter per track (constant-velocity motion model) + Hungarian association on a weighted combination of Mahalanobis distance and a deep Re-ID embedding cosine distance. ~15–30 FPS on CPU, fully trained the Re-ID branch. A classic baseline.
- **ByteTrack** (Zhang et al. 2022). Association on *all* detections, including low-score ones, with a two-stage matching: high-confidence detections first, then low-confidence re-matches against unmatched tracks. Lightweight (no Re-ID branch), state-of-the-art on MOT17 for its compute budget.
- **BoT-SORT** (Aharon et al. 2022). Re-ID + camera-motion-compensated Kalman filter; strong on moving-camera settings (which the robot is).

The robotics engineer rarely trains or re-implements a tracker; the engineer chooses one, characterises its latency and ID-switch rate on the robot's own scenes, and consumes its output. The tracker's **ID lifecycle** is part of the contract: when a track is born, when it goes stale (occluded, still within re-association window), and when it dies (ID is retired) must be documented.

Note: the tracker's state is itself a small filter (chapter 02 lineage). Nothing stops the robotics engineer from running their own Bayes filter over the tracker's output when the application demands it — e.g. fusing a BoT-SORT 2-D track with a 3-D pose estimator into a `PoseWithCovarianceStamped` downstream. This is where the CV / robotics boundary blurs in practice; chapter 07 picks up the output side.

### Open-vocabulary detection — VLM-grounded

A GroundingDINO or OWLv2 call takes `(image, text_prompt)` and returns `[(class_string, box, score), …]`. The robotics side treats this as a *gated* input to the policy: the VLA / policy supplies the text prompt (e.g. "pick up the nearest red mug") and the detection output is the perception signal the policy consumes.

Engineering concerns the robotics engineer owns:

- **Prompt management.** Who authors the prompt? Hardcoded in the policy code, generated by a planner, or read from a user instruction channel? Chapter 07 is where this is pinned.
- **Hallucination.** VLM detectors produce confident-looking boxes for objects that are not present. Rejecting these requires either (a) a geometric consistency check with the SLAM map (does the detected box project to a non-empty depth region?), (b) a vocabulary-constrained post-filter, or (c) a multi-model consensus.
- **Latency.** Open-vocabulary detectors are ~5–10× slower than closed-vocabulary. On a Jetson AGX Orin, Grounding DINO is ~2–5 FPS; OWLv2 is similar. Plan for lower update rates than closed-vocabulary detection.
- **Domain distribution.** The VLM was trained on web images; the robot's scene may not be in-distribution. Benchmarks on the robot's own data are the only way to measure.

### Dynamic scene graphs — the ultimate consumer-contract primitive

Kimera-DSG and Hydra (chapter 03) produce a dynamic scene graph: nodes are agents / objects / places / rooms / buildings, edges are containment / connectivity / support, each node has a pose and a semantic label. The scene graph is the richest perception + state primitive the robotics layer *produces* for the policy layer — it is what mod-108 VLA policies increasingly consume as their perception input.

The contract for a scene graph is heavier than for a detection array:

- **Graph version** — a monotone-incrementing integer that updates when the graph mutates.
- **Node / edge diffs** — subscribers want the delta since their last stamp, not the whole graph.
- **Pose consistency** — every node's pose is in a documented frame (`map`, typically) with a covariance.
- **Label stability** — a node should not flicker its semantic label under noisy observations; label updates follow a Bayesian filter on the node, not a per-frame overwrite.

Chapter 07 picks this up as part of the output contract to the policy layer.

## Concrete example — consuming a `Detection2DArray` into a 6-DoF grasp pipeline

A worked skeleton the engineer will reuse in exercise 05:

```python
import rclpy, numpy as np
from rclpy.node import Node
from sensor_msgs.msg import Image, CameraInfo
from vision_msgs.msg import Detection2DArray
from geometry_msgs.msg import PoseStamped
from message_filters import Subscriber, ApproximateTimeSynchronizer
from image_geometry import PinholeCameraModel
from cv_bridge import CvBridge
import tf2_ros, tf2_geometry_msgs  # noqa: F401

class DetectionConsumer(Node):
    def __init__(self):
        super().__init__("detection_consumer")
        self.bridge = CvBridge()
        self.tf_buffer = tf2_ros.Buffer(); tf2_ros.TransformListener(self.tf_buffer, self)
        self.cam_model = PinholeCameraModel()
        self.cam_info_sub = self.create_subscription(CameraInfo, "/camera/color/camera_info",
                                                     self.on_cam_info, 1)

        det  = Subscriber(self, Detection2DArray, "/cv/detections")
        depth = Subscriber(self, Image, "/camera/depth/image_rect_raw")
        self.sync = ApproximateTimeSynchronizer([det, depth], queue_size=20, slop=0.05)
        self.sync.registerCallback(self.on_pair)

    def on_cam_info(self, msg):
        self.cam_model.fromCameraInfo(msg)

    def on_pair(self, det_msg, depth_msg):
        depth_m = self.bridge.imgmsg_to_cv2(depth_msg, "32FC1")  # metres
        for det in det_msg.detections:
            if det.results[0].hypothesis.score < 0.6:
                continue
            u = int(det.bbox.center.position.x)
            v = int(det.bbox.center.position.y)
            z = float(depth_m[v, u])
            if not np.isfinite(z) or z < 0.1 or z > 3.0:
                continue
            x, y, _ = self.cam_model.projectPixelTo3dRay((u, v))
            P_cam = np.array([x * z, y * z, z])
            pose = PoseStamped()
            pose.header = det_msg.header            # sensor stamp
            pose.pose.position.x, pose.pose.position.y, pose.pose.position.z = P_cam
            pose.pose.orientation.w = 1.0           # orientation unresolved from bbox
            try:
                pose_base = self.tf_buffer.transform(pose, "base_link", timeout=rclpy.duration.Duration(seconds=0.1))
                # ... hand off to the grasp planner as a candidate object pose ...
            except Exception as e:
                self.get_logger().warn(f"TF failure: {e}")
```

Four things to internalise:

1. **Trust the detection stamp.** Not `self.get_clock().now()`. The detection is a snapshot of the image captured at `det_msg.header.stamp`.
2. **Gate on score before projecting.** A noisy low-confidence detection with a noisy depth hit produces garbage.
3. **TF transform** carries the pose into `base_link`; covariance is *not* transported by the default `tf2_geometry_msgs` adapter — chapter 05 opened the adjoint fix.
4. **Depth hygiene.** Reject non-finite, too-close, too-far depth values. RealSense D4xx depth noise at 2+ m can swallow grasp accuracy.

## Common bugs the engineer debugs quarterly

- **Class vocabulary mismatch.** Policy expects `"cup"`, the new detector publishes `"coffee_mug"`. Fix: vocabulary version in the contract; CI test that the policy's known-label set is a subset of the detector's published set.
- **Frame confusion.** Detection stamped in `camera_color_optical_frame` consumed as if in `camera_link`. The optical frame is Z-forward; the link frame is X-forward. 90° rotation of every 3-D pose. Fix: trust `header.frame_id` and let TF2 convert.
- **Stale depth paired with fresh detection.** Depth arrived 150 ms before detection; the object has moved. Fix: `ApproximateTime` slop tight to the camera + depth joint capture rate (RealSense streams synced ≤ 2 ms); reject pairs outside slop.
- **SAM 2 memory stale.** A tracked object is occluded for > N seconds, SAM 2's memory bank is now wrong, the mask is drifting. Fix: a lifetime watchdog on the tracker that re-prompts SAM 2 with a fresh box on re-detection.
- **Open-vocabulary hallucination.** GroundingDINO returns a box for a "red mug" when there is no mug. Fix: geometry-check the box against the SLAM map's occupancy / semantic layer; require a confidence × geometry-consistency product before accepting.
- **Tracker ID switches at occlusion.** Consumer policy was keyed on `tracking_id`; after an ID switch the policy thinks the object disappeared and a new one appeared. Fix: a Re-ID layer in the policy consuming the tracker's embedding, or a more capable tracker (BoT-SORT).
- **Stale `camera_info`.** The CV side updated its intrinsics; the robotics side cached an old `camera_info`. Fix: subscribe to `camera_info` (not latched) and re-build the pinhole model on change.

## Summary

- The **boundary** with the `computer-vision-engineer` peer runs along the perception contract: they produce detections / masks / grasps / scene graphs; this track consumes them, fuses them with geometry and proprioception, and publishes the policy / controller input.
- The robotics engineer owns the **contract** — the ROS 2 schema (`vision_msgs` + bespoke extensions), the latency SLO, the vocabulary-version discipline, the dropped-message policy, the uncertainty-propagation policy.
- **SAM 2** as a promptable consumer is a shared tool: robotics prompts, CV serves masks; SAM 2's memory bank is a robotics-side lifecycle concern.
- **Tracker outputs** carry an ID lifecycle; consumers must cope with ID switches, stale-but-alive tracks, and born / retired IDs.
- **Open-vocabulary detectors** (Grounding DINO, OWLv2) are powerful but slower and prone to hallucination; gate them against the SLAM map.
- **Scene graphs** (Kimera-DSG, Hydra) are the richest perception + state primitive and the natural input to mod-108 VLA policies; they need their own diff / version / covariance contract.

Chapter 07 writes the second half of this boundary: the output contract this perception + state-estimation layer publishes to the policy / controller stack of mod-106 / mod-107 / mod-108.
