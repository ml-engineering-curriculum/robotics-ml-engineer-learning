# Cross-Audience Briefing Templates — Product, Infra, Safety / Risk, Regulator, Executive

## Motivation

The staff-altitude robotics-ML engineer is the organisation's **technical interpreter**. Five audiences — product, infra, safety / risk, regulator, executive — each ask different questions in different vocabularies and expect different levels of specificity. The engineer who can brief one audience well and three audiences badly is operating at sub-staff-altitude; the engineer who writes one deck for all five is also operating at sub-staff-altitude. The staff-altitude obligation is to maintain a **briefing pack** — a small portfolio of audience-specific templates, versioned and current — that lets the engineer walk into any of the five rooms cold and deliver the brief at the right altitude.

The templates below are not decorative. Every one of them must **survive audit** — a safety-case review, a board review, a regulator inquiry — which means every claim is cited, every artefact is versioned, every sign-off is logged. A template that does not survive audit is a template that will fail at the moment it matters.

## The five audiences, side-by-side

| Audience | Primary question | Vocabulary | Length | Cadence | Audit discipline |
|---|---|---|---|---|---|
| **Product** | What can the robot do, what can it not do, what will change next quarter? | Capability + limitations in plain English | 1-2 pages | Per release + per quarter | Every claim cites the evaluation |
| **Infra** | What compute / cluster / latency / cost does the roadmap need? | Projected footprint, p99 / p99.9 latency, GPU-weeks, serving cost | 1-3 pages | Per quarter | Projection cites measured baselines |
| **Safety / risk** | What is the inherent and residual risk per policy; what is mitigated; what is accepted? | Model card + residual-risk statement vocabulary (mod-111 chapter 11) | Per-release + portfolio rollup | Per release | Signed; configuration-managed; every row owned |
| **Regulator** | What is the safety case; what is the evidence; who signed? | Standards-aligned vocabulary (ISO / IEC / FDA / EU) | Full safety-case packet + program-level framing | Per submission + per annual report | Every artefact cited; GSN-structure optional; residual risk explicit |
| **Executive** | Are we ahead of or behind the field; what is the top risk; what is the ask? | One-page prose; headline numbers only | 1 page | Per quarter + per board meeting | Cites the roadmap and the risk register |

The templates below write the structure for each.

## Template 1 — Product brief

**Audience**: product management, program management, business-side stakeholders.

**Primary question**: *What can the robot do today? What can it not do today? What will change next quarter?*

**Structure** (1-2 pages):

```
product-brief-<fleet>-<yyyy-qN>.md

1. Headline capability (1 paragraph)
   One sentence per robot / fleet. Written in plain English the product team
   can quote externally without translation. Numeric where possible, with
   uncertainty intervals.
   Example: "The warehouse pick-and-place fleet achieves 94% ± 1% first-pick
   success on the 50-SKU in-distribution SKU set, at p99 cycle time ≤ 4.5s.
   On the out-of-distribution SKU set (new SKUs added this quarter), success
   is 71% ± 4% and drops as expected without a per-SKU calibration pass."

2. What the robot CAN do (3-6 bullets)
   Each bullet names a specific capability + an evidence citation + a
   deployment envelope (which fleet, which site, which operating conditions).

3. What the robot CANNOT do (3-6 bullets)
   Just as important. Named explicitly so product does not over-commit.
   Each bullet cites a measured limitation or an acknowledged out-of-scope
   operating envelope.

4. Known limitations / caveats (2-4 bullets)
   The subtler failure modes that aren't a hard "no" but need product
   awareness (SKU sensitivity, lighting sensitivity, operator variance,
   degraded-mode behaviour).

5. Next quarter commitment (2-4 bullets)
   What the roadmap (chapter 02) commits to ship next quarter. Numeric where
   possible, with explicit "if-not-met" fallback.

6. How to escalate (1 paragraph)
   Who to call if a customer / deal / incident forces a question about
   capability. Named person + channel, not an unowned email alias.

7. Version + sign-off
   Version string, date, author, reviewed-by list.
```

**Rules**:

- **No jargon the product team cannot quote.** A product-facing document that uses "p99 latency" or "Wilson CI" without definition is the engineer's failure, not product's failure.
- **Every CAN bullet has an evidence citation.** The product team will quote this externally; the citation protects everyone.
- **CANNOT bullets are as prominent as CAN bullets.** Over-committing is the product team's single biggest failure mode; the engineer's job is to arm them against it.
- **Updated per release.** A product brief that is a quarter behind the fleet is misleading.

## Template 2 — Infra brief

**Audience**: `ai-infra-ml-platform` (level 30), `ai-infra-performance` (level 30), `ai-infra-mlops` (level 25), `ai-infra-security` (level 35), the cluster / capacity owners, the SRE / oncall leads.

**Primary question**: *What does the roadmap need from the infra layer, when, and at what cost?*

**Structure** (1-3 pages):

```
infra-brief-<fleet>-<yyyy-qN>.md

1. Serving footprint (current + projected)
   - Per-policy inference backend (ONNX / TensorRT / Triton / AOTInductor;
     mod-111 chapter 02)
   - Per-policy compute target (Jetson Orin / Thor / DRIVE; mod-111 chapter 03)
   - p99 / p99.9 latency distribution per policy (not a single number)
   - Throughput at current fleet size
   - Projected footprint at Q+1 / Q+2 fleet size

2. Training footprint (current + projected)
   - Current GPU-weeks / quarter for policy training (mod-107)
   - VLA fine-tune compute per release (mod-108)
   - Sim rollout compute (Isaac Lab / MuJoCo MJX; mod-105)
   - Data-program ingestion footprint (mod-106)
   - Projected GPU-weeks / quarter from the roadmap's build-vs-adopt call

3. Storage + data footprint
   - Demonstration dataset volume + growth rate (mod-106)
   - Rollout / telemetry retention (mod-111 chapter 11 runbook)
   - Model registry + artefact storage (W&B / MLflow; chapter 05 of this module)

4. Release cadence
   - Per-release CI/CD gates (eval-gated deploy; mod-111)
   - Expected canary / progressive-rollout pattern
   - Rollback artefact set

5. Peer boundary (the hand-off to infra peers)
   - `training-pipeline-engineer` contract — what the distributed-training
     platform owner needs (data layout, checkpoint format, launcher API)
   - `ai-infra-performance` contract — deep-kernel work linked out
     (mod-111 chapter 12)
   - `ai-infra-security` contract — telemetry / adversarial-robustness
     at platform scale (chapter 05)
   - `ai-infra-mlops` + `ai-infra-ml-platform` contract — CI/CD pipeline
     implementation

6. Capacity ask / ask of infra leadership
   - Named, numeric, with a deadline

7. Version + sign-off
```

**Rules**:

- **Numbers with intervals, not single numbers.** Infra plans for p99.9 and for peak; a single-number latency is not planning material.
- **Projection cites the baseline.** "We expect Q+2 training to be 2.5× current" with a citation to the measured current.
- **Peer boundary is explicit.** Where the robotics-ML engineer stops authoring and the infra peer starts owning is the audit surface of the contract.

## Template 3 — Safety / risk brief (per release)

**Audience**: the FS peer (external to this track), `ai-risk-engineer` (level 25), `ai-infra-security` (level 35), the organisation's safety / risk leadership.

**Primary question**: *For this release, what is the inherent risk; what is the residual risk after the mitigations; who signed on the residual?*

This is the per-release view; chapter 05 writes the portfolio rollup that aggregates per-release views.

**Structure** (per release, 2-4 pages):

```
safety-brief-<policy>-<version>.md

1. Release summary
   - Policy / VLA name, version
   - Target fleet / vertical
   - Intended use (model-card field; mod-111 chapter 11)
   - Out-of-scope use
   - Operating envelope (the ODD, in the vocabulary of mod-111's per-vertical
     safety case — ISO 10218 / ISO 13482 / ISO 22737 / FDA RASD / etc.)

2. Evidence anchors (citations, not summaries)
   - Model card (mod-111 chapter 11) — link to the configuration-managed
     artefact
   - Risk-register rows (chapter 05 of this module) — link to the row IDs
   - Hazard analysis + FTA — link, name the top-level events
   - Evaluation report — held-out tasks, perturbation-robustness, OOD-detect,
     latency distribution

3. Inherent risk (1 paragraph)
   Risk before the chapter-05 / chapter-11 mitigations. Named in the risk
   register's severity / exposure / controllability vocabulary.

4. Mitigations in this release (bulleted)
   For each mitigation: what it is, what it covers, where the evidence lives.
   Example: "Monitor M-03 (chapter-05 of mod-111) is engaged in STO (safe
   torque off) if inference latency exceeds 50ms for 3 consecutive cycles;
   evidence at `<path>` demonstrates 0 missed trips in 10^4 injected faults
   during soak."

5. Residual risk (bulleted; each row signed)
   What is NOT mitigated. Each row:
     - Risk register row ID
     - Description
     - Acceptance argument
     - Signed-by: program lead + FS peer (names + date)
     - Re-evaluation trigger

6. Peer sign-offs
   - `ai-risk-engineer` sign-off on the AI-risk engineering scope
   - `ai-infra-security` sign-off on the telemetry / adversarial-robustness
     scope
   - FS peer (external) sign-off on the per-vertical case
   - RA peer (external) sign-off if the release goes into a regulated vertical

7. Change-control note
   - What changed since the previous release; which mitigations are new /
     revised; which evaluation evidence is re-used vs. re-generated
```

**Rules**:

- **Every claim cites an artefact.** "We did adversarial training" is not a mitigation; "mitigation M-07, evidence at `<link>`, measured ASR 0.03 ± 0.01 on the attack set defined in `<link>`" is.
- **Residual risk is prominent.** A short residual-risk list with explicit acceptance is stronger than a long residual-risk list that looks like a hedge, which is in turn stronger than an empty residual-risk list (which is a red flag; mod-111 chapter 11).
- **Signed, timestamped, configuration-managed.** A safety brief in a Google Doc is not a safety brief.

## Template 4 — Regulator brief

**Audience**: the external auditor, the notified body (EU conformity), the FDA submission reviewer (US surgical), the UNECE WP.29 technical service (AV), the organisation's regulatory-affairs peer who interfaces with the above.

**Primary question**: *What is the safety case for this product / fleet / release, and what is the organisation's continuous-risk-management program around it?*

Mod-111 chapters 06-11 wrote the per-vertical safety-case packet the regulator consumes. This module's addition is the **program-level framing** — how the organisation continuously manages the risk across releases, not just at the one-time submission.

**Structure** (program-level, 2-6 pages; sits on top of mod-111's per-release packets):

```
regulator-brief-program-<org>-<fleet>-<yyyy-qN>.md

1. Scope of the program
   - Which product(s) / fleet(s) are in scope
   - Which standards are being satisfied (ISO 10218 + ISO/TS 15066; ISO 13482;
     ISO 22737 + ISO 21448 + ISO 26262; FDA RASD; IEC 61508 + IEC 62443;
     EU Machinery Regulation 2023/1230; EU AI Act Annex III — mod-111)
2. The program governance (NIST AI RMF structure; mod-111 chapter 11)
   - GOVERN: the roles + responsibilities + policies
   - MAP: the hazard analysis + risk register (chapter 05 of this module)
   - MEASURE: the measured evaluation + monitor evidence (mod-111 chapters
     02, 04, 05, 11)
   - MANAGE: the mitigations + change control + incident response (mod-111
     chapter 11 runbook)
3. The per-release safety case
   - Pointer to the mod-111 packet per release
   - The release register — every production release in the current period,
     with artefact links
4. The continuous-risk-management program
   - How the risk register is kept current (chapter 05 of this module)
   - Monitor telemetry + incident reporting + regulatory-reporting path
   - Change-control gate (eval-gated CI/CD; the PCCP mapping for FDA; the
     EU Machinery conformity-update pattern)
5. Residual risk at the portfolio level
   - Aggregated from the per-release residuals; signed
6. Auditor-facing version + sign-off
```

**Rules**:

- **The regulator brief does NOT replace the mod-111 per-release packet.** It **sits on top** of it as the program-level framing. The mod-111 packet is the submission; this brief is the continuous-management story around it.
- **Standards citations are specific.** Not "ISO 10218", but "ISO 10218-2:2011 clause 5.10.5 (collaborative operation — speed-and-separation monitoring)".
- **Evidence is linked, not summarised.** Regulators want to drill into the artefact, not read your summary.
- **The GSN structure (Goal Structuring Notation; mod-111 chapter 11) is optional but sometimes expected.** Under UL 4600 (goal-based AV safety; mod-111 chapter 08) the regulator / notified body may expect a GSN tree. Check the specific submission path.

## Template 5 — Executive brief (quarterly rollup)

**Audience**: CEO / CTO / VP engineering / the board.

**Primary question**: *Are we ahead of or behind the field? What is the top risk? What is the ask?*

**Structure** (1 page):

```
exec-brief-<org>-<yyyy-qN>.md

1. Headline (3 sentences)
   Where we stand vs. the field; the one roadmap commitment we are most
   confident about; the one roadmap commitment we are most at risk on.

2. What shipped this quarter (3-5 bullets)
   The capability moves (fleet success rate change, new deployment, new
   capability). Numeric. Cites the product brief (template 1).

3. What moved in the field this quarter (2-4 bullets)
   The field-level moves from the chapter-03 changelog headline. Named
   paper(s) or release(s), with the one-sentence "what it means for us".

4. Top risk (1 bullet)
   The single top risk to the quarter + the next quarter. Cites a specific
   risk-register row (chapter 05).

5. The ask (1 paragraph)
   The specific executive-level decision or resource ask the engineer needs
   to make the next quarter's roadmap work.
```

**Rules**:

- **One page. Hard limit.** If the engineer cannot say it in one page the executive will not read it.
- **Executives hate hedges.** "We will significantly improve X" is noise; "we will raise first-pick success from 94% to 96% ± 1% on the in-distribution SKU set, with a backup target of 95% if `<explicit risk>` materialises" is signal.
- **Cite the artefacts.** The exec brief does not include the evidence — it cites the product brief, the roadmap, the risk register. Every claim traces back to a configuration-managed artefact.
- **The ask is specific.** "We need more GPUs" is not an ask; "we need `<N>` H100-equivalent GPU-weeks per quarter for the VLA fine-tune path or we miss the Q+2 commitment on capability X" is an ask.

## Keeping the pack current

The five templates are maintained as a **pack** — one folder (or one Linear/Jira project, or one dedicated repo directory) with the five documents versioned under configuration management. Cadence:

- **Weekly**: nothing, usually. The pack is not weekly-churn material.
- **Per release**: the product brief and the safety / risk brief update.
- **Per quarter**: the infra brief, the regulator brief (program-level), and the executive brief update. The product brief gets a quarterly roll-up if there was no release that quarter.
- **Off-cycle**: any of the five updates when the paper cadence (chapter 03) or the risk register (chapter 05) forces it.

Every update is a pull request or equivalent — not a Google Doc edit. The change is reviewed by the relevant peer (the FS peer on the safety brief, the infra peer on the infra brief, the product lead on the product brief). The sign-off is logged.

## Working example — one quarter end-to-end

Scenario: the warehouse fleet shipped a new VLA fine-tune (mod-108), the fleet size doubled, and a CoRL paper dropped a stronger open-weights VLA (chapter 03).

- **Product brief**: capability updated — new SKU set in distribution, numeric success-rate update, cycle-time update, new CANNOT bullets for the two SKU shapes the new VLA regressed on.
- **Infra brief**: footprint doubled (fleet × 2); projected GPU-weeks for Q+2 revised up to cover the CoRL-triggered potential re-fine-tune; peer boundary unchanged.
- **Safety brief**: new release packet, new model card, risk-register rows updated, residual-risk statement signed; the CoRL paper triggers a review-date acceleration on the inherent-risk row for OOD SKUs.
- **Regulator brief**: program-level framing unchanged (the fleet is not under a regulated vertical in this example); EU AI Act Annex III alignment reviewed if the fleet operates into the EU.
- **Exec brief**: headline — "capability up, fleet 2×, one CoRL paper is a potential adopt flip next quarter, top risk is the OOD SKU set, ask is for GPU-weeks for the potential re-fine-tune".

That is one quarter. The five briefs are the consistent surface the organisation reads.

## Common failure modes

- **"One deck for all audiences."** The engineer presents the same slides to product, infra, safety, and executive. All four audiences receive the brief badly. Always run the pack; always tailor.
- **"Product brief is too technical."** Written in ML-engineering vocabulary. Rewrite until the product team can quote it.
- **"Safety brief is in a Google Doc."** No configuration management, no audit surface, fails at the moment of audit. Move to the versioned artefact set.
- **"Residual risk is empty."** Red flag; mod-111 chapter 11 covers this. Every real system has residual risks; an empty list signals incomplete analysis.
- **"Exec brief is three pages."** The executive does not read it. Enforce one page; cite the pack for depth.
- **"Infra brief has single-number latency."** Not planning material. Always distribution (p50 / p99 / p99.9) with the measurement condition cited.
- **"Regulator brief duplicates the mod-111 packet."** Inefficient and confusing. The regulator brief is the program-level framing on top; the mod-111 packet is the per-release evidence. Keep them distinct.
- **"The pack goes stale."** Three months later the product brief does not match the fleet. The pack dies if it is not on a cadence. Re-pin the cadence; share update duty with a level-30 engineer as a mentorship exercise (chapter 06).

## Summary

- Five audiences — product, infra, safety / risk, regulator, executive — each need their own briefing template.
- The templates are **audit-survivable**: cited, versioned, signed, configuration-managed.
- The **product brief** owns capability + limitations in plain English; the **infra brief** owns footprint + projection; the **safety / risk brief** owns inherent + residual risk per release; the **regulator brief** owns the program-level framing on top of mod-111's per-release packet; the **executive brief** is one page, cites the rest.
- The pack is updated on a cadence — product + safety per release, infra + regulator + exec per quarter.
- Common failure modes (one deck for all, Google Docs, single-number latency, empty residual risk, 3-page exec briefs) are the audit-surface signals.

Chapter 05 picks up the portfolio-scope robot-risk register that the safety and regulator briefs draw from.
