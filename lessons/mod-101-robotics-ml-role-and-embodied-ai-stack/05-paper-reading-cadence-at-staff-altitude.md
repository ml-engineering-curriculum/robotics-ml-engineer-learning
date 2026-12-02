# Paper-Reading Cadence at Staff Altitude

## Motivation

The frontier of this field moves on quarters, not years. A policy architecture that was state-of-the-art at CoRL in one year is the baseline at the next ICRA and the integration default by the following RSS. At level 30 — single-team ML engineering — reading papers is a nice-to-have: the engineer learns what their team's techniques are from their team. At **level 40 — staff altitude in the ML Engineering family** — reading papers is a job obligation: the engineer is the one who tells the team what the field just did, whether the team should adopt it, and when the organisation should stop investing in an approach the field has moved past.

This chapter sets the cadence. The depth — curated reading lists, the build-vs-adopt calls that flow out of them, the mentorship obligation to level-25 / 30 engineers — is **mod-112 territory**. This chapter anchors the obligation and names the venues.

## The six conferences that cover the field

The staff-altitude obligation is to **stay current with six conferences**:

- **[Robotics: Science and Systems (RSS)](https://roboticsproceedings.org/)** — single-track, selective, the premier robotics-systems conference. Proceedings openly available.
- **[Conference on Robot Learning (CoRL)](https://proceedings.mlr.press/v229/)** — the robot-learning venue; proceedings in the PMLR series.
- **[IEEE International Conference on Robotics and Automation (ICRA)](https://www.ieee-ras.org/conferences-workshops/fully-sponsored/icra)** — the largest robotics conference by volume; IEEE Xplore publication.
- **[IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)](https://www.ieee-ras.org/conferences-workshops/fully-sponsored/iros)** — the second large-volume robotics conference; IEEE Xplore publication.
- **[Neural Information Processing Systems (NeurIPS)](https://proceedings.neurips.cc/)** — the ML venue with the strongest robot-learning / world-models / RL presence. Proceedings openly available.
- **[International Conference on Learning Representations (ICLR)](https://openreview.net/group?id=ICLR.cc)** — the open-review ML venue; the robot-learning / foundation-model / RL subset overlaps heavily with CoRL.

Beyond those six, two further venues are routinely in the staff-altitude engineer's rotation:

- **[International Conference on Machine Learning (ICML)](https://proceedings.mlr.press/)** — the third major ML venue; robot-learning presence growing.
- **[AAAI / IJCAI](https://aaai.org/)** — classical-AI venues with planning + reasoning work the LLM / VLM planner layer draws on.

And three communications channels — not conferences, but surfaces to monitor:

- **[arXiv cs.RO](https://arxiv.org/list/cs.RO/recent)**, **cs.LG**, and **cs.AI** — where many papers appear before the venue publication.
- **Lab blog posts** — DeepMind, Google Research, NVIDIA Research, Physical Intelligence, TRI, OpenAI, Meta FAIR, Berkeley BAIR, Stanford SAIL, CMU RI — technical blog posts often lead the formal publication.
- **Open-source releases** — code and model drops (Open X-Embodiment, OpenVLA, Octo, π₀ models, Isaac Lab, LeRobot) often precede or accompany the paper.

## A practical cadence

Mod-112 teaches the programmatic version of this with team-level reading groups, shortlist / deep-read / adoption-decision patterns, and cross-audience briefing templates. The chapter-level starting point:

- **Weekly** — a one-hour pass over arXiv `cs.RO` listings plus the current week's key lab blogs. Target: a short-list of 3–5 papers to deep-read.
- **Per-conference** (RSS, CoRL, ICRA, IROS annually; NeurIPS / ICLR / ICML annually) — when proceedings drop, produce a **conference digest**: the 5–10 papers that materially affect the team's build-vs-adopt decisions, with a one-paragraph summary and a build-vs-adopt column. The digest goes to the team; the originals go into the team's reading-group rotation.
- **Monthly** — a deep-read day. The engineer picks 1–2 shortlisted papers from the weekly scans and reads them to the point of reproducing the core claim or implementing the core idea against an in-house baseline.

This is not optional reading. At level 40, if the engineer is not driving these decisions, somebody else is driving them — and that somebody is operating at a lower altitude.

## What "staff-altitude" means for a paper

A senior ML engineer reads a paper for *techniques they can adopt in their current project*. A staff-altitude engineer reads a paper for *what it tells them about the trajectory of the field*:

- Is the method **composable** with the stack this role owns? Where does it fit — perception, policy, controller, planner, safety?
- Does the paper's **reported evidence** meet production-rigour (mod-105 / 107): held-out tasks, seed bars, perturbation-robustness, Wilson CIs, honest failure analysis — or is it a cherry-picked demo video?
- Does the paper **supersede** an approach the team has been investing in? If yes, when is the right time to stop investing and start adopting? (Mod-112 turns this into a build-vs-adopt call.)
- Does the paper **open a hiring question** — is this a specialisation the team is going to need, and do they already have the person for it?
- Does the paper **change the regulatory frame** — new safety-monitor technique, new data-provenance story, new on-device capability?

This is the altitude the role is held to. The engineer who reads a paper and answers only "cool, can I use this on my current task" is reading at level 30; the engineer who reads it and answers the five questions above is reading at level 40.

## The handoff to mod-112

Mod-112 picks up the paper-reading cadence as a **program**: team-scale reading groups, build-vs-adopt call on robot foundation models (RT-X / OpenVLA / Octo / π₀ / GR00T) and simulation platforms (Isaac / MuJoCo / Gazebo), cross-audience briefing templates (product / infra / safety / regulator / exec), mentorship + promotion rubric for L25-L30 robotics / ML engineers. This chapter only anchors the obligation.

## Summary

- Six venues — **RSS, CoRL, ICRA, IROS, NeurIPS, ICLR** — are the staff-altitude baseline; ICML, AAAI / IJCAI, arXiv, and lab blogs round out the scan.
- The cadence is **weekly scans, per-conference digests, monthly deep-reads**, operated as a team-level program at mod-112 depth.
- The altitude obligation is to read for **field trajectory and build-vs-adopt decisions**, not only for techniques to apply in the current sprint.
- Mod-112 operationalises the program; this chapter only pins the obligation down.

That closes mod-101. The reader is now oriented: they know what the role owns (chapter 01), what the stack looks like end-to-end with its hand-off contracts (chapter 02), the classical-robotics vocabulary the stack sits on (chapter 03), the vertical and regulatory shape the stack ships into (chapter 04), and the paper-reading cadence that keeps the whole thing current (chapter 05). Mod-102 opens with kinematics / dynamics / control at engineering depth; the rest of the track follows from there.
