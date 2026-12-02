# exercise-01: Visual and Dynamics Domain Randomization

**Estimated effort:** 3 hours

## Objective

Author a **visual + dynamics + sensor domain-randomisation (DR) config** for one Isaac Lab task on your digital twin from mod-104 (or on a stock Isaac Lab task if you did not complete that exercise), train two variants of the same policy — **DR off** and **DR on + ADR** — and report the generalisation-gap curve on a held-out "second simulator" (Gazebo) that stands in for reality. The exercise is the on-ramp to the production DR recipe from chapter 02; the goal is to internalise *range-setting, ADR scheduling, and gen-gap reporting* on a task that can finish on a workstation.

## Prerequisites

- Chapters 01 and 02 of this module.
- Mod-104 exercises 03 (Gazebo + Isaac Sim dual-sim), 04 (URDF / USD round-trip), and 05 (Isaac Lab env wrapping) — the Isaac Lab task here reuses mod-104's env where possible.
- Isaac Sim 4.x + Isaac Lab 2.x + Gazebo Harmonic on a Linux workstation with a CUDA-capable GPU (≥ 12 GB VRAM).
- A Weights & Biases account; a project `robotics-ml-mod-105` created.

## Problem statement

Pick a task from `scripts/environments/list_envs.py` in Isaac Lab (or your task from mod-104 exercise 05). Reach-to-pose for a 6-DoF arm is the recommended minimum; cube-lift or cube-stack extend the exercise naturally.

### Part A — DR-off baseline

1. Create a package `mod105_ex01/` with two config variants: `DRNone` and `DRFull`.
2. In `DRNone`: `events = EventCfg()` with **no randomisation terms** — only the vanilla reset events the task needs.
3. Train the baseline with the shipped `rsl_rl` PPO entrypoint for 500–1000 epochs. Save the checkpoint under `logs/mod105_ex01/dr_none/<timestamp>/model.pt`.
4. Log to W&B under namespaces `train/*`, `rollout/*`, `env/*` from chapter 05.

### Part B — Author the full DR config

5. In `DRFull`, implement the three randomisation groups from chapter 02:
   - **Visual DR** (if your task uses a camera observation; otherwise skip to dynamics): randomise the material of at least five scene prims per reset using `isaaclab.sim.schemas.modify_material_properties` or an Isaac Replicator randomiser attached to the event system. Randomise lighting intensity `U(500, 4000)` and direction. Randomise camera focal length within ± 5 % of nominal.
   - **Dynamics DR**: randomise link mass `× U(0.8, 1.2)`, joint friction `× U(0.5, 1.5)`, joint stiffness / damping `× U(0.8, 1.2)`, actuator gain `× U(0.8, 1.2)`, actuator delay `+ U(0, 15) ms`, contact friction `U(0.3, 1.2)`.
   - **Sensor DR**: apply the `GaussianNoiseCfg` observation wrapper to every observation term (joint pos σ=0.005, joint vel σ=0.05, end-effector pose σ=0.002). Delay the `last_action` observation by `U(0, 3)` policy steps.
6. Pin the config as a hashed YAML file under `configs/dr_full_v1.yaml`. The hash goes into W&B as `dr_config_hash`.

### Part C — ADR schedule

7. Add a `CurriculumCfg` that implements **Automatic Domain Randomisation** on the three highest-leverage dynamics axes (actuator delay, joint friction, link mass):
   - Keep a 500-episode rolling success rate under boundary samples.
   - If rate > 0.7 → widen by `Δ` (fixed per axis).
   - If rate < 0.5 → narrow by `Δ`.
   - Log `(φ_lo, φ_hi)` per axis per step to `dr/*`.
8. Train `DRFull` with ADR for 1000+ epochs. Save checkpoint and the terminal ADR schedule as an artefact.

### Part D — Gen-gap eval against the "real" (Gazebo)

9. Export both checkpoints (`dr_none`, `dr_full`) to TorchScript.
10. Author a Gazebo eval harness (`eval_in_gazebo.py` — reuse mod-104 exercise 05's harness if present) that:
    - Loads the TorchScript policy.
    - Runs the policy on the same task template as Isaac Lab — same objects, same workspace, same episode length.
    - Reports success rate over 20 episodes.
    - Logs videos of all failures to W&B under `eval/*`.
11. Run the eval harness in two conditions:
    - `gazebo_nominal` — the Gazebo digital twin matches the Isaac Lab defaults.
    - `gazebo_perturbed` — the Gazebo world has mass × 1.3, friction × 0.5, and lighting intensity at the lower end of the DR range.
12. Produce a one-page `REPORT.md` that lists:
    - In-distribution sim success for both policies (regime 1).
    - Nominal-Gazebo success for both policies (regime 2 proxy).
    - Perturbed-Gazebo success for both policies (regime 3 proxy).
    - The `gen_gap = success_nominal − success_perturbed` for each policy.
    - A paragraph on which DR axis contributed most to closing the gap.

## Requirements

- `DRNone` and `DRFull` train to completion; W&B runs are logged with the eight provenance keys from chapter 05 (`code_sha`, `asset_sha`, `sim_version`, `dr_config_hash`, `sysid_file_hash`, `task_id`, `seed`, `container_digest`).
- `dr_full_v1.yaml` is committed; its SHA256 matches the W&B `dr_config_hash` tag.
- The ADR schedule's terminal `(φ_lo, φ_hi)` per axis is uploaded as a W&B Artefact.
- The TorchScript export loads in a plain PyTorch process with no Isaac Lab imports.
- The Gazebo harness runs end-to-end for both conditions and both policies; failure videos are logged.
- `REPORT.md` includes the four tables and the DR-attribution paragraph.

## Starter guidance

- Start from a shipped Isaac Lab reach / lift task; add the `EventCfg` incrementally and verify throughput does not collapse (chapter 02's common-bug list applies).
- Keep `num_envs = 1024` during debugging; crank up to 4096 once the DR terms are confirmed vectorised. A DR term that calls Python-side code per env will drop throughput by 10×+.
- **Actuator delay is the single most impactful dynamics axis for sim-to-sim transfer.** If you have to pick three dynamics axes to randomise, it should be in them.
- Visual DR via Isaac Replicator can be wired as an `EventCfg` term; confirm it only triggers on reset, not every step.
- The `gazebo_perturbed` condition deliberately sits at the edge of the DR range — a `DRFull` policy should succeed; a `DRNone` policy should not. If the `DRNone` baseline somehow succeeds on perturbed Gazebo, you have a bug (observations disagree or the task is too easy).
- Attribution in the REPORT: the easiest ablation is to turn off *one* DR term at a time in the Gazebo eval and see which axis's removal most hurts success. One ablation per axis is enough for the writeup.

## Acceptance criteria

- [ ] `DRNone` and `DRFull` W&B runs exist with all provenance tags.
- [ ] `dr_full_v1.yaml` SHA256 matches W&B `dr_config_hash`.
- [ ] `DRFull` training logs the three ADR axes; the terminal schedule is a W&B artefact.
- [ ] Both policies exported as TorchScript, verified loadable in a stock PyTorch process.
- [ ] Gazebo eval harness runs 20 episodes × 2 conditions × 2 policies; all failure videos saved.
- [ ] `REPORT.md` contains: regime-1 success, regime-2 proxy success, regime-3 proxy success, gen-gap per policy, DR-attribution paragraph.
- [ ] The DR-off vs DR-on gen-gap delta is non-trivial (≥ 15 pp advantage to DR-on on the perturbed Gazebo) — if it is not, iterate on the DR range before submitting.

## Stretch goals

- Add **closed-loop DR / SimOpt** (Chebotar et al.): after a Gazebo rollout, update the DR distribution to match the Gazebo trajectory; retrain; measure whether the gen-gap closes further.
- Add **COLOSSEUM-style per-axis sweep** on the Gazebo side: vary one axis at a time, plot success-rate vs axis value for both policies, identify each policy's operating boundary per axis.
- Author the DR config as a **JSON-schema-validated** file so CI can catch malformed configs before training starts.
- **Residual visual DR**: on top of the Isaac Replicator material swap, add Kornia-style on-GPU augmentation inside the training loop (colour jitter, blur, JPEG artefacts) and measure the marginal gen-gap improvement.
- Compare the ADR schedule's terminal range against a **hand-tuned fixed range**; defend which is tighter.
