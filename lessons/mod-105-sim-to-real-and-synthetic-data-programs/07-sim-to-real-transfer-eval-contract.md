# The Sim-to-Real Transfer-Eval Contract

## Motivation

Mod-104 handed off simulators. Chapters 02–06 of this module handed off a training recipe: DR + sysID + residual policies + a simulator + a benchmark + a massively-parallel RL / IL loop. Those produce a checkpoint. A checkpoint is not a product — a checkpoint shipped to a real robot without a defensible transfer-evaluation story is how a team ends up explaining to a safety review why the policy "worked in simulation" and dropped a payload.

The **sim-to-real transfer-eval contract** is the artefact that fixes this. It is a versioned, hashed, reviewed document that defines, for each policy class the organisation ships, (a) the eval tasks the policy must pass, (b) the perturbation axes it must be robust to, (c) the acceptance thresholds, (d) the telemetry schema, and (e) who signs off. Mod-111's deployment gate consumes it; mod-112's program-leadership chapter governs the review cadence.

This chapter writes the contract template.

## Learning objectives

- Author a **transfer-eval contract** per policy class — tasks, perturbations, thresholds, telemetry, sign-offs — as a versioned artefact that outlives any single engineer.
- Partition the eval into **three regimes** — in-distribution sim, in-distribution real, out-of-distribution real — and defend what each regime measures.
- Define the **generalisation-gap report** and its acceptance criteria for a policy to graduate from sim to real.
- Author the **perturbation-robustness report** against COLOSSEUM-style axes (chapter 06) and tie each axis to the DR config (chapter 02).
- Author the **held-out real-task set** — how to pick it, how to version it, and how to keep it honest (not leaked into training).
- Pin the **sign-off chain** (ML owner, safety engineer, product owner) that mod-111 and mod-112 enforce.

## Reading pointers

- Jonathan Ho, Peter Welinder, et al. (OpenAI). *Learning Dexterous In-Hand Manipulation*. IJRR 39(1), 2020. [arXiv:1808.00177](https://arxiv.org/abs/1808.00177) — the "report sim and real success together" convention that influenced modern transfer-eval practice.
- Wenshuai Zhao, Jorge Peña Queralta, Tomi Westerlund. *Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey*. SSCI 2020. [arXiv:2009.13303](https://arxiv.org/abs/2009.13303) — the survey's "evaluation" section is the taxonomy this chapter formalises.
- Wilbert Pumacay et al. *The COLOSSEUM*. RSS 2024. [arXiv:2402.08191](https://arxiv.org/abs/2402.08191) — the perturbation-robustness report template.
- Maya Cakmak, Leila Takayama. *Teaching People How to Teach Robots*. HRI 2014 (background on human-in-the-loop sign-off).
- ISO 10218-1:2011 / ISO 10218-2:2011 *Robots and robotic devices — Safety requirements for industrial robots* (reference boundary — the safety case in mod-111 cites this).
- IEC 61508 *Functional safety of electrical / electronic / programmable electronic safety-related systems* (reference boundary).

## The three eval regimes

A transfer-eval contract reports results on three distinct regimes. Each measures something different; conflating them is the single most common mistake.

### Regime 1 — In-distribution sim

Policy evaluated in the *same simulator*, under the *same DR distribution*, as training, on held-out seeds.

- **What it measures.** The policy learned the training distribution — a basic sanity check that training converged.
- **Not what it measures.** Nothing about real-world transfer.
- **Threshold.** High (typically ≥ 95 % task success on a reach / lift task). A policy that fails here does not need to be evaluated further — go back to training.
- **Compute cost.** Cheap; runs on the same parallel-env harness as training.

### Regime 2 — In-distribution real (or in-distribution cross-sim)

Policy evaluated on the real robot (or a held-out simulator of comparable fidelity), on tasks that are **inside the training-task distribution** but **outside the training-seed distribution**.

- **What it measures.** The **sim-to-real gap** on the task the policy was trained for.
- **Threshold.** Policy-class-dependent. Chapter 07's recommendation: ≥ 70 % for pick-and-place at low altitude of the stack; ≥ 90 % for safety-critical sub-tasks.
- **Compute cost.** Real-robot time; scheduled against the fleet.

### Regime 3 — Out-of-distribution real

Policy evaluated on the real robot against tasks or conditions **outside** the training distribution — new object categories, new scenes, new lighting, mechanical perturbations.

- **What it measures.** The **generalisation gap** — the thing that determines whether the policy actually works in production.
- **Threshold.** Report-only at first; move toward an acceptance threshold once the organisation has data on how OOD a deployment typically is.
- **Compute cost.** Real-robot time; also the time to design the OOD set.

The **generalisation gap** is the metric:

```
gen_gap = success_rate_in_distribution_real − success_rate_out_of_distribution_real
```

A healthy policy has `gen_gap < 10 pp`. `> 20 pp` is a red flag that the DR / benchmark coverage is thin on the axes the OOD set stresses.

## The contract, as a template

The transfer-eval contract is a YAML artefact in the project repository. Versioned, hashed, co-signed.

```yaml
transfer_eval_contract:
  version: 2
  policy_class: "6DoF arm pick-and-place on warehouse conveyor"
  robot_family: "panda_v3"
  contract_hash: "sha256:..."
  authored_by: "sarah@example.com"
  reviewed_by: ["safety-eng@example.com", "ml-platform@example.com", "warehouse-pm@example.com"]
  review_date: "2026-11-30"
  next_review_date: "2027-02-28"
  training_distribution:
    simulator: "isaaclab 2.1.0 + isaacsim 4.5.0"
    benchmarks: ["RoboCasa 1.2", "custom-warehouse-tasks v0.4"]
    dr_config_hash: "sha256:..."
    sysid_file_hash: "sha256:..."
    adr_schedule_final: "s3://training-runs/<run-id>/adr_terminal.yaml"
  eval:
    regime_1_in_dist_sim:
      tasks: ["pick-place-cube", "pick-place-can", "pick-place-box"]
      seeds: 64
      success_threshold: 0.95
    regime_2_in_dist_real:
      tasks: ["pick-place-cube", "pick-place-can", "pick-place-box"]
      episodes_per_task: 20
      success_threshold: 0.80
    regime_3_ood_real:
      tasks: ["pick-place-ycb-set-3",
              "pick-place-new-conveyor",
              "pick-place-low-light"]
      episodes_per_task: 20
      success_threshold_report_only: true
    perturbation_robustness:
      source: "COLOSSEUM-adapted"
      axes:
        - object_colour
        - object_texture
        - object_size
        - background_texture
        - lighting_intensity
        - camera_pose
      seeds_per_axis: 32
      acceptable_drop_pp: 10
    generalisation_gap_threshold_pp: 15
  telemetry:
    required_metrics:
      - "eval/success_rate_sim_in_dist"
      - "eval/success_rate_real_in_dist"
      - "eval/success_rate_real_ood"
      - "eval/perturbation_drop_per_axis"
      - "eval/gen_gap"
    required_videos:
      - "one per OOD task"
      - "one per perturbation axis"
      - "all real-world failures"
    provenance:
      required_keys:
        - code_sha
        - asset_sha
        - sim_version
        - dr_config_hash
        - sysid_file_hash
        - task_id
        - seed
        - container_digest
        - gpu_sku
  safety:
    kill_switch_test_required: true
    torque_saturation_events_tolerable: 0
    residual_policy_magnitude_cap_enforced: true
    bounded_action_clip_enforced: true
  sign_off:
    ml_owner: "sarah@example.com"
    safety_engineer: "pete@example.com"
    product_owner: "warehouse-pm@example.com"
    all_three_required: true
```

Every policy that reaches deployment carries a **signed eval report** against this contract. Mod-111 refuses checkpoints without one.

## Picking the held-out real-task set

A held-out task set is useful only if it stays *held out*. Three rules:

1. **Design the held-out set before training.** Not after. Not iteratively. The set's content is signed off at the project kickoff.
2. **Encode the set in a separate repo / dataset path.** The training harness is not allowed to read from it. CI enforces this with a path-restriction check.
3. **Rotate the held-out set when the underlying distribution shifts.** When the warehouse adds a new SKU category or the fleet rolls to a new robot generation, retire the current held-out set and version in a new one.

Picking *what* goes in the held-out set is a judgement call, informed by:

- **Task frequency in production.** The top-5 most common task shapes must be represented.
- **Known failure modes.** Every real-world failure that shipped in the last two quarters becomes a held-out task.
- **Predicted drift.** If the fleet is going to encounter a new environmental condition in the next two quarters, scaffold a task for it now.

The output is a `held_out_tasks/` directory with per-task specs (environment, objects, initial state, success predicate, operator rubric for human assessment).

## The perturbation-robustness report

Adapt COLOSSEUM's 14 axes to your project; add axes that matter for your deployment (e.g. conveyor speed, bin material). For each axis:

1. Hold every other axis at nominal.
2. Sweep the axis across 5–10 points spanning *and exceeding* the training DR range.
3. Record success rate per point.
4. Plot success rate vs axis value; the **inflection point** (where success drops by > 20 pp) is the policy's operating boundary on that axis.
5. Report the **max drop** and the inflection point.

A policy's operating envelope is defined by the union of per-axis operating boundaries. Document it; mod-111 publishes it to the deployment UI so operators know which conditions push the policy OOD.

## The generalisation-gap report

A single number is not a story. The gen-gap report has three layers:

### Layer 1 — the headline

```
gen_gap = success_rate_regime_2 − success_rate_regime_3 = 82% − 68% = 14 pp
```

A single number per policy class. Trended across model versions.

### Layer 2 — the breakdown

Per OOD task, per perturbation axis. A bar chart. Shows *which* axis drives the gap.

### Layer 3 — the narrative

A paragraph per OOD task explaining the delta between in-distribution success and OOD success. If the policy fails on the `low-light` task, the paragraph says *why* — the lighting DR range was narrower than the actual low-light condition.

The narrative is the piece that demands the ML engineer's judgement. The numbers come from the harness; the attribution is engineering work.

## The telemetry schema

The eval harness publishes to W&B under the `eval/*` namespace defined in chapter 05:

- `eval/success_rate_sim_in_dist` — regime 1 scalar.
- `eval/success_rate_real_in_dist` — regime 2 scalar.
- `eval/success_rate_real_ood` — regime 3 scalar.
- `eval/perturbation_drop_axis_<name>` — per-axis success drop.
- `eval/gen_gap` — the headline.
- `eval/video_task_<id>_seed_<k>` — one video per OOD task per seed, plus every failure.
- `eval/report` — the signed eval report as a W&B artefact.

The eval harness tags every run with the contract version and the policy checkpoint's provenance. The deployment stack indexes on these — a signed eval report plus a provenanced checkpoint is the smallest valid artefact that can deploy.

## The sign-off chain

Three sign-offs; **all three required**:

1. **ML owner.** Signs off that the eval was run honestly, that the held-out set was not leaked, and that the metric values in the report match the W&B artefact.
2. **Safety engineer** (level 35, from the `ai-infra-security-learning` peer track for ML-platform security or an organisation-internal robotics-safety counterpart). Signs off that the safety invariants held — kill-switch tested, no torque saturation events, residual policy bounded.
3. **Product owner.** Signs off that the task set represents the production workload well enough to deploy.

The sign-off is a git commit on the contract file with the reviewer's identity and a short rationale. The commit history is the audit trail.

The three signers do **not** vote; a single "no" blocks deployment. Mod-111's deployment gate enforces this at the CI level.

## Review cadence

- **Per policy promotion.** The contract is re-run and re-signed every time a policy is promoted to a new deployment stage (dev → staging → prod).
- **Quarterly.** The contract is reviewed for structural drift — new OOD tasks added, retired tasks removed, thresholds re-tuned.
- **On incident.** Any field incident triggers a mandatory contract review within one week. The review either adds a new OOD task that captures the failure, or raises the acceptance threshold on an existing axis.

Mod-112 picks up the program-leadership side of this cadence.

## Common bugs the engineer debugs quarterly

- **"Held-out set got leaked into training."** The training harness's dataset manifest included a wildcard that swept in the held-out directory. CI check (path restriction + file-hash manifest diff) must block it.
- **"Different engineers run the 'same' eval and get different numbers."** The contract is not pinned to a specific episode-seed set. Fix: the contract specifies the seeds; the harness is deterministic.
- **"Perturbation report cherry-picked three axes."** The DR config does not match the perturbation set; axes present in COLOSSEUM but absent from DR get a free pass. Fix: the contract requires every DR axis to appear in the perturbation report.
- **"Sign-off is nominal; nobody actually reads the report."** Add a checklist to the sign-off commit template; include a question the reviewer must answer specifically (e.g. "Which perturbation axis showed the largest drop and why?").
- **"Video evidence missing for a reported failure."** Harness must save videos *before* writing the success-rate aggregation; aggregate from videos, not from an in-memory counter that can lie.
- **"Contract is signed but asset-SHA has moved."** The sign-off commit refers to the artefact hash that was current at review time; the artefact was replaced in-place. Use **immutable** W&B artefact versions and reference the version, not the artefact name.

## Summary

- A **transfer-eval contract** is the artefact every policy carries to deployment. It pins tasks, perturbations, thresholds, telemetry, provenance, and sign-off chain. Versioned, hashed, signed.
- Eval runs in **three regimes**: in-distribution sim (basic training sanity), in-distribution real (the sim-to-real gap), and OOD real (the generalisation gap). Conflating them is the most common eval mistake.
- The **held-out real-task set** is designed before training, read-only at the training harness, versioned, and rotated when the distribution shifts.
- The **perturbation-robustness report** sweeps COLOSSEUM-style axes; each axis in the DR config must appear in the report.
- The **generalisation-gap report** has three layers — headline number, per-task / per-axis breakdown, engineering narrative.
- **Sign-off** is from ML owner, safety engineer, and product owner; all three required. Mod-111 enforces the gate at deployment.
- **Review cadence**: per promotion, quarterly, and on incident. Mod-112 operationalises it.

Chapter 08 picks up the **robotics-specific synthetic-data program** that sits alongside this contract — behaviour-level task variety, counterfactual dynamics, long-horizon task chaining — and pins the overlap with the computer-vision peer's synthetic-data portfolio.
