# Vertical Boundaries and the Manipulation Standard

## Motivation

Chapters 02–07 shipped the technical content of the manipulation program: the grasp-planning portfolio, the Transporter + VLA composition, the dexterous and bimanual recipes, the tactile integration, the benchmark portfolio. This chapter is the staff-level deliverable — the **manipulation standard** that the organisation adopts across teams — plus the **vertical boundaries** to the two surfaces the module does not own: **surgical manipulation** (mod-111 + hardware peer) and **warehouse / industrial mobile manipulation** (integration peer).

The standard is the chapter 09 of mod-108 analogue: the one-page document the organisation references, authored at the end of the module, defended at a design review, versioned, and reviewed quarterly. Every manipulation project — grasping stack, pick-and-place, dexterous research, bimanual deployment — references this document as the contract; the chapter-07 evaluation report is the gate the standard writes.

## Learning objectives

- Author the **manipulation standard** — the one-page document that references the chapters 02–07 deliverables and the chapter-07 promotion gate.
- State the **vertical boundary to mod-111** for surgical manipulation at design-review depth, with the scope and non-scope explicit.
- State the **vertical boundary to the warehouse / industrial mobile-manipulation integrations** at design-review depth.
- State the **three peer hand-off contracts** — `computer-vision-engineer` for RGBD / point-cloud encoders, `industrial-robotics-integration-engineer` for warehouse / factory integration, surgical-robotics boundary for surgical.
- Set the **quarterly review cadence** mod-112 picks up.

## The manipulation standard

### Section 1 — Purpose

This standard defines the organisation's manipulation program: the per-task-shape decision rubric, the grasp-planning portfolio, the pick-and-place and dexterous / bimanual recipes, the tactile integration, the benchmark portfolio, and the promotion gate. Every manipulation project references this document; every new policy passes the promotion gate; the standard is versioned, and this is version 1.0 as of 2026-Q4 (the author updates per the quarterly-review cadence).

### Section 2 — Scope and non-scope

**In scope**:

- 6-DoF grasp planning for parallel-jaw and suction grippers.
- Pick-and-place policies (Transporter, CLIPort, PerAct, RVT, RVT-2).
- Dexterous recipes on multi-fingered hands (Shadow, Allegro, LEAP, Inspire).
- Bimanual coordination recipes (ACT, ALOHA Unleashed, π₀ / RDT-1B for VLA-based).
- Tactile consumption (GelSight, DIGIT) and compliant-contact strategies.
- Manipulation benchmark portfolio (ManiSkill, RoboSuite, LIBERO, COLOSSEUM).

**Explicit non-scope** (these boundaries are load-bearing):

- **Surgical manipulation safety case** → **mod-111**.
- **Warehouse / factory mobile-manipulation integration** (PLC, fieldbus, WES / WCS) → **`industrial-robotics-integration-engineer` peer**.
- **Tactile-sensor hardware engineering** → hardware peer.
- **Dexterous-hand hardware engineering** → hardware peer.
- **Deep base-controller dynamics** → **mod-102**.
- **Navigation / SLAM** → **mod-103** and **mod-110** (depending on robot class).
- **Deep agent orchestration for long-horizon language-conditioned tasks** → `senior-agentic-ai-engineer` peer (via mod-108 ch 08).

### Section 3 — Per-task-shape decision rubric (chapter 01 reproduced)

| Task shape | Grasp planner | Policy layer | Tactile layer |
|---|---|---|---|
| Standalone grasping (unknown objects) | AnyGrasp | None | Optional (verifier) |
| Standalone grasping (CAD-known) | Dex-Net 4.0 | None | Optional (verifier) |
| Standalone grasping (point-cloud first) | Contact-GraspNet | None | Optional (verifier) |
| Pick-and-place (goal-image) | AnyGrasp or Dex-Net | Transporter | Verifier |
| Pick-and-place (language, structured) | AnyGrasp or Dex-Net | CLIPort or RVT-2 | Verifier |
| Pick-and-place (language, open-set) | AnyGrasp | Transporter + VLA (mod-108) | Verifier |
| Dexterous in-hand reorientation | — | RL on parallel sim (mod-107) | **Required** (observation) |
| Dexterous tool use | — | IL / ALOHA Unleashed; VLA for generalisation | Required (observation) |
| Bimanual coordinated single-task | — | ACT / ALOHA Unleashed | Optional |
| Bimanual multi-task / novel object | — | π₀ or RDT-1B | Optional |
| Bimanual stabilise-and-manipulate | — | ACT + impedance | **Required** on the stabilising arm |
| Mobile bimanual | — | Mobile ALOHA or π₀.₅ + base | Optional |
| Sub-mm assembly | — | Hybrid (BC + residual RL) | Required |

### Section 4 — Grasp-planning portfolio (chapter 02 reproduced)

The four approved families, with per-use-case defaults:

1. **AnyGrasp** — default for unknown-object bin picking (RGBD input).
2. **Dex-Net 4.0** — default for CAD-known bin picking + suction-plus-parallel-jaw.
3. **Contact-GraspNet** — default for point-cloud-first (low-light, no RGB).
4. **GraspNet-1Billion baseline** — research baseline; keep for reproducibility.

Approved encoders (co-authored with CV peer): PointNet++, SE(3)-equivariant point backbones, sparse-conv nets. CV peer owns backbone choice; this standard pins the grasp-planner model.

### Section 5 — Pick-and-place standard (chapter 03 reproduced)

Transporter Network / CLIPort / PerAct / RVT / RVT-2 family. Specific composition rules with mod-108 VLA:

- **Pattern A**: VLA emits sub-goals; Transporter executes. For structured language-conditioned tasks.
- **Pattern B**: Transporter proposes top-K candidates; VLA scores. For open-set with semantic ambiguity.
- **Communication**: strict pick-place-candidate protobuf; composition rate = slower of the two layers.

### Section 6 — Dexterous / bimanual recipes (chapters 04–05 reproduced)

Defended per sub-task. Authorised recipe reference implementations pinned to:

- **In-hand reorientation**: IsaacLab PPO + ADR + DIGIT tactile (Qi et al. 2023 reference).
- **Tool use**: ALOHA Unleashed with the published diffusion-head policy; optional VLA fine-tune (π₀ or RDT-1B) for cross-tool generalisation.
- **Bimanual**: ACT + ALOHA 2 or ALOHA Unleashed; VLA extension when multi-task.
- **Hybrid**: HIL-SERL reference for the residual RL step.

### Section 7 — Tactile working-depth program (chapter 06 reproduced)

Consume GelSight / DIGIT via published consumer models (contact map, slip, normal / shear force). Compliant contact via impedance / admittance control from mod-102. **Hardware engineering is out of scope.**

### Section 8 — Promotion gate (chapter 07 reproduced)

Every manipulation policy passes:

- ManiSkill in-distribution ≥ surface threshold.
- LIBERO (where continual-learning relevant) ≥ surface threshold; FWT + NBT reported.
- COLOSSEUM compositional perturbation ≥ surface threshold.
- Deployment-mirror real-robot eval ≥ surface threshold; max gap ≤ surface tolerance.
- One-page manipulation evaluation report filed per chapter-07 template.

Thresholds are deployment-specific; chapter 07 ships the starting-point table.

### Section 9 — Peer hand-offs

Three peer contracts, maintained as linked documents:

- **CV peer** (level 40) — encoders and backbones.
- **Industrial-integration peer** (level 30) — warehouse / factory integration.
- **Surgical boundary** (into mod-111) — surgical safety-case and clinical validation.

### Section 10 — Review cadence

- **Quarterly review** by the staff robotics-ML engineer authoring this standard, co-reviewed by the CV peer.
- **Trigger-based review**: when a new grasp-planner or dexterous recipe is published at a research-conference-paper level that beats the standard's defaults by > 10 pp on the portfolio, re-evaluate.
- **Promotion-gate audit** per manipulation project — the project's one-page evaluation report is attached to this standard's change log as evidence.

## Vertical boundary — surgical manipulation (into mod-111)

Surgical-robot manipulation is a real manipulation surface — but the safety-case engineering, regulatory certification, and clinical validation are **mod-111's authority**, not this module's. The boundary:

### What this module teaches that is useful for surgical

- Tactile and force-feedback consumption (chapter 06) — surgical tasks are contact-rich.
- Bimanual coordination (chapter 05) — surgical is typically master-slave bimanual.
- Compliant contact (chapter 06) — surgical requires it.
- VLA fine-tuning on a surgical corpus (mod-108 ch 03 and 10) — the data-training recipe.

### What this module does NOT teach

- **FDA 510(k) / class II–III submission** — mod-111's authority.
- **Clinical workflow validation** — mod-111's authority.
- **Master-slave latency budgeting under regulatory constraint** — mod-111's authority.
- **Surgical workflow phase-recognition models** — surgical-robotics peer's authority; this module teaches standalone manipulation, not phase recognition.
- **Hand tremor compensation** — bio-mechatronics; outside both this module and mod-111's authority.
- **Safety certification of the surgical-manipulation stack** — mod-111 + regulatory-affairs peer.

### The hand-off

A surgical-manipulation deployment uses this module's recipes (tactile, bimanual VLA, compliant contact, dexterous techniques as applicable) composed with mod-111's **safety-case framework** (envelope engineering, hazard analysis, verification plan, submission documentation). The surgical-robotics peer provides the workflow and clinical-specific layer.

The handoff contract in one sentence: *this module teaches the surgical engineer the recipe; mod-111 teaches them the submission.*

## Vertical boundary — warehouse / industrial mobile manipulation

Warehouse and factory floor mobile-manipulation deployments (Amazon Robotics, Symbotic, Kiva successors, dexterous warehouse arms from Dexterity, Covariant, Osaro, Ambi, Figure's commercial deployments) are real deployments, but the integration work is the **`industrial-robotics-integration-engineer` peer's** authority.

### What this module teaches that is useful for warehouse

- The grasp-planning portfolio (chapter 02) — warehouse bin picking is Dex-Net 4.0 or AnyGrasp territory.
- The pick-and-place composition (chapter 03) — warehouse sorting and kitting use Transporter-class policies.
- The benchmark + reporting portfolio (chapter 07) — warehouse deployments use ManiSkill + COLOSSEUM for pre-deployment eval.

### What this module does NOT teach

- **PLC integration** (Siemens, Rockwell, Beckhoff) — integration peer.
- **Fieldbus safety** (EtherCAT, PROFINET, EtherNet/IP) — integration peer.
- **WES / WCS (Warehouse Execution / Control Systems)** — integration peer.
- **Operator training and HMI** — integration peer.
- **Labelling-pipeline operations** at scale (ground-truth generation, QA) — integration peer + data-engineering peer.
- **Vendor-specific SKU variation handling** — integration peer.
- **Factory-floor safety certification** (IEC 61508, ISO 10218, ISO/TS 15066 for collaborative robots) — integration peer + safety-engineering peer.

### The hand-off

A warehouse manipulation deployment uses this module's grasp-planner + Transporter or VLA composition, with the chapter-07 evaluation report as the pre-integration gate. The integration peer then owns the stack from "the manipulation system works in isolation" through "it runs as part of the warehouse-execution loop at the deployment's throughput."

## Peer hand-off contracts (detailed)

### CV peer (level 40)

**Inputs the CV peer provides to this module**:

- RGBD encoder backbones (PointNet++, SE(3)-equivariant backbones).
- Point-cloud fusion and denoising pipelines.
- Depth-sensor calibration recipes.
- Depth-noise models per sensor family.

**Inputs this module provides to the CV peer**:

- The grasp-planner's encoder-input requirements (resolution, format, pose conventions).
- The sim-to-real transfer evidence per sensor.
- The deployment-sensor set per manipulation project.

**Shared artefacts**:

- The encoder-portfolio document (co-authored with mod-106 ch 08 and mod-108 ch 07).
- The depth-noise model catalogue.

### Industrial-integration peer (level 30)

**Inputs from this module to the peer**:

- Pre-deployment one-page manipulation eval report (chapter 07 template).
- The policy's ROS 2 / vendor-API action interface specification.
- The policy's safety envelope (max joint velocity, max force, allowed workspace).
- The chapter-07 real-world trial count and success rate.

**Inputs from the peer to this module**:

- The deployment's throughput target (picks / hour).
- The deployment's PLC / WES interface specification.
- The deployment's labelling-pipeline output (ground-truth for post-deployment eval).
- The deployment's variation profile (SKU diversity, lighting profile, shift timing).

**Shared artefacts**:

- The warehouse deployment contract.
- The post-deployment eval dashboard.

### Surgical-robotics boundary (into mod-111)

**Inputs from this module**:

- The tactile + bimanual + compliant-contact recipes.
- The chapter-07 pre-clinical eval report.
- The dexterous and VLA fine-tune recipes (mod-108 chapters 03 and 10).

**Inputs from mod-111**:

- The safety-case framework.
- The hazard analysis and verification plan.
- The regulatory submission template.

**Shared artefacts** (lived primarily in mod-111):

- The surgical-manipulation safety case.
- The clinical validation plan.

## Common bugs the standard-maintainer addresses quarterly

- **"A new grasp planner (say, in CVPR 2027) beats AnyGrasp by 8 pp on GraspNet-1Billion."** Not enough to trigger standard replacement. The trigger threshold is 10 pp over the four-benchmark portfolio (not any single benchmark) with reproduced open-source weights.
- **"A team wants to deploy an unapproved recipe."** Design-review process: the standard is not a veto, it is the default. A deviation requires written justification (the recipe's advantage on the deployment surface's benchmark portfolio), and the standard's change log records the decision.
- **"The CV peer's new encoder breaks the chapter-02 grasp planners."** Joint re-eval; the encoder-portfolio document is updated; the grasp planners are re-benchmarked.
- **"A new VLA (say π₁) replaces π₀ for the dexterous surface in mod-108."** Mod-109's chapter 05 and this standard section 6 are updated; the one-pager is re-versioned.
- **"The LIBERO-100 benchmark gets a successor."** Monitor; add the successor to the benchmark portfolio once it is stable and has reproduced results. Do not retire LIBERO-100 until a year of dual-reporting.
- **"A surgical team wants this module's engineer to write their safety case."** No — the surgical safety case is mod-111's authority. This module's engineer contributes the manipulation-recipe depth; mod-111's engineer owns the safety case.

## Summary

- The **manipulation standard** is the staff-level deliverable of this module — a one-page (plus references) document that pins the decision rubric, portfolio, recipes, tactile, benchmark portfolio, promotion gate, peer hand-offs, and review cadence.
- The **vertical boundary to mod-111** is the surgical safety case; this module teaches the recipe depth, mod-111 teaches the safety case.
- The **vertical boundary to the warehouse / integration peer** is the factory-floor integration; this module teaches the pre-deployment manipulation system, the integration peer teaches the deployment-in-production.
- **Three peer hand-offs**: CV (encoders), industrial-integration (warehouse), surgical-into-mod-111.
- **Review cadence**: quarterly, with trigger-based review on research publications beating the portfolio by > 10 pp.
- Boundaries to the rest of the stack: **mod-106 / 107 / 108** upstream; **mod-110 / 111** downstream; **mod-112** picks up this standard's maintenance for the organisation.

This closes the manipulation program. The exercises in `exercises/` operationalise the chapters; the one-page evaluation report from chapter 07 is the artefact every manipulation project carries into the next design review.
