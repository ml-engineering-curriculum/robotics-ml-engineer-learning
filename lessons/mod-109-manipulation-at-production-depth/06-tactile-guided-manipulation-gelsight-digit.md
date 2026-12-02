# Tactile-Guided Manipulation — GelSight, DIGIT, and Compliant Contact

## Motivation

Chapters 02–05 treated the gripper as a visual-plus-proprioceptive device. Many production manipulation tasks fail at exactly the moment that representation is thinnest: *the moment of contact*. Visual sensors cannot see through the finger when it closes around the object; proprioception reports joint state, not contact force or slip. **Tactile sensors** — the thumb-sized skin-mimicking cameras-under-elastomer family (**GelSight**, **DIGIT**, **TacTip**, **Soft-bubble**, **ReSkin**) and the force-torque sensor family (**ATI**, **Robotiq FT**, **built-in joint-torque estimates**) — close that loop.

At staff altitude the robotics-ML engineer does **not** design the sensor hardware; they design the **consumer** of the sensor's output. This chapter walks GelSight and DIGIT at consumption depth, writes the three canonical tactile signals (contact map, slip, normal/shear force), covers force-closure heuristics and compliant-contact strategies, and pins the hardware-engineering boundary: deep tactile-sensor engineering (elastomer formulation, camera selection, mechanical-mount design) is **the hardware peer's authority**.

The chapter closes with the tactile-integration contract for the policy recipes from chapters 02–05 — Dex-Net / GraspNet / AnyGrasp re-grasp signals, Transporter pick-affordance refinement, and ACT / ALOHA Unleashed tactile-augmented dexterous recipes.

## Learning objectives

- Define a **tactile sensor** and name the five open hardware families — **GelSight**, **DIGIT**, **TacTip**, **Soft-bubble**, **ReSkin** — and the two "commodity" force-feedback options (joint-torque estimation, external FT sensor).
- State the **three canonical tactile signals** every downstream recipe consumes — contact map, slip indication, normal / shear force estimate — and the published models that extract them.
- Apply **force-closure heuristics** to grasp planning as a post-grasp verification step.
- Author a **compliant-contact strategy** — impedance / admittance control (mod-102) + tactile event handler.
- Integrate tactile with each of the chapter-02 grasp planners (re-grasp loop), chapter-03 Transporter (pick-affordance verification), chapter-04 dexterous policy (tactile-informed RL), and chapter-05 bimanual policy (asymmetric-stabilise force).
- State the **hardware-engineering boundary** — what this module does not author.

## Reading pointers

### Primary sensor hardware

- Micah K. Johnson, Edward H. Adelson. *Retrographic Sensing for the Measurement of Surface Texture and Shape* (GelSight origin). CVPR 2009. [doi:10.1109/CVPR.2009.5206534](https://ieeexplore.ieee.org/document/5206534).
- Wenzhen Yuan, Siyuan Dong, Edward H. Adelson. *GelSight: High-Resolution Robot Tactile Sensors for Estimating Geometry and Force*. Sensors 2017. [doi:10.3390/s17122762](https://www.mdpi.com/1424-8220/17/12/2762).
- Mike Lambeta, Po-Wei Chou, Stephen Tian, et al. *DIGIT: A Novel Design for a Low-Cost Compact High-Resolution Tactile Sensor with Application to In-Hand Manipulation*. RA-L 2020. [arXiv:2005.14679](https://arxiv.org/abs/2005.14679). [digit.ml](https://digit.ml/). Meta's open-source tactile sensor.
- Nathan F. Lepora. *TacTip Family: Soft Optical Tactile Sensors*. [softroboticstoolkit.com/tactip](https://softroboticstoolkit.com/tactip).
- Alex Alspach, Kunimatsu Hashimoto, Naveen Kuppuswamy, Russ Tedrake. *Soft-bubble: A highly compliant dense geometry tactile sensor*. RoboSoft 2019. [arXiv:1904.02252](https://arxiv.org/abs/1904.02252). Toyota Research Institute's bubble sensor.
- Raunaq Bhirangi, Tess Hellebrekers, Carmel Majidi, Abhinav Gupta. *ReSkin: versatile, replaceable, lasting tactile skins*. CoRL 2021. [arXiv:2111.00071](https://arxiv.org/abs/2111.00071).

### Tactile signal models

- Siyuan Dong, Wenzhen Yuan, Edward H. Adelson. *Improved GelSight tactile sensor for measuring geometry and slip*. IROS 2017. [arXiv:1708.00922](https://arxiv.org/abs/1708.00922). The original slip-detection model.
- Roberto Calandra et al. *More Than a Feeling: Learning to Grasp and Regrasp Using Vision and Touch*. RA-L 2018. [arXiv:1805.11085](https://arxiv.org/abs/1805.11085). Vision + tactile grasp outcome prediction.
- Siddharth Suresh, Zilin Si, et al. *MidasTouch: Monte-Carlo Inference over Distributions across Sliding Touch*. CoRL 2022. [arXiv:2210.14210](https://arxiv.org/abs/2210.14210). Tactile-based object localisation.

### Tactile in policies

- Haozhi Qi, Brent Yi, et al. *General In-Hand Object Rotation with Vision and Touch*. CoRL 2023. [arXiv:2309.09979](https://arxiv.org/abs/2309.09979). Tactile+vision for dexterous reorientation.
- Carolina Higuera, Byron Boots, Mustafa Mukadam. *Stable Contrastive Learning for Self-Supervised Sensor Agnostic Tactile Representations*. CoRL 2023 or similar — representative sensor-agnostic tactile-encoder work.

### Compliant control background (upstream to mod-102)

- Neville Hogan. *Impedance Control: An Approach to Manipulation*. JDSMC 1985. The original impedance-control paper.
- Russ Tedrake. *Underactuated Robotics* lecture notes. [underactuated.mit.edu](https://underactuated.mit.edu/). Compliant-contact chapters.

### Force closure, grasp mechanics

- Richard M. Murray, Zexiang Li, S. Shankar Sastry. *A Mathematical Introduction to Robotic Manipulation*. CRC Press 1994. [cds.caltech.edu/~murray/mlswiki/MLS](https://www.cds.caltech.edu/~murray/mlswiki/MLS.html). Chapter 5 is force closure.

## Tactile sensors at consumption depth

### GelSight

- **Principle**: a slab of elastomer with reflective paint on the outside; an internal camera looks at the inside surface, lit by multi-coloured LEDs. When an object presses the elastomer, it deforms; the camera sees the deformation.
- **Output**: a single RGB image (320×240 to 480×640). Downstream models convert to depth / height map, contact area, force estimate, or slip indicator.
- **Strengths**: very high spatial resolution; direct geometry inference; robust to varied object shapes.
- **Weaknesses**: single-finger (wrist mounted or fingertip, not full-hand coverage); fragile elastomer (life ~10k interactions before replacement); temperature-sensitive.
- **Reference implementations**: MIT GelSight-R3, GelSlim (thin fingertip), the GelSight Robotics commercial product.

### DIGIT

- **Principle**: same as GelSight (elastomer + internal camera + LEDs), but packaged as a compact modular finger-tip unit designed by Meta AI (now Facebook Reality Labs). Open-source hardware and software.
- **Output**: 320×240 RGB.
- **Strengths**: compact (fits on many commercial grippers and dexterous-hand fingertips); open-source (hardware CAD + firmware + drivers); large community.
- **Weaknesses**: same as GelSight; the smaller form factor reduces the sensing area.
- **Stack**: Meta's [TACTO](https://github.com/facebookresearch/tacto) simulator renders DIGIT images from an Isaac Sim or PyBullet scene — critical for sim-to-real.

### TacTip, Soft-bubble, ReSkin

- **TacTip**: pin-array-based tactile; good for slip; different use case than GelSight.
- **Soft-bubble**: TRI's compliant bubble sensor; good for compliant contact with large objects.
- **ReSkin**: magnetic-field-based tactile skin; durable; coarser spatial resolution than GelSight.

For this module, GelSight and DIGIT are the reference consumers; the other three are referenced for breadth.

### Force-torque sensors

- **Joint-torque estimate from motor current**. Every modern collaborative arm (Franka, UR, KUKA iiwa) reports joint torque; forward-kinematics-derived end-effector wrench is good enough for coarse force feedback.
- **External 6-axis FT sensor** (ATI, Robotiq FT-300). Mounts at the wrist; reports (Fx, Fy, Fz, Tx, Ty, Tz) at 1kHz. The industrial default.
- **Built-in collaborative-arm force feedback**. Franka's `libfranka` and UR's URCap both expose this.

Tactile cameras and FT sensors are **complementary**, not competing: tactile cameras resolve local geometry and slip; FT sensors resolve aggregate force. Production stacks often fuse both.

## The three canonical tactile signals

Every downstream recipe consumes one or more of three signals.

### Contact map

A binary (or fractional) map over the sensor's sensing area indicating where the object is in contact.

- **Extraction from GelSight / DIGIT**: pretrained model (CNN or lightweight transformer) that predicts per-pixel contact probability from the raw RGB tactile image. Open-source `digit-interface` and `tacto` provide references.
- **Use**: grasp verification (did the gripper actually close around the object?); re-grasp triggers.

### Slip

An indicator of whether the object is sliding within the grasp.

- **Extraction**: temporal model over successive tactile frames; the Dong et al. 2017 paper is the origin. Modern references use optical flow between consecutive tactile images.
- **Use**: close the gripper tighter; abort the motion; re-plan.

### Normal / shear force estimate

A per-contact or aggregate estimate of normal force (into the finger) and shear force (tangent).

- **Extraction**: calibrated GelSight / DIGIT with a known elastomer model + regression network trained on an FT-sensor ground truth.
- **Use**: force-based control loops; compliant contact (see below); detecting excessive force before damage.

## Force-closure heuristics

**Force closure** is the mechanics-of-grasping condition that a grasp can resist arbitrary external wrenches. The standard test:

1. For each contact point, compute the friction cone (half-angle = arctan(μ), where μ is the friction coefficient).
2. The grasp has force closure iff the convex hull of the friction cones spans all 6 wrench dimensions.
3. Mathematically: check that the grasp matrix G has full row rank and the friction-cone constraint is satisfiable for any external wrench.

### As a post-grasp verification signal

After the grasp planner (chapter 02) proposes a grasp, the force-closure test can serve as a filter. In production:

- **Dex-Net analytic labels** are force-closure-derived; the GQ-CNN learns to predict force-closure quality. The model already embeds this heuristic.
- **At inference time**, a lightweight runtime check: given the tactile-measured contact points + estimated friction coefficient, is the grasp force-closed? If not, trigger a re-grasp.

### Published simple heuristics

- **At least two opposing contacts** on the object (parallel-jaw case).
- **Contact-map coverage > a threshold** (e.g., >15% of the sensor area on each fingertip).
- **Normal force within acceptable range** (not too low → slip; not too high → damage).

These are not substitutes for a full force-closure analysis, but they are the 80/20 production filters.

## Compliant contact strategies

**Compliant contact** is the control strategy that modulates the end-effector's response to contact: resist a small external force weakly (compliant) vs resist strongly (stiff). The spectrum:

- **Position control**: command joint angles; the arm resists all deviations stiffly. Default on most arms.
- **Admittance control**: measure external force; command velocity proportional to force. "Soft" to the touch.
- **Impedance control**: command a desired (target pose, stiffness, damping) tuple; the arm behaves as a virtual spring-damper. The default for collaborative applications.

### The strategy (chapter 02 of mod-102 is the long version)

For each manipulation phase, choose the control mode:

| Phase | Control mode | Why |
|---|---|---|
| Approach | Position | Precise; no contact expected |
| Final approach (near contact) | Impedance (stiff) | Prepared for contact |
| Contact initiation | Impedance (compliant, low stiffness) | Absorbs contact force without damage |
| Grasp closure | Position or force (tactile-gated) | Close until contact map is adequate |
| Transport | Position | Rigid motion |
| Place (near surface) | Impedance (compliant) | Absorbs placing force |

The **tactile-signal event handler** modifies this sequence when tactile events fire:

- **Slip detected** → tighten grip or reduce motion speed.
- **Excessive force** → back off; re-plan.
- **Contact map empty when grasp expected** → abort; re-grasp.

## Integration recipes per chapter

### Chapter 02 — tactile as a post-grasp verification + re-grasp signal

```
  Grasp planner (Dex-Net / GraspNet / AnyGrasp) --> candidate grasp
     |
     v
  Execute grasp --> close gripper
     |
     v
  Tactile contact map check:
    if contact_map_coverage < threshold:
      --> re-grasp (slight pose perturbation; retry)
    else:
      --> proceed
```

This is a **single-step closed loop** at the end-effector. Does not require re-training the grasp planner. Common implementation path in production.

### Chapter 03 — tactile as a place-verification signal for Transporter

```
  Transporter emits (pick, place) pose
     |
     v
  Execute pick --> tactile contact check --> if slip or weak contact, re-grasp
     |
     v
  Execute place --> tactile release check --> if object sticks, re-attempt
```

### Chapter 04 — tactile-as-input for dexterous RL

Train the RL policy with **tactile input in the observation** (not just as a verifier). Qi et al. 2023 is the reference: tactile + vision improves dexterous reorientation by 10–20 pp over vision-only on unseen objects.

Implementation:

- Mount DIGIT on each fingertip of the hand.
- During sim training: render tactile images with TACTO; add to the policy observation.
- Reward: unchanged (reorientation reward); the tactile input helps the policy infer object pose from contact.

### Chapter 05 — tactile for bimanual asymmetric stabilisation

In the "stabilise-and-manipulate" bimanual sub-task, the stabilising arm needs to apply the right force. Tactile on the stabilising gripper closes that loop:

- Tactile contact map → confirm grip coverage.
- Tactile normal force → modulate grip width (increase if slip; decrease if excess force).
- The stabilising arm runs **impedance control** keyed on the tactile reading; the manipulating arm runs position / velocity control.

## The hardware-engineering boundary

Deep tactile-sensing hardware engineering — the following topics — is **the hardware peer's authority**:

- **Elastomer formulation**: polyurethane vs silicone vs hybrid; hardness (Shore A); surface finish.
- **Camera selection inside a GelSight / DIGIT**: sensor size, FoV, frame rate.
- **Mechanical-mount design**: fingertip mount for Allegro / Shadow / commercial grippers.
- **Thermal management**: LEDs heat the elastomer; this affects sensor drift.
- **Lifetime management**: elastomer wear; replacement scheduling.
- **Firmware**: timing between LED strobes and camera exposure.

This module's engineer owns:

- **Consuming the published sensor's output** at engineer depth.
- **Training a consumer model** (contact map, slip, force) from the sensor stream.
- **Integrating tactile signals** into grasp verification, re-grasp loops, compliant contact, and dexterous RL observations.
- **Simulating** tactile with TACTO or equivalent.

If a sensor needs modification for a specific deployment (new fingertip geometry; new elastomer chemistry for a heat-sensitive environment; integration with a tendon-driven hand), that is a hardware-peer job.

## Common failure modes

- **"Tactile added 50ms latency; the policy now oscillates."** Tactile consumption rate must match the policy's decision rate. If the policy runs at 10Hz, do not feed it tactile at 100Hz; downsample. Chapter 06 of mod-102 (base-controller timing) is the source of truth.
- **"Slip detector fires false positives on non-slip motion."** Slip models trained on static objects produce false positives during intentional motion. The fix is temporal gating (only trust slip during grip-hold phases).
- **"Contact-map coverage threshold rejects good grasps on thin objects."** The coverage threshold must be object-adaptive. For thin objects (cards, pages), lower the threshold; for round objects, keep it high.
- **"Force estimate drifts over an hour-long deployment."** Thermal drift (LEDs heating the elastomer). Re-zero periodically; or use a temperature-compensation model (hardware-peer territory).
- **"Simulated tactile (TACTO) doesn't match real tactile images."** TACTO is a rendering approximation. Fine-tune the consumer model on real tactile data; use sim-to-real DR on tactile lighting (chapter 05 of mod-105).
- **"GelSight breaks every week."** Expected; elastomer lifetime is in the thousands of interactions. Budget replacement in the operations plan.

## Summary

- **Tactile sensing** closes the manipulation loop at the moment of contact — where vision and proprioception run out.
- **GelSight** and **DIGIT** are the camera-under-elastomer reference hardware; **TacTip, Soft-bubble, ReSkin** cover breadth; **force-torque sensors** (joint-torque or external FT) are the industrial default.
- **Three canonical signals**: contact map, slip, normal / shear force estimate. Every downstream recipe consumes one or more.
- **Force-closure heuristics** serve as post-grasp verification; **compliant contact strategies** (impedance / admittance control from mod-102) modulate the response to contact force.
- **Integration recipes** per chapter: tactile as grasp verifier (ch 02), place verifier (ch 03), RL observation (ch 04), asymmetric-stabilise force loop (ch 05).
- **Hardware-engineering** (elastomer, camera selection, mechanical mount, firmware) is the **hardware peer's authority** — this module consumes the sensor; it does not design it.

Chapter 07 moves to **evaluation** — ManiSkill, RoboSuite, LIBERO, COLOSSEUM — with the explicit generalisation-gap reporting standard that any manipulation promotion is gated on.
