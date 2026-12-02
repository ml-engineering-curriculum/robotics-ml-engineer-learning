# LeRobot + Hugging Face Hub Dataset Versioning, and Datasheets for Datasets

## Motivation

Chapter 06 shipped the demonstration-collection program. The adjudicated releases from that program have to live somewhere, with a schema the training code can trust, a version hash the eval contract can cite, and a provenance record that survives the next six months of engineering changes. Over 2023–2026 the **LeRobot** framework (Hugging Face) emerged as the shared substrate the open-source robotics community coalesced around — a standard dataset schema (`LeRobotDataset`), standard policy classes, and a Hugging Face Hub distribution surface. This chapter adopts LeRobot + HF Hub as the organisation's reference, defines the DVC-equivalent pattern for private corpora, and formalises the **Datasheet-for-Datasets** slice every production demonstration dataset ships with.

The chapter is prescriptive: these are the engineering standards the staff engineer defends in review, and the ones that keep a two-year-old training run reproducible.

## Learning objectives

- Author a **`LeRobotDataset`-compatible** demonstration corpus — schema fields, shard layout, stats payload, and the `repo_id + revision` pinning convention.
- Publish and consume datasets via **Hugging Face Hub** — the organisation account, release workflow, access-control pattern, and the alternative (DVC on object storage) for private corpora.
- Ship **Datasheets for Datasets** (Gebru et al. 2021) slices as a required artefact alongside every production dataset.
- Pin the **provenance contract** — the eight-plus provenance keys every training run on a demonstration dataset carries.
- Diagnose the **four dataset-versioning failure modes** — unpinned revision pointers, stats-recomputation drift, operator-privacy leaks via raw video, and cross-rig schema mismatches that pass basic validation.

## Reading pointers

- HuggingFace. [`lerobot` GitHub](https://github.com/huggingface/lerobot). The reference framework.
- HuggingFace. [`lerobot` docs](https://huggingface.co/docs/lerobot). Dataset schema, policy classes, training entry-points.
- HuggingFace. [`datasets` library](https://huggingface.co/docs/datasets). The underlying dataset format.
- HuggingFace. [Hub documentation — datasets](https://huggingface.co/docs/hub/datasets). Permissions, revisions, LFS, gated access.
- Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III, Kate Crawford. *Datasheets for Datasets*. CACM 64(12), 2021. [arXiv:1803.09010](https://arxiv.org/abs/1803.09010). The Datasheet template.
- Open X-Embodiment Collaboration. *Open X-Embodiment: Robotic Learning Datasets and RT-X Models*. 2023. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864). Cross-embodiment reference the LeRobot schema is designed to compose with.
- Iterative / DVC project. [dvc.org](https://dvc.org/). The DVC-equivalent recipe pointer.
- Chapter 06 — teleop and adjudication (the upstream edge).
- Chapter 09 — the IL-recipe standard (the downstream edge that cites the dataset Datasheet).

## The `LeRobotDataset` schema — what every release conforms to

A LeRobot dataset is a **Hugging Face `Dataset`** with a specific layout and metadata contract. The schema below is the subset the organisation standardises on.

### Required features

Each row (step) must contain:

| Feature | dtype | Description |
|---|---|---|
| `observation.state` | `Sequence(Value('float32'))` | Proprioceptive state (joints, base-vel, etc.) |
| `observation.images.<cam>` | `Image()` or `VideoFrame()` | One field per camera; multiple cameras supported |
| `action` | `Sequence(Value('float32'))` | Target action (same frame as applied on robot) |
| `episode_index` | `Value('int64')` | Monotonically-increasing episode id |
| `frame_index` | `Value('int64')` | Zero-indexed per-episode step counter |
| `timestamp` | `Value('float32')` | Seconds from episode start |
| `next.done` | `Value('bool')` | Whether this frame ends an episode |
| `next.reward` | `Value('float32')` | Optional; reward from a scripted / adjudicated signal |
| `task_index` | `Value('int64')` | Index into the dataset's `tasks` table |

### Required metadata (dataset-level)

- `info.json` — fps, number of episodes, number of frames, chunks/shards layout, robot type, codec of videos.
- `stats.json` — per-feature normalisation stats (mean, std, min, max, q01, q99). **The training loop reads from this file, not recomputed.**
- `episodes.jsonl` — one row per episode: `episode_index`, `tasks` (list of task-ids this episode touches), `length`.
- `tasks.jsonl` — one row per task label: `task_index`, `task` (string instruction).

### Optional but recommended (this module makes them required for production)

- `episodes_meta.jsonl` — per-episode extensions: `operator_id`, `rig_id`, `adjudicator_id`, `success`, `anomalies`, `initial_condition_seed`, `firmware_version`.
- `dataset_card.md` — the Datasheet (below) as a committed markdown file.
- `slo_report.json` — the rig-SLO pass certificate from chapter 06.
- `ioa_report.json` — the IOA metric from chapter 06.

### The shard layout

- Videos (per camera) stored under `videos/chunk-NNN/<camera>/episode_MMMMMM.mp4` with ffmpeg-encoded H.264 / AV1.
- Non-video data (state, action, timestamps, indices) stored as Parquet shards under `data/chunk-NNN/episode_MMMMMM.parquet`.
- Shard boundary: ~1 000 episodes per chunk; keeps HF Hub LFS happy.

### A minimal creation sketch

```python
from lerobot.datasets.lerobot_dataset import LeRobotDataset

ds = LeRobotDataset.create(
    repo_id="robotics-ml/panda_warehouse_pick_v0_4",
    fps=30,
    features={
        "observation.state":        {"dtype": "float32", "shape": (7,)},
        "observation.images.wrist": {"dtype": "video",  "shape": (3, 480, 640), "names": ["c","h","w"]},
        "observation.images.front": {"dtype": "video",  "shape": (3, 480, 640), "names": ["c","h","w"]},
        "action":                   {"dtype": "float32", "shape": (7,)},
    },
    robot_type="panda",
)

for episode in adjudicated_batches:
    for step in episode.steps:
        ds.add_frame({
            "observation.state":        step.state,
            "observation.images.wrist": step.images.wrist,
            "observation.images.front": step.images.front,
            "action":                   step.action,
            "task":                     episode.task,
        })
    ds.save_episode()
ds.consolidate()
```

`consolidate()` writes the shard layout, recomputes `stats.json`, and emits `info.json`. The Datasheet, SLO report, and IOA report are added after this step as separate files committed to the same repo.

## Hugging Face Hub as the distribution surface

The **`repo_id + revision`** pair is the dataset's identity.

### `repo_id`

- `<org>/<dataset_name>` — one HF organisation per robotics-ML team (not per project).
- Dataset name encodes the robot family and the task class — e.g. `panda_warehouse_pick`, `aloha_fold_laundry_bimanual`, `umi_cup_arrangement`.
- Version suffixes (`_v0_4`) are **not** part of the repo_id; versions are expressed via `revision`.

### `revision`

- A **git tag or commit SHA** on the HF repo. Never a branch pointer like `main` in production loads.
- Semantic version tags: `v0.4.1`. One per adjudicated release.
- The training config references `revision="v0.4.1"`; CI blocks training configs that reference a branch pointer.

### Access control

- **Public** — datasets the organisation publishes to the open community (rare).
- **Gated** — public visibility of the dataset card, approval required to download. The default for pre-commercial releases.
- **Private** — organisation-internal only. Most production datasets.
- Per-user access via Hugging Face tokens; the training image rotates tokens weekly.

### Release workflow

```
adjudicator-promoted batch
       |
       v
  datasheet draft + SLO report + IOA report
       |
       v
  create or append to dataset  (LeRobotDataset)
       |
       v
  commit to private branch
       |
       v
  CI: schema validation + privacy scan + stats recompute
       |
       v
  dataset-owner review + sign-off
       |
       v
  git tag vX.Y.Z on main; promote to `latest` alias
       |
       v
  training pipelines consuming the dataset update their revision
  (never auto-updated; the training config is a reviewed PR)
```

### The DVC-equivalent recipe (for datasets that cannot leave the private cluster)

Some datasets cannot be stored on HF Hub — regulated customer data, body-cam footage, in-cab images. For these, the equivalent recipe is:

- **Storage.** S3-compatible object store with versioning enabled; one bucket per organisation.
- **Metadata.** The same `info.json`, `stats.json`, `episodes.jsonl`, `tasks.jsonl`, Datasheet, SLO report, IOA report — stored next to the data.
- **Version pin.** **DVC** (`.dvc` files in a git repo point to object-store objects by content hash) or a thin equivalent — the content hash of the dataset is the version pin.
- **Access control.** IAM on the bucket; dataset-owner-mediated tokens; audit log on every pull.

The staff standard: *every dataset — public or private — has a `repo_id`-equivalent and a `revision`-equivalent. The training config pins both.* The content-hash DVC pattern is the version pin for private corpora; the HF Hub revision is the version pin for shared corpora.

## Datasheets for Datasets — the required slice

Gebru et al.'s 2021 CACM paper introduced the Datasheet as the dataset-provenance analogue of a hardware datasheet. For robotics IL, the Datasheet is the one place a future engineer looks to understand what the dataset *is* before they train on it. **Every production demonstration corpus ships with a Datasheet.**

### The slice this module requires

The full Gebru et al. Datasheet has seven sections; the staff standard requires at least the following fields, filled in with concrete answers (not left as "TBD"):

```markdown
# Datasheet — <dataset-repo-id> @ <revision>

## 1. Motivation
- For what purpose was the dataset created?
- Who created the dataset and who funded the creation?
- Linked project / task.

## 2. Composition
- What do the instances represent? (One row = one demonstration step on <robot>.)
- How many instances are there? Episodes? Total frames?
- What data does each instance consist of? (Observations, action, timestamps, operator_id, …)
- Is any information missing? Why?
- Are relationships between instances explicit? (Episodes group frames; tasks group episodes.)

## 3. Collection process
- How was the data acquired? (Rig make and model, teleop interface, sampling rate.)
- Who collected the data? (Operator pool size, rotation policy, training protocol.)
- Timeframe of collection.
- IRB / ethics review status, if any.
- Operator consent / compensation.

## 4. Preprocessing / cleaning / labelling
- What preprocessing was done? (Timestamp alignment; video re-encoding; action normalisation stats.)
- Was the raw data saved separately?
- Who adjudicated and under what rubric?

## 5. Uses
- What uses is this dataset recommended for? (IL training for task family X on robot Y.)
- What uses is it *not* recommended for? (Cross-embodiment training; language-only tasks; etc.)
- Are there risks of misuse?

## 6. Distribution
- Who holds the license and what are its terms?
- Are there export-control considerations?
- Is PII present? (Operator faces on wrist-cam footage; voice annotations. If yes, mitigation.)

## 7. Maintenance
- Who is the dataset owner?
- When was it last updated? What is the review cadence?
- How are errata raised? (A specific issue-tracker URL.)
- When will the dataset be retired?

## 8. Robotics-ML extensions (this module)
- **Rig-quality SLO pass:** <slo_report.json> hash; status.
- **IOA report:** <ioa_report.json> hash; metric; threshold.
- **Operator pool:** N operators; no operator > 20 % of episodes (yes/no; if no, which).
- **Camera calibration:** per-camera intrinsics + extrinsics committed; hash.
- **Firmware version(s):** list; which episodes were on which firmware.
- **Known failure modes represented:** list of catalogue entries this dataset is meant to address.
- **Known failure modes NOT represented:** list — downstream policies will inherit these gaps.
```

The "robotics-ML extensions" slice is the staff-level ask on top of the Gebru et al. template. **A dataset without the extensions is not promotable.**

## The provenance contract — what every training run carries

Mod-105 chapter 05 defined eight provenance keys for simulation training runs. Demonstration-dataset-driven IL training extends the list:

```
- code_sha                 # the exact git commit of the training code
- asset_sha                # robot URDF / USD + config hash
- sim_version              # the simulator version used for eval (mod-105)
- dr_config_hash           # the DR config (mod-105 ch 02)
- sysid_file_hash          # sysID artefact (mod-105 ch 03)
- task_id                  # the eval-contract task identifier
- seed                     # training seed
- container_digest         # the training-image digest

# ----- IL extensions (this module) -----
- dataset_repo_id          # LeRobot repo_id
- dataset_revision         # LeRobot revision pin (tag or commit)
- datasheet_hash           # sha256 of the Datasheet markdown
- slo_report_hash          # sha256 of slo_report.json
- ioa_report_hash          # sha256 of ioa_report.json
- policy_class             # ACT / Diffusion Policy / BC / …
- policy_config_hash       # training-hyperparameters YAML hash
- visual_encoder_id        # visual encoder (chapter 08's grid)
```

Every W&B / MLflow run tags all of the above. The eval contract from mod-105 ch 07 accepts no checkpoint without them.

## Common bugs the engineer debugs quarterly

- **"Two engineers point at `main`; they train on different data."** Branch-pointer revision. CI must block any training config that references a branch instead of a tag or commit SHA.
- **"Stats drift between training runs."** Someone re-ran `stats.json` with a different subset of episodes. Fix: `consolidate()` runs *once* per dataset version and the resulting `stats.json` is never regenerated — downstream consumers read it, they do not compute it.
- **"Trained a policy on a mixed dataset — some episodes were pre-alignment-fix, some post."** Two releases got merged without bumping the revision. Fix: a dataset release is monotonic; appending demonstrations bumps the version.
- **"Dataset passed CI but is unusable."** CI validated schema but not stats-vs-data consistency. Fix: CI must also assert that `stats.json` matches the data (e.g. recompute on a random shard and compare).
- **"Privacy complaint — operator face visible in wrist-cam frames."** Datasheet did not surface the PII risk; privacy scan was skipped. Fix: CI runs a face-detection pass on sampled frames and blocks publication if positive hits exceed a threshold; Datasheet section 6 is a required field.
- **"ALOHA v1 and ALOHA 2 datasets merged — policy drifts systematically."** Cross-rig schema mismatch (gearbox ratio, joint offset). Fix: the `episodes_meta.firmware_version` and rig_id fields must be inspected before merging; cross-rig merges require explicit calibration alignment and a Datasheet update.
- **"HF Hub dataset renamed; old training configs 404 on download."** Renames are forbidden; if a dataset must be renamed, create a new repo and leave the old one up with a README pointer. The DVC-equivalent for private corpora should treat the content hash as the identity, not the name.

## Interaction with other modules

- **Chapter 06 (upstream).** Produces the adjudicated batches and the SLO + IOA reports. This chapter formalises how those batches become a signed, versioned dataset.
- **Chapters 02–05 (consumers).** Every IL recipe in this module reads a `LeRobotDataset` with a pinned `revision`. The training config references the revision, not a branch.
- **Mod-105 ch 07 (sim-to-real eval contract).** The eval contract cites the `dataset_repo_id + dataset_revision + datasheet_hash` as part of the training-distribution block.
- **Mod-108 (VLA fine-tuning).** VLAs are pre-trained on large corpora (DROID, Open X-Embodiment, BridgeData, RoboSet) and fine-tuned on in-house datasets. All consume the LeRobot schema.
- **`fine-tuning-engineer` peer (level 30).** Receives the pre-trained IL head + dataset identity; their PEFT / DPO loop cites the same provenance keys.
- **`ai-infra-security-learning` peer.** Audits the Datasheet section 6 (distribution, PII, consent). Chapter 08 (CV-peer overlap, in this module) further pins the privacy-scan requirements on visual datasets.

## Summary

- **LeRobot's `LeRobotDataset` is the reference schema.** Required features (`observation.state`, `observation.images.<cam>`, `action`, episode / frame indices, timestamps); required metadata (`info.json`, `stats.json`, `episodes.jsonl`, `tasks.jsonl`); mandatory extensions (`episodes_meta.jsonl`, Datasheet, SLO report, IOA report).
- **Hugging Face Hub** is the distribution surface for shared datasets. `repo_id + revision` is the identity; branch pointers are forbidden in production. **DVC-on-object-storage** is the private-corpus equivalent; content hash is the revision pin.
- **Datasheets for Datasets** (Gebru et al.) is required for every production dataset, with the module's robotics-ML extensions (SLO pass, IOA, operator pool, firmware, failure-mode coverage).
- **The provenance contract** extends mod-105's eight keys with seven IL-specific ones; every training run on a demonstration dataset carries all of them.
- Common bugs are **branch-pointer revisions**, **stats drift**, **version regression under merge**, **cross-rig schema mismatches**, and **PII leaks via video**. CI gates block the ones that have deterministic signatures; the Datasheet gates the rest at human review.

Chapter 08 pins the **visual-encoder standard** — DINOv2 / SigLIP / R3M / VIP / Voltron / MVP — the layer every visuomotor IL policy from chapters 03–05 consumes, and the co-authored artefact with the computer-vision peer.
