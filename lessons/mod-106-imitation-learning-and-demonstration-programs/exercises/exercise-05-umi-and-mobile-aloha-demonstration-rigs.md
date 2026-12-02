# exercise-05: UMI and Mobile ALOHA Demonstration Rigs

**Estimated effort:** 3 hours

## Objective

Walk through the **UMI (Universal Manipulation Interface)** and **Mobile ALOHA** demonstration-collection rigs from chapter 06 as a *design-review simulation*. You will produce (a) a rig-standards specification for each of the two rigs, (b) a 30-minute-plus demonstration-collection session on at least one rig (real or sim-substituted), (c) a rig-SLO pass certificate, and (d) an IOA report across at least two "operators" (your two hands, two teammates, or two sim-scripted experts seeded differently).

The exercise is deliberately about **the program around the data**, not about training a policy on it. The point is to internalise the rig-side discipline that chapters 06 and 07 require before any IL training is defensible.

## Prerequisites

- Chapters 01, 05, 06, 07 of this module.
- A workstation with Python 3.10+; no GPU required for this exercise.
- Either (a) access to an ALOHA-class rig / Mobile ALOHA / UMI stick-gripper, or (b) the LeRobot ALOHA simulation + a hand-built UMI-emulator (a webcam + a stick + a manual annotation UI).
- A Hugging Face account (for publishing the dataset slice).
- W&B project `robotics-ml-mod-106`.

## Problem statement

### Part A — Author the rig-standards specification

1. Write `rig_standards/aloha_mobile_v1.md` covering:
   - Hardware (arms, base, cameras, teleop interface).
   - Observation-latency budget (chapter 06 numbers).
   - Timestamp-alignment budget.
   - Camera-calibration cadence.
   - Operator-telemetry schema (what fields are logged).
2. Write `rig_standards/umi_v1.md` covering:
   - Stick-gripper hardware (parallel-jaw, GoPro-class camera, markers for SLAM).
   - In-the-wild collection protocol.
   - SLAM-retargeting pipeline (open-source packages; licences).
   - Observation-latency and timestamp-alignment handling given the asynchronous nature of in-the-wild collection.
3. Both specs reference the chapter-07 Datasheet template as the downstream artefact.

### Part B — Collect a demonstration session

4. Pick one rig (or the sim substitute). Pick one short task:
   - Mobile ALOHA: "approach a table, pick a cube, retract."
   - UMI: "arrange three objects on a shelf."
   - ALOHA sim: "transfer cube between arms."
5. Record at least 30 episodes with two "operators." If working alone, use two seeds for the scripted expert or alternate hands on the leaders.
6. Log per-episode metadata: operator ID, start/end timestamps, success flag, anomalies.

### Part C — Rig-SLO pass certificate

7. For each episode, compute:
   - Mean and max observation-to-disk latency per camera.
   - Clock-skew between cameras (or clock + arm, if separate boards).
   - Any dropped frames.
8. Produce `slo_report.json` with the chapter-06 threshold checks; a pass requires:
   - Mean camera latency ≤ 50 ms, max ≤ 100 ms.
   - Clock skew ≤ 1 ms.
   - Dropped frames = 0 (or documented, with each drop causing episode rejection).

### Part D — Inter-operator agreement (IOA)

9. Identify 3 standardised initial conditions. Record 3 demos per operator per initial condition.
10. Compute **replicated-trajectory IOA** on each initial condition — pairwise DTW distance between operator trajectories, normalise, and average.
11. Alternative/complement: identify 1–2 categorical decision points in the task ("which object first?") and compute **Fleiss' κ** across operators.
12. Produce `ioa_report.json` with the metric, the by-operator breakdown, and the threshold check (≥ 0.75 DTW-IOA or ≥ 0.6 Fleiss' κ).

### Part E — Dataset release

13. Promote the collected episodes to a `LeRobotDataset` (chapter 07) — pin schema, write `info.json`, `stats.json`, `episodes.jsonl`, `tasks.jsonl`, `episodes_meta.jsonl` (with the operator IDs).
14. Attach the rig-standards spec, the SLO report, and the IOA report as repo-level files.
15. Produce the Datasheet (chapter 07's extensions) as `dataset_card.md`.
16. Publish to the HF Hub (gated or private) at a tagged revision `v0.1.0`.

### Part F — Report

17. Produce `REPORT.md`:
    - Rig picked; operator setup.
    - Rig-standards spec summary (link to the full docs).
    - SLO pass table.
    - IOA metric and discussion.
    - Dataset repo_id + revision.
    - What you'd change about the rig if you had a second week.

## Requirements

- Two rig-standards specs committed (ALOHA Mobile, UMI).
- At least 30 recorded episodes across two operators.
- `slo_report.json` with every threshold check populated.
- `ioa_report.json` with a quantitative metric and a pass/fail against the chapter-06 threshold.
- Dataset published at `repo_id/vX.Y.Z`; Datasheet attached.
- `REPORT.md` with every element above.

## Starter guidance

- The UMI retargeting pipeline is non-trivial; if you do not have the time budget, the exercise accepts a UMI-emulator (manual annotation of 6-DoF poses from webcam frames) that produces the same schema.
- Be honest about the SLO numbers. If your laptop's wallclock-NTP drift makes clock-skew ≥ 1 ms, document it. The point is the measurement discipline.
- IOA with only yourself is possible — switch hands, switch seats, add artificial constraints. Two seeds of a scripted expert are the cheapest proxy.
- A common trap: computing IOA on raw actions without aligning timing first. DTW normalises for time; use DTW, not L2.
- The Datasheet is the deliverable most engineers skimp on. Fill in every section; the "Robotics-ML extensions" section is non-negotiable.

## Acceptance criteria

- [ ] `rig_standards/aloha_mobile_v1.md` and `rig_standards/umi_v1.md` committed.
- [ ] ≥ 30 episodes recorded across ≥ 2 operators.
- [ ] `slo_report.json` with pass/fail per threshold.
- [ ] `ioa_report.json` with quantitative metric and threshold check.
- [ ] HF-hosted `LeRobotDataset` at `v0.1.0`; Datasheet attached; schema valid.
- [ ] `REPORT.md` with all elements above.

## Stretch goals

- **Full UMI pipeline.** Reproduce the UMI SLAM + retargeting pipeline end-to-end; ingest in-the-wild GoPro footage; convert to joint-space actions for a target robot. Compare against a workstation-only emulator.
- **Mobile ALOHA co-training with ALOHA data.** Record 30 mobile demos; combine with a public ALOHA fixed-base dataset; run the exercise-02 ACT training with the chapter-05 co-training mask. Compare success rates.
- **Audit another team's dataset.** Pick a public dataset on HF Hub and run your SLO/IOA checks against it. Report findings; where does it fall short of the chapter-07 standards?
- **Failure-mode catalogue draft.** Every rejected episode becomes a candidate catalogue entry; cluster them into 3–5 named buckets; file the catalogue document from chapter 06.
- **Datasheet CI.** Write a GitHub Action that lints a committed Datasheet markdown for the chapter-07 required sections; integrate it into the dataset-release workflow.
