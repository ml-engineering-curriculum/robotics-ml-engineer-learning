# exercise-08: Training-Job Contract to `training-pipeline-engineer`

**Estimated effort:** 1 hour

## Objective

Author the **training-job contract** between the robotics-ML engineer (this role) and the `training-pipeline-engineer` peer (level 25) for RL runs. The deliverable is a one-page contract plus a worked example — the exact artefacts chapter 09 section 6a describes.

This exercise closes the module's staff-level deliverable loop: the RL algorithm-library standard (exercise-07) + the training-job contract (this exercise) = the full peer-level handshake.

## Prerequisites

- Chapters 01 and 09 of this module (mandatory).
- Chapter 03 for the RL-run shape; chapter 05 for the offline-RL dataset layout; chapter 06 for DreamerV3's checkpoint shape.
- Mod-105 ch 05 for the massively-parallel-RL job pattern.
- Optional: the training-pipeline-engineer peer track's module on distributed-training-platform contracts (for cross-reference).

## Problem statement

### Part A — Author the contract

Produce `rl-training-job-contract-v1.md` using chapter 09 section 6a as the scaffold. Each clause must be filled with **specific values**, not placeholders. The 9 clauses:

1. **Job shape.** Enumerate the three supported shapes: single-GPU, single-node multi-GPU, multi-node. For each, specify the platform's scheduling pattern (e.g. "Kubernetes with `nvidia.com/gpu: 1`"; "Slurm `--gres=gpu:8`"; "Ray cluster with `num_cpus_per_worker=8`").
2. **Container image.** Base image name + CUDA / cuDNN / driver matrix the peer maintains. The RL-library dependency matrix (MuJoCo, PhysX, Isaac Lab, SB3, CleanRL, d3rlpy, Tianshou, `dreamerv3`, RLlib) that this role maintains. Pinning convention.
3. **Dataset layout.** LeRobot schema path convention for offline / demo-aware runs (`<object-store>/<project>/<dataset_repo_id>/<revision>`). Mount point inside the container.
4. **Checkpoint format and store.** PyTorch `.pt` vs JAX `orbax`. Path convention (`<model-registry>/<project>/<run-id>/checkpoints/<step>`). Minimum checkpoint cadence (`every 100k env-steps`).
5. **Run metadata.** The provenance keys from chapter 09 section 7, logged to the peer's metadata store (specify: W&B + metadata DB; or MLflow + model registry).
6. **Monitoring + alerting.** The metrics the peer dashboards (GPU utilisation, env-step throughput, loss curves). The alerts that fire (GPU underutilised for 10 min; env-step throughput < threshold; loss NaN).
7. **Pre-emption + resume.** The checkpoint cadence + the state that must restore cleanly (replay buffer, DR schedule, random state, LR schedule state, env normaliser stats).
8. **Resource request.** The declaration format (GPUs, CPUs, RAM, shared-memory).
9. **Rollback.** The procedure when a platform change regresses a run — image / library pinning, cross-platform bisection, who signs off.

### Part B — Author a worked example

Produce `example-ppo-humanoid-job.md` — a worked example of the contract applied to a concrete job: SB3 PPO on HumanoidBench's `h1-walk`, multi-GPU single-node. Each of the 9 clauses gets a specific worked value.

Include:

- The concrete `kubernetes` / `slurm` / `ray` job spec snippet (your choice of platform).
- The container image tag.
- The dataset path (none for a pure-sim RL job — document that).
- The checkpoint path.
- The W&B provenance keys populated with realistic values.
- The expected wall-clock + GPU-hours.
- The alert thresholds.

### Part C — Rehearse the peer-review conversation

In `peer-review-rehearsal.md`, author a 4-exchange dialogue between you and the training-pipeline-engineer peer. The dialogue must cover:

- One request from them to you (e.g. "I need the dataset-layout clause to match our new LeRobot bucket migration").
- One request from you to them (e.g. "The DreamerV3 JAX implementation has a different checkpoint shape than SB3 — can your model registry accept both?").
- One disagreement that is resolved with a chapter citation (e.g. "I don't want to support `dreamerv3` in the base image — it adds JAX dependencies." → cite chapter 06's defence of DreamerV3).
- One "we'll defer this to v2" item.

### Part D — Cross-link to the reporting standard

In `cross-references.md`, list the explicit places where the training-job contract and the RL reporting standard (exercise-07) overlap. For each:

- The clause in the contract.
- The section in the standard.
- How a future update to one would propagate to the other.

Example: the **provenance keys list** appears in both (standard section 7 + contract clause 5). Any key added to the contract must also be added to the standard.

## Requirements

- `rl-training-job-contract-v1.md` follows chapter 09 section 6a, with specific values in every clause.
- `example-ppo-humanoid-job.md` applies the contract to a concrete worked example with realistic values.
- `peer-review-rehearsal.md` has 4 exchanges, each with substantive content (not fluff).
- `cross-references.md` lists at least 3 explicit overlap points with the reporting standard.
- All documents are internally consistent and cross-reference the chapter references.
- No invented tooling — every tool / platform cited is real (Kubernetes, Slurm, Ray, W&B, MLflow, HF Hub, S3, etc.).

## Starter guidance

- Pick **one** platform (K8s / Slurm / Ray) and specialise the contract for it. A contract that tries to cover all three without specialisation is a blog post, not a contract.
- The container image's **dependency boundary** is the single clearest division of ownership. The peer owns CUDA / drivers / framework versions; you own simulators / RL libraries. Make this boundary explicit.
- **Common pitfall:** writing the contract as if the peer does not exist. Every clause must specify "the peer does X; this role does Y." Dropped ownership → bugs.
- Another pitfall: the pre-emption + resume clause is frequently under-specified. RL runs have *state* beyond the policy weights (replay buffer, DR schedule, env normaliser); the resume must restore it all or the run is not resumable.
- The rollback clause is not optional. A cluster migration or image bump that silently regresses a run — if the peer does not know about it, it is yours to detect. Specify who runs the bisection.
- The worked example should be runnable in principle — not necessarily in your current environment, but plausibly by someone with the stated cluster access.

## Acceptance criteria

- [ ] `rl-training-job-contract-v1.md` filled with specific values in all 9 clauses.
- [ ] `example-ppo-humanoid-job.md` applies the contract to a concrete worked example.
- [ ] `peer-review-rehearsal.md` has 4 substantive exchanges.
- [ ] `cross-references.md` lists ≥ 3 explicit overlap points with the exercise-07 reporting standard.
- [ ] The contract names a single primary platform (K8s, Slurm, or Ray) and specialises to it.
- [ ] No invented tooling or references.

## Stretch goals

- **CI integration spec.** Author a CI job description that, on every training-config commit, validates the config against the contract (e.g. required provenance keys present; checkpoint cadence declared; resource request declared).
- **Terraform / Pulumi stub.** Write a Terraform or Pulumi module that provisions the K8s / Slurm / Ray resources for one standard RL job shape.
- **Multi-platform generalisation.** Produce the same contract specialised to a second platform; compare the two documents and extract the platform-agnostic core.
- **Fine-tuning-engineer peer overlap.** Mod-106 ch 09 handed off to the `fine-tuning-engineer` peer. Author a *supplementary* contract specifically for RL fine-tunes of IL / VLA heads — what additional clauses are needed?
- **Rollback bisection playbook.** Write the step-by-step procedure for a specific regression scenario (e.g. "the PPO reward curve drops after a cluster library bump"). Who does what, in what order.
- **Cost estimation hook.** Add a clause that requires every job spec to declare the expected GPU-hours and compares against the actual at job end; large overruns trigger the peer's review.
