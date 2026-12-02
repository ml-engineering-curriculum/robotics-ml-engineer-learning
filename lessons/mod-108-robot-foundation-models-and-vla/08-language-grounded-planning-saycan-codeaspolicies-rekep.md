# Language-Grounded Planning — SayCan, Code-as-Policies, and ReKep

## Motivation

The chapter-01 rubric split task horizons into four ranges. For horizons under 20 seconds a VLA runs end-to-end. For the next range (20 s – 3 min; "clear this bookshelf"), the engineer composes an LLM-based planner that decomposes the task into VLA-executable subtasks and calls the VLA as a low-level executor. For the longer range (3 min+; "unload this dishwasher" or "assemble this kit"), the planner needs geometric constraints the LLM cannot produce by itself. For fully agentic multi-tool loops, the composition is a deep agent-orchestration problem this module hands off to the `senior-agentic-ai-engineer` peer.

This chapter ships the first two rows. It walks the three canonical planners — **SayCan** (the value-grounded LLM planner), **Code-as-Policies (CaP)** (the LLM-emits-Python planner), and **ReKep** (the keypoint-constraint geometric planner) — and writes the composition recipe with a VLA at the executor layer. It deliberately stops short of what the agentic-AI peer owns; chapter 10 writes the hand-off.

The staff-level framing: VLAs *execute* short tasks; they do not *plan* long ones. Long-horizon success is a *planner + executor* story, and the planner is as much a design artefact as the VLA. Three planners are worth defending at staff altitude because they carve out different parts of the long-horizon problem.

## Learning objectives

- Name the **three planners** the module defends — **SayCan**, **Code-as-Policies**, **ReKep** — and the horizon / scene-complexity each earns.
- Describe **SayCan** at engineer depth — affordance-value-grounded LLM plan generation, iterative subtask selection, and the VLA's role as the low-level executor.
- Describe **Code-as-Policies** at engineer depth — the LLM emits Python that calls a library of parameterised skills; replan on failure.
- Describe **ReKep** at engineer depth — keypoint-constraint planning with LLM-named keypoints and an optimisation-based motion planner satisfying them.
- Compose each planner with a VLA — define the failure signal the VLA emits, the replanning loop, and the state-tracking the planner maintains.
- Pin the **hand-off boundary** to the `senior-agentic-ai-engineer` peer — where this module's planner composition stops and the peer's agent-loop machinery takes over.
- Diagnose the **four cross-planner failure modes** — plan-executor-skill-mismatch, silent failure (VLA fails, planner does not replan), constraint-violation during execution, and hallucinated affordance.

## Reading pointers

### SayCan

- Michael Ahn, Anthony Brohan, Noah Brown, et al. *Do As I Can, Not As I Say: Grounding Language in Robotic Affordances* (**SayCan**). CoRL 2022. [arXiv:2204.01691](https://arxiv.org/abs/2204.01691). [say-can.github.io](https://say-can.github.io/).

### Code-as-Policies

- Jacky Liang, Wenlong Huang, Fei Xia, et al. *Code as Policies: Language Model Programs for Embodied Control*. ICRA 2023. [arXiv:2209.07753](https://arxiv.org/abs/2209.07753). [code-as-policies.github.io](https://code-as-policies.github.io/).

### ReKep

- Wenlong Huang, Chen Wang, Yunzhu Li, Ruohan Zhang, Li Fei-Fei. *ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation*. CoRL 2024. [arXiv:2409.01652](https://arxiv.org/abs/2409.01652). [rekep-robot.github.io](https://rekep-robot.github.io/).

### Background — LLM planners in robotics

- Wenlong Huang, Pieter Abbeel, Deepak Pathak, Igor Mordatch. *Language Models as Zero-Shot Planners*. ICML 2022. [arXiv:2201.07207](https://arxiv.org/abs/2201.07207). The pre-SayCan baseline.
- Danny Driess et al. *PaLM-E*. ICML 2023. [arXiv:2303.03378](https://arxiv.org/abs/2303.03378). Embodied VLM planning.
- Wenlong Huang, Fei Xia, Ted Xiao, et al. *Inner Monologue: Embodied Reasoning through Planning with Language Models*. CoRL 2022. [arXiv:2207.05608](https://arxiv.org/abs/2207.05608). The feedback-into-the-LLM pattern.
- Ishika Singh, Valts Blukis, Arsalan Mousavian, et al. *ProgPrompt: Generating Situated Robot Task Plans using Large Language Models*. ICRA 2023. [arXiv:2209.11302](https://arxiv.org/abs/2209.11302). A CaP-adjacent variant.
- Shirin Joshi, Sulabh Kumra, et al. *LLM-Grounder / VLMaps / NLMap*. The semantic-map grounding line.
- OpenAI / Anthropic / Google. *Tool-use + agent-framework papers.* <!-- needs-research: the specific tool-use evaluation benchmarks (τ-bench, GAIA, SWE-bench, etc.) the ai-eval-engineer peer uses; keep that boundary in the hand-off, not here --> Relevant for the agentic-AI peer hand-off; not re-authored here.

### Cross-reference

- RT-1 / RT-2 (chapter 02) — the SayCan + RT-1 and SayCan + RT-2 composition results.
- Chapters 03–06 — the five VLA families that can sit at the executor layer under any of the three planners.
- `senior-agentic-ai-engineer` peer track — deep agent orchestration authority.

## Why language-grounded planning composes with a VLA

A VLA takes a natural-language instruction and emits actions. That API makes it easy to compose: a planner that can *produce* natural-language instructions can drive a VLA. But three things have to be true:

1. **The planner's instructions are inside the VLA's instruction distribution.** If the planner emits "pick up the chartreuse spatula" and the VLA's training distribution never saw "chartreuse", the VLA will fail. Chapter 09's grounding eval measures the distribution match.
2. **The VLA emits a usable failure signal.** Long-horizon success requires detecting executor failure and replanning. A VLA that silently thrashes is a planner nightmare; a VLA that signals "I cannot execute this subtask" is composable.
3. **The planner has the state it needs.** Open-loop plans fail; closed-loop plans need the VLA (or the perception stack) to report the scene after each subtask. Chapter 03 of mod-103 is the perception-side of this story.

The three planners this chapter covers differ on how they generate instructions, how they close the loop, and what scene information they assume. The cross-row trade-offs determine which planner wins per deployment.

## SayCan — the affordance-value-grounded LLM planner

### What SayCan is

SayCan decomposes `"instruction"` into a sequence of pre-named primitive actions (e.g. `"find apple", "pick apple", "go to table", "put apple on table"`). At each step, the LLM proposes the next primitive based on the overall instruction and the history; a separate **affordance value function** scores how likely each candidate primitive is to succeed given the current scene (typically the VLA's own success-value head, or a separately-trained affordance model). The next primitive is chosen by the product of **LLM probability × affordance value**.

```
plan = []
for step in range(max_steps):
    candidates = ENUMERATED_PRIMITIVE_ACTIONS  # e.g. {find X, pick X, go to Y, place X on Y, ...}
    for c in candidates:
        p_llm[c] = LLM.p(c | instruction, plan)
        p_aff[c] = AFFORDANCE_VALUE_FN(c, current_scene)
    best = argmax(c, p_llm[c] * p_aff[c])
    if best == "done": break
    execute_with_vla(best)
    plan.append(best)
```

The affordance value function is the "Can" to the LLM's "Say". A plan step is only chosen if the robot can actually do it from the current state.

### Composition with a VLA

- The VLA is the **executor**. Each chosen primitive is fed to the VLA as the instruction; the VLA runs a short rollout (e.g. 5–15 seconds); the rollout ends on a success predicate or a timeout.
- The affordance value function is often the **VLA's own value head** (if the VLA family publishes one) or a separately-trained success-predictor conditioned on the scene image and the proposed instruction.
- Replanning is implicit — after each subtask, the LLM is re-invoked with the updated plan prefix; a failed subtask can be retried or skipped by adjusting the plan prefix.

### Where SayCan wins

- Tasks where the primitive-action vocabulary is finite and well-defined — kitchen cleanup, table-setting, mobile-manipulation chores.
- Deployments where the VLA (or a cheaply-trained affordance predictor) produces a usable value signal.
- Horizon ~20 s – 3 min; a handful of primitives.

### Where SayCan is weak

- Open-ended task vocabularies — if the primitive list is itself vague, SayCan's value-gating cannot fix it.
- Scenes where geometric constraints matter (fitting a block into a slot; aligning a tool) — SayCan has no geometric reasoning layer.
- Long-tail tasks where the value function is undefined or mis-trained.

### Failure modes

- **"The LLM wants to pick up the apple but the apple is behind the vase."** Affordance value catches this if the value function is trained on realistic scene conditions; a toy value function misses it.
- **"The VLA executes a different primitive than the plan asked for."** Grounding failure; chapter 09 catches it. Audit instruction distribution match.
- **"The plan loops forever."** The LLM's `"done"` predicate is mis-triggered. Add a hard turn-count cap and a success evaluator.

## Code-as-Policies — the LLM-emits-Python planner

### What Code-as-Policies is

The LLM does not emit a plan as natural language. It emits **Python code** that calls a curated library of parameterised skills. The engineer pre-defines the skill library (`pick(object)`, `place(object, surface)`, `navigate_to(location)`, `open(drawer)`, `wait(seconds)`); the LLM writes a program that composes them to accomplish the instruction. The program is executed by a Python interpreter in the robot's control process; each skill call invokes the VLA or a classical controller.

```python
# Example CaP output for "clear the table"
objects = detect_objects()
for obj in objects:
    if obj.on_table:
        pick(obj)
        place(obj, "bin")
if not any(obj.on_table for obj in detect_objects()):
    print("done")
```

The **skill library** is the design surface. More skills → more expressive plans, but also more surface area for the LLM to misuse. Pre-defining skills to have a safe default behaviour (e.g. `pick` returns `False` on failure rather than throwing) is the key engineering detail.

### Composition with a VLA

- Each skill call that is manipulation-flavoured dispatches to the VLA with a specific instruction derived from the skill's arguments: `pick(obj)` → VLA instruction "pick up the <obj>".
- Classical skills (navigation, waiting, sensing) dispatch to classical controllers (mod-103 perception + mod-102 base-controller + mod-104 ROS 2 interfaces).
- Replanning happens when a skill call returns failure — the loop or conditional in the generated code handles it, or the LLM is re-invoked with the trace to produce a repaired plan.

### Where Code-as-Policies wins

- Scenes with conditionals and loops ("clear the table" needs a loop over objects; "pour milk until half-full" needs a while loop with a sensor check).
- Deployments where the engineer trusts the LLM to write short Python but does not trust it to reason about geometric constraints.
- Horizon ~30 s – 5 min with scene complexity that justifies code.

### Where Code-as-Policies is weak

- Scenes with continuous geometric constraints (fitting a peg; aligning a tool) — Python-level control cannot express them.
- Deployments where the skill library is incomplete — the LLM will *hallucinate* a skill that does not exist if the required composition is awkward with the actual library.
- Latency — LLM-emit-code + execute is expensive; a tight loop is slow.

### Failure modes

- **"The LLM hallucinated a skill `retrieve_from_shelf(label)` that we do not have."** Sanitise the generated code before execution; abort on undefined symbols; expose the error to the LLM for a retry.
- **"The generated code works for one object and fails for three."** Unit-tested skill library + per-call timeouts; the Python code's loop will stall if `pick(obj)` hangs.
- **"We cannot audit what the LLM generated."** Log every generated program with the prompt and the execution trace; tag the run with the LLM version + prompt hash.
- **"The LLM wrote `rm -rf` into a Python eval context."** Sandboxed executor; whitelist of allowed symbols; no unrestricted `exec`. This is a security requirement, not a convenience.

## ReKep — the keypoint-constraint geometric planner

### What ReKep is

ReKep decomposes a manipulation task into a sequence of **stages**, each defined by a set of **keypoint-constraint** equations that must be satisfied at stage boundaries. An LLM (or a VLM) names the keypoints on the scene image and specifies the constraint functions; a classical optimisation-based motion planner then solves for a robot trajectory that satisfies each stage's constraints and transitions between stages.

```
Stage 1 ("grasp the mug"):
    keypoints: mug_handle (3D point extracted from the image via SAM or similar)
    constraint: distance(gripper_tip, mug_handle) < 2 cm
Stage 2 ("move the mug over the shelf"):
    keypoints: mug_centre, shelf_target
    constraint: distance(mug_centre, shelf_target) < 5 cm, gripper_closed
Stage 3 ("release"):
    constraint: gripper_open, mug_resting_on_shelf
```

The LLM's role is to **name keypoints and constraint functions** — not to plan the motion. The motion planner is a classical optimiser (e.g. constrained quadratic programming, or RRT-flavoured with constraint sampling) that lives at a layer below the LLM.

### Composition with a VLA

ReKep's publication uses classical motion planners rather than VLAs, but the composition is straightforward in principle: each stage becomes an instruction the VLA executes with the keypoint constraint as a reward or feasibility check; the stage-transition check re-invokes the VLA or hands back to the planner if the VLA fails.

Open-weights ReKep-with-VLA is not yet a published recipe at scale; the composition is an active area in 2026. <!-- needs-research: the state of ReKep + VLA composition in published 2026 results -->

### Where ReKep wins

- Scenes with continuous geometric constraints ("hang the mug on the hook"; "pour from the pitcher into the cup without spilling") where the keypoint description is natural and the constraint is a simple function.
- Deployments where the scene has rich 3D structure (depth cameras or RGB-D) and SAM-flavoured segmentation is available.
- Horizon ~1–5 min with 5–20 stages.

### Where ReKep is weak

- Scenes without a clear geometric abstraction (semantic-only tasks like "find the warmer-looking object") — ReKep's constraint vocabulary does not cover them.
- Deployments where the keypoint extractor is unreliable — SAM failures cascade into plan failures.
- Teams without 3D perception infrastructure (depth cameras, segmentation pipelines) — ReKep assumes them.

### Failure modes

- **"The LLM named a keypoint on the wrong object."** Keypoint extraction is only as good as the segmentation; add a verification step where the LLM confirms its keypoint choice against a cropped view.
- **"The motion planner cannot satisfy the stage constraint."** Either the constraint is infeasible (bad LLM naming) or the planner's search budget is insufficient. Log the failure; let the LLM revise the constraint or stage sequence.
- **"ReKep found a plan in sim; execution fails on real."** Depth-camera noise and segmentation drift. Mod-103's perception uncertainty discipline applies.

## The composition decision table

| Scene / task | Planner | Executor | Horizon |
|---|---|---|---|
| Finite primitives; mostly-independent subtasks | SayCan | VLA | 20 s – 3 min |
| Conditionals, loops, parameterised skills | Code-as-Policies | VLA + classical skills | 30 s – 5 min |
| Rich 3D scenes with geometric constraints | ReKep | Classical motion planner (today); VLA (emerging) | 1–5 min |
| Mixed agent-tool-use with external tools, multi-turn | Agentic-AI peer's agent loop | VLA + tools + other models | 5 min – hours |

The chapter deliberately stops at row 3. Row 4 is the hand-off.

## The hand-off boundary to `senior-agentic-ai-engineer`

Chapter 01 pinned this; chapter 10 writes the contract. The shape:

- **This module owns**: SayCan / CaP / ReKep composition with a VLA, up to a single-task planner-+-executor loop. The grounding eval, hallucination eval, and constraint-violation eval (chapter 09) cover the planner-+-executor system.
- **Agentic-AI peer owns**: the deep agent loop — multi-turn tool use; external-service calls; long-horizon memory; tool-use evaluation; LLM-as-judge; red-teaming; deep retry / recovery strategies. Their agent framework can call a VLA as one tool among many.
- **Boundary rule**: if the deployment has only a VLA and a single planner, this module ships the whole thing. If the deployment has a VLA plus external tools (a web search, a database, a notification service), the agent loop is the peer's.

The peer is not "someone to hand this to when it gets hard." The peer is the **authoritative owner** of the agent-orchestration discipline — tool-call schema design, multi-turn eval, safe-execution sandboxing, orchestration platforms. The hand-off is a *co-ownership* with clear seams.

## Common bugs the engineer debugs quarterly

- **"SayCan's affordance value is miscalibrated; it rejects valid primitives."** Train or recalibrate the value function on realistic scenes. Chapter 09's grounding eval surfaces this.
- **"CaP-generated code imports a module that does not exist."** Sanitise generated code; allow-list imports; expose linter failures to the LLM for a retry.
- **"ReKep's keypoint detection is flaky."** Depth-camera noise or SAM failures; add a verification step and a replan trigger. Perception uncertainty from mod-103 applies.
- **"The planner gives a plan; the VLA fails on step 2; the planner does not replan."** Missing failure signal. Instrument the VLA executor to return a success boolean per subtask; wire it into the planner's loop.
- **"We cannot audit what the LLM generated at 3 am two weeks ago."** Log every LLM call with prompt + response + plan trace; tag with prompt hash + LLM version. This is a reproducibility requirement, not a convenience.
- **"The VLA executed a visually-similar but semantically-wrong subtask."** Grounding failure; chapter 09 catches it. Audit the planner's generated instruction distribution; augment the VLA's instruction vocabulary.
- **"We wired in GPT-5 last week and plan quality regressed."** LLM version drift. Pin the LLM version per deployment; regression-test on the planner's eval suite before swapping.

## Summary

- **SayCan, Code-as-Policies, ReKep** are three planners this module composes with a VLA at the executor layer. They cover horizons from ~20 s to ~5 min and scene complexities from finite-primitive to rich-geometric.
- **SayCan**: value-grounded LLM plan; VLA executes primitives. For finite-primitive-vocabulary tasks.
- **Code-as-Policies**: LLM emits Python; parameterised skill library; VLA executes manipulation skills. For scenes with conditionals / loops.
- **ReKep**: LLM names keypoints + constraints; classical motion planner solves; VLA composition is emerging. For rich-geometric scenes.
- **Composition** needs a failure signal from the VLA and a closed-loop replan; open-loop composition fails on anything non-trivial.
- The **hand-off to `senior-agentic-ai-engineer`** covers deep agent orchestration — multi-turn tool use, external services, long-horizon memory. Chapter 10 writes the contract.
- **Four cross-planner failure modes** — plan-executor mismatch, silent failure, constraint violation, hallucinated affordance — form the composition debug checklist.

Chapter 09 shifts to evaluation — the plan every VLA-with-planner promotion is gated on, and the robotics-specific hallucination / grounding / constraint-violation reporting standard the module ships.
