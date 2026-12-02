# exercise-02: Jacobian, Impedance, and Task-Space Control

**Estimated effort:** 2 hours

## Objective

Implement a **Cartesian impedance controller** on a 7-DoF arm — the workhorse feedback law of chapter 03. You will (a) assemble the task-space Jacobian with correct frame conventions, (b) build the impedance law in the body / world-aligned frame, (c) add a null-space posture term that does not perturb the primary task, and (d) stress-test the controller under contact in a simple simulator. The goal is not a perfect controller; it is the clean, debuggable, instrumentable implementation you will rebuild many times over the rest of your career.

## Prerequisites

- Chapters 02 (dynamics / Jacobians) and 03 (task-space / impedance control).
- Exercise 01 finished (your CLIK + null-space skeleton carries over).
- A simulator the controller can close the loop against. **Pick one and document the choice**: (a) `pinocchio` + a hand-rolled RK4 integrator (fastest to stand up, no contact), (b) Drake `MultibodyPlant` with a flat `ground` body (contact-capable, chapter-06 preview), or (c) MuJoCo `panda.xml` (contact-capable, well-documented).

## Problem statement

### Part A — Jacobian plumbing with the right frame

1. On the Franka Panda URDF with `pinocchio`, compute the end-effector Jacobian in all three reference frames (`LOCAL`, `WORLD`, `LOCAL_WORLD_ALIGNED`) for the same `(q, v)`. Verify the adjoint identity: `J_WORLD = Ad(T_world_ee) · J_LOCAL`. Write out *in your own words* which frame you will use for the impedance controller's pose error and why.

2. Implement a utility that converts a task-space pose error (as an `se(3)` vector) from any one of the three conventions to any other. The implementation must be re-usable from the controller in Part B.

### Part B — Minimal Cartesian impedance controller

3. Implement a Cartesian impedance controller with signature:

   ```python
   def cartesian_impedance_tau(
       model, data, q, v,
       T_ref, V_ref, A_ref,
       Kp_cart, Kd_cart,
       posture_ref=None, Kp_posture=1.0, Kd_posture=0.1,
   ):
       """
       Return the joint torque implementing:
         F_des = Kp_cart @ (log6(T_ref · T_cur^-1)) + Kd_cart @ (V_ref - V_cur) + A_ref_wrench
         tau   = J^T F_des + h(q, v) + N tau_posture
       """
       ...
   ```

   Reasonable defaults: `Kp_cart = diag(400, 400, 400, 40, 40, 40)`, `Kd_cart = 2·sqrt(Kp_cart)·0.7`. Use `pinocchio`'s `nonLinearEffects` for `h`. Use the kinematic null-space `N = I - J_pinv @ J` for the posture term (upgrade to dynamically-consistent in the stretch goals).

4. In a toy test where the arm is in free space (no contact) and `T_ref` is a fixed pose a few cm above `q_home`'s end-effector position, close the control loop at 1 kHz for 2 seconds. Log joint positions, torques, and end-effector pose. Plot the end-effector `x_ref − x_actual` and show the controller settles under the chosen gains with a damping ratio near the designed `0.7`.

### Part C — Contact stress tests

5. Introduce a stiff virtual wall perpendicular to `+x_world` at a known position; command the arm to a pose `5 cm past the wall`. Record the steady-state end-effector position and the steady-state contact force. Verify analytically: `F_contact,x = K_p,x · (x_ref,x − x_wall,x)`. Match within 5%.

6. Sweep `K_p,x` from `100 N/m` to `5000 N/m`; for each stiffness, log the steady-state contact force and whether the controller remained stable (no oscillation above 3× the steady-state force). Plot: there should be a threshold stiffness above which stability degrades. Explain this against chapter 03's discretisation-limit discussion.

7. Sweep damping ratio from `0.3` to `1.5`; demonstrate the characteristic over- / critical- / under-damped step responses on an in-free-space move. Write a one-sentence recommendation of your default damping ratio and why.

### Part D — Null-space posture under task motion

8. Command a task-space trajectory that moves the end effector in a square (10 cm sides, in the `xy` plane) at 0.1 m/s with constant orientation. Simultaneously set the posture-reference to an elbow-up / elbow-down configuration that is reachable throughout the square. Verify: (a) the end-effector trajectory tracks within `2 mm`; (b) the elbow drifts toward the posture reference during the trajectory; (c) switching off the null-space term produces visibly different joint configurations with the same end-effector path.

## Requirements

- Code organised as:
  - `controller.py` — the impedance controller implementation.
  - `sim.py` — the simulator wrapper (whichever you picked).
  - `experiments/` — one script per part (A–D) that runs and saves plots.
- Every plot carries axis labels and a title naming the setting (stiffness, damping, posture mode).
- `pytest` suite covers at least: (i) frame-conversion utility correctness, (ii) impedance controller returns finite torques for a non-singular pose, (iii) controller returns a torque that magnitude-matches the expected gain-and-error product for a unit error.
- All tunable parameters (gains, limits, integration step) are named, not magic numbers.

## Starter guidance

- Set the controller rate at **1 kHz** and the sim step at the same rate (or a sub-multiple). Mismatched rates between controller and sim are a top-3 source of mysterious instability in exercises like this.
- Clip the task-space wrench `F_des` at some reasonable norm (e.g., `80 N` translation, `20 Nm` torque) before mapping to joint torque. This is the "safety's last meter stays classical" discipline from chapter 07 — the moment contact appears, you need to bound the wrench.
- When something is unstable, the first diagnostic is almost always: are you using the right Jacobian frame for the error you are feeding in?
- The Franka datasheet's torque / velocity limits are publicly available; respect them in your controller — the exercise is good practice for the deployment-aware controllers mod-111 expects.

## Acceptance criteria

- [ ] Part A — adjoint identity verified; frame-choice reasoning written.
- [ ] Part B — impedance controller is a single, documented function; closed-loop free-space step response settles with the designed damping; torques are finite and within hardware limits.
- [ ] Part C — wall-contact steady-state force matches `K_p · Δx` within 5%; stiffness-stability threshold identified and discussed; damping sweep plot produced.
- [ ] Part D — square-trajectory tracking stays within `2 mm`; null-space posture behaviour is demonstrated by comparison with and without the term.
- [ ] `pytest` passes.

## Stretch goals

- **Dynamically-consistent null-space.** Replace the kinematic null-space `N = I - J_pinv @ J` with Khatib's dynamically-consistent `N = I - J^T · (M⁻¹ J^T Λ)^T` (chapter 03). Re-run Part D and compare. You should observe tighter task-space tracking under a non-zero posture reference.
- **Add a wrist-mounted force / torque sensor model.** Measure `F_ext` from contact and use it to render `M_d ≠ Λ(q)` (chapter 03 — rendered inertia different from natural). Compare bandwidth of the step response.
- **Hybrid force / position controller for a surface task.** Define a selection matrix for a polishing-like task (force along `z`, position in `xy`); demonstrate the controller tracks the pattern while regulating the normal force.
- **Instrument the controller for mod-111 deployment.** Add latency measurement (control loop jitter), period-overrun counter, and a "safety mode" that drops into gravity-compensation only if any limit is exceeded. This is a free preview of the deployment-discipline mod-111 enforces.
