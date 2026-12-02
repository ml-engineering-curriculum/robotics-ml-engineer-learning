# Programmable Safety and the EU Umbrella — IEC 61508, IEC 62443, EU Machinery Regulation 2023/1230, EU AI Act Annex III

## Motivation

Chapters 06–09 walk the per-vertical safety cases. Underneath each sit **horizontal** frameworks — safety and security standards that are not specific to robots but apply across verticals when programmable electronics are involved, and in the EU, two regulations — **Machinery Regulation 2023/1230** and the **AI Act** — that create the regulatory umbrella every EU-market robot sits inside. This chapter writes the ML-engineering slice of those horizontal and umbrella documents.

- **IEC 61508** is the parent functional-safety standard for programmable electronics. ISO 10218, ISO 13482, ISO 26262, IEC 61511 (process industry), IEC 62061 (machine safety for E/E/PE systems) are all sector-specific derivatives.
- **IEC 62443** is the industrial-automation cybersecurity standard — relevant because the modern robot is a networked node whose compromise is a safety event.
- **EU Machinery Regulation 2023/1230** (replacing Directive 2006/42/EC; full applicability from **20 January 2027**) is the EU-market machinery-safety regulation, explicitly extended to AI-equipped machines.
- **EU AI Act** (Regulation (EU) 2024/1689) classifies AI systems by risk tier; its **Annex III** list makes AI used as safety components of machinery, products, vehicles, and medical devices **high-risk**, triggering a substantial conformity-assessment regime.

The robotics-ML engineer is not writing conformity-assessment documents from scratch — the RA peer and the notified body do that. The engineer **writes the ML-engineering slice** that is carried through those documents.

## Learning objectives

- State **IEC 61508**'s **SIL** (Safety Integrity Level) scale and the structural implications of each level.
- Know that IEC 61508 is a **parent** standard; most robotics safety cases cite a sector-specific child (ISO 10218, ISO 13482, ISO 26262) that translates it.
- State **IEC 62443**'s part structure and the **Security Level (SL)** scale; map it onto a robot network (robot controller, Jetson / DRIVE, fleet backend).
- Author the **cybersecurity contribution** to a robot safety case — asset inventory, threat model, security-level claim, patch-management plan.
- State the **EU Machinery Regulation 2023/1230**'s scope, its treatment of AI-equipped machines, and the **conformity-assessment paths** (Annex IX / X / XI).
- State the **EU AI Act Annex III** and the **safety-component** obligation — what it adds on top of Machinery Regulation / MDR / UNECE vehicle-type-approval.
- Describe the **harmonised-standards** route for presumption of conformity under both the Machinery Regulation and the AI Act.
- Know **where this module stops and the FS / RA / security peers take over**.

## IEC 61508 — the parent functional-safety standard

**IEC 61508** is a seven-part standard covering the functional safety of **electrical / electronic / programmable electronic (E/E/PE) safety-related systems**. The core concept:

- Identify **safety functions** required to reduce risk to a tolerable level.
- Assign each safety function a **Safety Integrity Level (SIL)** — SIL 1 (lowest) through SIL 4 (highest).
- Verify that the architecture, development process, and verification activities support the required SIL.

SIL maps to **average frequency of dangerous failures per hour (PFH)** or **probability of dangerous failure on demand (PFD)**, depending on whether the function is continuous-mode or demand-mode:

- SIL 1: PFH 10⁻⁶ to 10⁻⁵ / hour
- SIL 2: PFH 10⁻⁷ to 10⁻⁶
- SIL 3: PFH 10⁻⁸ to 10⁻⁷
- SIL 4: PFH 10⁻⁹ to 10⁻⁸

The levels translate into structural requirements: SIL 2 typically requires single-channel with diagnostic coverage; SIL 3 typically requires dual-channel (redundancy with comparison); SIL 4 requires multiple diverse channels and is rare outside catastrophic-failure industries.

### IEC 61508's children

The robotics-ML engineer rarely cites IEC 61508 directly; the sector-specific derivatives are what the FS peer works from:

| Parent (61508) child | Sector |
|---|---|
| **ISO 13849-1** (machinery safety-related control systems, PL-based) | Machinery (ISO 10218, ISO 13482 cite) |
| **IEC 62061** (machinery E/E/PE safety-related control, SIL-based) | Machinery — the sibling to 13849; integrators pick one |
| **ISO 26262** | Road vehicles (chapter 08) |
| **IEC 61511** | Process industry |
| **IEC 62304** | Medical-device software (chapter 09) |
| **IEC 61513** | Nuclear |

The ML engineer **should recognise** that any SIL / PL rating in a safety case is ultimately grounded in 61508's probability-of-failure framework and the architectural requirements that follow. The engineer does not **author** the rating — the FS peer does.

### Why ML is hard to SIL-rate

IEC 61508 was written assuming **systematic failures can be process-controlled out of the software**. Neural networks violate that assumption: a trained ML model's dangerous-failure rate is a property of the training data, the model class, and the deployed input distribution — not a property of the development process. The IEC community has been working on this gap (IEC TR 5469 "Functional safety and AI systems" is one artefact — cite the current revision). For the time being, the dominant pattern in a robotics safety case is:

- Argue the ML path is **not** the SIL-rated safety function (chapter 06's "ML not SRP/CS" argument).
- Place an **independent SIL-rated non-ML safety function** (safety-rated sensor, hardware monitor, redundant classical controller) in series with the ML path.
- Use the ML path as a **QM / non-safety** function that improves performance without carrying the safety claim.

## IEC 62443 — industrial-automation cybersecurity

Modern robots are networked. A compromised fleet backend that pushes a hostile model update, a compromised teleoperator network that injects adversarial commands, a compromised sensor feed that corrupts the input to the policy — all are cyber-physical attack surfaces. **IEC 62443** is the industrial-automation and control-system (IACS) cybersecurity standard that frames this.

Its parts:

- **62443-1-x** — concepts, terminology.
- **62443-2-x** — policies and procedures (asset-owner / service-provider programs).
- **62443-3-x** — system-level cybersecurity requirements and risk-assessment.
- **62443-4-x** — component-level requirements for product suppliers (secure development lifecycle, technical requirements).

**Security Level (SL)** 1–4:

- SL 1 — protection against casual / coincidental violation.
- SL 2 — protection against intentional violation using simple means with low resources.
- SL 3 — protection against sophisticated means with moderate resources.
- SL 4 — protection against sophisticated means with extended resources.

The robotics-ML engineer's cybersecurity contribution:

1. **Asset inventory** — every piece of software / firmware / model on the robot and backend. Includes the TensorRT engine, the ROS 2 node graph, the DDS implementation, the Jetson BSP, the fleet-management backend, the OTA system, the model registry.
2. **Threat model** — what the adversary can see (network, physical, remote), what they can modify, and the ML-specific threats (model theft, prompt injection in a VLA, adversarial patches against perception, data poisoning in the training pipeline, backdooring).
3. **Security-level claim** per segment (controller vs on-robot compute vs backend vs OTA). Typically SL 2 or SL 3; SL 4 is rare.
4. **Secure-development lifecycle evidence** — 62443-4-1 maturity.
5. **Patch-management plan** — how OS / BSP / library patches are rolled out; the composition with the safety-case change-control process (patching cannot silently invalidate the safety case).

The **ML-specific cybersecurity threats** map to NIST AI 100-2 + MITRE ATLAS categories; chapter 11 writes the taxonomy anchor. The ML engineer identifies which categories apply at the deployed surface and how each is mitigated or accepted.

## EU Machinery Regulation 2023/1230

The **EU Machinery Regulation (EU) 2023/1230** replaces Directive 2006/42/EC. Key points for the robotics-ML engineer:

- **Scope.** Machinery (industrial and non-industrial), interchangeable equipment, safety components, lifting accessories, chains / ropes / webbing, partly-completed machinery. A collaborative robot, a mobile robot, a humanoid, and a surgical robot (via overlay with MDR) are all machinery under the regulation.
- **Timeline.** The regulation was adopted in 2023; full applicability from **20 January 2027**. During the transition, Directive 2006/42/EC remains applicable. Products placed on the market before the new regulation's applicability date continue under the old regime.
- **AI coverage.** The regulation **explicitly addresses machinery with self-evolving behaviour and machinery incorporating AI components**. The Essential Health and Safety Requirements (Annex III of the regulation, confusingly numbered differently from the AI Act's Annex III) include requirements for AI-enabled safety functions.
- **Safety components.** Products that ensure safety functions of machinery are "safety components"; the regulation lists specific ones in **Annex I Part A** that require third-party conformity assessment.
- **Conformity-assessment paths.** Via internal control (self-assessment) for lower-risk machinery; via a **notified body** examination (EU type-examination + quality assurance) for higher-risk and for products listed in Annex I Part A.
- **Harmonised standards.** Products designed to harmonised standards (ISO 10218, ISO 13482, etc. when they are harmonised to the regulation) carry a **presumption of conformity** to the covered Essential Health and Safety Requirements.

The ML-engineering slice contribution to the EU machinery conformity assessment is largely the same content authored for chapters 06–07 (industrial, cobot, humanoid, mobile), re-packaged into the regulation's structure. The RA peer owns the packaging and the notified-body interaction.

## EU AI Act — Regulation (EU) 2024/1689

The **EU AI Act** (Regulation (EU) 2024/1689) was adopted in 2024 with phased applicability through 2026–2027. It classifies AI systems by risk:

- **Prohibited** (manipulative or social-scoring systems; narrow list).
- **High-risk** (Annex III) — safety components of products in regulated sectors + eight use-case categories (biometric ID, critical infrastructure, education, employment, essential services, law-enforcement, migration/border, administration of justice).
- **Limited risk** (transparency obligations, e.g. deepfakes, chatbots).
- **Minimal risk** (no specific obligations).

For robotics, **the high-risk designation attaches via Annex III point 1 and point 2**:

- An AI system intended to be used as a **safety component** of a product covered by EU harmonisation legislation listed in **Annex I** of the AI Act (which includes the Machinery Regulation, the Medical Devices Regulation, the Toys Directive, automotive type-approval regulation, etc.) is high-risk.
- Thus: an ML-based fall-detect on a consumer humanoid is high-risk; an ML-driven collision-avoidance on a cobot is high-risk; an ML-driven perception on an AV is high-risk; an ML-driven anatomical-identifier on a surgical robot is high-risk.

**High-risk AI obligations** include:

- **Risk-management system** throughout the AI system's lifecycle.
- **Data and data-governance** — representative training data, bias testing, data provenance.
- **Technical documentation** — the AI system's characterisation (data, architecture, training, evaluation, limitations).
- **Record-keeping** — automatic logging.
- **Transparency and provision of information to users** — instructions for use.
- **Human oversight** — the design must enable effective oversight.
- **Accuracy, robustness, and cybersecurity** — evidence of each with testing against adversarial scenarios.
- **Conformity assessment** — either internal or third-party depending on the use case.
- **CE marking** and **registration in the EU database**.
- **Post-market monitoring** and **serious-incident reporting**.

The ML engineer's slice contributions for an EU-market robot with a high-risk AI safety-component:

1. **Data and data-governance** section — mirrors mod-105's transfer-eval doc, with data provenance, consent, bias testing.
2. **Technical-documentation** section — mirrors chapter 11's model-card plus deployment runbook.
3. **Accuracy, robustness, cybersecurity** — mirrors the per-vertical safety-case ML slice (chapter 06 / 07) plus chapter 11's adversarial / ATLAS anchor.
4. **Human-oversight** design — the UI / override / confirmation pattern (chapter 07 for consumer humanoid; chapter 09 for surgical).
5. **Logging and record-keeping** — the automatic-log design; the retention policy.
6. **Serious-incident reporting** — the incident-response workflow and the thresholds that trigger reporting.

Most of this content is **shared with the Machinery Regulation conformity assessment** and the per-vertical case; the EU authoring is a re-packaging, not a new technical investigation.

## The harmonised-standards route

In the EU, products designed to **harmonised standards** published in the Official Journal carry a **presumption of conformity** to the covered Essential Health and Safety Requirements. For the robotics-ML engineer:

- **Machinery Regulation**: ISO 10218, ISO 13482, ISO/TS 15066 (and their updates), plus horizontal standards (ISO 12100, ISO 13849, IEC 62061, ISO 13850) are the candidate harmonised standards. The Official Journal lists the specific editions that confer presumption.
- **AI Act**: The AI Act envisages **harmonised standards** developed by CEN-CENELEC JTC 21 to give presumption of conformity. As of 2026, the first editions are in draft / early-published state; cite the current OJ list.

Where no harmonised standard covers a requirement, the integrator can still claim conformity through alternative evidence — but the burden is higher and the notified body has to accept the argument.

## The ML-slice contribution — what to add to the per-vertical doc

The per-vertical ML slice (chapters 06 / 07 / 08 / 09) already covers most of the content. For an EU-market deployment, add:

1. **EU AI Act high-risk designation argument** — is the ML function a "safety component" of a machinery / medical device / vehicle? If yes, high-risk; if no, the argument.
2. **Mapping to AI Act obligations** — table of obligations and the evidence that addresses each.
3. **Harmonised-standard list** — the standards the design is claiming presumption of conformity under.
4. **Conformity-assessment route** — internal / notified body; the body's identifier if known.
5. **Cybersecurity section** per IEC 62443 — asset inventory, threat model, SL claim, patch plan, ML-specific threats (chapter 11 cross-ref).
6. **Serious-incident reporting pathway** — the workflow and the responsibilities (RA peer leads).

## Where this module stops

- **The RA peer owns the EU conformity assessment and the FDA / MDR submission.**
- **The FS peer owns the end-to-end 61508 / 13849 / 26262 / 13482 / 10218 case.**
- **The `ai-infra-security` peer (level 35) owns the platform-scale cybersecurity program**; the robotics-ML engineer contributes the ML-specific threats and the on-robot / on-fleet surfaces.
- **This module** contributes the ML-engineering slice (characterisation, evidence, monitor architecture, change-control for ML artefacts) and the composition rules that keep the slice consistent across the vertical and horizontal frameworks.

## Common bugs

- **"We're not in the EU so AI Act doesn't apply."** AI Act applies to AI systems placed on the EU market **or** used in the EU **or** whose output is used in the EU. The extraterritorial reach matches GDPR. Check the specific product's exposure.
- **"ISO 10218 is a harmonised standard so we're fine for the Machinery Regulation."** ISO 10218 harmonisation status changes over time; cite the **current Official Journal** list. The Machinery Regulation harmonisation list is being rebuilt from the Directive 2006/42/EC list; some standards may not be re-harmonised in the same form.
- **"The AI Act doesn't apply because our ML path isn't safety-critical."** The AI Act high-risk tier applies to AI used **as a safety component**. If the ML path *is* a safety component, high-risk attaches regardless of the integrator's wish; if it *is not*, the argument has to be defensible — see chapter 06's "ML not SRP/CS" argument.
- **"Cybersecurity is the IT team's problem."** For a robot, cybersecurity is a safety-case input — a compromised fleet backend that pushes a hostile model update is a safety event. The ML engineer contributes the ML-specific threats and the on-robot surface; the IT team handles the backend; both are in the same safety case.
- **"We shipped before 20 January 2027 so Machinery Regulation 2023/1230 doesn't apply."** The product placed on the market before applicability date continues under the Directive — but a **material change** to the product after that date can bring it under the regulation. Scope the lifecycle; don't assume continuity.
- **"We'll do the IEC 62443 certification later."** 62443 certification is a product-life process; starting late means re-work of the development evidence. Get the SDL / 62443-4-1 posture correct from the first release.
- **"SIL rating of the ML function is SIL 2."** The ML function usually **does not** carry a SIL rating because of the SIL-ML gap; the SIL rating attaches to the **non-ML monitor** in series with the ML. If a vendor claims a direct SIL rating on an ML function, demand the IEC TR 5469-compatible argument.

## Summary

- **IEC 61508** is the parent functional-safety standard; the robotics-ML engineer sees its children (ISO 13849, IEC 62061, ISO 26262, IEC 62304) through the FS peer.
- The **ML-SIL gap** is real; the dominant pattern is to keep ML out of the SIL-rated path and place an independent non-ML SIL function in series.
- **IEC 62443** governs industrial-automation cybersecurity; the ML engineer contributes the asset inventory, threat model, and ML-specific threat section.
- **EU Machinery Regulation 2023/1230** (applicable 20 January 2027) explicitly covers AI-equipped machinery and introduces conformity-assessment paths and safety-component obligations.
- **EU AI Act Annex III** classifies AI used as safety components of regulated products as **high-risk**, triggering a substantial obligations list.
- The **harmonised-standards route** gives presumption of conformity under both regulations; cite the current OJ list.
- The ML engineer's EU-slice contribution adds a **high-risk designation argument, obligations map, harmonised-standards list, conformity-assessment route, cybersecurity section, and incident-reporting pathway** to the per-vertical doc.
- The **RA / FS / ai-infra-security peers** own the end-to-end submissions / cases / platform-security programs; this module hands off.

Chapter 11 opens the safety-case packaging — NIST AI RMF, NIST AI 100-2 (adversarial-ML taxonomy), MITRE ATLAS — and the artefact set (risk register, FTA, HA, residual-risk statement, model card, runbook) every per-vertical case is packaged in.
