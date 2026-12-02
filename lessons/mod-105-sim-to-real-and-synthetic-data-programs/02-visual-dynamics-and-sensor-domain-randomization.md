# Visual, Dynamics, and Sensor Domain Randomization at Production Scale

## Motivation

The policy you trained in a single simulator overfit to a single reality. **Domain randomisation (DR)** is the engineering answer: instead of trying to close the reality gap by making the simulator pixel-identical to the real world, you make the training distribution so varied that the real world looks like just another sample from it. Tobin et al. (IROS 2017) demonstrated this on object-pose detection from randomised textures; OpenAI's dexterous-hand paper (IJRR 2020) scaled it to policy learning on a 24-DoF robot hand and used it as the only transfer technique.

DR is cheap, mechanical, and *the first thing the engineer should try*. This chapter writes the recipe at three levels of the policy stack — visual, dynamics, sensor — and the schedule machinery (ADR, SimOpt) that ships it at production scale.

## Learning objectives

- Define **visual DR** (textures, lighting, backgrounds, materials, camera pose + intrinsics) and author a visual-DR config in Isaac Replicator and MuJoCo.
- Define **dynamics DR** (mass, inertia, friction, restitution, joint damping / limits, actuator delay / gains / torque bounds) and author a dynamics-DR config in Isaac Lab's `EventCfg` and MuJoCo MJX.
- Define **sensor DR** (additive noise, bias, dropout, latency, calibration offsets) and apply it at the observation-model layer, not inside the simulator.
- Choose **randomisation distributions and ranges** defensibly, using real-robot excitation data to set bounds and the generalisation-gap report (chapter 07) as the feedback loop.
- Ship **Automatic Domain Randomisation (ADR)** as the production schedule: widen as the policy succeeds, narrow when it fails, log the full schedule trajectory for every run.
- Ship **closed-loop DR / SimOpt** (Chebotar et al., ICRA 2019) when real-robot rollouts are available and you want the sim distribution to track the true one.

## Reading pointers

- Josh Tobin et al. *Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World*. IROS 2017. [arXiv:1703.06907](https://arxiv.org/abs/1703.06907).
- Xue Bin Peng, Marcin Andrychowicz, Wojciech Zaremba, Pieter Abbeel. *Sim-to-Real Transfer of Robotic Control with Dynamics Randomization*. ICRA 2018. [arXiv:1710.06537](https://arxiv.org/abs/1710.06537) — the dynamics-DR reference for a pushing policy.
- OpenAI et al. *Learning Dexterous In-Hand Manipulation*. IJRR 39(1), 2020. [arXiv:1808.00177](https://arxiv.org/abs/1808.00177) — introduces **ADR**.
- OpenAI et al. *Solving Rubik's Cube with a Robot Hand*. 2019. [arXiv:1910.07113](https://arxiv.org/abs/1910.07113) — the ADR schedule table is the canonical reference.
- Yevgen Chebotar, Ankur Handa, Viktor Makoviychuk, Miles Macklin, Jan Issac, Nathan Ratliff, Dieter Fox. *Closing the Sim-to-Real Loop: Adapting Simulation Randomization Using Real World Experience* (**SimOpt**). ICRA 2019. [arXiv:1810.05687](https://arxiv.org/abs/1810.05687).
- Fereshteh Sadeghi, Sergey Levine. *CAD2RL*. RSS 2017. [arXiv:1611.04201](https://arxiv.org/abs/1611.04201).
- Isaac Lab Events API: [Isaac Lab Events / Randomization](https://isaac-sim.github.io/IsaacLab/main/source/api/lab/isaaclab.managers.html#isaaclab.managers.EventManager).
- Isaac Replicator Domain Randomization: [Replicator randomizers](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html).

## The core idea, written as math

Let the policy `π_θ(a | o)` be trained in a simulator `M(ξ)` parameterised by `ξ ∈ Ξ` (textures, masses, friction, sensor noise, …). Without DR the policy minimises:

```
L_single(θ) = E_{s ~ M(ξ₀)} [ ℓ(π_θ, s) ]
```

for a single, fixed `ξ₀`. With DR, you sample `ξ` from a distribution `p(ξ)` at the start of every episode (or every environment, for a vectorised sim):

```
L_DR(θ) = E_{ξ ~ p(ξ)} E_{s ~ M(ξ)} [ ℓ(π_θ, s) ]
```

The policy that minimises `L_DR` must be robust to every `ξ` in the support of `p`. If the real-world `ξ_real` falls inside that support, the policy transfers. Three engineering questions follow:

1. **What axes of `ξ` do we randomise?** Visual, dynamics, sensor — the three sections below.
2. **What support `p(ξ)` do we choose?** The ranges must be wide enough to cover `ξ_real` but not so wide that `L_DR` drives the policy to a degenerate solution.
3. **Do we hold `p` fixed, or schedule it?** ADR / SimOpt (last section) is the production answer: hold during an easy stage, widen as success climbs.

## Visual domain randomisation

Randomise anything a pixel policy *should not* depend on.

### The axes

- **Textures** on every surface the camera sees — floors, walls, the robot's own links, and distractor objects. Draw from a large texture bank (e.g. the Describable Textures Dataset, or a procedural material generator).
- **Materials** — specularity, roughness, metalness, index-of-refraction. In Isaac Sim these are MDL material parameters; in MuJoCo they are `<material>` tags.
- **Lighting** — number of lights, type (directional / point / spot / area), colour temperature, intensity, position. Include at least one shadow-casting light.
- **Backgrounds and distractors** — randomised distractor objects placed in the camera frustum but outside the task region. For scene-level tasks, swap entire scene assets.
- **Camera intrinsics and extrinsics** — focal length, principal point, lens distortion, pose relative to the robot (within the mechanical tolerance budget).
- **Image-level augmentation** — Gaussian noise, blur, JPEG artefacts, colour jitter, random crops. These sit *in the training loop* rather than in the simulator, so they are cheap to add.

### A Replicator sketch (Isaac Sim)

```python
import omni.replicator.core as rep

camera = rep.get.camera()
cam_prim = rep.get.prims(path_pattern="/World/Robot/wrist_cam")

with rep.trigger.on_frame():
    # Lighting
    with rep.create.light(light_type="distant", intensity=rep.distribution.uniform(500, 4000)):
        rep.modify.pose(rotation=rep.distribution.uniform((-30, -30, 0), (30, 30, 360)))

    # Materials on anything tagged "randomizable"
    with rep.get.prims(semantics=[("class", "randomizable")]):
        rep.randomizer.materials(
            materials=rep.distribution.choice(my_material_library)
        )

    # Camera intrinsics perturbation (within calibration tolerance)
    rep.modify.camera(focal_length=rep.distribution.normal(mu=24.0, sigma=0.3))
    rep.modify.pose(cam_prim,
                    position=rep.distribution.normal((0,0,0), (0.002, 0.002, 0.002)),
                    rotation=rep.distribution.normal((0,0,0), (0.3, 0.3, 0.3)))
```

### A MuJoCo sketch

MuJoCo exposes DR through `mjSpec` or by rewriting XML before compile. A pragmatic pattern is to template the XML and compile per-environment:

```python
def make_model(rng):
    tree = etree.parse("scene.xml")
    for mat in tree.iter("material"):
        mat.set("rgba", f"{rng.uniform():.2f} {rng.uniform():.2f} {rng.uniform():.2f} 1")
    for light in tree.iter("light"):
        light.set("diffuse", f"{rng.uniform(0.4, 1.0):.2f} " * 3)
    return mujoco.MjModel.from_xml_string(etree.tostring(tree))
```

For MJX, the batched model has to share topology across envs, so visual-DR is normally applied as *renderer-time* material / light perturbation rather than per-env compile — see chapter 05 for the MJX engineering pattern.

### What to avoid

- **Randomising task-relevant signals.** If the policy must condition on object colour, do not randomise colour.
- **One texture bank repeated.** The policy will learn to recognise the texture-bank, not the geometry. Grow the bank or use procedural materials.
- **No shadow-casting light.** Shadows in the real world are harsh; a Lambertian-only scene produces policies that misread shadows as geometry on the real robot.

## Dynamics domain randomisation

Randomise what the simulator cannot be made to match.

### The axes

Peng et al. (2018) and Rudin et al. (2021) are the two references for the catalogue. A realistic recipe for a manipulator:

| Axis | Typical distribution | Notes |
|---|---|---|
| Link mass | `× U(0.8, 1.2)` of nominal | Multiplier is safer than absolute; keeps ratios reasonable |
| Link CoM offset | `+ U(-5 mm, +5 mm)` per axis | Within CAD tolerance |
| Link inertia | `× U(0.8, 1.2)` | Scale the diagonal together to keep PSD |
| Joint friction (Coulomb) | `U(0.1, 1.0) × nominal` | Wide; friction is the single hardest to measure |
| Joint damping | `U(0.5, 2.0) × nominal` | |
| Joint stiffness (if series-elastic) | `U(0.8, 1.2) × nominal` | |
| Joint limits | `+ U(-1°, +1°)` tolerance | |
| Actuator gain (P, D) | `U(0.8, 1.2) × nominal` | Models controller mistuning |
| Actuator delay | `U(0, 30) ms` | In discrete steps of the control period |
| Actuator torque limit | `× U(0.9, 1.0)` | Tighter so the real motor is not the bottleneck |
| Contact friction (surfaces) | `U(0.3, 1.2)` | Per-surface; floor vs object vs gripper pads |
| Contact restitution | `U(0, 0.3)` | |

For a quadruped add **ground slope / friction patches, foot pad stiffness, body-mass payload shifts, and perturbing forces** (the Rudin "velocity push" is the canonical example).

### Isaac Lab `EventCfg` — the production pattern

```python
from isaaclab.managers import EventTermCfg as EventTerm
from isaaclab.managers import SceneEntityCfg
from isaaclab.envs.mdp import events as mdp

@configclass
class EventCfg:
    # On episode reset
    robot_mass = EventTerm(
        func=mdp.randomize_rigid_body_mass,
        mode="reset",
        params={
            "asset_cfg": SceneEntityCfg("robot", body_names=["payload"]),
            "mass_distribution_params": (0.8, 1.2),
            "operation": "scale",
        },
    )
    friction = EventTerm(
        func=mdp.randomize_rigid_body_material,
        mode="reset",
        params={
            "asset_cfg": SceneEntityCfg("robot", body_names=".*"),
            "static_friction_range": (0.5, 1.5),
            "dynamic_friction_range": (0.5, 1.5),
            "restitution_range": (0.0, 0.3),
            "num_buckets": 64,
        },
    )
    actuator_gains = EventTerm(
        func=mdp.randomize_actuator_gains,
        mode="reset",
        params={
            "asset_cfg": SceneEntityCfg("robot", joint_names=".*"),
            "stiffness_distribution_params": (0.8, 1.2),
            "damping_distribution_params": (0.8, 1.2),
            "operation": "scale",
        },
    )
    # On every step (environment-dynamics perturbation)
    push = EventTerm(
        func=mdp.push_by_setting_velocity,
        mode="interval",
        interval_range_s=(10.0, 15.0),
        params={"velocity_range": {"x": (-0.5, 0.5), "y": (-0.5, 0.5)}},
    )
```

The `operation="scale"` pattern multiplies the nominal value. This is almost always what you want — it preserves ratios across joints and plays well with sysID (chapter 03), which refines the *nominal*.

### MuJoCo MJX dynamics DR

MJX requires the physics model to share topology across the batched envs, but you *can* vary per-env scalar fields through `mjx.Model` field broadcasting. A production pattern:

```python
import jax
import jax.numpy as jnp
from mujoco import mjx

base_model = mjx.put_model(mujoco.MjModel.from_xml_path("scene.xml"))

def sample_dr(key, n_envs):
    k1, k2, k3 = jax.random.split(key, 3)
    return {
        "body_mass_mul":  jax.random.uniform(k1, (n_envs, base_model.nbody), minval=0.8, maxval=1.2),
        "dof_frictionloss": jax.random.uniform(k2, (n_envs, base_model.nv), minval=0.0, maxval=0.3),
        "actuator_gain_mul": jax.random.uniform(k3, (n_envs, base_model.nu), minval=0.8, maxval=1.2),
    }

def apply_dr(model, dr):
    model = model.replace(body_mass=model.body_mass * dr["body_mass_mul"])
    model = model.replace(dof_frictionloss=model.dof_frictionloss + dr["dof_frictionloss"])
    model = model.replace(actuator_gainprm=model.actuator_gainprm.at[..., 0].multiply(dr["actuator_gain_mul"]))
    return model
```

Chapter 05 opens the full MJX scale-out; here the point is that dynamics DR is a `jax.vmap` away.

### Actuator delay and the "latency-DR" gotcha

The single most impactful axis for transfer on a torque-controlled robot is **actuator delay**. The ideal MuJoCo actuator has zero delay; a real BLDC through its driver typically has 5–20 ms. Add a per-env integer step delay and *randomise it* over the plausible range. If you do not, the policy learns a high-gain response the real actuator cannot track, oscillates, and can damage the hardware. Chapter 03's sysID step pins the nominal; chapter 02's DR covers the variance around it.

## Sensor domain randomisation

Randomise what the sensor outputs, not what the simulator models.

### The axes

| Sensor | Axis | Typical injection |
|---|---|---|
| Joint encoder | Additive noise `𝒩(0, σ)` | `σ ≈ encoder LSB` |
| Joint encoder | Latency `U(0, 5 ms)` | Model bus roundtrip |
| F/T sensor | Bias drift (per episode) | `𝒩(0, σ)` reset-time bias |
| IMU | Gyro bias random walk | Allan-variance parameters from the real IMU |
| IMU | Accelerometer scale factor | `U(0.98, 1.02)` |
| Camera | Rolling-shutter line delay | `U(5, 30) µs/line` |
| Camera | Motion blur radius | `U(0, 3 px)` |
| Camera | Exposure gain | `U(0.5, 2.0)` |
| LiDAR | Per-beam calibration offset | `𝒩(0, 2 mm)` |
| LiDAR | Range noise | `𝒩(0, 1 cm)` + `0.5 %` of range |
| LiDAR | Mirror / specular dropout | Per-beam Bernoulli drop |
| Depth cam | Per-pixel noise + holes | Kinect-style noise model |

### Apply sensor DR at the **observation model**, not inside the simulator

The simulator produces a clean `obs_sim`. Wrap it in a *noise model* that produces `obs_corrupted` the policy actually sees. This gives three wins:

1. **Cheap.** Injecting noise on a tensor is `+ 𝒩(0, σ)`; no renderer round-trip.
2. **Composable with sysID.** The sysID step (chapter 03) *fits* the noise parameters from real-robot data; the DR step *randomises around* those parameters.
3. **Portable.** The same noise model runs at train time and at the eval harness, so the gen-gap report in chapter 07 is apples-to-apples.

A thin observation-noise wrapper in Isaac Lab:

```python
from isaaclab.managers import ObservationTermCfg as ObsTerm, ObservationGroupCfg
from isaaclab.utils.noise import GaussianNoiseCfg

@configclass
class PolicyObsCfg(ObservationGroupCfg):
    joint_pos = ObsTerm(func=mdp.joint_pos_rel,  noise=GaussianNoiseCfg(mean=0.0, std=0.005))
    joint_vel = ObsTerm(func=mdp.joint_vel_rel,  noise=GaussianNoiseCfg(mean=0.0, std=0.05))
    ee_pose   = ObsTerm(func=mdp.body_pose_w,    noise=GaussianNoiseCfg(mean=0.0, std=0.002))
    # action latency: delay 'last_action' by U(0, 3) steps
```

## Choosing ranges

The hardest question in DR engineering is *how wide*.

### The three-stage range-setting procedure

1. **Floor from sysID.** Chapter 03 gives you a fitted nominal value `ξ̂` with a 95 % confidence interval `[ξ̂_lo, ξ̂_hi]`. The DR range must at minimum cover that interval.
2. **Add tolerance.** Expand by an engineering safety factor — 2× the CI width is a conservative default, 1× is aggressive. Document the factor in the DR config.
3. **Close the loop with ADR.** Start at the measured range; let ADR widen each axis as the policy succeeds. Record the terminal range as *the* DR config for that policy.

The anti-pattern: **copy somebody else's published range for a different robot.** Ranges are specific to the hardware; a PANDA's joint-friction range is not a xArm's.

### Smell tests

- Training reward curve plateaus far below the "single-env" baseline → DR too wide. Narrow the worst-offender axis (ablate one at a time).
- Policy succeeds in sim at eval, fails on hardware → DR too narrow or a missed axis. The gen-gap report in chapter 07 is how you localise which.
- Training throughput collapses when DR is turned on → a per-env Python resample on the critical path. Push the DR into pure tensor ops (see "MJX dynamics DR" above).

## Automatic Domain Randomisation (ADR)

Fixed DR ranges force two uncomfortable choices: start narrow and risk no-transfer, or start wide and risk no-learning. **ADR** (OpenAI, 2019) solves the dilemma by *scheduling* the range per axis as a function of training progress.

### The ADR recipe

For each DR axis with distribution `U(φ_lo, φ_hi)`:

1. Track a sliding-window success rate under boundary samples (at `φ_lo` and `φ_hi`).
2. If the success rate exceeds an upper threshold (e.g. 70 %) → **widen** the boundary (decrement `φ_lo` by Δ, or increment `φ_hi`).
3. If it drops below a lower threshold (e.g. 50 %) → **narrow** the boundary.
4. Log `(φ_lo, φ_hi)` per axis per step.

The terminal `(φ_lo, φ_hi)` is a measurement of how much the policy *can* tolerate on each axis — a useful artefact independent of transfer.

Isaac Lab's `CurriculumManager` is the usual host for ADR schedules. A minimal pattern:

```python
@configclass
class CurriculumCfg:
    widen_mass = CurrTerm(
        func=mdp.modify_env_param,
        params={
            "address": "events.robot_mass.params.mass_distribution_params",
            "modify_fn": widen_range_on_success,  # custom; uses rolling success rate
            "modify_params": {"window": 500, "widen_delta": 0.05, "threshold_high": 0.7, "threshold_low": 0.5},
        },
    )
```

### Logging ADR for provenance

Log the full `φ_lo(t), φ_hi(t)` trajectory per axis to W&B. The eval contract (chapter 07) requires the *final* range to be stored alongside the checkpoint so downstream teams can reproduce the training distribution. This is one of the things the "W&B tracking convention" (chapter 05) formalises.

## Closed-loop DR / SimOpt

When real-robot rollouts are available, you can push harder: use them to *shift* the sim DR distribution toward the true one. Chebotar et al. (ICRA 2019) formulate this as a bilevel optimisation:

1. Sample `ξ` from the current distribution `p_ψ(ξ)` and train the policy.
2. Roll out on the real robot; observe real trajectories `τ_real`.
3. Update `ψ` so that trajectories simulated under `p_ψ` match `τ_real` under a trajectory-distance metric.
4. Retrain (or fine-tune) the policy under the updated `p_ψ`.

SimOpt is the heavy weapon. Reach for it when (a) fixed DR + ADR cannot close the gap on a specific axis you can measure trajectories on, and (b) you have a real-robot time budget to generate the trajectories. Chapter 03's sysID is a cheaper, open-loop alternative; SimOpt is closed-loop sysID + DR combined.

## Common bugs the engineer debugs quarterly

- **"Training reward stays at random-policy level once DR is on."** DR support includes infeasible combinations (friction=0 + payload at max + torque limit at min). Sample within feasible constraints, or use **rejection-sample feasibility** inside the EventManager.
- **"Policy succeeds in sim, fails on real, DR looks reasonable."** The axis you forgot is usually actuator delay or observation latency. Instrument both.
- **"ADR widening never stops; policy stops improving."** Success threshold too low; ADR interprets "struggling but not failing" as "widen more." Raise the upper threshold.
- **"Textures are randomised but policy still overfits."** The *distractor* objects are from one asset pack; swap in an asset library with real scene variability (e.g. YCB + Google Scanned Objects + ShapeNet sample).
- **"Observation noise injected at train time disagrees with eval time."** The noise wrapper is inside the training env, not the shared observation-pipeline library. Promote the noise-model to a library both train and eval depend on.

## Summary

- **Visual DR** randomises what a pixel policy should *not* condition on — textures, lighting, backgrounds, materials, camera pose. Isaac Replicator and MuJoCo both support it; MJX requires renderer-time perturbation across a shared topology.
- **Dynamics DR** randomises mass, friction, actuator gains, latency, contact parameters. Isaac Lab's `EventCfg` and MJX's `mjx.Model`-field broadcasting are the production patterns. *Actuator delay is the highest-leverage single axis.*
- **Sensor DR** is applied at the observation-model layer — noise, bias, latency, dropout — so the same noise model runs at train and eval time. Chapter 03's sysID pins the nominal; DR randomises around it.
- Range-setting is **floor from sysID, pad with engineering tolerance, close the loop with ADR**. Do not copy ranges across robots.
- **ADR** schedules the range per axis from training signal; the terminal range is the artefact. **SimOpt** closes the loop with real-robot rollouts when ADR cannot cover a specific axis.
- Log the DR config *hash* alongside every checkpoint. The eval contract in chapter 07 requires reproducibility of the training distribution.

Chapter 03 picks up the second technique — **system identification + residual-policy correction** — which lets you narrow DR where you can measure, and correct what DR cannot cover.
