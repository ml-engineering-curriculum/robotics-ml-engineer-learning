# The 12-18 Month Roadmap and the Build-vs-Adopt Call

## Motivation

The single most consequential artefact the staff-altitude robotics-ML engineer authors is the **12–18 month roadmap** — the written answer to *what will this organisation build in-house, and what will it adopt from the field, across the four axes that dominate cost and capability in a robotics-ML program?* The four axes are:

- **Robot foundation models** — in-house VLA / policy training vs. adopting RT-X / OpenVLA / Octo / π₀ / Isaac GR00T.
- **Simulation platforms** — in-house simulator vs. Isaac Sim / Isaac Lab / MuJoCo + MJX / Gazebo / Drake.
- **Teleoperation rigs** — in-house teleop hardware + data collection vs. ALOHA / UMI / Mobile ALOHA.
- **The data program** — in-house datasets vs. Open X-Embodiment / DROID / BridgeData V2 and the cross-embodiment pooling pattern.

A wrong call on any of the four costs the organisation a year of engineering effort or a year of capability lag, sometimes both. A **defensible** call is written down, cited against the frontier, has a revisit trigger, and has the retreat path if the call turns out wrong. This chapter is the discipline for making that call at staff altitude.

## The roadmap is a document, not a slide

Roadmaps presented as slides fail — they lose context on every re-presentation, they fail audit, they cannot be diffed six months later to see what changed and why. The staff-altitude roadmap is a **versioned markdown document** (or whatever format the organisation standardises on, as long as it is diffable and reviewable in a pull request). Chapter-level structure that survives review:

```
robotics-ml-roadmap-<org>-<yyyy-qN>.md

1. Scope
   - Which fleets / verticals / programs this roadmap covers
   - Which it does NOT cover (defer-up to principal or defer-sideways to peers)
2. Current state (one page)
   - Production policies today, with risk-register row refs (chapter 05)
   - Current VLA backbone, sim platform, teleop rigs, data program
   - The known gaps — not minimised
3. 12-18 month plan (the substance)
   - For each of the four axes: build / adopt / blend, with the call defended
4. Build-vs-adopt rubric (how the call was made, so the reader can audit it)
5. Capability projection (4 quarters out, 8 quarters out)
   - Explicit numeric claims the product + exec brief (chapter 04) can draw from
6. Risk register alignment (chapter 05)
   - Which risks this roadmap moves; which it accepts
7. Peer dependencies (the program-scale deferral contract)
   - CV peer, training-pipeline peer, fine-tuning peer, eval peer, agentic peer, etc.
8. Revisit cadence and triggers
   - When this roadmap is re-opened by default, what paper / incident / release
     forces an off-cycle revisit
9. Changelog
   - Diff from the previous quarter's version, every row justified
```

If the engineer cannot get through this structure in one session of focused writing, the roadmap is probably not ready yet — the engineer is still gathering evidence. That is a signal, not a defect; the next step is the paper-reading cadence (chapter 03) and the risk-register alignment (chapter 05), not forcing the document.

## The build-vs-adopt rubric

For each of the four axes, the engineer applies the same five-question rubric. The five questions are deliberately non-numeric — the answer is a defended paragraph, not a score. Numeric rubrics in a rapidly-moving field pretend to a precision the field does not provide, and anchor on quantities (parameters, benchmark scores) that stop being the right proxy as the field shifts.

### 1. What is the organisation's **differentiator**?

If the organisation's differentiator is *the robot hardware*, *the vertical* (surgical / warehouse / low-speed AV), or *the data program*, then the build axis on robot foundation models is a weaker investment than adopting a strong external VLA and fine-tuning. If the organisation's differentiator is *the policy architecture* itself (Physical Intelligence, Skild, DeepMind RT-line, NVIDIA GR00T), then building is the differentiator; adopting a competitor's VLA would *remove* the differentiator.

For most organisations, the differentiator is not the VLA — it is the vertical + the data + the deployment surface. A staff-altitude engineer who writes "we will train our own VLA from scratch" without a written argument that the VLA is the differentiator is making a strategic mistake that typically costs a year.

### 2. What is the **adoption cost**?

The adoption cost of a published artefact (model weights + paper + code) is not zero. For an external VLA this is: the fine-tune compute, the data program to bridge the embodiment gap, the evaluation to verify the adopted model meets the organisation's safety / rigour bar, the inference engineering (ONNX / TensorRT export + Jetson / DRIVE deployment — mod-111 chapter 02), the ongoing maintenance when the upstream drops a new version. Adoption cost is **not** free. A staff-altitude call compares build cost **and** adoption cost, not build vs. zero.

For sim platforms, adoption cost includes platform-native learning curve, scene / robot authoring in the platform's format (USD for Isaac, MJCF for MuJoCo, SDF for Gazebo, SDF-URDF for Drake), and the ongoing dependency on the vendor's roadmap. Isaac Lab is open-source but the Isaac Sim parent is NVIDIA-owned; adopting it is adopting a relationship with NVIDIA's roadmap.

### 3. What is the **halt-build trigger** if the call to build is wrong?

The call to build is **always** written with a halt-build trigger — a specific event that signals the organisation has lost the race and should switch to adopt. Example triggers:

- "If an open-weights VLA (any of OpenVLA / Octo / π₀ / GR00T successors) reaches our in-house VLA's held-out success rate by `<date>`, halt in-house VLA training and switch to fine-tune on top of the open-weights model."
- "If an open simulator family reaches our in-house simulator's contact-fidelity bar on `<metric>` by `<date>`, halt in-house simulator development."

Without a halt-build trigger, the build program never halts — it accumulates sunk cost and becomes politically expensive to kill. The halt-build trigger is a **gift to future-you**, not a lack of commitment.

### 4. What is the **halt-adopt trigger** if the call to adopt is wrong?

Symmetric. Example:

- "If the upstream open-weights VLA diverges from our safety requirements (e.g. the maintainers drop a release process we rely on, or the licence changes to prohibit our use), halt adopt and re-evaluate build."
- "If the vendor's roadmap removes a capability the production system depends on, halt adopt."

### 5. What does the **retreat path** look like?

For every build / adopt call, the retreat path from the *other* direction is sketched. If the engineer chose to build and has to retreat to adopt in 12 months, how would they do it? If the engineer chose to adopt and has to retreat to build in 12 months, how would they do it? The retreat path does not have to be cheap; it has to be **named**. An unnamed retreat path is one the organisation discovers it does not have.

## The four axes, worked

### Axis 1 — Robot foundation models

The current (as of this writing) frontier of open-weights and semi-open VLA / policy models includes RT-X / RT-2 and successors (Google DeepMind), OpenVLA (Stanford / UC Berkeley / collaborators), Octo (Berkeley AI Research), π₀ (Physical Intelligence), Isaac GR00T (NVIDIA), and RDT-1B (Tsinghua). The specific model landscape moves on a quarterly cadence — mod-108 is the technical depth, chapter 03 of this module is the discipline for staying current.

A worked staff-altitude call might read:

> *"For the 2026-Q1 through 2027-Q2 window, we adopt π₀ as the base VLA for dexterous manipulation (differentiator: our data program on bimanual kitting, not the policy architecture), and we adopt Isaac GR00T as the base for whole-body humanoid locomotion + reach (differentiator: our deployment envelope and safety case, not the base locomotion policy). We blend — we fine-tune both on our internal data program (mod-106) and compose with our in-house safety monitor + E-stop stack (mod-111). We do not train a from-scratch VLA for either path. Halt-adopt trigger: a licence or availability change in either upstream. Halt-build trigger (on the fine-tune and monitor side): if an upstream ships a drop-in safety-monitor + fine-tune recipe that meets our safety case, adopt that over the in-house wrapper."* <!-- needs-research: specific state of each frontier model's licence and release cadence depends on time of authoring; verify at the point of decision -->

The structure is more important than the specific names. Names change on a quarterly cadence; the structure survives.

### Axis 2 — Simulation platforms

The sim-platform axis is less volatile than the VLA axis — the winners are stable over a year or two — but the build-vs-adopt call is still non-trivial because the cost structure is different. A worked call:

> *"We adopt Isaac Lab as the primary RL training simulator (massively-parallel GPU-accelerated; sits on top of Isaac Sim's USD scene format) and MuJoCo MJX as the secondary for fast contact-heavy policies that fit MJX's physics model (mod-104, mod-107). We adopt Gazebo as the validation-time + ROS-2-native simulator for pre-deployment regression (mod-104). We use Drake where contact-rich manipulation requires the higher-fidelity contact model (mod-109). We do not build an in-house simulator."*

The halt-adopt trigger here is slower-moving — simulator transitions are 12–18-month moves, not 3-month moves — but it still gets written down. The retreat path to a second adoption option is named (Isaac Lab → MuJoCo MJX, with the known gap in scene fidelity).

### Axis 3 — Teleoperation rigs

Teleoperation rigs (ALOHA, Mobile ALOHA, UMI, and the organisation's own in-house rigs) are a mixed build / adopt axis because the hardware is partly open-source and the operational practice is not. A worked call:

> *"We adopt the ALOHA / Mobile ALOHA hardware designs (open-source) and the UMI data-collection pattern (gripper with wrist-mounted camera). We build the in-house operator-training program, inter-operator agreement measurement, adjudication protocol, and failure-mode catalog (mod-106); none of those are shipped with the open designs. The data program is the differentiator, so the build axis sits on the data side."*

### Axis 4 — The data program

The data program is almost always a **build** for a serious robotics organisation, because the differentiator lives in the data. The adopt side is the open datasets (Open X-Embodiment, DROID, BridgeData V2) used as a pretraining base, not as a replacement. A worked call:

> *"We adopt Open X-Embodiment and DROID as pretraining-scale data, and BridgeData V2 for the bimanual pretrain. We build our organisation-internal demonstration dataset with the UMI + ALOHA pattern (axis 3). The data program is a 12-month investment with explicit volume + quality milestones; the dataset is versioned and licensed internally; the release pipeline (dataset → fine-tune → eval → deploy) is the primary throughput axis of the whole ML org."*

## The capability projection — what the roadmap commits the organisation to

The roadmap's **output** is a capability projection the product + exec briefs (chapter 04) draw from. The projection names:

- **Q+1** — what the fleet / portfolio can reliably do (say: "90%+ success on the 50-SKU warehouse pick set under in-distribution conditions, with p99 latency ≤ 50ms and E-stop trip rate ≤ 1 per 10 operating-hours").
- **Q+2 / Q+3** — the near-term roadmap targets (say: "add bimanual fold-and-pack with ≥ 80% success on a 20-fabric held-out set").
- **Q+4 / Q+6** — the strategic bets (say: "expand to a second vertical" or "achieve `<explicit capability>` under the current safety case").

The projection is **numeric where possible** and **honest about uncertainty intervals** — Wilson CIs on fleet success rates (mod-107 methodology), seed bars on policy evaluation (mod-107), latency distributions not single-number latency (mod-111 chapter 02). An exec brief that draws from this projection can quote the numeric claims confidently because they trace to the measured evidence.

A projection that does not quantify or cite is worth less than the paper it is written on and will be contradicted the first time a product manager asks "where does that number come from?"

## The build-vs-adopt call as a *team* conversation, not a solo call

The staff-altitude engineer authors the roadmap; they do not author it alone. A healthy process involves:

- **The level-30 senior ML engineers** on the team — they know the real cost of adoption from the implementation side (what the ONNX / TensorRT export really takes, what the sim-to-real transfer really costs). Their input calibrates the "adoption cost" column.
- **The CV peer** (`computer-vision-engineer`, level 40) — the visual-encoder choice inside the VLA is a joint call (mod-101 chapter 01). Adopt Octo? That ties the vision backbone to Octo's encoder. Adopt π₀? Different vision stack. The CV peer's roadmap and this roadmap are coupled; they are co-authored at the boundary.
- **The fine-tuning peer** (`fine-tuning-engineer`, level 30) — the recipe cost of the adopt path (SFT / PEFT / LoRA / RLHF / DPO for VLAs) is this peer's domain.
- **The training-pipeline peer** (`training-pipeline-engineer`, level 25) — the platform cost of the build path (distributed training, FSDP, Megatron, cluster orchestration) is this peer's domain.
- **The agentic peer** (`senior-agentic-ai-engineer`, level 40) — if the robot runs under an LLM / VLM planner, the planner side is this peer's roadmap; the policy side is this roadmap; they interlock at the SayCan / Code-as-Policies / ReKep boundary (mod-108).
- **The product / exec leadership** — they own the business framing the roadmap serves. The engineer is responsible for *technical defensibility*; product / exec are responsible for *business fit*. Those are different jobs.

The authored roadmap goes through a design-review loop with these partners **before** it ships to the executive. Every disagreement is logged in the roadmap's changelog section; a disagreement that is not logged is one that resurfaces in six months at a worse moment.

## Revisit cadence and off-cycle triggers

The roadmap's default revisit cadence is **quarterly** — aligned to the major conference drops (RSS around July, CoRL around November, ICRA around May, IROS around October, NeurIPS around December, ICLR around May). After each conference, the paper-reading cadence (chapter 03) produces a *what moved this quarter* changelog, and the roadmap's next quarterly revision ingests it.

Off-cycle triggers that force an early revision:

- A frontier paper / weights drop that materially changes the build-vs-adopt calculus on one axis.
- A safety incident in the fleet (mod-111) that invalidates a capability-projection claim.
- A regulatory change (EU AI Act update, EU Machinery Regulation guidance, FDA PCCP guidance update) that changes the risk-register alignment (chapter 05).
- A major organisational change (new business unit, acquired team, pivot of a vertical).
- An unexpected cost or capability surprise in an existing build / adopt choice.

The roadmap names the triggers explicitly. "We will revise this roadmap on the normal quarterly cadence, or off-cycle if any of the following events occur" is a one-paragraph section at the end. The off-cycle triggers are what distinguish a living roadmap from a document that goes stale.

## Common failure modes

- **"The roadmap commits to building everything in-house."** The engineer has not applied question 1 (differentiator). The organisation does not differentiate on the whole stack; it differentiates on a slice. The roadmap should look like a rifle, not a shotgun.
- **"The roadmap adopts everything external."** Different failure, same root cause — the engineer has not identified the differentiator. An organisation that adopts everything has no moat.
- **"Build / adopt call is made but no halt trigger."** The commitment becomes permanent by default. In a year the engineer is defending a decision that stopped being right six months ago.
- **"Capability projection is unquantified."** The exec brief ends up saying "we will significantly improve X". No executive can make a resource allocation call against that. Quantify, with uncertainty intervals, or do not include the claim.
- **"The roadmap has no peer-dependency section."** The build / adopt call touches 4+ peer tracks. If none of them are named, the roadmap has not been socialised and will not survive first contact with reality.
- **"Changelog is empty."** Suggests the engineer is authoring the roadmap fresh every quarter instead of diffing it. The diff is the artefact; a roadmap without a diff cannot be governed.

## Summary

- The 12-18 month roadmap is the single most consequential artefact at staff altitude. It is a **versioned, diffable document**, not a slide deck.
- Four axes dominate — **robot foundation models, simulation platforms, teleoperation rigs, data program**. The build-vs-adopt call on each is defended by five questions: differentiator, adoption cost, halt-build trigger, halt-adopt trigger, retreat path.
- The roadmap's output is a **capability projection** the product and exec briefs draw from — numeric where possible, honest about uncertainty.
- Authoring is a **team conversation** — the level-30 engineers on the team, the CV / fine-tuning / training-pipeline / agentic peers, and the product / exec leadership all contribute.
- Revisit cadence is **quarterly**, with explicit **off-cycle triggers** written down. A roadmap without a diffable changelog is not a living roadmap.
- The failure modes — commit-everything, adopt-everything, no halt trigger, unquantified projection, no peer-dependency, empty changelog — are each signals that the roadmap is not ready for a design review.

Chapter 03 picks up the paper-reading cadence that feeds the quarterly revision.
