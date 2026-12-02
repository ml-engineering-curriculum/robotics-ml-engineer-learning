# exercise-03: Lynch & Park and Siciliano Foundations Refresh

**Estimated effort:** 2 hours

## Objective

Refresh — or acquire, for an engineer new to robotics — the classical-robotics vocabulary the rest of this track assumes. By the end of this exercise the engineer can read a kinematics paper without stopping to look up symbols, can compute forward kinematics on a simple arm by hand, can invert a Jacobian numerically, and can cite the convention they are using for rotations.

This is a self-assessment and refresh, not a full semester of robotics. The depth lives in mod-102.

## Prerequisites

- Chapter 03 (classical-robotics vocabulary).
- Either [Lynch & Park *Modern Robotics*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) chapters 1–6 (free online) or Siciliano et al. *Robotics: Modelling, Planning and Control* chapters 1–4 open in front of the engineer.
- Python environment with NumPy, SciPy, and one of: `pinocchio`, `roboticstoolbox-python`, `scipy.spatial.transform`, or raw NumPy.

## Problem statement

Work through the five tasks below. Produce a single `foundations-refresh.ipynb` (or `.py`) notebook that contains, for each task, the engineer's working, the sanity checks, and a one-sentence reflection on which parts were refresh and which were learning.

The intent is **working-fluency confirmation**, not perfection — if a task takes more than 30 minutes, the engineer should stop, note where they were stuck, and plan to close the gap in mod-102 (which is specifically where the depth is taught).

### Task 1 — Rotation representations round-trip (20 min)

Given a rotation of 30° about the axis `(1, 1, 0)/√2`:

1. Write it as an axis-angle, as a rotation matrix `R ∈ SO(3)`, and as a unit quaternion.
2. Convert between all three representations in both directions using SciPy's `Rotation` class (or Eigen, or your library of choice) and verify round-trips to within 1e-10.
3. Confirm in writing which quaternion convention your library uses — `wxyz` or `xyzw`. Mention one library that uses the other convention.

### Task 2 — Forward kinematics on a 2-link planar arm (20 min)

Arm with link lengths `L1 = 1.0 m`, `L2 = 0.7 m`, revolute joints `θ1`, `θ2` (both about the +z axis).

1. Write the forward-kinematics equation for the end-effector position `(x, y)` as a function of `(θ1, θ2)` by hand. Verify with a numerical check at `(θ1, θ2) = (30°, 60°)`.
2. Compute the forward kinematics using the product-of-exponentials formulation (Lynch chapter 4). Show the screw axes `S1`, `S2` in the space frame and `M` (the home configuration).
3. Compare the two FK implementations at 1000 random joint configurations and confirm they agree to within 1e-10.

### Task 3 — The Jacobian and a singularity (20 min)

Continuing the 2-link arm:

1. Derive the geometric Jacobian `J(θ) ∈ ℝ^(2×2)` for the end-effector position.
2. Plot `det(J(θ))` across the reachable workspace (sample `(θ1, θ2) ∈ [−π, π]²`). Identify the singularity — where is `J` rank-deficient, and what does that mean physically?
3. Compute the damped-least-squares inverse `J^+ = J^T (JJ^T + λ²I)^{-1}` for `λ = 0.05` at a pose near the singularity; compare the resulting commanded joint velocity against the naive `J^{-1}` on the same end-effector velocity target. What happens to each?

### Task 4 — Numerical inverse kinematics (20 min)

Still on the 2-link arm, pick a target end-effector position `(x*, y*) = (1.2, 0.3)`.

1. Implement a Newton-Raphson IK iteration using the Jacobian: `θ_{k+1} = θ_k + αJ^+(θ_k)(p* − FK(θ_k))`.
2. Compare against the analytic two-solution IK for this arm (both `θ2 > 0` and `θ2 < 0` elbow configurations).
3. Report convergence (iterations to 1e-4 position error) from three initial guesses: `(0, 0)`, `(π/2, π/2)`, and a near-singular start. Note which initial guesses find which analytic solution.

### Task 5 — Reading comprehension (20 min)

Pick **one** recent (last 24 months) robot-learning paper from CoRL, RSS, or arXiv `cs.RO` that composes a learned policy with a classical controller (residual-policy, warm-start, sampling-MPC + RL, impedance-conditioned policy — the chapter-02 hand-off pattern). Write:

1. A one-paragraph summary of what the paper proposes.
2. A labelled sentence from the paper's introduction or method section where the engineer spots at least three of the chapter-03 vocabulary objects (SE(3), twist, Jacobian, pose, screw, homogeneous transformation, IK, dynamics — any three).
3. One question the engineer wants to return to in mod-102 — a concrete, specific question, not "how does MPC work?".

## Requirements

- **Show your work.** The notebook should contain the derivations, not just the final numbers. A graded derivation beats a numerically-correct black box.
- **Round-trip to 1e-10** on every representation conversion. This is the "I actually know the convention" check.
- **Cite the chapter and section** of Lynch or Siciliano on every task. The engineer who finishes without opening one of the books has not done the exercise.

## Starter guidance

- SciPy's [`scipy.spatial.transform.Rotation`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.transform.Rotation.html) handles the rotation-representation conversions and is explicit about quaternion convention (`xyzw` by default; the `as_quat(scalar_first=True)` option gives `wxyz`).
- `pinocchio` (`pip install pin`) is the production-grade kinematics / dynamics library for real URDFs; for a toy 2-link arm, raw NumPy is sufficient and more pedagogical.
- The analytic 2-link IK solution is in every textbook and in the Lynch & Park chapter 6 worked examples.
- If the engineer finishes early and wants to go deeper, redo Task 2 with a published 6-DoF arm URDF (Universal Robots UR5e, Franka FR3, Kinova Gen3) using `pinocchio`.

## Acceptance criteria

- [ ] Notebook exists and runs top-to-bottom without errors.
- [ ] Task 1: all round-trips are numerically verified; quaternion-convention note is present and correct for the library used.
- [ ] Task 2: analytic FK derivation is shown; PoE formulation is correct; 1000-random-sample comparison agrees.
- [ ] Task 3: Jacobian is derived; singularity is identified; damped-least-squares vs. naive-inverse comparison is shown with numbers.
- [ ] Task 4: Newton-Raphson IK converges from at least two of the three initial guesses to a valid solution; a non-converging case is explained.
- [ ] Task 5: one named paper with arXiv or DOI link; vocabulary-spotting is explicit; one concrete question is logged for mod-102.

## Stretch goals

- **Redo on a real 6-DoF arm.** Load a UR5e, FR3, or Kinova Gen3 URDF into `pinocchio` or `drake`, implement Tasks 2–4, and verify against the datasheet's reach envelope.
- **Visualise the singularity.** For the 2-link arm, overlay the manipulability ellipsoid at a grid of configurations; for the 6-DoF arm, render a reachable workspace.
- **Read the matched chapter in the other textbook.** If the engineer worked Lynch, read Siciliano chapters 1–3; if Siciliano, read Lynch chapters 2–4. Notational fluency in both is a staff-altitude asset.
