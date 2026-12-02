# Classical MPC Baselines and Learned-Policy Hybrids — OCS2, Crocoddyl, Whole-Body QP, Residual Policies, Dial-MPC

## Motivation

The staff robotics-ML engineer does not work alone. A production legged-robot team has a **controls organisation** — people whose training is in model-based control, who can prove Lyapunov stability on a reduced-order model, who keep a mature OCS2 or Crocoddyl deployment tuned to the hardware. The first time the robotics-ML engineer proposes replacing the whole-body QP with a learned policy, the controls team's reasonable response is: *what is your certificate of behaviour?* "The policy had an IQM of 92% on the eval" is not that certificate.

The hybrid composition exists for exactly this handshake. Instead of posing the question as *learned vs classical*, this chapter writes it as *how do you compose them*. Four composition patterns are shippable in 2026: **MPC-warm-starts-the-policy** (policy acts, MPC carries the certificate), **residual-policy-over-MPC** (classical whole-body QP acts, learned residual refines), **learned-warm-start-for-MPC** (the ML side only seeds the trajectory optimiser), and **sampling-MPC-plus-RL** (Dial-MPC's pattern for agile humanoid behaviour pure RL does not reach). This chapter writes each at the level an engineer can defend the hybrid architecture per platform at a design review.

## Learning objectives

- Reproduce a **classical whole-body QP controller** at the engineer-depth level — operational-space task stack, contact-wrench constraints, friction-cone linearisation.
- Reproduce a **trajectory-optimisation baseline** with **OCS2** or **Crocoddyl** — the two open MPC frameworks the controls audience is likely to already be using.
- Author a **residual-policy over classical whole-body QP** composition — learned Δ on top, model-based baseline retains the safety layer.
- Author a **learned warm-start for MPC** composition — the learned side seeds the optimiser, model-based MPC retains the sign-off.
- Reproduce **Dial-MPC** (Diffusion-Loss MPC / sampling-MPC + RL) — the 2024 agile-humanoid hybrid.
- Defend the **per-platform hybrid-architecture choice** against both an ML audience and a controls audience.

## The classical half — whole-body QP + MPC, at engineer depth

### Whole-body QP (what the controls team ships already)

A **whole-body quadratic program** is the controller every mature humanoid / bipedal / quadruped stack uses in production. At each control cycle (typically 1 kHz on the embedded controller, or 200–500 Hz on the host), it solves:

```
  minimise  Σ_i w_i * ||J_i q̈ + J̇_i q̇ - a_i_desired||^2
  over      q̈, τ, f
  subject to
      M(q) q̈ + h(q, q̇) = S^T τ + J_c^T f           # rigid-body dynamics
      J_c q̈ + J̇_c q̇ = 0                           # non-slipping contact constraint
      f ∈ friction cone (linearised as a pyramid)   # friction-cone constraint
      τ_min ≤ τ ≤ τ_max                             # actuator limits
```

Where `q, q̇` are the floating-base generalised coordinates, `τ` the joint torques, `f` the stacked contact wrenches, `J_i` the Jacobian of task `i` (e.g. CoM tracking, swing-foot tracking, orientation tracking), `a_i_desired` the task-space acceleration the task wants.

The **tasks** stacked in the QP are what encodes the controller's intent:

- Centre-of-mass tracking (locomotion goal).
- Swing-foot tracking (gait generator's foothold plan).
- Base-orientation tracking (keep the torso upright).
- Joint-centering (regularise toward the nominal pose).
- Energy / torque minimisation (as a soft regulariser on the solution).

A reader coming from an ML background with no controls background: this is a convex QP. It solves in ~1 ms on a modest CPU. It is not a neural network. It is the decades-of-controls work the learned recipe composes on top of. Mod-102 is the deeper treatment; this chapter uses its result.

### Trajectory-optimisation MPC — OCS2 and Crocoddyl

**Model Predictive Control** (MPC) rolls the whole-body QP out over a prediction horizon of 0.5–1.5 seconds. Instead of solving for *this instant's* acceleration, it solves for *the next horizon of accelerations* that minimises a cost over the horizon subject to the same dynamics, contact, and friction constraints. Each cycle re-plans.

Two open-source MPC frameworks the controls audience is likely to already be using:

- **OCS2** (ETH Robotic Systems Lab, open source). SLQ (Sequential Linear Quadratic) and iLQR-style solvers over the robot dynamics + contact schedule. The reference implementation for legged MPC in the ANYmal / ANYmal-C / Unitree ecosystem. [github.com/leggedrobotics/ocs2](https://github.com/leggedrobotics/ocs2).
- **Crocoddyl** (LAAS-CNRS / Stack-of-Tasks, open source). FDDP / Box-FDDP optimal-control solvers with analytic derivatives over Pinocchio rigid-body dynamics. Strong on biped MPC, used across the European biped community. [github.com/loco-3d/crocoddyl](https://github.com/loco-3d/crocoddyl).

Both solve roughly the same problem class (optimal control over the robot dynamics subject to contact constraints) with different numerical approaches. The engineer's job is not to pick one of them for the controls team — they already have one — but to **compose the learned policy with whatever MPC they are shipping**.

## Composition pattern 1 — MPC warm-starts the policy

### What it does

The classical MPC runs as the primary controller. At each cycle, the **learned policy observes what the MPC commanded**, and the learned policy is tuned to agree with the MPC within the nominal envelope. When the hardware leaves the nominal envelope (a push, a new terrain type), the learned policy takes over.

The architectural win: the certificate of behaviour is **the MPC's**, not the policy's, in the nominal envelope. The policy only adds authority where the MPC's model is imperfect.

### When to use it

- The deployment has **tight controls-audit requirements** where a model-based certificate is required.
- The MPC's nominal-envelope performance is already excellent and only the recovery / out-of-distribution behaviour is weak.
- The policy is used as a *fallback*, not a primary.

### Shippable implementation sketch

```python
mpc = OCS2WholeBodyMPC(robot_model, cost_fn, horizon=1.0)
policy = load("checkpoints/ewbc_our_humanoid.pt")

for t in loop_at(500_hz):          # MPC rate
    obs = robot.get_obs()
    mpc_action = mpc.solve(obs)
    if within_nominal_envelope(obs):
        action = mpc_action
    else:
        action = policy(obs, mpc_action)   # policy conditioned on MPC's guess
    robot.command(action)
```

## Composition pattern 2 — Residual policy over MPC

### What it does

The classical whole-body QP (or MPC) runs. The learned policy outputs a **residual** — a small Δ on top of the classical controller's command. The final torque is `τ = τ_MPC + τ_residual`. The residual is trained to maximise reward subject to the baseline being the MPC's output.

The architectural win: the classical layer carries most of the behaviour; the residual only has to capture what the model missed (un-modelled friction, actuator non-linearity, un-modelled terrain compliance).

### When to use it

- The platform has a mature, shippable classical controller already.
- The gap between "classical works" and "we want to work" is small enough to be fit by a residual.
- The controls team prefers a composition where the classical layer is still visible in the deployed command.

### Example — residual over a bipedal whole-body QP

```python
whole_body_qp = BipedWholeBodyQP(robot_model, tasks=[com, swing, orient, joint_reg])
residual_net  = load("checkpoints/bipedal_residual.pt")

for t in loop_at(500_hz):
    obs = robot.get_obs()
    tau_qp   = whole_body_qp.solve(obs)
    tau_res  = residual_net(obs)             # bounded ‖·‖ ≤ Δ_max for safety
    tau      = tau_qp + clip(tau_res, -Δ_max, Δ_max)
    robot.command(tau)
```

The residual network is trained **with the classical controller in the loop**: during training in Isaac Lab, the environment's command is `τ_qp + residual(o)`, and the residual network is updated via PPO against the locomotion reward. This structure is the robotics-ML specialisation of **residual policy learning** (Johannink et al. 2019).

### The ‖·‖ ≤ Δ_max safety layer

The residual must be **bounded** — otherwise it can cancel the classical layer's authority and the certificate is void. The bound is typically a fraction of the actuator torque range (10–30%). The bound is in the interface contract, not negotiable.

## Composition pattern 3 — Learned warm-start for MPC

### What it does

The learned network is a **seed** for the MPC's trajectory optimiser. Instead of starting the iLQR / FDDP from a zero trajectory each cycle, the policy predicts a trajectory and the MPC refines it.

The architectural win: the MPC is still the thing that ships (so the controls team's certificate stands) but the per-cycle solve cost drops substantially because the warm-start is near the optimum.

### When to use it

- The MPC is the deployed controller and will stay the deployed controller.
- The MPC's per-cycle compute is the bottleneck (high-DoF humanoid at > 100 Hz).
- The learned component should not have any direct hardware-authority at all.

### Example

```python
mpc      = CrocoddylHumanoidMPC(robot_model, horizon=1.0, max_iters=20)
warmstarter = load("checkpoints/mpc_warmstart.pt")

for t in loop_at(200_hz):
    obs = robot.get_obs()
    x0_traj = warmstarter(obs)              # predicted (q, q̇, τ) trajectory
    action = mpc.solve(obs, initial_guess=x0_traj, max_iters=5)
    robot.command(action)
```

## Composition pattern 4 — Sampling-MPC + RL (Dial-MPC)

### What Dial-MPC is

**Dial-MPC** (Xue et al. 2024, "Full-Order Sampling-Based MPC for Torque-Level Locomotion Control via Diffusion-Style Annealing") is a 2024 contribution that re-frames MPC as a **sampling-based** method and composes it with RL. The structure:

- The MPC does **not** solve a convex QP. It **samples** thousands of candidate trajectories at the torque level, scores them with the reward function, and does a diffusion-style annealing to concentrate samples on high-reward trajectories.
- The sampling is done **on-GPU in parallel** — Dial-MPC's practical speedup relative to classical gradient-based MPC comes from exploiting the same scaled-parallel substrate the RL training path uses.
- An RL policy can be **composed in** — either as a sample proposer (bias the sampling distribution toward the policy's prediction) or as a sample scorer (the policy's value function augments the reward).

The architectural win on **agile humanoid tasks** where pure RL has not reached convergence: the sampling MPC gives the system the discrete-contact-schedule discovery capability RL struggles with, and the RL policy biases the samples toward plausible behaviours. Dial-MPC demonstrated torque-level agile humanoid behaviour that neither pure RL nor pure gradient-based MPC had previously shown on the same platform.

### When to use Dial-MPC-class composition

- The platform is a **full humanoid** attempting agile motions beyond the published RL recipes.
- Pure RL is not converging (the reward landscape is too hard or the contact-schedule space too combinatorial).
- A sampling-friendly compute budget is available (GPU to run the sampling in parallel).

### Reference Dial-MPC implementation shape

```python
sampling_mpc = DialMPC(
    robot_model, horizon=0.8, dt=0.02,
    num_samples=8192,                     # per-cycle candidate trajectories
    annealing_schedule=cosine(T=50),      # diffusion-style temperature ramp
)
rl_policy = load("checkpoints/humanoid_coarse_rl.pt")   # optional sample proposer

for t in loop_at(50_hz):
    obs = robot.get_obs()
    bias = rl_policy(obs)                  # mean / mode to bias sampling
    best_traj = sampling_mpc.solve(obs, proposal_bias=bias)
    robot.command(best_traj[0])            # first torque of the optimal sample
```

## Defending the choice at design review

A staff-level design-review template for the hybrid architecture:

### Question 1 — What is the certificate of behaviour?

- **Pure learned policy.** Certificate = the eval report in chapter 07's standard.
- **MPC warm-starts policy.** Certificate = the MPC's Lyapunov-level argument in the nominal envelope; chapter 07's report for the out-of-envelope recovery.
- **Residual over MPC.** Certificate = the MPC's certificate with the residual's bounded-norm guarantee.
- **Learned warm-start for MPC.** Certificate = the MPC's certificate; the learned component has no authority.
- **Dial-MPC.** Certificate = the sampling-MPC's per-cycle reward-minimum argument plus the chapter 07 eval.

### Question 2 — What is the failure mode of the composition itself?

Common hybrid-specific failure modes:

- **Rate-mismatch oscillation.** The MPC runs at 500 Hz; the policy runs at 50 Hz. The combined command oscillates at the 50-Hz hand-off boundary. Fix: interpolate the slow component between arrivals or run both at the same rate.
- **Residual cancellation.** The residual grows to cancel the MPC's authority. Fix: bound the residual's norm.
- **Warm-start misalignment.** The learned warm-start proposes a trajectory the MPC's constraints reject. Fix: verify the warm-start is feasible before passing it to the optimiser.
- **Sampling-MPC degeneracy.** All samples collapse to the same trajectory (zero exploration). Fix: temperature schedule and minimum-diversity constraint.

### Question 3 — What does the controls team own, what does the ML team own?

Pin it in the interface spec. For a residual-over-MPC deployment:

- Controls team owns: the whole-body QP / MPC's stability argument, the task weights, the contact-schedule generator.
- ML team owns: the residual's training recipe, the residual's norm bound, the residual's eval report.

For a Dial-MPC deployment:

- Controls team owns: the dynamics model, the cost function.
- ML team owns: the RL proposer, the sampling implementation, the per-cycle best-sample selection.

## Common bugs

- **"Residual-policy over whole-body QP oscillates at the loop-rate hand-off."** The whole-body QP runs at 500 Hz; the residual network inference is at 50 Hz. The combined command oscillates at 50 Hz. Fix: drive both at the same rate, or interpolate the slower component.
- **"Residual grew and the policy is now doing most of the work."** You forgot the norm bound on the residual. Classical deployment is at risk because the certificate assumed the classical layer was dominant. Re-train with the bound active.
- **"Learned warm-start is sometimes making the MPC slower, not faster."** The warm-start is proposing trajectories outside the constraint set; the MPC spends iterations repairing them. Add a feasibility filter on the warm-start.
- **"Dial-MPC's sampling has collapsed; all samples agree."** The temperature schedule is wrong; annealing too fast. Lengthen the annealing horizon and add a minimum entropy constraint on the sample distribution.
- **"OCS2 solves fine in sim but hardware is unstable."** The dynamics model OCS2 uses has the wrong inertia / friction / motor params. Run mod-102's parameter-ID and mod-105's actuator-ID before deploying the MPC.
- **"Crocoddyl diverges when the robot steps onto a new surface."** The friction-cone constraint's μ is wrong for the new surface. Either estimate μ from proprioception (chapter 02's RMA-style adaptation) or build the new surface class into the training-time distribution.
- **"We trained a residual on sim; it is 30% worse on hardware."** The sim classical controller is not the hardware classical controller — the controller gains / constraint set / contact schedule generator differ. Match them before training or add an identification step.

## Summary

- **Hybrids exist for the controls-audience handshake.** The question is not "learned or classical?" — it is "which composition shipped?".
- Four patterns are shippable: **MPC-warm-starts-policy**, **residual-over-MPC**, **learned-warm-start-for-MPC**, **sampling-MPC + RL (Dial-MPC)**.
- The classical half is **OCS2** or **Crocoddyl** + a **whole-body QP** — frameworks the controls organisation is likely to already be running.
- The learned half comes from chapter 02 / 03 / 04 — the quadruped, bipedal, or humanoid recipe the platform's locomotion needs.
- Each composition has a specific **failure mode** (rate-mismatch oscillation, residual cancellation, warm-start misalignment, sampling degeneracy) and a specific **certificate of behaviour** the controls audience signs off on.
- Defending the choice at design review requires naming the certificate, the failure mode, and the controls-team / ML-team ownership boundary.

Chapter 06 picks up the benchmark portfolio — HumanoidBench, LocoMuJoCo, dm_control locomotion suite — that every policy above is evaluated against before promotion.
