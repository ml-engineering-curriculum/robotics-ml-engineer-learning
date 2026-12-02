# exercise-02: Production Embodied-AI Stack Block Diagram

**Estimated effort:** 2 hours

## Objective

Produce a **concrete block diagram of the production embodied-AI stack for one chosen vertical**, with every box of chapter 02's nine-layer architecture instantiated with a real tool / library / sensor / standard, every arrow annotated with the hand-off contract it carries, and every ownership boundary named. This is the artefact that goes into a design review, a product-planning deck, or a system-level RCA — not a textbook schematic, but a stack the engineer could actually build the first slice of in a month.

## Prerequisites

- Chapters 01 and 02.
- A rough awareness of one vertical the engineer wants to specialise in (chapter 04 is the map).

## Problem statement

Pick **one vertical** from chapter 04 — humanoid, mobile-manipulation, AV, surgical, industrial / cobot, warehouse, or ag / aerial. Author `stack-blockdiagram-{vertical}.md` (and optionally `.svg` / `.png` for the diagram itself, exported from a tool of choice — [draw.io](https://app.diagrams.net/), [Excalidraw](https://excalidraw.com/), Mermaid, tikz, etc.). The artefact instantiates the nine layers of chapter 02 with concrete choices and an explicit contract at every arrow.

## Deliverable structure

```
stack-blockdiagram-{vertical}.md
├── 1. Vertical and target form-factor (1 paragraph: morphology, DoF, deployment context)
├── 2. Nine-layer instantiation
│    One subsection per layer (1..9). Each subsection:
│      - chosen tool(s) / library / sensor / standard
│      - the layer's inputs and outputs (data types, frames, rates)
│      - the ownership boundary (which peer, if any)
│      - one or two open questions / risks
├── 3. Hand-off contract table
│    Rows: each arrow in the diagram.
│    Columns: from | to | message schema / type | frame | rate | latency budget (p50 / p99) |
│              confidence / degradation story | owner of the producing layer | owner of the consuming layer
├── 4. The diagram itself (SVG / PNG / Mermaid)
└── 5. "What this diagram does not yet tell you" (1 paragraph of honest unknowns)
```

## Requirements

- **Pick real tools, not placeholders.** "RGBD sensor" is not acceptable; "Intel RealSense D435 at 30 Hz, published as `sensor_msgs/Image` + `sensor_msgs/CameraInfo` on `/camera/depth/image_rect_raw`" is. If the engineer does not know the real choice, they should take the time to name a plausible one from the resources list and mark it as an assumption.
- **Every arrow must have a latency budget.** p50 and p99 (even if estimated) — this is how the engineer internalises that the real-time budget is a first-class constraint.
- **The safety layer must have a veto arrow into every layer above it** (controller, policy, planner, perception, state estimation — the OOD / calibration-drift monitor is layer-7 → layers-2/3). This is a chapter-02 point; it has to be visible in the diagram.
- **The ownership boundaries must be labelled on the diagram itself** — colour-coded or annotated so the viewer can see at a glance which team / peer owns which box.
- **Cite at least one primary reference per layer** — the sensor datasheet, the library documentation, the paper that introduced the technique, the ISO standard number for the safety layer. `resources.md` is the starting point.

## Starter guidance

- Mermaid's `flowchart` or `graph TD` directives are a cheap way to produce a diagram the repo can render inline; draw.io / Excalidraw produce richer diagrams for external use.
- If the chosen vertical is **humanoid**, most layers are open; look at the Isaac GR00T N1 / Isaac Lab reference stack and the ROS 2 Humble + preempt_rt reference deployment pattern.
- If the chosen vertical is **AV**, the layer-8 deployment surface is NVIDIA DRIVE or a peer SoC; the safety case is heavier (ISO 26262 + ISO 21448 + ISO 22737), and the planner at layer 4 is a specialised motion / behaviour planner rather than an LLM / VLM agent.
- If the chosen vertical is **surgical**, most of the policy stack is teleoperation-dominant today; call that out explicitly rather than inventing an autonomous policy.
- **Do not over-engineer the diagram** — the goal is to have a page that fits on one screen and an accompanying contract table. If the engineer finds themselves specifying four levels of sub-boxes, they are at mod-102 / 103 depth and should pull back.

## Acceptance criteria

- [ ] One vertical is picked and the morphology is stated in one paragraph.
- [ ] All nine layers are instantiated with at least one real, named tool / library / sensor / standard each.
- [ ] A hand-off contract table lists every arrow with message schema, frame, rate, latency budget, confidence / degradation story, and both-side ownership.
- [ ] The safety layer has a visible veto arrow into every layer above it on the diagram.
- [ ] Ownership boundaries are visible on the diagram (colour / annotation).
- [ ] At least one primary reference is cited per layer; citations are to primary sources (datasheets, standards bodies, paper arXiv IDs), not blog summaries.
- [ ] "What this diagram does not yet tell you" paragraph is written and is specific — at least three honest unknowns.

## Stretch goals

- **Produce the same diagram for a second vertical** and write a one-paragraph diff — what boxes changed, what contracts changed, what ownership changed. This is the tabletop rehearsal for chapter 04's thesis that the stack is constant and the regulatory shape bends per vertical.
- **Walk the diagram with a peer at a non-ML role** (robotics-hardware, controls, regulatory, product) and incorporate their call-outs on where the diagram is incomplete or wrong. Early integration of peer feedback is a staff-altitude habit mod-112 formalises.
- **Instrument one arrow in simulation** — in ROS 2 or in Isaac Sim, publish the message on the chosen topic at the stated rate and measure the latency with `ros2 topic hz` / `rqt_graph` or an Isaac Sim trace. The engineer earns the habit of verifying numbers rather than quoting them.
