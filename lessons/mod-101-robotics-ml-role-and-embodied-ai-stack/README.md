# mod-101-robotics-ml-role-and-embodied-ai-stack: The Robotics ML Engineer Role and the Embodied-AI Stack Architecture at Staff Altitude

**Estimated effort:** 10 hours

## What this module does

Opens the Robotics ML Engineer track. Positions the role (level 40, staff-altitude deep specialist, ML Engineering family) on the level ladder, diagrams the production embodied-AI stack end-to-end with explicit hand-off contracts at every boundary, sets the classical-robotics vocabulary the rest of the track assumes, maps the vertical breadth and regulatory shape the role is hired across, and anchors the paper-reading cadence that mod-112 operationalises as a program.

Nothing in this module is implementation depth — mod-102 opens that. This module is the orientation that makes the rest of the track coherent.

## Learning objectives

- Position the Robotics ML Engineer (level 40, ML Engineering family) on the level ladder — what this role owns vs. what `senior-ml-engineer` (level 30) already owns, what `computer-vision-engineer` (peer, level 40) carries on the perception axis, what `staff-ml-engineer` (peer, level 40) carries on the generalist ladder, and what `principal-ml-engineer` (level 50) inherits upward.
- Diagram the production embodied-AI stack end-to-end — sensor array through fleet-ops — and name the hand-off contracts to every peer and downstream team.
- Read Lynch & Park *Modern Robotics* chapters 1–6 and Siciliano *Robotics: Modelling, Planning and Control* chapters 1–4 as the shared classical-robotics vocabulary this role stays fluent in across every vertical.
- Cite the vertical breadth the role is hired across and the regulatory shape that materially bends the engineering per vertical (anchors covered in depth by mod-111).
- Set the paper-reading cadence — RSS / CoRL / ICRA / IROS / NeurIPS / ICLR — as a staff-altitude obligation (anchors covered in mod-112).

## Lecture chapters

1. [01 — Role positioning on the level ladder](01-role-positioning-on-the-level-ladder.md)
2. [02 — The production embodied-AI stack, end to end](02-production-embodied-ai-stack-architecture.md)
3. [03 — The shared classical-robotics vocabulary](03-classical-robotics-vocabulary.md)
4. [04 — Vertical breadth and regulatory shape](04-vertical-breadth-and-regulatory-shape.md)
5. [05 — Paper-reading cadence at staff altitude](05-paper-reading-cadence-at-staff-altitude.md)

## Exercises

1. [exercise-01 — Role scope and deferral contract](exercises/exercise-01-role-scope-and-deferral-contract.md)
2. [exercise-02 — Production embodied-AI stack block diagram](exercises/exercise-02-production-embodied-ai-stack-block-diagram.md)
3. [exercise-03 — Lynch & Park and Siciliano foundations refresh](exercises/exercise-03-lynch-park-and-siciliano-foundations-refresh.md)
4. [exercise-04 — Vertical breadth and regulatory shape map](exercises/exercise-04-vertical-breadth-regulatory-shape-map.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md) is in effect — fluent PyTorch, basic distributed training, deep-learning fundamentals, basic robotics vocabulary (rigid-body kinematics, DoF, control-loop frequencies, sensor types, ROS basics), basic linear algebra + probability, experiment hygiene.
- Lynch & Park *Modern Robotics* chapters 1–5 **or** an undergraduate robotics course is the expected starting point. Chapter 03 and exercise-03 refresh, they do not teach from zero.

## Structure

- `01-…md` … `05-…md` — lecture chapters.
- `exercises/` — hands-on prompts (solutions live in the paired `robotics-ml-engineer-solutions` repo).
- `labs/` — long-form hands-on labs (none in this orientation module; opens in mod-102).
- `quizzes/` — knowledge checks (opens in mod-102).
- [`resources.md`](resources.md) — primary references for every chapter.

## What's next

- **Mod-102** — robot kinematics, dynamics, and control at engineering depth (14h). Opens the implementation depth this module only previewed.
- **Mod-103** — perception and state estimation, authoring the contract layer-3 and layer-2 of the stack consume (12h).
- The curriculum-level map lives in [`CURRICULUM.md`](../../CURRICULUM.md); the project-level capstones in [`projects/`](../../projects).
