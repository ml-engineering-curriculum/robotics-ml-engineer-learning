# exercise-04: ALOHA Unleashed Scaled-IL Walkthrough

**Estimated effort:** 4 hours

## Objective

Walk through the **ALOHA Unleashed scaled-IL recipe** from chapter 05 on a bimanual ALOHA-class dataset — in the realistic case where you do not have 26 000 demos, this exercise is a *down-scaled rehearsal* that exercises the recipe's engineering muscles: transformer-based Diffusion Policy on the ALOHA action space, chunk `T_p = 50` with receding-horizon `T_a = 25`, operator-stratified evaluation, and an initial-condition-variety eval set.

The exercise is simultaneously (a) a scaled-IL mini-reproduction and (b) a design-review simulation — you will fill in the demo-budget-vs-recipe matrix from chapter 05 with your own numbers.

## Prerequisites

- Chapters 01, 03, 04, 05 of this module.
- Completed exercise-02 (ACT baseline) and exercise-03 (Diffusion Policy baseline).
- A workstation with a CUDA GPU ≥ 24 GB VRAM (A5000 / A6000 / H100 ideal; 4090 works at smaller batch).
- `lerobot` with `aloha` and `diffusion` extras.
- (Optional) A small ALOHA-class demonstration corpus (your own, if you have the rig; or an open ALOHA dataset from the HF Hub).
- W&B project `robotics-ml-mod-106`.

## Problem statement

### Part A — Pick the task and dataset

1. Pick one bimanual ALOHA-class task with a published dataset on HF Hub (e.g. `lerobot/aloha_sim_transfer_cube_scripted`, `lerobot/aloha_sim_insertion_scripted`, or an open hardware-collected ALOHA dataset). Pin the dataset `revision`.
2. Produce two training subsets by sampling episodes:
   - **Subset A — small (50 episodes):** the base-ACT regime.
   - **Subset B — large (full dataset, or 1k+ if available):** the scaled-IL regime.
3. Write the dataset-slice provenance into the Datasheet for both subsets (chapter 07).

### Part B — Train three policies

4. On **Subset A**, train:
   - **ACT** with chapter-03 defaults (`chunk_size=100`, `kl_weight=10`).
5. On **Subset B**, train:
   - **ACT** with the same defaults.
   - **Transformer-based Diffusion Policy** with chapter-04/05 defaults (`T_p=50`, `T_a=25`, DDIM-10 at inference, EMA).

All three runs logged with full provenance.

### Part C — Operator-stratified evaluation

6. If the dataset contains operator tags, build two eval sets:
   - **In-operator**: 20 initial conditions drawn from initial-state ranges that every training operator contributed demos for.
   - **Out-of-operator**: 20 initial conditions drawn from initial-state ranges contributed by **only one** training operator (the policy must generalise across operator idiosyncrasy).
7. If the dataset lacks operator tags (sim-only, scripted), substitute **initial-condition-variety**: produce 20 in-distribution initial conditions and 20 out-of-distribution ones (object pose range widened by 50 %).
8. Report success rate per policy on both eval sets.

### Part D — The demo-budget-vs-recipe comparison

9. Build the table from chapter 05:

| Policy / data regime | Subset A (small) | Subset B (large) |
|---|---|---|
| ACT (CVAE head) | ? | ? |
| Diffusion Policy (transformer head) | n/a (optional) | ? |

   Expected pattern (chapter 05's claim): at Subset A (small) ACT is competitive with or better than the diffusion head; at Subset B (large) the diffusion head meets or exceeds ACT.

### Part E — The report

10. Produce `REPORT.md`:
    - Task picked; subset sizes; dataset revision pins.
    - Three training runs and their W&B URLs.
    - In-operator vs out-of-operator (or ID vs OOD) success tables.
    - Demo-budget-vs-recipe table.
    - A one-paragraph discussion of whether your numbers support chapter 05's demo-budget-vs-recipe matrix. If they do not, explain why (e.g. your "large" subset is still small by scaled-IL standards; the task is unusually unimodal).

## Requirements

- Three trained policies with full provenance.
- Operator-stratified or ID-vs-OOD eval across 20 episodes per condition.
- Demo-budget-vs-recipe table populated.
- `REPORT.md` with every element above.
- The Datasheet for each subset is updated to reflect which episodes it contains and the sampling procedure.

## Starter guidance

- The 26 000-episode ALOHA Unleashed regime is out of reach for a classroom exercise. The exercise's point is to *walk through the engineering workflow*, not to reproduce the published numbers.
- Transformer-based Diffusion Policy on a 50-step chunk is memory-heavy; drop batch size to 16 if needed; use gradient checkpointing if your GPU is tight.
- If the dataset has no operator tags, synthesise them: divide the dataset into N "pseudo-operator" slices by filename prefix or random partition. The stratification exercise is still useful even if the "operator" is synthetic.
- The receding-horizon `T_a = 25` means the policy executes half the chunk and re-plans; keep that in mind when wiring the eval loop.
- Overfitting signals on the small subset are a feature of this exercise, not a bug — document them. The diffusion head overfits where ACT does not; this is the chapter-05 claim rendered in your own run.

## Acceptance criteria

- [ ] ACT on Subset A trained with provenance.
- [ ] ACT on Subset B trained with provenance.
- [ ] Transformer-based Diffusion Policy on Subset B trained with provenance.
- [ ] Operator-stratified (or ID-vs-OOD) eval across 20 episodes per condition per policy.
- [ ] Demo-budget-vs-recipe table populated.
- [ ] `REPORT.md` with Datasheet updates attached.

## Stretch goals

- **Mobile ALOHA co-training simulation.** Create a synthetic "mobile" dataset by concatenating a small scripted base-velocity signal to the fixed-base ALOHA data. Train ACT with the chapter-05 base-action masking trick (zero the base-action loss on the fixed-base slice). Measure whether the arm policy improves.
- **Diffusion head on Subset A.** The chapter-05 claim is that a diffusion head underfits on small data. Train Diffusion Policy on Subset A; expect it to do worse than ACT. Report the gap.
- **Encoder swap at scale.** Retrain the Subset-B Diffusion Policy with DINOv2 ViT-B frozen patch tokens (chapter 08); measure the OOD eval gain.
- **Operator rotation simulation.** Partition the dataset into 10 pseudo-operators; train three policies on {top-1, top-3, all-10} operator slices; measure how success scales with operator-pool breadth — a preview of the chapter-05 rotation argument.
- **Pseudo-failure-mode-catalogue.** For each failure in your eval videos, hand-label the failure mode; cluster into 3–5 named buckets; file a "catalogue" document. Chapter 06 preview.
