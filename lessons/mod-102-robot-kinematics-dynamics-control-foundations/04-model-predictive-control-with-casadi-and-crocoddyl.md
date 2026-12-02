# Model Predictive Control with CasADi and Crocoddyl

## Motivation

Task-space / impedance control (chapter 03) is **local** — a feedback around the current instant. It cannot reason about *the next half-second* under inequality constraints on torque, speed, or distance to an obstacle. The moment the task is "swing the arm to a pose while staying inside this corridor and respecting ±80 Nm torque limits and ending with zero velocity", the controller must *plan over a horizon* and solve a constrained optimisation problem at every cycle. That is **model predictive control (MPC)**.

MPC is the engineering baseline the role is expected to ship across every vertical:

- **Quadruped / humanoid locomotion** — MPC over a reduced-order model (SRBD / centroidal dynamics) plans footstep timing and ground-reaction forces; chapter 05's whole-body QP tracks the plan.
- **Manipulation under constraints** — MPC on the manipulator dynamics plans joint trajectories under joint-limit, torque-limit, and collision-distance inequalities.
- **Autonomous vehicles** — MPC on a bicycle or single-track model plans the next 2–5 s of the trajectory with lateral-acceleration and steering-rate limits.
- **Aerial platforms** — MPC on quadrotor attitude / position dynamics produces thrust / torque references at 50–200 Hz.

Two toolchains dominate the role's day-to-day use:

- **CasADi + IPOPT** — the generalist, Python-first, symbolic optimisation framework. Fast to prototype, easy to inspect. Good for direct-collocation / direct-multiple-shooting NMPC on any dynamics you can write symbolically.
- **Crocoddyl** — differential-dynamic-programming (DDP / FDDP) specialised for robot dynamics via `pinocchio`. Faster for structured problems (manipulator, legged robot) because it exploits the recursive structure of `pinocchio`'s derivatives.

ETH Zurich's **OCS2** is the comparable C++ framework for legged robots; chapter 05 and mod-110 pick it up when the engineer moves into locomotion.

This chapter is where the role gets working depth on MPC. Deeper nonlinear-MPC solver internals, custom sparse-QP solver authoring, and research-grade trajectory-optimisation remain scope for the planned `robotics-controls-engineer` track.

## Learning objectives

- Set up a **nonlinear MPC problem** as a discrete-time optimal control problem (OCP) and translate it into **direct collocation** or **direct multiple shooting** for a nonlinear programming (NLP) solver.
- Implement an MPC on a manipulator using **CasADi** symbolic dynamics + **IPOPT**. Know what the receding-horizon loop looks like and how warm-starting from the previous cycle keeps solve times down.
- Implement an MPC on a manipulator using **Crocoddyl**'s `ActionModel` + `ShootingProblem` + `FDDP` solver, and recognise the equivalence class: same OCP, different solver family.
- Formulate contact-aware MPC with Crocoddyl's `ContactModel` + friction-cone cost; preview the legged-MPC pattern that OCS2 codifies at scale.
- Design costs (running / terminal) and constraints (joint limits, torque limits, obstacle distance, final-time pose) that keep MPC well-posed.
- Characterise MPC vs. **sampling-based MPPI** vs. **stochastic MPC** vs. **learned residual on MPC**, and know which to reach for when.

## Reading pointers

- Lynch & Park *Modern Robotics*, chapter 11.7 (optimal control, LQR); chapter 9 (trajectory generation as a time-optimisation problem).
- J. Rawlings, D. Mayne, M. Diehl. *Model Predictive Control: Theory, Computation, and Design* (2nd ed., 2017). The canonical MPC text; free PDF on Rawlings' site.
- J. Andersson et al. *CasADi — A software framework for nonlinear optimization and optimal control*. Mathematical Programming Computation, 2019. Also the CasADi documentation and OCP tutorials.
- C. Mastalli et al. *Crocoddyl: An efficient and versatile framework for multi-contact optimal control*. ICRA 2020. Also the Crocoddyl GitHub examples (`ur_reaching`, `talos_walking`, `anymal_trotting`).
- R. Grandia et al. *Perceptive locomotion through nonlinear model predictive control*. IEEE Transactions on Robotics, 2023. The ETH OCS2 approach to legged NMPC.
- M. Neunert et al. *Whole-body nonlinear model predictive control through contacts for quadrupeds*. IEEE RA-L, 2018. Often cited for making whole-body MPC run at kHz.

## Core concepts

### The OCP formulation

The nonlinear optimal control problem over a horizon `N` with discretisation step `Δt` is:

```
minimise     Σ_{k=0}^{N-1} ℓ_k(x_k, u_k)  +  ℓ_N(x_N)
subject to   x_{k+1} = f(x_k, u_k)                   (dynamics)
             g_k(x_k, u_k) ≤ 0                        (path inequalities)
             h_k(x_k, u_k) = 0                        (path equalities)
             x_0 = x_meas                             (initial condition)
             x_N ∈ X_term                             (terminal set)
```

- **State `x`** — typically `(q, v)` for a manipulator or `(q_base, q_joints, v_base, v_joints)` for a floating-base robot.
- **Control `u`** — joint torques for torque-controlled robots, joint-velocity or joint-position references for admittance / position-controlled robots, ground-reaction forces + swing-foot references for legged MPC.
- **Dynamics `f`** — a discrete step of the Newton-Euler / Lagrangian equation; usually RK4 or implicit integration over `Δt`.
- **Cost terms** — tracking error to a reference trajectory, control effort (`‖u‖²`), smoothness, terminal task cost.
- **Inequalities** — torque limits, joint limits, obstacle distance, friction cones, swing-foot height.

MPC runs this as a **receding horizon**: solve at time `t` for the next `N` steps, apply `u_0`, shift the window, solve again at `t + Δt`. Warm-starting from the previous solve is what makes it fast enough to run in real time.

### Direct collocation vs. direct multiple shooting

Two canonical transcriptions turn the continuous OCP into a finite NLP:

**Direct collocation.** Approximate `x(t)` and `u(t)` by piecewise polynomials and enforce the dynamics ODE at **collocation points** (Legendre-Gauss or Radau nodes) inside each interval. The decision variables are `(x_k, u_k)` at the knots plus the polynomial coefficients. Dense NLP, highly structured sparsity.

**Direct multiple shooting.** Decision variables are `(x_k, u_k)` at the knots; between knots the dynamics are integrated by a fixed-step RK4 (or similar); the integrator result is constrained to equal `x_{k+1}`. This is what CasADi tutorials ship.

Both are **simultaneous** methods — the state trajectory is a decision variable, not a result of forward simulation. As a result they are more numerically stable than **single shooting** (where you parameterise only `u` and integrate `x` forward). Simultaneous methods are what Rawlings-Mayne-Diehl recommend; both CasADi and Crocoddyl take this route.

### CasADi — the symbolic path

CasADi lets you *write dynamics symbolically* and *differentiate automatically*. The engineer workflow:

```python
import casadi as ca

# 1. Symbolic state and control
nq, nv, nu = 7, 7, 7
q  = ca.SX.sym("q",  nq)
v  = ca.SX.sym("v",  nv)
u  = ca.SX.sym("u",  nu)    # joint torques
x  = ca.vertcat(q, v)

# 2. Dynamics (either call pinocchio via its CasADi bridge,
#    or write the equation symbolically for a toy model).
#    pinocchio::casadi::ADModel provides a differentiable ABA.
ddq = aba(q, v, u)                      # symbolic forward dynamics
xdot = ca.vertcat(v, ddq)

# 3. Explicit RK4 over Δt
def rk4(f, x, u, dt):
    k1 = f(x, u)
    k2 = f(x + dt/2 * k1, u)
    k3 = f(x + dt/2 * k2, u)
    k4 = f(x + dt * k3, u)
    return x + dt/6 * (k1 + 2*k2 + 2*k3 + k4)

F = ca.Function("F", [x, u], [rk4(f_ode, x, u, 0.01)])

# 4. Build the NLP decision vector (direct multiple shooting)
N = 50
X = [ca.SX.sym(f"X_{k}", 2*nq) for k in range(N+1)]
U = [ca.SX.sym(f"U_{k}",   nu) for k in range(N)]
# ... assemble cost, constraints, call ca.nlpsol with IPOPT ...
```

Then build the NLP:

```python
cost = 0
g = []                                   # constraints
for k in range(N):
    cost += task_cost(X[k], U[k])
    g.append(X[k+1] - F(X[k], U[k]))     # defect constraint
    g.append(u_lim - U[k]); g.append(u_lim + U[k])
cost += terminal_cost(X[N])

nlp = {"x": ca.vertcat(*X, *U),
       "f": cost,
       "g": ca.vertcat(*g)}
solver = ca.nlpsol("solver", "ipopt", nlp,
                   {"ipopt.print_level": 0, "print_time": 0})
```

The receding-horizon loop:

```python
x0 = x_measured
sol = solver(x0=warm_start, lbg=lbg, ubg=ubg,
             lbx=lbx, ubx=ubx, p=x0)   # x0 enters via a parameter / constraint
u_apply = extract_u0(sol["x"])
warm_start = shift(sol["x"])           # shift by one step for next cycle
```

Three practical notes:

1. **Solve time is almost entirely determined by horizon length `N` and whether you warm-start.** A warm-started IPOPT on a 50-step, 14-dimensional-state problem runs in 5–30 ms; cold it takes 300–1000 ms.
2. **Sparsity matters.** CasADi auto-detects sparsity of the Jacobian / Hessian; keep intermediate variables so sparsity is preserved.
3. **IPOPT is a general NLP solver**; for real-time, MPC frameworks often swap to **SQP + an active-set QP solver** (qpOASES, HPIPM). CasADi exposes both; a production AV / humanoid stack often ends on HPIPM + custom condensing.

### Crocoddyl — the DDP path

Crocoddyl is **differential dynamic programming (DDP) and feasibility-prone DDP (FDDP)** on robot OCPs. It composes with `pinocchio` for fast analytical derivatives of the dynamics (ABA + `derivatives`) and exposes the OCP as a *shooting problem* of **action models**:

```python
import crocoddyl as croc
import pinocchio as pin

model = pin.buildModelFromUrdf("panda.urdf")
state = croc.StateMultibody(model)
actuation = croc.ActuationModelFull(state)

# Build per-knot action model
running_costs = croc.CostModelSum(state)
# task cost: reach an end-effector pose
ee_id = model.getFrameId("panda_hand")
Mref = pin.SE3(np.eye(3), np.array([0.5, 0.0, 0.5]))
goalResidual = croc.ResidualModelFramePlacement(state, ee_id, Mref)
running_costs.addCost("goal", croc.CostModelResidual(state, goalResidual), 1e2)
# control regulariser
u_res = croc.ResidualModelControl(state)
running_costs.addCost("u", croc.CostModelResidual(state, u_res), 1e-4)

dt = 1e-2
running_model  = croc.IntegratedActionModelEuler(
    croc.DifferentialActionModelFreeFwdDynamics(state, actuation, running_costs), dt)
terminal_model = croc.IntegratedActionModelEuler(
    croc.DifferentialActionModelFreeFwdDynamics(state, actuation, terminal_costs), 0.)

N = 50
problem = croc.ShootingProblem(x0, [running_model] * N, terminal_model)
solver  = croc.SolverFDDP(problem)
solver.solve([x0] * (N+1), [np.zeros(nu)] * N, 50)  # warm-start xs, us, max iters
u_apply = solver.us[0]
```

What Crocoddyl buys you over a raw CasADi + IPOPT formulation:

- **Analytical derivatives** of the dynamics via `pinocchio` RNEA-derivatives (Carpentier & Mansard 2018). `O(n)` per step vs. autodiff over a symbolic trace; faster at large DoF.
- **DDP's Riccati sweep** exploits the recursive structure of the Bellman equation; the per-iteration cost is linear in horizon `N`.
- **Native contact and impulse models** (`ContactModel6D`, `ContactModel3D`, `ImpulseModelMultiple`) — writing a contact-aware OCP is a few lines rather than a careful collocation.

The trade-off: Crocoddyl's DDP is **unconstrained** by default — path inequalities on torque, joint limits, or friction cones become barrier / penalty costs rather than hard constraints. The newer **BoxFDDP / ConstrainedFDDP** variants and `aligator` (Crocoddyl's successor from the same group) add hard inequality handling. Choose your tool to your constraint story.

### Contact-aware MPC (preview of chapter 05)

For a legged robot the OCP includes:

- **Contact phases** — which feet are in contact over which knots (predetermined by a gait scheduler at the MPC level).
- **Contact constraint** per contact point — the foot must have zero velocity when in stance (`J_c v = 0`).
- **Friction cone** per contact — the ground-reaction force must lie inside `‖λ_tangent‖ ≤ μ λ_normal`.
- **Reduced-order dynamics** — for 20+ DoF humanoids, the MPC often runs on the **centroidal dynamics** (total linear + angular momentum of the CoM) or the **single-rigid-body dynamics (SRBD)** approximation; chapter 05's whole-body QP then tracks the MPC plan with full-order dynamics.

Crocoddyl exposes this via `ContactModel`, `CostModelContactFrictionCone`, and `DifferentialActionModelContactFwdDynamics`. OCS2 implements the same conceptual stack in C++ with `ipopt` / `hpipm` solver back-ends and a **sequential linear-quadratic (SLQ)** algorithm. See the ANYmal walking examples in the Crocoddyl repo and the ANYmal / HyQ examples in OCS2.

### MPPI / sampling-based MPC

**Model Predictive Path Integral (MPPI)** control (Williams et al., AAAI 2016 / IEEE Transactions on Robotics 2017) is a sampling-based alternative:

- Sample `K` control-noise rollouts of the dynamics over the horizon.
- Compute the cost of each rollout.
- Update the nominal control sequence as a cost-weighted average: `u_new = u_nom + Σ_k w_k δu_k` where `w_k ∝ exp(−(1/λ) J_k)`.

MPPI is **gradient-free** — perfect when the dynamics or cost is not differentiable (hard contact, logical cost terms, discrete modes). It thrives on **massively parallel** evaluation — Isaac Lab / MuJoCo MJX / Drake with GPU vectorisation evaluate thousands of rollouts per control cycle. It is the backbone of **Dial-MPC** (Wang et al., CoRL 2024) and several hybrid sampling-MPC + RL approaches that chapter 07 names as the hand-off pattern.

Rule of thumb:

| Context | Best MPC family |
|---|---|
| Smooth dynamics, inequality-heavy manipulator task | CasADi + IPOPT / HPIPM |
| Large-DoF robot, contact structure, <~50 ms budget | Crocoddyl (F)DDP |
| Legged / humanoid at scale, perception-fused | OCS2 SLQ + IPOPT / HPIPM |
| Hard-contact, non-smooth, discrete-mode | MPPI (GPU-parallel) |
| When classical MPC + learned residual beats pure MPC | hybrid (chapter 07) |

### Stability and horizon choice

MPC stability is a research area; two pragmatic rules buy stability on >90% of production problems:

- **Horizon long enough** that the terminal state is near the task goal, **and a terminal cost `ℓ_N`** chosen to be an *upper bound on the cost-to-go* (classical LQR `ℓ_N(x) = x^T P x` where `P` solves the discrete algebraic Riccati equation around the goal is the standard choice).
- **Control-rate regularisation** (`‖u_k − u_{k-1}‖²`) in the running cost — stops the MPC from chattering on inequality boundaries.

If horizon is shorter than one natural period of the task's dynamics, MPC becomes a short-sighted feedback law and may destabilise. Typical horizons:

- Manipulator reach/pick: 1–2 s @ 20–50 ms discretisation (N = 20–100).
- Quadruped trot: 0.5–1 s @ 10–20 ms (N = 25–100).
- Humanoid walk (centroidal MPC): 1–3 s @ 20–50 ms.
- AV path-tracking: 2–5 s @ 50–100 ms.

## Concrete examples

### Example — a minimal manipulator reaching MPC with CasADi

See `casadi-example` folder of the CasADi tutorials; the skeleton:

```python
# State x = [q; v]; control u = torque
N, dt = 40, 0.025
# ... build symbolic f(x, u) using pin casadi bindings or a toy model ...
# ... multiple-shooting NLP, IPOPT solver ...
# receding horizon:
while control_loop_running:
    x_meas = read_state()
    sol = solver(x0=warm_start, p=x_meas, lbg=lbg, ubg=ubg)
    u = extract_u0(sol["x"])
    apply(u)
    warm_start = shift(sol["x"])
```

Exercise 03 asks you to build this on a 7-DoF manipulator (Franka Panda URDF), with cost terms for (a) end-effector-pose tracking, (b) control effort, (c) joint-velocity regularisation, and inequality constraints for (d) joint-torque limits, (e) joint-position limits.

### Example — a Crocoddyl ANYmal trotting OCP

The ANYmal trotting example in Crocoddyl composes (a) a `StateMultibody` over the quadruped URDF with floating base, (b) a `ContactModelMultiple` listing which feet are in contact during which knots (encoded as a gait schedule), (c) per-knot `DifferentialActionModelContactFwdDynamics`, (d) costs for CoM tracking, swing-foot height, control regularisation, and friction-cone compliance. The FDDP solver ends with `~50 ms` solve time on a good laptop, well within a 100 Hz control loop. Chapter 05 and mod-110 return to this example.

## Where MPC ends and whole-body QP begins

MPC at 50–200 Hz plans a **trajectory**; a whole-body QP at 500 Hz–1 kHz tracks the trajectory with the **full-order dynamics** and the contact / friction / torque constraints respected at the control instant. The two-layer stack is the industry standard:

- The MPC trades accuracy for horizon; the QP trades horizon for accuracy at the instant.
- The MPC can run on reduced-order dynamics (centroidal / SRBD) with discretised contact timing; the QP sees every actuated DoF and every active contact.

This is the hand-off chapter 05 picks up. Chapter 07 then names the hand-off to learned policies — including the Dial-MPC hybrid that keeps the sampling-MPC core but learns a residual on top of it.

## Summary

- MPC turns a task plus constraints into a receding-horizon OCP, solved at every cycle with warm-starting. Industry-baseline for manipulation under constraints, legged locomotion, AV path-tracking, aerial platforms.
- **CasADi + IPOPT / HPIPM** is the Python-first generalist — symbolic dynamics, multiple-shooting or collocation, broad constraint support.
- **Crocoddyl** is the robotics-specialist — DDP / FDDP on `pinocchio` dynamics with analytical derivatives and native contact / impulse models. **OCS2** is the C++ cousin for large-scale legged control.
- Contact-aware MPC introduces contact constraints and friction cones as first-class citizens; reduced-order (centroidal / SRBD) dynamics make the problem fit the control budget on humanoids.
- **MPPI** is the gradient-free, GPU-parallel sampling alternative; the Dial-MPC family (chapter 07) builds learned residuals on top.
- MPC plans; the whole-body QP (chapter 05) tracks. Deeper solver authoring is deferred to the `robotics-controls-engineer` track.

Chapter 05 picks up the whole-body QP as the inner-loop controller in this stack.
