# exercise-07: SayCan, Code-as-Policies, ReKep — Grounded Planning

**Estimated effort:** 6 hours

## Objective

Compose a **VLA + planner** stack and run end-to-end long-horizon tasks on a simulated (or real) scene. Implement **one of the three** planners from chapter 08 — SayCan, Code-as-Policies, or ReKep — pair it with the fine-tuned VLA from exercise-02 (or a published base model), and demonstrate a long-horizon success rate with closed-loop replanning on failure.

The exercise is the hands-on validation of the chapter 08 composition claim: a VLA executes subtasks; a planner composes them. Doing this well sharpens the hand-off boundary to the `senior-agentic-ai-engineer` peer — you will see first-hand where this module's planner composition stops and the peer's agent-orchestration depth begins.

## Prerequisites

- Chapter 08 of this module (mandatory); chapter 09 for the grounding eval.
- A fine-tuned VLA (from exercise-02) or a base OpenVLA / Octo / π₀ / Octo-small checkpoint.
- A simulated environment that supports multi-step tasks: CALVIN, LIBERO-long, SimplerEnv, or a custom LeRobot sim scene.
- Access to a capable LLM via API for the planner's language-side — Claude, GPT, or an equivalent. **Pin the version** at the start of the exercise and log the version with every planner invocation.
- Python 3.10+; dependencies per your chosen VLA.

## Problem statement

### Part A — Pick a planner + long-horizon task

Pick **one** planner from chapter 08:

1. **SayCan** — value-grounded LLM plan; VLA executes primitives. Easiest to implement end-to-end if your VLA has a value head or you can approximate one.
2. **Code-as-Policies** — LLM emits Python that calls parameterised skills. Easiest to debug because the plan is code.
3. **ReKep** — LLM names keypoints; a classical motion planner solves constraints. Requires depth / segmentation infrastructure.

Pick **one** long-horizon task from a published long-horizon suite:

- **CALVIN** long-horizon chains (e.g. "move the block to the slider, open the slider, place the block inside, close the slider").
- **LIBERO-long** tasks.
- A custom multi-stage task in your sim environment.

Document the pick in `planner-task-pick.md` with rationale.

### Part B — Implement the planner + executor loop

Implement the chosen planner composed with your VLA as the executor.

**Minimum components**:

1. **Planner invocation** — LLM API call with the task instruction + current scene image; returns a plan (SayCan primitive, CaP Python, or ReKep keypoints+constraints).
2. **Subtask execution** — the VLA runs on the planner's output for a bounded time or until a success predicate.
3. **Success / failure signal** — the executor returns `SUCCESS`, `FAILURE`, `TIMEOUT`, or `REFUSED`.
4. **Replan loop** — on `FAILURE` or `TIMEOUT`, re-invoke the planner with the current scene and the plan history; retry a bounded number of times.
5. **Full-plan success predicate** — the end-of-task check that stops the loop on overall success.

Log every planner invocation with the LLM version, prompt hash, response, and execution trace.

### Part C — Rollouts

Run **≥ 20 rollouts** on the long-horizon task:

- Report **end-to-end success rate** with Wilson CI.
- Report **average subtasks completed per rollout**.
- Report **planner invocation count per rollout**.
- Report **replan rate** (fraction of rollouts that required at least one replan).

Produce `planner-executor-rollouts.md` with:

- The 20 rollout logs (compressed to a per-rollout summary table).
- The aggregate metrics with CIs.
- Side-by-side comparison with a **planner-less baseline** (if available) — run the VLA directly on the full long-horizon instruction; how often does it succeed without the planner?

### Part D — Grounding eval on the composed system

Apply chapter 09's grounding eval to the planner + executor composition:

- Author 5 scenes where the task is **genuinely ambiguous** (two possible targets; one instruction) and run each 10 times.
- Report whether the planner's natural-language decomposition resolves the ambiguity or propagates it.
- Report whether the VLA executes the intended target given the planner's instruction.

Produce `planner-grounding-eval.md`.

### Part E — Agentic-AI peer hand-off boundary

In `agentic-ai-handoff-boundary.md`, write a one-page document answering:

- What does your composed system **do**?
- What does it **not** do that would require agent-loop machinery (multi-turn language with the operator; external tool calls; long-horizon memory across sessions; task-decomposition from a conversational input)?
- What are the specific features you would ask the `senior-agentic-ai-engineer` peer (level 40) to own in a deeper build-out?
- What is the API contract you would ship to that peer — specifically, the VLA-as-executor invocation API chapter 10 section 6a defines?

### Part F — Failure-mode log

Author `planner-failure-modes-log.md` listing the specific failures you observed:

- Which planner failures were LLM-side (hallucinated skill, wrong decomposition)?
- Which were VLA-side (executed wrong subtask, failed silently)?
- Which were state-tracking-side (planner did not know the subtask failed)?
- Which were safety / envelope (constraint violation during execution)?

Cross-reference each failure to chapter 08's or chapter 09's failure-mode list.

## Requirements

- Planner + executor loop implemented and runs end-to-end.
- ≥ 20 rollouts logged; success rate + Wilson CI reported.
- Replan rate reported.
- LLM version + prompt hash logged per invocation.
- Grounding eval on composed system reported.
- Agentic-AI peer hand-off boundary document produced.
- Failure-mode log cross-references chapters 08 / 09.

## Starter guidance

- **Code-as-Policies is the easiest to debug.** The generated Python is a readable artefact; failures are often syntax or symbol errors.
- **SayCan requires an affordance value function.** The simplest version: train a tiny MLP on scene-image + instruction → success-probability from a small labelled dataset. Chapter 08 sketches the fallback.
- **ReKep requires depth + segmentation.** If your sim does not provide depth, either skip ReKep or use SAM-via-API to get segmentation.
- **The LLM version is a provenance key.** "Claude 4.7" or "GPT-5" plus the model-version date — pin it and log it. Running the same exercise next quarter without the pin is a common reproducibility failure.
- **Sandbox the Code-as-Policies executor.** A whitelist of allowed symbols; no `exec` without control; no `rm` or network calls. This is security, not convenience.
- **Replan on failure, bounded.** 3 replans max; after that, the task is a failure. Infinite replans mask bugs.
- **Measure the planner-less baseline.** For CALVIN or LIBERO-long, a direct VLA call on the full instruction is almost always worse than planner-+-executor; measuring the gap is the chapter 08 claim.

## Acceptance criteria

- [ ] `planner-task-pick.md` documents planner + task choice with rationale.
- [ ] Planner + executor loop implemented end-to-end.
- [ ] `planner-executor-rollouts.md` reports ≥ 20 rollouts with success rate + Wilson CI + replan rate.
- [ ] LLM version + prompt hash logged for every invocation.
- [ ] `planner-grounding-eval.md` reports grounding on ≥ 5 ambiguous scenes × 10 trials each.
- [ ] `agentic-ai-handoff-boundary.md` names what the composed system does / does not do.
- [ ] `planner-failure-modes-log.md` cross-references chapter 08 / 09 failure modes.

## Stretch goals

- **All three planners.** Implement SayCan, CaP, and ReKep on the same task; compare success rates and failure modes.
- **Inner Monologue variant.** Extend your planner with execution-feedback-to-LLM loops (chapter 08's "Inner Monologue" reference). Report the success-rate lift.
- **Switch LLM versions.** Run the same planner with two different LLM versions (e.g. Claude 4.7 vs Claude 4.6). Measure the delta; this is the version-drift evidence the chapter-10 standard requires.
- **Real-robot deployment.** Run the composed system on a real robot (if available). Expect the gap between sim and real to be significant; document the delta.
- **Planner-executor API formalisation.** Author the full VLA-as-executor invocation API (chapter 10 section 6a) as a FastAPI service. This is the artefact you hand to the `senior-agentic-ai-engineer` peer.
- **Sandbox implementation.** Write a hardened CaP executor that runs the generated Python in a sandbox (RestrictedPython, PySandbox, or a subprocess-based pattern). This is a prerequisite for anything near a production CaP deployment.
- **Failure-mode-driven planner redesign.** Pick one failure mode from Part F. Redesign the planner to address it; measure the lift.
