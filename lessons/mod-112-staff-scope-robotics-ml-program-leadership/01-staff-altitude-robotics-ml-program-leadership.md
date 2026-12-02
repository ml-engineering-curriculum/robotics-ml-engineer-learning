# Staff-Altitude Robotics-ML Program Leadership — What This Module Is For

## Motivation

Mod-101 through mod-111 built the **engineering substance** this role is held to: the embodied-AI stack, the control / perception / state-estimation foundation, the sim-to-real program, imitation and reinforcement learning at production rigour, robot foundation models and VLAs, manipulation and locomotion at production depth, deployment-to-hardware under real-time and safety constraints. A reader who has absorbed those eleven modules can *build* the stack.

This module is where the reader learns to **lead the program** that produces the stack. At level 40 in the ML Engineering family, the robotics-ML engineer is not the lead engineer on one project — they are the technical leader of a **multi-team robotics-ML program**. They own the 12–18-month roadmap the organisation bets on, the paper-reading cadence that keeps the roadmap honest, the briefing templates that survive an audit, the portfolio-scope robot-risk register that reports to safety and to regulator, and the mentoring + promotion rubric that develops the L25-L30 engineers under them. They cite the boundary up to principal and sideways to the staff-ML-engineer generalist and to the engineering-manager peer.

The point of mod-112 is that **none of this is implicit at staff altitude**. A level-30 senior ML engineer who is handed a roadmap executes it; a level-40 staff robotics-ML engineer *authors* it, defends it, revises it quarterly, and mentors the next generation to do the same. The tools and templates below are the operational shape of that work.

## What a staff-scope robotics-ML program actually owns

Staff-scope program leadership for this role is a **concrete artefact set**, not a vibes-based "senior-plus" posture. The six deliverables the module teaches the engineer to author and keep current:

1. **A 12–18-month roadmap** — the build-vs-adopt call across robot foundation models (RT-X / OpenVLA / Octo / π₀ / GR00T vs. in-house), simulation platforms (Isaac Sim / Isaac Lab / MuJoCo / Gazebo vs. in-house), teleoperation rigs (ALOHA / UMI / Mobile ALOHA vs. in-house), and the data program. Written down. Defended at design review. Versioned. Revised quarterly.
2. **A monthly paper-reading cadence** — the operational version of mod-101 chapter 05. A recurring forum where the team reads what the field just shipped at RSS / CoRL / ICRA / IROS / NeurIPS / ICLR, a 'what moved this quarter' changelog the organisation re-reads, and a translation from paper selections to roadmap moves.
3. **A cross-audience briefing pack** — templates for product (what the robot can and cannot do), infra (capacity + latency + cost projections), safety / risk (model card + residual-risk per release), regulator (the safety-case packages from mod-111), and executive (quarterly rollup). Each template is audit-survivable: a change produces a diff, a sign-off, a timestamp.
4. **A portfolio-scope robot-risk register** — one row per production robot policy, with inherent and residual risk, owner, mitigations, model-card + runbook link, next-review date. Lives in Weights & Biases or MLflow (chapter 05 names the pattern). Shares a risk contract with `ai-risk-engineer` (peer, level 25) and `ai-infra-security` (level 35). Aligns explicitly to EU AI Act Annex III (safety-component of high-risk systems) and EU Machinery Regulation 2023/1230 — the two horizontal EU regimes a robotics organisation operating in or into the EU is bound by.
5. **A mentoring program and a promotion rubric** — the technical bar for L25-L30 robotics / ML engineers in the organisation. Set by design reviews (what the engineer sees in the artefact tells them whether the author has grown into the next level), reinforced by paper-reading participation, and formalised as a written rubric the engineer and their manager can both sign up to.
6. **A clear citation of the boundaries** — up to `principal-ml-engineer` (level 50) for org- and industry-wide direction and board-level framing, sideways to `staff-ml-engineer` (peer, level 40) for the domain-agnostic staff-ML program, sideways to `ai-infra-team-lead` (peer, level 40) for the engineering-manager path. The point of naming the boundary is not deference; it is to name what the role is **not** on the hook to author so the real deliverables can be authored well.

Chapters 02–07 cover each of these in order.

## Why "program" and not "project"

The word *program* is deliberate. A project has a scope, a start, and an end; a program is a standing commitment with a rotating set of projects inside it. At staff altitude the robotics-ML engineer stops being measured by project completion and starts being measured by **program health**:

- Does the roadmap survive the quarter? If a paper at CoRL invalidates one of the build-vs-adopt assumptions, does the engineer catch it and revise, or does the roadmap drift out of date silently?
- Is the risk register current? Can the engineer, in 30 seconds, name every live policy, its residual risk, and when it is next reviewed?
- Are the L25-L30 engineers on the team being developed? Is there a pipeline of engineers growing into the next level, or is the engineer the only one who can make the senior calls?
- When the executive asks "what can the robot do and what can it not do, this quarter?", can the engineer answer in one page that the executive can hand to their counterpart in another business unit?

These are *program* questions. They don't resolve in a sprint; they resolve over quarters. The templates and cadences in this module are the instruments the engineer uses to keep the program healthy across quarters.

## The relationship to mod-111 and to the preceding modules

Mod-111 produced the **per-release** safety case: for *this* VLA deploy on *this* robot in *this* operating envelope, here is the ISO 10218 / ISO 13482 / IEC 61508 / FDA RASD / EU-umbrella slice the FS / RA peers ingest. Mod-112 operates one level up: the **portfolio** of such safety cases, aligned to the horizontal frameworks (EU AI Act Annex III, EU Machinery Regulation 2023/1230), reviewed at a cadence, reported to the executive. Chapter 05 writes the portfolio register that aggregates mod-111's per-release output.

Similarly, mod-101 chapter 05 named the paper-reading cadence as an **individual** obligation at staff altitude; mod-112 chapter 03 scales it up to a **team-level cadence** with a changelog and a translation-to-roadmap mechanism. And mod-101 chapter 01 named the deferral contract as an individual operational tool; this module scales it up to a *program-level* deferral contract the whole team runs on.

In other words, mod-112 is not new content; it is the **operating altitude** at which mod-101–111 is practiced once the engineer has multi-team scope.

## The five audiences the staff-altitude robotics-ML engineer briefs

Chapter 04 goes deep on the templates; it is worth naming the five audiences up front so the rest of the module can reference them:

- **Product** — product management, program management, the business side. Cares about *capability*: what the robot can do today, what it can do next quarter, what the roadmap commits to in a year. Hates jargon. Wants numeric claims they can quote externally; wants explicit limitations they can protect the company from committing to.
- **Infra** — the peer infra tracks (`ai-infra-ml-platform`, `ai-infra-performance`, `ai-infra-mlops`, `ai-infra-security`, the platform team). Cares about *footprint*: compute budget, cluster capacity, serving latency, cost at scale, release cadence. Wants a projection they can plan capacity against.
- **Safety / risk** — the FS peer (external to this track), the AI-risk engineer (level 25), the AI-infra-security peer (level 35), the organisation's safety / risk leadership. Cares about *residual risk*: what is mitigated, what is accepted, who signed. Wants the per-release model card, the risk-register row, the monitor evidence.
- **Regulator** — the external auditor, the notified body (EU), the FDA submission reviewer (US surgical), the UNECE WP.29 technical service (AV). Cares about the *full safety case* and *evidence*. Wants every artefact in configuration management, every claim cited, every residual risk signed. Receives the mod-111 packet; mod-112's role is to brief the **program-level** framing (how the organisation continuously manages the risk across releases).
- **Executive** — the CEO / CTO / VP engineering, the board. Cares about *direction*: are we ahead of or behind the field, what is the one-year-out capability, what is the top risk. Wants one page. Hates slides that avoid the question.

A staff-altitude engineer can walk into any of the five rooms, with no preparation, and deliver the brief at the right altitude. If they can only brief product or only brief regulator, they are operating at a sub-level-40 altitude.

## What is explicitly **not** in this module

To keep the scope honest, three bodies of work are near this module but are not in it:

- **Engineering management as a career path** — one-on-ones, performance improvement plans, headcount planning, team-formation strategy, hiring-funnel ownership. Those belong to `ai-infra-team-lead` (peer, level 40, engineering-manager path). This module teaches **technical** leadership at multi-team scope: the roadmap, the technical bar, the mentoring on the technical craft. Chapter 07 writes the boundary.
- **Board-level framing and industry-wide ML direction** — when the organisation is making a multi-year, cross-business-unit platform strategy or publishing an industry-defining technical direction, that work belongs up at `principal-ml-engineer` (level 50). This role contributes the staff-altitude technical substance to it; the authorship defers up. Chapter 07 writes that boundary too.
- **The generalist staff-ML program** — a staff ML engineer who is not in the embodied-AI vertical runs a portfolio of ML surfaces (NLP services, recommendation, forecasting, generative, agentic) across business units. That is `staff-ml-engineer` (peer, level 40) scope. Both are staff-altitude; the depth is non-overlapping. Chapter 07 writes the sideways boundary.

## What you will be able to do after finishing this module

- Write a 12–18-month robotics-ML roadmap for one organisation (one humanoid robotics company, one surgical-robot company, one warehouse-robotics company, one low-speed AV company — pick one) and defend every build-vs-adopt call in the roadmap against the current frontier at RSS / CoRL / ICRA / IROS / NeurIPS / ICLR.
- Run a monthly paper-reading forum for the robotics-ML org and maintain a 'what moved this quarter' changelog.
- Author the five cross-audience briefing templates and keep them current across releases.
- Author the portfolio-scope robot-risk register as a Weights & Biases / MLflow-backed artefact, with the risk contract to `ai-risk-engineer` and `ai-infra-security` named and the EU AI Act Annex III + EU Machinery Regulation alignment explicit.
- Author the robotics-ML-engineer promotion rubric for the organisation — the technical bar from L25 up to L40 — and run design reviews against it.
- Cite, in one page, the boundary up to `principal-ml-engineer` and sideways to `staff-ml-engineer` and `ai-infra-team-lead`.

Each of the five exercises at the end of the module targets one of those outcomes. The combined output is the artefact set a reader can take into a new staff-robotics-ML role and use on day one.

## Summary

- Mod-112 is where the engineering substance from mod-101–111 is **led at multi-team scope** — roadmap, paper cadence, cross-audience briefing, portfolio-scope risk register, mentoring + promotion rubric, and the boundary citations.
- The six deliverables are concrete artefacts, not posture — each is versioned, defended, reviewed on a cadence.
- *Program*, not project — staff-altitude is measured by program health across quarters.
- Five audiences — product, infra, safety / risk, regulator, executive — each with its own template.
- Engineering management, board-level framing, and the generalist staff-ML program are **not** in scope — the boundaries are named so the real deliverables can be authored well.

Chapter 02 opens with the 12–18-month roadmap and the build-vs-adopt call.
