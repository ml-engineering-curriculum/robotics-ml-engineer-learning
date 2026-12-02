# The VLA Standard and the Four Peer Hand-Offs

## Motivation

Chapters 01–09 delivered the pieces: the per-deployment-surface decision rubric (ch 01), the RT-1 / RT-2 / RT-X foundational read (ch 02), the OpenVLA fine-tune recipe (ch 03), the Octo / π₀ / GR00T / RDT-1B walkthroughs (ch 04–06), the VLA visual-encoder standard (ch 07), the SayCan / CaP / ReKep composition (ch 08), and the VLA eval + hallucination / grounding / constraint-violation reporting standard (ch 09). At staff altitude, these are not shipped in isolation. The engineer ships **the VLA standard** — the single-document version of all of this that every team in the organisation reads, cites, and deviates from only after design review — and **the four peer hand-offs**: the `senior-agentic-ai-engineer` peer for deep agent orchestration, the `fine-tuning-engineer` peer for post-training recipes, the `nlp-engineer` peer for the language-side of the VLA, and the `ai-eval-engineer` peer for app-layer agent-loop evaluation.

This chapter writes all five artefacts: the standard and the four contracts.

## Learning objectives

- Author the **VLA standard** as a single living document that composes chapters 02–09 into per-deployment-surface decisions the organisation adopts.
- Defend the **per-surface family choice** at design review for mobile-manipulation, humanoid, bimanual-dexterous, dexterous-single-hand, and surgical surfaces.
- Author the **hand-off contract to `senior-agentic-ai-engineer`** (peer, level 40) — where this module's planner-+-executor composition stops and the peer's agent-orchestration machinery takes over.
- Author the **hand-off contract to `fine-tuning-engineer`** (peer, level 30) — the robotics-side inputs the peer consumes, the recipe-choice outputs the peer returns.
- Author the **hand-off contract to `nlp-engineer`** (peer, level 30) — the tokeniser / instruction-distribution / multilingual-support contract.
- Author the **hand-off contract to `ai-eval-engineer`** (peer, level 30) — the shared reporting template, the deep-statistical escalation, the app-layer agent-loop eval boundary.
- Describe the **evolution cadence** — how the standard is updated, who signs off, and how deviations are tracked.

## The VLA standard, as a template

The standard is a single document (`docs/robotics-vla-standard-vN.md` in the organisation's shared docs repo). It is version-controlled; every change is a reviewed commit; every policy promotion cites the standard version it was trained under.

### Template

```markdown
# Robotics VLA Standard — v<n>

**Authored by:** <staff robotics-ML engineer>
**Last review:** <date>
**Next review:** <date>
**Approval chain:** <peer robotics-ML engineers>
    + <senior-agentic-ai-engineer peer>
    + <fine-tuning-engineer peer>
    + <nlp-engineer peer>
    + <ai-eval-engineer peer>
    + <computer-vision-engineer peer, co-authoring the encoder grid>

---

## 1. Scope

This standard governs the Vision-Language-Action model recipe applied to
every deployment in <org> that is not covered by mod-106's IL program or
mod-107's RL program. It does not cover classical motion planners or
pure RL controllers; those are governed by mod-109 / mod-110 standards.

It applies to any deployment whose policy takes natural-language task
instructions at runtime, or that composes a pretrained generalist policy
with a deployment-specific fine-tune.

## 2. Decision rubric

<Reproduce chapter 01's per-deployment-surface table, specialised to the
team's deployment list.>

| Surface | First-choice VLA | Encoder | Planner (if long-horizon) | Chapter |
|---|---|---|---|---|
| Mobile manipulation | π₀.₅ | SigLIP (PaliGemma default) | SayCan / CaP | ch 05, 07, 08 |
| Humanoid | GR00T N1(.5) | SigLIP (GR00T default) | ReKep + mod-110 composition | ch 06, 08 |
| Bimanual dexterous | RDT-1B | SigLIP (RDT default) | CaP for scripted sequences | ch 06, 07, 08 |
| Dexterous single-hand | π₀ or RDT-1B | DINOv2+SigLIP concat (two-LR) | SayCan | ch 05, 06, 07 |
| Surgical | OpenVLA fine-tuned on in-house | DINOv2+SigLIP concat (full fine-tune) | Procedural (CaP) | ch 03, 07, 08 |
| Latency-critical | Octo-base | SigLIP | None (end-to-end) | ch 04, 07 |
| Language-flexible | OpenVLA | DINOv2+SigLIP concat (two-LR) | SayCan | ch 03, 07, 08 |

<One paragraph of rationale per row explaining the team-specific trade-off.>

## 3. Required artefacts per VLA promotion

- **Model checkpoint** (HF Hub repo + revision; or org registry equivalent).
- **Fine-tune provenance** — W&B / MLflow run; dataset repo + revision; config hash.
- **Encoder provenance** — co-signed with the CV peer.
- **LeRobot-formatted dataset** with Datasheet (mod-106 ch 07).
- **Eval report** matching chapter 09's one-page template.
- **Deployment plumbing contract** — action convention + camera ordering + instruction framing + latency budget.
- **Mod-105 sim-to-real transfer-eval contract** compliance (where sim data participated in fine-tuning).

## 4. Hyperparameter defaults per family

<One table per family (OpenVLA, Octo, π₀, GR00T N1, RDT-1B).>

<Values reproduced from chapters 03–06 as the team's starting point.>

## 5. Evaluation and reporting

Every VLA promotion runs the chapter-09 eval plan: in-distribution,
cross-embodiment, grounding, hallucination, constraint-violation.
Reporting via the chapter-09 one-page template. Statistical methodology:
IQM + stratified bootstrap (`rliable`) and Wilson CIs.

## 6. Peer hand-offs

### 6a. Hand-off to `senior-agentic-ai-engineer` (peer, level 40)
### 6b. Hand-off to `fine-tuning-engineer` (peer, level 30)
### 6c. Hand-off to `nlp-engineer` (peer, level 30)
### 6d. Hand-off to `ai-eval-engineer` (peer, level 30)
### 6e. Hand-off to `computer-vision-engineer` (peer, level 40)

<Each section is the contract below in this chapter, verbatim.>

## 7. Provenance keys every run tags

- `code_sha` — commit of the fine-tune repo.
- `config_hash` — hash of the fine-tune config.
- `family` + `pretrain_revision` — e.g. `openvla@hf=openvla/openvla-7b@main`, `pi0@openpi=v0.5.0`.
- `encoder_id` + `encoder_revision` — e.g. `dinov2+siglip-so14@prismatic=v1`.
- `dataset_repo_id` + `dataset_revision` (LeRobot).
- `oxe_subset_hash` — SHA of the OXE subset manifest used.
- `planner_id` + `planner_config_hash` (if composed with a planner).
- `llm_id` + `llm_version` + `prompt_hash` (if a planner uses an LLM).
- `seed` — the specific training seed.
- `hardware` — GPU type × count; wall-clock.
- `fine_tune_recipe` — e.g. `two-lr | full | lora_r32 | qlora_r16`.
- `sim_version` + `dr_config_hash` (where sim data participated).

## 8. Thresholds the standard defends by number

- **Seeds per reported number:** ≥ 5 for in-distribution eval.
- **Trials per published metric:** ≥ 50 per task for success-rate CIs.
- **Grounding rate:** ≥ 80 % per-confusion-type for promotion to production; 70–80 % flagged; < 70 % blocked.
- **Fabrication rate** (hallucination on infeasible scenes): < 10 % per infeasible condition for production; 10–20 % flagged; > 20 % blocked.
- **Generalisation gap** (in-distribution − held-out): < 20 pp for production; 20–40 pp flagged; > 40 pp blocked.
- **Constraint-violation severe-event rate:** 0 per 100 trials for production; any severe event blocks promotion pending incident review.
- **Deployment-mirror eval** is mandatory; absent → not promotion-eligible.

## 9. Deviation process

- Any deviation from the standard requires a design-review document
  committed alongside the fine-tune config.
- Deviations persistently applied → the standard is updated; a
  deviation is not a shortcut around a review.

## 10. Change log

<Date-sorted list of what entered / left the standard.>
```

The template is the staff-level deliverable the engineer defends at reviews, hands to new hires, and cites when onboarding a new peer team.

## Defending the per-surface family choice at design review

Reviewers will push on these specific decisions. The arguments the staff engineer should be ready with.

### "Why π₀.₅, not OpenVLA, for mobile manipulation?"

- π₀.₅'s pretraining distribution (10k hours of real robot data across Physical Intelligence's 68 embodiment / task variants, plus a slice of OXE) is broader on mobile-manipulation than OpenVLA's OXE-only pretrain.
- Flow-matching action head is ~5–10× cheaper to sample than diffusion at comparable quality; faster-than-OpenVLA inference without the discretised-action smoothing penalty.
- Two-LR post-training recipe is well-published; fine-tuning on a new embodiment in hours on a single GPU is a maintenance property.
- *Caveat*: PaliGemma language flexibility is below Llama-2-7B; language-heavy deployments trade off.

### "Why GR00T N1, not π₀, for humanoid?"

- GR00T's pretraining explicitly includes humanoid data; π₀'s does not.
- The dual-system architecture (VLM reasoning + diffusion action expert) matches the latency profile humanoid whole-body control needs.
- The Isaac ecosystem (Isaac Sim, Isaac Lab, Isaac Manipulator, Isaac Humanoid) is the production path for NVIDIA-stack humanoids and composes cleanly with GR00T.
- *Caveat*: GR00T is NVIDIA-stack-aligned; teams outside that stack have more integration work.

### "Why RDT-1B, not π₀, for bimanual-dexterous?"

- RDT-1B's pretraining over-weights bimanual data and the diffusion-head represents multi-modal action distributions that bimanual coordination demands.
- Diffusion-head is strongest where action distributions are genuinely multi-modal (multiple distinct motion plans can solve the task).
- *Caveat*: Diffusion-sampling latency is the production bottleneck; π₀ is the fallback when latency is a constraint.

### "Why Octo for latency-critical, not π₀?"

- Octo-base runs at 20–30 Hz on an A100 with chunking amortisation.
- π₀ at the same hardware is competitive but requires longer chunks (less reactive) to match latency.
- Octo's small-model variant (27 M) fits on edge GPUs; π₀ does not.
- *Caveat*: Octo's T5-small language tower is narrow; language-flexible deployments regress.

### "Why do we not use RT-2?"

- Closed-weights. Not reproducible.
- OpenVLA is the "RT-2 you can run"; adopt that instead.
- The chapter 02 foundational read is still required for terminology and ablation literacy; do not read RT-2 as a deployable system.

### "Why the 6–12 month lag behind the latest arXiv preprint?"

- The organisation's standard follows a 6–12 month lag behind the research frontier; this is deliberate.
- New VLAs produce impressive benchmark numbers; benchmarks are not deployments. The six-month lag is where reproducibility work happens.
- Deviations from the standard to try a new VLA family follow the deviation process in section 9.

## The hand-off to `senior-agentic-ai-engineer` (peer, level 40)

The peer owns the organisation's agent-orchestration discipline — tool-call schemas, multi-turn agent loops, long-horizon memory, external-service orchestration, tool-use evaluation, agentic-safety sandboxing. This module writes the **VLA-as-executor contract** the peer's agent framework calls into.

### Who owns what

```
                     +--------------------------------+
                     | Robotics-ML engineer (level 40)|
                     | (this module)                  |
                     |                                |
                     | - VLA family choice            |
                     | - fine-tune recipe             |
                     | - VLA inference / invocation   |
                     |   contract                     |
                     | - SayCan / CaP / ReKep with a  |
                     |   single-planner-one-VLA loop  |
                     | - robotics-specific eval       |
                     +---------------+----------------+
                                     |
                                     v
                     +--------------------------------+
                     | Senior-agentic-AI engineer     |
                     | (peer, level 40)               |
                     |                                |
                     | - multi-turn agent loop        |
                     | - tool-call schema design      |
                     | - external-service integration |
                     | - long-horizon memory / state  |
                     | - tool-use evaluation          |
                     | - sandboxed execution          |
                     | - agent-safety discipline      |
                     +--------------------------------+
```

### The VLA-as-executor contract

A one-page document that pins:

1. **VLA invocation API** — HTTP / gRPC / in-process call with a defined request / response schema. Request: `(instruction: str, scene_observation: images+proprio, timeout_s: float)`. Response: `(status: enum(SUCCESS|FAILURE|TIMEOUT|REFUSED), action_trajectory: list, scene_observation_after: images+proprio, success_predicate_evaluation: float)`.
2. **Failure signal** — the VLA's `status` field is authoritative. `FAILURE` means the VLA tried and did not reach the success predicate; `REFUSED` means the VLA declined to execute (e.g. the task is outside its instruction distribution). The agent loop uses these distinctly.
3. **Latency contract** — maximum wall-clock per invocation; the agent framework's timeout logic.
4. **Instruction distribution** — the VLA's instruction-distribution description (training-time phrasing + paraphrase set). The agent's planner must produce instructions inside this distribution; any instruction outside it should be rejected by the agent before invocation.
5. **Scene-observation schema** — the exact image count + resolution + camera order + proprio vector shape + coordinate frame. Changes require a peer-signed update.
6. **State visibility** — the VLA is stateless between invocations. All state the agent needs lives in the agent framework.
7. **Safety envelope** — the agent framework must not invoke the VLA on tasks outside its safety envelope (e.g. tasks that the mod-111 safety case does not cover).

### What crosses the boundary

- **The VLA invocation API** is shared language; both roles consume it.
- **Chapter 08's composition patterns** (SayCan, CaP, ReKep) are available to the peer's agent framework as building blocks; the peer builds the deeper agent loop on top.
- **Chapter 09's eval** of the VLA is the floor; the peer's agent-loop eval is a separate contract.

### What this module does *not* own

- Multi-turn LLM-in-the-loop with external tools.
- Tool-call schema design beyond VLA invocation.
- Long-horizon memory across conversations or sessions.
- Agent-safety sandboxing of the tool-execution layer.

## The hand-off to `fine-tuning-engineer` (peer, level 30)

Chapter 03 wrote the sketch. This section pins it formally.

### Who owns what

- **This module owns**: the LeRobot-formatted robot dataset, the OXE subset selection, the robotics eval harness (chapter 09), the action-decoding spec, the per-family starting-point configs.
- **Peer owns**: the recipe choice (full / LoRA / QLoRA / RLHF / DPO); the hyperparameter sweep; the quantisation recipe for deployment; the deeper SFT / PEFT / DPO infrastructure.

### The contract

1. **Input** — LeRobot-formatted dataset (mod-106 ch 07) with Datasheet; the OXE subset manifest (list of OXE dataset IDs + revisions + rationale); the target family + starting-point config; the robotics eval harness; the action-decoding spec; a reward or preference model if RLHF / DPO is in scope.
2. **Output** — the fine-tuned checkpoint; the recipe-choice rationale; the hyperparameter sweep report; the generic-eval report + the robotics eval report; the quantisation recipe if applicable.
3. **Shared** — the run metadata (W&B / MLflow with chapter-10 provenance keys); the dataset revision pointer; the eval reports.
4. **Escalation** — when a fine-tune regresses on this module's robotics eval harness, the peer re-runs with a different recipe; when the regression persists, the standard's deviation process kicks in.

### Cross-link to mod-106 ch 09

Mod-106 chapter 09 already ships the hand-off contract for IL-head post-training to this peer. The VLA extension of that contract is a **superset**: the same peer owns both; the inputs and outputs are family-specific. Chapter 10's standard pins the two together.

## The hand-off to `nlp-engineer` (peer, level 30)

### Who owns what

- **This module owns**: the robotics-side language contract — the deployment's instruction distribution, the task-vocabulary, the grounding eval, the paraphrase robustness eval.
- **Peer owns**: the tokeniser choice (when a VLA swap-in is considered that changes the tokeniser); the prompt formatting conventions; the instruction-tuning data (if the deployment needs language-side SFT separately from the VLA fine-tune); multilingual support; PII detection in operator phrasing; the deeper NLP infrastructure.

### The contract

1. **Input from this module** — the deployment's instruction distribution (sample size ≥ 500 utterances); the task-vocabulary (names of objects, actions, locations the deployment covers); the grounding eval set; the paraphrase-robustness eval set.
2. **Output from the peer** — the instruction-augmentation set (paraphrases, novel phrasings); the tokeniser-version pin; the multilingual-support plan if multi-locale is in scope; PII-detection and redaction infrastructure.
3. **Shared** — the paraphrase eval set (the peer helps author; this module adopts).
4. **Escalation** — when the grounding eval regresses on paraphrase conditions, the peer owns the paraphrase-set extension; when the language-side of the VLA regresses on the peer's own eval, this module re-fine-tunes.

### Cross-link to chapter 09

The grounding, hallucination, and paraphrase-robustness measurements in chapter 09 are co-authored with this peer. Chapter 10's standard pins the peer sign-off on any new paraphrase or grounding eval slice.

## The hand-off to `ai-eval-engineer` (peer, level 30)

Chapter 09 wrote the sketch. This section pins it formally.

### Who owns what

- **This module owns**: the robotics benchmark portfolio; the four VLA-specific metrics (in-distribution, cross-embodiment, grounding, constraint-violation); the hallucination / grounding / constraint-violation reporting standard; the one-page reporting template; the robotics eval harness.
- **Peer owns**: deep statistical methodology (significance tests, FDR correction, propensity-adjusted OPE, leaderboard infrastructure); **app-layer agent-loop evaluation** when the agent is deeper than a single planner-+-VLA pair (co-ownership with the agentic-AI peer); LLM-as-judge infrastructure; cross-team eval-harness unification; red-teaming.

### The contract

1. **Input from this module** — the robotics benchmark portfolio + versions; the reporting template; the eval-contract tags; the robotics eval harness.
2. **Output from the peer** — the statistical-escalation reviews; the leaderboard-submission infrastructure; the app-layer agent-loop eval harness (shared with agentic-AI peer); the LLM-as-judge infra for grounding / hallucination labelling at scale.
3. **Shared** — the reporting template; the CI methodology (Wilson + bootstrap); the leaderboard submission.
4. **Escalation** — when a design review question is "is this result significantly better than the baseline?", the peer is authoritative.

### Cross-link to mod-107 ch 09

Mod-107 chapter 09 writes the hand-off to the `model-evaluation-engineer` peer; this module's hand-off is to the `ai-eval-engineer` peer. The two are distinct peers (the first owns the generic RL-eval methodology; the second owns the AI / agent-loop eval methodology). On overlap (e.g. a VLA + RL fine-tune), both peers co-sign.

## The hand-off to `computer-vision-engineer` (peer, level 40)

Chapter 07 wrote the sketch. This section pins it formally.

### Who owns what

- **This module owns**: the VLA-scale visual-encoder grid; the per-VLA integration convention; the two-LR fine-tune recipe; the swap-in regression tests on VLA eval benchmarks.
- **Peer owns**: the DINOv2 / SigLIP / SigLIP 2 / R3M / VIP / Voltron / MVP checkpoints the organisation uses; the generic backbone-eval harness; the per-release regression test against ImageNet / VQA / robotics IL benchmarks.

### The contract

1. **Input from the peer** — the backbone checkpoint + revision + generic-eval numbers.
2. **Output from this module** — the VLA-swap-in regression report on OpenVLA + Octo + π₀ at minimum.
3. **Shared** — the encoder grid; the new-encoder entry process (chapter 07 section "The co-authored artefact").
4. **Escalation** — when a new encoder is proposed, both sides co-sign the grid update.

### Cross-link to mod-106 ch 08

Mod-106 chapter 08 already ships the IL-side of this hand-off. The VLA-side (chapter 07) is a sibling extension; both sides of the grid stay in one document owned by the peer and co-authored by the robotics-ML side.

## Evolution cadence

The standard is a living document. Its cadence:

- **Per-promotion.** Every VLA promotion cites the standard version it was trained under.
- **Quarterly.** Reviewed by the authoring engineer and the approval chain (five peers plus robotics-ML peers). Deviations accumulated during the quarter are promoted to the standard or marked as justified exceptions.
- **On deviation.** A deviation applied more than three times → promoted or corrected at source.
- **On external change.** A new published VLA that supersedes a current choice is reviewed within one quarter. The 6–12 month lag is deliberate; reviews shorter than that burn credibility with unreproducible claims.
- **On peer change.** If any of the five peers changes a contract on their side, this standard's corresponding section is updated with the peer's sign-off.

Mod-112's program-leadership chapter picks up the organisational cadence; this chapter writes the per-standard mechanics.

## Common failure modes of the standard itself

- **"The standard says π₀.₅ but our mobile-manipulation team uses OpenVLA."** Section 2's rubric must capture defensible team choices; if OpenVLA is the right pick for a specific team's constraints (e.g. language flexibility), update the rubric row rather than treating it as deviation.
- **"The decision rubric is too coarse; a team on a new surface cannot find themselves."** Add a row; do not force-fit.
- **"Deviation process is a dead letter."** Peer approval for promotion requires standard citation; promotion gating enforces it.
- **"The standard is a 100-page PDF nobody reads."** One page per section, under 25 pages total. Link out to the chapters for depth.
- **"Peer hand-offs are dead letters."** Fix: all five peers attend the quarterly review; peer-change notifications are a tracked channel, not an ad-hoc email.
- **"The hand-off contracts overlap and the ownership is unclear."** Example: a deployment's language-side has both `nlp-engineer` and `fine-tuning-engineer` involvement if a language-side SFT is co-authored. Standard section 6 must define primary vs secondary ownership per contract.

## Summary

- The **VLA standard** is a single, versioned, co-signed document that composes chapters 02–09 into per-deployment-surface decisions the organisation adopts. It is the staff-level deliverable.
- The standard defends **π₀.₅ for mobile-manipulation**, **GR00T N1 for humanoid**, **RDT-1B for bimanual-dexterous**, **π₀ / RDT-1B for dexterous-single-hand**, **OpenVLA for surgical and language-flexible**, and **Octo for latency-critical**. Rationales are specific enough to survive design review.
- The **four peer hand-offs** — `senior-agentic-ai-engineer`, `fine-tuning-engineer`, `nlp-engineer`, `ai-eval-engineer` — plus the co-authoring with `computer-vision-engineer` pin the ownership boundaries this module operates against.
- The **evolution cadence** — per-promotion, quarterly, on-deviation, on-external-change, on-peer-change — keeps the document current without letting it drift silently.
- Every VLA promotion cites the standard version it was trained under; every deviation follows the deviation process.

This chapter closes mod-108. The remaining module artefacts — exercises and resources — give the reader the hands-on practice to internalise what the standard asks for.
