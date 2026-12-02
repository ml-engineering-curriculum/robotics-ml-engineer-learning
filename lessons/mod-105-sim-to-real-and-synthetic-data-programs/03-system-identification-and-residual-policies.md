# System Identification and Residual-Policy Correction

## Motivation

Domain randomisation (chapter 02) covers the dynamics parameters you *do not* know. **System identification (sysID)** covers the ones you *do*. Fitting the actuator transfer function on a real excitation trajectory, computing link mass and inertia from CAD and refining with swing-tests, calibrating contact friction by sliding a known object — these are cheap, they are high-leverage, and they let you narrow the DR range you need, which makes the task easier to learn and the policy sharper.

Even with perfect sysID the simulator does not match reality. There is always residual error: motor cogging the actuator model does not capture, flex in a long link, a backlash the harmonic drive is supposed to not have. **Residual policies** (Johannink et al., ICRA 2019) close that last gap: freeze the sim-trained base policy, train a small corrective head on real-robot data, and add the two at deployment. **RMA / Rapid Motor Adaptation** (Kumar et al., RSS 2021) is the alternative when the system changes online: distil a privileged policy into a history-conditioned deployable one that infers its own dynamics.

This chapter is the sysID + residual-policy recipe the organisation adopts as a template.

## Learning objectives

- Author an **actuator-model fitting** procedure: excitation trajectory design, residual loss, parameter identifiability, cross-validation on a held-out trajectory.
- Compute **link mass, inertia, and CoM** from CAD + swing-test refinement; validate round-trip accuracy to the controller.
- Calibrate **contact parameters** (Coulomb / viscous friction, restitution, soft-contact stiffness) from slide tests and drop tests.
- Author a **residual-policy** stack — frozen sim-trained base `π_base`, small residual head `π_δ`, action `a = π_base + α · π_δ` with a bounded `α`.
- Author an **RMA** stack — privileged policy, student policy, history-encoder adaptation module.
- Pin the **sysID / DR budget** per axis: the engineering decision of which axis gets sysID (narrower ξ) vs DR (wider ξ) per hardware generation.

## Reading pointers

- Rhys Johannink, Shikhar Bahl, Ashvin Nair, Jianlan Luo, Avinash Kumar, Matthias Loskyll, Juan Aparicio Ojea, Eugen Solowjow, Sergey Levine. *Residual Reinforcement Learning for Robot Control*. ICRA 2019. [arXiv:1812.03201](https://arxiv.org/abs/1812.03201). The canonical residual-policy paper.
- Tom Silver, Kelsey R. Allen, Josh Tenenbaum, Leslie Pack Kaelbling. *Residual Policy Learning*. 2018. [arXiv:1812.06298](https://arxiv.org/abs/1812.06298) — complementary residual formulation on top of a scripted base.
- Ashish Kumar, Zipeng Fu, Deepak Pathak, Jitendra Malik. *RMA: Rapid Motor Adaptation for Legged Robots*. RSS 2021. [arXiv:2107.04034](https://arxiv.org/abs/2107.04034).
- Zipeng Fu, Xuxin Cheng, Deepak Pathak. *Deep Whole-Body Control: Learning a Unified Policy for Manipulation and Locomotion*. CoRL 2022. [arXiv:2210.10044](https://arxiv.org/abs/2210.10044) — extends RMA to manipulation.
- Rennie McCrady, Scott Niekum. *A Survey of System Identification Methods for Dynamic Systems*. 2019. (Textbook-grade overview — Ljung's *System Identification: Theory for the User* (Prentice Hall 1999) is the classic reference.)
- Mrinal Kalakrishnan, Jonas Buchli, Peter Pastor, Michael Mistry, Stefan Schaal. *Fast, robust quadruped locomotion over challenging terrain*. ICRA 2010 — the swing-test / parameter-fitting lineage.
- Twan Koolen, Jesse van den Kieboom, Robin Deits, et al. *Design of a Momentum-Based Control Framework and Application to the Humanoid Robot Atlas*. IJHR 13(1), 2016 — the industry reference for identifying inertial parameters on a complex humanoid.

## System identification, step by step

### Step 1 — enumerate what you can measure vs what you must randomise

For every dynamics parameter the simulator exposes, place it in one of three buckets:

| Bucket | Treatment | Examples |
|---|---|---|
| Measurable from CAD + swing-test | sysID (narrow DR) | Link mass, link CoM, principal inertia |
| Measurable from excitation / slide / drop test | sysID (narrow DR) | Joint friction, actuator gain, delay, backlash, surface friction |
| Unmeasurable or drifting | DR only | Contact restitution on arbitrary objects, humans in scene, floor material under future deployments |

This triage is the budget that chapter 02's ranges flow from. Document it per project.

### Step 2 — actuator-model fitting

The standard torque-controlled joint model:

```
τ_cmd(t)  → [ delay T_d ] → [ saturation ± τ_max ] → [ 1st-order lag τ_a ] → τ_act(t)
τ_act(t) - K_v · q̇(t) - τ_coulomb · sign(q̇(t)) - τ_stiction · φ(q̇) = I_joint · q̈(t) + τ_load(t)
```

The identifiable parameters per joint: `T_d` (delay), `τ_max` (torque limit), `τ_a` (first-order lag), `K_v` (viscous friction), `τ_coulomb`, `τ_stiction`, and `I_joint` (effective inertia reflected to joint space).

**Procedure.**

1. Design an excitation trajectory that is **persistently exciting** in the frequency range the policy operates in. A pragmatic choice: a sum of 5–10 sinusoids per joint at frequencies spanning 0.2–8 Hz with randomised phases, applied one joint at a time with the others locked in home position, and then all joints together. Keep amplitudes well inside joint limits.
2. Command the trajectory with the production controller (chapter 03 of mod-102 — the `joint_trajectory_controller`), record `(q, q̇, τ_cmd)` at the full controller rate for 60 s per joint plus 60 s all-joints.
3. Fit the model by nonlinear least squares. A clean recipe with SciPy:

```python
import numpy as np
from scipy.optimize import least_squares
from scipy.signal import savgol_filter

def model(params, q_dot, q_ddot, tau_cmd, dt):
    T_d, tau_a, K_v, tau_coul, I_joint = params
    # discretise the delay (nearest-step)
    d_steps = int(round(T_d / dt))
    tau_cmd_d = np.concatenate([np.zeros(d_steps), tau_cmd[:-d_steps]])
    # first-order lag (Tustin)
    alpha = dt / (tau_a + dt)
    tau_act = np.zeros_like(tau_cmd_d)
    for i in range(1, len(tau_act)):
        tau_act[i] = (1 - alpha) * tau_act[i-1] + alpha * tau_cmd_d[i]
    tau_fric = K_v * q_dot + tau_coul * np.tanh(50 * q_dot)   # smooth coulomb
    return tau_act - tau_fric - I_joint * q_ddot

def residual(params, q, tau_cmd, dt):
    q_dot  = savgol_filter(q, 51, 3, deriv=1, delta=dt)
    q_ddot = savgol_filter(q, 51, 3, deriv=2, delta=dt)
    return model(params, q_dot, q_ddot, tau_cmd, dt) - tau_cmd * 0  # see below

# p0 = initial guess from datasheet / prior sysID
res = least_squares(residual, p0, args=(q_record, tau_cmd_record, dt), bounds=(lo, hi))
```

(The residual-formulation above is didactic; a production fit minimises the inverse-dynamics residual with the joint acceleration as a target and `tau_cmd` as the prediction, not the other way around. Use your dynamics library — Pinocchio or Drake — for the inertia term when the arm is not fully extended.)

4. Cross-validate on a **held-out** trajectory (different random phases, different amplitude). If the held-out residual RMS is more than 2× the training-set RMS, the model is overfit — reduce the parameter set or regularise.
5. Report the **95 % confidence interval** on each parameter. The CI is the input to the DR range in chapter 02.

### Step 3 — mass, CoM, and inertia from CAD + swing-test

CAD gives a nominal mass / CoM / inertia from the model's material densities. These are *good priors* but wrong by 5–15 % on real assemblies (cables, fasteners, payload substitution). Refine with a swing-test on each link whose dynamics the policy is sensitive to:

1. Lock all joints except the one above the link under test.
2. Release the arm from rest at a known angle and record `q(t)` for 3–5 seconds.
3. Fit a damped-pendulum model `I · q̈ = -m · g · L_c · sin(q) - c · q̇` to extract `m · L_c` and effective inertia `I`.
4. For the full inertia tensor, repeat around the other two axes (orientation of the link while swinging).
5. Combine with CAD CoM for the off-diagonal terms you cannot swing.

For humanoids, Koolen et al. (2016) describe the extended protocol — swing-tests plus floating-base free-motion traces plus a least-squares inertial-parameter fit under positivity constraints.

### Step 4 — contact-parameter calibration

Two cheap, high-information experiments:

- **Slide test.** Push an object of known mass across a surface at a constant known velocity; measure the required force. `μ_s = F_breakaway / (m · g)`, `μ_d = F_sliding / (m · g)`.
- **Drop test.** Drop the object from a known height onto the surface; observe the bounce height. `e = √(h_bounce / h_drop)` is the coefficient of restitution.

Record per **surface-pair** — gripper-pad / object, object / floor, foot / floor. In MuJoCo these become `<pair>` entries in the XML; in Isaac Sim they are `PhysicsMaterial` prims.

### Step 5 — the sysID artefact

The output is a **structured configuration file** committed to the digital-twin repo:

```yaml
sysid:
  version: 2
  generated_at: 2026-11-18T14:03:00Z
  robot: panda_arm_v3
  excitation_run: s3://sysid-runs/panda-v3/2026-11-18/
  joints:
    joint1:
      torque_limit:    87.0 N·m    (CI: [85.1, 88.9])
      delay:           0.012 s     (CI: [0.010, 0.014])
      first_order_tau: 0.008 s
      viscous_K:       0.23 N·m·s/rad
      coulomb_tau:     0.65 N·m
      effective_I:     0.057 kg·m²
    joint2: { ... }
    ...
  links:
    link4:
      mass:  3.21 kg   (CAD 3.18 kg, swing-test ratio 1.009)
      com:   [0.0023, -0.0141, 0.0817] m
      inertia_diag: [0.0162, 0.0149, 0.0074] kg·m²
  contacts:
    pair_gripper_pad__ycb_cube:
      mu_s: 0.72
      mu_d: 0.58
      restitution: 0.08
```

The simulator loader consumes this file and sets the parameters; the DR recipe (chapter 02) references the same file to set range *floors*. This is the fastest way to keep DR and sysID coherent across a growing team.

### Step 6 — recalibration cadence

- **Per-fleet-unit at commissioning.** Run the excitation trajectory on every robot before it joins the fleet. Different units do not share actuator-friction values; they drift by motor serial.
- **Monthly on high-use units.** Friction creeps as bearings wear; backlash opens as harmonic drives age.
- **After any maintenance.** Belt replacement, motor swap, payload change.
- **As a scheduled fleet job.** Chapter 11 opens the fleet-ops side; sysID runs through the same scheduling as any other calibration.

## Residual policies

### The architecture

Given a sim-trained base policy `π_base(a | o)` and a small residual head `π_δ(a_δ | o, a_base)`:

```
a = clip(π_base(o) + α · π_δ(o, π_base(o)), a_lo, a_hi)
```

- `π_base` is a **frozen** checkpoint from mod-107's RL training (or mod-106's IL recipe).
- `π_δ` is a small MLP (2–3 hidden layers, 128–256 units). Typically trained with PPO or BC on real-robot data, with a **bounded-output head** (`tanh` scaled by a small range, e.g. 10 % of action range).
- `α ∈ (0, 1]` is a schedule that starts near 0 and increases as `π_δ` proves safe on the real robot. Common schedule: 0 for the first 10 real-robot rollouts, then 0.1, 0.5, 1.0 as safety is confirmed.
- The clip is **essential** — if the residual drives an unsafe action, the clip bounds the blast radius.

### Training `π_δ` — three realistic recipes

1. **Residual RL (Johannink et al.).** Use PPO (or any on-policy RL) on real-robot rollouts. Reward is the task reward. `π_δ` is small, so sample efficiency is manageable; a few hundred rollouts suffice for a reach task.
2. **Residual BC.** Collect teleop corrections on top of the base policy's actions. Train `π_δ` to predict `a_teleop - a_base`. Faster to converge than residual RL; works when teleop is available. See UMI / ALOHA (mod-106) for the data-collection craft.
3. **Offline residual RL / IQL.** Collect a batch of real-robot rollouts, score them with the task reward, train `π_δ` offline (Kumar et al., *Conservative Q-Learning*, NeurIPS 2020). Use when real-robot time is precious.

### Safety constraints on the residual

- **Bounded output.** `π_δ` emits a scaled `tanh`; the maximum perturbation is `α · a_max_residual`. Choose `a_max_residual` so that even the worst residual cannot violate a joint limit.
- **Deployment monitor.** The deployment stack (mod-111) records `||π_δ(o, a_base)||` per step. Spikes beyond a threshold → kill the residual, fall back to `π_base`.
- **Residual revalidation per deployment.** A new `π_δ` enters production through the same transfer-eval contract as a full policy (chapter 07).

## RMA — Rapid Motor Adaptation

The residual pattern assumes you can collect real-robot data and train offline. RMA (Kumar et al., RSS 2021) handles the case where the system changes *online* — a quadruped carrying variable payload across changing terrain. The pattern:

### Stage 1 — Privileged policy

Train `π_priv(a | o, z)` in sim, where `z` is the **true dynamics parameters** (mass, friction, …) which only the simulator can provide. Standard parallel-env RL (chapter 05) with `z` sampled from a broad DR distribution.

### Stage 2 — Student with adaptation module

Train a student `π_student(a | o, ẑ)` that takes a *learned* embedding `ẑ` of the recent observation + action history. Two heads:

- **Adaptation module `φ(h_{t-k:t})`.** An MLP or 1D-CNN over the last 50–200 steps of `(o, a)`. Outputs `ẑ`.
- **Student policy `π_student(a | o, ẑ)`.** Same architecture as the privileged policy minus the `z` input.

Train `φ` by *supervision*: `L = || φ(h) - encoder(z) ||²`. The student is distilled from the privileged policy with behavior-cloning + optional online fine-tuning.

### Stage 3 — Deploy the student only

At deployment, the student sees only observations, infers `ẑ` from history, and acts. Because `φ` was trained to recover `z` from history, the student behaves as if it knew the true dynamics — without privileged access.

RMA is the dominant pattern in production legged locomotion. Reach for it when (a) the dynamics change faster than the residual pattern's offline training cycle, and (b) the system is recurrent enough that history is informative.

## The sysID / DR / residual-policy budget — one worked example

A 6-DoF robot arm pushing objects on a conveyor:

| Parameter | Treatment | Why |
|---|---|---|
| Link mass | sysID (±2 % DR) | CAD + swing-test gets you within 2 % |
| Link CoM | sysID (±5 mm DR) | CAD gets you to a few mm |
| Joint viscous friction | sysID (±10 % DR) | Measurable from excitation; unit-to-unit drift |
| Joint Coulomb friction | sysID + wide DR (0.5×–1.5× nominal) | Drifts with wear; hard to pin |
| Actuator delay | sysID (±2 ms DR) | Dominant transfer axis — measure |
| Actuator torque limit | sysID (fixed) | Rated spec is accurate; do not randomise |
| Gripper-pad friction | slide test (± 20 % DR) | Varies with pad age and contamination |
| Conveyor friction | wide DR | Not measurable; different conveyors |
| Object CoM | wide DR | Catalogue varies; unknown at deploy time |
| Camera extrinsics | sysID (±2 mm / ±0.5° DR) | Factory-calibrated per unit |
| Lighting | wide DR | Changes with time of day |
| Residual policy | on, bounded at 10 % | Catches motor cogging and flex |

Document the budget in a one-page table alongside the DR config. The eval contract (chapter 07) requires it.

## Common bugs the engineer debugs quarterly

- **"Excitation trajectory violates a joint limit mid-run."** The persistence-of-excitation criterion is independent of joint-limit respect. Design excitation with explicit bound checks.
- **"sysID fits unit-A, unit-B is worse."** Per-unit sysID; one fit does not generalise across serial numbers.
- **"Residual policy makes things worse than the base."** `α` schedule ramped too fast; residual training data too thin; residual head not bounded. Add the clip, retrain, re-ramp.
- **"RMA student under-adapts; feels like the privileged policy with noise."** `z` distribution during training is too narrow — the student has not seen enough dynamics variation to learn to infer it. Widen DR or extend training.
- **"sysID file drift between simulator and policy."** Two copies of the sysID file (one for sim, one for controller tuning) that disagree. Enforce a single-source-of-truth file + CI check in the digital-twin repo.
- **"Backlash fit is zero on half the joints."** Backlash is identifiable only under direction reversals. The excitation trajectory must include reversals; confirm from the velocity trace.

## Summary

- **sysID** fits the dynamics parameters you can measure — actuator transfer (delay, torque limit, lag, friction), link mass / inertia / CoM, contact friction / restitution. The output is a structured config file consumed by both the simulator and the DR recipe.
- The **excitation-trajectory → nonlinear-least-squares → cross-validate** procedure is the backbone of actuator-model fitting. Swing-tests refine CAD mass / inertia; slide and drop tests calibrate contacts.
- **Residual policies** (Johannink et al.) add a small, bounded corrective head on top of a frozen sim-trained base. Residuals train from real-robot rollouts (RL, BC, or offline IQL) and must be clipped for safety.
- **RMA** (Kumar et al.) is the alternative when the system drifts online — a privileged policy trained in sim with true `z`, distilled into a student that infers `ẑ` from history.
- The engineering decision per axis is **sysID (narrow DR) vs DR (wide)**. Document the budget; audit it each hardware generation.

Chapter 04 steps back to the question *which simulator is the right one for which task* — the simulator-choice matrix the organisation adopts.
