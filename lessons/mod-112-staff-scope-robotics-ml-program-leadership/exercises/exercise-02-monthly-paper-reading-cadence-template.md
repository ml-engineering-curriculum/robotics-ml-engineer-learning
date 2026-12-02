# exercise-02: Monthly Paper-Reading Cadence Template

**Estimated effort:** 1 hour

## Objective

Design — on paper, for a specified team shape — the **operating template** for the monthly robotics-ML paper-reading forum: the weekly scan, the forum itself, the quarterly *what moved this quarter* changelog, and the explicit translation pipeline from paper selection to a roadmap revision proposal.

The deliverable is a template the reader could hand to a new staff robotics-ML engineer at their organisation on day one and have them run the forum the following month. It is the operating guide for chapter 03.

## Prerequisites

- Chapter 03 (the paper cadence as a program). This exercise operationalises it.
- Mod-101 chapter 05 (individual paper-reading obligation and the five staff-altitude questions).
- Working familiarity with the six conferences (RSS, CoRL, ICRA, IROS, NeurIPS, ICLR) and the arXiv + lab-blog channels — enough to populate the template with real venue names and real feed URLs.

## Problem statement

Author `paper-cadence-template-<org>.md` in a scratch directory. Design for a team shape of your choice from the following:

- **Shape A** — small robotics-ML team (3-8 engineers): one staff engineer, 2-3 L30 senior engineers, 2-4 L20-L25 engineers. One vertical, one fleet.
- **Shape B** — mid-sized robotics-ML org (10-25 engineers): one staff engineer, 1-2 engineering managers, 4-8 L30 senior engineers, 4-10 L20-L25 engineers, one or two level-50 adjacent folks. 1-2 verticals.
- **Shape C** — large robotics-ML org (25-60 engineers): a small staff-engineering bench (2-3), multiple teams under engineering managers, specialist tracks (VLA, sim, perception, deploy, safety). 2+ verticals or a frontier-lab shape.

Pick one shape and state it at the top of the template. The template must scale naturally to the shape; a shape-A template that pretends to be shape-C (or vice versa) is a fail.

The template must contain the following sections, each as a concrete, runnable specification — not aspirational prose:

### 1. The venue + channel scan list

- **Venues** — the six conferences from chapter 03, plus any vertical-specific venue the team's fleet justifies (`ISMR`, `Humanoids`, `FSR`, `CASE`, etc.).
- **arXiv subscription pattern** — which categories (`cs.RO` + `cs.LG` + `cs.AI` + anything else), with a plausible keyword-filter strategy.
- **Lab blogs on the watch list** — named, with URL. Pick the 6-10 that are load-bearing for the team's roadmap (chapter 02). The chapter-03 list is a floor; what you add is specific to the team.
- **Open-source release monitoring** — which repos / orgs on GitHub + HuggingFace are being watched.

### 2. The weekly scan — concrete operating specification

- Who runs it (every L25+? L30+? the whole team?)
- Time allowance per engineer per week (chapter 03 suggests 30-60 min)
- Where the output goes (specific Slack channel / Linear project / repo file) — pick one.
- The post format (what tags, what the one-sentence "why this matters" looks like) — sketch one example post.
- The curation rule (who promotes which posts to the monthly forum queue).

### 3. The monthly forum — the operating meeting itself

- Date / time anchor — "first Wednesday of the month, 14:00 local" style; pick a concrete anchor.
- Attendance rules — who is expected, who is optional, who is explicitly not in scope.
- Curation — chapter 03's 2-4 papers / month. Who picks (default: staff engineer; sometimes rotated — specify your rotation policy).
- Deep-reader rotation — how volunteer deep readers are assigned; how often an L30 engineer is in the deep-reader seat vs. an L25 engineer.
- Forum structure — minute-level agenda. Chapter 03 says the five-question walk-through takes 10-15 minutes per paper; plan the full 60-90 minutes including discussion.
- Deliverables from the forum — the one-paragraph writeup per paper. Who authors, where it is archived, how it feeds the changelog.

### 4. The quarterly *what moved this quarter* changelog

- Structure (chapter 03 gives the six-section outline).
- Author (default: staff engineer).
- Recipients (the whole robotics-ML org, the CV / agentic / fine-tuning / training-pipeline peer leads, the product / exec audience).
- Review / sign-off (whose sign-off the changelog needs before it goes to exec).
- Archival location (where it lives, versioned).

### 5. The paper-to-roadmap pipeline

Chapter 03's funnel diagram, specialised to the team shape:

- How many items per week enter the scan;
- How many papers per month reach the forum;
- How many per month trigger a roadmap revision proposal;
- The explicit pathway from forum writeup → quarterly changelog → roadmap edit → design review → sign-off.

Include **two worked examples**: a paper that **does** flip a roadmap row (chapter 03's walkthrough is a good template) and a paper that **does not** flip the roadmap but is still archived with the "why we did not flip" reasoning (chapter 03's step 7). Both are staff-altitude behaviours; both deserve a concrete walk-through.

### 6. Failure-mode checklist

List the chapter-03 common failure modes and, for each, what the operating pattern does to prevent it. A template that acknowledges "the time slot drifts" and specifies the mitigation is stronger than one that pretends the risk is not there.

## Requirements

- **Specify, do not aspire.** "We will run a monthly forum" is not a template; "the first Wednesday of each month at 14:00 local, chaired by the staff engineer, with 2-4 papers curated by the staff engineer by the prior Friday, attended by L30+ engineers mandatorily and L25 engineers encouraged, with deep-reader duty on a two-month rotation" is.
- **The template must fit the team shape you picked.** A shape-A team cannot afford a shape-C's time commitment; a shape-C team's template has to specify the sub-team structure the forum runs on.
- **Include the operating artefacts.** The template must include (or at least sketch) the Slack-channel post template, the deep-reader writeup template, the quarterly changelog outline, and the paper-to-roadmap revision proposal shape.
- **Real URLs for the channel lists.** Chapter 03 names arXiv `cs.RO` and the mod-101 resources list of lab blogs — your template must link to the actual pages, so it is immediately usable.
- **The two worked examples are not optional.** The template that specifies a process without walking the process through at least twice is untested; the exercise does the testing.

## Starter guidance

- The template is a **document the reader hands off**. Author it in the voice of "if I were leaving my role tomorrow, here is the operating manual I would leave behind."
- **The staff engineer is in the deep-reader rotation too.** A template that puts the staff engineer only in the chair role communicates the wrong altitude signal. Chapter 06 is explicit about this.
- **The failure-mode checklist is the strongest part of the template** when done well. A template that honestly names "the forum has become a lecture series" as a failure mode and specifies "chair rotates to L30 twice a year to reset" is better than a prescriptive template with no failure recognition.
- Keep the template under **ten pages**. Beyond that it becomes an operations manual no one reads.

## Acceptance criteria

- [ ] `paper-cadence-template-<org>.md` exists as a single file; the team shape (A / B / C) is explicit at the top.
- [ ] The venue + channel list cites real URLs for every item (link to arXiv listings, real lab blog URLs, specific GitHub orgs).
- [ ] The weekly scan section specifies the owner, the time allowance, the output channel, the post format (with an example), and the curation rule.
- [ ] The monthly forum section specifies the time anchor, attendance rules, curation ownership, deep-reader rotation, minute-level agenda, and the per-paper deliverable.
- [ ] The quarterly changelog section specifies the structure, author, recipients, sign-off, and archival location.
- [ ] The paper-to-roadmap pipeline section includes **two** worked examples — one that flips a roadmap row, one that does not.
- [ ] The failure-mode checklist cites at least five of chapter 03's common failure modes with a specific mitigation each.
- [ ] The template is under ten pages and could be handed to a successor on day one.

## Stretch goals

- **Author the template's corresponding one-paragraph *why this cadence* note for the executive brief** (chapter 04 template 5). The executive does not read the ten-page template; they read the one paragraph that justifies the cost.
- **Design a shape-mismatch mitigation.** What does the template look like when it has to shrink (team layoff or re-org) or grow (new vertical onboarded)? Sketch the two transitions.
- **Pair this exercise with exercise-01's roadmap.** Trace one specific build-vs-adopt call in exercise-01 back to a plausible paper that would have motivated it, and show how the template would have surfaced that paper in the funnel.
- **Design the joint-forum pattern** with the CV peer (`computer-vision-engineer`) and the agentic peer (`senior-agentic-ai-engineer`) that chapter 03 names. What is the cadence, what are the overlap topics, who chairs?
