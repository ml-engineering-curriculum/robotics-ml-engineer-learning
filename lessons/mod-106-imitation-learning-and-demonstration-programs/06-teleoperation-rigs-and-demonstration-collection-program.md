# Teleoperation Rigs and the Demonstration-Collection Program

## Motivation

Every IL recipe in chapters 02–05 has the same upstream dependency: **a demonstration dataset recorded by a human operator on a rig.** The recipe's ceiling is the dataset's ceiling, and the dataset's ceiling is the collection program — the rig standards, the operator pool, the labelling conventions, the adjudication loop, the failure-mode-catalogue feedback. Teams that ship state-of-the-art IL models on mediocre demonstration programs have an invisible, expensive floor: every new task starts by rebuilding the pipeline instead of adding to it.

This chapter writes the collection program at staff altitude — the engineering standards the organisation adopts across teams, with **ALOHA / Mobile ALOHA**, **Universal Manipulation Interface (UMI)**, **DROID**, **BridgeData V2**, and **RoboSet** as the reference rigs and corpora. It does not re-derive the policy recipes (those were chapters 03–05); it writes the data program they consume.

## Learning objectives

- Compare the **five reference teleop rigs and corpora** — ALOHA, UMI, DROID, BridgeData V2, RoboSet — and pick the rig family per deployment.
- Ship **rig-quality SLOs** — observation-latency budget, action-to-observation timestamp alignment, camera calibration, operator telemetry — that every dataset must pass before adjudication.
- Ship **inter-operator agreement (IOA)** as the recurring quality metric; compute it, log it, and defend an acceptance threshold.
- Ship a **demonstration-adjudication program** — the review loop that filters, annotates, and promotes raw demos to the dataset of record.
- Ship a **failure-mode-catalogue loop** — the feedback from deployment failures back into targeted demo-collection sprints.
- Pin the **boundary to chapter 07** (dataset versioning) and **mod-112** (program leadership).

## Reading pointers

### Rig references

- Tony Z. Zhao et al. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (ALOHA). RSS 2023 (chapter 03).
- Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA*. CoRL 2024 (chapter 05).
- Cheng Chi, Zhenjia Xu, Chuer Pan, Eric Cousineau, Benjamin Burchfiel, Siyuan Feng, Russ Tedrake, Shuran Song. *Universal Manipulation Interface (UMI): In-The-Wild Robot Teaching Without In-The-Wild Robots*. RSS 2024. [arXiv:2402.10329](https://arxiv.org/abs/2402.10329). [umi-gripper.github.io](https://umi-gripper.github.io/).
- Alexander Khazatsky, Karl Pertsch, Suraj Nair, Ashwin Balakrishna, Sudeep Dasari, Siddharth Karamcheti, Soroush Nasiriany, Mohan Kumar Srirama, Lawrence Yunliang Chen, Kirsty Ellis, Peter David Fagan, et al. *DROID: A Large-Scale In-the-Wild Robot Manipulation Dataset*. RSS 2024. [arXiv:2403.12945](https://arxiv.org/abs/2403.12945). [droid-dataset.github.io](https://droid-dataset.github.io/).
- Homer Walke, Kevin Black, Abraham Lee, Mitsuhiko Nakamoto, Danny Driess, Ted Xiao, Chelsea Finn, Sergey Levine, et al. *BridgeData V2: A Dataset for Robot Learning at Scale*. CoRL 2023. [arXiv:2308.12952](https://arxiv.org/abs/2308.12952). [rail-berkeley.github.io/bridgedata](https://rail-berkeley.github.io/bridgedata/).
- Homanga Bharadhwaj, Jay Vakil, Mohit Sharma, Abhinav Gupta, Shubham Tulsiani, Vikash Kumar. *RoboAgent: Generalization and Efficiency in Robot Manipulation via Semantic Augmentations and Action Chunking* (RoboSet dataset). ICRA 2024. [arXiv:2309.01918](https://arxiv.org/abs/2309.01918). [robopen.github.io](https://robopen.github.io/).

### Program / methodology

- Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III, Kate Crawford. *Datasheets for Datasets*. CACM 64(12), 2021. [arXiv:1803.09010](https://arxiv.org/abs/1803.09010). (Chapter 07 picks this up as the mandatory Datasheet template.)
- Maya Cakmak, Leila Takayama. *Teaching People How to Teach Robots*. HRI 2014.
- Jacob Cohen. *A coefficient of agreement for nominal scales* (Cohen's κ). 1960. The agreement-coefficient reference.
- James S. Fleiss. *Measuring nominal scale agreement among many raters* (Fleiss' κ). Psychological Bulletin, 1971. The multi-rater generalisation.

## The five reference rigs — when to pick which

Each rig / corpus is a different point in the **operator-rig-is-the-robot** vs **operator-rig-is-not-the-robot** space, and each earns different task families.

### 1. ALOHA / Mobile ALOHA — leader–follower bimanual teleop

- **Rig.** 2× leader arms held by the operator; 2× follower arms on the robot (chapter 03). 4 cameras. ~50 Hz joint-space teleop.
- **Operator-rig-is-the-robot?** Yes — the leader is a physical replica of the follower.
- **Pros.** Low-latency bimanual; wrist cams; stable 14-DoF action space; large open-source body of work and reproducible training recipes (chapters 03 / 05).
- **Cons.** No end-effector force feedback; bimanual-only; tied to WidowX-class arms (ALOHA 2 is commercial grade).
- **Use for.** Fixed-base bimanual manipulation; fixed-base dexterous tasks (ALOHA Unleashed scale).
- **Datasets.** Per-team; public ALOHA / Mobile ALOHA / ALOHA Unleashed releases.

### 2. UMI — Universal Manipulation Interface

- **Rig.** A handheld stick-mounted gripper with a GoPro-class camera on top and a parallel-jaw at the tip. Operator holds the stick and performs the task **in-the-wild** — on tables, in cars, on counters — *without a robot present*. Post-collection, SLAM is run on the GoPro video to recover 6-DoF trajectories, which are then retargeted to a robot arm.
- **Operator-rig-is-the-robot?** No — the robot is absent at collection time.
- **Pros.** In-the-wild coverage; collect in the environment the robot will deploy in; no robot-time cost; scale across operators and locations cheaply.
- **Cons.** Dynamics gap (the gripper has no inertia model during collection; retargeting approximates); limited to parallel-jaw manipulation; demands a good SLAM pipeline for pose recovery.
- **Use for.** Diverse-environment demos; "deploy-where-you-collect" patterns; teams that cannot afford a large fleet of real robots for demos.
- **Dataset.** Published: a UMI "cup arrangement" and other task-specific datasets from the authors.

### 3. DROID — Distributed Robot Interaction Dataset

- **Rig.** Franka Panda arm + Oculus / Meta Quest VR controller teleop. 3 cameras (two stationary + one wrist). Collected by a consortium across 18 institutions, 564 scenes, 86 tasks, ~86 k episodes (as of the RSS 2024 release).
- **Operator-rig-is-the-robot?** The robot is present; operator teleoperates via VR with 6-DoF end-effector control.
- **Pros.** Massive scale; cross-institution scene diversity; standard hardware (Franka); public dataset with permissive licence; the target substrate for modern VLA pre-training (mod-108).
- **Cons.** Single-arm; VR teleop has some latency; task labels are variable quality across contributors.
- **Use for.** Pre-training VLAs; baseline for cross-scene generalisation research; single-arm Franka deployments.
- **Dataset.** DROID 1.0 released under CC-BY; integrates with Hugging Face.

### 4. BridgeData V2

- **Rig.** WidowX-class arm + VR teleop; ~60 k trajectories across 24 environments, 13 skills, collected at UC Berkeley. Predecessor to DROID in philosophy.
- **Operator-rig-is-the-robot?** Yes.
- **Pros.** Dense coverage on a small hardware class; language instructions per episode; open substrate for BridgeData-pretrained policies.
- **Cons.** Single arm; limited to the WidowX workspace; smaller than DROID.
- **Use for.** Fine-tuning policies for WidowX-family deployments; pre-training smaller IL policies; experimentation on scaled-IL recipes.
- **Dataset.** Public; integrates with LeRobot and Open X-Embodiment.

### 5. RoboSet

- **Rig.** A collaboration-collected dataset of ~98 k trajectories across 12 skills, 38 tasks, varied kitchen environments. Mix of teleop (xArm / Franka) and scripted data. India-based Robotic Agents team.
- **Operator-rig-is-the-robot?** Yes.
- **Pros.** Household-task focus; multi-skill composition; co-released with the RoboAgent paper's semantic-augmentation recipe.
- **Cons.** Smaller than DROID; task labels focused on kitchen tasks.
- **Use for.** Household-task fine-tuning; semantic-augmentation research; benchmarking across household task families.
- **Dataset.** Public via the RoboAgent project.

### Choosing a rig family

| Deployment context | First-choice rig |
|---|---|
| Fixed-base bimanual | **ALOHA / ALOHA 2** |
| Mobile bimanual | **Mobile ALOHA** |
| Single-arm, diverse environment, "deploy-where-you-collect" | **UMI** |
| Single-arm Franka at scale (VLA-aligned) | **DROID** |
| WidowX / BridgeData-compatible | **BridgeData V2** |
| Household / kitchen task family | **RoboSet** |

A staff engineer mixes: an ALOHA fleet for bimanual production; UMI for in-the-wild scouts; a DROID-pretrained backbone for cross-scene generalisation. The rig choice is a **portfolio** decision, not a single-task one.

## Rig-quality SLOs — what every dataset must pass

Before a dataset enters the adjudication queue, the rig must pass measurable quality SLOs. Datasets that fail SLOs silently poison downstream training; these numbers are the ones a staff engineer requires in review.

### Timestamp alignment

Each `(obs_t, action_t)` pair must have monotonically-increasing wall-clock timestamps with a **known** offset between the observation capture and the action command. For an ALOHA-class rig:

- Observation-capture to action-apply skew: **≤ 1 control period (~20 ms at 50 Hz)**; measured per rig.
- Observation-capture to disk-write skew: logged, not bounded (dataset loader back-computes the capture time from timestamps).
- Clocks on separate boards (camera, arm, base) synchronised with PTP / NTP; skew between clocks **≤ 1 ms**.

### Observation latency budget

- Camera → disk: ≤ 50 ms (one 50 Hz frame); any longer causes training/deploy skew.
- State → disk: ≤ 5 ms.
- Latency variance (jitter) ≤ 10 ms; above that, the IL policy learns to expect inconsistent timing.

### Camera calibration

- Per-camera intrinsics (focal length, principal point, distortion): calibrated weekly; stored with the dataset version (chapter 07's `camera_calib_hash`).
- Camera extrinsics (pose of each camera in the robot frame): calibrated on each rig (not shared across rigs); stored with the dataset.
- Deployment-rig calibration must match training-rig calibration to within 2 mm / 0.5° or the Datasheet flags a *hardware-config mismatch*.

### Operator telemetry

- Operator identifier logged per episode.
- Operator session start/end timestamps logged.
- Rig session ID logged (for multi-rig datasets).
- Episode-level metadata — task template, initial-condition seed, success label — logged by the rig software, not post-hoc annotated.

### What a failing rig looks like

The signs a rig is off-SLO (from quarterly audits):

- Operators report that "the robot feels laggy on Tuesdays" — a Tuesday-cron-job is stealing CPU from the control loop.
- Trained policies behave inconsistently across operators even after IOA looks fine — camera calibration drifted mid-week and the data is silently mis-aligned.
- IL policies deployed on "the same" rig behave differently — one rig is running a different firmware version and its action latency is 8 ms higher.

**The mod-112 program-leadership chapter formalises the audit cadence. Chapter 07's dataset-versioning convention requires the SLO-pass certificate to be attached as metadata.**

## Inter-operator agreement (IOA)

A dataset with 10 operators and no IOA metric is a dataset with 10 silently different policies pretending to be one. IOA is the metric that catches this.

### Computing IOA on a robotics dataset

Two canonical patterns:

1. **Replicated-trajectory IOA.** Pick a small set of standardised initial conditions. Every operator records demonstrations on each initial condition at least twice. For each initial condition, compute the pairwise **dynamic-time-warping (DTW) distance** between demo trajectories across operators. IOA is **1 − normalised-mean-DTW-distance**; a value near 1 means operators agree, near 0 means they diverge.

2. **Per-step action-divergence IOA.** Record demonstrations from multiple operators with a shared action-labelling convention at discrete decision points (e.g. "which object to pick first?"). Compute **Cohen's κ** (two raters) or **Fleiss' κ** (multi-rater) on the categorical labels at the decision points.

Thresholds (staff defaults):

- Replicated-trajectory IOA **≥ 0.75** on the standardised initial-condition set.
- Fleiss' κ **≥ 0.6** on categorical decision labels.

Below either threshold → the task definition is not sharp enough; return to task-design, not to data collection.

### The IOA loop

1. **Define the task.** Produce a one-page task spec: initial-state distribution, object set, success predicate, failure modes.
2. **Record calibration demos.** Every operator records `N ≥ 3` demos per initial condition.
3. **Compute IOA.** Report the number and the by-operator breakdown. If one operator is the outlier, retrain *that operator* on the task spec.
4. **Iterate task spec if IOA is persistently low.** The task spec is almost always the problem, not the operators.

IOA is computed **before** the scaled-IL collection begins, and recomputed quarterly. Mod-112 operationalises the cadence.

## The demonstration-adjudication program

Raw demos → dataset of record is a review loop. Three roles, three checkpoints.

### Role 1 — rig telemetry gate (automatic)

Every raw demo passes the rig-quality SLOs above or it is rejected at capture time. Rejection logs: "episode dropped — camera 3 frame skew 120 ms at timestamp T."

### Role 2 — adjudicator (per-episode human review)

A trained adjudicator watches the episode (sped up 4×) and tags:

- `success` / `failure` (ground-truth success label).
- `operator_drift_detected` (yes / no).
- `task_variant_executed` (if the task spec supports variants).
- `anomalies` — a short free-text field for "unusual" events.

Adjudication throughput is ~100 episodes per adjudicator per day. For a 25 k-episode dataset, that is ~250 adjudicator-days — a real cost.

### Role 3 — dataset owner (promotion to the dataset of record)

The dataset owner batches adjudicated episodes into a release. A release is a signed artefact (chapter 07's LeRobot convention):

- Monotonic version (`v0.4.1`).
- Datasheet filled in (see chapter 07).
- SLO-pass report attached.
- IOA computed and attached.
- Adjudicator summary attached (counts of success / drift / anomaly).

Only releases enter the training loop. Raw demos are never consumed directly.

### Adjudication tooling pointers

- Simple UI: a Jupyter notebook with a video widget and a tag-dropdown. Enough for small teams.
- Scaled UI: Label Studio or a custom rig-internal tool. Needed at the ALOHA Unleashed scale.
- Chapter 07's LeRobot visualiser is the minimum viable in-repo option.

## The failure-mode-catalogue loop

The catalogue is the feedback edge from deployment failures back into targeted data collection.

### The loop

```
                 deployment
                      |
                      v
              observed failure
                      |
                      v
    classify (automatic clustering + human review)
                      |
                      v
       +-----------------------------+
       | Failure-mode catalogue:     |
       |   "low-light grasp"         |
       |   "slip on wet surface"     |
       |   "object-category:cups"    |
       |   ...                       |
       +------------+----------------+
                    |
                    v
      targeted demo-collection sprint
                    |
                    v
    adjudicate -> dataset release vX.Y+1
                    |
                    v
             re-train -> re-deploy
```

### Classifying failures

Automatic clustering on failure videos (CLIP features + k-means or HDBSCAN) buckets by failure type; a human reviewer names each bucket. Buckets with ≥ 5 instances are promoted to the catalogue; singletons stay in "unclassified."

Each catalogue entry has:

- Name.
- Observable signature (what goes wrong on video).
- Hypothesised cause (which training-distribution axis is thin).
- Current deployment-failure rate.
- Linked targeted-collection task (if a sprint is active).

### Scheduling targeted collection

A failure-mode's targeted-collection sprint is a 1–2 week burst where operators collect 50–200 demos *specifically* on the failure's conditions. The dataset release that follows is tagged with the failure modes it is intended to address, so the next deployment's eval can confirm the fix landed.

### Keeping the catalogue honest

- **Every production incident writes to the catalogue.** Mod-111's incident-response gate requires this.
- **Quarterly review.** Mod-112's program-leadership cadence covers it.
- **Retire catalogue entries** when a failure mode has not been observed in two quarters; keeps the catalogue bounded.

## Common bugs the engineer debugs quarterly

- **"IL policy worked last month, is flaky this month."** Rig drift — a camera moved; a motor was replaced; a firmware update changed latency. Fix: the rig-SLO audit cadence and the IOA quarterly check should have caught this.
- **"Two teams merged their datasets and the combined policy is worse than either."** Rig mismatch — different control rate, action normalisation, or coordinate frame. Chapter 07's dataset Datasheet should flag it before training.
- **"Scaled-IL run plateaus despite adding more demos."** Catalogue not driving collection — the new demos cover the already-covered part of the distribution. Shift collection to the catalogue's open items.
- **"UMI retargeting produces jerky robot motion."** The in-the-wild trajectory has velocity peaks the robot's dynamics cannot follow. Smooth the retargeted trajectory with a time-scaling filter; UMI paper's appendix has the retargeting pipeline details.
- **"Operator pool IOA drops after an operator rotation."** New operators were on-boarded with a different task-spec draft. Re-run the IOA loop with the current spec; if κ stays low, the spec is ambiguous.
- **"DROID-pretrained policy performs poorly on our Franka."** Camera calibration mismatch between DROID's contributor rigs and the deployment rig. Fine-tune a small adapter head with ~100 on-rig demos and recalibrate the cameras to the DROID conventions.

## Summary

- **Five reference rigs**: ALOHA / Mobile ALOHA (bimanual, chapters 03 / 05), **UMI** (in-the-wild, stick-gripper + SLAM), **DROID** (scaled single-arm Franka + VR), **BridgeData V2** (WidowX + VR), **RoboSet** (household, multi-rig). A staff engineer runs a portfolio, not a single rig.
- **Rig-quality SLOs** — timestamp alignment ≤ 1 control period, observation latency bounded and low-jitter, camera calibration logged, operator telemetry recorded — are the automatic gate every dataset passes before human review.
- **Inter-operator agreement (IOA)** — replicated-trajectory DTW or Fleiss' κ on decision labels — is the recurring quality metric. **≥ 0.75** DTW-IOA or **≥ 0.6** Fleiss' κ is the acceptance floor; below it, iterate on the task spec, not on data collection.
- **Adjudication** is a three-role loop: rig telemetry gate → per-episode adjudicator → dataset owner promotes a signed release. Raw demos are never consumed directly.
- **Failure-mode-catalogue loop** — cluster deployment failures, promote to a named catalogue, schedule targeted-collection sprints — is the feedback edge that lets IL programs improve at steady state.
- Chapter 07 picks up the **dataset-versioning convention** (LeRobot + HF Hub + Datasheets) that this chapter's releases ship into.

Chapter 07 writes the dataset-versioning + Datasheets-for-Datasets convention that these releases land in.
