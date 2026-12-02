# exercise-01: RT-1 / RT-2 / RT-X Foundational Read

**Estimated effort:** 2 hours

## Objective

Produce the chapter-02 **one-page foundational-read summary** of RT-1, RT-2, and the Open X-Embodiment / RT-X paper. The one-pager is the artefact the rest of the module stands on: every subsequent chapter assumes the engineer has read these three papers at engineer depth and can defend the reading at a design review.

The exercise is deliberately a reading drill. You are not fine-tuning anything; you are internalising the terminology (action tokenisation, chunking, cross-embodiment transfer, co-fine-tune vs post-train), the design decisions each paper makes, and the evidence strength of their famous claims. Doing this exercise badly is the single most predictable cause of subsequent chapters feeling abstract.

## Prerequisites

- Chapters 01 and 02 of this module (mandatory).
- A reading environment where you can take notes side-by-side with the papers (e.g. tablet + PDF, or split-screen).
- Optional but recommended: a reading partner or study group; discussion sharpens the summary.

## Problem statement

### Part A — Read the three papers

Read each at engineer depth, with specific attention to the sections chapter 02 pointed at:

1. **RT-1** — Brohan et al., [arXiv:2212.06817](https://arxiv.org/abs/2212.06817). Focus on §3 Model, §4 Data, §5.1 Generalization, §5.2 Long-horizon, §5.4 Cross-embodiment.
2. **RT-2** — Brohan et al., [arXiv:2307.15818](https://arxiv.org/abs/2307.15818). Focus on §3.1 Architecture, §4.1 Generalization, §4.2 Emergent capabilities, §4.3 SayCan composition, §5 Limitations.
3. **Open X-Embodiment + RT-X** — Collaboration, [arXiv:2310.08864](https://arxiv.org/abs/2310.08864). Focus on §3 Dataset, §4.1 Positive transfer, §4.2 Emergent skills, §5 Open resources.

Take notes in your own format. Expected total reading time: 3–5 hours including notes; the one-pager itself is the ~2 hours of focused synthesis.

### Part B — Produce the one-page summary

Author `rt-foundational-read-summary.md`. It contains **exactly** these sections:

1. **The three models in two sentences each.** Not architecture diagrams; the one claim and the one design decision of each. Example of the depth expected: *"RT-1: a 35M-parameter EfficientNet + FiLM-conditioned transformer decoder on 130k teleop demos across 744 tasks and 13 robots, with each 11-dim action discretised into 256 bins per dim. Design decision that matters most: FiLM-conditioning vision on the instruction, not just conditioning the decoder — this is what makes the policy instruction-aware rather than instruction-ignorant."*
2. **The three design knobs the module tracks** — action-space tokenisation, action chunking, backbone. State the RT-1 / RT-2 / RT-X value of each as a 3-cell table.
3. **The three RT-2 generalisation claims** (chain-of-thought reasoning, symbol grounding on new objects, emergent semantic generalisation) and the strength of evidence per claim — small-sample existence proof vs benchmark average vs settled. Cite the specific figure / table in RT-2 that supports each.
4. **The OXE corpus shape** — 22 embodiments, ~1M trajectories, ~60 datasets (as of v1). Name **your deployment-surface slice** — the specific OXE datasets you would pretrain on for your deployment. (If your deployment is hypothetical, pick one — mobile Stretch, single-arm Franka, bimanual, humanoid.)
5. **The three RT-2 limitations chapters 03–06 address** — pick three from RT-2 §5 and name the specific chapter and VLA family that addresses each.
6. **Three ablations** you specifically understood and could defend at a design review. Each ablation: the paper, the figure/table, what it demonstrates, and what you would say if a reviewer asked "what evidence do you have for that claim?"

The one-pager is **≤ 1 letter-sized page at 11pt** (or equivalent markdown length — ~800–1000 words). The compression is the point. If it is longer, cut.

### Part C — Rehearse the defence

In `rehearsal-notes.md`, write a 5-question Q&A you would use to rehearse the defence of the one-pager at a design review. For each question, write both the question and the answer. Example questions:

- "Why is RT-2 unreproducible?"
- "Is the chain-of-thought claim actually robust?"
- "Which parts of OXE are a stretch for your deployment surface?"
- "Why does the field discretise actions into 256 bins instead of 128 or 1024?"
- "What does RT-X's cross-embodiment transfer mean for a fine-tune on a new arm?"

The rehearsal notes are **not** acceptance-gated on being right; they are acceptance-gated on being specific and citing the paper.

## Requirements

- All three papers read at the chapter 02 depth; you can cite specific section numbers and figures.
- `rt-foundational-read-summary.md` includes all six sections above.
- `rehearsal-notes.md` includes five Q&A pairs.
- No GPT-generated summary that does not cite specific figures / tables. The exercise is a drill; a generated summary skips the drill.
- The one-pager is ≤ ~1000 words.

## Starter guidance

- **The order matters.** Read RT-1 first (the simplest architecture); RT-2 second (the VLM extension of RT-1); RT-X third (the cross-embodiment scaling of both). Reading RT-2 before RT-1 obscures the design-decision diff.
- **Read with a specific question in mind.** Example: "which design decision in RT-1 did RT-2 keep, which did it replace, and why?" Reading with a question is 2–3× faster and produces better notes than passive reading.
- **The RT-2 generalisation claims are famous and under-examined.** The chain-of-thought and symbol-grounding examples are *existence proofs* on 10–50 hand-picked prompts, not benchmark averages. Treat them accordingly.
- **The OXE dataset list is on the project page.** [robotics-transformer-x.github.io](https://robotics-transformer-x.github.io/). It is updated after v1 publication; use the current list, not the paper's snapshot.
- **A common mistake**: writing the one-pager before the notes are finished. The notes are ~5 hours of reading; the one-pager is 2 hours of compression. Do not start compression before you have the notes.
- **Another common mistake**: confusing RT-2 with OpenVLA. They share the architecture pattern; they differ on backbone (PaLI-X vs Llama-2+Prismatic), scale (55 B vs 7 B), and openness (closed vs open). Keep them distinct in the one-pager.

## Acceptance criteria

- [ ] All three papers have been read; you can cite at least two specific figures or tables per paper by number.
- [ ] `rt-foundational-read-summary.md` includes all six sections and is ≤ ~1000 words.
- [ ] The three-knobs table correctly states RT-1, RT-2, and RT-X values.
- [ ] The three RT-2 generalisation claims each have a cited figure / table and an evidence-strength assessment.
- [ ] The OXE-slice section names specific OXE datasets matched to your deployment surface.
- [ ] Each of the three RT-2 limitations is matched to a specific chapter 03–06 and VLA family.
- [ ] Three ablations are named specifically with figure / table references.
- [ ] `rehearsal-notes.md` has five Q&A pairs, each with specific paper references.

## Stretch goals

- **Read PaLM-E or PaLI-X at skim depth.** Chapter 05's π₀ derivation makes more sense once you have seen PaliGemma's lineage; a 1-hour skim of PaLM-E or PaLI-X puts RT-2's backbone choice in context.
- **Reproduce one RT-X cross-embodiment transfer claim.** Pick a dataset pair from §4.1 (e.g. Kuka → Google robot). Download the datasets, inspect the trajectory distributions, and sketch why transfer did or did not happen.
- **Read Inner Monologue (Huang et al. 2022)** — the pre-SayCan planner that feeds the LLM with execution feedback. Relates RT-2's claim structure to chapter 08's planner composition.
- **Compile a 2-page RT-2 vs OpenVLA diff** — architecture, backbone, pretrain mixture, fine-tune story, availability. Useful preparation for exercise-02.
- **Historical-lineage essay** — write one paragraph for each of the five open VLA families' "ancestor" from the RT-* lineage. Which specific RT-* decision does each inherit, and which does it break from?
