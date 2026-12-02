# Quadruped Locomotion — RMA, Walk These Ways, and the Isaac Gym legged-gym Recipe

## Motivation

Quadruped locomotion is the locomotion sub-field where a staff engineer can expect **published recipes to work**. Between 2018 and 2024 the field converged on a stable stack: train a policy in Isaac Gym (now Isaac Lab) at tens of thousands of parallel environments, use a teacher–student or command-conditioned structure, and transfer to hardware with mod-105's domain-randomisation program. ANYmal, Mini Cheetah, Unitree Go / Aliengo / A1, and Spot-class platforms all have working published recipes by 2026.

This chapter is the recipe book. It writes three families — **RMA**, **Walk These Ways**, and the **plain legged-gym baseline** — at the level a staff engineer needs to pick between them, defend the choice, and reproduce a working quadruped locomotion stack end-to-end. Chapter 03 picks up bipedal; chapter 04 picks up full humanoid; this chapter is the quadruped specialisation.

## Learning objectives

- Reproduce the **legged-gym** baseline on a reference quadruped and understand which pieces of the pipeline are platform-agnostic.
- Train an **RMA** (Rapid Motor Adaptation) policy — teacher phase with privileged env encoder, student phase distilling to proprioception-only.
- Train a **Walk These Ways** command-conditioned policy — gait-shape command + velocity command, from a single checkpoint.
- Defend **sim-to-real anchored to mod-105** — actuator identification, motor friction randomisation, latency randomisation, mass randomisation, contact-friction randomisation.
- Identify the sub-bugs each recipe is sensitive to and the mitigations the deployed stack carries.

## The baseline — Isaac Gym legged-gym

### What the baseline is

The **legged-gym** repository (Rudin et al. 2022; Nikita Rudin / ETH Robotic Systems Lab) is the canonical open-source massively-parallel quadruped training codebase. It wraps Isaac Gym (now Isaac Lab) and ships PPO training loops, terrain curricula, reward shaping templates, and configs for the ANYmal and Unitree A1 platforms. Almost every 2022–2026 quadruped locomotion paper builds on it.

The baseline recipe:

```
1. Load URDF of the quadruped (ANYmal / Unitree A1 / Unitree Go1 / Unitree Go2).
2. Spawn 4096–16384 parallel environments in Isaac Gym / Isaac Lab.
3. Observation space: joint positions + velocities, base lin / ang velocity,
   projected gravity, previous action, velocity command (vx, vy, yaw_rate).
4. Action space: 12 joint-position targets at a residual around the nominal
   stance; driven through a joint-impedance PD controller at ~200 Hz.
5. Reward: linear/angular velocity tracking + penalties on torque,
   action smoothness, contact force, air time, collision, orientation.
6. Terrain curriculum: start flat, add slopes, steps, gaps, discrete mix.
7. Train with PPO for ~1 billion env steps (~hours on a single RTX A6000 / A100).
8. Deploy: evaluate first in the Isaac Gym playground, then on hardware.
```

The baseline alone — no RMA, no Walk These Ways — produces a working walk on flat and mild terrain with the published configs. It is the starting point every recipe builds on.

### What the baseline does not solve

- **Unstructured terrain** — the baseline terrain curriculum is a *fixed* set of terrain generators; it does not adapt to a truly unknown surface class.
- **Multiple gaits from one policy** — the baseline tends to lock into one gait (typically trot).
- **Payload / mass changes at deploy time** — the baseline randomises mass in training but does not have an explicit adaptation mechanism.

These three gaps are what RMA and Walk These Ways fix.

### Reference hyperparameters (ANYmal / A1 class, from legged-gym configs)

```yaml
simulation:
  dt: 0.005                       # 200 Hz physics
  decimation: 4                   # control runs at 50 Hz
  num_envs: 4096
observation_noise:
  dof_pos: 0.01                   # rad
  dof_vel: 1.5                    # rad/s
  base_lin_vel: 0.1
  base_ang_vel: 0.2
  gravity: 0.05
rewards:
  tracking_lin_vel: 1.0
  tracking_ang_vel: 0.5
  lin_vel_z: -2.0
  ang_vel_xy: -0.05
  orientation: -0.0
  torques: -0.00001
  action_rate: -0.01
  dof_acc: -2.5e-7
  feet_air_time: 1.0
  collision: -1.0
ppo:
  num_steps_per_env: 24
  num_learning_epochs: 5
  num_mini_batches: 4
  learning_rate: 3e-4
  clip_param: 0.2
  entropy_coef: 0.01
  gamma: 0.99
  lam: 0.95
```

These are the published defaults; they are not sacred — the chapter's point is that they are the starting line, not the target.

## RMA — Rapid Motor Adaptation

### What RMA does

RMA (Kumar et al. 2021, "RMA: Rapid Motor Adaptation for Legged Robots") adds a **two-phase teacher–student** structure to the baseline:

- **Phase 1 (teacher).** Train a policy that has access to the **privileged env encoder** `z = e(X_t)` where `X_t` is the current ground-truth environment state (friction coefficient, mass, external forces, terrain contact height, ...). The teacher uses `(o_t, z_t)` as its observation. Trained with standard PPO.
- **Phase 2 (student).** Train a **proprioception-only encoder** `z̃ = φ(h_t)` where `h_t` is the recent proprioceptive history (last ~0.1–0.5 s of joint positions, velocities, and actions). The student policy uses `(o_t, z̃_t)` and must behave as close to the teacher as possible. Trained via behaviour cloning on the teacher's rollouts.
- **Deployment.** Only the student is deployed — no privileged state needed on hardware.

The core claim: proprioceptive history is *sufficient* to infer the latent context the teacher had access to, at least within the training distribution. On hardware, when the robot steps onto a new surface, the student's `φ` adapts within one or two gait cycles.

### Why RMA works (and when it does not)

RMA works when the environment properties that matter for locomotion (surface friction, surface compliance, external payload, slope) are **observable from proprioception on the timescale of a few gait cycles**. For moderate terrain, that is true. For truly adversarial terrain (slippery ice, rubble with long impact transients, high-compliance mud), the proprioception signal is dominated by effects the training distribution did not cover and the student's `φ` does not adapt.

The deployed fix for the "RMA on rubble" failure mode is **terrain curriculum extension + more aggressive DR on contact dynamics**, not a bigger network. The Extreme Parkour / ANYmal perceptive lineage adds an **exteroceptive encoder** (depth or elevation map) to the student to fix the fundamental observability problem for perceptive terrain classes.

### Reference RMA recipe (as shipped in the paper, on A1 / ANYmal)

```
Phase 1: 5B env steps of PPO on the teacher with privileged z (16 dim).
         Terrain curriculum: start flat, grow to the full distribution over 100M steps.
         Env randomisation: friction [0.4, 1.25], payload [0, 6 kg],
                            motor-strength [0.9, 1.1], latency [0, 20 ms].
Phase 2: Freeze the teacher. Train φ (MLP over 0.5 s of proprioceptive history)
         to predict z. Behaviour-clone the student policy against the teacher's
         action distribution. ~500M env steps.
Deploy:  Student policy only. 50 Hz control loop on hardware.
         The first 0.5 s on a new terrain the student is "adapting" (the
         proprioceptive history is being filled); plan the deployment envelope
         so no safety-critical manoeuvre is required in that window.
```

## Walk These Ways

### What Walk These Ways does

Walk These Ways (Margolis & Agrawal 2022, "Walk These Ways: Tuning Robot Control for Generalization with Multiplicity of Behavior") adds a **gait-shape command** on top of the velocity command. Instead of training a policy that walks "in whatever gait emerges", it trains one that accepts a 5-D command:

```
   command = [v_x, v_y, yaw_rate, gait_frequency, gait_phase_offsets]
```

Where `gait_phase_offsets` controls the phase relationship between the four legs — trot vs pace vs bound vs pronk vs stand-walking.

The policy is trained with a **gait-tracking reward** that rewards following the commanded contact schedule in addition to the standard velocity-tracking reward. At deployment, the operator (or a higher-level planner) commands the gait that matches the terrain / speed / payload.

### Why Walk These Ways works

Walk These Ways is a **single-checkpoint, multi-behaviour** policy. The user-side win is "I do not need to retrain for different gaits". The deeper claim is that the regularity the explicit gait command imposes **reduces the sim-to-real gap**: a trotting policy is easier to transfer than an emergent-gait one because the training distribution is narrower.

### When to prefer WTW over RMA

| If you want… | Prefer |
|---|---|
| A single policy that can trot at low speed, bound at high speed, and pronk over obstacles | **Walk These Ways** |
| A single policy that adapts to unknown payload / surface friction without an explicit command | **RMA** |
| Both (gait flexibility + adaptation) | Walk These Ways **structure** with an RMA-style privileged encoder added — the 2024 "Walk These Ways + adaptation" extensions |
| An unstructured-terrain perceptive deployment | **RMA + exteroceptive encoder** (extreme parkour lineage) |

### Reference Walk These Ways recipe

```
Command distribution (sampled per env, per episode):
  v_x ∈ [-1.0, 3.0] m/s
  v_y ∈ [-0.6, 0.6] m/s
  yaw_rate ∈ [-1.0, 1.0] rad/s
  gait_freq ∈ [1.5, 4.0] Hz
  gait_phase_offsets: one of [trot, pace, bound, pronk, stand]

Gait-tracking reward:
  r_contact = exp(-||indicator_commanded(t) - indicator_observed(t)||^2 / σ^2)

Training: 10B env steps PPO on Isaac Gym / Isaac Lab, ~24 hours on A100 class.
Deploy:   50 Hz control loop. Gait command picked by operator or higher planner.
```

## Sim-to-real — anchored to mod-105

The most valuable sentence in this chapter: **sim-to-real for quadrupeds is a mod-105 concern, not a per-recipe concern**. The recipe picks the architecture; mod-105's DR + transfer-eval contract is what ships it. This section is the recipe-specific specialisation of mod-105.

### Required domain randomisation for a shippable policy

Minimum DR axes every quadruped sim-to-real recipe must randomise over:

| Axis | Typical range | Note |
|---|---|---|
| Base mass | ±15% nominal | Captures payload, battery level |
| Base inertia | ±10% nominal | Captures variation from attachments |
| Motor strength | ±10% nominal | Captures actuator variance across the fleet |
| Motor friction | 0.0 – 0.05 Nm | Static-friction model |
| Joint damping | ±25% nominal | Captures gearbox losses |
| Ground friction | 0.3 – 1.25 | Captures surface variance |
| Ground restitution | 0.0 – 0.4 | Captures bounce on rigid surfaces |
| Ground compliance | 1e4 – 1e8 N/m | Captures surface class; see Isaac Lab contact params |
| Observation latency | 0 – 20 ms | Captures sensor + bus delay |
| Action latency | 0 – 20 ms | Captures the command pipeline delay |
| IMU noise | σ = 0.01 – 0.1 (gyro) | Captures the IMU's noise envelope |
| External force | up to 20 N at random body sites, 1/sec probability | Captures disturbances |

Chapter 02 does **not** re-write these — mod-105's domain-randomisation chapter is authoritative. If a reader's memory of mod-105 is rusty, re-read mod-105 before running the exercises.

### Required actuator identification

The number-one source of a sim-to-real gap for quadrupeds is a **mis-modelled actuator**. The policy commands joint positions through a PD controller; the sim's PD is linear-in-torque; the real motor has friction, saturation, thermal rolloff, and gearbox non-linearity the sim did not model.

The fix is mod-105's actuator-identification chapter: run a sine-wave / chirp input on each joint, fit the actuator model, and bake the identified model into the sim. The ANYmal community publishes this as "actuator net" (Hwangbo et al. 2019, Science Robotics); legged-gym supports it. Walk These Ways and RMA both depend on it when deployed on hardware whose actuators are not the published reference.

### Required transfer evaluation

Before a policy is declared "shippable", it must pass mod-105's transfer-evaluation contract specialised to locomotion:

1. **Reality-gap evaluation** — the policy's success rate on hardware vs its success rate in sim, per terrain class in the deployment envelope.
2. **Perturbation evaluation** — chapter 07 writes the protocol; applies here.
3. **Thermal evaluation** — does the policy drive the actuators past their thermal limits? Measured on 30-minute continuous operation.
4. **Latency sensitivity** — artificially add 10 ms, 20 ms, 40 ms of observation latency; does the policy degrade gracefully?

## Example — a reference implementation outline

The exercise in `exercises/exercise-01-rma-and-legged-gym-quadruped-recipe.md` walks the reader through a concrete end-to-end reproduction. The high-level skeleton:

```python
# 1. Baseline: reproduce legged-gym on Unitree Go2 (or your platform).
from legged_gym.envs import LeggedRobot
env = LeggedRobot(cfg=Go2FlatCfg(), num_envs=4096, headless=True)
policy = PPO(env.obs_dim, env.act_dim, cfg=PPOCfg())
policy.train(env, total_env_steps=1_000_000_000)

# 2. RMA phase 1: teacher with privileged z.
teacher_env = LeggedRobot(cfg=Go2TerrainCfg(), privileged_obs=True)
teacher_policy = PPO(obs_dim + z_dim, env.act_dim, cfg=PPOCfg())
teacher_policy.train(teacher_env, total_env_steps=5_000_000_000)

# 3. RMA phase 2: student encoder φ distilled from proprioceptive history.
student_phi = MLP(history_dim, z_dim)
student_policy = freeze_action_head(teacher_policy)
distil(student_phi, teacher_policy, env=teacher_env, total_env_steps=500_000_000)

# 4. Hardware deploy (student only, no privileged obs).
real_env = Go2HardwareWrapper(port="/dev/ttyUSB0")
run_policy(student_policy, student_phi, real_env, control_rate_hz=50)
```

The exercise fills in the pieces; the solution repo ships the full working code.

## Summary

- **The baseline is Isaac Gym / Isaac Lab legged-gym.** It is the shared training substrate every published quadruped recipe builds on.
- **RMA adds teacher–student adaptation** — teacher has privileged env state, student distils to proprioception history, hardware deploys the student only. Works on moderate terrain; struggles on rubble or very adversarial contact.
- **Walk These Ways adds command-conditioned gait control** — a single checkpoint supports trot, pace, bound, pronk, stand. Narrower training distribution, easier sim-to-real.
- **Sim-to-real is mod-105 work**, not a per-recipe concern — actuator identification plus the DR axes above are mandatory before hardware deployment.
- Pick **Walk These Ways** when you want gait flexibility from a single checkpoint; **RMA** when you need adaptation to unseen env parameters at deploy time; both in composition when you need both.

Chapter 03 picks up bipedal locomotion — the Cassie sim-to-real RL recipe and the Berkeley Humanoid extension — where the "narrow support polygon" constraint changes the recipe shape substantially.
