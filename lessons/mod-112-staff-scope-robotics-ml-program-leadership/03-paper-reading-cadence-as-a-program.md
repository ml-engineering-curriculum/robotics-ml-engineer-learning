# The Monthly Paper-Reading Cadence as a Program

## Motivation

Mod-101 chapter 05 pinned the paper-reading obligation at the **individual** level: at staff altitude, the engineer is responsible for knowing what RSS / CoRL / ICRA / IROS / NeurIPS / ICLR shipped and translating that into build-vs-adopt calls. This chapter scales it up to a **program**: a monthly recurring cadence the whole robotics-ML org runs on, a *what moved this quarter* changelog the organisation re-reads, and a translation mechanism from paper selections into the roadmap chapter 02 authored.

A staff-altitude engineer who reads papers quietly on their own is a sub-staff-altitude engineer. The job at level 40 is to **make the whole team current** — the mentoring obligation (chapter 06) runs through this — and to feed the roadmap continuously. Without the cadence, the roadmap goes stale in one quarter; with the cadence, the roadmap stays honest.

## The six venues + three channels (recap from mod-101 chapter 05)

Venues the program tracks:

- **Robotics-first** — **RSS**, **CoRL**, **ICRA**, **IROS**.
- **ML-first with robot-learning depth** — **NeurIPS**, **ICLR**. (Plus **ICML** and the planning-adjacent **AAAI / IJCAI** as a lower-priority rotation.)

Communications channels:

- **arXiv** — `cs.RO`, `cs.LG`, `cs.AI` recent-listings pages.
- **Lab blogs** — DeepMind, Google Research, NVIDIA Research, Physical Intelligence, TRI, OpenAI, Meta FAIR, BAIR, SAIL, CMU RI, and the specialised labs on the organisation's watchlist.
- **Open-source releases** — code and model drops (Open X-Embodiment, OpenVLA, Octo, π₀, Isaac Lab, LeRobot) which often lead the paper.

The venue list is the **floor**, not the ceiling — if the organisation operates in a vertical with its own venue (`ISMR` for medical, `FSR` for field robotics, `Humanoids`, `CASE`), that venue is added to the rotation.

## The cadence — what happens when

The program has three overlapping loops. A sustainable, low-friction operating model:

### Loop 1 — weekly scan (individual, 30-60 min)

Every engineer at level 25+ on the team runs a weekly arXiv scan + lab-blog pass. The staff-altitude engineer does this too — it is not delegated out. Output: each engineer drops 1–3 arXiv / blog links into a shared channel (Slack, Linear, a lightweight paper-queue repo) tagged with:

- `#paper-scan` plus the rough topic (`#vla`, `#sim`, `#perception`, `#rl`, `#locomotion`, `#manipulation`, `#safety`, etc.).
- A one-sentence "why this matters" line.

That's it. The scan is deliberately low-friction — if it feels like bureaucracy, engineers drop out. 30 minutes a week, 1–3 links, one sentence each.

### Loop 2 — monthly reading forum (team, 60-90 min)

Once a month, the team runs a **reading forum**. Before the forum:

- The staff-altitude engineer curates the shared queue down to **2–4 papers** that are either (a) load-bearing for the current roadmap axes (chapter 02), (b) a direct challenge to a build-vs-adopt call, (c) a surprising result the team should calibrate against.
- Each curated paper gets a volunteer **deep reader** from the team — typically a level-25 or level-30 engineer. The staff-altitude engineer deep-reads one of the papers themselves; the rest are distributed as a mentorship rotation (chapter 06).

At the forum:

- Each deep reader does a 10–15-minute walk-through of their paper. Structure the walk-through to answer the five staff-altitude questions from mod-101 chapter 05:
  1. What's the method?
  2. Does the evidence meet production-rigour (seed bars, Wilson CIs, held-out tasks, perturbation-robustness, honest failure analysis)?
  3. Does it fit the stack? Where (perception / policy / controller / planner / safety)?
  4. Does it supersede something the team has been investing in?
  5. What's the build-vs-adopt call this paper triggers?
- The team discusses. The staff-altitude engineer is **not** the lecturer; they are the chair. Their job is to ask the staff-altitude questions when the deep reader misses one and to connect the paper to the roadmap.

Deliverable from each forum: a short paragraph (3–5 sentences) per paper, written up for the quarterly changelog.

### Loop 3 — quarterly "what moved this quarter" changelog + roadmap input

Once a quarter — aligned to the conference drop cadence — the staff-altitude engineer produces the **what moved this quarter** changelog. This is a *document*, not a slide. Structure:

```
what-moved-<org>-<yyyy-qN>.md

1. Headline (one paragraph)
   The 2-3 most consequential field moves this quarter, in the engineer's words.
2. The frontier moves, by axis
   For each of the four roadmap axes (chapter 02):
     - What shifted this quarter (cite papers / releases)
     - What the current best open-weights / open-sim / open-data state of the art is
     - Build-vs-adopt implications for the roadmap
3. The curated reading list (what the team read, with the one-paragraph writeups)
4. Observed blind spots
   What topics the team DID NOT read enough of this quarter and should prioritise next
5. Proposed roadmap revisions
   Specific proposed edits to chapter-02's roadmap — WHICH cells in the build-vs-adopt table this changelog proposes to flip, and why
6. Recipients
   - The whole robotics-ML org
   - The CV peer, agentic peer, fine-tuning peer, training-pipeline peer leads
   - The product / exec audience (summarised; the executive brief in chapter 04
     draws from this)
```

The changelog is the **feed** that keeps the roadmap honest. Every roadmap revision (chapter 02) cites the changelog(s) that motivated its edits. A roadmap that cannot be traced back to a changelog is drifting on vibes.

## Shortlist / deep-read / adoption-decision — the paper-to-roadmap pipeline

Not every paper on the weekly scan reaches the roadmap. The funnel at staff altitude:

```
~100-300 arXiv posts / blog items per week (`cs.RO`, `cs.LG`, lab blogs)
       |
       | weekly scan, engineer-level triage
       v
~5-15 papers / week into the team's queue
       |
       | monthly curation by staff-altitude engineer
       v
2-4 papers / month into the reading forum
       |
       | forum deep-read + discussion
       v
0-2 papers / month that trigger a roadmap revision proposal
       |
       | quarterly changelog + roadmap revision
       v
Edits to the chapter-02 build-vs-adopt table (sometimes zero; sometimes one axis flips)
```

Most papers never reach the roadmap — and that is correct. A roadmap that flips on every paper is noise, not signal. A paper reaches the roadmap only when it is **load-bearing for a build-vs-adopt call** or when it **invalidates a capability projection**. Two or three roadmap-moving papers per year is a plausible rate for an organisation that is paying attention.

## Translating a paper into a roadmap move — a worked walkthrough

Scenario: a new frontier VLA with open weights, plus a reported significant improvement on a held-out cross-embodiment task set, drops at CoRL.

1. **The weekly scan picks it up.** Multiple engineers drop the arXiv link into the queue within 48 hours of release. (If no one drops it, the staff-altitude engineer notices the gap in the quarterly changelog and reinforces the weekly scan at the next forum.)
2. **Monthly curation.** The staff-altitude engineer promotes it for the next forum. Volunteer deep reader is assigned — probably a level-30 engineer on the fine-tuning / VLA path.
3. **Deep read.** The deep reader prepares the five-question walk-through. They reproduce the reported success rate on a published eval if feasible (`OpenVLA`-style or `Open X-Embodiment eval`) — or flag that the reproduction is pending.
4. **Forum discussion.** The team evaluates: Does this paper's evidence meet our production-rigour bar (mod-107 standard)? Does it dominate our current adopted VLA (chapter 02 axis 1) on the embodiments we care about? Is the licence usable for our deployment? Are there any safety / adversarial-robustness gaps relative to our risk register (chapter 05)?
5. **Roadmap implication.** If the paper dominates the current adopted VLA on our embodiments *and* the licence is usable *and* the fine-tune cost is acceptable, chapter-02's halt-adopt trigger for the current VLA fires. The staff-altitude engineer drafts a proposed row-flip in the build-vs-adopt table, cites the paper + the evaluation evidence, and brings it to the quarterly roadmap revision.
6. **If the row flips.** Chapter-02's retreat path from the previous VLA kicks in: migrate the fine-tune recipe, rerun the per-release eval, update the model card (mod-111 chapter 11), update the risk register (chapter 05), update the cross-audience briefings (chapter 04), schedule the fleet migration.
7. **If the row does not flip.** The paper still gets a paragraph in the quarterly changelog — "we read this, here is the reason we did not flip, here is the specific evidence we would need to see to flip next quarter". The next quarter's scan watches for that evidence.

Note that step 7 is as important as step 6. **Explicitly declining** to move on a paper, with a cited reason, is a staff-altitude behaviour. Silently ignoring it is sub-staff-altitude.

## Running the forum — practical notes

- **Keep it on the calendar.** First Wednesday of the month, same time slot, recurring. If it keeps getting rescheduled it dies.
- **Rotate deep-reader duty.** Every L25+ on the team deep-reads roughly one paper per quarter. The staff-altitude engineer deep-reads too and does not just chair — leading by doing is the point (chapter 06).
- **Attendance is not mandatory for L20 engineers.** It should be open, and L20 engineers who want to attend should be welcome, but it is not their job yet. At L25 attendance is expected; at L30+ absence requires a reason.
- **Video or in-person, not just reading.** The discussion is the point — the deep read is visible in the one-paragraph writeup, the *discussion* is where the team-wide calibration happens. If the forum becomes an async book club the mentorship value drops.
- **Record the writeups, not the discussion.** The writeups are archival; the discussion is contextual and does not need a transcript.
- **Watch for group-think.** If the forum always decides "no, our existing choice is fine", the staff-altitude engineer is probably chairing too hard. Occasional contrarian deep-reads ("here is an argument for flipping, even though the group thinks we should not") are healthy.

## Interaction with the CV peer and the agentic peer

The robotics-ML paper rotation overlaps heavily with the CV peer's paper rotation (visual backbones, 3D vision, VLM internals, generative vision) and the agentic peer's paper rotation (planner-over-policy, tool-use, long-horizon reasoning). A staff-altitude program looks like:

- **Monthly joint forum with the CV peer** on the visual-encoder / VLM axis — the encoder choice inside the VLA is a joint call (mod-108; chapter 02 axis 1). The CV peer has deeper backbone / VLM depth; this role has deeper deployment / robotics-eval depth. Both sides benefit.
- **Occasional joint forum with the agentic peer** on the planner-over-VLA axis — SayCan / Code-as-Policies / ReKep-style patterns live at this boundary (mod-108). A joint forum once a quarter is usually enough.

These joint forums are also where the program-scale deferral contract (chapter 02) is kept current.

## How the paper cadence feeds the other deliverables

| Downstream | Feed from the paper cadence |
|---|---|
| Chapter 02 roadmap | Quarterly changelog → roadmap revision proposal |
| Chapter 04 cross-audience briefing | "Headline" section of the changelog feeds the executive brief |
| Chapter 05 risk register | New adversarial-ML or OOD papers feed the mitigations column |
| Chapter 06 mentoring + promotion rubric | Deep-reader rotation is one of the rubric's staff-altitude signals |
| Chapter 07 boundary citation | Industry-wide papers that are *principal-ML-engineer* territory get flagged up |

The forum is not just a reading group; it is the **operating heart** of the program.

## Common failure modes

- **"We ran a reading group twice and it fizzled."** The curation is too heavy, or the time slot drifts, or the deep-reader rotation falls on the same people. Make curation lighter, pin the time slot, and share the rotation.
- **"Every paper leads to a roadmap flip."** Suggests the engineer is pattern-matching, not deeply reading. Papers that flip the roadmap are rare; the five-question discipline is the filter.
- **"No paper has flipped the roadmap in a year."** The opposite failure — the engineer is too conservative or the forum has not been reading the right papers. Seed in a contrarian reading or two.
- **"The quarterly changelog is 20 pages."** It is replacing the roadmap instead of feeding it. Tighten to 2–4 pages.
- **"The forum has become a lecture series."** The staff-altitude engineer is chairing instead of facilitating, or has stopped deep-reading themselves. Rotate the chair occasionally to level-30 engineers; keep deep-reading as a leader.
- **"Papers are discussed; no writeup is kept."** The writeup is the archival artefact that feeds everything downstream. No writeup = no feed to the roadmap, no feed to the exec brief. Discipline on the one-paragraph writeup.

## Summary

- Paper-reading at staff altitude is a **program**, not a solo habit — the weekly scan, monthly forum, and quarterly *what moved this quarter* changelog are the operating loops.
- The venue list — RSS, CoRL, ICRA, IROS, NeurIPS, ICLR — is the floor; add vertical-specific venues as needed; arXiv + lab blogs + open-source releases round out the scan.
- The funnel runs from ~100-300 items/week down to 2-4 papers/month in the forum to 0-2 papers/month that trigger a roadmap revision.
- The changelog is the **feed** that keeps the roadmap honest; every roadmap revision cites the changelog(s) that motivated it; explicitly declining to move on a paper is a staff-altitude behaviour.
- Joint forums with the CV and agentic peers keep the cross-boundary call current.
- Common failure modes are fixable with discipline — lighter curation, pinned time slot, shared rotation, one-paragraph writeups kept as the archival feed.

Chapter 04 picks up the cross-audience briefing templates that the changelog and the roadmap flow into.
