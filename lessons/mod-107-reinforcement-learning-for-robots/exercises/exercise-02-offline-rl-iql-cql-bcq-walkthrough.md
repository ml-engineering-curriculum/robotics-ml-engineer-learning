# exercise-02: Offline RL IQL / CQL / BCQ Walkthrough

**Estimated effort:** 3 hours

## Objective

Ship **IQL**, **CQL**, and **BCQ** on a D4RL-shape offline corpus, then execute the **offline-to-online fine-tune** pattern on the strongest of the three, and produce the report that defends chapter 05's claim: *IQL is the 2024–2026 default because its no-OOD-query design stabilises against distribution shift, while CQL and BCQ remain useful on specific corpus shapes*.

## Prerequisites

- Chapters 01, 02, 03, and 05 of this module (mandatory).
- A Linux workstation with a CUDA-capable GPU (≥ 8 GB VRAM).
- Python 3.10+ and a working **d3rlpy** install (`pip install d3rlpy`).
- `gymnasium`, `rliable`, `statsmodels`, `wandb`.
- Access to a D4RL-schema dataset — either the D4RL `walker2d-medium-v2` / `hopper-medium-replay-v2` / `halfcheetah-expert-v2` splits (via `minari` for the Gymnasium-era shim) or an equivalent LeRobot-schema demonstration corpus you convert to `MDPDataset`.
- A W&B account; project `robotics-ml-mod-107`.

## Problem statement

### Part A — Pick the dataset and the corpus-shape triad

1. Pick **three dataset splits** that span the corpus-shape triad:
    - **Narrow / near-expert** (e.g. `halfcheetah-expert-v2`).
    - **Medium / mixed-quality** (e.g. `walker2d-medium-v2`).
    - **Medium-replay** (e.g. `hopper-medium-replay-v2`).
2. Verify the `MDPDataset` loads cleanly in d3rlpy; print the dataset's size and action / observation statistics.

### Part B — Train IQL, CQL, BCQ on each split

3. Train **IQL** with d3rlpy's defaults (`expectile=0.7`, `weight_temp=3.0`) for `n_steps=500_000` on each of the three splits.
4. Train **CQL** with d3rlpy's defaults (`conservative_weight=5.0`, `n_action_samples=10`) for `n_steps=500_000` on each of the three splits.
5. Train **BCQ** with d3rlpy's defaults (`beta=0.5`, `n_action_samples=100`) for `n_steps=500_000` on each of the three splits.
6. Run with **3 seeds** per `(algo, split)` combination (27 runs total). Provenance tag per chapter 09 section 7.

### Part C — Evaluate on the live environment

7. For each trained policy, evaluate on the Gymnasium env matching the dataset's task (`HalfCheetah-v4`, `Walker2d-v4`, `Hopper-v4`). Run **50 eval episodes** per policy. Report the mean + std return and the D4RL-normalised score (per the D4RL paper's reference).
8. Log eval returns per run, per seed, per split.

### Part D — Compute the reporting discipline

9. Use `rliable` to compute:
    - **IQM** with 95 % stratified bootstrap CI for each of IQL / CQL / BCQ across the three splits.
    - **Performance profile** across all `(split, seed)` pairs.
    - **Probability of improvement** of IQL vs CQL, CQL vs BCQ, IQL vs BCQ.
10. Produce the per-split ranking of the three algorithms.

### Part E — Execute the offline-to-online fine-tune

11. Pick the **medium-replay** split and the algorithm that scored best on it in Part D.
12. Load the best offline checkpoint. Warm-start a **SAC** (or AWAC) online fine-tune with:
    - **Reduced initial exploration** (`ent_coef` floor lowered 2–5× for the first 50k steps, then released).
    - **Replay buffer initialised** with the offline dataset (50 % mix with new online data at the start; decaying to 10 %).
    - **Conservative critic update** for the first 50k online steps (CQL penalty retained, or AWAC's advantage-weighted actor update).
13. Train the fine-tune for `200_000` online env-steps. Evaluate every 10k.
14. Compare the fine-tune eval success against:
    - The offline-only checkpoint from Part B.
    - A from-scratch online SAC baseline (same `200k` env-steps).

### Part F — Robotics-specific gotcha check

15. Verify your corpus is clean against chapter 05's robotics-specific gotchas:
    - **Action-space identity** between offline data and online env — document the match.
    - **Horizon consistency** — offline episode length, online `max_episode_steps`, `γ` — all documented and consistent.
    - **Reward scale** — offline vs online reward distribution; log both.

### Part G — Report

16. Produce `REPORT.md`:
    - The three dataset splits, their sizes, and justification for each.
    - IQM + CI table for IQL, CQL, BCQ per split.
    - Performance profile and PoI matrix.
    - One paragraph per algorithm: *when does this algorithm earn its slot, in your run's evidence*. Cite chapter 05's corpus-shape rationale.
    - Offline-to-online fine-tune curve (eval return vs online env-steps), overlaid with offline-only and from-scratch-online baselines.
    - The three-row fine-tune comparison table (offline-only / fine-tuned / from-scratch online).
    - A one-paragraph discussion: does your run support chapter 05's claim that IQL is the 2024–2026 default? If not, which corpus shape did CQL or BCQ win on, and why.
    - Robotics-gotcha checklist from Part F, filled in.

## Requirements

- 27 offline runs (3 algos × 3 splits × 3 seeds) logged to W&B.
- 1 offline-to-online fine-tune run + 1 from-scratch-online baseline.
- `REPORT.md` with `rliable` IQM + CI, performance profile, PoI matrix.
- The fine-tune curve shows the offline-only, fine-tuned, and from-scratch returns on the same axes.
- The robotics-gotcha checklist is filled in.

## Starter guidance

- **d3rlpy's `MDPDataset`** accepts raw numpy arrays; `minari` for Gymnasium / D4RL compatibility is helpful on recent Gymnasium versions.
- Use **d3rlpy's `evaluate_scorer`** for consistent eval protocol across algos.
- The D4RL-normalised score is `100 × (return - random_return) / (expert_return - random_return)`; the random / expert references are published in the D4RL paper's tables.
- For the fine-tune: AWAC (`d3rlpy.algos.AWACConfig`) is the cleanest bridge; SAC with a warm-started actor is a pure-chapter-03 alternative. Pick one and defend it.
- **Common pitfall:** d3rlpy's version churned in 2.0 (2023); confirm the API against the version you installed.
- Another pitfall: the environment's reward function may differ between `v2` and `v4` versions of the MuJoCo tasks; pin the version and document the mapping from the dataset's `env_id` to the runtime env.
- The `3 seeds` per run is a floor to keep total compute manageable; your report will be stronger with 5.

## Acceptance criteria

- [ ] 27 offline runs logged with provenance.
- [ ] Offline-to-online fine-tune run completed; from-scratch-online baseline run completed.
- [ ] `REPORT.md` contains `rliable` IQM + CI, performance profile, PoI matrix for the offline comparison.
- [ ] `REPORT.md` contains the three-row fine-tune comparison table and the overlay curve.
- [ ] Robotics-gotcha checklist (action-space identity, horizon consistency, reward scale) is filled in.
- [ ] The report takes a position on IQL-vs-CQL-vs-BCQ, with evidence from your runs.

## Stretch goals

- **IQL `τ` ablation.** Sweep `τ ∈ {0.5, 0.7, 0.8, 0.9}` on the medium-replay split; measure IQM at `500k` steps. Expected: `τ = 0.7` is the modal best.
- **CQL `α` auto-tuning diagnostic.** Monitor the CQL `α` schedule over training; plot `α` vs step. Identify the "`α` collapses to the floor" failure case if it hits.
- **BCQ `n_action_samples` sweep.** Sweep `{10, 50, 100, 200}`; measure IQM. Explain the shape.
- **Open X-Embodiment LeRobot corpus.** Replace one D4RL split with a LeRobot cross-embodiment split (e.g. `lerobot/aloha_sim_insertion_scripted`). Document the dataset conversion to `MDPDataset`.
- **Tianshou cross-check.** Train IQL via Tianshou's offline module on one split; compare to d3rlpy.
- **Decision Transformer baseline.** Add DT as a fourth row (d3rlpy ships it); report its IQM against IQL / CQL / BCQ. Note where DT's hyperparameters differ (context length, return-to-go conditioning).
- **Safety-shield rehearsal.** Design a trivial safety-shield (bounded joint-velocity envelope); run the fine-tuned policy under the shield in eval; count shield-triggered episodes. This is a warm-up for the mod-111 safety-case work.
