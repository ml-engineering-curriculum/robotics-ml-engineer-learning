# exercise-01: Robotics-ML Roadmap for One Organisation

**Estimated effort:** 2 hours

## Objective

Author a 12-18 month robotics-ML roadmap for **one named organisation** of your choice from the CURRICULUM.md hiring list (Figure, Apptronik, Agility, Tesla Optimus, 1X, NEURA, Persona, Boston Dynamics, Unitree, Physical Intelligence, Skild AI, NVIDIA GR00T, Scaled Foundations, Google DeepMind RT-X, TRI, Hello Robot, Covariant, Dexterity, Waymo, Zoox, Aurora, Nuro, Intuitive Surgical, Medtronic Hugo, CMR Surgical, ABB, KUKA, Fanuc, Amazon Robotics, Symbotic, Blue River, Skydio, Shield AI, Anduril), or an organisation you know well from current or prior work.

The roadmap must defend every build-vs-adopt call across the four axes — robot foundation models, simulation platforms, teleoperation rigs, data program — against the current public state of the frontier. This is the operational artefact the engineer would carry into a design review with the principal and the engineering-manager peer; it is not a slide deck.

## Prerequisites

- Chapter 01 (what a staff-scope program owns).
- Chapter 02 (the roadmap structure + build-vs-adopt rubric). This exercise operationalises that chapter.
- Working familiarity with mod-101's stack diagram and mod-108's VLA landscape — you will cite those modules for every call.
- A view (even public) of the chosen organisation's vertical, deployment surface, and competitive posture.

## Problem statement

Author `roadmap-<org>-<yyyy-qN>.md` in a scratch directory (not in this repo — this is your artefact). The document must follow chapter 02's structure and specifically must:

1. **Scope** — one paragraph. Which fleets / verticals / programs this roadmap covers; explicitly name what it does **not** cover (defer up to principal or sideways to peers).
2. **Current state** — one page. The organisation's current production policies, backbone VLA (if public), simulation platform (if public), teleoperation / data-collection pattern (if public), known gaps. Where public information is unavailable, write `<!-- needs-research: ... -->` rather than inventing — the artefact must be truthful about its uncertainty.
3. **12-18 month plan** — the substance. For **each of the four axes** (robot foundation models, simulation, teleop, data), state the call (build / adopt / blend) and defend it with the five-question rubric from chapter 02:
   1. What is the organisation's **differentiator**?
   2. What is the **adoption cost**?
   3. What is the **halt-build trigger**?
   4. What is the **halt-adopt trigger**?
   5. What is the **retreat path**?
4. **Capability projection** — a table or paragraph set, per quarter from Q+1 to Q+6. Include numeric claims with uncertainty intervals where you can (Wilson CIs for success rates, p99 for latency); be explicit about what you cannot quantify.
5. **Risk-register alignment** — one paragraph. Which rows in the portfolio register (chapter 05) this roadmap moves or creates; which standards (ISO / IEC / FDA / EU AI Act / EU MR) the fleet operates under.
6. **Peer dependencies** — a table with one row per peer (CV, fine-tuning, training-pipeline, eval, agentic, NLP, infra-platform, infra-performance, infra-security, AI-risk) showing what you need from them and what they need from you.
7. **Revisit cadence + off-cycle triggers** — explicit. Chapter 02's default is quarterly + conference-drop-triggered + incident-triggered + regulatory-triggered.
8. **Changelog** — empty for the first version; future revisions diff against prior versions.

## Requirements

- **Pick one real organisation.** A generic "a humanoid-robotics company" roadmap does not force the trade-offs this exercise is about. If you work at the organisation you choose, use the exercise as a thought experiment — do not ship internal information that is not yours to ship.
- **Every build-vs-adopt call cites the current frontier.** For robot foundation models, cite at least one open-weights VLA (OpenVLA, Octo, π₀ as released, Isaac GR00T N1) and one closed-weights / research VLA you considered (RT-2 / RT-X line, in-house options). For sim, name at least Isaac Lab + MuJoCo MJX + Gazebo + Drake and pick with reasons. For teleop, name at least ALOHA / Mobile ALOHA / UMI and pick with reasons. For data, name at least Open X-Embodiment + DROID + BridgeData V2.
- **Every halt-build / halt-adopt trigger is a concrete, falsifiable event.** "If the upstream improves significantly" is not a trigger; "if the upstream reports held-out success ≥ 85% on `<named eval>` by `<date>`" is.
- **The capability projection is numeric with uncertainty intervals where possible.** A projection that says "we will significantly improve X" is vague; the chapter-04 executive brief cannot quote it.
- **Mark unverifiable facts with `<!-- needs-research: ... -->`.** Do not invent product metrics, team sizes, or private information. The marker is an honest surface, not a defect.

## Deliverable structure

```
roadmap-<org>-<yyyy-qN>.md
├── 1. Scope
├── 2. Current state
├── 3. 12-18 month plan
│   ├── 3.1 Axis 1 — Robot foundation models
│   ├── 3.2 Axis 2 — Simulation platforms
│   ├── 3.3 Axis 3 — Teleoperation rigs
│   └── 3.4 Axis 4 — Data program
├── 4. Capability projection (Q+1 through Q+6)
├── 5. Risk-register alignment
├── 6. Peer dependencies
├── 7. Revisit cadence + off-cycle triggers
└── 8. Changelog (empty at v1)
```

## Starter guidance

- Begin by **writing section 1 (Scope) and section 2 (Current state)**. If you cannot write current state honestly in one page with the `needs-research` markers in place for what you do not know, the rest of the roadmap is premature — go read mod-108 (VLA landscape) and mod-105 (sim landscape) first.
- Then **pick axis 1 (robot foundation models)** and work it through all five rubric questions before moving on. Axis 1 tends to drive axes 2, 3, and 4 — if you adopt π₀, the data program must produce π₀-compatible demonstrations; if you build an in-house VLA, the sim platform choice and the data program expand dramatically.
- **The halt-triggers are the discipline** — a call without a halt-trigger is not a staff-altitude call. If you cannot write a specific, falsifiable halt-trigger, you have not thought the call through.
- **The capability projection is the piece the executive brief (chapter 04 template 5) cites.** Write it as you would want to quote it externally; conservative is better than brave.
- **Do not skip the peer-dependency section.** The whole point of the deferral contract (mod-101 chapter 01, scaled up in chapter 02) is that no staff-altitude call survives first contact without naming the peers. A roadmap with no peer-dependency section will be sent back at design review.

## Acceptance criteria

- [ ] `roadmap-<org>-<yyyy-qN>.md` exists as a single file in a scratch location (the curriculum repo is read-only for this artefact).
- [ ] The scope paragraph names the fleets covered AND explicitly names what is deferred up to principal or sideways to peers.
- [ ] The current-state page honestly uses `<!-- needs-research: ... -->` for anything unverifiable; invented product metrics are a fail.
- [ ] Every one of the four axes has the five-question rubric worked through — differentiator, adoption cost, halt-build trigger, halt-adopt trigger, retreat path. Every trigger is falsifiable.
- [ ] The capability projection spans Q+1 through Q+6 with numeric claims + uncertainty intervals where possible.
- [ ] Risk-register alignment names at least one applicable standard (ISO 10218 / ISO 13482 / ISO 22737 / FDA RASD / EU AI Act Annex III / EU MR 2023/1230) for the chosen organisation's vertical.
- [ ] The peer-dependency table has one row per peer the roadmap touches, with concrete produce / consume contracts (or `??? — needs-to-be-established`, which is acceptable; blanks are not).
- [ ] The revisit cadence section names at least four off-cycle triggers.
- [ ] The document is under eight pages. If it is longer, the author is not forcing the trade-offs.

## Stretch goals

- **Walk the roadmap with a peer at a different level.** A senior ML engineer (level 30) or a principal-adjacent engineer (level 50). Capture their feedback in the changelog section as if this were a revision pass.
- **Diff two versions of the roadmap, six months apart in imagined time.** Pick two assumed conference drops (RSS + CoRL) in that window and write a plausible changelog section that reflects what moved. This rehearses chapter 03's paper-to-roadmap pipeline.
- **Author the roadmap's one-page executive summary** (chapter 04 template 5) alongside it, so the full pack is a two-document set.
- **Compare against the real organisation's public-signal roadmap.** Press releases, earnings calls, product announcements, funding announcements. Where do they align? Where do they diverge? A divergence is a hypothesis about where the organisation is going vs. where it is saying it is going — useful judgment practice.
