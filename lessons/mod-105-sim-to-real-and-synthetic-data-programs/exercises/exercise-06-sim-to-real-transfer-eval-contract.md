# exercise-06: Sim-to-Real Transfer-Eval Contract

**Estimated effort:** 2 hours

## Objective

Author a **production-ready sim-to-real transfer-eval contract** for the policy from exercises 01–05, run the three-regime eval harness against it, and produce the signed eval report mod-111's deployment gate accepts. The exercise is the *program-leadership* deliverable of the module — the piece that turns engineering work into a contract the organisation can rely on.

## Prerequisites

- Chapter 07 of this module (mandatory reading).
- Exercises 01 and 04 (you need a trained policy with W&B provenance + a Gazebo eval harness).
- Exercise 05 (strongly recommended; the benchmark sweep informs the OOD task set).
- Exercise 02 (optional; a residual-policy version of the policy makes the sign-off chain less trivial).
- Access to a shared git repo you can commit the contract to; GitHub (or equivalent) for the review commits.

## Problem statement

### Part A — Author the contract

1. Pick one policy class from your earlier exercises (e.g. "6-DoF arm pick-and-place on a tabletop with 5 YCB objects").
2. Produce `contracts/transfer_eval_contract_v1.yaml` following chapter 07's template exactly. Fill in every field:
   - `policy_class`, `robot_family`.
   - `training_distribution`: simulator version, benchmarks used, `dr_config_hash`, `sysid_file_hash`, ADR schedule artefact path.
   - Three eval regimes with task lists, episode counts, thresholds.
   - Perturbation-robustness: axes + per-axis seeds + acceptable drop.
   - Telemetry: required metrics, required videos, required provenance keys.
   - Safety invariants (kill-switch tested, torque-saturation tolerance, residual-magnitude cap).
   - Sign-off chain (three signers, all required).
3. Commit the file; capture its SHA256 as `contract_hash` and reference it in the sign-off commit template.

### Part B — Design the held-out task set

4. Produce `held_out_tasks/` with per-task specs — initial-state description, object set, success predicate, operator rubric.
5. Enforce the "no leakage" rule — the held-out task directory is on a path **the training config cannot read from**. Add a CI check: a script that greps the training config for any path that would include `held_out_tasks/`; CI fails if found.
6. Pin the rotation rule in the contract — when the held-out set is retired, the retirement is a contract commit.

### Part C — Run the three-regime eval

7. **Regime 1 — in-distribution sim.** Run 64 episodes × 3 tasks against the trained policy in Isaac Lab. Log per-task success.
8. **Regime 2 — in-distribution "real" (Gazebo nominal).** Run 20 episodes × 3 tasks in Gazebo with the digital twin set to the sysID-calibrated nominal from exercise 02.
9. **Regime 3 — OOD "real" (Gazebo perturbed).** Run 20 episodes × 3 OOD tasks from the held-out set; perturb one axis per task (new object category, new lighting, new initial pose range).
10. Log every failure as a W&B video.

### Part D — The perturbation report

11. Sweep four perturbation axes from the contract — pick the ones you added DR coverage for in exercise 01.
12. For each axis, run 32 episodes at each of five sweep points.
13. Plot success-rate-vs-axis curves; identify the operating boundary per axis.
14. Verify that each axis meets or exceeds the contract's `acceptable_drop_pp` (default 10 pp).

### Part E — The generalisation-gap report

15. Compute `gen_gap = success_rate_regime_2 − success_rate_regime_3`.
16. If `gen_gap > generalisation_gap_threshold_pp` (default 15 pp), produce an **attribution narrative** per OOD task: which axis is responsible, and what DR / sysID change would close it.

### Part F — The signed report

17. Produce `EVAL_REPORT_v1.md`:
    - Contract hash + policy checkpoint hash + training-run W&B URL.
    - Regime-1, 2, 3 success tables.
    - Perturbation sweep (plots + operating boundaries table).
    - Gen-gap headline + per-task breakdown + attribution paragraphs.
    - Safety-invariant check results (kill-switch, torque saturation, residual magnitude).
    - Sign-off status: your ML-owner sign-off (self-signed); safety-engineer / product-owner sign-offs stubbed with their rubric and a pending status.
18. Upload the report as a W&B Artefact `eval/report_v1`.
19. Open a PR against the contract repo; use the commit template (chapter 07) that forces the reviewer to answer one specific question — e.g. *"Which perturbation axis showed the largest drop and why?"* — before approving.

## Requirements

- `transfer_eval_contract_v1.yaml` is fully populated (every field) and committed.
- `held_out_tasks/` exists with 3+ task specs; the no-leakage CI check runs.
- Three-regime eval has been run; logs + videos in W&B.
- Perturbation report covers 4 axes × 5 points × 32 episodes = 640 episodes per policy.
- `EVAL_REPORT_v1.md` is uploaded as a W&B Artefact; the report references the contract hash and the checkpoint hash.
- The sign-off PR template includes the specific-question requirement.
- At least one PR review round has been completed (self-review is fine for the exercise, but the review must engage with the specific question).

## Starter guidance

- The hardest field to populate is `generalisation_gap_threshold_pp`. There is no "right" number — pick one and defend it in the report. 15 pp is a sensible default.
- The held-out task set must be *small* (3–5 tasks) and *specific*. Do not try to cover the full OOD distribution — that is a research project, not an acceptance threshold. The contract documents what *this* policy is expected to do.
- Attribution paragraphs are the part reviewers push back on. Be specific: "On the `low-light` task, success is 40 % vs the in-distribution 80 %. The lighting DR range at training was `U(500, 4000)` lux but the low-light task has mean 300 lux. Widen the DR range to `U(200, 4000)` and retrain."
- The no-leakage CI check is a 10-line Python script: load the training config, walk its file references, assert no path matches `held_out_tasks/*`. Treat it as a load-bearing guardrail.
- If your regime-1 (in-sim) numbers are below 90 %, the policy is not trained well enough to benefit from this contract. Fix training first; the contract is downstream of a working training run.
- Keep the report plain Markdown — do not Jinja-template it. Someone will read this in six months to debug a deployment and the fewer moving parts the better.

## Acceptance criteria

- [ ] `transfer_eval_contract_v1.yaml` committed; every chapter-07 field populated.
- [ ] Held-out task set with 3+ tasks + no-leakage CI check in place.
- [ ] Three-regime eval run; W&B logs with videos for all failures.
- [ ] Perturbation report with 4 axes × 5 points × 32 episodes.
- [ ] `gen_gap` computed and attribution narratives written for any OOD task where the regime-2 vs regime-3 delta is non-trivial.
- [ ] `EVAL_REPORT_v1.md` uploaded as a W&B Artefact; references contract hash + checkpoint hash.
- [ ] Sign-off PR opened with a specific-question gate; one review round completed.
- [ ] All provenance keys (chapter 05's eight) appear on the training run referenced in the report.

## Stretch goals

- **Mock the full sign-off chain.** Role-play the safety engineer and product owner reviews (or recruit teammates). Walk through the contract with each perspective; document what each would push back on.
- **Incident drill.** Pretend a field incident occurred ("the policy dropped a payload on scene X"). Trigger the on-incident contract-review path from chapter 07; add a new OOD task that captures scene X; version-bump the contract to `v2`.
- **Automation.** Produce a `make eval` target that runs the entire three-regime eval, publishes the W&B artefact, and opens a draft PR with the eval report body auto-filled. This is the shape mod-111's deployment gate consumes.
- **Multi-policy contract.** Extend the contract template to cover a policy *family* (e.g. a shared base + per-SKU residual) — write how the contract version increments when a new residual is added.
- **Contract-schema CI.** Validate the YAML against a JSON Schema; CI blocks commits that are missing fields. The schema is itself a shippable artefact.
- **Cross-reference LIBERO / COLOSSEUM.** Where your contract's perturbation axes overlap with a published benchmark, cite the benchmark numbers alongside yours.
