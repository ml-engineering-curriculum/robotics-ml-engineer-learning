# mod-112-staff-scope-robotics-ml-program-leadership: Staff-Scope Robotics ML Program Leadership and Communication

**Estimated effort:** 12 hours

## What this module does

Mod-101 through mod-111 built the engineering substance of the embodied-AI stack — perception, state estimation, control, sim-to-real, imitation learning, reinforcement learning, robot foundation models, manipulation, locomotion, deployment to hardware, per-vertical safety cases. This module is where that substance is **led at multi-team scope**. A staff-altitude robotics-ML engineer at level 40 is not the lead engineer on one project; they are the technical leader of a multi-team robotics-ML program. They author the 12-18-month roadmap the organisation bets on, run the paper-reading cadence that keeps the roadmap honest, maintain the audit-survivable cross-audience briefing pack, own the portfolio-scope robot-risk register that aligns the organisation to the EU AI Act Annex III + EU Machinery Regulation 2023/1230, author the promotion rubric that develops the L25-L30 engineers under them, and cite the boundaries to principal above and to the staff-ML-engineer and engineering-manager peers sideways.

The module ships **six deliverables** that together form the program-leadership standard this track leaves the organisation:

1. The **12-18 month roadmap** — build-vs-adopt across robot foundation models, simulation platforms, teleoperation rigs, and the data program, defended with a five-question rubric (differentiator, adoption cost, halt-build trigger, halt-adopt trigger, retreat path) per axis.
2. The **monthly paper-reading cadence + quarterly *what moved this quarter* changelog** — the weekly scan, the monthly forum, the funnel from ~300 items/week down to 0-2 roadmap-moving papers per month.
3. The **five-audience briefing pack** — product, infra, safety / risk, regulator, executive — each template audit-survivable (cited, versioned, signed).
4. The **portfolio-scope robot-risk register** — one row per production policy, backed by Weights & Biases or MLflow, with EU AI Act Annex III + EU MR 2023/1230 classifications and the risk contract to `ai-risk-engineer` (peer, level 25) and `ai-infra-security` (level 35).
5. The **mentoring program + promotion rubric** — design reviews, project-ownership transfer, written promotion cases, and the published rubric across L20-L40 for the five dimensions (D1 embodied-AI stack depth, D2 deployment / safety, D3 program leadership, D4 mentoring + technical bar, D5 boundary-awareness).
6. The **boundary citations** — up to `principal-ml-engineer` (level 50) for industry-wide direction + board framing, sideways to `staff-ml-engineer` (peer, level 40) for the generalist portfolio, sideways to `ai-infra-team-lead` (peer, level 40) for the engineering-manager path.

## Learning objectives

- Own the robotics-ML roadmap at multi-team scope — pick what the organisation builds vs. adopts across robot foundation models (RT-X / OpenVLA / Octo / π₀ / GR00T vs. in-house), simulation platforms (Isaac Sim / Isaac Lab / MuJoCo / Gazebo vs. in-house), teleoperation rigs (ALOHA / UMI / Mobile ALOHA vs. in-house), and the data program — and defend the call for 12-18 months forward.
- Keep RSS / CoRL / ICRA / IROS / NeurIPS / ICLR paper-reading currency as a staff-altitude obligation — run a monthly paper-reading cadence for the robotics-ML org, maintain a *what moved this quarter* changelog, and translate paper selections into roadmap moves.
- Brief cross-audience — product (what the robot can and cannot do), infra (capacity + latency + cost projections), safety / risk (model-card + residual-risk per release), regulator (safety-case packages from mod-111), executive (quarterly rollup) — with templates that survive audit.
- Own the portfolio-scope robot-risk register — which production robot policies are live, what their inherent / residual risk is, what their next-review date is — using Weights & Biases / MLflow and the risk contract with `ai-risk-engineer` (peer, level 25) and `ai-infra-security` (level 35); align to EU AI Act Annex III safety-component and EU Machinery Regulation 2023/1230 obligations.
- Mentor L25-L30 robotics / ML engineers — set the technical bar, run design reviews, author the robotics-ML-engineer promotion rubric for the organisation.
- Cite the boundary up to `principal-ml-engineer` (level 50) on org- and industry-wide direction and board-level framing; cite the boundary sideways to `staff-ml-engineer` (peer, level 40) on the domain-agnostic staff-ML program and to `ai-infra-team-lead` (peer, level 40) on the engineering-manager path.

## Lecture chapters

1. [01 — Staff-altitude robotics-ML program leadership — what this module is for](01-staff-altitude-robotics-ml-program-leadership.md)
2. [02 — The 12-18 month roadmap and the build-vs-adopt call](02-build-vs-adopt-roadmap-12-to-18-months.md)
3. [03 — The monthly paper-reading cadence as a program](03-paper-reading-cadence-as-a-program.md)
4. [04 — Cross-audience briefing templates — product, infra, safety / risk, regulator, executive](04-cross-audience-briefing-templates.md)
5. [05 — The portfolio-scope robot-risk register — W&B / MLflow, EU AI Act Annex III, EU Machinery Regulation](05-portfolio-scope-robot-risk-register.md)
6. [06 — Mentoring L25-L30 engineers and authoring the promotion rubric](06-mentorship-and-promotion-rubric.md)
7. [07 — Boundaries — up to principal, sideways to staff-ML and engineering-manager peers](07-boundaries-up-sideways-and-the-program-standard.md)

## Exercises

1. [exercise-01 — Robotics-ML roadmap for one organisation](exercises/exercise-01-robotics-ml-roadmap-for-one-org.md)
2. [exercise-02 — Monthly paper-reading cadence template](exercises/exercise-02-monthly-paper-reading-cadence-template.md)
3. [exercise-03 — Cross-audience briefing pack](exercises/exercise-03-cross-audience-briefing-pack.md)
4. [exercise-04 — Portfolio-scope robot-risk register](exercises/exercise-04-portfolio-scope-robot-risk-register.md)
5. [exercise-05 — Robotics-ML-engineer promotion rubric authoring](exercises/exercise-05-robotics-ml-engineer-promotion-rubric-authoring.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- **Mod-101** (role positioning, ownership rule, individual paper-reading obligation) — this module scales up the deferral contract to program-scale and the paper obligation to a monthly team cadence.
- **Mod-102 through mod-110** at engineering depth — the roadmap's build-vs-adopt call defends against the content of those modules; the promotion rubric's D1 dimension names specific capabilities from them.
- **Mod-111** (deployment and robot safety engineering) — this module's chapter 05 portfolio register aggregates the mod-111 per-release risk registers; chapter 04's safety and regulator briefs sit on top of mod-111's packets.
- Working familiarity with **Weights & Biases or MLflow** — chapter 05 backs the portfolio register on one of these platforms; exercise-04 asks for a working stub.
- Access to **public conference proceedings** (RSS, CoRL, ICRA, IROS, NeurIPS, ICLR) and **lab blogs** — chapter 03 operationalises the reading cadence.

## Structure

- `01-…md` … `07-…md` — lecture chapters.
- `exercises/` — per-exercise prompts (solutions live in the paired `robotics-ml-engineer-solutions` repo, generated separately).
- `labs/` — reserved for long-form labs; the integrated program-leadership artefact set lands in **project-103**, not here.
- `quizzes/` — reserved for knowledge checks; self-assessment lives inside the exercises here.
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Project-103** — End-to-end vertical robotics system. The portfolio-scale capstone that composes the full track including this module's roadmap, briefing pack, and risk register.
- **`principal-ml-engineer-learning`** (level 50). The boundary this module cites up to — industry-wide ML technical direction, multi-year cross-business-unit platform strategy, board-level framing.
- **`staff-ml-engineer-learning`** (peer, level 40). The generalist-ladder staff-altitude program; chapters 02-06 of that track structurally parallel chapters 02-06 of this one, with non-overlapping ML depth.
- **`ai-infra-team-lead-learning`** (peer, level 40, engineering-manager path). The paired-role boundary — this module's chapter 06 promotion rubric interlocks with the manager-side rubric authored there.
- **`ai-risk-engineer-learning`** (peer, level 25). The risk-engineering-craft counterpart; chapter 05's risk contract is authored jointly with this track.
- **`ai-infra-security-learning`** (level 35). The platform-scale ML-security counterpart; chapter 05's risk contract is also authored jointly with this track.
