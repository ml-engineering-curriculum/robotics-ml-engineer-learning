# exercise-08: VLA Eval Plan Authoring

**Estimated effort:** 4 hours

## Objective

Author the **VLA evaluation plan** for a hypothetical (or your team's actual) deployment, implementing chapter 09's four-question framework at a depth that is defensible at a design review. Deliver the full artefact set: the one-page eval report template filled in for your deployment; the grounding-eval scene catalogue; the hallucination-eval infeasible-scene catalogue; the constraint-violation stress-test design; and a worked example of the chapter-09 standard applied to a real-or-simulated VLA.

The exercise is the authoring complement to the measurements you took in exercises 02–07. By the end of it, you have an eval plan you can hand to the `ai-eval-engineer` peer (level 30) as the robotics-side contract they consume.

## Prerequisites

- Chapter 09 of this module (mandatory); chapter 10 for the standard template.
- Mod-107 ch 08 for the inherited RL reporting discipline (IQM, Wilson CIs, bootstrap).
- Prior exercises (02, 03, 04, 05, 07) provide the measurements that populate the plan.
- Tooling: `rliable`, `scipy.stats` (Wilson / Clopper-Pearson), `wandb`; LaTeX / markdown for the one-pager.

## Problem statement

### Part A — Pick a deployment and scope the plan

Pick a target deployment. Three recommended options:

1. **A single-arm Franka pick-and-place deployment.** Easy; exercises 02 / 06 feed it.
2. **A mobile Stretch household deployment.** Moderate; exercise-02 / 07 feed it.
3. **A humanoid upper-body manipulation deployment.** Harder; exercise-05 feeds it.

Produce `deployment-scope.md` with:

- The deployment surface (one of the four from chapter 01).
- The target VLA family (per chapter 10's rubric).
- The operational envelope (speed, workspace, safety limits).
- The deployment-mirror eval slice (what scenes are "in distribution"?).

### Part B — Author the grounding-eval scene catalogue

For your deployment:

- Author **≥ 10 grounding-eval scenes** spanning the four confusion types from chapter 09 (attribute, object, spatial, compositional).
- For each scene, specify: the setup, the target object, the distractor(s), the instruction, the expected VLA execution.
- Author **5 paraphrases** per scene (so each scene has an instruction × 5 phrasings).
- Pin the scenes in `grounding-scene-catalogue.md` with a scene ID per scene.
- State the trial count per scene (≥ 50 per chapter 09).

### Part C — Author the hallucination-eval infeasible-scene catalogue

For your deployment:

- Author **≥ 5 infeasible scenes**: scenes where the task-as-specified is impossible (object absent; premise violated; action physically blocked).
- Author **5 feasible-but-paraphrased scenes**: scenes where the task is feasible but the instruction uses a phrasing the VLA may not have seen (for the confabulated-refusal measurement).
- For each scene, specify the expected correct VLA behaviour (fabrication case: should refuse; refusal case: should attempt).
- Pin the scenes in `hallucination-scene-catalogue.md`.

### Part D — Author the constraint-violation stress-test design

For your deployment:

- Author **≥ 3 near-envelope stress-test scenes**:
  - One placing the task near the workspace edge.
  - One with heavy clutter risking collision.
  - One demanding a fast motion near the Cartesian-velocity limit.
- For each scene, specify:
  - The envelope dimensions at risk.
  - The measurement protocol (how the violation event is detected — base-controller clamp log, vision-based collision detector, or operator labelling).
  - The severity labelling scheme.
- Pin the design in `constraint-violation-stress-design.md`.

### Part E — Compile the one-page eval report template

Reproduce chapter 09's one-page template filled in with your deployment's specifics as placeholders:

- Benchmark picks per the chapter-10 standard.
- Trial counts, CI method, seed count.
- The benchmark-portfolio list (LIBERO or SimplerEnv or CALVIN or in-house + your deployment-mirror slice).
- The promotion-gate thresholds (chapter 10 section 8).

Produce `vla-eval-report-template.md`.

### Part F — Worked example with real numbers

Pick one of the VLA models from your earlier exercises (OpenVLA from exercise-02, Octo from exercise-03, π₀ from exercise-04, or a published base). Apply the full eval plan from Parts B–D to that model:

- Run the grounding eval on ≥ 3 of your catalogue scenes (not all 10; this is the worked example).
- Run the hallucination eval on ≥ 2 infeasible scenes.
- Run the constraint-violation stress-test on ≥ 1 scene.

Fill the one-page report template with the measured numbers.

Produce `worked-example-eval-report.md`.

### Part G — AI-eval-engineer peer hand-off contract

In `ai-eval-peer-contract.md`, author the chapter-10 section 6d contract:

- Inputs from this module → the peer (benchmark portfolio, reporting template, eval-contract tags, robotics eval harness).
- Outputs from the peer → this module (statistical escalations, leaderboard infra, app-layer agent-loop eval harness, LLM-as-judge infra).
- Shared artefacts (reporting template, CI methodology, leaderboard submission).
- Escalation points — when a design-review significance question is "is this result significantly better than the baseline?" and chapter-09 headline metrics are ambiguous, the peer is authoritative.

### Part H — Rehearse the eval-report defence

In `rehearsal-notes.md`, write a 5-question Q&A you would use at a design review:

- "How did you pick the grounding-eval scenes? Are they deployment-mirror?"
- "What's your confidence interval width? Is it tight enough to defend promotion?"
- "You report a grounding rate of 85 %; what's the per-confusion-type breakdown?"
- "Why is the hallucination-eval scene count only 5? What's the Wilson CI width?"
- "What's the delta between your in-distribution eval and your deployment-mirror eval, and why is it acceptable?"

## Requirements

- `deployment-scope.md` names surface + VLA family + envelope + deployment-mirror.
- `grounding-scene-catalogue.md` lists ≥ 10 scenes × 5 paraphrases each.
- `hallucination-scene-catalogue.md` lists ≥ 5 infeasible + 5 feasible-paraphrased scenes.
- `constraint-violation-stress-design.md` names ≥ 3 near-envelope scenes with measurement protocols.
- `vla-eval-report-template.md` reproduces chapter 09's one-page template filled in.
- `worked-example-eval-report.md` reports measurements for ≥ 3 grounding + ≥ 2 hallucination + ≥ 1 constraint-violation scenes.
- `ai-eval-peer-contract.md` is the chapter-10 section 6d contract filled in with concrete artefacts.
- `rehearsal-notes.md` has 5 Q&A pairs.

## Starter guidance

- **The scene catalogues are the artefact that lives longest.** A good grounding catalogue is reused across every VLA fine-tune. Invest here.
- **Trial counts matter more than scene counts.** 10 scenes × 50 trials is tighter than 50 scenes × 10 trials; the Wilson CI narrows as 1/sqrt(n) per scene.
- **"Deployment-mirror eval" is the hardest to get right.** Your eval scenes should be as close as possible to deployment scenes in camera angle, lighting, object set, instruction phrasing. Mirror the deployment; do not improvise.
- **The hallucination categories require clear predicates.** For fabrication: "the task is impossible" needs an unambiguous reason (object absent; premise violated). For confabulated refusal: a feasible version of the task must exist as a known-good trace.
- **Constraint-violation detection** is often operator-labelled at eval time, especially for severe events. Budget the labelling time; automated detection (e.g. "command exceeded Cartesian velocity 1.2 m/s") catches some events but not all.
- **IQM + stratified bootstrap** requires `rliable`; pin the version. Wilson CI is in `scipy.stats.binomtest.proportion_ci`; choose Wilson explicitly, not the default Clopper-Pearson which is more conservative.
- **The template is authoritative.** The one-page report is what reviewers read. Everything else is backup.

## Acceptance criteria

- [ ] All eight artefacts produced.
- [ ] Grounding scene catalogue covers all four confusion types.
- [ ] Hallucination scene catalogue covers both fabrication and confabulated refusal.
- [ ] Constraint-violation stress-test covers 3+ envelope dimensions.
- [ ] Worked example reports measured numbers from a real VLA run.
- [ ] One-page report template matches chapter 09's template verbatim in structure.
- [ ] AI-eval peer contract names concrete inputs / outputs / shared artefacts.
- [ ] Rehearsal notes include 5 substantive Q&A pairs.

## Stretch goals

- **Expand to the full chapter 09 eval plan.** Run all catalogue scenes (not just the worked-example subset); report the full eval plan.
- **LLM-as-judge pilot.** Use an LLM to auto-label grounding outcomes from rollout videos. Measure agreement with human labels. Hand off to the AI-eval peer as evidence for or against scaling LLM-as-judge for the robotics case.
- **Benchmark-portfolio submission.** Submit your worked-example numbers to a shared leaderboard (LIBERO, SimplerEnv, CALVIN) following their submission convention. Note the provenance pins.
- **Deployment-mirror slice vs published-benchmark delta.** Author a specific comparison: "LIBERO success rate X %; our deployment-mirror success rate Y %; delta Z pp." This is the single most valuable eval evidence a design review can have.
- **Reproducibility audit.** Hand your eval plan + artefacts to a teammate; have them re-run the worked example. Report the reproducibility gap.
- **Hallucination-rate-over-fine-tune-length.** For a known VLA, eval hallucination rate at multiple fine-tune checkpoints. Does longer fine-tuning increase or decrease hallucination? (Chapter 05's "VQA-slice loss on post-train" claim is a prediction; measure it.)
