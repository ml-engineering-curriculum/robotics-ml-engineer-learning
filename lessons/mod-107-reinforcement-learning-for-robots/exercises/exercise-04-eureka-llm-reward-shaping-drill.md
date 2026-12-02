# exercise-04: Eureka LLM Reward-Shaping Drill

**Estimated effort:** 2 hours

## Objective

Execute the **Eureka** LLM-generated-reward loop on a continuous-control task, run the chapter-07 Eureka review discipline against the generated reward, and produce the report that defends the chapter-07 claim: *LLMs are reward proposers; the engineer is the reward reviewer*.

## Prerequisites

- Chapters 01, 03, and 07 of this module (mandatory).
- A Linux workstation with a CUDA-capable GPU (≥ 8 GB VRAM).
- Python 3.10+ and a working install of **Stable-Baselines3** and **`gymnasium`**.
- Access to a capable instruction-tuned LLM via API (any of: Anthropic Claude, OpenAI GPT-4+, open-weights 70B via your local inference) — the exercise uses the LLM to propose the reward function.
- `wandb`, `rliable`, `statsmodels`.
- A W&B account; project `robotics-ml-mod-107`.

## Problem statement

### Part A — Pick the task and author the hand-written baseline reward

1. Pick a continuous-control task where the env ships only a **sparse** success predicate — `Pendulum-v1` with a modified terminal condition, `Reacher-v4` with sparse reward, or a `dm_control reacher-hard` adaptation. Document the modification to make the reward sparse.
2. Author a **hand-written baseline reward** following chapter 07's shaping discipline:
    - Potential-based shaping terms, each labelled.
    - Unintended-channel audit.
    - Shaped-vs-sparse comparison scheduled.
3. Train SB3 PPO (or SAC — pick per chapter 03's rubric) with the hand-written reward for `500k` env-steps. 3 seeds. Log eval success predicate (not the shaped reward) as the headline metric.

### Part B — Author the Eureka prompt and generate the first reward

4. Author a Eureka-style prompt. Include:
    - **Task description** in natural language ("The task is to balance the pendulum upright. Success is...").
    - **Env API** — the observation / action space, the state variables available to the reward function.
    - **Few-shot example** — a trivial reward function in the same env.
    - **Structured output format** — the LLM returns Python code that defines `reward(state, action, next_state) -> float`.
5. Query the LLM for 3 candidate reward functions. Save the prompts and responses with their LLM version and seed for provenance (chapter 09 section 7's `llm_prompt_hash` and `llm_version`).
6. For each candidate, lint / eval the code in a sandbox: compile; run on 10 random `(state, action, next_state)` triples; confirm no exceptions and finite values.

### Part C — Train with each Eureka reward

7. For each of the 3 Eureka rewards, train the same RL algorithm (PPO or SAC) for `500k` env-steps. 3 seeds per reward. Log the **success-predicate success rate** as the headline, *not* the reward.
8. Log the reward decomposition per step so you can later audit for unintended-channel reads.

### Part D — Apply the chapter-07 Eureka review discipline

For each of the 3 Eureka rewards, produce a review document:

9. **Provenance** — LLM version, prompt hash, seed.
10. **Unintended-channel audit** — for each state key the reward reads, is it task-relevant? Justify or flag each.
11. **Transfer-eval check** — evaluate the best-of-3-seeds policy under a perturbation regime (change a dynamics parameter by ± 20 %, or inject observation noise). Does the policy transfer? Report delta vs the hand-written reward's transfer behaviour.
12. **Shaped-vs-sparse comparison** — compare the Eureka-reward policy's success-predicate rate to a baseline trained with the sparse reward only.
13. **Reward-hacking audit** — does the policy complete the task, or does it game the reward? Watch rendered rollouts; describe in the report.

### Part E — Compute the reporting discipline

14. Use `rliable` to compute **IQM + 95 % bootstrap CI** on success-predicate success rate for: hand-written baseline, Eureka reward 1, Eureka reward 2, Eureka reward 3.
15. Compute **Probability of improvement** of each Eureka reward over the hand-written baseline.
16. Compute **Wilson CI** on the success-rate for each reward across all eval episodes (≥ 100 total).

### Part F — Report

17. Produce `REPORT.md`:
    - The task and the sparse-reward modification.
    - The hand-written baseline reward, with chapter-07 shaping discipline applied.
    - The 3 Eureka prompts + generated reward functions + provenance (LLM version, seed, hash).
    - IQM + CI table: hand-written vs Eureka 1 / 2 / 3.
    - Wilson CI on success rate per reward.
    - For each of the 3 Eureka rewards: the completed chapter-07 Eureka review (steps 9–13 above).
    - A one-paragraph discussion: did any Eureka reward beat the hand-written baseline on the success predicate? Did any exhibit reward-hacking? What is the generalisable lesson about Eureka as a reward-proposer?

## Requirements

- 3 hand-written + 9 Eureka runs logged to W&B with provenance.
- `REPORT.md` contains the three Eureka prompts + generated code, the IQM + CI table, Wilson CI, and the per-Eureka review documents.
- The reward-hacking audit is conducted on *rendered rollouts* at eval time, not from training curves alone. Logged videos or trajectory summaries are evidence.
- The report takes a position — Eureka adopted, Eureka rejected, or Eureka adopted with specific caveats — with evidence from your runs.

## Starter guidance

- The **Eureka paper** is the right template for the prompt — read Ma et al. 2024's prompt structure.
- Keep the LLM-generated code in a sandbox; if your chosen LLM produces imports you did not approve, reject and re-prompt.
- Use **W&B's `wandb.config`** to log the LLM-generated reward code as a config artefact; the training run's code path should read it from the config.
- **Common pitfall:** The LLM will sometimes write a reward that reads a state key not present in the env's observation space. Confirm the env API in the prompt; reject generated rewards that reference unavailable state.
- Another pitfall: the LLM's outputs are temperature-dependent. Pin the temperature to a specific value (e.g. 0.7) and record it; the three candidates should be from three different seeds / sessions, not three calls with temperature 0.
- The success predicate is the *single most important* number in this exercise. Do not confuse yourself by reading the reward curve as the headline.
- Watch for **reward hacking** on classical tasks:
    - `Reacher` — the arm moves to the target, then wiggles in place to accumulate dense reward. Common pattern.
    - `Pendulum` — the pendulum balances but swings in the opposite plane to exploit a term.

## Acceptance criteria

- [ ] 3 hand-written reward runs + 9 Eureka reward runs logged with provenance including `llm_version` and `llm_prompt_hash`.
- [ ] `REPORT.md` contains the 3 Eureka prompts and generated code.
- [ ] `REPORT.md` contains the IQM + CI table across the 4 rewards and the Wilson CI on success rate.
- [ ] Each Eureka reward has a completed chapter-07 Eureka review (provenance, unintended-channel audit, transfer-eval, shaped-vs-sparse, reward-hacking audit).
- [ ] The report takes a defended position on whether each Eureka reward would be adopted.

## Stretch goals

- **Eureka iteration loop.** Implement the Eureka loop: feed the training-curve summary back into the LLM; ask for an improved reward; retrain. Report the per-iteration IQM. Does iteration help?
- **DrEureka extension.** Ask the LLM to co-generate the DR config alongside the reward (DrEureka pattern, Ma et al. RSS 2024). Evaluate under the chapter-07 transfer-eval check. Does the DR config survive scrutiny?
- **Language-to-rewards comparison.** Use the Yu et al. CoRL 2023 pattern — LLM generates a per-step scoring function rather than a reward. Compare to Eureka on your task.
- **Prompt-sensitivity ablation.** Vary the task description ("balance the pendulum upright" vs "keep the pole straight"); produce two sets of Eureka rewards; report the effect of wording.
- **LLM-version ablation.** If you have access to two LLM versions (Claude Sonnet / Opus; GPT-4 / GPT-4-turbo), generate from each. Report the difference.
- **Reward-code static analysis.** Write a lint that flags state-key reads that are not in a declared "task-relevant" set; automatically reject generated rewards that fail. Apply to your three Eureka candidates.
