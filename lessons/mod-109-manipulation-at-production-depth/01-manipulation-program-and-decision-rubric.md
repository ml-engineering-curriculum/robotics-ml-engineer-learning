# The Manipulation Program and the Per-Task-Shape Decision Rubric

## Motivation

The three preceding "how to train a policy" modules — mod-106 (imitation learning), mod-107 (reinforcement learning), mod-108 (VLA foundation models) — each defend one axis of the policy training space. This module is the orthogonal axis: *given a trained policy — or given no policy at all — how does the organisation ship a manipulation stack that picks up the object the user asked for and places it where the user asked?*

Manipulation is the most load-bearing surface in the robotics-ML engineer's day. Grasping is the subroutine every production manipulation task calls; pick-and-place is the architecture every warehouse and home-robot vendor ships; dexterous and bimanual recipes are the frontier the humanoid teams and the dexterous research labs push on; tactile sensing is the loop that turns "my grasp planner said 92% success" into "the gripper actually closed around the object without crushing it or dropping it."

At staff altitude the engineer does not *re-invent* grasp planning — the published portfolio of Dex-Net, GraspNet-1Billion, AnyGrasp, and Contact-GraspNet is the state of the art and will remain so through at least 2026. They also do not *blindly apply* the latest VLA to a pick-and-place task that a 100-line Transporter Network will solve with less data, less compute, and better generalisation. They author the organisation's **manipulation program**: the decision rubric that picks the right grasp planner, pick-and-place architecture, dexterous or bimanual recipe, and tactile layer per task shape; the benchmark portfolio promotion is gated on; and the vertical boundaries to the mod-111 safety surfaces and the integration-engineer peer.

This chapter writes the program, the per-task-shape rubric, and the module's boundaries to mod-106 (IL — the recipe the bimanual chapter extends), mod-107 (RL — the recipe the in-hand chapter extends), mod-108 (VLA — the policy the Transporter composes with), mod-110 (locomotion — the downstream consumer for mobile manipulation), mod-111 (deployment and safety — the eval-contract consumer), and the peer tracks this module explicitly hands off to.

## Learning objectives

- Name the **four task shapes** the rubric defends choice against — **standalone grasping**, **short-horizon pick-and-place**, **dexterous (in-hand or multi-fingered)**, **bimanual** — and the per-shape trade-offs.
- Name the **six deliverables** this module produces and how they flow into mod-110, mod-111, mod-112, project-101, project-103, and the peer tracks.
- Pin the **three peer hand-offs** — `computer-vision-engineer` for RGBD / point-cloud encoders, `industrial-robotics-integration-engineer` for warehouse deployment, `surgical-robotics-engineer` boundary into mod-111.
- Author a **per-task-shape decision rubric** mapping (task shape, object class, demo budget, contact regime, latency ceiling, safety envelope) to a grasp planner + policy head + tactile layer.
- State the **three scope boundaries** this module explicitly does not own — surgical safety case (mod-111), warehouse-floor integration and labelling pipelines (integration peer), and tactile-sensor hardware engineering (hardware peer).

## The manipulation stack, at engineer depth

A production manipulation task runs through four layers. This module lives in layers 2 and 3.

```
  Layer 4 — Planner / Language        : SayCan, Code-as-Policies, ReKep, operator UI
  Layer 3 — Policy                    : VLA (mod-108), ACT / Diffusion Policy (mod-106),
                                        in-hand RL policy (mod-107), Transporter (here)
  Layer 2 — Grasp + place primitives  : Dex-Net, GraspNet, AnyGrasp, Contact-GraspNet (here)
                                        Transporter Networks (here)
                                        tactile-guided compliant close (here)
  Layer 1 — Controller                : impedance / admittance / task-space (mod-102)
  Layer 0 — Hardware                  : arm + gripper + dexterous hand + tactile sensors
```

Mod-108 owns layer 4 scoping for VLA; this module owns the layer 2 primitives and the layer 3 policies specific to manipulation. The two meet in chapter 03: a Transporter plus a VLA is the composition most production language-conditioned pick-and-place runs today.

### Standalone grasping vs full manipulation

The simplest shape — "pick up the object on the table" — is often solved by **grasping alone**. A grasp planner proposes a 6-DoF end-effector pose + gripper width; a motion planner (mod-102) moves the arm there; the gripper closes. No policy, no IL, no RL. Dex-Net 2.0 and its successors ship exactly this.

The trap: the field has largely conflated "grasping research" with "manipulation research", and a new engineer reading GraspNet-1Billion in isolation can forget that grasping is a subroutine, not a system. The rubric below starts from the task shape, then decides whether a standalone grasp planner suffices; it does not start from the grasp planner.

### Why manipulation at staff altitude is composition, not training

Almost every claim of "we trained a new manipulation model" in the 2024–2026 literature decomposes into one of:

1. **Trained a new grasp planner** — the Dex-Net / GraspNet / AnyGrasp lineage.
2. **Trained a new pick-and-place policy** — the Transporter / CLIPort / PerAct / RVT lineage.
3. **Trained a new dexterous / bimanual policy** — the ACT / ALOHA Unleashed / Diffusion Policy lineage (mod-106).
4. **Trained a new VLA policy** — the mod-108 lineage.
5. **Added tactile input to one of the above** — the GelSight / DIGIT consumer literature.

The staff robotics-ML engineer rarely trains a new one of (1)–(5) from scratch. They pick one from each category per deployment, defend the choice, and compose. The module is organised around that composition.

## The six module deliverables

| # | Deliverable | Shipped by chapter | Consumed by |
|---|-------------|-------------------|-------------|
| 1 | **Manipulation decision rubric** — per-task-shape map to grasp planner + policy head + tactile layer | Ch 01 | Every manipulation project; mod-111 surgical scope; integration peer |
| 2 | **6-DoF grasp-planning portfolio** — Dex-Net 2.0 / 4.0, GraspNet-1Billion, AnyGrasp, Contact-GraspNet — with sensor-input variants | Ch 02 | Project-101; every pick-and-place deployment |
| 3 | **Transporter-Network pick-and-place standard** — spatial-equivariant architectures; composition with VLA | Ch 03 | Project-103; every language-conditioned manipulation stack |
| 4 | **Dexterous and bimanual recipe + IL/RL/hybrid choice** — in-hand reorientation, ACT, ALOHA Unleashed, tool use | Ch 04–05 | Project-103; every bimanual or multi-fingered deployment |
| 5 | **Tactile working-depth program** — GelSight / DIGIT consumption, force closure, compliant contact | Ch 06 | Every contact-rich deployment; mod-111 surgical scope |
| 6 | **Manipulation benchmark + reporting portfolio** — ManiSkill, RoboSuite, LIBERO, COLOSSEUM with explicit generalisation-gap reporting | Ch 07 | Mod-111 deployment gate; mod-112 program leadership |

The staff-level deliverable the module culminates in is **the manipulation standard**, authored in chapter 08 alongside the vertical-boundary citations, defended at design review, versioned, and reviewed quarterly.

## The per-task-shape decision rubric

### Step 1 — What task shape?

A **task shape** is not "a task". It is the tuple **(contact class, object class, horizon)** that determines the layer-2 and layer-3 choice. The four shapes the rubric defends:

| Task shape | Contact class | Object class | Horizon | Example |
|---|---|---|---|---|
| **Standalone grasping** | Single contact event; no in-hand phase | Rigid, graspable from top-down or side | ≤ 5 s | Bin picking; warehouse order picking; kitting |
| **Short-horizon pick-and-place** | Pick + place, one object at a time; language- or goal-conditioned | Rigid or lightly deformable | ≤ 20 s | Sorting; assembly feed; clear-the-table |
| **Dexterous (in-hand or multi-fingered)** | Multi-contact; in-hand reorientation; tool use | Small, requiring finger coordination | ≤ 60 s | Cube reorientation; screw-driving; tool grasping |
| **Bimanual** | Two arms coordinated; one may stabilise while the other manipulates | Large, deformable, or requiring coupled motion | ≤ 3 min | Folding cloth; threading cables; opening containers |

Chapter 02 serves the first; chapter 03 serves the second; chapters 04 and 05 serve the third and fourth. Long-horizon manipulation (≥ 3 min with multiple distinct phases) is served by composing a planner on top (chapter 08 of mod-108 writes that composition); this module focuses on the primitive layer the planner calls.

### Step 2 — Which grasp planner?

| Task shape | First-choice grasp planner | Fallback | Why |
|---|---|---|---|
| **Bin picking, unknown objects** | **AnyGrasp** (SE(3)-equivariant; 7-DoF over any scene; closed-set + open-set) | **GraspNet-1Billion** baseline | AnyGrasp is the 2026 default for unknown-object bin picking; trained on GraspNet-1Billion with SE(3) augmentations |
| **Bin picking, known-CAD objects** | **Dex-Net 4.0** (parallel-jaw + suction dual arm) | **Contact-GraspNet** | Dex-Net has the strongest evidence on cluttered-scene suction + parallel-jaw combination; works when CAD is available |
| **Point-cloud-first scenes (no RGB)** | **Contact-GraspNet** | **GraspNet-1Billion** | Contact-GraspNet operates directly on point clouds without a dense RGB input |
| **RGBD-first scenes with scene captioning** | **GraspNet-1Billion** baseline | **AnyGrasp** | GraspNet-1Billion is the canonical RGBD training corpus and model family; the most-reproduced baseline |
| **Tactile-integrated grasping** | Dex-Net or AnyGrasp **+ tactile re-grasp** (ch 06) | — | No off-the-shelf model ships tactile; chapter 06 writes the add-on recipe |

Chapter 02 is the long version; this table is the rubric.

### Step 3 — Which policy layer above the grasp planner?

| Task shape | First-choice policy layer | Fallback | Why |
|---|---|---|---|
| **Standalone grasping** | None (grasp planner → motion planner → gripper) | — | A policy is not needed; adds latency and failure modes |
| **Short-horizon pick-and-place, goal-image-conditioned** | **Transporter Network** or **CLIPort** | **PerAct** / **RVT** | Transporter class is spatially equivariant → strong data efficiency; CLIPort adds language-conditioning on top |
| **Short-horizon pick-and-place, language-conditioned** | **Transporter + VLA composition** (ch 03) | **OpenVLA end-to-end** | Transporter handles spatial reasoning; VLA handles language → subgoal grounding |
| **Dexterous in-hand** | **RL on parallel sim** (mod-107) | **ACT or Diffusion Policy with 200+ demos** | In-hand needs contact-rich exploration RL is better at; IL only works at scaled-demo budgets |
| **Bimanual coordination** | **ACT or ALOHA Unleashed** (mod-106) | **π₀ / RDT-1B** (mod-108) if generalist needed | Task-specific IL beats generalist VLA on in-distribution bimanual; VLA wins cross-task |

Chapter 03 writes the Transporter + VLA composition; chapters 04 and 05 write the dexterous and bimanual recipes; the policy-training details are mod-106 / 107 / 108 upstream.

### Step 4 — Tactile layer: add or skip?

Tactile sensing is not free. Every GelSight or DIGIT adds (a) a hardware mount the mod-111 safety case has to approve, (b) a sensor-driver stack a team member has to own, and (c) a new input stream the policy has to consume. The rubric:

| Contact regime | Tactile layer? | Why |
|---|---|---|
| Top-down grasp, rigid object | Skip | Grasp planner's force-closure heuristic suffices |
| Pick-and-place, rigid object, low-clutter | Skip | Vision-only closed-loop is usually enough |
| Pick-and-place, deformable object (cloth, cable) | **GelSight or DIGIT on fingertips** | Visual-only loses the slip signal; tactile sees it |
| Fine assembly (peg-in-hole, mating connectors) | **Force/torque + optional GelSight** | Sub-mm alignment is impossible without contact feedback |
| In-hand dexterous reorientation | **Fingertip tactile is state-of-the-art for 2026**; optional for some tasks | Chapter 06 writes the rule |
| Surgical | **Deep hardware co-design** | Out of scope for this module; mod-111 and the hardware peer own it |

Chapter 06 writes the "consume the sensor model" recipe; hardware engineering is explicitly out of scope.

### Step 5 — What evaluation and reporting regime?

Every manipulation promotion passes chapter 07's benchmark portfolio:

- **ManiSkill** (SAPIEN-based benchmark; broad skill variety) — the generalist manipulation benchmark.
- **RoboSuite / MimicGen** — the scalable-demo-generation benchmark; feeds IL recipes.
- **LIBERO** — the **lifelong / continual manipulation** benchmark; the only published benchmark that explicitly tests forgetting and transfer across task suites.
- **COLOSSEUM** — the **perturbation-robustness** benchmark; systematically varies 14 perturbation axes on top of RLBench tasks.

With explicit **generalisation-gap reporting**: the delta between in-distribution success and the perturbed / held-out / cross-task success rate is as important as the headline number. Chapter 07 writes the reporting standard.

## Where the module meets the rest of the stack

```
   +-----------------+   +-----------------+   +-----------------+
   | Mod-106 (IL)    |   | Mod-107 (RL)    |   | Mod-108 (VLA)   |
   | - ACT / Diff Pol|   | - massively par |   | - OpenVLA, π₀,  |
   | - bimanual rec. |   |   RL harness    |   |   RDT-1B, GR00T |
   +--------+--------+   +--------+--------+   +--------+--------+
            |                     |                     |
            v                     v                     v
   +------------------------------------------------------------+
   | Mod-109 — Manipulation at production depth (THIS MODULE)   |
   |                                                            |
   | - per-task-shape rubric                                    |
   | - 6-DoF grasp planner portfolio (Dex-Net / GraspNet / ...) |
   | - Transporter + VLA composition                            |
   | - dexterous / bimanual recipe + IL/RL/hybrid choice        |
   | - tactile working-depth program                            |
   | - ManiSkill / RoboSuite / LIBERO / COLOSSEUM reporting     |
   | - manipulation standard + vertical boundaries              |
   +---------+---------------------------------+----------------+
             |                                 |
             v                                 v
   +----------------+   +-----------------+   +-------------------+
   | Mod-110        |   | Mod-111         |   | Integration peer  |
   | Locomotion /   |   | Deployment /    |   | (warehouse / fact.|
   | whole-body     |   | surgical safety |   | mobile manipulat'n|
   +----------------+   +-----------------+   +-------------------+
```

- **Upstream to mod-106.** ACT and Diffusion Policy are the policy-head substrate chapter 05's bimanual recipe builds on; the LeRobot dataset convention from mod-106 ch 07 is the data substrate this module's exercises use.
- **Upstream to mod-107.** The massively-parallel RL harness is the training recipe chapter 04's in-hand reorientation runs on; mod-107's reporting discipline is the statistical substrate chapter 07 extends.
- **Upstream to mod-108.** The VLA layer chapter 03 composes a Transporter on top of; π₀ and RDT-1B as the dexterous and bimanual VLA references chapter 05 defends against.
- **Downstream to mod-110.** Mobile-manipulation chapter 03 composes with mod-110's base-arm coordination; the upper-body manipulation policies this module ships are what mod-110's whole-body controller carries.
- **Downstream to mod-111.** The surgical-manipulation safety case and the warehouse deployment envelope both consume this module's standard; chapter 08 writes the hand-off. **Surgical safety-case authoring belongs to mod-111 and is not re-written here.**
- **Sideways to `computer-vision-engineer`** (peer, level 40). RGBD + point-cloud encoder portfolio is the peer's authority; chapter 02 co-authors the grasp-planning encoder choice.
- **Sideways to `industrial-robotics-integration-engineer`** (peer, level 30). Warehouse / factory mobile-manipulation integration, labelling pipelines, PLC + fieldbus integration, operator training are the peer's authority; chapter 08 writes the hand-off.

## What this module explicitly does not own

1. **Surgical safety-case engineering.** Subguidelines FDA 510(k) / class II–III, surgical workflow validation, master-slave latency budgeting, and clinical evaluation are **mod-111** work. This module teaches enough tactile and force-feedback depth to interface with the surgical surface, but the safety case belongs to mod-111 + the surgical-robotics peer.
2. **Warehouse / factory mobile-manipulation integration.** PLC integration, fieldbus (EtherCAT / PROFINET) safety, warehouse execution system (WES / WCS) interfaces, labour-regulation compliance, and the vendor-side labelling and QA pipelines are the `industrial-robotics-integration-engineer` peer's authority.
3. **Tactile-sensor hardware engineering.** Sensor fabrication, elastomer formulation, camera selection inside a GelSight, mechanical-mount design for fingertip tactile are the hardware peer's authority. This module teaches the engineer to **consume** GelSight / DIGIT output; it does not teach them to build a new tactile sensor.

## Common bugs the engineer debugs quarterly

- **"GraspNet scores 92% on the eval but our bin picking is 40%."** The GraspNet eval distribution is a specific depth sensor and camera pose; your deployment's depth sensor is different. The fix is chapter 02's "regenerate the training synthetic set with your intrinsics and extrinsics" recipe, not more training data on the baseline.
- **"Our Transporter works in sim at 95%; on the real robot it gets 20%."** Transporter is spatial-equivariant in the *image plane*, not the world. If your real-robot camera has a different pitch than the training sim camera, the equivariance assumption breaks. Chapter 03 writes the camera-calibration contract.
- **"OpenVLA zero-shots pick-and-place at 30%; our Transporter + language-head gets 85% with 50 demos."** This is the common VLA-vs-specialist tradeoff. Chapter 03 defends the choice: Transporter wins the short-horizon-single-task shape; VLA wins the open-set multi-task shape.
- **"In-hand cube reorientation plateau after 2B sim steps."** The 2026 state of the art plateaus at 85–95% on simplified in-hand on simulated hardware. Pushing past that requires tactile integration (chapter 06) or better domain randomisation (mod-105). Expectations of 99% in simulation on a real hand are not credible.
- **"ALOHA Unleashed baseline doesn't converge on our setup."** Unleashed's recipe is sensitive to camera count and placement. If your bimanual setup only has 2 cameras instead of 4, the recipe needs adjustment — not more demos.
- **"LIBERO score good; deployment is bad."** LIBERO is **continual / lifelong** — scoring well on LIBERO-10 does not predict single-task performance. The benchmark portfolio in chapter 07 covers all four benchmarks for a reason; one score alone is not sufficient.
- **"COLOSSEUM shows our policy loses 20pp under lighting perturbation."** That is the perturbation-robustness number; it is useful. Report it as a generalisation-gap number alongside the headline success rate; do not hide it.
- **"Our tactile integration helps grasps but hurts motion planning."** Tactile streams add latency; if the policy consumes tactile at 100Hz and acts at 10Hz, the loop can oscillate. Chapter 06 writes the loop-rate contract.

## Summary

- **Manipulation at staff altitude is composition**, not training a new model. The engineer picks a grasp planner from the portfolio, a policy layer from mod-106/107/108, and a tactile layer, defends the choice per task shape, and reports the generalisation gap.
- The module ships **six deliverables**: the decision rubric, the 6-DoF grasp-planning portfolio, the Transporter + VLA composition, the dexterous and bimanual recipe + IL/RL/hybrid choice, the tactile working-depth program, and the manipulation benchmark + reporting portfolio.
- **Three peer hand-offs**: `computer-vision-engineer` for encoders, `industrial-robotics-integration-engineer` for warehouse integration, surgical scope into mod-111.
- **Three scope boundaries**: surgical safety case (mod-111), warehouse integration (integration peer), tactile-sensor hardware engineering (hardware peer).
- Boundaries: **mod-106 / 107 / 108** are upstream; **mod-110 / 111** are downstream; **mod-112** picks up the standard-maintenance cadence.

Chapter 02 opens the 6-DoF grasp-planning portfolio — Dex-Net, GraspNet-1Billion, AnyGrasp, Contact-GraspNet — and the defended sensor-input choice.
