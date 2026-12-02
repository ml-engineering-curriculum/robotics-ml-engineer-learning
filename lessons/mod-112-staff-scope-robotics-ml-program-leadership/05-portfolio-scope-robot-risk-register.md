# The Portfolio-Scope Robot-Risk Register — W&B / MLflow, EU AI Act Annex III, EU Machinery Regulation

## Motivation

Mod-111 chapter 11 authored the **per-release** risk register: for *this* VLA deploy on *this* robot in *this* operating envelope, the specific risks, mitigations, residual-risk statement, and model card. This chapter writes the **portfolio** view on top: one view across *every* production robot policy in the organisation, with inherent and residual risk, owner, mitigations, model-card + runbook link, and next-review date. The portfolio view is what the staff-altitude engineer uses to answer, in 30 seconds, "what policies are live, what is the top risk, when is each next reviewed?"

The portfolio register is a staff-altitude artefact because no one below level 40 is accountable across the whole portfolio. The level-30 senior ML engineer running one project owns the per-release register for *their* release; the level-25 AI-risk engineer owns the risk-engineering craft but across all AI surfaces in the organisation (not just robotics); the FS peer owns the per-vertical safety case. The **portfolio view for robotics** is this role's job.

The portfolio register also happens to be the artefact that **aligns the organisation to the horizontal EU regimes** — the EU AI Act Annex III (high-risk AI including safety components of machinery) and the EU Machinery Regulation 2023/1230 (the new EU regulation replacing the old Machinery Directive, bringing AI-driven safety-critical components under the MR's conformity-assessment umbrella). Both regimes expect an organisation operating in or into the EU to maintain a continuous-risk-management system across the portfolio. This chapter writes it.

## The portfolio register — what sits in it

A single table (versioned, configuration-managed, backed by Weights & Biases or MLflow — the pattern below) with one row per production-deployed robot policy. Columns at minimum:

| Column | Content | Source |
|---|---|---|
| **Policy ID** | Stable identifier (e.g. `policy-warehouse-pick-v4.2`) | Model registry (W&B / MLflow) |
| **Fleet / vertical** | Which fleet(s) deploy this policy | Chapter 02 roadmap |
| **Policy type** | IL / RL / VLA / hybrid; backbone if adopted (π₀, Octo, GR00T, OpenVLA, in-house) | Chapter 02 axis 1 |
| **Deployment surface** | Robot platform, compute target, software release | Mod-111 chapters 02 / 03 |
| **Operating envelope / ODD** | The declared operating conditions | Mod-111 per-vertical safety case |
| **Standards in scope** | Which standards apply (ISO 10218 + ISO/TS 15066, ISO 13482, ISO 22737 + ISO 21448 + ISO 26262, FDA RASD, IEC 61508 + IEC 62443, EU MR 2023/1230, EU AI Act Annex III) | Mod-111 chapters 06-10 |
| **Inherent risk** | Risk before the mod-111 chapter-11 mitigations (severity × exposure × controllability, in the per-vertical vocabulary) | Mod-111 chapter 11 risk register row |
| **Mitigations in place** | Links to the per-release risk-register rows + evidence | Mod-111 chapter 11 |
| **Residual risk** | After mitigations; linked to the signed residual-risk statement | Mod-111 chapter 11 |
| **Model card** | Link to the versioned model card | Mod-111 chapter 11 |
| **Runbook** | Link to the versioned runbook | Mod-111 chapter 11 |
| **Peer sign-offs** | FS peer, RA peer, `ai-risk-engineer`, `ai-infra-security` sign-offs + dates | Chapter 04 safety brief |
| **Owner** | Named person on the robotics-ML team | — |
| **Next review date** | Scheduled review (quarterly by default; off-cycle by trigger) | This chapter |
| **Status** | Active / sunsetting / retired | — |
| **Change-control state** | Current version; previous version(s); diff summary | Mod-111 chapter 11 |
| **EU AI Act classification** | High-risk safety component (Annex III) yes/no; conformity-assessment pathway | This chapter |
| **EU MR 2023/1230 classification** | Safety-related machinery AI component yes/no; conformity-assessment pathway | This chapter |

A single row is the complete **state** of one production policy from a risk-management point of view. The register is the aggregate.

## Why W&B / MLflow back the register

The register is not a spreadsheet pretending to be a management system. The reason to back it on an **experiment-tracking + model-registry platform** (Weights & Biases or MLflow are the two the industry has converged on; the organisation picks one) is that the register columns naturally live on top of artefacts those platforms already track:

- The **policy-ID + version** is a model-registry entry.
- The **inherent-risk + residual-risk + mitigations** are tags or structured metadata attached to the model version.
- The **evaluation evidence** (held-out task success rate, perturbation-robustness, OOD-detect curves, latency distribution) is already a run / an artefact in the tracking platform (mod-107 + mod-111 chapter 11).
- The **model card** is a version-attached artefact.
- The **sign-off audit log** is a comment / annotation on the model version.

Backing the register on the tracking platform means every column traces, mechanically, back to a run artefact. A spreadsheet can lie; a tracking-platform-backed register cannot lie as easily, because the links break if the underlying artefact is deleted.

### Concrete pattern — W&B

```python
# Illustrative. The exact API surface evolves; check the current docs.
import wandb

api = wandb.Api()
model = api.artifact("robotics-ml/policy-warehouse-pick:v4.2", type="model")

# Attach the risk-register row as a file artefact alongside the model.
# The row is authored in a human-readable + machine-readable format
# (markdown + YAML frontmatter) so it diffs cleanly.
model.metadata.update({
    "risk_register": {
        "policy_id": "policy-warehouse-pick-v4.2",
        "inherent_risk": "S2 x E3 x C1",     # severity/exposure/controllability
        "residual_risk_link": "https://.../safety-brief-warehouse-pick-v4.2.md",
        "standards_in_scope": [
            "ISO-10218-1:2011",
            "ISO-10218-2:2011",
            "ISO-TS-15066:2016",
            "EU-MR-2023/1230",
            "EU-AI-Act-Annex-III",
        ],
        "eu_ai_act_classification": "high-risk-safety-component",
        "eu_mr_classification": "safety-related",
        "next_review_date": "<yyyy-mm-dd>",
        "owner": "<named-person>",
        "fs_peer_signoff": {"name": "<name>", "date": "<yyyy-mm-dd>"},
        "ai_risk_engineer_signoff": {"name": "<name>", "date": "<yyyy-mm-dd>"},
    }
})
model.save()
```

A read-side script scrapes every registered policy, pulls the attached risk-register metadata, and renders the portfolio table. The rendered table is the human-facing register; the attached metadata is the audit surface.

### Concrete pattern — MLflow

```python
# Illustrative — the real org picks an API, pins a version, and treats
# the schema as a configuration-managed artefact.
from mlflow import MlflowClient

client = MlflowClient()
client.set_model_version_tag(
    name="policy-warehouse-pick",
    version="4.2",
    key="risk_register",
    value=json.dumps({
        # same schema as above
    }),
)
```

The organisation picks one platform and pins the schema. The schema itself is a configuration-managed artefact — a change to the schema is a change to the risk-management program, not a silent tooling tweak.

## EU AI Act Annex III alignment

The EU AI Act (Regulation (EU) 2024/1689) classifies AI systems by risk tier. **Annex III** enumerates the use-cases that are "high-risk" in addition to safety components of products already covered by the Union harmonisation legislation listed in Annex I (which includes the EU Machinery Regulation). A robotics organisation operating in or into the EU is almost always touching Annex III either directly or through the Annex-I safety-component route. <!-- needs-research: the exact Annex III enumeration evolves; verify against the current consolidated text on EUR-Lex before citing in any binding artefact -->

For the portfolio register, the staff-altitude engineer's job is:

1. **Classify every row.** For each policy, is it a safety component under Annex I (via EU MR 2023/1230) and therefore high-risk under the Act? Or is it a high-risk use case directly named in Annex III (certain employment / law-enforcement / critical-infrastructure contexts)? Or is it out of high-risk scope (most dexterous-manipulation research deployments that are not safety components)? Most production robotics policies deployed on actual hardware that can cause harm **are** high-risk under one path or the other.
2. **Confirm the conformity-assessment pathway.** For safety-component AI under Annex I + Annex III, the conformity assessment follows the pathway of the underlying harmonised product regulation (for robots, typically the EU MR 2023/1230). For directly-Annex-III use cases without the Annex-I overlay, the Act's own conformity path applies.
3. **Maintain the obligations the Act requires for high-risk systems** — risk management system (Art. 9), data governance (Art. 10), technical documentation (Art. 11 + Annex IV), record-keeping (Art. 12), transparency (Art. 13), human oversight (Art. 14), accuracy / robustness / cybersecurity (Art. 15), quality management system (Art. 17), post-market monitoring (Art. 72). The chapter-11 safety-case packet from mod-111 provides most of the technical content; this chapter's register is the **continuous-management** surface that the Act's Art. 9 + Art. 72 obligations hinge on. <!-- needs-research: verify the specific article numbers against the enacted text; the Act's numbering did shift between proposal and adoption -->
4. **Track the staged application dates.** The AI Act's obligations phase in over multiple deadlines after entry into force. The register's `next_review_date` column respects those deadlines.

The alignment is not optional for an EU-deployed robotics organisation; the register is the artefact that demonstrates the alignment is being maintained, not just claimed.

## EU Machinery Regulation 2023/1230 alignment

The EU Machinery Regulation (Regulation (EU) 2023/1230) replaces the Machinery Directive 2006/42/EC. For a robotics organisation it is the primary Union harmonisation regulation that governs *the machinery* — the robot — and its *safety components*, which now explicitly includes AI-driven safety-related control components. <!-- needs-research: check the MR's application date and transition-period details at EUR-Lex; implementation is phased -->

Portfolio-register implications:

- **Classification.** For each policy that is a safety component of machinery (which is most production robot control policies), the MR applies. The conformity-assessment module depends on the machinery category — standard conformity for most categories, notified-body involvement for the enumerated higher-risk categories (Annex I of the MR). <!-- needs-research: the Annex I list in MR 2023/1230 enumerates categories requiring third-party conformity assessment; verify the current list -->
- **Essential health and safety requirements (EHSRs).** The MR's Annex III EHSRs are the horizontal requirements the machinery must meet; the per-vertical standards (ISO 10218 for industrial robots; ISO 13482 for personal-care; etc.) are the harmonised standards that give a presumption of conformity. Chapter 04's regulator brief is where the explicit mapping lives; the register's `standards_in_scope` column cites the mapping.
- **Technical documentation.** The MR's technical file requirements overlap with the AI Act's technical documentation (Art. 11 + Annex IV) and with the per-vertical safety cases from mod-111. The register is the index into the technical file set.
- **Post-market surveillance.** The MR, like the AI Act, requires continuous post-market surveillance. The register's `next_review_date` + the chapter-04 regulator brief's program-level framing is the surveillance evidence.

## The risk contract with `ai-risk-engineer` (level 25) and `ai-infra-security` (level 35)

The portfolio register is **jointly authored at the boundary** with two peers. Both boundaries are written into the register's row structure (the `peer_signoffs` column) and into a one-page **risk contract** the three roles maintain.

### `ai-risk-engineer` (peer, level 25)

The AI-risk engineer owns the engineering craft of AI risk across the organisation's AI surfaces (not only robotics) — red-team programs, adversarial-ML engineering, fairness, privacy, guardrails, the risk-engineering program as a program. The boundary to this role:

- **What the AI-risk engineer owns**: the taxonomy (NIST AI 100-2; mod-111 chapter 11), the red-team program methodology, the fairness / privacy / guardrails engineering across AI surfaces, the risk-engineering tooling at platform scale.
- **What this role owns**: the robotics-specific risks (OOD environments, sim-to-real gap, fail-safe + E-stop integration, operator variance, platform-specific failures), the per-release residual-risk statement for the robot, the portfolio register.
- **The contract**: the AI-risk engineer's tooling / taxonomy / red-team program feeds every row; this role's portfolio register is the surface that aggregates it.

A healthy working pattern is a **monthly sync** between the staff-altitude robotics-ML engineer and the AI-risk-engineering team lead — the chapter-03 paper cadence occasionally has joint readings on adversarial-ML papers (NIST AI 100-2 updates; MITRE ATLAS updates; new attack / defence papers); the register's `peer_signoffs` column pulls directly from this sync.

### `ai-infra-security` (level 35)

The AI-infra-security peer owns deep ML/AI security at platform scale — model-extraction defence at the edge, telemetry integrity for fleets, MLSecOps on robot fleets, the security side of IEC 62443 (mod-111 chapter 10). The boundary:

- **What `ai-infra-security` owns**: platform-scale ML-security engineering (edge-inference anti-tamper, fleet-telemetry integrity, MLSecOps, IEC 62443 operations, model-extraction / backdoor-detection tooling, secure OTA update infrastructure).
- **What this role owns**: robotics-specific adversarial-robustness evidence (mod-111 chapter 11), the per-release attack-surface review, integration of the security stack into the fleet runbook.
- **The contract**: `ai-infra-security` provides the platform-scale guarantees; this role cites them in the register's `peer_signoffs` column; the register is the shared artefact both roles read.

For a regulated fleet (EU MR + AI Act), the `ai-infra-security` peer's sign-off on the telemetry / cybersecurity scope is a **required** input to the regulator brief (chapter 04). Without it the IEC 62443 slice of the safety case (mod-111 chapter 10) is not complete.

## Review cadence

The register's `next_review_date` is set per-row. Default cadences:

- **Active production policy**: quarterly review by default.
- **Sunsetting policy (deprecation in progress)**: quarterly review + end-of-life trigger.
- **Retired policy**: moved to a retired-register; annual review for historical record and in case the retirement itself turns out to invalidate an audit claim.
- **New release**: full review before deploy (chapter 04 safety brief); then back onto the quarterly cadence.

Off-cycle review triggers:

- A **field incident** on this policy or a related policy — mandatory off-cycle review.
- A **monitor trip rate** change (increase in watchdog trips, increase in OOD-detect rate, latency distribution drift) — triggered off-cycle review.
- A **new paper** or **new CVE** (adversarial-ML, model-extraction, fleet-telemetry) that is applicable — flagged in the chapter-03 changelog, triggers the AI-risk peer and `ai-infra-security` peer joint review.
- A **regulatory change** (EU AI Act update, EU MR guidance, FDA PCCP guidance, ISO revision) — flagged in the chapter-04 regulator brief, triggers off-cycle review of every affected row.
- An **organisational change** (fleet growth, new vertical, acquired team) that changes the deployment surface.

The register's own metadata captures the trigger: "review on `<date>` triggered by `<trigger>`, prior review on `<date>`, next default review on `<date>`".

## Portfolio-level residual risk

Each row has a per-release residual risk (mod-111 chapter 11). The portfolio also has an **aggregated residual risk** — the staff-altitude engineer's one-paragraph statement of what the organisation, taken as a whole, has not mitigated. This is distinct from the per-release residuals because:

- The portfolio residual may include **cross-row risks** that no single row captures (e.g. "three of our four production policies share the same OOD failure mode; a common-cause failure across them could dominate the single-row residuals").
- The portfolio residual is the one the **executive** brief (chapter 04 template 5) cites as "top risk".
- The portfolio residual is the one the **regulator** brief (chapter 04 template 4) cites in the program-level framing.

The portfolio residual is reviewed quarterly, signed by the staff-altitude engineer + program lead + FS peer (if the organisation has one) + `ai-risk-engineer` lead.

## Working example — a one-paragraph portfolio summary

> *"As of 2027-Q2, five production robot policies are live across two fleets (warehouse-pick and warehouse-transport). All five are classified as safety components under EU MR 2023/1230 and high-risk under EU AI Act Annex III. All five have signed per-release residual-risk statements (mod-111 chapter 11). The portfolio residual risk is the OOD-SKU failure mode shared across warehouse-pick-v4.2 / v4.3 and warehouse-transport-v2.1 — an unseen-SKU case at a perception-contract boundary — accepted at the portfolio level with an off-cycle review triggered by the CoRL-26 paper on `<topic>` (chapter 03 changelog 2026-Q4). Next default portfolio review: 2027-10-01. Next off-cycle trigger: CoRL-26 adversarial-robustness delta.* <!-- needs-research: synthetic example; adapt to the organisation at the point of authoring -->

That is one paragraph the executive reads monthly. Everything downstream — rows, model cards, runbooks, mod-111 evidence — hangs off it.

## Common failure modes

- **"The register is a static Excel sheet."** No linkage to the model registry, no tracing to artefacts, no history. Fails the moment of audit.
- **"Rows are not owned."** An unowned row is not a managed risk. Every row has a named owner; if the owner leaves, the owner is re-assigned in the same business day.
- **"`next_review_date` is in the past."** Every row with a past review date is a failed program commitment. Enforce with a scheduled job that lints the register weekly and surfaces overdue rows.
- **"EU AI Act / EU MR classification is empty."** For an EU-deployed organisation this is a compliance gap. Classify every row or explicitly mark `not-in-scope` with a reason.
- **"Portfolio residual risk is 'none'."** Red flag; if the per-release residuals are honest and the portfolio has no cross-row risks, there is at least a cross-row availability or common-cause risk worth naming.
- **"Sign-offs are implicit."** A sign-off without a named signer and a date is not a sign-off. Make it explicit.
- **"Register is not read."** If the register is maintained but no one reads it, the program has no risk management. Integrate the register into the chapter-04 brief cadence; executive brief cites it, regulator brief cites it, safety brief cites it.
- **"Register conflicts with mod-111 per-release packet."** The portfolio register is the **index** into per-release packets; the per-release packet is the detailed evidence. If they conflict, the per-release packet is primary; update the portfolio register to match and investigate why the drift occurred.

## Summary

- The portfolio register is **one row per production robot policy**, backed by W&B / MLflow, with the inherent + residual risk, owner, mitigations, model-card + runbook link, peer sign-offs, next-review date, and EU AI Act + EU MR classification.
- The register is the **continuous-management surface** that satisfies the EU AI Act Art. 9 + Art. 72 obligations and the EU MR 2023/1230 post-market-surveillance obligations for an EU-deployed robotics organisation.
- The **risk contract** with `ai-risk-engineer` (peer, level 25) covers the AI-risk engineering craft; the **risk contract** with `ai-infra-security` (level 35) covers the platform-scale ML-security scope. Both contracts write into the register's `peer_signoffs` column.
- Review cadence is **quarterly by default**, with **off-cycle triggers** (incident, monitor drift, new paper / CVE, regulatory change, organisational change).
- The **portfolio residual risk** is a staff-altitude one-paragraph statement — distinct from per-release residuals, cited by the executive and regulator briefs.
- Common failure modes (static Excel, unowned rows, past review dates, empty EU classifications, implicit sign-offs, unread register) are all audit-failure signals.

Chapter 06 picks up the mentoring + promotion rubric that develops the L25-L30 engineers who co-own the rows in this register.
