# exercise-06: DROID / BridgeData / RoboSet Dataset Ingest

**Estimated effort:** 3 hours

## Objective

Ingest a slice of each of the three major public demonstration corpora — **DROID**, **BridgeData V2**, and **RoboSet** — into a unified **LeRobot**-compatible schema, defend the licence + cross-rig-merge decisions, and produce the Datasheet additions for each slice. Along the way you will discover the practical frictions chapter 07 warns about: schema mismatches, missing metadata, licence terms that gate redistribution, and the "merged datasets degrade the policy" failure mode.

The exercise is simultaneously (a) a hands-on data-engineering drill and (b) a licence-compliance drill.

## Prerequisites

- Chapters 01, 06, 07 of this module.
- A Linux workstation with ~200 GB free disk for raw dataset slices.
- Python 3.10+; `lerobot`, `datasets`, and the respective dataset projects' tooling.
- A Hugging Face account; tokens for gated datasets if applicable.
- (Optional) An S3-compatible object store if you want to exercise the DVC-equivalent recipe.
- W&B project `robotics-ml-mod-106`.

## Problem statement

### Part A — Download a slice of each corpus

1. **DROID.** Download a 500–1000-episode slice (filter by one lab contributor to keep the slice homogeneous). Follow the DROID project's download script; keep the scene-metadata CSVs.
2. **BridgeData V2.** Download the full "flatten a cloth" or "cucumber in a pot" task slice (~1000–2000 trajectories).
3. **RoboSet.** Download one skill (e.g. "slide object") from the RoboSet project page — ~500 episodes.
4. Record the total disk footprint and the download time; the engineering overhead of ingest matters.

### Part B — Translate each slice into `LeRobotDataset` schema

5. For each corpus, write a converter script that outputs a `LeRobotDataset` conforming to chapter 07's schema:
   - `observation.state`, `observation.images.<cam>`, `action`, per step.
   - `episode_index`, `frame_index`, `timestamp`.
   - `tasks.jsonl` with the task string(s).
   - `episodes_meta.jsonl` with the native metadata the corpus exposes (operator or contributor, rig, firmware, language instruction).
6. Compute `stats.json` once per converted slice; **do not recompute** across corpora.

### Part C — Produce the licence + cross-rig-merge decision

7. For each slice, write `licence_decision.md`:
   - Licence of record (CC-BY, MIT, custom, etc.).
   - Any data-redistribution constraints.
   - Whether the slice can be included in a merged training corpus.
   - Whether the slice requires attribution; whether derivative models can be released.
8. Produce `merge_decision.md`:
   - Can the three slices be merged into one training corpus? Document rig mismatches (robot type, control rate, action dimension, camera count).
   - If merged, document the harmonisation steps required (action rescaling, camera subset selection, firmware tag).
   - If not merged, explain which pair is safe to merge and why.
9. The decision must be honest. The three corpora have *different* rigs and licences; a staff engineer does not merge them lightly.

### Part D — Datasheet for each slice

10. Produce `datasheet_droid_slice.md`, `datasheet_bridgedata_v2_slice.md`, `datasheet_roboset_slice.md` following chapter 07's template.
11. Each Datasheet must include the robotics-ML extensions (SLO pass if derivable, operator pool, firmware, failure-mode coverage).
12. Where the source corpus does not expose a field, write `<unknown — upstream metadata does not expose this>` rather than guessing.

### Part E — Publish and link

13. Publish each slice to the HF Hub under `<your-org>/<corpus>_slice_v0_1_0` (gated or private, depending on the upstream licence).
14. Attach all three Datasheets and the licence/merge decisions to each repo.
15. Produce `REPORT.md`:
    - Slice sizes and the total disk footprint.
    - The harmonisation table: which fields map where.
    - The licence decisions (summary).
    - The merge decision (summary).
    - Three Datasheet links.
    - One-paragraph discussion of the single biggest friction you hit during ingest; what would you fix if you were designing a cross-corpus schema from scratch?

## Requirements

- Three slices downloaded and converted to LeRobet schema.
- Three Datasheets filled in with the chapter-07 extensions.
- `licence_decision.md` and `merge_decision.md` committed; both are honest about constraints.
- All three slices published to HF Hub at tagged revisions.
- `REPORT.md` with every element above.

## Starter guidance

- DROID's size is substantial; for the exercise, 500–1000 episodes is enough to exercise the schema mapping without blowing the disk budget.
- BridgeData V2 ships with a fairly direct TFRecord-style schema; the conversion to LeRobot is one script.
- RoboSet is multi-task and multi-rig; pick a single-skill slice to keep the schema uniform.
- The LeRobot team ships converter utilities under `lerobot.datasets.push_dataset_to_hub` — check if your corpus is already supported before writing from scratch.
- Watch for **action-space mismatches**: DROID is 6-DoF end-effector (Franka); BridgeData is 7-DoF joint (WidowX-class); RoboSet varies. Harmonisation requires an explicit decision, not a shortcut.
- Store raw files separately from the converted LeRobot output — the original schema is the ground truth; the LeRobot output is the derivative.

## Acceptance criteria

- [ ] Three slices downloaded + converted + published at tagged revisions.
- [ ] Three Datasheets filled in (Gebru et al. sections + robotics-ML extensions).
- [ ] `licence_decision.md` covers each slice; `merge_decision.md` is honest about constraints.
- [ ] `REPORT.md` with harmonisation table, licence summary, and the "friction paragraph."

## Stretch goals

- **Safe merged corpus.** Where the licences and the rig harmonisation allow, produce a merged `<org>/combined_slice_v0_1_0` dataset. Train a BC head on the merged corpus; evaluate on each source corpus's held-out slice. Report cross-corpus generalisation.
- **Open X-Embodiment adapter.** The Open X-Embodiment release ships 60+ datasets in a unified format. Pick one that is **not** in your three-slice set; produce the LeRobet-schema conversion; add it to your organisation's catalogue.
- **Privacy scan.** Run a face-detection pass on sampled frames of each slice; produce a redaction count. Chapter 07's chapter-6 (Datasheet) section 6 field.
- **Automated Datasheet generation.** Write a script that fills in a Datasheet-template markdown from the LeRobot `info.json` + `episodes_meta.jsonl`. Commit it; make it part of the slice publish workflow.
- **Cross-corpus anomaly audit.** Compute the per-feature statistics for each corpus; flag any axis where one corpus is more than 2× stddev from the others. Produce a one-page "cross-corpus audit."
