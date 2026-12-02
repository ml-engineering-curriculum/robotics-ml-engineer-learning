# Bipedal Locomotion — Cassie, Berkeley Humanoid, Blind and Perceptive Variants

## Motivation

Bipedal locomotion is where the locomotion literature's "pure RL just works" claim starts to get strained. A quadruped's support polygon spans four feet; a biped's spans two, sometimes one. Falling is not a tail event — it is the policy's default behaviour unless every timestep actively prevents it. The 2018–2024 bipedal RL literature converged, slowly, on a stack that actually transfers: Cassie's Oregon State / Agility Robotics sim-to-real lineage and the 2024 Berkeley Humanoid platform that extends the recipe to cheaper hardware. This chapter writes that recipe at the level a staff engineer needs to pick between variants, defend the choice, and reproduce the pipeline on a specific platform.

Bipedal recipes also differ from quadruped recipes in one more way: the hardware is **narrower** (fewer vendors, fewer open platforms) and the physics is **harder** (tall inertia, long legs, high foot-swing excursion) so a single-recipe-across-vendors story is rarely true. Chapter 04 then picks up the full-humanoid case where expressive upper bodies couple into balance.

## Learning objectives

- Reproduce the **Cassie sim-to-real RL** recipe at the structural level — reference-motion-based reward, periodic clock inputs, stepping-stone / terrain curriculum — and name the published papers whose weights match a shippable baseline.
- Reproduce the **Berkeley Humanoid** recipe — the 2024 platform's open-source training pipeline that extends Cassie-style RL to a cheaper biped.
- Defend the **blind vs perceptive** choice — when proprioception alone suffices, when exteroception (depth / elevation map) is required, and what each buys in the stability-margin reporting of chapter 07.
- Identify the **actuator / inertia / thermal differences** between a Cassie-class SEA biped and a QDD biped (Berkeley Humanoid, Unitree H1 legs-only) and how they shape the recipe.
- Name the **four sub-recipes** every bipedal sim-to-real pipeline must include to pass mod-105's transfer-eval contract: reference-motion anchoring, periodic clock input, terrain curriculum, impulse-rejection curriculum.

## The structural recipe — what every bipedal RL sim-to-real pipeline does

By 2024 the field converged on a set of design choices nearly every published bipedal sim-to-real pipeline carries. This section writes them before the specific papers.

### 1. A periodic clock input

A biped's locomotion is dominated by a near-periodic gait. Giving the policy an explicit periodic clock input (`sin(2π f t), cos(2π f t)` or a phase variable φ ∈ [0, 1)) **massively** regularises training. Without it, the policy spends most of the training budget discovering that time is cyclical.

The clock is also the entry point for **gait commands**: the Walk These Ways-style approach (chapter 02) has been extended to bipeds (Siekmann et al. 2021; Van Marum et al. and later Oregon State work), so the clock + a phase-offset-between-feet command specifies the gait.

### 2. A reference-motion-based reward

Early bipedal RL work used pure velocity-tracking + penalty rewards (quadruped style) and got policies that walked but did it ugly. The modern recipe includes a **reference motion** — either a mocap walk retargeted to the platform, or a hand-designed cyclic reference — and rewards the policy for matching the reference's joint trajectories. The DeepMimic (Peng et al. 2018) tradition is the primary source; Siekmann et al. 2020–2021 adapt it to Cassie.

The reference is a **regulariser**, not a target — the policy gets velocity-tracking reward (what we ultimately want) plus a reference-matching reward (which keeps the gait aesthetic and the actuator torques within envelope). Without the reference term, the emergent gait is often torque-maxing and thermally unshippable.

### 3. Terrain and impulse-rejection curriculum

The quadruped terrain curriculum (slopes, steps, gaps, rubble) extends to bipeds but the terrain levels start lower: a 15° slope is a serious biped challenge where it is a warm-up for a quadruped. Add an **external-push curriculum** on top — random impulses applied to the base several times per episode, with increasing magnitude as training progresses. The published push-recovery numbers on Cassie are anchored to this curriculum.

### 4. Hardware latency and actuator modelling

Bipedal hardware latency is substantial — the Cassie's EtherCAT loop introduces ~5–15 ms the sim does not model by default — and bipedal actuators (series-elastic on Cassie; QDD on Berkeley Humanoid and Unitree H1) have torque-tracking dynamics that must be modelled. The Cassie community ships an actuator model fit from hardware chirps; the Berkeley Humanoid paper documents its own.

## The Cassie sim-to-real RL recipe

### What Cassie is

Cassie is a bipedal platform from Agility Robotics (direct descendant of the ATRIAS lineage and the Michigan / Oregon State work on hydraulic bipeds). It has **series-elastic actuators** in the hip, knee, and ankle; 10 degrees of freedom per leg (7 actuated, 3 passive via four-bar mechanisms); no upper body; and no onboard perception (an IMU at the pelvis, joint encoders, ankle load cells). It is the reference open bipedal platform of 2019–2024 — expensive, but the primary vehicle for bipedal RL sim-to-real.

### The published Cassie RL sim-to-real recipe

The canonical Cassie RL sim-to-real stack is the Siekmann et al. series (Oregon State, 2020–2022):

- **"Sim-to-Real Learning of All Common Bipedal Gaits via Periodic Reward Composition"** (Siekmann et al. 2021). Introduces periodic clock-based rewards for bipedal gait design.
- **"Blind Bipedal Stair Traversal via Sim-to-Real Reinforcement Learning"** (Siekmann et al. 2021). Demonstrates blind stair climbing on Cassie from proprioception only.

The recipe — distilled:

```
Platform:         Cassie (SEA, 10-DoF-per-leg)
Simulator:        MuJoCo (the dominant Cassie sim), later Isaac Gym variants
Observation:      - joint pos / vel (10 per leg)
                  - pelvis orientation, angular vel (from IMU)
                  - pelvis linear vel (estimated)
                  - velocity command (v_x, v_y, yaw_rate)
                  - periodic clock [sin(2π φ), cos(2π φ)]
                  - gait command (phase offset between feet, swing/stance ratio)
Action:           Joint-position targets at a PD residual around nominal stance.
                  Driven at 40 Hz; PD controller runs at 2 kHz on hardware.
Reward:           - velocity tracking (linear / angular)
                  - periodic foot-contact tracking (Siekmann reward structure)
                  - reference-motion joint-angle matching (soft)
                  - torque / action-rate penalties
                  - height / orientation penalties
Curriculum:       - terrain: flat → stairs → random terrain
                  - push: increasing external impulses at random intervals
Training:         PPO, 4096–16384 parallel envs, ~1–3B steps.
Sim-to-real:      Actuator identification + the DR axes in chapter 02.
```

### What the Cassie recipe does not cover

- **Running** past ~2 m/s is out of the published recipe. The Cassie "run" results have been demonstrated (Oregon State ran a 5km Guinness record at ~4 min/km) but required a specialised training regime beyond the baseline.
- **Perceptive variants** — Cassie does not ship with perception; the blind stair-traversal result is the published upper bound. Perceptive Cassie variants exist in the research literature but require add-on sensors.
- **Carrying or doing anything with the base** other than walking — Cassie has no upper body; the moment anything above-torso is added the recipe shifts into chapter 04's humanoid whole-body territory.

## The Berkeley Humanoid recipe

### What Berkeley Humanoid is

Berkeley Humanoid (Liao et al., UC Berkeley, 2024) is an open-source, lower-cost biped designed to carry the Cassie-style RL recipe to a platform other research groups can actually buy and build. It has QDD-style actuators, open hardware, and a published training pipeline. The platform's design goal was not to beat Cassie — it was to make the recipe reproducible outside Agility / OSU.

### The published Berkeley Humanoid recipe (structural)

Berkeley Humanoid's published pipeline extends the Cassie recipe with:

- **Isaac Lab** as the training substrate (replacing the Cassie-era MuJoCo pipeline).
- **Teacher–student distillation** over the periodic-clock baseline — an RMA-style adaptation layer on top of the clock-based policy.
- **An open-source toolchain** — the platform ships the URDF, the Isaac Lab training configs, and the sim-to-real deployment scripts.

The structural recipe:

```
Platform:         Berkeley Humanoid (QDD, 12-DoF-per-leg + optional arms)
Simulator:        Isaac Lab (replacing the MuJoCo-era Cassie substrate)
Observation:      - joint pos / vel
                  - base orientation, angular vel, linear vel
                  - velocity command
                  - periodic clock
                  - (student) proprioceptive history over ~0.5 s
Action:           Joint-position targets at a PD residual.
Reward:           Cassie-style (velocity + reference + periodic contact tracking)
Curriculum:       Terrain + external perturbation, matched to platform's torque envelope.
Training:         Teacher (privileged) → student (proprioception-only) distillation.
Sim-to-real:      Actuator identification + DR; the paper documents the specific axes.
```

### When to pick Berkeley Humanoid over Cassie as the reference recipe

If you are shipping on **a cheaper, QDD-based biped you can actually buy or build** (Unitree H1-legs, Fourier GR-1-legs, a custom QDD biped), Berkeley Humanoid is the closer reference. If you are shipping on a **SEA-actuated platform** (Cassie, Digit's legs), the Cassie Siekmann recipe is closer. The two are structurally the same; the differences are in the actuator model and the specific DR axes.

## Blind vs perceptive

### What "blind" means for a biped

A **blind** biped perceives the world through proprioception + IMU only. It cannot see the terrain in front of it; it responds to terrain only as it steps on it. The Siekmann blind stair-traversal result showed a surprising amount of this is possible — a biped can climb stairs it never saw — but the envelope is limited to terrain classes the policy has learned to "feel" through foot contact.

A production blind biped is the right choice when:

- Perception is unreliable in the deployment environment (fog, dust, poor lighting).
- The deployment envelope is bounded (flat warehouse floor + occasional stairs with known dimensions).
- You cannot afford the additional mod-103 perception stack.

### What "perceptive" adds

A **perceptive** biped takes an exteroceptive input — depth image, elevation map, or 2D scan — and conditions the policy on it. The architecture mirrors the quadruped extreme-parkour lineage (Zhuang et al., Cheng et al., Agarwal et al. quadruped work — see chapter 02 resources) extended to bipeds.

Add perception when:

- The terrain envelope includes obstacles the policy has to step **over**, **around**, or **avoid stepping on** (gaps, pits).
- The deployment includes dynamic obstacles.
- The step-planning level needs to anticipate the next foothold more than one step ahead.

### The perceptive-biped pipeline

```
1. Train the blind baseline first (as above).
2. Add an exteroceptive encoder — typically an elevation map centred on the robot
   in a 2 m × 2 m grid, 0.05 m resolution, or a depth image from a front-mounted camera.
3. Train a teacher with privileged exteroceptive ground-truth (noise-free
   elevation map) + proprioception.
4. Train a student that uses a *noisy* exteroceptive input (realistic sensor
   model) distilled from the teacher.
5. Deploy the student. Expect degradation on scenes outside the training
   terrain distribution.
```

The "noise-free teacher → realistic student" split is the same teacher-student structure RMA uses; the chapter-02 lesson applies.

### The published perceptive-biped envelope, as of 2026

Perceptive bipeds are an active-research area. Published results exist (Agility's Digit, several Cassie-perceptive variants, Berkeley Humanoid perceptive extensions) but a canonical, single reference recipe analogous to Cassie's Siekmann baseline is less settled than the blind case. Cite the specific paper used; do not promise a published "blind + perceptive" recipe that unambiguously ships both.

## Common bugs and mitigations

- **"Our Cassie-style policy is unstable above 2 m/s."** Published recipes are typically certified below ~2 m/s. Past that the motor thermal envelope and the sim contact model both diverge. Treat 2 m/s as a published ceiling.
- **"Hardware tracking is off by 50 ms."** Hardware latency the sim did not model. Fix with latency randomisation (mod-105) during training, not with a filter on the deployment side.
- **"The policy emerges a gait but it's not the one we wanted."** No reference-motion reward and no gait command. Add both; chapter 02's Walk These Ways extension to bipeds (see Van Marum et al. and later work) is the pattern.
- **"Berkeley Humanoid training does not converge like the paper claims."** Check that your URDF's inertia matches the published one; small inertia errors change the thermal envelope. Match the published config before changing anything.
- **"Perceptive policy performs worse than blind on familiar terrain."** The perceptive encoder is overfitting to its own noise during student training. Reduce the noise in the student's exteroceptive input or regularise the encoder.
- **"Push-recovery number looks great in sim; hardware is 30% worse."** The sim's impulse duration and application-point distribution do not match the real pushes the eval protocol uses. Chapter 07 writes the impulse spectrum the eval must match.
- **"Policy works on the published platform but not on our actuator-replaced version."** The actuator model baked into the training sim is wrong. Run an actuator-ID chirp and rebuild the sim's motor model.
- **"Our bipedal recipe passes in-distribution eval but fails any lateral push."** Lateral perturbation was missing from the push curriculum. Add it explicitly; sampling pushes in only the saggital plane is a common mistake.

## Example — a reference implementation outline

The exercise in `exercises/exercise-03-cassie-bipedal-sim-to-real.md` is the hands-on companion. The high-level skeleton on a Cassie-class platform:

```python
# Observation
obs = concat(
    joint_pos, joint_vel,
    base_quat, base_ang_vel, base_lin_vel_est,
    velocity_cmd,                                    # [vx, vy, yaw]
    [sin(2*pi*phi), cos(2*pi*phi)],                  # periodic clock
    gait_cmd,                                        # [phase_offset, swing_ratio]
)

# Reward
r = (
    k_vel   * reward_velocity_tracking(cmd, measured)
    + k_ref * reward_reference_match(q_ref(phi), q)
    + k_per * reward_periodic_contact(cmd_schedule(phi), measured_contacts)
    - k_tau * sum(torque**2)
    - k_act * action_rate**2
    - k_ori * orientation_penalty(base_quat)
    - k_h   * height_penalty(base_z)
)

# Curriculum
env.set_terrain_level(min(1.0, step / 50_000_000))
env.push_impulse_mag = min(60.0, step / 10_000_000 * 60.0)      # N·s

# PPO
train_ppo(env, policy, total_env_steps=2e9, lr=3e-4)

# Teacher-student (for Berkeley Humanoid extension)
teacher = train_with_privileged_obs(...)
student_phi = train_proprioception_encoder(teacher, env)
```

## Summary

- Every bipedal RL sim-to-real pipeline carries **four pieces** — periodic clock input, reference-motion reward, terrain + push curriculum, hardware-latency / actuator modelling.
- **Cassie** is the canonical SEA-biped reference (Siekmann et al. series); treat < 2 m/s as the published envelope.
- **Berkeley Humanoid** is the 2024 open QDD-biped recipe that makes the pipeline reproducible outside Cassie-class hardware.
- **Blind variants** work for terrain envelopes where proprioception can carry the day (stairs of known dimensions; flat with occasional perturbation). **Perceptive variants** are needed when stepping has to anticipate more than one step ahead.
- Sim-to-real remains anchored to mod-105; actuator identification is the single most common fix for a non-transferring bipedal policy.

Chapter 04 picks up full humanoid whole-body control — H2O / OmniH2O motion retargeting from AMASS, Expressive Whole-Body Control, and HumanoidBench — where the upper body makes balance a coupled problem and the recipe shape changes again.
