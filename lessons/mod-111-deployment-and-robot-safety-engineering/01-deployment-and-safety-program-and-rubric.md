# The Deployment and Safety Program and the Per-Vertical Decision Rubric

## Motivation

Every module up to this point produced an artefact that worked somewhere **not the robot**. Mod-105 wrote a sim-to-real transfer contract; mod-106 trained an imitation policy on tabletop data; mod-107 trained an RL policy in Isaac Lab; mod-108 fine-tuned a VLA on OXE; mod-109 composed those into a manipulation stack; mod-110 added legged locomotion. All of those artefacts live in a laptop, a workstation GPU, or a cluster.

This module is where they move. Onto a **Jetson Orin** carrier on a mobile manipulator, onto a **Jetson Thor** sitting next to a humanoid's spine, onto a **DRIVE Thor** in a low-speed delivery pod. Running under a **ROS 2** middleware with a PREEMPT_RT kernel, publishing joint-torque commands to a controller that is one wire away from a mechanical system that can hurt someone. Behind a watchdog, an emergency-stop, and a fail-safe architecture that have to *work* every time. And defended to a functional-safety practitioner and a regulatory-affairs lead whose job is to say "this is safe enough to ship" — against ISO 10218 for industrial robots, ISO 13482 for humanoids in a home, ISO 21448 + ISO 26262 for low-speed autonomy, FDA guidance for surgical robots.

At staff altitude the robotics-ML engineer is **not** writing the end-to-end safety case. The functional-safety (FS) practitioner and the regulatory-affairs (RA) lead do that; it is a career-depth specialty with its own certification pathway. The staff-level deliverable this module ships is **the ML-engineering slice** of the case — the evidence an FS / RA lead can ingest — plus the deployment stack (runtime, platform, real-time pattern library, watchdog + E-stop architecture) that *produces* that evidence.

This chapter writes the program, the per-vertical decision rubric, and the module's boundaries to the FS, RA, and performance peers it hands off to.

## Learning objectives

- Name the **six module deliverables** and how they flow into mod-112, project-102, project-103, and the peer tracks (FS, RA, `ai-infra-performance`, `ai-infra-security`).
- Name the **six vertical classes** the rubric defends against — **industrial fixed**, **industrial collaborative (cobot)**, **industrial / warehouse mobile**, **humanoid in consumer space**, **low-speed AV / AV**, **surgical** — and the applicable primary standards per vertical.
- State the **four scope boundaries** this module explicitly does not own — end-to-end FS case authoring, regulatory-submission authoring, deep CUDA-kernel / TensorRT-plugin authoring, platform-scale ML-security engineering.
- Author a **per-vertical decision rubric** mapping (vertical, platform class, operating envelope, policy class) to applicable standards + inference runtime + compute platform + ROS 2 RT profile + watchdog / E-stop pattern.
- Cite the **two peer organisations** the ML slice flows into — functional-safety-practitioner leadership (ISO 10218 / IEC 61508 safety-case authoring) and regulatory-affairs leadership (FDA 510(k) / PMA, EU Machinery conformity assessment).

## The deployment and safety stack, at engineer depth

```
  Layer 7 — Safety case + regulatory submission : ISO 10218 / 13482 / 21448 / 26262
                                                  FDA 510(k) / EU Machinery CA
                                                  (FS + RA LEADS OWN — THIS MODULE AUTHORS THE ML SLICE)
  Layer 6 — Safety-case packaging                : risk register, FTA, HA,
                                                  residual-risk, model card, runbook
                                                  (NIST AI RMF + ATLAS + AI 100-2)
  Layer 5 — Watchdog + E-stop + fail-safe arch   : hardware E-stop, SRP/CS,
                                                  heartbeat, deadline watchdog,
                                                  safe-state transitions
  Layer 4 — Real-time middleware                 : ROS 2 + PREEMPT_RT, QoS,
                                                  executors, isolated CPUs,
                                                  lock-free intraprocess
  Layer 3 — Inference runtime                    : ONNX Runtime, TensorRT,
                                                  Triton Inference Server,
                                                  torch.export + AOTInductor
  Layer 2 — Compute platform                     : Jetson Orin / Thor, DRIVE Thor / Orin,
                                                  DLA, PVA, EDAC memory, carrier boards
  Layer 1 — Controller + safety I/O              : joint controller, FSoE, PROFIsafe,
                                                  category-rated inputs (E-stop,
                                                  light curtains, laser scanners)
  Layer 0 — Hardware                             : actuators, sensors, mechanical
                                                  (hardware peer owns this)
```

This module lives in layers 2–6. Layer 0 is hardware-peer authority (introduced in mod-110); layer 1 is a shared surface with the controls / robotics-hardware tradition; layer 7 is the FS / RA peer authority.

### Why staff-altitude deployment is **composition + defence**, not a greenfield stack

A new engineer reading this module might expect to find "the production robotics-ML deployment framework". There isn't one. What exists is a composition — ONNX Runtime or TensorRT on top of Jetson, inside a ROS 2 node graph with PREEMPT_RT, behind a hardware E-stop and a software watchdog, cited against the per-vertical standard. The staff-level posture is:

1. The **inference runtime** is picked per policy architecture — a diffusion-policy head compiles well through `torch.export + AOTInductor`; a transformer-heavy VLA has a TensorRT path; a multi-model system behind a request queue is Triton territory.
2. The **compute platform** is picked per vertical — Jetson Orin for most industrial / mobile / humanoid work, Jetson Thor for high-DOF humanoid / VLA-heavy stacks, DRIVE Thor for AV and low-speed-AV targets with their own safety-island architecture.
3. The **real-time pattern library** is picked per deadline — a 50 Hz locomotion policy has very different needs than a 10 Hz VLA token-generation loop, which has very different needs than a 1 kHz joint controller.
4. The **watchdog + E-stop + fail-safe architecture** is picked per vertical — a collaborative-arm (ISO/TS 15066) cobot's power-and-force-limiting monitor is a different artefact than a humanoid's fall-detect fast path, which is a different artefact than a surgical robot's constraint envelope.
5. The **safety case** is picked per vertical — ISO 10218 + ISO/TS 15066 for an industrial cell, ISO 13482 for a humanoid at a trade show, ISO 21448 for a sidewalk delivery pod, FDA RASD guidance for a surgical teleoperator.

The staff robotics-ML engineer picks one from each layer per deployment, composes them, and defends the choice to the FS + RA audience. The module is organised around that composition.

## The six module deliverables

| # | Deliverable | Shipped by chapter | Consumed by |
|---|-------------|-------------------|-------------|
| 1 | **Deployment and safety program + per-vertical decision rubric** | Ch 01 | Every robot deployment; mod-112 program leadership; project-102 and project-103 capstones |
| 2 | **Control-loop-safe inference recipe** (ONNX / TensorRT / Triton / torch.export + AOTI on Jetson / DRIVE) | Ch 02, 03 | Every mod-106 / 107 / 108 / 109 / 110 policy that ships; project-102 VLA deploy |
| 3 | **ROS 2 real-time pattern library** (PREEMPT_RT + QoS + executors + isolated CPUs + lock-free IPC) and **watchdog + E-stop + fail-safe architecture** | Ch 04, 05 | Every production ROS 2 deployment; the layer-5 artefact every FS lead will ask for |
| 4 | **Per-vertical safety-case ML slice** — industrial / mobile (ISO 10218, ISO/TS 15066, ANSI/RIA R15.06, R15.08), humanoid-in-consumer (ISO 13482), low-speed AV + AV (ISO 22737, ISO 21448, ISO 26262), surgical (FDA RASD) | Ch 06, 07, 08, 09 | FS practitioner (ingests the ML slice); RA lead (ingests for submission); project-102 / 103 capstones |
| 5 | **Programmable safety + EU umbrella + safety-case packaging** (IEC 61508, IEC 62443, EU Machinery 2023/1230, EU AI Act Annex III; NIST AI RMF, AI 100-2, ATLAS) | Ch 10, 11 | FS practitioner, RA lead, `ai-infra-security` peer |
| 6 | **MLPerf Inference benchmark plug-in + performance-boundary hand-off** | Ch 12 | Procurement / vendor-selection decisions; `ai-infra-performance` peer |

The staff-level deliverable the module culminates in is **the deployment and robot-safety-engineering standard**, authored in chapter 13 alongside the vertical-boundary citations, defended at design review, versioned, and reviewed quarterly as the hardware fleet, the policy portfolio, and the regulatory surface change.

## The per-vertical decision rubric

### Step 1 — What is the deployment vertical?

A **vertical** is the (operating environment, interaction model, legal jurisdiction, applicable primary standards) tuple that determines the safety-case shape and the compute / RT choices downstream. The six classes the rubric defends:

| Vertical | Operating environment | Interaction model | Primary standards | Example platforms |
|---|---|---|---|---|
| **Industrial fixed** | Caged work-cell inside a factory | No human co-habitation with the active robot; interlocks keep humans out | ISO 10218-1/-2; ANSI/RIA R15.06; IEC 61508 | FANUC / ABB / KUKA / Yaskawa industrial arms in automotive, electronics, metal |
| **Industrial collaborative (cobot)** | Shared work-cell, no cage | Humans adjacent to the active robot; SSM / PFL / HG operating modes | ISO 10218-1/-2 + **ISO/TS 15066** (collaborative); ANSI/RIA R15.06 | Universal Robots, Rethink Sawyer (legacy), Doosan, Techman, ABB YuMi |
| **Industrial / warehouse mobile** | Warehouse, factory floor, outdoor-light-duty logistics | Humans share the floor; the robot moves | ISO 10218 (for arm on AMR); **ANSI R15.08** or **ISO 3691-4** (mobile); IEC 61508 | AMRs (Autonomous Mobile Robots) with manipulators — mobile manipulators from Fetch / Boston Dynamics Spot Arm / Agility Digit in warehousing |
| **Humanoid in consumer / personal-care** | Home, retail, hospitality, trade-show | Co-habitation with untrained bystanders; foreseeable misuse by children, elderly | **ISO 13482** (personal-care robots); EU Machinery 2023/1230; EU AI Act Annex III | Humanoid in consumer / retail / hospitality (early 2026 deployments); physical-assistant and mobile-servant classes |
| **Low-speed AV / AV** | Public road or sidewalk; defined ODD | Mixed traffic, pedestrians, cyclists | **ISO 22737** (LSAD, low-speed automated driving); **ISO 21448** (SOTIF — functional safety for intended-functionality gaps); **ISO 26262** (classical FS); UL 4600 | Delivery pods (Nuro-class), sidewalk robots, low-speed shuttles, driverless yard vehicles |
| **Surgical / medical** | OR / endoscopy suite / outpatient procedure room | Surgeon-in-the-loop (teleoperated) or supervised-autonomous | FDA **Robotically-Assisted Surgical Devices** guidance; IEC 60601-1; IEC 62304; FDA PCCP (Predetermined Change Control Plan) for AI/ML-enabled devices | Intuitive da Vinci (predicate), Stryker Mako (orthopaedic), Medtronic Hugo, emerging ML-assisted RASD |

Each vertical is served by its own chapter:

- Chapter 06 — **industrial + industrial collaborative + industrial mobile** (ISO 10218, ISO/TS 15066, ANSI R15.06, ANSI R15.08).
- Chapter 07 — **humanoid in consumer** (ISO 13482).
- Chapter 08 — **low-speed AV + AV** (ISO 22737, ISO 21448, ISO 26262).
- Chapter 09 — **surgical / medical** (FDA RASD guidance).
- Chapter 10 — the **EU umbrella** (Machinery Regulation 2023/1230, AI Act Annex III) and the **horizontal programmable-safety standards** (IEC 61508, IEC 62443) that sit under every vertical.

### Step 2 — Which compute platform and inference runtime?

The compute platform follows the vertical; the inference runtime follows the policy architecture.

| Vertical | Default platform | Default inference runtime | Why |
|---|---|---|---|
| Industrial fixed | Server-class GPU (datacenter cell) or Jetson Orin NX / AGX on the controller | Triton Inference Server (if multi-model) or TensorRT (single-policy) | Cell power is not constrained; the controller cabinet has line power |
| Industrial collaborative | Jetson Orin AGX on the cobot controller | TensorRT (low-latency) or ONNX Runtime (portability) | Thermal and space budget is tight; power-and-force-limiting monitor is latency-critical |
| Industrial / warehouse mobile | Jetson Orin AGX / Thor on the AMR | TensorRT; Triton if a nav + manip + VLA stack shares the box | Battery power; the AMR runs perception + nav + manip concurrently |
| Humanoid in consumer | Jetson Thor (full humanoid) or Jetson Orin AGX (smaller platforms) | TensorRT (control loop) + Triton (VLA / planner layer) | The VLA / planner tier and the whole-body control tier have different deadlines; two runtimes side-by-side |
| Low-speed AV / AV | DRIVE Thor or DRIVE Orin (ASIL-rated) | DriveWorks + TensorRT; the ML stack sits behind the DRIVE safety island | Automotive functional-safety rating (ASIL-D) is on the DRIVE platform, not Jetson |
| Surgical | Validated workstation GPU in the surgical cart | TensorRT (single-model) or Triton (multi-model clinical stack) | The workstation is already a 60601-1-rated medical device; the GPU is part of that enclosure |

Chapter 02 writes the runtime decision in depth; chapter 03 writes the platform landscape.

### Step 3 — Which ROS 2 real-time profile?

The real-time profile follows the deadline. ROS 2 is the middleware across every vertical except pure AV (where DRIVE's AUTOSAR / DriveWorks stack dominates and ROS 2 is a research adjunct).

| Loop | Frequency | ROS 2 pattern | Why |
|---|---|---|---|
| Joint controller (if ROS 2 is in the loop) | 500 Hz – 1 kHz | PREEMPT_RT + SCHED_FIFO + `mlockall` + isolated CPUs + intraprocess + loaned messages | Jitter budget is sub-millisecond |
| Whole-body policy / locomotion policy | 50 – 500 Hz | PREEMPT_RT + SCHED_FIFO + realtime QoS (`BEST_EFFORT` sensor, `RELIABLE` command) | Jitter budget ~1 ms |
| Manipulation policy | 10 – 50 Hz | Standard ROS 2 executor + realtime QoS | Jitter budget ~10 ms |
| VLA / planner token-generation | 1 – 10 Hz | Standard ROS 2 executor; Triton-backed inference server | Latency budget is large relative to RT; jitter mostly doesn't matter |
| Safety-monitor heartbeat | 10 – 100 Hz | PREEMPT_RT + dedicated isolated CPU; **never** the same executor as the policy | Must survive a policy-side hang |

Chapter 04 writes the real-time profile library.

### Step 4 — Which watchdog + E-stop + fail-safe architecture?

The watchdog and E-stop architecture follows the vertical's hazard model. Every vertical has:

- A **hardware E-stop** wired to the controller's safety input — category-rated per ISO 13849 (Cat 0 = immediate removal of power; Cat 1 = controlled stop then removal of power).
- A **software watchdog** that detects a policy / planner / middleware hang and triggers a **safe-state transition** (stop, brake, hold, retract).
- A **safety-rated monitor** function — power-and-force-limiting for ISO/TS 15066, speed-and-separation monitoring for a collaborative arm, fall-detect for a humanoid, constraint-envelope monitor for a surgical teleoperator.

Chapter 05 writes the watchdog + E-stop + fail-safe architecture library, with the hazard-model-specific monitor patterns for each vertical.

### Step 5 — What safety case must be authored?

| Vertical | ML-engineering slice to author | FS / RA audience |
|---|---|---|
| Industrial fixed | PFH / PFD for ML-driven motion-planning functions if they are claimed safety-related; usually ML is not SRP/CS at all in a caged cell | Plant FS engineer; integrator |
| Industrial collaborative | ISO/TS 15066 PFL monitor evidence; ML path argued as non-safety or as a QM function under IEC 61508 | FS practitioner; integrator |
| Industrial / warehouse mobile | ANSI R15.08 or ISO 3691-4 slice; ML nav / obstacle-avoidance evidence (dataset provenance, OOD coverage, fall-back behaviour) | FS practitioner; fleet operator |
| Humanoid in consumer | ISO 13482 hazard-analysis; foreseeable-misuse table; PL-d SRP/CS evidence for the fall-detect / soft-skin / torque-limit paths | FS practitioner; CE / EU Machinery notified body; EU AI Act conformity assessor |
| Low-speed AV / AV | ODD definition, SOTIF (ISO 21448) triggering-condition analysis, perception-performance evidence, ISO 26262 item definition | FS practitioner; UL 4600 assessor if claimed; type-approval / exemption authority |
| Surgical | ML-enabled function characterisation, PCCP if the model is to be updated post-market, IEC 62304 software-of-unknown-provenance (SOUP) classification | RA lead; FDA; IDE / 510(k) / De Novo / PMA pathway |

Chapters 06–11 write the per-vertical ML slice; chapter 11 writes the horizontal packaging (NIST AI RMF structure, FTA, HA, residual-risk, model card, runbook) shared across verticals.

## Where the module meets the rest of the stack

```
   +-----------------+   +-----------------+   +-----------------+
   | Mod-104         |   | Mod-105         |   | Mod-106-110     |
   | ROS 2, QoS,     |   | Sim-to-real +   |   | Policies / VLAs |
   | executors,      |   | DR + transfer   |   | that this module|
   | lifecycle       |   | eval contract   |   | deploys         |
   +--------+--------+   +--------+--------+   +--------+--------+
            |                     |                     |
            v                     v                     v
   +------------------------------------------------------------+
   | Mod-111 — Deployment & robot-safety engineering (THIS)     |
   |                                                            |
   | - deployment + safety program + rubric (ch 01)             |
   | - inference runtimes + Jetson / DRIVE (ch 02, 03)          |
   | - ROS 2 RT patterns (ch 04)                                |
   | - watchdog + E-stop + fail-safe arch (ch 05)               |
   | - industrial + mobile safety case (ch 06)                  |
   | - humanoid-in-consumer safety case (ch 07)                 |
   | - low-speed AV + AV safety case (ch 08)                    |
   | - surgical / FDA RASD safety case (ch 09)                  |
   | - IEC 61508 / 62443 + EU umbrella (ch 10)                  |
   | - packaging — NIST AI RMF + ATLAS + AI 100-2 (ch 11)       |
   | - MLPerf Inference + perf boundary (ch 12)                 |
   | - vertical boundaries + standard (ch 13)                   |
   +---------+---------------------------------+----------------+
             |                                 |
             v                                 v
   +-----------------+   +-----------------+   +------------------+
   | FS practitioner |   | RA lead         |   | ai-infra-perf    |
   | (external;      |   | (external;      |   | peer (level 30); |
   | owns ISO 10218/ |   | owns FDA 510(k)/|   | owns deep CUDA / |
   | 13482/21448/    |   | EU Machinery CA)|   | TRT plugin work  |
   | 61508 case)     |   |                 |   |                  |
   +-----------------+   +-----------------+   +------------------+
```

- **Upstream to mod-104.** ROS 2 nodes, QoS, executors, lifecycle. This module profiles the real-time behaviour and adds the PREEMPT_RT / isolated-CPU / loaned-message pattern library; it does not re-teach the ROS 2 computation graph.
- **Upstream to mod-105.** The DR axes and transfer-eval contract. The safety case's distribution-shift robustness evidence is the mod-105 contract specialised to the deployment fleet.
- **Upstream to mod-106 / 107 / 108 / 109 / 110.** The policies and VLAs this module compiles, profiles, and ships.
- **Downstream to FS practitioner.** Owns the ISO 10218 / 13482 / 21448 / 26262 / 61508 end-to-end case. Chapters 06–10 write the ML-engineering slice that lead ingests.
- **Downstream to RA lead.** Owns the FDA 510(k) / PMA submission and the EU Machinery conformity assessment. Chapters 09–10 write the slice.
- **Sideways to `ai-infra-performance` peer (level 30).** Owns deep CUDA-kernel / TensorRT-plugin / fused-op / graph-compiler authoring. Chapter 12 writes the hand-off; this module covers working depth, not program depth.
- **Sideways to `ai-infra-security` peer (level 35).** Owns deep ML-security engineering at platform scale. Chapter 11 writes the hand-off; this module covers the adversarial-ML taxonomy (NIST AI 100-2, MITRE ATLAS) at the depth a robot-safety case needs, not a platform-security program.
- **Downstream to mod-112.** Program leadership — quarterly-review cadence, hiring the ML slice of a safety org, standard-maintenance.

## What this module explicitly does not own

1. **End-to-end functional-safety-case authoring.** ISO 10218-1 safety-case preparation across hardware + mechanical + electrical + software + ML, SIL-rating assignment under IEC 61508, PFHd calculation, and the certification campaign with a notified body / TÜV / UL belong to a dedicated **functional-safety practitioner** (external track). This module teaches the robotics-ML engineer to **author the ML-engineering slice** of that case so it drops in cleanly.
2. **Regulatory-submission authoring.** FDA 510(k) / De Novo / PMA pre-submission and submission documents, EU Machinery Regulation 2023/1230 conformity-assessment packages, and UNECE / national-level AV type-approval submissions belong to a dedicated **regulatory-affairs lead** (external track). This module teaches the engineer to **feed** the ML evidence the RA lead needs.
3. **Deep CUDA-kernel / TensorRT-plugin / fused-op authoring.** Writing a custom TensorRT plugin, hand-tuning a CUDA kernel, authoring a Triton-server Python backend with custom CUDA dispatch, or extending a graph compiler is `ai-infra-performance` peer authority (level 30). Chapter 12 writes the hand-off. This module uses TensorRT and Triton; it does not extend them.
4. **Platform-scale ML security.** Edge-model extraction defence at a fleet level, telemetry integrity for a fleet of robots, MLSecOps for a robot platform, and deep adversarial-ML engineering (iterative black-box attacks, trojaning campaigns) are `ai-infra-security` peer authority (level 35). This module uses the NIST AI 100-2 + MITRE ATLAS taxonomies to structure the safety case; it does not build the platform-security program.

## Common bugs the engineer debugs quarterly

- **"Our TensorRT engine is 2× faster on paper but the ROS 2 node latency is worse."** Almost always a memory-transfer bug — the policy is accepting a CUDA tensor, but the subscription is receiving a `sensor_msgs/Image` that is being memcpy'd through host RAM twice. Chapter 02 writes the zero-copy path (loaned messages + `cuda-shared-memory` in Triton, or `torch.from_numpy` + explicit `.pin_memory()` pattern for torch.export).
- **"The watchdog fires randomly under load."** Almost always a priority-inversion bug — the watchdog is running SCHED_OTHER and the policy is running SCHED_FIFO. Chapter 04 writes the dedicated-isolated-CPU and SCHED_FIFO assignment for the watchdog itself.
- **"Our PREEMPT_RT kernel panics on JetPack 6.x."** JetPack ships a specific kernel; PREEMPT_RT is enabled only on specific JetPack versions and only for specific Orin modules. Chapter 03 writes the supported-matrix check that must precede any PREEMPT_RT work on Jetson.
- **"We asked for the FS case and the FS practitioner said 'the ML slice is not safety-related'."** Usually correct in a caged cell. The claim is that the ML path is not SRP/CS (safety-related part of control system) because a separate hardware safety loop (light curtains, laser scanners, safety PLC) is independent and category-rated. Chapter 06 writes the "ML is not SRP/CS" argument.
- **"We asked for the humanoid-in-consumer FS case and the practitioner said 'this needs ISO 13482 and you have not scoped it'."** The humanoid-in-consumer vertical does not have a mature predicate base of cases to copy from; ISO 13482 is the applicable standard and it genuinely requires a hazard analysis authored from first principles. Chapter 07 writes the slice.
- **"Our model card says the model is robust, and the adversarial-ML-savvy auditor says 'robust against what, exactly?'."** Model cards without an explicit adversary model fail at audit. Chapter 11 writes the NIST AI 100-2 + MITRE ATLAS taxonomy anchor every model card in this scope uses.
- **"The MLPerf Inference score is great but the Jetson runs hotter than the thermal budget allows."** MLPerf Inference does not include the thermal envelope. The procurement decision has to compose the MLPerf number with a thermal / power budget. Chapter 12 writes the composition.
- **"The customer asked for 'ASIL-D' and we are running on a Jetson."** Jetson is not ASIL-D. DRIVE Thor / DRIVE Orin is. If the customer's vertical genuinely requires ASIL-D (AV, low-speed AV with claimed FS), the platform is not Jetson; chapter 03 writes the platform matrix that prevents this bug at proposal time.

## Summary

- **Deployment and safety at staff altitude is composition + defence**, not greenfield. The engineer picks an inference runtime, a compute platform, a ROS 2 RT profile, a watchdog + E-stop architecture, and a per-vertical safety-case ML slice; composes them; and defends the choice to the FS + RA audience.
- The module ships **six deliverables**: the deployment + safety program, the inference recipe, the ROS 2 RT + watchdog / E-stop library, the per-vertical safety-case ML slice, the horizontal programmable-safety + EU umbrella + packaging artefacts, and the MLPerf Inference plug-in + performance-boundary hand-off.
- The **six verticals** this module serves: industrial fixed, industrial collaborative, industrial / warehouse mobile, humanoid in consumer, low-speed AV + AV, surgical.
- **Four scope boundaries**: end-to-end FS-case authoring (FS peer), regulatory-submission authoring (RA peer), deep CUDA / TRT-plugin authoring (`ai-infra-performance` peer), platform-scale ML security (`ai-infra-security` peer).

Chapter 02 opens the control-loop-safe inference recipe — ONNX Runtime, TensorRT, Triton, torch.export + AOTInductor — and the latency + determinism budget this module defends per policy / VLA target.
