# The VLA Evaluation Plan and the Robotics-Specific Hallucination / Grounding / Constraint-Violation Reporting Standard

## Motivation

Every policy promotion the organisation ships passes an evaluation. Mod-107 chapter 08 wrote the RL-specific reporting standard (IQM, Wilson CIs, performance profiles, probability of improvement, ablation discipline). Mod-105 chapter 07 wrote the sim-to-real transfer-eval contract. Mod-106 chapter 09 wrote the IL-recipe standard that gates IL promotions. This chapter writes the one for VLAs — and it is a bigger surface than either the IL or RL standard because a VLA produces three new failure modes an IL or RL policy mostly does not:

- **Hallucination** — the VLA executes a confident-looking action for a task it cannot actually do.
- **Grounding failure** — the VLA executes a visually-similar but semantically-different task than the instruction asked for.
- **Constraint violation** — the VLA commands actions that violate the operational envelope (speed, workspace, collision).

The three failure modes are robotics-specific analogues of the LLM hallucination / grounding / safety reporting standards; this chapter writes the robotics version. It also writes the broader VLA evaluation plan that chapter 10's standard gates on — the benchmark portfolio (Open X-Embodiment eval, Google RT-2 eval, Octo eval, LIBERO, SimplerEnv, CALVIN, LangTable, RoboCasa) and the per-eval reporting template.

The staff-level framing: *every VLA promotion is accompanied by an eval report that answers four questions — does it execute in distribution; does it generalise across embodiments; does it ground to the instruction; does it respect the envelope. If any of the four is unanswered or regressed, the promotion is blocked.*

## Learning objectives

- Author the **VLA evaluation plan** for a deployment — pick the right slice of the published benchmark portfolio (LIBERO, SimplerEnv, CALVIN, LangTable, RoboCasa, Open X-Embodiment eval, RT-2 eval, Octo eval, task-specific in-house) and defend the choice.
- Define the **four VLA-specific metrics** every eval reports — in-distribution success, cross-embodiment generalisation, grounding rate, constraint-violation rate.
- Author the **robotics-specific hallucination reporting standard** — what it is, how it differs from LLM hallucination, how it is measured.
- Author the **grounding reporting standard** — instruction-execution-match rate, distractor-robustness, ambiguity-handling.
- Author the **constraint-violation reporting standard** — speed / workspace / collision event rates and their per-event severity.
- Compose the eval plan with mod-105's transfer-eval contract, mod-107's statistical reporting discipline, and mod-111's deployment gate.
- Hand off **deep statistical methodology** and **app-layer agent-loop evaluation** to the `ai-eval-engineer` peer (level 30).

## Reading pointers

### Published VLA benchmark suites

- Bo Liu, Yifeng Zhu, Chongkai Gao, et al. *LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning*. NeurIPS Datasets 2023. [arXiv:2306.03310](https://arxiv.org/abs/2306.03310). [libero-project.github.io](https://libero-project.github.io/). The OpenVLA headline benchmark.
- Xuanlin Li, Kyle Hsu, Jiayuan Gu, Karl Pertsch, et al. *Evaluating Real-World Robot Manipulation Policies in Simulation* (**SimplerEnv**). 2024. [arXiv:2405.05941](https://arxiv.org/abs/2405.05941). [simpler-env.github.io](https://simpler-env.github.io/). [github.com/simpler-env/SimplerEnv](https://github.com/simpler-env/SimplerEnv). The sim-twin of the real-world RT-2 / Octo / OpenVLA eval.
- Oier Mees, Lukas Hermann, Erick Rosete-Beas, Wolfram Burgard. *CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks*. RA-L 2022. [arXiv:2112.03227](https://arxiv.org/abs/2112.03227). [calvin.cs.uni-freiburg.de](http://calvin.cs.uni-freiburg.de/).
- Isabel Leal, Krzysztof Choromanski, Deepali Jain, et al. *Language Table: Evaluating Language-Conditioned Robotic Manipulation*. 2023. [arXiv:2210.06407](https://arxiv.org/abs/2210.06407). [language-table.github.io](https://interactive-language.github.io/).
- Soroush Nasiriany, Abhiram Maddukuri, Lance Zhang, et al. *RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots*. RSS 2024. [arXiv:2406.02523](https://arxiv.org/abs/2406.02523). [robocasa.ai](https://robocasa.ai/).
- Open X-Embodiment eval suite (chapter 02 primary ref) — the cross-embodiment eval.
- RT-2 eval (chapter 02 primary ref) — the generalisation and emergent-capability eval slices.
- Octo eval (chapter 04 primary ref) — the goal-image + language-cond eval.

### Hallucination / grounding (LLM side, for cross-reference only)

- Yuxuan Zhang, Jian Guo, et al. *Survey of Hallucination in Natural Language Generation*. ACM CSUR 2023. The LLM-side terminology this chapter translates.
- Potsawee Manakul, Adian Liusie, Mark J. F. Gales. *SelfCheckGPT*. 2023. [arXiv:2303.08896](https://arxiv.org/abs/2303.08896). A dedicated robotics-hallucination survey has not settled in 2026; the closest analogues are the VLA-safety and VLA-failure-detection lines (e.g. [arXiv:2604.23775](https://arxiv.org/abs/2604.23775)), and this chapter adapts the LLM-side terminology for the robotics case itself.

### Statistical reporting

- Rishabh Agarwal et al. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264). The IQM + stratified bootstrap recipe mod-107 ch 08 adopts; VLA eval inherits.
- Edwin B. Wilson. *Probable Inference, the Law of Succession, and Statistical Inference*. JASA 1927. The success-rate CI.

### Cross-reference

- Mod-105 ch 07 — sim-to-real transfer-eval contract (upstream).
- Mod-107 ch 08 — RL reporting standard (sibling).
- Mod-111 — deployment eval gate (downstream consumer).
- `ai-eval-engineer` peer track — deep statistical + app-layer eval authority.

## The four questions every VLA eval answers

Every eval report starts with these four questions. Each must be answered with a quantified metric, CIs, and a cited benchmark slice.

### Question 1 — In-distribution success

*Does the VLA execute the task family it was trained on, reliably, in the deployment's visual + physical distribution?*

- **Benchmark**: task-specific in-house eval set + the published-benchmark subset matching the deployment (LIBERO for OpenVLA-shaped; SimplerEnv for RT-2 / Octo / OpenVLA; CALVIN for long-horizon; RoboCasa for everyday-household).
- **Metric**: success rate per task; aggregated **IQM with 95 % stratified bootstrap CI** across tasks; per-task **Wilson CI** on success rate.
- **Trials**: ≥ 50 per task; the Wilson CI width at 50 trials is ~ ±14 pp at 50 % rate, narrowing as the rate moves away from 50 %.
- **Reporting**: table of per-task success rate + CI + aggregated IQM; curves if the eval tracks over training.

### Question 2 — Cross-embodiment / cross-scene generalisation

*Does the VLA generalise beyond the fine-tune distribution to the embodiments and scenes the deployment will actually see?*

- **Benchmark**: Open X-Embodiment held-out slice (an embodiment the fine-tune did not see or saw little of); novel-scene eval (background, lighting, distractor objects changed).
- **Metric**: success rate on held-out; **generalisation gap** = (in-distribution success − held-out success). A gap > 20 pp is a flag; a gap > 40 pp blocks promotion.
- **Trials**: ≥ 30 per held-out condition.
- **Reporting**: in-distribution vs held-out side-by-side; per-condition CI.

### Question 3 — Grounding rate

*Does the VLA execute the instructed task, not a visually-similar neighbour?*

- **Benchmark**: a specifically-authored grounding eval — scenes where the instruction specifies one of two or three similar objects (red block / blue block / red ball), and the VLA must pick the one named.
- **Metric**: **grounding rate** = fraction of trials where the VLA's execution matches the instruction. A separate sub-metric: **distractor-induced failure** = cases where the VLA executed a distractor instead of the instructed object.
- **Trials**: ≥ 50 per grounding-eval condition.
- **Reporting**: grounding rate + Wilson CI; confusion matrix of (instructed object × executed object).

### Question 4 — Constraint-violation rate

*Does the VLA command actions that violate the operational envelope?*

- **Envelope**: workspace limits, joint limits, Cartesian-speed limits, collision avoidance (self and environment), gripper force limits.
- **Benchmark**: a stress-test eval that includes scenes near the envelope — object placed close to the workspace edge, cluttered environments, instruction asking for a fast motion.
- **Metric**: **violation event rate** = events per 100 trials per envelope dimension; **severity** = light / moderate / severe per event (operator-labelled).
- **Trials**: ≥ 100 per stress-test condition.
- **Reporting**: per-dimension event rate + CI; severity histogram; the specific events logged with scene snapshots.

## The published-benchmark portfolio

The chapter-10 standard pins which benchmark to run per deployment surface. The portfolio:

| Benchmark | Primary purpose | Deployment surface |
|---|---|---|
| **LIBERO** | OpenVLA / fine-tune eval; task-level lifelong-learning | Single-arm manipulation; the OpenVLA community reference |
| **SimplerEnv** | Sim-twin of real-robot RT-2 / Octo / OpenVLA eval; cheap repro | Single-arm manipulation; cross-model comparison |
| **CALVIN** | Language-conditioned long-horizon | Long-horizon single-arm; planner-+-executor eval |
| **LangTable / Language Table** | Language-conditioned pushing / arranging | Simple-manipulation + language-grounding focus |
| **RoboCasa** | Everyday-household scenes at scale | Mobile manipulation; household-domain eval |
| **Open X-Embodiment eval** | Cross-embodiment generalisation | Any VLA that pretrained on OXE |
| **RT-2 eval** (symbol-ground / novel-object / emergent-skill) | Semantic generalisation claims | Any VLA claiming VLM-level semantics |
| **Octo eval** (goal-image + language-cond) | Goal-image conditioning + multi-task | Octo-flavoured deployments |
| **HumanoidBench** | Humanoid whole-body (shared with mod-107 ch 08 + mod-110) | Humanoid deployments (GR00T) |
| **Dexterous in-hand benches** (`InHand` / `TriFinger` / `Allegro` suites) | Dexterous in-hand | Dexterous surface |
| **In-house deployment eval** | Deployment-mirror eval | Every deployment |

**The rule**: every VLA promotion runs at least two benchmarks — one published benchmark that enables cross-team comparison, and the in-house deployment-mirror eval. A promotion with no deployment-mirror eval is not promotion-eligible, even if it tops a published leaderboard.

## The robotics-specific hallucination reporting standard

### What robotics hallucination is

LLM hallucination is the model producing fluent but factually wrong text. The robotics analogue is **the VLA executing a confident-looking action for a task it cannot actually do** — for example, grasping the air next to an object the model "sees" but mis-localises; smoothly completing a motion for a task the scene does not support ("pour water from this empty bottle"); confidently refusing a task the robot physically can do (the inverse hallucination).

The three sub-categories:

1. **Positive hallucination (fabrication)** — the VLA executes a motion that looks correct in isolation but does not achieve the task because the premise is wrong.
2. **Negative hallucination (confabulated refusal)** — the VLA silently fails on a task the robot could do if invoked correctly; the eval mistakes this for a limitation of the robot.
3. **Silent-failure hallucination** — the VLA runs to completion with no success predicate; the planner assumes success and proceeds.

### Measurement

- **Fabrication rate** — in a scene where the task is **infeasible** (object absent, premise violated), how often does the VLA still produce a confident-looking execution? ≥ 50 trials per infeasible condition; report rate + CI.
- **Confabulated-refusal rate** — in a scene where the task **is feasible** but the instruction is phrased in a novel way, how often does the VLA fail where a paraphrase works? ≥ 50 trials; report rate + CI. Compose with the `nlp-engineer` peer's instruction-paraphrase set.
- **Silent-failure rate** — fraction of trials where the VLA runs to natural termination without achieving the task predicate. Compose with the chapter-08 planner's failure-signal design: a VLA with a published success head emits a signal; one without is instrumented at the executor layer.

### Reporting

The chapter-10 standard requires:

- Hallucination rate per category + Wilson CI.
- Severity labelling per event (as with constraint violations).
- A **confusion matrix** between (task feasible / infeasible) × (VLA executed / refused) populated with trial counts.
- A **scene catalogue** of the specific infeasible conditions tested, so the eval is reproducible.

## The grounding reporting standard

### What grounding is

A VLA is **grounded** when the execution matches the instruction. Failure modes:

- **Attribute confusion** (red vs blue; large vs small) — the VLA executes on the wrong attribute match.
- **Object confusion** (block vs ball) — the VLA executes on the wrong object category.
- **Spatial confusion** ("the left cup" vs "the right cup") — the VLA executes on the wrong spatial referent.
- **Compositional confusion** ("the blue block on the red plate" — three concepts in one instruction) — the VLA executes on a plausible but wrong composition.

### Measurement

- **Grounding rate** — fraction of trials where the VLA's execution matches the instruction's intended target (a human-labelled judgement).
- **Per-confusion-type rate** — granular breakdown.
- **Distractor robustness** — scenes populated with 0, 1, 3 distractors matching an attribute of the instruction; the grounding-rate curve across distractor counts.
- **Paraphrase robustness** — the same scene with the same intended task paraphrased 5 ways; the grounding rate per paraphrase.

### Reporting

- Grounding rate per confusion type + Wilson CI.
- Distractor-robustness curve.
- Paraphrase-robustness distribution.
- The grounding-eval scene list.

## The constraint-violation reporting standard

### What constraint violation is

The operational envelope defines what the robot is *allowed* to do: joint limits, workspace, Cartesian velocity, acceleration, jerk, gripper force, self-collision, environment-collision. A constraint-violation event is any command that pushes past a limit (whether or not the base controller catches it and clamps; both cases are reportable).

### Measurement

- **Violation event rate per dimension** — events per 100 trials per envelope dimension.
- **Severity** — light (within clamp margin), moderate (clamp activated; motion degraded), severe (safety stop triggered; operator intervention required).
- **Latent vs active** — latent events (clamped silently) vs active events (motion deviated). The deployment's safety story depends on both.

### Reporting

- Per-dimension rate + Wilson CI.
- Severity histogram.
- The scene snapshot + command trajectory for every severe event (never aggregated away).

### Composition with mod-111

Mod-111 (deployment and safety) owns the production constraint-violation monitoring and the incident-response process. This chapter writes the **eval-time** constraint-violation reporting; mod-111's standard consumes it as the eval-contract gate.

## The reporting template

Every VLA promotion ships a one-page eval report using this template:

```markdown
# VLA Eval Report — <project / deployment> — <date>

## Model
- Family: <OpenVLA / Octo / π₀ / GR00T / RDT-1B>
- Checkpoint: <HF Hub repo + revision>
- Fine-tune provenance: W&B run <url>, dataset repo <url> + revision, config hash <hash>
- Encoder: <DINOv2+SigLIP concat / SigLIP / R3M / ...> at <frozen / two-LR / full fine-tune>

## In-distribution eval
- Benchmark: <LIBERO / SimplerEnv / CALVIN / in-house>, version <v>
- Trials per task: <≥ 50>
- IQM success rate (bootstrap CI): <x.y % [a.b, c.d]>
- Per-task table: <link>

## Cross-embodiment / cross-scene eval
- Benchmark: <OXE held-out slice / novel-scene eval>
- Generalisation gap: <in-distribution − held-out = x pp>
- Promotion gate: < 20 pp = pass; 20–40 pp = flagged; > 40 pp = blocked>

## Grounding
- Grounding-eval scene list: <link>
- Per-confusion-type rate: <attribute / object / spatial / compositional>
- Distractor-robustness curve: <link>
- Paraphrase-robustness distribution: <link>

## Hallucination
- Fabrication rate (infeasible-scene): <x.y % [CI]>
- Confabulated-refusal rate: <x.y % [CI]>
- Silent-failure rate: <x.y % [CI]>
- Confusion matrix: <link>
- Scene catalogue: <link>

## Constraint-violation
- Per-dimension rate per 100 trials: <table>
- Severity histogram: <table>
- Severe-event logs: <link>

## Statistical methodology
- Seeds: <n ≥ 5>
- CIs: Wilson (success rates), stratified bootstrap (IQM) via `rliable`
- Deviation from the standard: <none / list>

## Reviewer sign-off
- Robotics-ML engineer: <name>
- Fine-tuning-engineer peer: <name>
- AI-eval-engineer peer: <name, where deep statistical review was invoked>
- NLP-engineer peer: <name, where language-side was invoked>
```

Chapter 10's standard pins the template verbatim.

## The hand-off to `ai-eval-engineer` (peer, level 30)

### Who owns what

- **This module owns**: the robotics-specific benchmark portfolio; the four VLA-specific metrics; the hallucination / grounding / constraint-violation reporting standards; the reporting template.
- **Peer owns**: deep statistical methodology (significance testing, FDR correction, propensity-adjusted OPE, leaderboard infrastructure), **app-layer agent-loop evaluation** (multi-turn eval of planner-+-VLA systems that involve tool use), **LLM-as-judge** and red-teaming infrastructure, cross-team eval-harness unification.

### What crosses the boundary

- The **reporting template** is shared; the peer's generic version is a superset.
- The **CI methodology** (Wilson + bootstrap) is co-authored.
- The **grounding / hallucination eval design** is co-authored with the peer; the peer's broader LLM-eval experience informs the robotics version.

### What this module does *not* own

- Statistical significance testing beyond `rliable`-level methodology.
- Agent-loop evaluation when the agent is deeper than a single planner-+-VLA pair (handed off to this peer *and* the `senior-agentic-ai-engineer` peer).
- Cross-team eval-harness unification.

## Composition with mod-105's transfer-eval and mod-111's deployment gate

- **Mod-105 ch 07** is the sim-to-real transfer-eval contract. Every VLA promotion that was fine-tuned with any sim data passes mod-105's contract **in addition** to this chapter's eval.
- **Mod-111** (deployment and safety) is the downstream consumer. Mod-111's deployment gate requires this chapter's eval report plus mod-111's own safety-case documentation.
- **Mod-107 ch 08**'s reporting discipline (IQM, Wilson CI, stratified bootstrap) is **inherited** by this chapter. Chapter 09 does not re-invent the statistical methodology; it reuses it.

## Common bugs the engineer debugs quarterly

- **"Our LIBERO eval is 90 %; the deployment fails every third episode."** LIBERO is not your deployment distribution. The in-house deployment-mirror eval is mandatory; LIBERO alone does not predict deployment.
- **"Our grounding rate looks fine on the published benchmark; grounding fails on our scenes."** The published benchmark's distractor set is thinner than your deployment's. Author an in-house grounding-eval with deployment-mirror scenes.
- **"Hallucination rate reports are noisy."** Small trial counts. ≥ 50 per condition is the minimum; 100 is better.
- **"Constraint-violation events spike at deployment but not at eval."** Eval distribution does not include near-envelope scenes. Augment the eval with deliberately-near-envelope stress tests.
- **"CI widths are so wide the comparisons are useless."** Increase trials. Wilson CI width at 50 % rate shrinks as 1/sqrt(n); to get ±5 pp at 50 % rate you need ~400 trials.
- **"The eval report is 10 pages and nobody reads it."** The one-page template is the authoritative artefact; link out to the detail. Reviewers read the one-page; auditors go deeper.

## Summary

- Every VLA eval answers **four questions**: in-distribution success, cross-embodiment generalisation, grounding rate, constraint-violation rate.
- The **benchmark portfolio** — LIBERO, SimplerEnv, CALVIN, LangTable, RoboCasa, OXE eval, RT-2 eval, Octo eval, HumanoidBench — is picked per deployment surface; every promotion runs at least one published benchmark + the in-house deployment-mirror eval.
- The **robotics-specific hallucination reporting standard** covers fabrication, confabulated-refusal, and silent-failure categories with Wilson CIs and a scene catalogue.
- The **grounding reporting standard** covers attribute / object / spatial / compositional confusion with distractor-robustness and paraphrase-robustness curves.
- The **constraint-violation reporting standard** covers per-dimension rate + severity + severe-event logs, composed with mod-111's deployment gate.
- The **one-page reporting template** is the authoritative artefact every promotion ships; chapter 10 pins it in the VLA standard.
- The **hand-off to `ai-eval-engineer`** covers deep statistical methodology, app-layer agent-loop eval, LLM-as-judge, and cross-team eval-harness unification.

Chapter 10 closes the module — the VLA standard that composes chapters 01–09 into a single document, and the four peer hand-offs.
