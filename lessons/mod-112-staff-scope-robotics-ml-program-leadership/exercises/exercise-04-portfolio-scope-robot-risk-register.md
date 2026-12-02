# exercise-04: Portfolio-Scope Robot-Risk Register

**Estimated effort:** 2 hours

## Objective

Author a **working portfolio-scope robot-risk register** for a plausible robotics-ML organisation. The register is backed by Weights & Biases or MLflow (pick one), stores one row per production policy, and satisfies the EU AI Act Annex III + EU Machinery Regulation 2023/1230 continuous-management obligations described in chapter 05.

The deliverable is a register the reader could carry into a design review with the FS peer, the `ai-risk-engineer`, and the `ai-infra-security` peer and have it be the shared artefact of truth for the quarterly risk-management conversation.

## Prerequisites

- Chapter 05 (the portfolio register, schema, EU alignment, risk contracts with `ai-risk-engineer` and `ai-infra-security`).
- Mod-111 chapter 11 (the per-release risk register, model card, residual-risk statement vocabulary) — the portfolio rows cite the per-release artefacts.
- Working knowledge of the W&B **or** MLflow API — enough to attach metadata and artefacts to a model-registry entry.
- A Python environment with `wandb` **or** `mlflow` installed (either is fine; the exercise lets you pick).

## Problem statement

Choose:

- **A platform** — Weights & Biases **or** MLflow.
- **A scenario** — one organisation with **at least 4 production policies** across **at least 2 verticals** (or 2 distinct fleets within one vertical, where the policies differ meaningfully). Concrete pairings that work: a humanoid-in-consumer fleet + an industrial-arm fleet; a surgical-robot fleet + a diagnostic-arm fleet; a warehouse-pick fleet + a warehouse-transport fleet; a quadruped inspection fleet + an aerial inspection fleet.

Then, in a scratch directory:

### 1. Author the JSON schema for the register row

`risk-register-schema.yaml` — a configuration-managed schema file that specifies the columns from chapter 05 as typed fields, with enums for the enumerated values (severity, exposure, controllability, standards, EU classifications, status).

### 2. Stand up a stub model registry

Using the W&B or MLflow API, create (locally if you cannot afford a cloud project) a stub set of **at least 4 "model version" entries**, one per policy. Each entry has the risk-register row attached as metadata following the schema.

Because you likely do not have 4 real policies, the policies can be imagined — the exercise is about the **register mechanics**, not about real training. Document the imagined policies in `policies.md`.

### 3. Populate 4+ rows honestly

For each row, populate every column from chapter 05's schema. Where you honestly do not know (because the organisation is imagined), use `<!-- needs-research -->` or `<<program-lead>>`-style placeholders. Invented product metrics, invented sign-offs with real-looking names, and invented clause numbers are NOT acceptable.

Be specific on:

- **Standards in scope** — pick the correct per-vertical standard set for each row (ISO 10218 + ISO/TS 15066 for industrial-arm; ISO 13482 for humanoid-in-consumer; FDA RASD for surgical; ISO 22737 + ISO 21448 + ISO 26262 for low-speed AV; IEC 61508 + IEC 62443 for the horizontal; EU MR 2023/1230 + EU AI Act Annex III for the EU umbrella).
- **EU AI Act classification** — classify each row (high-risk safety component via Annex I / EU MR; directly Annex-III use case; out-of-scope with reason).
- **EU MR 2023/1230 classification** — classify each row (safety-related; not safety-related with reason). Name the conformity-assessment module if you can.
- **Inherent risk** — in the severity × exposure × controllability vocabulary of the per-vertical safety case.
- **Mitigations** — at least 3 per row, each with an ID and a path to an evidence artefact (stub paths are fine).
- **Residual risk** — specific, signable (with placeholder names), with a re-evaluation trigger.
- **Next review date** — a real date in the near future.
- **Peer sign-offs** — slots for FS peer, `ai-risk-engineer`, `ai-infra-security` with placeholder names + dates.

### 4. Author the rendering script

`render-register.py` — a short Python script that reads the model-registry entries and emits a markdown-formatted portfolio table (the human-facing view of the register). The table columns should match chapter 05's schema.

Running the script against your stub registry should produce `portfolio-register-<yyyy-mm-dd>.md`, which is the artefact the FS peer and executive would read.

### 5. Author the portfolio-residual-risk paragraph

`portfolio-residual.md` — chapter 05's one-paragraph statement of what the organisation, taken as a whole, has not mitigated. Not a summation of per-row residuals; the **cross-row** or **portfolio-level** residual the executive brief (chapter 04 template 5) cites as "top risk".

## Requirements

- **Pick a platform; use its real API.** `wandb.Api()` or `mlflow.MlflowClient()` — real calls to the client, not a mock dataframe. If you cannot connect to a cloud project, use the local-tracking mode of either platform (W&B offline mode, MLflow local tracking URI) — both exist.
- **Follow chapter 05's schema exactly.** Column names, enumerated values, nested-field structure — the schema is the audit surface.
- **Be honest about the imagination.** The `<!-- needs-research -->` and placeholder-name conventions are the honest surface; inventing a named FS peer with a specific date of sign-off is dishonest.
- **The rendering script must run.** A schema and a registry are useful only if the artefact they produce is readable. Verify the output.
- **Classify every row against both EU regimes.** Even a row that is `out-of-scope` for the AI Act must be explicitly classified `out-of-scope with reason: <reason>` — the missing classification is the audit finding.

## Deliverable structure

```
exercise-04-portfolio-register/
├── risk-register-schema.yaml
├── policies.md              — the imagined policies, documented
├── setup.py (or setup.sh)   — stand up the stub registry entries
├── render-register.py       — read the registry, emit the markdown table
├── portfolio-register-<yyyy-mm-dd>.md   — the rendered output
└── portfolio-residual.md    — the one-paragraph portfolio residual
```

## Starter guidance

- **Start with the schema.** A tight schema makes the registry stub easy; a loose schema makes it a mess. Use `yaml` for readability; validate with a Python validator (`pydantic` works nicely).
- **Pick two verticals you actually understand.** Trying to classify a surgical-robot policy against FDA RASD if you have not read mod-111 chapter 09 produces a weak row. Lean into the mod-111 chapters you read most closely.
- **The `<!-- needs-research -->` discipline matters here.** Specifically for clause numbers (ISO 10218-2 section 5.10, EU AI Act Art. 9), use the marker rather than invent. The purpose of the exercise is to produce an honest audit surface.
- **The rendering script is short.** 50-150 lines of Python. The point is that the register is readable from the platform, not that the script is clever.
- **The portfolio-residual paragraph is the staff-altitude piece.** A reader who writes four honest per-row residuals and then struggles to write the portfolio residual is discovering what chapter 05 names — the portfolio residual is **cross-row**, not a sum. It usually names a common-cause or availability risk no single row captures.

## Acceptance criteria

- [ ] `risk-register-schema.yaml` captures every chapter-05 column as a typed field, with enums where chapter 05 enumerates.
- [ ] A W&B or MLflow stub registry is populated with **at least 4 model-version entries**, each with the risk-register row attached as metadata following the schema. The code to stand up the stub is in the deliverable and runs.
- [ ] Each row names the correct per-vertical standards for its vertical; invented clause numbers are flagged with `<!-- needs-research -->` or are specific.
- [ ] Each row classifies the policy against EU AI Act Annex III (high-risk safety component via Annex I / directly Annex-III / out-of-scope with reason).
- [ ] Each row classifies the policy against EU MR 2023/1230 (safety-related / not safety-related with reason).
- [ ] Each row has at least 3 mitigations with evidence paths (stubs are acceptable).
- [ ] Each row has a specific residual-risk statement with a re-evaluation trigger and signable placeholders for FS peer + `ai-risk-engineer` + `ai-infra-security` sign-offs.
- [ ] `render-register.py` runs against the stub registry and produces `portfolio-register-<yyyy-mm-dd>.md` as a readable markdown table.
- [ ] `portfolio-residual.md` is a one-paragraph statement of the **cross-row** residual (not a summation).

## Stretch goals

- **Add a weekly-lint script.** A tiny CI job (GitHub Actions / cron) that reads the registry and emits a report of rows with `next_review_date` in the past, rows with empty EU classifications, and rows with no FS-peer sign-off. The lint job is the chapter 05 common-failure-mode mitigation in code.
- **Author the risk-contract one-pager** with `ai-risk-engineer` and `ai-infra-security` that chapter 05 describes. The one-pager is a separate artefact from the register; the register's `peer_signoffs` column cites the contract.
- **Compose with exercise-03's briefing pack.** The safety brief and regulator brief in exercise-03 both cite rows from this register. If you have done exercise-03, verify the citations resolve against this register; if you have not, note the forward-reference.
- **Design the row-retirement workflow.** Chapter 05 names an active / sunsetting / retired state transition. Author the transition handler — what happens when a policy is deprecated; which fields are frozen; how the retired-register archive works; what the audit retention policy is.
- **Validate the schema against a real published safety-case format.** Compare your schema against one of the publicly-available model-card templates (the Mitchell et al. model-card paper; Hugging Face model-card metadata schema) and note where the robotics extensions diverge.
