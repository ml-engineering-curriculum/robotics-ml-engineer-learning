# The RL Algorithm-Library Standard and the Peer Hand-Offs

## Motivation

Chapters 01–08 delivered the pieces: the decision rubric (ch 01), S&B foundations (ch 02), the PPO / SAC / TD3 production baselines (ch 03), the RLlib / Tianshou escalation (ch 04), offline RL (ch 05), DreamerV3 and model-based RL (ch 06), reward engineering (ch 07), and the benchmark + reporting discipline (ch 08). At staff altitude, an engineer does not ship any single one of these in isolation. They ship **the standard** — the one-document version of all of this that every team in the organisation reads, cites, and deviates from only after design review. And they ship **the hand-offs** — the contracts with the `training-pipeline-engineer` peer (who runs the distribution platform the RL runs scale on) and the `model-evaluation-engineer` peer (who owns the deep benchmark and statistical methodology).

This chapter writes all three artefacts.

## Learning objectives

- Author the **RL algorithm-library standard** as a single living document that composes chapters 02–08 into a per-task-family decision the organisation adopts.
- Defend the **PPO vs SAC vs TD3 vs IQL vs DreamerV3** choice per task family in front of peer-level and principal-level reviewers.
- Author the **hand-off contract to `training-pipeline-engineer`** (peer, level 25) — the training-job spec, the shared dataset layout, the model-registry integration, the checkpoint convention; what the peer consumes, what they own, and what changes block the RL run.
- Author the **hand-off contract to `model-evaluation-engineer`** (peer, level 30) — the reporting standard, the shared benchmarking infrastructure, where the module stops and the peer takes over for deep statistical machinery.
- Pin **mod-110's locomotion hand-off** and **mod-108's VLA post-training hand-off** — when the RL recipe transitions from "general-purpose" to "locomotion-specialised" or "VLA-conditioned."
- Describe the **evolution cadence** — how the standard is updated, who signs off, and how deviations are tracked.

## The RL algorithm-library standard, as a template

The standard is a single document (`docs/rl-algorithm-library-standard-vN.md` in the organisation's shared docs repo). It is version-controlled; every change is a reviewed commit; every policy promotion cites the standard version it was trained under.

### Template

```markdown
# Robotics RL Algorithm-Library Standard — v<n>

**Authored by:** <staff robotics-ML engineer>
**Last review:** <date>
**Next review:** <date>
**Approval chain:** <peer robotics-ML engineers> + <training-pipeline-engineer peer>
    + <model-evaluation-engineer peer> + <fine-tuning-engineer peer, where VLA
    post-training is in scope>

---

## 1. Scope

This standard governs the reinforcement-learning recipe applied to every
real-robot deployment in <org> that is not covered by mod-106's IL program.
It does not cover RL applied to VLA post-training (mod-108; governed by
the fine-tuning-engineer peer's standard) or locomotion-specific recipes
(mod-110; governed by that module's standard, which cites this one as
upstream).

## 2. Decision rubric

<Reproduce chapter 01's rubric, specialised to the team's task families.>

| Task family | First-choice recipe | Chapter |
|---|---|---|
| Massively-parallel-sim locomotion, dense reward | PPO (rsl_rl / rl_games) | ch 03 |
| Single-arm visuomotor manipulation, continuous action | SAC (SB3) | ch 03 |
| Contact-rich manipulation, residual-RL on IL base | TD3 (SB3) | ch 03, mod-106 ch 09 |
| Sample-efficient sim or real-robot training | DreamerV3 | ch 06 |
| Learning from logged corpus (demo + exploration) | IQL (d3rlpy) | ch 05 |
| Offline pretrain + online fine-tune (safety-critical) | IQL → AWAC | ch 05 |
| Multi-node distributed PPO | APPO / IMPALA (RLlib) | ch 04 |
| Distributional / curiosity-wrapped algorithm | Tianshou | ch 04 |

<One paragraph of rationale per row explaining the team-specific trade-off.>

## 3. Required artefacts per run

- **Config file** committed to the repo; hash in the W&B run.
- **Seed list** — minimum 5 for reporting, 10 recommended (chapter 08).
- **Dataset release (for offline / demo-aware)** conforming to LeRobot (mod-106 ch 07), with:
  - Datasheet filled in (Gebru et al. + robotics extensions).
  - Dataset revision pinned to a tag or SHA, never a branch pointer.
- **Visual encoder choice** from mod-106 chapter 08's encoder grid where
  the policy is visuomotor; co-signed with the CV peer.
- **Reward-design-review checklist** (chapter 07) passed before training.
- **W&B / MLflow run** tagging all provenance keys (section 7 below).

## 4. Hyperparameter defaults per recipe

<One table per recipe (PPO, SAC, TD3, IQL, CQL, BCQ, DreamerV3).>

<Values reproduced from chapters 03–06 as the team's starting point.>

## 5. Evaluation and reporting

Every policy passes the mod-105 ch 07 sim-to-real eval contract. The
RL-specific additions this standard requires (chapter 08):

- Headline **IQM** with 95 % stratified bootstrap CI via `rliable`.
- **Wilson** or Clopper-Pearson CI on any success-rate metric.
- **Performance profile** across all evaluation tasks.
- **Probability of improvement** against the declared baseline.
- **Ablation table** — one knob per row, same seed set, same metric.
- **Imagination-quality metrics** (DreamerV3 only; chapter 06).

Full reporting template is chapter 08's one-page template.

## 6. Peer hand-offs

### 6a. Hand-off to `training-pipeline-engineer` (peer, level 25)

<Section 6a below in this chapter, verbatim.>

### 6b. Hand-off to `model-evaluation-engineer` (peer, level 30)

<Section 6b below in this chapter, verbatim.>

### 6c. Hand-off to `fine-tuning-engineer` (peer, level 30)

<When RL fine-tunes an IL head or a VLA head: cite mod-106 ch 09 and
mod-108.>

## 7. Provenance keys every run tags

- `code_sha` — commit of the training repo.
- `config_hash` — hash of the training config.
- `algo` — algorithm name + implementation version
  (e.g. `ppo@sb3=2.3.0`, `dreamerv3@jax=1.5`).
- `env_id` and `env_version` — benchmark + version (e.g.
  `MetaWorld-MT50@v2`).
- `seed` — the specific seed.
- `dataset_repo_id` + `dataset_revision` (offline / demo-aware runs).
- `dr_config_hash` (sim runs; cites mod-105 ch 02).
- `sim_version` (MuJoCo, Isaac Sim, SAPIEN, Gazebo).
- `encoder_id` + `encoder_revision` (visuomotor policies).
- `hardware` — GPU type × count; wall-clock.
- `llm_prompt_hash` + `llm_version` (Eureka-generated-reward runs).

## 8. Thresholds the standard defends by number

- **Seeds per reported number:** ≥ 5; recommended 10.
- **Wilson CI width** — report with ≥ 100 trials per success-rate point.
- **Reward-design-review checklist** must be passed; non-passing runs
  are not eligible for promotion.
- **Imagination-return / real-return gap** (DreamerV3): > 20 pp gap
  triggers a design-review; > 50 pp blocks deployment.
- **Offline-to-online regression threshold:** fine-tune eval success
  must be ≥ pretrained success on the pretraining task-set, otherwise
  rollback.

## 9. Deviation process

- Any deviation from the standard requires a design-review document
  committed alongside the training config.
- Deviations persistently applied → the standard is updated; a
  deviation is not a shortcut around a review.

## 10. Change log

<Date-sorted list of what entered / left the standard.>
```

The template is the staff-level deliverable the engineer defends at reviews, hands to new hires, and cites when onboarding a new peer team.

## Defending the algorithm choice per task family

Reviewers will push on these specific decisions. The arguments the staff engineer should be ready with:

### "Why PPO, not SAC, for locomotion?"

- Massively-parallel sim (mod-105 ch 05 harness) at `num_envs = 4096+` makes PPO's on-policyness a feature — gradient estimates are low-variance; data is cheap.
- Rudin et al. 2021 and every subsequent legged-robotics-RL paper standardises on PPO; `rsl_rl` and `rl_games` are the massively-parallel-PPO reference implementations.
- SAC's replay buffer gains nothing when env-steps are near-free.

### "Why SAC, not TD3, for continuous-action manipulation?"

- SAC's auto-tuned entropy temperature is the most forgiving continuous-action RL hyperparameter in the module. For a staff engineer maintaining ten recipes, forgivingness is a maintenance property.
- TD3's deterministic policy is weaker exploratory than SAC's stochastic policy; most manipulation tasks need the exploration.
- *Caveat:* for the hybrid BC + residual RL recipe (mod-106 ch 09), TD3's deterministic actor is desirable; the residual composes cleanly with the deterministic policy.

### "Why DreamerV3, not PPO, for sample-efficient real-robot training?"

- PPO at the sample budget of real-robot training (10k–100k env-steps on hardware) does not converge on non-trivial tasks.
- DreamerV3's imagination budget amplifies the real sample budget by 100–1000×.
- DreamerV3's single-config robustness is a maintenance property — one hyperparameter set across tasks; chapter 06 defends this.
- *Caveat:* at > 10M env-step budgets (massively-parallel sim), PPO dominates.

### "Why IQL, not CQL, for offline RL?"

- IQL has no OOD Q queries — distribution shift is structurally prevented, not just penalised.
- IQL's two hyperparameters (`τ`, `β`) are easier to tune than CQL's conservatism weight `α`.
- The offline-to-online fine-tune pattern is cleaner via IQL's AWR-style actor extraction (AWAC-flavoured bridge).
- *Caveat:* on datasets with limited action diversity per state, IQL's expectile may under-fit; CQL's conservative pushdown is sometimes stronger.

### "Why do we not use MuZero?"

- Planning via MCTS in a learned latent is expensive to run and difficult to tune.
- The DreamerV3 lineage is simpler; the organisation prefers simpler recipes at equal quality.
- When MCTS is specifically wanted (planning-first task; discrete action tree where the branching is tractable), MuZero is the correct pick; it is not the default.

### "Why not just use the newest RL algorithm from last month's paper?"

- The organisation's standard follows a 6–12 month lag behind the research frontier; this is deliberate.
- New algorithms produce impressive benchmark numbers; benchmarks are not deployments. The six-month lag is where the reproducibility work happens.
- Deviations from the standard to try a new algorithm follow the deviation process in section 9.

## The hand-off to `training-pipeline-engineer` (peer, level 25)

The `training-pipeline-engineer` peer owns the organisation's distributed-training **platform** — the Kubernetes / Slurm / Ray cluster, the shared dataset storage layout, the model-registry integration, the base container image, the checkpoint-store conventions, the logging / monitoring stack. This module writes the **RL-job contract** that the peer's platform runs.

### Who owns what

```
                     +--------------------------------+
                     | Robotics-ML engineer (level 40)|
                     | (this module)                  |
                     |                                |
                     | - decision rubric              |
                     | - PPO/SAC/TD3/IQL/DreamerV3    |
                     |   recipe configs               |
                     | - reward functions             |
                     | - benchmark portfolio          |
                     | - reporting standard           |
                     | - RL algorithm-library std     |
                     | - training-job *contract*      |
                     +---------------+----------------+
                                     |
                                     v
                     +--------------------------------+
                     | Training-pipeline-engineer     |
                     | (peer, level 25)               |
                     |                                |
                     | - distributed-training         |
                     |   platform (K8s / Slurm / Ray) |
                     | - container image + base deps  |
                     | - dataset storage layout       |
                     | - model registry               |
                     | - checkpoint store             |
                     | - run metadata DB              |
                     | - cluster monitoring           |
                     +--------------------------------+
```

### The training-job contract

A one-page document that pins:

1. **Job shape.** An RL training job is a single launcher process (PyTorch or JAX; multi-GPU via torchrun / pmap; multi-node via torch.distributed / jax multi-host). The contract names the supported shapes (single-GPU, single-node multi-GPU, multi-node) and the platform's scheduling convention for each.
2. **Container image.** The base image is the training-pipeline-engineer peer's; this module's training code installs on top. CUDA / cuDNN / driver matrix is the peer's; MuJoCo / PhysX / library versions are this module's. Both are pinned.
3. **Dataset layout.** LeRobot schema (mod-106 ch 07) is the standard for offline / demo-aware runs; the peer provides a mount path or an object-store key-prefix convention.
4. **Checkpoint format and store.** PyTorch `.pt` or JAX `orbax` checkpoint; stored under `<model-registry>/<project>/<run-id>/checkpoints/<step>`. The registry is the peer's; the format is this module's.
5. **Run metadata.** The provenance keys in section 7 of the standard are logged to W&B and mirrored to the peer's metadata DB. The peer ingests the keys; this module produces them.
6. **Monitoring + alerting.** GPU utilisation, env-step throughput, loss / reward curves are logged; the peer owns the dashboard infra; this module owns the metric schema.
7. **Pre-emption + resume.** The checkpoint cadence is ≥ every 100k env-steps. The peer's platform may pre-empt the job; the training code resumes cleanly from the latest checkpoint with no silent reset of the replay buffer, DR schedule, or random state.
8. **Resource request.** The job declares GPUs, CPUs, RAM, and shared-memory requirements upfront. Oversubscription is the peer's problem to catch.
9. **Rollback.** If a platform change (image bump, cluster migration) regresses a run's result, the training code and the platform's previous state are version-pinned, and a bisection recipe is agreed.

### What crosses the boundary

- **The RL training script is portable across platforms** (laptop, cluster) — the contract is explicit about which paths come from env vars, which from config.
- **The provenance keys** are shared language — both roles tag them.
- **The container image's dependency matrix** is co-maintained; the peer runs CI that builds the image against this module's test suite.

### What this module does *not* own

- The cluster's node management, autoscaling, fair-share policies.
- The Ray cluster's head-node / worker-node architecture (when RLlib is used — chapter 04).
- The model registry's access control.
- The dataset storage's lifecycle policies.

The peer owns those. This module consumes them.

## The hand-off to `model-evaluation-engineer` (peer, level 30)

The `model-evaluation-engineer` peer owns the organisation's benchmark + statistical methodology at breadth — generic `rliable`-style aggregation applied across teams, deeper statistical machinery (significance testing, multiple-comparisons correction, off-policy evaluation variance reduction), the shared leaderboard infrastructure. This module writes the robotics-specific benchmark portfolio and the per-run reporting template; the peer picks up from there.

### Who owns what

```
                     +--------------------------------+
                     | Robotics-ML engineer (level 40)|
                     | (this module)                  |
                     |                                |
                     | - robotics benchmark portfolio |
                     |   (MetaWorld / ManiSkill /     |
                     |    HumanoidBench / LocoMuJoCo /|
                     |    dm_control)                 |
                     | - per-run reporting template   |
                     | - headline metrics (IQM, Wilson|
                     |   PoI, profile)                |
                     | - robotics eval harness        |
                     +---------------+----------------+
                                     |
                                     v
                     +--------------------------------+
                     | Model-evaluation-engineer      |
                     | (peer, level 30)               |
                     |                                |
                     | - organisation-wide eval infra |
                     | - deep statistical methodology |
                     |   (significance, FDR, multiple |
                     |    comparisons, propensity-    |
                     |    adjusted OPE)               |
                     | - leaderboard + archive        |
                     | - cross-team reproducibility   |
                     |   discipline                   |
                     +--------------------------------+
```

### The reporting contract

A one-page document that pins:

1. **The reporting template** (chapter 08's one-page template) is adopted verbatim.
2. **Metric choices** — IQM + stratified bootstrap CI, Wilson CI on success rates, performance profile, PoI — are the headline; deeper methodology is the peer's.
3. **Benchmark versioning.** The robotics benchmarks (MetaWorld v2, ManiSkill3, HumanoidBench 2024.q, LocoMuJoCo 2023.11, dm_control 2024.q) are version-pinned per run; the peer's leaderboard groups by benchmark version.
4. **Leaderboard submission** — every RL run accepted into the algorithm library is submitted to the peer's leaderboard with the full reporting template filled in.
5. **Cross-team reproducibility review.** The peer runs a quarterly reproducibility audit sampling runs from across teams; this module's standard requires the run to be reproducible by the peer's tooling.
6. **Statistical-methodology escalation.** When a design-review question is "is this result significantly better than the baseline?" and chapter 08's headline metrics are ambiguous, the peer is consulted; the peer's answer is authoritative.

### What crosses the boundary

- **The reporting template** is shared across both roles.
- **The benchmark portfolio** is co-maintained; this module names the robotics-specific picks, the peer runs the leaderboard infra.
- **Reproducibility conventions** (run metadata, config pinning, dataset pinning) flow up from this module's provenance keys into the peer's leaderboard.

### What this module does *not* own

- Significance testing beyond `rliable` (e.g. multiple-comparisons FDR correction across 50 MetaWorld tasks).
- Off-policy evaluation and propensity-adjusted estimators.
- The organisation-wide leaderboard and archive.
- Cross-team eval-harness unification.

The peer owns those; this module defers to them.

## The mod-110 hand-off — locomotion specialisation

Mod-110 (locomotion and whole-body control) is the single largest downstream consumer of this module. The hand-off:

1. **Decision rubric** (chapter 01) says "massively-parallel sim, dense reward, locomotion → PPO on `rsl_rl` / `rl_games`". Mod-110 adopts the recipe wholesale and layers gait-specific scaffolding: foot-contact scheduling, periodic-reward terms, motion-capture priors (LocoMuJoCo).
2. **Reporting** uses chapter 08's template with **HumanoidBench** and **LocoMuJoCo** as primary benchmarks.
3. **Reward engineering** (chapter 07) is extended with locomotion-specific discipline (gait symmetry, energy efficiency, safety); mod-110 writes the extension.
4. **Training-pipeline contract** (section 6a) applies without change — mod-110's jobs are RL jobs.
5. **Shared versioning** — the RL algorithm-library standard and mod-110's locomotion standard are **two sections of the same document**, like the mod-106 / mod-108 pattern.

## The mod-108 hand-off — RL-fine-tune of VLA

Mod-108 (VLA / robot foundation models) uses RL on top of IL-pretrained VLA heads. The hand-off:

1. **The offline-RL recipe** (chapter 05, IQL on logged corpus) pretrains value functions the VLA head consumes.
2. **The reward-engineering discipline** (chapter 07) governs any RL fine-tune of the VLA head.
3. **The fine-tuning-engineer peer** (level 30, mod-106 ch 09's handshake) owns the PEFT / RLHF / DPO recipe on the VLA; this module's reward-engineering checklist still applies.
4. **The reporting standard** (chapter 08) applies — IQM, CIs, performance profile. Mod-108 adds VLA-specific headline metrics (instruction-following rate, cross-embodiment transfer).

## Evolution cadence

The standard is a living document. Its cadence matters:

- **Per-promotion.** Every policy promotion (dev → staging → prod) cites the standard version it was trained under.
- **Quarterly.** Reviewed by the authoring engineer and the approval chain. Deviations accumulated during the quarter are promoted to the standard or marked as justified exceptions.
- **On deviation.** A deviation applied more than three times → promoted or corrected at source.
- **On external change.** A new published recipe that supersedes a current choice is reviewed within one quarter.
- **On peer change.** If the `training-pipeline-engineer` or `model-evaluation-engineer` peer changes a contract on their side, the standard's corresponding section is updated with the peer's sign-off.

Mod-112's program-leadership chapter picks up the organisational-cadence side of this; chapter 09 writes the per-standard mechanics.

## Common failure modes of the standard itself

- **"The standard says SB3 PPO but our locomotion team uses `rsl_rl`."** The standard's section 4 names `rsl_rl` and `rl_games` for massively-parallel-sim PPO. Fix the standard's wording so the team's defensible choice is captured, not deviated from.
- **"The algorithm catalogue is too specific; a team on a new task family cannot find themselves."** Section 2's rubric must be general, with the table as a specialisation. Re-write if the rubric fails.
- **"Deviation process is a dead letter; teams quietly use their own configs."** Social failure. Fix: peer approval for promotion requires standard citation; promotion gating enforces it.
- **"The standard is a 100-page PDF nobody reads."** Keep it to one page per section and under 20 pages total. Link out to the chapters for depth.
- **"Peer hand-offs are dead letters."** Fix: both peers attend the quarterly review; peer-change notifications are a tracked channel, not an ad-hoc email.

## Summary

- The **RL algorithm-library standard** is a single, versioned, co-signed document that composes chapters 02–08 into a per-task-family decision the organisation adopts. It is the staff-level deliverable.
- The standard defends **PPO, SAC, TD3, IQL, DreamerV3** per task family; the rationales are specific enough to survive peer review.
- The **hand-off to `training-pipeline-engineer`** (peer, level 25) pins the training-job contract — container image, dataset layout, checkpoint store, pre-emption + resume, resource request, rollback.
- The **hand-off to `model-evaluation-engineer`** (peer, level 30) pins the reporting contract — chapter 08's template, the benchmark version pinning, the leaderboard submission, the statistical-methodology escalation.
- **Mod-110 (locomotion)** and **mod-108 (VLA RL fine-tune)** are the two major downstream consumers; each adds a section to the shared standard rather than authoring a separate one.
- The **evolution cadence** — per-promotion, quarterly, on-deviation, on-external-change, on-peer-change — keeps the document current without letting it drift silently.

This chapter closes mod-107. The remaining module artefacts — exercises, resources — give the reader the hands-on practice to internalise what the standard asks for.
