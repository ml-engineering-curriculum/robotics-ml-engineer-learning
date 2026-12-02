# Transporter Networks and VLA Composition for Language-Conditioned Pick-and-Place

## Motivation

Once a grasp planner (chapter 02) has produced a 6-DoF pick pose, the next question is *where does the object go?* Pick-and-place is the shape where a dedicated, spatially-structured architecture consistently outperforms end-to-end IL on data efficiency: when the task has geometric structure — "put the red block on the blue plate", "stack the cups", "slide the chip into the slot" — a model that explicitly reasons about spatial relationships needs an order of magnitude fewer demonstrations than a transformer-head IL policy.

**Transporter Networks** (Google, 2020) and the family that followed (CLIPort, PerAct, RVT, RVT-2, and the SE(3)-equivariant extensions from Boston University / MIT / Columbia) are that architecture. Separately, the mod-108 VLA family — OpenVLA, Octo, π₀, GR00T, RDT-1B — is the language-conditioned generalist layer. Composing a Transporter with a VLA — *Transporter for spatial reasoning, VLA for language-conditioned object selection and sub-goal planning* — is the 2026 strongest open-source recipe for language-conditioned pick-and-place when the demo budget is a few hundred to a few thousand episodes per task.

This chapter walks the Transporter Network at engineer depth, surveys the family's evolution (CLIPort, PerAct, RVT), writes the camera-calibration contract that the spatial equivariance depends on, and defends the composition with a mod-108 VLA for language-conditioned stacks.

## Learning objectives

- Define the **Transporter Network** at engineer depth — the two-stream query + key architecture, the spatial equivariance claim, the pick-affordance + place-affordance factorisation.
- State the **data-efficiency claim** — the empirical ~10× advantage over end-to-end IL for structured pick-and-place — and where it holds vs breaks.
- Walk the **family evolution** — Transporter → CLIPort → PerAct → RVT / RVT-2 — and the design decision each member adds.
- State the **camera-calibration contract** the equivariance assumption depends on and the common failure mode when it is violated.
- Author the **Transporter + VLA composition** — when each layer is authoritative, how they communicate, and the end-to-end inference path.
- Defend the **per-task choice** — Transporter alone, VLA alone, Transporter + VLA, or no learned policy (plain grasping) — at a design review.

## Reading pointers

### Primary

- Andy Zeng, Pete Florence, Jonathan Tompson, Stefan Welker, Jonathan Chien, Maria Attarian, Travis Armstrong, Ivan Krasin, Dan Duong, Vikas Sindhwani, Johnny Lee. *Transporter Networks: Rearranging the Visual World for Robotic Manipulation*. CoRL 2020. [arXiv:2010.14406](https://arxiv.org/abs/2010.14406). [transporternets.github.io](https://transporternets.github.io/).
- Mohit Shridhar, Lucas Manuelli, Dieter Fox. *CLIPort: What and Where Pathways for Robotic Manipulation*. CoRL 2021. [arXiv:2109.12098](https://arxiv.org/abs/2109.12098). [cliport.github.io](https://cliport.github.io/).
- Mohit Shridhar, Lucas Manuelli, Dieter Fox. *Perceiver-Actor (PerAct): A Multi-Task Transformer for Robotic Manipulation*. CoRL 2022. [arXiv:2209.05451](https://arxiv.org/abs/2209.05451). [peract.github.io](https://peract.github.io/).
- Ankit Goyal, Jie Xu, Yijie Guo, Valts Blukis, Yu-Wei Chao, Dieter Fox. *RVT: Robotic View Transformer for 3D Object Manipulation*. CoRL 2023. [arXiv:2306.14896](https://arxiv.org/abs/2306.14896). [robotic-view-transformer.github.io](https://robotic-view-transformer.github.io/).
- Ankit Goyal, Valts Blukis, Jie Xu, Yijie Guo, Yu-Wei Chao, Dieter Fox. *RVT-2: Learning Precise Manipulation from Few Demonstrations*. RSS 2024. [arXiv:2406.08545](https://arxiv.org/abs/2406.08545).

### Equivariance background

- Taco Cohen, Max Welling. *Group Equivariant Convolutional Networks*. ICML 2016. [arXiv:1602.07576](https://arxiv.org/abs/1602.07576). The equivariance machinery Transporter informally uses.
- Haojie Huang, Dian Wang, Robin Walters, Robert Platt. *Equivariant Transporter Network*. RSS 2022. [arXiv:2202.09400](https://arxiv.org/abs/2202.09400). The explicit SE(2)-equivariant extension.

### Benchmarks the family reports on

- **Ravens** — the Transporter-paper benchmark (12 simulated tabletop rearrangement tasks). [github.com/google-research/ravens](https://github.com/google-research/ravens).
- **RLBench** — the Imperial College benchmark that CLIPort / PerAct / RVT report on. [github.com/stepjam/RLBench](https://github.com/stepjam/RLBench).
- **LIBERO** — the continual-manipulation benchmark (chapter 07). [github.com/Lifelong-Robot-Learning/LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO).

## Transporter Networks at engineer depth

### The pick-and-place decomposition

Every pick-and-place action can be factored into:

```
  action = (SE(2) pick pose, SE(2) place pose)
```

in the **top-down 2D plane** of a tabletop. Transporter Networks exploits that by predicting each component as a **pixel-space heatmap** on a top-down projected observation.

### The two-stream architecture

```
  input: top-down heightmap (RGBD projected to 2D top-down) at time t

  Pick stream:
    heightmap ---> Pick FCN ---> pick heatmap (H x W)
    argmax over pixels --> pick pose (x_p, y_p)

  Place stream:
    heightmap ---> Query FCN ---> query features (H x W x C)
    heightmap + language --> Key FCN ---> key features (H x W x C)
    cross-correlate query @ (x_p, y_p) with key --> place heatmap (H x W, with orientations)
    argmax over pixel + orientation --> place pose (x_q, y_q, theta_q)
```

The **cross-correlation step** is where the magic is: the pick region's features are "transported" over the scene and matched against all candidate place locations. This matches how a human reasons about pick-and-place: find a feature; find where that feature should go.

### The equivariance claim

Because the cross-correlation is a **convolution in SE(2)**, translating the input scene translates the predicted pick-and-place by the same amount. If the training data covered one specific object layout, the model generalises to all translated and (with orientation discretisation) rotated layouts.

The empirical consequence: **Transporter achieves 90%+ success on Ravens tasks with as few as 10 demos** where an end-to-end IL baseline (BC on image + action) requires 100–1000 demos. This is the data-efficiency claim that keeps Transporter in the production manipulation portfolio despite the VLA wave.

### Design decisions that matter

- **Top-down heightmap, not RGBD.** The input is a top-down orthographic rendering of the scene's heightmap, not the raw RGBD. This is what makes the equivariance exact.
- **Pick pose argmax, place pose argmax + orientation.** The action space is **not** continuous regression; it is pixel argmax, which (a) is easier to train, (b) gives multi-modal predictions for free (the heatmap can have multiple peaks).
- **No VLM.** Transporter was pre-CLIP; language-conditioning is bolted on in CLIPort.

### Limitations

- **Top-down only.** Tasks with side-grasps or angled approaches need extensions (see RVT below).
- **2D action space.** No z-height prediction; z is inferred from the heightmap. Tasks requiring independent z (stacking at specific heights) are harder.
- **Camera calibration dependent.** The heightmap is constructed from one or more calibrated RGBD cameras; miscalibration breaks equivariance.

## The family evolution

### CLIPort — adding language

Replace the Key FCN's visual encoder with **a CLIP-pretrained visual-language encoder** and condition on language. The Pick stream and Place stream each receive the language instruction. Key-query matching now matches on visual-semantic features, not just visual ones.

**Result**: Transporter's data efficiency + language conditioning. CLIPort was the dominant language-conditioned pick-and-place model 2021–2023.

### PerAct — 3D voxelisation, multi-task transformer

Replace the top-down heightmap with a **voxelised 3D representation** and use a Perceiver transformer to predict the next keyframe pose (position + rotation + gripper + collision flag) in voxel space.

**Why 3D voxelisation**: top-down loses information about occluded regions and vertical structure. Voxelisation handles 3D stacking, drawer-open, and other out-of-plane tasks.

**Why Perceiver**: handles the long sequence of voxel tokens efficiently.

**Result**: multi-task language-conditioned manipulation at RLBench depth, with better 3D generalisation than CLIPort.

### RVT and RVT-2 — multi-view projected rendering

Replace voxelisation (expensive) with **multi-view projections** of the scene (orthographic views from front / back / left / right / top / bottom) and run a transformer on the concatenated projected images.

**Why projected views**: 100× faster than voxelisation; preserves the 2D-image structure the Transporter equivariance exploits.

**RVT-2** adds few-demo-regime specialisation and sub-mm precision on the RLBench tasks.

**Result**: the 2024 state of the art for IL-driven pick-and-place at a few hundred demos per task.

### Family summary

| Model | Year | Input | Language? | Equivariance | Best task shape |
|---|---|---|---|---|---|
| Transporter | 2020 | Top-down heightmap | No | SE(2) implicit | Short-horizon 2D rearrangement |
| CLIPort | 2021 | Top-down heightmap + language | Yes | SE(2) implicit | Language-conditioned pick-and-place |
| PerAct | 2022 | Voxelised 3D + language | Yes | None explicit | Multi-task 3D with keyframe discretisation |
| RVT | 2023 | Multi-view projections + language | Yes | Approximate | Multi-task 3D with better efficiency |
| RVT-2 | 2024 | Multi-view projections + language | Yes | Approximate | Few-demo-regime; sub-mm precision |
| Equivariant Transporter | 2022 | Top-down + language | Yes | **SE(2) explicit** | Structured research setting |

## The camera-calibration contract

The equivariance in Transporter (and the generalisation in RVT) depends on the heightmap / multi-view projection being computed consistently between training and deployment. The contract:

- **Known camera intrinsics.** All training and deployment cameras have calibrated intrinsics (focal length, principal point, distortion). ROS 2 camera_calibration provides this.
- **Known extrinsics (camera pose in world).** The heightmap projection requires knowing where the camera is relative to the tabletop. Hand-eye calibration (mod-104) provides this.
- **Consistent heightmap resolution and bounds.** A 640×480 heightmap at 2.5mm/pixel is different from a 320×240 at 5mm/pixel. The training resolution must match the deployment resolution.
- **Depth-noise model**. Sim-to-real requires the training heightmap to have realistic depth noise (chapter 05 of mod-105).

Violating any of these is the single most common Transporter failure mode. If you hand a Transporter a heightmap computed from a differently-calibrated camera, the implicit "the scene is 2.5mm/pixel" assumption breaks and performance collapses.

## The Transporter + VLA composition

### When each layer is authoritative

A VLA is a *generalist* policy; a Transporter is a *specialist* architecture. Composing them is not "run both"; it is "assign the sub-problem each is strongest at":

| Sub-problem | Layer authoritative | Why |
|---|---|---|
| Language → object identification | VLA | VLA's VLM backbone (SigLIP + DINOv2) identifies the referenced object; Transporter's CLIPort key features alone are weaker on novel objects |
| Language → high-level intent (pick, place, stack) | VLA | The VLA's language-to-intent mapping is strong |
| Short-horizon spatial pick-and-place execution | Transporter | Order-of-magnitude data efficiency; stronger geometric generalisation |
| Novel unseen object pick-and-place | VLA | Transporter does not generalise to unseen object classes; VLA does (via SigLIP vision) |
| Long-horizon (clear the table) | VLA + planner (mod-108 ch 08) | Transporter is single-step; VLA + planner handles sequencing |

### Composition patterns

Two patterns dominate:

**Pattern A — VLA as sub-goal generator, Transporter as executor.**

```
  Instruction: "stack the red cup on the blue plate"
                 |
                 v
          VLA (OpenVLA, ...) emits a sub-goal description:
                  pick: red cup
                  place: on top of blue plate
                 |
                 v
          Transporter / CLIPort executes the sub-goal: pick pose + place pose
                 |
                 v
          Motion planner + controller
```

Good for structured scenes with known task vocabulary.

**Pattern B — Transporter as region-of-interest proposer, VLA as decision maker.**

```
  Scene observation
    |
    v
  Transporter proposes top-K pick-place candidate pairs (each with a geometric score)
    |
    v
  VLA scores each candidate against the language instruction ("is this the red cup?")
    |
    v
  Winner → Motion planner + controller
```

Good when the geometric ambiguity is low but the semantic ambiguity is high.

### Communication contract

Whichever pattern, the interface between the layers must be strict:

- **Message format**: a canonical pick-place-candidate protobuf with pose + score + object-ID + text-caption.
- **Rate**: the VLA runs at ~10Hz; the Transporter runs at ~30Hz. The slower sets the composition rate.
- **Fallback**: if the VLA refuses or errors, the Transporter's top-1 geometric candidate is used; if the Transporter finds no feasible candidate, the stack halts and raises.

## The per-task choice — defended

| Task | First choice | Defence |
|---|---|---|
| 10-demo tabletop rearrangement research | **Transporter** or Equivariant Transporter | Data efficiency; no language needed |
| 200-demo single-arm language-conditioned pick-and-place | **CLIPort** or **RVT-2** | Best IL-only for the demo budget |
| Multi-task language-conditioned manipulation (10+ tasks) | **PerAct / RVT-2** or **Transporter + VLA composition** | Depends on task variety; if novel objects are expected, prefer Transporter + VLA |
| Mobile-manipulation with language and base | **π₀.₅ + Transporter for the pick primitive** (mod-108 ch 05) | VLA handles the mobile-manipulation story; Transporter handles the pick primitive within it |
| Dexterous (in-hand reorientation) | Chapter 04's RL recipe | Not pick-and-place; different task shape |

## Common failure modes

- **"Transporter works in sim at 95%; on the real robot it gets 30%."** Camera-calibration gap (most common) or heightmap resolution gap. Check intrinsics + extrinsics + heightmap pixel scale. 90% of this failure is resolved by matching the deployment camera to the training camera's effective resolution.
- **"CLIPort doesn't generalise to unseen object classes."** Correct: CLIPort's vision tower is CLIP-pretrained, but the task head trains on seen classes. For open-set generalisation, compose with a VLA as per Pattern A or B above.
- **"PerAct voxel resolution forces a trade-off."** The voxel resolution bounds the achievable pose precision; 1cm voxels cannot do sub-mm placements. RVT-2's projection approach avoids this.
- **"RVT-2 trained on 5 demos; sub-mm placement still fails."** The RVT-2 claim is "few-demo", not "1-demo". For sub-mm precision at 5 demos the training camera pose must be well-matched to deployment; otherwise budget 50+ demos.
- **"Transporter + VLA composition oscillates between the two layers."** Composition rate mismatch. Pin the VLA at the slower rate; the Transporter runs faster but waits on the VLA's sub-goal. Do not allow the Transporter to "catch up" by producing a new candidate pair during a VLA inference.

## Summary

- **Transporter Networks** parameterise pick-and-place as an argmax over a top-down heatmap, exploiting SE(2) cross-correlation for ~10× data efficiency over end-to-end IL on structured tasks.
- The **family evolution** — CLIPort, PerAct, RVT, RVT-2 — adds language-conditioning, 3D voxelisation, multi-view projection, and few-demo specialisation.
- The **camera-calibration contract** is the main source of Transporter sim-to-real failure; strict intrinsic + extrinsic + resolution matching is required.
- **Composition with a mod-108 VLA** assigns language / open-set to the VLA and spatial execution to the Transporter; two canonical patterns (A — VLA as sub-goal generator; B — Transporter as RoI proposer) dominate.
- The **per-task defence**: Transporter alone for 10-demo research; CLIPort / RVT-2 for 200-demo single-task; Transporter + VLA for open-set multi-task language-conditioned; mod-108 π₀.₅ + Transporter for mobile manipulation.

Chapter 04 moves to dexterous manipulation — in-hand reorientation and tool use — where the Transporter-class architectures no longer apply and the IL / RL / hybrid choice becomes the staff-level decision.
