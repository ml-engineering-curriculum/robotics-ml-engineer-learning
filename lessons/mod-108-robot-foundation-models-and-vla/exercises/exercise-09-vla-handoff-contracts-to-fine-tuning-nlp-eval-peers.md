# exercise-09: VLA Hand-Off Contracts to Fine-Tuning, NLP, and AI-Eval Peers

**Estimated effort:** 3 hours

## Objective

Author the **three peer hand-off contracts** chapter 10 specifies: to the `fine-tuning-engineer` peer (level 30) for deep post-training recipes, to the `nlp-engineer` peer (level 30) for the language-side of the VLA, and to the `ai-eval-engineer` peer (level 30) for app-layer agent-loop evaluation. This exercise closes the module's staff-level deliverable loop: the VLA standard (chapter 10) + the three peer contracts = the full peer-level handshake.

The fourth peer hand-off (`senior-agentic-ai-engineer` for deep agent orchestration) is covered by exercise-07's Part E; the fifth co-authoring (`computer-vision-engineer` for the encoder grid) is covered by exercise-06's Part D. Together they constitute the chapter-10 section 6 coverage.

## Prerequisites

- Chapter 10 of this module (mandatory); chapter 09 for the eval-side; chapter 03 for the fine-tune side; chapter 08 for the NLP / grounding side.
- Mod-106 ch 09's hand-off contract to the `fine-tuning-engineer` peer (the IL-side; your VLA-side contract is a sibling / extension).
- Prior exercises (02, 06, 07, 08) provide the robotics-side artefacts that feed the contracts.

## Problem statement

### Part A — The `fine-tuning-engineer` peer contract

Produce `fine-tuning-peer-contract-v1.md` using chapter 10 section 6b as the scaffold, with specific values filled in. The 4 clauses:

1. **Input** — LeRobot-formatted dataset (link to your exercise-02 dataset or an equivalent); OXE subset manifest; target family + starting-point config; robotics eval harness; action-decoding spec; reward / preference model (if applicable).
2. **Output** — fine-tuned checkpoint; recipe-choice rationale; hyperparameter sweep report; generic-eval report + robotics-eval report; quantisation recipe (if applicable).
3. **Shared** — run metadata with chapter-10 provenance keys; dataset revision pointer; eval reports.
4. **Escalation** — regression-on-robotics-eval procedure; recipe-change procedure.

Fill with specific dataset repos, specific HF Hub revision patterns, specific eval sets. Not placeholders.

### Part B — The `nlp-engineer` peer contract

Produce `nlp-peer-contract-v1.md` using chapter 10 section 6c as the scaffold, with specific values filled in:

1. **Input from this module** — the deployment's instruction distribution (≥ 500 utterances or a plausible sample); the task vocabulary; the grounding eval set (reference exercise-08's catalogue); the paraphrase-robustness eval set.
2. **Output from the peer** — the instruction-augmentation set; the tokeniser-version pin (if swap-in is considered); the multilingual-support plan (if in scope); PII-detection and redaction infra.
3. **Shared** — the paraphrase eval set (peer helps author; this module adopts).
4. **Escalation** — grounding-eval paraphrase-degradation procedure; language-side VLA regression procedure.

### Part C — The `ai-eval-engineer` peer contract

Produce `ai-eval-peer-contract-v1.md` using chapter 10 section 6d as the scaffold. This exercise cross-references exercise-08's `ai-eval-peer-contract.md` — if you authored that there, extend it here; otherwise, author it now:

1. **Input** — benchmark portfolio + versions; the chapter-09 reporting template; eval-contract tags; robotics eval harness.
2. **Output** — statistical-escalation reviews; leaderboard-submission infra; app-layer agent-loop eval harness (co-owned with the agentic-AI peer); LLM-as-judge infra for grounding / hallucination labelling at scale.
3. **Shared** — reporting template; CI methodology (Wilson + bootstrap); leaderboard submission.
4. **Escalation** — "is this result significantly better than baseline" → peer authoritative.

### Part D — Rehearse the three peer-review conversations

Author `peer-review-rehearsal.md` with **three 4-exchange dialogues**, one per peer.

For each dialogue, include:

- One **request from them to you** (e.g. the fine-tuning peer asking for the OXE subset manifest and the eval harness).
- One **request from you to them** (e.g. the NLP peer providing the instruction-augmentation set).
- One **disagreement** resolved with a chapter citation.
- One "**defer to v2**" item.

Example (fine-tuning peer):

- *Peer*: "The OXE subset you picked has 60 % overlap with a subset I already fine-tuned; can we reuse?"
- *You*: "Yes if your fine-tune's eval passes our deployment-mirror slice; chapter 09 section 'In-distribution eval' requires it. Share your eval report."
- *Peer*: "We want to switch to QLoRA to save compute."
- *You*: "Chapter 03's variant table permits QLoRA for compute-tight; verify against full-precision baseline before deployment per chapter 10 section 8's 'quantisation drift' threshold."

### Part E — Cross-reference to chapter 10 sections

In `cross-references.md`, list:

- Which chapter 10 sections each contract pins (hint: section 6b / 6c / 6d).
- Which chapter 10 provenance keys are shared across contracts (hint: `family`, `encoder_id`, `dataset_repo_id`, `prompt_hash`).
- Which thresholds in chapter 10 section 8 the contracts enforce (hint: generalisation gap, grounding rate, hallucination rate, constraint-violation).

### Part F — Co-signing checklist

Produce `co-sign-checklist.md`: the per-promotion checklist that confirms each of the three peers has signed off on the VLA promotion. Include:

- The peer's name / handle.
- The specific artefact the peer reviewed (checkpoint hash, eval report link, language-side eval link).
- The approval date and the standard version cited.

This checklist is what chapter 10 section 3 "Required artefacts per VLA promotion" instantiates in practice.

## Requirements

- Three contracts authored, each with concrete values in all four clauses.
- Three peer-review rehearsal dialogues, each 4 substantive exchanges.
- Cross-reference to chapter 10 sections documented.
- Co-signing checklist authored.
- No invented tooling — every tool / dataset / eval is real (or defensibly hypothetical for a deployment surface).

## Starter guidance

- **The fine-tuning peer contract has the biggest overlap with mod-106 ch 09.** Mod-106 ch 09 shipped the IL-side contract to the same peer; your VLA-side contract is a sibling. Reference it; do not re-author everything.
- **The NLP peer contract is the newest.** Mod-106 did not have an NLP hand-off because IL policies barely consume language. The VLA-side is where this peer enters the robotics stack. Scope the contract carefully; the peer is new to robotics.
- **The AI-eval peer contract overlaps with mod-107 ch 09's `model-evaluation-engineer` peer hand-off.** They are distinct peers (RL eval vs AI / agent-loop eval); call out the distinction.
- **Every "specific value" matters.** A contract that says "the dataset" instead of "`hf://your-org/mobile-stretch-v3@revision-2024-11`" is a blog post, not a contract.
- **Common pitfall**: writing the contract as if the peer does not exist. Every clause must specify "the peer does X; this role does Y." Dropped ownership → bugs.
- **The rehearsal dialogues are not fluff.** They are the test of whether the contract actually works. If the disagreements cannot be resolved with a chapter citation, the chapter needs clarification or the contract needs tightening.
- **Co-signing checklist** — the artefact that converts the theoretical hand-off into operational practice. Without it, contracts become shelfware.

## Acceptance criteria

- [ ] `fine-tuning-peer-contract-v1.md` filled with specific values in all 4 clauses.
- [ ] `nlp-peer-contract-v1.md` filled with specific values in all 4 clauses.
- [ ] `ai-eval-peer-contract-v1.md` filled with specific values in all 4 clauses.
- [ ] `peer-review-rehearsal.md` contains 3 dialogues × 4 substantive exchanges each.
- [ ] `cross-references.md` cites chapter 10 sections and provenance keys.
- [ ] `co-sign-checklist.md` names peer, artefact reviewed, approval date, standard version.
- [ ] No invented tooling.

## Stretch goals

- **Full chapter-10 standard draft.** Beyond the three contracts, author the full VLA standard template (chapter 10's section 1–10) with specific values for your deployment. This is the staff-level deliverable the module's culminating artefact.
- **Senior-agentic-ai-engineer peer contract.** Chapter 10 section 6a. Cross-reference exercise-07's hand-off boundary; make the contract specific to a deployment that has both VLA invocation + external tool calls.
- **CV-peer co-signing extension.** Chapter 10 section 6e. Cross-reference exercise-06; make the co-signing explicit.
- **Quarterly review agenda.** Chapter 10's evolution cadence names the quarterly review. Author the first review's agenda: what did the standard say three months ago; what deviations happened; what entered / left the standard.
- **Deviation tracker.** Author a shared doc or sheet that tracks every production-deployment deviation from the standard, with rationale. Over 3 deviations → standard update per chapter 10 section 9.
- **Co-authored encoder-grid update process.** Following chapter 07's new-encoder entry process, write the specific workflow doc: who proposes; who tests; who co-signs.
- **Cross-team adoption plan.** Pick two other teams in a hypothetical organisation; author a 1-pager each on how they would adopt the standard. Surface the gaps between the standard's assumptions and each team's reality.
