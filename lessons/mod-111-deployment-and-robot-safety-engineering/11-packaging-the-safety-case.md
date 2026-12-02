# Packaging the Safety Case — NIST AI RMF, NIST AI 100-2, MITRE ATLAS

## Motivation

Chapters 06–10 wrote the **per-vertical** and **horizontal** content of the safety case. Chapter 11 writes **how it is packaged**: the artefact set a functional-safety practitioner and regulatory-affairs lead expect to receive, structured so they can ingest it directly, and anchored to a horizontal AI-risk framework (NIST AI RMF) and the adversarial-ML taxonomies (NIST AI 100-2, MITRE ATLAS) that every modern ML safety case now cites.

The packaging is not decorative. A per-vertical case that is correct in content but unpackaged — a stack of notebooks, a Wandb dashboard, a Google Doc — will fail audit because the auditor cannot verify completeness. The packaging **is** the audit surface: a risk register that enumerates every risk; a fault-tree analysis that decomposes every top-level failure to a basic-event level; a hazard analysis that lists every hazard identified; a residual-risk statement that explicitly names what is **not** mitigated; a model card that characterises the model; and a runbook that specifies the deployment / monitoring / incident-response workflow. Every artefact has a template, a citation discipline, and a review cadence.

## Learning objectives

- Name the **six packaging artefacts** every safety case produces — **risk register**, **fault-tree analysis (FTA)**, **hazard analysis (HA)**, **residual-risk statement**, **model card**, **runbook** — and the audience for each.
- Author a **NIST AI RMF**-structured safety case — the **GOVERN / MAP / MEASURE / MANAGE** functions as the backbone of the ML-risk program.
- Use **NIST AI 100-2 (Adversarial Machine Learning — A Taxonomy and Terminology of Attacks and Mitigations)** as the authoritative taxonomy for adversarial threats; identify the subset applicable at the deployed surface.
- Use **MITRE ATLAS** as the complementary tactic / technique / case-studies taxonomy for ML-specific attacks on deployed systems.
- Author a **model card** (Mitchell et al. 2019; the community reference) at the level a safety case requires: intended use, out-of-scope use, training data, evaluation data, metrics, caveats.
- Author a **runbook** that specifies deployment, monitoring, incident-response, and change-control for the ML path.
- Know **GSN** (Goal Structuring Notation) at recognition depth for when the FS peer uses it.

## The six artefacts

| Artefact | Audience | Primary content |
|---|---|---|
| **Risk register** | FS peer, RA peer, program leadership | Every identified risk with owner, status, mitigation, residual risk |
| **Fault-tree analysis (FTA)** | FS peer | Top-level failures decomposed to basic events with probabilities / qualitative tags |
| **Hazard analysis (HA)** | FS peer, RA peer | Every hazard the robot can cause; severity, exposure, controllability; mitigation |
| **Residual-risk statement** | FS peer, RA peer, legal | What is NOT mitigated; the explicit acceptance of residual risk |
| **Model card** | FS peer, RA peer, auditor, integrator | ML model characterisation — intended use, training data, evaluation, limitations, metrics |
| **Runbook** | Operations, oncall, integrator | Deployment, monitoring, incident-response, change-control |

### Risk register

The risk register is a **table** (typically in a managed system — Jira, Linear, a dedicated QMS, or a versioned spreadsheet under configuration management) with at minimum these columns per row:

| Column | Content |
|---|---|
| Risk ID | Stable identifier |
| Title | Short name |
| Description | Full description, including triggering conditions |
| Source | HA entry, FTA event, external incident, field log |
| Severity | S0 – S3 or equivalent |
| Exposure | E0 – E4 or equivalent |
| Controllability | C0 – C3 or equivalent |
| Current risk | Severity × exposure × controllability before mitigation |
| Mitigations | Linked mitigations; each with an owner and a status |
| Residual risk | After mitigation |
| Owner | Named person or team |
| Status | Open / mitigated / accepted / closed |
| Review date | Next revalidation date |

Rules of thumb for the ML engineer:

- **Every risk has an owner**. An unowned risk closes the audit.
- **Every mitigation has evidence**. "Mitigation: we trained on diverse data" without a dataset-coverage statement and per-slice metric is not a mitigation.
- **Every accepted risk has an explicit acceptance** — signed by the authority that can accept it (program lead + FS peer typically).

### Fault-tree analysis (FTA)

FTA is a top-down deductive analysis: start from an undesired top-level event (e.g. "robot strikes a person at velocity > 0.5 m/s") and decompose through AND / OR gates to basic events whose probabilities can be estimated. For an ML-heavy stack:

```
       [TOP]: Robot strikes person at v > 0.5 m/s
                    |
                    OR
          /-----------------\
         /                   \
   [Nav fails]          [Monitor fails]   (both must fail for TOP, since
                                           monitor is independent)
          |                     |
          OR                    OR
    /-----------\         /----------\
    |           |         |          |
  [Percep.]  [Planner]  [Laser    [Safety
    fails     fails      scanner    PLC fails]
                         fails]
      |
      OR
   /-----\
  [ML det. [Sensor
   miss]   fault]
```

The ML engineer's contribution:

1. **Identify ML-side basic events** — perception miss, prediction error, planner mispath, inference deadline miss, model-weights corruption.
2. **Estimate** basic-event frequency qualitatively (if quantitative is not possible) — "estimated < 1 per 10³ hours under in-distribution operation, based on held-out-set performance".
3. **Argue independence** — the ML path and the safety monitor are independent; a common-cause failure is identified or shown absent.

Full quantitative FTA for an ML system is hard because the per-event probability is an estimated value with wide intervals; the safety case uses the FTA primarily as a **structural check** that the architecture has the right independence and that each top-level failure's path is understood. Where quantitative claims are made, intervals / CIs accompany them.

### Hazard analysis (HA)

HA is the enumeration of **hazards** the robot can cause. Where FTA starts from a failure, HA starts from a hazard. Each row:

| Column | Content |
|---|---|
| Hazard ID | Stable identifier |
| Hazard description | What harm, to whom, under what condition |
| Source | Standard clause (ISO 10218 Section 5, ISO 13482 Section 4, etc.) or a derived hazard |
| Severity | Harm classification |
| Exposure | Likelihood of exposure to the hazard |
| Risk before mitigation | — |
| Mitigation(s) | Link to risk register / mitigation-design artefact |
| Risk after mitigation | — |
| Verification | Test case or analysis that verifies the mitigation |
| Owner | — |

HA feeds the risk register (every hazard is a risk); the risk register can also hold risks that are not *hazards* in the formal sense (schedule risk, programmatic risk) if the program uses one unified register.

### Residual-risk statement

The explicit list of **what has not been mitigated**, with the argument for why the residual risk is acceptable. Rules:

- Every entry references a risk-register row.
- Every entry is **signed** by an authority with the capacity to accept the residual risk — typically the program lead (business risk) plus the FS peer (safety risk).
- Every entry has a **re-evaluation trigger** — a field-incident count, a model-update, a new deployment, a scheduled review date.

The residual-risk statement is the most-scrutinised artefact in an audit because it contains the system's open questions. The ML engineer's job is to make it **explicit and defensible**, not to minimise it. A short, specific residual-risk statement is stronger than a long handwave.

### Model card

The **model card** (Mitchell et al. 2019) is the community-standard characterisation of a trained model. For a safety case, a model card typically contains:

1. **Model details** — name, version, type, developers, release date, licence.
2. **Intended use** — the specific tasks, users, deployment contexts.
3. **Out-of-scope use** — what the model is **not** for.
4. **Training data** — source, size, distribution, provenance, licence / consent.
5. **Evaluation data** — the test sets used, their distribution.
6. **Metrics** — the quantitative evaluation (per-slice sensitivity / specificity, accuracy, per-class metrics, latency distribution).
7. **Ethical considerations** — bias, fairness, privacy, consent.
8. **Caveats and recommendations** — known limitations, deployment caveats.
9. **Safety and robustness** — adversarial-robustness evaluation (NIST AI 100-2 subset), OOD-detection evaluation, worst-case / tail-latency measurement (chapter 02), resource usage.

For a robotics safety case, extend the card with:

- **Deployment platform** (chapter 03) — the module, JetPack version, nvpmodel setting, thermal envelope under which metrics were measured.
- **Inference-runtime configuration** (chapter 02) — ONNX / TensorRT / Triton / AOTI build settings, precision, quantisation calibration.
- **Real-time profile** (chapter 04) — PREEMPT_RT, SCHED_FIFO priority, isolated CPU, loaned messages, p99.9 under load.
- **Monitor integration** (chapter 05) — which chapter-05 monitors are feeding on this model's outputs; thresholds.
- **PCCP mapping** (chapter 09 if surgical) — the model's position in the PCCP's change-control plan.

The model card is **versioned**. Every model update produces a new model card with a diff against the previous version; the diff is a safety-case input.

### Runbook

The runbook is the **operations-facing** artefact. It covers:

1. **Deployment** — how the model is delivered to the robot (signed artefact, OTA, manual flash); the pre-flight checks.
2. **Monitoring** — what is logged (inference latency distribution, OOD-detect rate, monitor trip counter, safe-state transition counter), where it is viewed (dashboards), what alerts fire when.
3. **Incident response** — on a safe-state trip, what the oncall does; on an adverse event, who is notified; the escalation tree; the regulatory-reporting pathway (chapter 10).
4. **Change control** — how a model update flows through the pipeline; the gates (test coverage, held-out-set performance, human review); the roll-out schedule (canary, progressive).
5. **Rollback** — how to revert to the previous model version; the preserved artefacts.
6. **Decommissioning** — the end-of-life protocol; data retention; model-weights destruction if required.

The runbook is **exercised** quarterly or per-incident; the exercise record is itself an audit artefact.

## NIST AI RMF — the ML-risk program backbone

The **NIST AI Risk Management Framework** (NIST AI RMF 1.0, January 2023) structures AI-risk management into four functions:

- **GOVERN** — risk management is integrated into the organisation's culture, governance, and processes.
- **MAP** — context is established; AI risks are identified.
- **MEASURE** — identified risks are assessed, analysed, or tracked.
- **MANAGE** — risks are prioritised and acted upon based on projected impact.

For the robotics-ML engineer, the AI RMF is the **horizontal** framework that the per-vertical safety case sits inside. The module's six artefacts map to AI RMF functions as:

- **GOVERN** → the program-level policies (chapter 13's standard, the change-control process, the roles and responsibilities).
- **MAP** → the hazard analysis and risk register (chapters 06–09 hazard identification plus this chapter's packaging).
- **MEASURE** → the measured evaluation (model card metrics; chapter 02's latency contract; chapter 04's cyclictest + p99.9; the per-vertical monitor metrics).
- **MANAGE** → the mitigations (watchdog + monitor architecture, change control, incident response, runbook).

NIST publishes **AI RMF profiles** per domain; a "robotics-safety" profile is still emergent. The standard-setting work uses NIST AI RMF as the structure and cites the per-vertical / horizontal standards as the specific requirements.

## NIST AI 100-2 — Adversarial Machine Learning Taxonomy

**NIST AI 100-2 (2023; revisions periodic)** — *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations* — is the authoritative taxonomy for adversarial threats against ML systems. Its categorisation axes:

- **Learning method** — supervised, unsupervised, federated, reinforcement-learning, generative.
- **Attack stage** — training-time (poisoning, backdooring) vs inference-time (evasion, extraction).
- **Attacker's knowledge** — white-box, black-box, grey-box.
- **Attacker's goal** — availability (denial), integrity (misclassification), confidentiality (model-extraction or data-extraction).

The robotics-ML engineer uses the taxonomy to **structure the adversarial-ML section** of the safety case. For a deployed robot, the applicable subset typically includes:

- **Evasion attacks** against perception — physical-world adversarial patches on signs, clothing, packaging.
- **Prompt injection** against a VLA — input-image or language-channel injection.
- **Data poisoning** of the training pipeline — if the robot incorporates field data into its retraining loop.
- **Model extraction** — an attacker with inference access tries to reconstruct the model.
- **Membership inference** — an attacker tries to determine whether a specific example was in the training set (privacy-adjacent).

For each applicable threat, the safety case states:

1. The **threat description** in NIST AI 100-2 terms.
2. The **relevance** to the deployed surface.
3. The **mitigation(s)** in place.
4. The **residual risk** — what is not mitigated and the acceptance argument.
5. The **monitoring** that would detect an active exploit.

## MITRE ATLAS — the tactic / technique / case-studies catalogue

**MITRE ATLAS (Adversarial Threat Landscape for Artificial-Intelligence Systems)** is the ML-system analogue of MITRE ATT&CK — a knowledge base of tactics (what the attacker is trying to accomplish), techniques (how), and real-world case studies of attacks on ML systems. Where NIST AI 100-2 is a **taxonomy**, ATLAS is a **playbook of observed and plausible attack chains**.

Use ATLAS to **enumerate scenarios** in the threat model. For a robotics deployment:

- **ML Model Access** tactic — the attacker obtains inference access via network, physical, or supply-chain route.
- **ML Attack Staging** — the attacker crafts the adversarial input offline.
- **ML Model Theft** — the attacker exfiltrates the model.
- **Manipulate ML Model** — insert a backdoor via poisoned training data.
- **Erode ML Model Integrity** — field-side data poisoning if the robot incorporates field data into retraining.

ATLAS plus NIST AI 100-2 together give a **structured, auditable** adversarial-ML section. Combined with the **IEC 62443** cybersecurity section (chapter 10), the safety case has a defensible answer to "what could an attacker do?"

## GSN — Goal Structuring Notation

**Goal Structuring Notation (GSN)** is a graphical method for structuring a safety argument as a tree of **Goals** (what is being argued), **Strategies** (how the argument is decomposed), **Solutions** (evidence), **Contexts** (assumptions), and **Assumptions / Justifications**. The FS peer sometimes uses GSN to structure the argument (especially under **UL 4600**, chapter 08, which is explicitly goal-based).

The ML engineer does not usually author the full GSN diagram, but recognises its elements:

- **G**oal — "ML-driven collision-avoidance reduces collision rate to ≤ X per hour of operation".
- **S**trategy — "Argument by: (a) ML performance on test set, (b) monitor independence, (c) ODD enforcement, (d) OOD-detection".
- **Sn** (solution / evidence) — specific documents, test results, reports.
- **C**ontext — the ODD; the platform; the policy version.
- **J**ustification — why the strategy is sound.

When the FS peer asks "what is your evidence for sub-goal S3?" the ML engineer points to the model card, the test-set report, the chapter-02 latency measurement, and the chapter-05 monitor's measured performance.

## Putting the packaging together

```
   Per-vertical content (chapters 06–09)
                         |
                         v
   Packaging (chapter 11):
     - Risk register              <-- MAP, MANAGE (AI RMF)
     - Fault-tree analysis        <-- MAP (AI RMF), FTA per 61508 convention
     - Hazard analysis            <-- MAP (AI RMF), HA per 10218 / 13482 / 21448
     - Residual-risk statement    <-- MANAGE, acceptance
     - Model card                 <-- MEASURE, model characterisation
     - Runbook                    <-- MANAGE, operations
                         |
                         v
   Horizontal frameworks:
     - NIST AI RMF (GOVERN/MAP/MEASURE/MANAGE backbone)
     - NIST AI 100-2 (adversarial taxonomy)
     - MITRE ATLAS (adversarial case studies)
     - IEC 61508 / 13849 / 62061 / 26262 / 62304 / 62443 (chapter 10)
                         |
                         v
   Per-vertical regulatory submission / FS case
     - Owned by RA / FS peers
     - This module hands off the above
```

Every artefact is **versioned** under configuration management; every change triggers a review; every review decision is logged. The whole packet is the safety-case artefact set.

## Common bugs

- **"Model card has no intended-use statement."** Opens an audit finding — the auditor cannot verify the model is used within its characterisation.
- **"The adversarial-robustness section says 'we did adversarial training'."** Not a mitigation on its own. Specify the threat model, the attack procedure, the evaluation metric, and the residual risk.
- **"Residual-risk list is empty."** Red flag — every real system has residual risks. An empty list means the analysis was not complete. Common auditor opening.
- **"Risk register has no owner column."** Every risk has an owner; no owner = no accountability = not a risk management system.
- **"The runbook is in a Google Doc."** Runbook is a configuration-managed artefact; a Google Doc has no version pinning, no review log, no diff. Move to the same CM system that holds the model card.
- **"MITRE ATLAS case studies are hypothetical."** ATLAS case studies are observed and plausible — the safety case treats them accordingly. "Hypothetical" is not an excuse to ignore.
- **"NIST AI 100-2 is 'adversarial', our deployment doesn't have adversaries."** The adversarial threat model includes **unintentional** adversarial inputs — a bystander wearing a patterned shirt that confuses the detector. The taxonomy applies even without a motivated attacker.
- **"Change-control is 'we rebuild from HEAD and ship'."** The model is a safety-case input; any change invalidates the previous evidence and requires re-evaluation. Chapter 09 (surgical, PCCP) is strict about this; so is chapter 08 (SOTIF, operational-phase).
- **"GSN is 'too formal' for our program."** No requirement to use GSN; the argument still has to be structured. If not GSN, pick another structure and apply it consistently.

## Summary

- The safety case is packaged in **six artefacts**: risk register, FTA, HA, residual-risk statement, model card, runbook. Each is versioned, owned, cited.
- **NIST AI RMF** provides the horizontal GOVERN / MAP / MEASURE / MANAGE backbone the per-vertical case sits inside.
- **NIST AI 100-2** is the adversarial-ML taxonomy; **MITRE ATLAS** is the complementary case-study playbook.
- The adversarial-ML section of the safety case uses both: taxonomy for structure, ATLAS for scenarios. Each applicable threat has a mitigation and a residual risk.
- The **model card** carries the ML-specific characterisation; for robotics it extends with platform, runtime, RT profile, and monitor integration.
- The **runbook** is the operations surface — deployment, monitoring, incident response, change control, rollback, decommissioning.
- **GSN** is one structuring choice; others are acceptable; the argument must be structured either way.
- Every artefact is in configuration management; the packet is the audit artefact set.

Chapter 12 opens MLPerf Inference benchmarking (Edge + Datacenter), the cross-vendor comparison baseline the deployment case cites, and the boundary to `ai-infra-performance` for deep kernel-level optimisation work.
