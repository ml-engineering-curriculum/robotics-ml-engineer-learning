# exercise-07: LeRobot + HF Hub Dataset Publishing

**Estimated effort:** 3 hours

## Objective

Ship a **production-grade** demonstration dataset release from zero — a `LeRobotDataset` on Hugging Face Hub with a pinned revision, a full Datasheet (Gebru et al. + robotics-ML extensions), a passing CI gate, and a reproducible training-config pin. The exercise is the full chapter-07 recipe, not a sampled slice of it.

You will also ship the **CI job** that blocks the chapter-07 bugs — branch-pointer revisions, stats drift, missing Datasheet sections, PII leakage — so a future engineer cannot repeat them.

## Prerequisites

- Chapters 01, 06, 07 of this module.
- Completed exercise-05 (you have a small dataset slice to publish) or a slice from exercise-06.
- A Hugging Face account; the `huggingface_hub` CLI configured; a token with write access.
- A GitHub (or equivalent) repo for the CI job.
- Python 3.10+; `lerobot`, `datasets`, `huggingface_hub`.
- W&B project `robotics-ml-mod-106`.

## Problem statement

### Part A — Produce a LeRobet-schema dataset

1. Start from your exercise-05 (or exercise-06) slice. Confirm it conforms to the chapter-07 schema:
   - Required features: `observation.state`, `observation.images.<cam>`, `action`, `episode_index`, `frame_index`, `timestamp`, `next.done`, `next.reward`, `task_index`.
   - Required dataset-level files: `info.json`, `stats.json`, `episodes.jsonl`, `tasks.jsonl`.
   - Robotics-ML extensions: `episodes_meta.jsonl` (with operator IDs, rig IDs), `slo_report.json`, `ioa_report.json`.
2. If any field is missing, patch the converter; **do not** publish a malformed dataset.

### Part B — Write the Datasheet

3. Produce `dataset_card.md` using chapter 07's template — all seven Gebru et al. sections + the robotics-ML extensions (SLO pass, IOA, operator pool, camera calibration, firmware, failure-mode coverage).
4. Every field is filled with a concrete answer, not "TBD." Fields you genuinely do not know become `<unknown — ...>`.

### Part C — Publish to Hugging Face Hub

5. Create a private (or gated) HF repo `<your-org>/<dataset>_v0_1_0`.
6. Push the dataset with `huggingface_hub`:
   - Commit the LeRobot files.
   - Commit the `dataset_card.md`, `slo_report.json`, `ioa_report.json`.
   - Tag the commit `v0.1.0`.
   - Do *not* leave `main` as the production pointer; the release is the tag.

### Part D — Build the CI gate

7. In a companion GitHub repo (or equivalent), author CI jobs that:
   - **Lint the training config.** Fail if any training config references `revision="main"` (or any branch pointer). Pass only if the revision is a semver tag or a commit SHA.
   - **Validate the dataset schema.** Clone the published dataset; assert that the chapter-07 required features exist and that `info.json` matches the actual shape.
   - **Recompute stats on a random shard.** Assert that `stats.json` matches the data within a small tolerance.
   - **Datasheet-section-lint.** Parse `dataset_card.md`; assert that each of the seven Gebru et al. sections and the robotics-ML extensions are present and non-empty.
   - **Privacy scan.** Run a face-detection pass (any pre-trained open model is fine) on 1 % of sampled frames; emit a count. Fail if the count exceeds a threshold *and* the Datasheet's section-6 does not acknowledge the PII risk and the mitigation.
8. Commit the CI workflow; make at least one PR that intentionally violates one of the checks and see it fail.

### Part E — Produce the training-config pin

9. Author a `train_config.yaml` (or equivalent) that:
   - Loads the dataset at the tagged revision (not `main`).
   - Carries the chapter-07 provenance keys as fields that W&B will pick up.
   - Pins the policy class, hyperparameters, and visual-encoder choice.
10. Run a small training job (e.g. a 10 k-step BC run) against the pinned dataset; verify every provenance key appears in the W&B run.

### Part F — Report

11. Produce `REPORT.md`:
    - Dataset repo URL + tagged revision.
    - CI job URLs + evidence of each gate being enforced (a failing PR is proof of enforcement).
    - `train_config.yaml` committed; W&B URL of the training run.
    - A screenshot of the W&B run's provenance panel.
    - One-paragraph discussion of which chapter-07 bugs your CI actually prevents vs which still require human review.

## Requirements

- Dataset published at a tagged revision; Datasheet fully filled in.
- Four CI gates implemented and enforced: config-revision lint, schema validation, stats-recompute, Datasheet-section-lint. Privacy scan optional unless the dataset has images.
- One intentionally-failing PR per gate committed as evidence.
- Training config pinned to the tagged revision; W&B run carries the provenance.
- `REPORT.md` with every element above.

## Starter guidance

- Hugging Face Hub's revision model is git-based — tags, commits, branches all exist. The staff standard is *tags or commit SHAs only in production configs*; branches are for in-flight work.
- The Datasheet-section-lint is best done as a regex pass per section header — it is a readability check, not a semantic check. Treat it as the "did the author write anything?" gate.
- The stats-recompute CI step runs on a random shard — one shard is enough; recomputing the whole dataset's stats is expensive and defeats the point of `stats.json` being a release artefact.
- The privacy scan can be heavy on CPU. In CI, limit it to 1 % of frames and cache the result between runs.
- A common trap: leaving the HF repo as `private` with no collaborators while the CI job uses a service-account token. Rotate CI tokens on the same cadence as production.

## Acceptance criteria

- [ ] Dataset published to HF Hub at `v0.1.0`; Datasheet fully filled in.
- [ ] CI gates implemented for: branch-pointer revision, schema, stats, Datasheet, (optional) privacy scan.
- [ ] One intentionally-failing PR per gate shown as evidence.
- [ ] `train_config.yaml` pinned; small training run with provenance keys logged to W&B.
- [ ] `REPORT.md` with all elements above.

## Stretch goals

- **DVC-equivalent track.** Also publish the dataset to a private S3 bucket using DVC (or `huggingface_hub`'s private repo + content-hash layer). Document the *identical* access pattern the training config supports via either backend.
- **Dataset-release automation.** Build a `make release` target that (a) runs stats recompute, (b) regenerates `info.json`, (c) lints the Datasheet, (d) commits + tags + pushes. Treat the release as a one-command operation.
- **Multi-version rollback drill.** Publish `v0.2.0` with intentionally-broken stats. Confirm that your training config, pinned to `v0.1.0`, continues to produce the same W&B provenance hash. Reproducibility across versions is the chapter-07 claim.
- **Cross-team Datasheet audit.** Pick two published public LeRobet datasets; audit their Datasheets against chapter 07's extensions; file one-page feedback notes per dataset.
- **Schema-change migration.** Bump the schema (e.g. add a `language_instruction` field); publish a migration tool that converts an existing `v0.1.0` dataset to the new `v0.2.0` schema; demonstrate that the CI job accepts both.
