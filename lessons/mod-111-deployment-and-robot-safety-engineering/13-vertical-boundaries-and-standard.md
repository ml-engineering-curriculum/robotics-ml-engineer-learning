# Vertical Boundaries and the Deployment / Robot-Safety-Engineering Standard

## Motivation

Chapters 01–12 wrote the deployment + safety stack from the per-vertical rubric through the per-vertical safety-case ML slice, the horizontal packaging, and the cross-vendor benchmarking. This chapter closes the module by writing two things:

1. **The vertical boundaries** — the explicit list of what this module owns and the explicit hand-offs to the functional-safety practitioner, regulatory-affairs lead, `ai-infra-performance` peer, `ai-infra-security` peer, and the hardware peer track. Boundaries that are written down are boundaries that survive turnover; boundaries that live only in heads do not.
2. **The deployment / robot-safety-engineering standard** — the organisation-level artefact that captures the choices this module has pinned (platform, runtime, RT profile, monitor architecture, packaging template, benchmarking approach, review cadence), defended at design review, versioned, and reviewed quarterly as the fleet, policy portfolio, and regulatory surface change.

The deliverable the staff-level engineer carries out of this module is the standard. Everything in chapters 01–12 is the material that goes into it.

## Learning objectives

- Name the **five peer / handoff boundaries** this module explicitly cites — functional-safety practitioner, regulatory-affairs lead, `ai-infra-performance`, `ai-infra-security`, future `robotics-hardware-engineer` track.
- State the **three upstream boundaries** this module explicitly consumes — mod-104 (ROS 2), mod-105 (sim-to-real transfer-eval), mod-106–mod-110 (the policies and VLAs being deployed).
- State the **two downstream boundaries** this module explicitly hands off to — mod-112 (program leadership, quarterly-review cadence, hiring / mentoring, standard-maintenance) and the project capstones (project-102 VLA safe-deploy, project-103 end-to-end vertical).
- Author the **deployment / robot-safety-engineering standard** — the versioned, reviewed, organisation-level artefact that captures this module's pins and the quarterly-review cadence.
- Know when to **update the standard** — the specific triggers (new platform, new runtime, new vertical, new regulatory revision, new incident).

## The boundary citations

### Peer hand-offs (sideways)

| Peer | Scope that peer owns | This module's authoring hand-off |
|---|---|---|
| **Functional-safety practitioner** (external track, not in this monorepo) | End-to-end safety-case authoring per ISO 10218 / 13482 / 21448 / 26262 / 61508; SIL / PL / ASIL assignment; certification-campaign management; notified-body / TÜV / UL interaction | **The ML-engineering slice** of chapters 06, 07, 08, 09, 10 — function inventory, hazard analysis (ML portion), SOTIF triggering-condition analysis, dataset-coverage statement, inference latency contract, watchdog / monitor integration, operational-envelope definition, residual-risk statement. Chapter 11's packaging artefacts as the delivery format. |
| **Regulatory-affairs lead** (external track) | FDA 510(k) / De Novo / PMA / IDE submissions; EU Machinery Regulation 2023/1230 conformity-assessment management; EU AI Act high-risk registration; UNECE / national vehicle-type-approval; post-market reporting; MDR / MDCG interaction | **The ML-engineering content** for submissions (model characterisation, data provenance, PCCP, technical documentation per AI Act Article 11) in the form the RA lead can lift into the submission document. |
| **`ai-infra-performance`** (peer, level 30) | Custom TensorRT plugins; hand-tuned CUDA kernels; graph-compiler extensions; AOTInductor extensions; Triton backend authoring; full MLPerf submissions; deep fused-op authoring | **Platform + runtime + precision choice + working-depth p99.9 measurement + procurement report** (chapter 12). Calls the peer per chapter-12 trigger list. |
| **`ai-infra-security`** (peer, level 35) | Platform-scale ML security — model-extraction defence at the edge, telemetry integrity across a fleet, MLSecOps engineering, deep adversarial-ML engineering, red-team programs | **Chapter 11's NIST AI 100-2 + MITRE ATLAS subset** at the depth a robot-safety case needs; the IEC 62443 contribution (chapter 10). The peer takes the fleet-scale program. |
| **Future `robotics-hardware-engineer` track** | Actuator / SEA / torque-control bringup; enclosure mechanical / thermal; IEC 60601-1 electrical / isolation for medical devices; EMC / EMI; boot / secure-boot / fuse management; sensor bringup | **Chapter 03's platform + thermal-envelope specifications** and the deployment-runbook sections that depend on hardware behaviour. The hardware peer closes the enclosure / thermal / electrical case. |

### Upstream consumers (from)

| Module | Content consumed by this module |
|---|---|
| **Mod-104** (ROS 2, Isaac Sim + Isaac Lab, lifecycle, QoS, executors) | The ROS 2 computation-graph vocabulary; the QoS primitives; the lifecycle-and-executor framework. Chapter 04 specialises to real-time. |
| **Mod-105** (sim-to-real + domain randomisation + transfer-eval contract) | The transfer-eval contract that the per-vertical safety case cites for distribution-shift robustness. The ODD definition (chapter 08) and the dataset-coverage statement (chapter 11) are specialisations of mod-105's doc. |
| **Mod-106 – mod-110** (policies and VLAs) | The policies and VLAs this module compiles, profiles, measures, and ships. No policies are trained in this module. |

### Downstream deliverables (to)

| Target | What this module delivers |
|---|---|
| **Mod-112** (staff-scope program leadership) | The deployment / robot-safety-engineering standard (this chapter); the review cadence; the hiring-mentoring curriculum for this module's scope; the quarterly-review playbook. |
| **Project-102** (VLA fine-tune + safe deploy) | The chapter-02 inference recipe, chapter-03 platform contract, chapter-04 RT profile, chapter-05 watchdog architecture, chapter-07 or chapter-09 safety-case ML slice applied end-to-end on a single VLA deployment. |
| **Project-103** (end-to-end vertical robotics system) | The full deployment + safety stack composed across mod-106 / 107 / 108 / 109 / 110 and the full packaging (chapter 11) authored, with chapter 13's standard as the governing document. |

## The deployment and robot-safety-engineering standard

The staff-level deliverable the organisation carries out of this module is a document — typically ~20–40 pages, versioned, owned by the staff robotics-ML engineer, reviewed quarterly — that **pins** the module's choices and **binds** them across the fleet.

### The outline

```
Deployment and Robot-Safety-Engineering Standard
Version: X.Y
Owner: [Staff robotics-ML engineer]
Last reviewed: YYYY-MM-DD
Next review: YYYY-MM-DD
Applies to: [fleet / platform / vertical scope]

1. Purpose and scope
2. Verticals in scope
3. Per-vertical rubric (platform, runtime, RT profile, safety-case ML slice)
4. Pinned choices
   4.1 Compute platforms (Jetson Orin / Thor / DRIVE Orin / Thor per vertical)
   4.2 Inference runtimes (TRT / ORT / Triton / AOTI per policy class)
   4.3 Precision and quantisation policy
   4.4 ROS 2 version + DDS vendor + JetPack / BSP version
   4.5 Real-time profile (PREEMPT_RT, isolcpus, nohz_full, SCHED_FIFO assignments)
   4.6 Watchdog + E-stop + safe-state architecture per vertical
5. Safety-case templates per vertical
   5.1 Industrial + mobile (ISO 10218 / 15066 / R15.06 / R15.08)
   5.2 Humanoid in consumer (ISO 13482)
   5.3 Low-speed AV / AV (ISO 22737 / 21448 / 26262)
   5.4 Surgical (FDA RASD + IEC 62304 / 60601 / 62366)
   5.5 EU umbrella (Machinery Regulation + AI Act Annex III)
6. Packaging
   6.1 Risk register schema and configuration-management location
   6.2 FTA / HA templates
   6.3 Model-card template
   6.4 Runbook template
7. Benchmarking
   7.1 MLPerf-equivalent procurement protocol
   7.2 Robotics-specific overlay (p99.9 under PREEMPT_RT + thermal envelope)
8. Peer hand-offs
   8.1 FS practitioner interface
   8.2 RA lead interface
   8.3 ai-infra-performance interface
   8.4 ai-infra-security interface
   8.5 Hardware peer interface
9. Change control
   9.1 Model-release gates
   9.2 Platform / runtime / RT-profile change process
   9.3 Vertical / regulatory-surface change process
10. Review cadence
    10.1 Quarterly review trigger
    10.2 Event-driven review triggers (incident, new vertical, new regulation)
11. Revision history
```

### Pinning the choices

Several decisions move from "engineering judgement" to "fleet-wide default" via the standard:

- **JetPack version pin.** The deployed JetPack version across the fleet is pinned. A change requires a documented re-measurement of chapter 02's p99.9 contract and a review of the chapter-05 monitor thresholds.
- **ROS 2 distribution + DDS vendor pin.** The deployed ROS 2 distribution (Humble / Iron / Jazzy / Kilted) and the DDS vendor (Fast DDS / Cyclone DDS) are pinned. A change triggers a re-run of the real-time verification suite (chapter 04).
- **Inference-runtime pin per policy class.** For each policy class in the portfolio, the chosen runtime is pinned. A change requires a re-run of the latency contract.
- **Precision pin per policy class.** FP16 / BF16 / INT8 / FP8 per policy class. A precision change requires a quantisation-vs-FP32 action-space delta measurement and a model-card update.
- **Monitor-threshold policy.** For each chapter-05 monitor pattern (PFL / fall-detect / SSM / constraint-envelope / ODD boundary / perception-health), the threshold-setting process is pinned — "threshold = measured 99th-percentile of in-distribution signal + N × std".
- **Per-vertical safety-case template pin.** The template section structure (chapter 06 / 07 / 08 / 09 adapted) is pinned so every vertical safety case is lifted into the same shape.
- **Packaging artefact locations.** The configuration-management locations of the risk register, model cards, runbooks are pinned.

### Quarterly review — what is on the agenda

Each quarterly review re-evaluates:

- **JetPack / BSP / DDS / ROS 2 revisions.** Is the pinned version still supported? Has a new version brought a material capability? What is the migration cost?
- **Inference-runtime revisions.** TensorRT major-version upgrade, Triton version upgrade, AOTInductor capability additions. Re-run the p99.9 contract on any upgrade.
- **Standard revisions.** ISO 10218 / 13482 / 21448 / 26262 / 15066 / R15.06 / R15.08 / 62443 / 61508 / MDR / FDA guidance revisions. The RA + FS peers flag revisions; this module re-evaluates the ML-slice impact.
- **Regulatory revisions.** EU Machinery Regulation transitional milestones; EU AI Act phased applicability dates; harmonised-standards list updates in the Official Journal.
- **Field-incident log.** Every safe-state transition, every near-miss, every false-positive monitor trip — rolled up and reviewed. New triggering conditions added to chapter 08's SOTIF list; new foreseeable misuses added to chapter 07's table; new adversarial-ML findings added to chapter 11's section.
- **Model portfolio.** Policies and VLAs released, retired, or updated since the last review.
- **Platform roadmap.** New Jetson / DRIVE generations; EOL announcements.
- **Peer-team changes.** Any shift in the FS / RA / performance / security peer organisations that changes the hand-off.

### Event-driven review triggers

A quarterly cadence is the baseline. **Event-driven reviews** happen when:

- A new vertical enters the fleet (humanoid program starts, AV program starts).
- A new platform generation ships.
- A regulatory surface changes (a new revision of an applicable standard is published; a new FDA guidance is final; an EU regulatory milestone passes).
- A safety-relevant incident occurs — anywhere in the industry if the mechanism is relevant, not only on-fleet.
- A material model-portfolio change (a new VLA replaces the previous; a new policy class is added).
- A peer-team-ownership change that affects the hand-off.

The event-driven review is **documented** — it produces either a revision of the standard or an explicit "no change required" entry with rationale.

## Culture pieces that the standard carries

A few non-content items the standard also carries because they are easy to lose otherwise:

- **"ML is not SRP/CS by default"** — the chapter-06 argument style; the organisation defaults to this posture and defends it per deployment.
- **"The safe state is active posture, not power-off"** on humanoids — the chapter-05 / chapter-07 point.
- **"Human detection is never the ML stack"** — safety-rated sensor owns it (chapter 06 / 07).
- **"The ODD is bounded and explicit"** on AV — chapter 08's rule.
- **"A PCCP is a submission content item"** on surgical ML/AI-enabled devices — chapter 09's rule.
- **"Residual-risk is explicit and signed"** — chapter 11's packaging rule.
- **"Open-division MLPerf is not procurement evidence"** — chapter 12's rule.
- **"Every model artefact in the deployment is signed, versioned, in CM, and tied to the model card"** — chapter 11's packaging rule.
- **"The watchdog is a separate process on a separate isolated CPU at a strictly higher priority"** — chapter 04 / 05 rule.

These rules are short, easily-communicated, and worth writing down because they are the sort of thing an organisation drifts away from under pressure.

## What this module has delivered

Across chapters 01–13, the robotics-ML engineer has:

1. Written the **deployment and safety program** and the **per-vertical rubric** (chapter 01).
2. Shipped the **control-loop-safe inference recipe** across ONNX Runtime / TensorRT / Triton / torch.export + AOTInductor (chapter 02).
3. Pinned the **compute-platform choice** per vertical across Jetson Orin / Thor and DRIVE Orin / Thor (chapter 03).
4. Authored the **ROS 2 real-time pattern library** — PREEMPT_RT, isolated CPUs, lock-free IPC, QoS deadline / liveliness wiring (chapter 04).
5. Authored the **watchdog + emergency-stop + fail-safe architecture** with per-vertical safe-state and monitor patterns (chapter 05).
6. Authored the **per-vertical safety-case ML slice** for industrial + mobile (chapter 06), humanoid in consumer (chapter 07), low-speed AV + AV (chapter 08), surgical (chapter 09).
7. Mapped the **horizontal programmable-safety and EU umbrella** — IEC 61508 / 62443, Machinery Regulation 2023/1230, AI Act Annex III (chapter 10).
8. Packaged with **NIST AI RMF, NIST AI 100-2, MITRE ATLAS** and the risk register / FTA / HA / residual-risk / model-card / runbook artefact set (chapter 11).
9. Composed **MLPerf Inference benchmarks** with robotics-specific overlays for procurement; wrote the boundary to `ai-infra-performance` (chapter 12).
10. Closed with the **vertical-boundary citations** and the **deployment / robot-safety-engineering standard** (this chapter).

The standard is the organisation's inheritance — the ML-engineering slice the FS and RA peers depend on, consistent across the fleet, versioned and reviewed, and written down so turnover does not erase it.

## Common bugs

- **"The standard was written once and never revised."** The fleet, the regulatory surface, the platform landscape, and the policy portfolio change. A one-time standard becomes irrelevant.
- **"The standard is in someone's head."** Not a standard. Standards are documents in configuration management.
- **"The quarterly review happens once and then slips."** The cadence has to be calendared and owned. Mod-112's program leadership closes this.
- **"Peer hand-offs are informal — we just email the FS peer."** The hand-off is a document the FS peer can cite in audit; informal emails do not satisfy configuration management.
- **"The standard is 200 pages."** Too long to read, so no one does. 20–40 pages is the target — the standard is a **pin** document, not a textbook. Depth lives in the chapter artefacts (06 / 07 / 08 / 09 / 11 templates); the standard references them.

## Summary

- The **vertical boundaries** are written down — this module owns the ML-engineering slice; the FS, RA, performance, security, and hardware peers own their respective programs.
- The **deployment / robot-safety-engineering standard** captures the module's pinned choices (platform, runtime, RT profile, watchdog / E-stop architecture, packaging template, benchmarking approach) at the organisation level.
- The standard is **versioned**, **owned**, **reviewed quarterly**, and **event-driven** on regulatory / platform / incident / portfolio changes.
- Culture pieces — "ML not SRP/CS by default", "safe state is active posture on humanoids", "human detection is never ML", "ODD is bounded", "PCCP is required for AI/ML medical devices", "residual risk is explicit and signed", "MLPerf Open is not procurement evidence" — are short, written-down rules the standard carries.
- The module hands off to **mod-112** (program leadership, review cadence, hiring / mentoring), **project-102** (VLA safe-deploy capstone), **project-103** (end-to-end vertical capstone), and the **FS / RA / `ai-infra-performance` / `ai-infra-security` / hardware** peers who continue the work beyond the ML-engineering slice.

The deployment + robot-safety-engineering standard is this module's inheritance. Everything from chapter 01 is the material that goes into it. Chapter 13 closes it.
