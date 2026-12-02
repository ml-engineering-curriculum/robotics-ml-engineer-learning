# Robotics Synthetic-Data Programs and the CV-Peer Overlap

## Motivation

The CV engineer at level 40 ships a **portfolio-scope synthetic-data program**: pixel-level dataset generation (Isaac Replicator, Unreal / Unity pipelines, GAN-based domain adaptation), labelled task datasets (bounding boxes, masks, keypoints, 6-DoF poses), and the domain-adaptation stack (DANN, CyCADA, Sim-to-Real GAN) that closes the pixel-level gap. That peer owns the **visual** side of the sim-to-real program end-to-end for the whole organisation.

The robotics-ML engineer does **not** re-author that program. What this role *does* own is the **robotics-specific** extension — the synthetic data that only makes sense through the lens of embodied behaviour:

- **Behaviour-level task variety** — procedurally generating hundreds of *task variants* (not just texture variants) that stretch the policy's compositional generalisation.
- **Counterfactual-dynamics data** — generating episodes under *what-if* dynamics (what if the payload were 50 % heavier, the friction half, the actuator delayed) to teach the policy to be robust in ways DR + sysID alone cannot teach directly.
- **Long-horizon task chaining** — composing short-horizon primitive tasks into long-horizon sequences, generating the demonstrations and labels that long-horizon IL and VLA fine-tune need.

This chapter writes the robotics-side program and pins the overlap contract with the CV peer so that neither side re-does the other's work.

## Learning objectives

- Define the **three robotics-specific synthetic-data pipelines** — behaviour-level task variety, counterfactual-dynamics data, long-horizon task chaining — and their production shape.
- Compose these pipelines on top of **Isaac Replicator** (from mod-104) and the **benchmark catalogue** (chapter 06).
- Author the **overlap contract with the computer-vision peer** (level 40): who owns pixels, who owns behaviour, where the handoff is, what the shared data manifest looks like.
- Produce a **synthetic-data catalogue** — the versioned set of datasets the organisation ships, with provenance and consumption points identified.
- Pin the **boundary to mod-106** (where generated data feeds the IL recipe) and **mod-108** (where it feeds VLA fine-tune).

## Reading pointers

- Wenzhen Yuan, Siyuan Dong, Edward H. Adelson. *GelSight: High-Resolution Robot Tactile Sensors for Estimating Geometry and Force*. Sensors 17(12), 2017 — the tactile reference for why "pixels only" synthetic data undersells robotics.
- Ajay Mandlekar, Soroush Nasiriany, Bowen Wen, Iretiayo Akinola, Yashraj Narang, Linxi Fan, Yuke Zhu, Dieter Fox. *MimicGen: A Data Generation System for Scalable Robot Learning using Human Demonstrations*. CoRL 2023. [arXiv:2310.17596](https://arxiv.org/abs/2310.17596). The canonical "amplify a human demo to thousands of task variants" paper.
- Soroush Nasiriany, Abhiram Maddukuri, et al. *RoboCasa*. RSS 2024 (chapter 06). Procedural generation of task × scene product.
- Andy Zeng, Pete Florence, Jonathan Tompson, Stefan Welker, Jonathan Chien, Maria Attarian, Travis Armstrong, Ivan Krasin, Dan Duong, Vikas Sindhwani, Johnny Lee. *Transporter Networks: Rearranging the Visual World for Robotic Manipulation*. CoRL 2020. [arXiv:2010.14406](https://arxiv.org/abs/2010.14406) — example of a method whose data generation is intrinsically behaviour-level.
- Danfei Xu, Suraj Nair, Yuke Zhu, Julian Gao, Animesh Garg, Li Fei-Fei, Silvio Savarese. *Neural Task Programming: Learning to Generalize Across Hierarchical Tasks*. ICRA 2018. [arXiv:1710.01813](https://arxiv.org/abs/1710.01813) — long-horizon composition precursor.
- Robotic Agents team. *Open X-Embodiment Collaboration*. 2023. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864) — cross-embodiment real-robot dataset shape; the reference for what the synthetic program must look like at scale.
- Octo Model Team. *Octo: An Open-Source Generalist Robot Policy*. RSS 2024. (The IL target that chapter 08's data feeds, further developed in mod-106 / mod-108.)
- NVIDIA. [*Isaac Replicator*](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html) (reference from mod-104).

## Where the CV peer ends and this role starts

### What the CV peer owns

- **Photoreal rendering pipelines** on top of Isaac Replicator, Unreal / Unity, Blender.
- **Labelled dataset generation** for perception models — bounding boxes, masks, keypoints, 6-DoF poses, optical flow, depth.
- **Domain-adaptation methods** for the visual gap — Sim-to-Real GAN, CyCADA, DANN, texture-randomisation-plus-FG-augmentation.
- **Data-engineering craft** — shards, Parquet schemas, WebDataset, TFRecord, deduplication, dataset diffing, versioned Hugging Face dataset releases.

The CV peer's output is the **canonical visual training distribution** the organisation's perception models (object detectors, segmenters, VLMs, visual encoders) consume.

### What the robotics-ML engineer owns

- **Behaviour-level synthetic data.** Procedurally generated task variants — the *actions* the policy must plan over, not just the pixels it must see.
- **Counterfactual-dynamics data.** Episodes replayed under modified dynamics (sysID-swap, DR-sweep extremes) to measure counterfactual outcomes.
- **Long-horizon task chaining.** Composing short-horizon primitives into long sequences, with intermediate goal predicates for sub-task labelling.
- **The policy-training data flywheel.** Real-robot demonstration + sim-augmented replay + benchmark harness output, versioned, consumable by mod-106 / mod-107 / mod-108.

### The overlap contract

A one-page document, co-signed by both roles, pinning:

1. **Shared dataset manifest format.** Hugging Face Datasets or LeRobot `LeRobotDataset`-compatible schema (mod-106 chapter on LeRobot). Fields: `episode_id`, `step`, `obs.images.*`, `obs.state`, `action`, `reward`, `done`, `language_instruction`, `object_poses`, `task_id`, `dr_config_hash`, `source_pipeline`.
2. **Shared data lake path convention.** `s3://robotics-datasets/<domain>/<dataset>/<version>/`. The CV peer publishes under `*/cv/*`; this role publishes under `*/robotics/*`. Cross-references are first-class.
3. **Who-owns-what table.** One row per asset type (RGB, depth, object pose, segmentation, action, reward, …) with the owner and the consumer.
4. **Co-authored visual-DR config.** The CV peer specifies the textures-and-materials bank; this role specifies the behaviour-level perturbations. Chapter 02's DR config is the result.
5. **Escalation path.** When a bug sits on the boundary, both roles meet; the ML-platform peer (level 30) arbitrates on data-engineering disputes.

## Pipeline 1 — Behaviour-level task variety

The problem: a policy trained on "pick the red cube" does not solve "pick the red cup" even if the visual encoder has seen both — because the *skill* is cube-specific. The fix is procedural **task** variety, not just procedural *scene* variety.

### What varies

Per task template, randomise:

- **Object catalogue.** Swap the target object across a large library (YCB, Google Scanned Objects, ShapeNet subset, project-specific assets). Important: swap the *affordance*, not just the mesh — a cube and a cup afford different grasps.
- **Target configuration.** Pick-and-place target locations distributed over a workspace grid, with distractors.
- **Compositional goals.** "Pick cube AND place in bin AND close drawer" — three primitives chained with language instructions.
- **Robot embodiment.** Where the asset licence allows, swap between Franka / xArm / UR / Spot-arm. Cross-embodiment training is the Open X-Embodiment pattern.
- **Perceptual task context.** Task-relevant object attributes vary (colour, size, material) while task-irrelevant ones are DR-swept (chapter 02).

### MimicGen-style amplification

Ajay Mandlekar et al.'s **MimicGen** (CoRL 2023) is the production pattern for amplifying a small human demonstration set into a large task-variety dataset:

1. Collect 10–30 real human demonstrations per task template.
2. Segment each demonstration into *object-centric sub-trajectories* using detected object poses.
3. Procedurally generate new task instances (different initial poses, different objects) and *replay* the sub-trajectories, retargeted to the new object poses, in the simulator.
4. Accept the retargeted episode if it succeeds; otherwise regenerate.
5. Ship the accepted episodes as the training dataset.

A 20-demo human seed set routinely becomes 10k–50k generated episodes with MimicGen; the resulting dataset trains a behaviour-cloning policy with success parity to one trained on 10k human demos.

### Isaac Replicator with task-variety hooks

Isaac Replicator's primitives cover the scene / visual side. Layer task-variety hooks on top:

```python
import omni.replicator.core as rep
from isaacsim.core.utils.prims import create_prim

TARGET_OBJECTS = load_catalog("ycb_subset.yaml")  # 50 objects
PLACE_BINS = ["red_bin", "blue_bin", "green_bin"]

with rep.trigger.on_frame(num_frames=1):
    target_obj = rep.distribution.choice(TARGET_OBJECTS)
    target_pose = rep.distribution.uniform(workspace_min, workspace_max)
    place_bin = rep.distribution.choice(PLACE_BINS)
    # Attach a language instruction for IL / VLA consumption
    lang_instruction = f"pick the {target_obj.name} and place it in the {place_bin}"
    # Episode goal predicate
    goal = {"relation": "inside", "object": target_obj.name, "container": place_bin}
```

The output episode carries `(frames, poses, action, language_instruction, goal_predicate)` — the schema mod-106 and mod-108 consume.

## Pipeline 2 — Counterfactual-dynamics data

The problem: the eval contract in chapter 07 reports what happens under the current dynamics distribution. What about a deployment where the payload is 50 % heavier than in training, or the gripper pads wore down and friction dropped 40 %? You cannot run those episodes on the real robot without risking damage. You can run them in sim.

### The pattern

1. Take a recorded (sim or real) episode as the base trajectory `τ_base`.
2. Replay `τ_base`'s actions in the simulator under a modified dynamics config `ξ'` (e.g. payload +50 %, friction ×0.6, actuator delay +15 ms).
3. Record the resulting trajectory `τ_cf` and whether the task succeeded.
4. Repeat across the counterfactual grid.

The dataset `{(ξ', τ_cf, success_cf)}` is the counterfactual-dynamics dataset. It enables two downstream uses:

- **Training.** Feed counterfactual episodes into the policy training as augmented experience. The policy learns to be robust along axes that were rare in the original training distribution.
- **Evaluation.** Report counterfactual success rates in the eval report (chapter 07). Adds depth to the perturbation-robustness story.

### Caveat — causal / counterfactual validity

Replaying the *same actions* under different dynamics is a *passive* counterfactual — it tells you how the trajectory would have evolved if the policy did not adapt. In most robotic control settings, the policy *would* have adapted. So counterfactual data is more useful for **stress testing** (does the policy saturate, lose balance) than for **training** (the actions are the old policy's, not the new one's).

For training-ready counterfactuals, run the full policy in simulation under the modified dynamics — not a replay, a re-rollout. That is a parallel-RL rollout under alt-dynamics (chapter 05's harness with the DR distribution shifted) and is the dominant use.

## Pipeline 3 — Long-horizon task chaining

The problem: short-horizon tasks (pick, place, open) train well; long-horizon tasks (clean the kitchen, prepare the workcell for the next SKU) do not, because the credit-assignment horizon is long and demonstrations are sparse. The fix is to *compose* short-horizon demonstrations into long-horizon sequences.

### The pattern

1. Define a **primitive library** — the short-horizon tasks the organisation has demonstrations for (pick_cube, place_in_bin, open_drawer, close_drawer, press_button, …).
2. Define a **composition grammar** — the sequences that make sense ("to put X into Y you must open Y → place X in Y → close Y").
3. Sample a sequence from the grammar.
4. For each primitive, pick a demonstration from the primitive's library (real or MimicGen-generated). Play it in simulation.
5. Stitch the resulting trajectories into a single long-horizon episode with per-step sub-task labels.
6. Record the composed episode with language instruction, sub-task labels, and the final-goal predicate.

### Formats

The output episode carries:

- `(frames, poses, action, reward, done)` at the step level.
- `sub_task_id_per_step` — which primitive is active at each step.
- `sub_task_goal_achieved_per_step` — did the primitive succeed by the end of its segment.
- `final_goal_language_instruction` — the long-horizon ask.
- `task_graph` — the DAG of primitives.

This schema feeds the VLA fine-tune of mod-108 (which conditions on language and sub-task structure) and the long-horizon RL of mod-107 (which uses sub-task boundaries as hindsight-labelled option goals).

### BEHAVIOR-1K as a reference target

Chapter 06 named BEHAVIOR-1K as the long-horizon benchmark of record. Its BDDL predicate language is essentially the composition grammar above, written at research altitude. Your project-specific grammar should be *compatible* with BDDL where feasible, so cross-domain comparisons stay apples-to-apples.

## The synthetic-data catalogue

The deliverable the module leaves with the organisation — a one-page catalogue, versioned per quarter:

```yaml
synthetic_data_catalogue:
  quarter: "2027-Q1"
  cv_peer_owned:
    - name: "visual-dr-asset-pack-v6"
      path: "s3://robotics-datasets/cv/dr-assets/v6/"
      content: "10k textures + 50k material shaders + 2k lighting setups"
    - name: "object-detection-synth-v4"
      path: "s3://robotics-datasets/cv/detection/v4/"
      content: "500k RGB+bbox+mask from Replicator, cross-manipulator"
    - name: "sim-to-real-gan-models-v2"
      path: "s3://robotics-datasets/cv/gan/v2/"
      content: "CycleGAN weights per robot family"
  robotics_ml_owned:
    - name: "mimicgen-warehouse-v3"
      path: "s3://robotics-datasets/robotics/mimicgen/warehouse-v3/"
      content: "40k episodes, 120 task templates, 400 object catalogue"
      seed_demos: "panda-v3, 30 teleop demos"
    - name: "counterfactual-dynamics-v1"
      path: "s3://robotics-datasets/robotics/cf-dynamics/v1/"
      content: "15k episodes replayed across 8-dim dynamics grid"
    - name: "long-horizon-kitchen-v2"
      path: "s3://robotics-datasets/robotics/long-horizon/kitchen-v2/"
      content: "8k composed episodes, 20 primitives, BDDL-compatible"
  consumers:
    - "mod-106 behaviour-cloning / DP / ACT recipes"
    - "mod-107 off-policy RL fine-tuning"
    - "mod-108 VLA pre-training + fine-tune"
    - "project-101 sim-trained robot learning stack"
    - "project-103 end-to-end vertical robotics system"
```

Catalogue cadence: quarterly review, versioned-in-place updates between reviews, immutable artefact versions in the storage layer.

## Common bugs the engineer debugs quarterly

- **"MimicGen episodes succeed in sim but the retargeted action trace is physically implausible."** Object-centric sub-trajectory retargeting assumes rigid-body kinematic equivalence; the gripper may clip through the object at replay time. Add a feasibility filter (contact-force check, inverse-kinematics check) before accepting an episode.
- **"Counterfactual dataset trained a policy that performs worse."** The counterfactuals were *passive replays* and taught the policy to imitate actions the base policy would no longer choose. Switch to *active* re-rollouts under the modified dynamics.
- **"Long-horizon chained episodes have sub-task gaps."** Primitive segments were spliced without a stitching controller; the end-state of primitive `k` does not equal the start-state of primitive `k+1`. Either add a bridging controller or filter episodes where the stitch fails.
- **"CV peer regenerated the asset pack and broke behaviour-level DR."** Asset renaming without a migration path; the behaviour-level DR config references asset IDs. Fix: pin asset IDs by semantic tag, not path.
- **"Dataset schema drift between mod-106 training and chapter 08 generation."** LeRobot schema was updated upstream; the pipeline still writes the old schema. CI schema-validation on dataset artefacts.
- **"Dataset versioning is too fine-grained and the ML platform runs out of inodes."** Every episode as a separate file. Shard into Parquet / WebDataset; the ML platform owns the shard policy.

## Summary

- The **CV peer (level 40)** owns portfolio-scope pixel-level synthetic data and domain adaptation; the **robotics-ML engineer** owns behaviour-level extensions.
- The three robotics-specific pipelines are **behaviour-level task variety** (MimicGen, procedural task × object × goal), **counterfactual-dynamics data** (replay / re-rollout under alt-dynamics), and **long-horizon task chaining** (primitive composition with BDDL-compatible grammar).
- The **overlap contract** pins shared dataset schema, data-lake paths, ownership, and a co-authored DR config.
- The **synthetic-data catalogue** is the quarterly artefact — versioned, named, consumed by mod-106 / mod-107 / mod-108 and the projects.
- **MimicGen** is the production pattern for amplifying human demos to task-variety datasets; **BEHAVIOR-1K's BDDL** is the reference composition language; **Isaac Replicator** is the pixel-generation substrate.

This closes the module. Mod-106 picks up imitation learning on top of this data; mod-107 picks up RL on the parallel-env training harness of chapter 05; mod-108 picks up VLA fine-tune on top of the task-variety data; mod-111 picks up the deployment gate on top of the transfer-eval contract of chapter 07. The integration happens in **project-101** and the two subsequent projects.
