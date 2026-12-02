# Mentoring L25-L30 Engineers and Authoring the Promotion Rubric

## Motivation

The staff-altitude robotics-ML engineer is accountable for the **technical bar** of the organisation's robotics-ML team. That accountability shows up in three places: the level-30 senior ML engineers who grow into the staff-altitude call (so the engineer eventually has a peer, not a single-point-of-failure problem), the level-25 training-pipeline / fine-tuning / AI-risk peers who grow alongside this role on their own ladders, and the written rubric the organisation uses to decide who is ready for the next level.

A staff-altitude engineer who ships work and does not mentor is operating as a very productive level-35 engineer — the raise of altitude at 40 is the one at which mentoring stops being optional. Equivalently: the rubric for level 40 explicitly includes "has developed engineers to the next level"; an engineer who checks every other box but this one is not operating at level 40 yet.

This chapter writes the mentoring program and the promotion rubric the engineer authors for the organisation. The rubric itself extends from level 20 up to level 40; the mentoring intensity is heaviest at L25 → L30 (the single-team engineer growing into senior) and at L30 → L40 (the senior growing into staff).

## What mentoring at this altitude actually is

Mentoring at staff altitude is not scheduled coffee chats. It is **four concrete programs**:

1. **Design reviews** — the structured review of any non-trivial artefact (a new policy architecture; a new eval harness; a new sim platform integration; a new safety-case slice). The staff engineer is the chair of the review for non-trivial work; the author is typically a level-25 or level-30 engineer. The review is where the technical bar is set and transmitted.
2. **The paper-reading forum rotation** (chapter 03) — the deep-reader rotation is explicitly a mentorship mechanism. Rotating deep-reader duty to L25 / L30 engineers develops the five-question discipline mod-101 chapter 05 named.
3. **Project ownership transfer** — the staff engineer explicitly hands off project ownership to L30 engineers who are growing into the senior-to-staff transition, with the staff engineer still accountable for the program outcome but **not** the day-to-day call.
4. **Written feedback at promotion cycles** — the staff engineer is the one who authors the technical-depth sections of promotion packets for L25-L30 engineers, using the rubric below. Verbal feedback is not enough; written, cited feedback is.

A staff engineer who does the first two but not the third and fourth is not developing engineers; they are running a reading group. The transfer-of-ownership and written-feedback mechanisms are where the mentoring compounds.

## The design-review discipline as a mentoring tool

The design review is the single highest-leverage mentoring surface at this altitude. A pattern that works:

### The review request

The author (L25 / L30) posts a design document — not a slide deck — at least 48 hours before the review. The document covers:

- **What** the author is proposing to build / adopt / change.
- **Why** — the problem statement and the alternatives considered.
- **How** — the technical approach at the level of specific choices (architecture, library, integration point, evaluation plan).
- **Risks** — what could go wrong, what the fallback is.
- **Peer dependencies** — who else (CV peer, fine-tuning peer, infra peer) the proposal touches.
- **Evaluation** — how the author will know whether the proposal worked.

The document length is 1–4 pages. Anything shorter has not done the thinking; anything longer has not synthesised.

### The review itself

Staff engineer chairs. Attendance: the author, 1-2 peers at the author's level (horizontal calibration), the staff engineer (altitude calibration), and often one level-higher-than-the-author engineer rotating through (so the next-level perspective is heard).

The chair's job is **not** to lecture. The chair's job is:

1. **Ask the staff-altitude questions.** "What is the halt-build trigger on this?" "What is the peer dependency you are not naming?" "Where is this in the roadmap?" These are the questions mod-101 chapter 01 and this module's chapters 02-05 named; the review is where the author learns to ask them unprompted.
2. **Call out what is well-done.** Verbal recognition in a group review matters. An author who only hears what they missed does not grow; they retreat. Pick two specific things the author did well; name them explicitly; move on.
3. **Make the technical calls that need the staff altitude to be made.** The staff engineer is in the room because some calls (sim-platform choice, VLA backbone choice, safety-case slice) need staff-altitude judgment. Make those calls, with the reasoning out loud so the author sees the altitude.
4. **Leave what belongs to the author.** The author owns the project. A staff engineer who makes every call in the review is not running a design review; they are dictating. Resist. If the author's call is 85% as good as the staff engineer's call, let the author's call stand and watch them get to 100% over the next cycle.

### Writeup

A one-page review record. What the author proposed; what the review decided; which calls were deferred to the staff engineer; what the follow-ups are. The record goes into the project's archival folder. A year later the author re-reads it and sees how far they have come; two years later the staff engineer re-reads it and sees who they developed.

## The project-ownership-transfer pattern

The L30-to-L40 transition does not happen by osmosis. It happens through a **deliberate ownership transfer**: the staff engineer picks an L30 engineer who is ready, picks a project that is genuinely multi-team / cross-boundary (the kind of work that develops staff-altitude judgment), and hands the project over. A pattern that works:

- **Pre-transfer** (3–6 months): the L30 engineer shadows the staff engineer on an existing program — attends the design reviews, co-authors the chapter-02 roadmap revision, co-authors one of the chapter-04 briefs, attends the chapter-05 risk-register sync.
- **Transfer**: the L30 engineer is named owner of a specific sub-program — one of the roadmap axes (chapter 02), or one of the briefing templates (chapter 04), or a slice of the portfolio register (chapter 05). The staff engineer is still accountable for the program outcome and is the escalation path, but the L30 engineer makes the day-to-day call.
- **Post-transfer** (6–12 months): weekly sync with the staff engineer, monthly joint review of the sub-program's state. The L30 engineer's growth is explicitly tracked against the staff-altitude rubric below.
- **Promotion case**: the written feedback the staff engineer authors for the L30 engineer's promotion packet uses the sub-program's artefact set as evidence.

This pattern is the single most powerful mentorship mechanism available at staff altitude. An engineer who is handed real ownership and real accountability develops faster than an engineer who is given stretch tasks inside a scope the mentor still owns.

## The robotics-ML-engineer promotion rubric

The promotion rubric is a **written, published-to-the-org** artefact. It covers levels 20 through 40, with the deepest detail at the two transitions this module is about (L25 → L30, L30 → L40). The rubric below is the staff engineer's template; the organisation's HR / engineering-management function may add cross-cutting rubric elements (collaboration, communication, inclusion) on top — those typically live in the engineering-manager's rubric (`ai-infra-team-lead`, peer, level 40; chapter 07) and are additive.

The rubric is organised by **dimension** (what the engineer does) × **level** (altitude). Dimensions:

- **D1 — Technical depth in the embodied-AI stack** (mod-101 through mod-110 content).
- **D2 — Deployment-to-hardware and safety engineering** (mod-111 content).
- **D3 — Program leadership, roadmap, and cross-audience communication** (this module's content).
- **D4 — Mentoring and technical-bar-setting**.
- **D5 — Boundary-awareness and peer-track engagement**.

### D1 — Technical depth in the embodied-AI stack

| Level | Expected depth |
|---|---|
| **L20 (ml-engineer)** | PyTorch fluency; can train a policy network on a published dataset; follows a recipe |
| **L25 (training-pipeline / ai-risk)** | Primary ownership at the peer-track scope — distributed training platform, risk engineering craft |
| **L30 (senior-ml-engineer)** | Owns one production robotics ML project end-to-end: training loop, data, eval, deploy. Fluent in the mod-105 / mod-106 / mod-107 / mod-108 recipes at implementation depth |
| **L40 (robotics-ml-engineer)** | Owns the stack architecture across the fleet; makes build-vs-adopt calls on VLAs / sims / teleop; authors the roadmap; holds the organisation current with the field |

### D2 — Deployment-to-hardware and safety engineering

| Level | Expected depth |
|---|---|
| **L20** | Can export a model to ONNX; follows a deploy recipe |
| **L25** | Not primary scope (the L25 peers are training-pipeline / ai-risk — their scope is different) |
| **L30** | Owns one policy's deploy end-to-end: ONNX / TensorRT / Triton (mod-111 chapter 02), Jetson Orin / Thor target (mod-111 chapter 03), the real-time ROS 2 profile (mod-111 chapter 04), the watchdog / E-stop integration (mod-111 chapter 05), the per-vertical safety-case slice (mod-111 chapters 06-10), the packaged safety case (mod-111 chapter 11) for their release |
| **L40** | Owns the portfolio across releases: the portfolio register (chapter 05), the EU AI Act + EU MR alignment (chapter 05), the regulator and safety briefs (chapter 04), the cross-peer sign-offs |

### D3 — Program leadership, roadmap, and cross-audience communication

| Level | Expected depth |
|---|---|
| **L20** | Executes within a scoped project |
| **L25** | Owns a slice; contributes to design reviews |
| **L30** | Owns one project's cross-audience briefs for their release; participates in the roadmap review; chairs design reviews within their project |
| **L40** | Authors the roadmap (chapter 02); runs the paper-reading forum (chapter 03); maintains the briefing pack (chapter 04); owns the portfolio register (chapter 05); is the technical face of the robotics-ML program to the organisation |

### D4 — Mentoring and technical-bar-setting

| Level | Expected depth |
|---|---|
| **L20** | — (receive mentoring, not give) |
| **L25** | Mentors L20 engineers on their peer-track craft |
| **L30** | Mentors L20-L25 engineers on their project; participates in design reviews as a peer reviewer |
| **L40** | Mentors L25-L30 engineers on staff-altitude judgment; **has developed at least one engineer to the next level**; authors this rubric; chairs design reviews across projects |

The L40 row's "has developed at least one engineer to the next level" criterion is the one that distinguishes a staff engineer from a very productive level-35 engineer. It is explicitly on the rubric; it is explicitly evaluated in the L40 promotion packet.

### D5 — Boundary-awareness and peer-track engagement

| Level | Expected depth |
|---|---|
| **L20** | Aware that peer tracks exist |
| **L25** | Engages with 1-2 peer tracks in their immediate scope |
| **L30** | Engages with the CV / fine-tuning / training-pipeline / eval peers on their project; respects the deferral contract (mod-101 chapter 01) without being told |
| **L40** | Authors the program-level deferral contract (mod-101 chapter 01, scaled up); engages with the full peer set; cites up to principal and sideways to staff-ML + engineering-manager peers (chapter 07) |

## How to use the rubric

- **Publish it.** The rubric is a public document in the organisation (in the robotics-ML team's internal docs, visible to every engineer on the team, visible to the engineering-management peer). Secret rubrics are not rubrics.
- **Cite it in 1:1s.** When the staff engineer gives feedback to an L25 or L30 engineer, the feedback cites the rubric row. "In D3, you are at L30 today, with evidence X, Y, Z. To reach L40, the gap is in `<specific dimension>`. Here is how we work on it." Specific beats vague.
- **Cite it in design reviews.** When an L30 engineer is chairing a design review well, the staff engineer explicitly calls out the D4 L30 row's expectation and congratulates the engineer on growing into it.
- **Cite it in promotion packets.** The staff engineer is the author of the technical-depth sections of promotion packets for L25-L30 engineers. The sections cite the rubric, cite the artefact evidence, and are written in a tone the promotion committee can read without translation.
- **Revise it on a cadence.** The rubric itself is a configuration-managed artefact. As the field moves (mod-108 VLAs become the baseline instead of the frontier; mod-111's EU AI Act alignment becomes the floor; a new modality enters the stack), the rubric moves. An annual rubric revision is a healthy cadence.

## Writing the promotion case — the staff engineer's craft

A promotion case written by a staff engineer should be one the promotion committee can act on directly. Shape:

1. **One-paragraph recommendation.** Explicit: "I recommend `<engineer>` for promotion from L30 to L35 / L40, effective `<cycle>`."
2. **Rubric-row-by-rubric-row evidence.** For each dimension, where the engineer is today (with artefact citations) and where the rubric's next-level threshold is. The gap, if any, is explicit.
3. **Representative artefacts** (links): a design document the engineer authored, a safety-case slice they shipped, a chapter-04 brief they maintain, a paper-forum writeup they produced.
4. **Peer testimonials** (quotes): the CV peer, the fine-tuning peer, the infra peer who the engineer works with. The staff engineer solicits these actively; they are not optional.
5. **Growth trajectory**: where the engineer has grown over the past 12 months; what they will grow into next.
6. **Any concerns, explicitly named.** A promotion case with no concerns is less credible than one that names concerns and addresses them. "The one gap is D3 — the engineer has not yet owned a full cross-audience briefing pack. Plan: in the next two quarters, they will co-author the chapter-04 pack for the humanoid fleet."

A case authored this way is hard to argue with. It is also what the engineer **deserves** — a staff engineer who writes a casual, low-effort promotion case is failing their mentorship obligation at the moment it matters most.

## Mentoring what you are not (yet) the best at

An uncomfortable truth: a staff engineer's reports and mentees will, over time, exceed the mentor on some specific dimensions. The L30 engineer who is the organisation's deepest sim-to-real expert may exceed the staff engineer on sim-to-real; the L30 engineer who is the organisation's deepest VLA-fine-tune expert may exceed the staff engineer on VLA fine-tune.

This is a **feature**. The staff engineer's altitude at that point is on the *program*, not on being the single deepest person on every dimension. The mentoring the staff engineer provides at that stage is on staff-altitude judgment, on the boundary to peer tracks, on the cross-audience brief — not on the dimension the mentee has already surpassed them on.

A staff engineer who cannot be surpassed on a dimension by their L30 is not developing engineers.

## Common failure modes

- **"Staff engineer chairs every design review by lecturing."** Reviews become performances, not calibration. Author growth stalls. Rotate chairing; consciously let the author's call stand when it is good enough.
- **"Mentoring is informal 1:1 coffee."** Nothing wrong with coffee, but if it is the only mechanism there is no written record and no scaling. Design reviews + written feedback are the load-bearing surfaces.
- **"Promotion case is a form."** Low-effort promotion cases embarrass the mentor and fail the mentee. Write the case with the care the engineer's career deserves.
- **"Rubric is kept but not used."** A rubric that is not cited in 1:1s and promotion cases is theatre. Cite it.
- **"No L30 has grown to the next level in two years."** The D4 L40 row is failing. Either the staff engineer is not transferring ownership, or the organisation does not have a clear path for L30 → L40 growth. Both are fixable; the staff engineer is accountable for noticing and acting.
- **"Mentoring is only for engineers who look like me."** A staff engineer who develops a narrow set of engineers fails the team. The mentoring obligation is for the **team**, not for the engineers the mentor is personally most comfortable with.
- **"No testimonials in the promotion packet."** The committee reads a one-voice case and under-weights it. Testimonials from peer-track leads (CV, fine-tuning, infra) are not optional.

## Summary

- Mentoring at staff altitude is four concrete programs — **design reviews**, the **paper-reading forum rotation**, **project-ownership transfer**, and **written feedback at promotion cycles**. The last two are the load-bearing ones.
- Design reviews are the single highest-leverage mentoring surface. Chair-as-facilitator, not chair-as-lecturer; call out what is well-done; make the staff-altitude calls with the reasoning out loud; leave what belongs to the author.
- Project-ownership transfer — handing a real sub-program to a growing L30 engineer — is how L30-to-L40 growth actually happens.
- The **promotion rubric** covers D1 (embodied-AI stack depth), D2 (deployment / safety), D3 (program leadership), D4 (mentoring + technical bar), D5 (boundary-awareness + peer engagement). The rubric is published, cited, revised annually.
- The D4 L40 criterion — "has developed at least one engineer to the next level" — is what distinguishes a staff engineer from a very productive level-35 engineer.
- Written promotion cases are evidence-cited, rubric-row-by-rubric-row, with peer testimonials and named concerns. A low-effort case fails the mentee.
- A staff engineer whose mentees exceed them on specific dimensions is **succeeding**, not failing — the altitude is on the program.

Chapter 07 picks up the boundary citations — up to principal, sideways to staff-ML-engineer, sideways to the engineering-manager peer — and closes the module.
