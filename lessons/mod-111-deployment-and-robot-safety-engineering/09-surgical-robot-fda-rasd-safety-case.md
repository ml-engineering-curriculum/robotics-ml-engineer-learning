# Surgical Robot Safety Case — FDA Robotically-Assisted Surgical Devices Guidance

## Motivation

Surgical robots are a medical device. The safety case is therefore not governed by ISO / machine-safety standards alone; it is governed by the **FDA**'s medical-device regulatory framework (in the US) and parallel regulatory regimes in the EU (MDR 2017/745) and Japan (PMDA). The applicable FDA guidance document is **"Robotically-Assisted Surgical Devices"** (first draft 2017; applicable final versions update periodically — cite the current revision in any submission). It overlays on the horizontal medical-device software framework (**IEC 62304**), the medical-electrical-equipment standard (**IEC 60601-1**), and the FDA's newer framework for AI/ML-enabled devices including the **Predetermined Change Control Plan (PCCP)**.

The robotics-ML engineer is the **least** independent of the FS / RA peer here. In surgical, the regulatory-affairs lead is the dominant partner because the submission pathway (510(k) / De Novo / PMA / IDE) and the post-market obligations are the gating mechanism. The ML engineer contributes the model's technical characterisation, the training-data provenance, the clinical-performance evidence, the human-factors interaction description, and the PCCP (if the device is an AI/ML-enabled product).

This chapter is the ML-engineering slice of the FDA RASD guidance for a surgical-robot deployment, with cross-references to the EU MDR and IEC 62304 / 60601-1 scaffolding.

## Learning objectives

- Name the **FDA RASD guidance** and its scope — what counts as a "robotically-assisted surgical device".
- Name **IEC 62304** (medical device software — software lifecycle processes) and its **safety class** (A / B / C) framework, and the ML-engineer's contribution to each class's deliverables.
- Name **IEC 60601-1** (medical-electrical safety) and the role it plays in the enclosure / power / usability-engineering story.
- State the **FDA regulatory pathways** — 510(k), De Novo, PMA, IDE — at the level needed to converse with an RA peer; know the ML engineer **does not pick** the pathway.
- Author a **Predetermined Change Control Plan (PCCP)** section — what it is, what it enables, what it constrains.
- Author the **ML-model technical characterisation** section — training data, dataset provenance, performance per slice, generalisability argument — that a 510(k) / De Novo submission includes.
- Understand the **human-factors engineering** contribution — AAMI / IEC 62366 — where surgeon-in-the-loop interaction is characterised.
- State the **EU MDR 2017/745** equivalence and the **Notified Body** process, as a reference for an EU-market deployment.
- Know the **boundary to the regulatory-affairs lead**: the lead authors the submission; the ML engineer feeds the technical-characterisation sections.

## The regulatory framework

| Document | Scope | Role |
|---|---|---|
| **FDA guidance — Robotically-Assisted Surgical Devices** | FDA's recommendations for the design, testing, and submission of RASDs | Device-class guidance; cite current revision |
| **FDA guidance — Marketing Submission Recommendations for a Predetermined Change Control Plan for AI/ML-Enabled Device Software Functions** | PCCP mechanism for AI/ML-enabled devices to update models without new submission | Enables post-market model updates within pre-authorised bounds |
| **21 CFR 820 — Quality System Regulation (becoming QMSR aligned with ISO 13485)** | FDA's design-controls + quality-system regulation | Governs the development process the ML engineer's work sits inside |
| **IEC 62304** | Medical device software — software lifecycle processes (classes A / B / C by patient-harm potential) | Horizontal software-lifecycle standard; most FDA submissions cite it |
| **IEC 60601-1** (+ collateral parts) | Medical-electrical safety | Enclosure / power / isolation; owned by hardware peer; cited |
| **IEC 62366-1** | Usability engineering for medical devices | Human-factors; surgeon-in-the-loop interaction |
| **ISO 14971** | Risk management for medical devices | Horizontal risk-management framework; feeds the ML hazard analysis |
| **IEC 60601-2-77** | Particular requirements for robotically-assisted surgical equipment | Device-specific IEC 60601 collateral — cite current revision |
| **FDA PCCP guidance** | As above | Enables post-market model changes |
| **EU MDR 2017/745** | EU medical device regulation | EU-market equivalent; different submission process; CE mark via notified body |

The ML engineer learns the structure; the RA peer writes the submission.

## FDA RASD guidance — the device-specific framework

The RASD guidance addresses the specific device class of robotically-assisted surgical equipment (teleoperated or semi-autonomous). The guidance covers:

- **Device description** — what the robot does, what the clinical workflow is, what the surgeon controls directly vs what is automated.
- **Non-clinical testing** — bench, cadaver, animal testing per intended use.
- **Clinical performance evaluation** — the clinical evidence the device needs to demonstrate safety and effectiveness.
- **Human-factors engineering** — surgeon training, use-related risk analysis, simulated-use validation.
- **Labelling** — indications for use, contraindications, warnings, operator's manual contents.

A growing section of the guidance is devoted to **AI/ML-enabled RASDs** — devices that include AI/ML functions (e.g. a classifier that identifies anatomical structures, a trajectory-generator that suggests a tool path, an autonomous suturing subsystem). The ML engineer's slice is largest for these devices.

## FDA regulatory pathways

The RA peer picks the pathway. The ML engineer should understand the shape:

- **510(k) premarket notification**. Used when the device is "substantially equivalent" to a legally-marketed predicate. For many new RASDs — if a predicate exists (the da Vinci lineage, the Stryker Mako, the Medtronic Hugo) the pathway is 510(k).
- **De Novo** classification request. Used for a novel low-to-moderate-risk device without a predicate; establishes a new device type.
- **PMA (Premarket Approval)**. Used for Class III high-risk devices; the most rigorous pathway; clinical trials typically required.
- **IDE (Investigational Device Exemption)**. Permits an investigational device to be used for clinical investigation; usually a stepping stone before 510(k) / De Novo / PMA.

For AI/ML-enabled RASDs, the pathway is often 510(k) or De Novo with an accompanying **PCCP** (see below). For a genuinely novel autonomous surgical capability without a predicate, PMA with clinical trials is the realistic path.

## IEC 62304 — software safety classes

IEC 62304 classifies medical-device software by **patient-harm potential**:

| Class | Hazard | ML applicability |
|---|---|---|
| **Class A** | Non-injury or damage to health | Non-clinical features (logging, UI telemetry, login) |
| **Class B** | Non-serious injury | Features whose failure can cause limited injury |
| **Class C** | Death or serious injury | Direct-control features where failure could cause death / serious injury |

For a RASD, **the autonomous-assist / safety-critical ML functions are commonly Class C**. Class C triggers the fullest lifecycle rigour (software architecture documented at a specific level of detail, unit and integration test with a specified coverage structure, defect density tracked, change-control strictly managed).

The ML engineer contributes:

- **Software of Unknown Provenance (SOUP)** inventory — every library (PyTorch, CUDA, TensorRT, ONNX Runtime, ROS 2 packages, DDS) the device uses. Each SOUP entry carries known-anomaly list and risk control.
- **Model as SOUP or as controlled software**. A fine-tuned open-source VLM / VLA is typically SOUP (the base model is the "unknown provenance") with the fine-tune applied under controlled processes.
- **Software-architecture section** reflecting the chapter-02/03/04/05 stack.
- **Unit / integration / system test evidence** for the ML functions at class-C rigour.

## Predetermined Change Control Plan (PCCP)

The PCCP is the FDA mechanism for pre-authorising specific kinds of model updates after clearance. Without a PCCP, any change to the ML model is a change to the device and may require a new submission. With a PCCP:

- The submission describes the **types of changes** anticipated (data additions, re-training on new data, hyperparameter tuning, architecture tweaks within specified bounds).
- The submission describes the **modification protocol** — how the change is implemented, validated, and documented.
- The submission describes the **impact assessment** — how the change is shown not to raise the safety / effectiveness profile.

The PCCP is the ML engineer's main authoring contribution for an AI/ML-enabled device. Without it, each quarterly retraining requires a new 510(k); with it, the retraining happens inside the pre-authorised protocol.

A worked PCCP outline:

1. **Change descriptions** — which parts of the model are allowed to change (e.g. perception-tower weights, not the action-head architecture; training-data additions from specific registries; up to K hyperparameter tweaks in defined ranges).
2. **Modification protocol** — the training pipeline, the validation set (held-out, representative of the deployed clinical population), the pre-release test plan, the human-factors re-assessment.
3. **Impact assessment** — the quantitative acceptance criteria (per-slice sensitivity / specificity floor, worst-case action-latency ceiling, safety-monitor false-positive / false-negative stability).
4. **Post-market monitoring** — field performance tracking, adverse-event correlation, retraining-trigger criteria.
5. **Documentation protocol** — change log, audit trail, version-release narrative.

The PCCP is **negotiated with the FDA**; the RA peer leads the negotiation, the ML engineer provides the technical content.

## The ML-model technical characterisation section

The ML-engineer's authoring deliverable for a submission:

1. **Intended use** of the ML function and how it fits into the surgeon's workflow.
2. **Model-architecture description** at the right level — enough for an FDA reviewer to understand without a PhD in ML.
3. **Training-data provenance** — source, consent, labelling protocol, inter-annotator reliability, demographic / anatomical coverage.
4. **Training procedure** — hyperparameters, compute, random seeds, convergence criteria, model-selection rule.
5. **Performance evaluation** — held-out test set with sensitivity / specificity / AUC per slice (anatomy, procedure, patient demographic); CI per metric.
6. **Generalisability argument** — why the test-set performance is expected to hold in the clinical population.
7. **Known limitations** — the equivalent of chapter 08's SOTIF triggering-condition list.
8. **Human-factors interaction** — surgeon's view of the ML output, the UI, the surgeon's override pathway.
9. **Monitoring plan** — what is tracked in post-market, when a retraining is triggered.

Every claim is cited to a specific test set and a specific analysis. Vague claims fail FDA review.

## Human-factors engineering (IEC 62366-1)

Surgical devices are evaluated for **use-related risk** — the risk that a trained surgeon still makes a mistake because of the device UI, workflow, or feedback. IEC 62366-1 structures this:

- **Use specification** — the intended users, intended use environment, intended use process.
- **Use-related hazard analysis** — the use errors that could occur, their harm.
- **Risk-control measures** — UI changes, training, labelling.
- **Validation** — simulated-use testing with representative surgeons on a representative task set.

The ML engineer contributes:

- **How the ML output is presented** to the surgeon (overlay, side-panel, numerical, audible). The UI design is a human-factors artefact.
- **Confidence / uncertainty communication** — how the ML's confidence is conveyed (if the ML path uses a confidence output, what does low confidence mean to the surgeon?).
- **Override mechanics** — how the surgeon disables the ML assist; how long it takes; what the surgeon sees after override.
- **Alerts and notifications** — the pattern (visual, audible, haptic) and the surgeon-training requirement.

## The surgical safe-state and chapter-05 monitors

The safe state is **surgeon-centric**:

- Instrument-tip motion drops to a slow-cap velocity (or zero).
- No new autonomous commands are accepted.
- Alerts alert the surgeon.
- The surgeon can take direct control (teleoperation) immediately.

The chapter-05 vertical-specific monitors:

- **Constraint-envelope monitor.** Geometric no-fly zones in the patient anatomy are enforced; any commanded motion that would exceed them is clipped / rejected / flagged. The envelope is patient-specific when a pre-op CT/MRI is registered.
- **Command-filter.** Commands are filtered for velocity, jerk, and spectral content; high-frequency components (sensor noise) are low-passed.
- **Surgeon-grip-detect.** The master console detects whether the surgeon's hands are on the controls; if not, autonomous motion is immediately suspended.
- **Latency monitor.** Teleoperation feel degrades with latency; a software monitor measures round-trip latency on the control path and transitions to a safe state if it exceeds a bound.

## Clinical validation — the burden the ML engineer supports

Surgical devices are validated clinically; the ML engineer does not design the clinical trial but supports it:

- **Representative dataset.** The training / evaluation data must represent the clinical population (anatomy diversity, procedure diversity, operator diversity).
- **Shadow-mode logging.** During a pre-market clinical study, the ML path may run in shadow mode (log but do not act on) so that performance can be measured without altering clinical care.
- **Adjudication protocol.** Ground truth for the ML task is established by an adjudication panel of clinicians; the ML engineer specifies the protocol to avoid bias.
- **Site-diversity.** Multi-site clinical evidence — one hospital's practice does not generalise.

## EU MDR 2017/745 — the EU equivalent

EU medical-device regulation (MDR 2017/745; applicable in full across the EU) replaces the old Medical Device Directive. Key differences for the ML engineer:

- **Notified Body** route for Class IIa / IIb / III devices.
- **MDCG guidance** on AI/ML-enabled medical devices — evolving, cite current release.
- **Clinical evaluation** requirements are more stringent than under the previous directive.
- **UDI (Unique Device Identification)** and EUDAMED database for post-market.
- **Harmonised standards** list (ISO 14971, IEC 62366, IEC 62304, IEC 60601) much the same as FDA.

The RA peer handles the EU submission; the ML engineer's technical-characterisation content is largely portable across FDA and MDR with minor rewording.

## Common bugs

- **"We fine-tuned an open-source VLA on surgical data and submitted."** The base model is SOUP; its anomaly list is substantial; the fine-tune does not inherit its evaluation; the submission needs to characterise the full behaviour on the deployed data. Many open-source models are not acceptable SOUP for class-C software without substantial justification.
- **"PCCP is a future-work item."** For an AI/ML-enabled device, the PCCP is table-stakes; without it, every model update is a new submission. Scope the PCCP up front.
- **"The clinical trial will show the ML works."** The clinical trial validates the **integrated device**; the ML characterisation is a separate submission section. Both are required.
- **"We tested on retrospective data from one hospital."** Insufficient for generalisability. Multi-site, prospective-validation protocols are the FDA expectation for AI/ML-enabled devices.
- **"The ML outputs a continuous confidence score the surgeon sees."** If low-confidence outputs are shown without clear interpretability training, the surgeon can be misled. Human-factors validation must include low-confidence scenarios.
- **"The constraint envelope is a static geometric cage."** Many modern RASD approaches want anatomy-aware envelopes from pre-op imaging. That's great — but the registration from imaging to intra-op has error; the safety case must bound the registration error and show the envelope accommodates it.
- **"The Jetson-based teleoperator is an IEC 60601-1 compliant enclosure."** 60601-1 compliance is a certification outcome for an enclosure; no raw developer kit passes it. The hardware peer closes this.
- **"Model weights are on the device; we did security assessment."** Cybersecurity is a first-class submission section (FDA cybersecurity guidance evolves — cite the current version). Model-extraction and prompt-injection are part of the ML-engineer's slice; chapter 11 writes the taxonomy anchor.

## Summary

- Surgical robots are **medical devices**; the governing framework is FDA (US) + MDR (EU), not ISO machine-safety alone.
- The applicable FDA guidance is **Robotically-Assisted Surgical Devices**, overlaid on **IEC 62304** (software), **IEC 60601-1** (electrical), **IEC 62366-1** (usability), **ISO 14971** (risk).
- Regulatory pathways: **510(k) / De Novo / PMA / IDE**; the RA peer picks.
- **PCCP** (Predetermined Change Control Plan) is the ML engineer's main authoring contribution for an AI/ML-enabled device; it pre-authorises model updates within specified bounds.
- The ML-model technical characterisation covers architecture, data provenance, training, performance per slice, generalisability, limitations, human-factors interaction, monitoring plan — every claim cited to a test set.
- The surgical safe state is **surgeon-centric**: slow cap, no new autonomous motion, alert, surgeon override.
- Chapter 05 monitors specialise to **constraint envelope, command filter, surgeon-grip-detect, latency monitor**.
- Clinical validation is done to the integrated device; the ML engineer **supports** it (datasets, adjudication, shadow-mode logging) but does not design it.
- The regulatory-affairs peer is the **dominant partner** here; the ML engineer feeds submission content and signs technical claims.

Chapter 10 opens the EU umbrella and the horizontal programmable-safety standards — IEC 61508, IEC 62443, EU Machinery Regulation 2023/1230, EU AI Act Annex III — that sit above the per-vertical cases.
