# exercise-05: Drake Contact Simulation Drill

**Estimated effort:** 2 hours

## Objective

Run a **hydroelastic contact simulation** in Drake on a canonical manipulation-contact task — the peg-in-hole insertion — and demonstrate why hydroelastic contact matters relative to point contact. Along the way, build a minimal Drake `Diagram` composing a `MultibodyPlant`, an impedance controller, a logger, and a visualiser, and run a Monte-Carlo sweep that would be the opening move of a sim-to-real study (mod-105).

## Prerequisites

- Chapter 06 (Drake and MoveIt).
- Chapter 03 (impedance control) — the controller in this exercise is the Cartesian impedance law from exercise 02, re-used inside Drake.
- Drake installed via `pip install drake` or an apt / tarball install; `numpy`, `matplotlib`.
- Familiarity with URDF / SDF.

## Problem statement

### Part A — Build the Drake diagram

1. Compose a `DiagramBuilder` with:
   - `MultibodyPlant` (discrete `time_step = 1e-3`, hydroelastic contact enabled via `plant.set_contact_model(ContactModel.kHydroelasticWithFallback)`).
   - A URDF of a 7-DoF arm (Panda, UR5e, or Kinova — whichever ships in Drake's model directory or on the vendor's GitHub). Weld the arm's base to the world.
   - A **peg** SDF (a short cylinder of radius `5 mm`, length `30 mm`) rigidly attached to the arm's end-effector flange.
   - A **hole** SDF: a block with a cylindrical through-hole of radius `5.5 mm`. Hydroelastic properties set on both bodies (hydroelastic modulus `1e7 Pa`, resolution hint `0.001 m`).
   - A `MeshcatVisualizer` for Pose + contact-force visualisation.
   - A `VectorLogSink` on the arm's state output and on the contact-results output.

2. Finalise and build the diagram. Instantiate the context, set the initial joint configuration so the peg tip is `5 cm above and centred on` the hole opening.

### Part B — Impedance controller in Drake

3. Implement a Cartesian impedance controller as a `LeafSystem` with:
   - Input port: arm state `(q, v)`.
   - Input port: desired EE pose (as a `Value[RigidTransform]`).
   - Output port: joint torques.
   - Inside `CalcOutput`: compute the EE pose and Jacobian via `plant.CalcJacobianSpatialVelocity(...)`, apply the chapter-03 impedance law, and output `τ = J^T F_des + h`.

4. Connect the controller to the plant's actuation input port and to the plant's state output port. Set the reference pose at a position `35 mm below` the starting pose (i.e., driving the peg into the hole).

### Part C — Monte-Carlo peg-in-hole

5. Build a sweep over:
   - Initial peg-tip **lateral offset**: `Δx, Δy ∈ {−3, −1, 0, +1, +3} mm`.
   - Cartesian stiffness `K_p,z`: `{200, 400, 800, 1600} N/m` on the insertion axis.
   - Cartesian stiffness `K_p,xy` on lateral axes: `{50, 100, 200} N/m`.
   - Peg-hole **friction coefficient**: `{0.1, 0.3, 0.5}`.
   - Hole misalignment angle `θ_tilt ∈ {0°, 2°, 5°}`.

   Full factorial is large — do **a Latin-hypercube** sample of ~30 trials or a defined-grid subsample. Document whichever you choose.

6. For each trial: run the simulation for `3 s`. Log:
   - Did the peg fully insert (distance from peg tip to hole bottom < 2 mm)?
   - Maximum lateral contact force during insertion.
   - Insertion time (time from first contact to fully seated).

7. Plot:
   - Success rate vs. lateral offset, faceted by stiffness.
   - Maximum lateral force vs. `K_p,xy`, faceted by friction.
   - Insertion-time histogram.

### Part D — Hydroelastic vs. point-contact comparison

8. Re-run the **same** sweep with the contact model switched to `ContactModel.kPointContactOnly`. Produce the same plots. Discuss the observed differences:
   - Does point contact give smoother or bumpier force profiles?
   - Does either show artefact "spikes" at the moment of first contact?
   - Which simulation is slower? By how much?

9. Write a one-paragraph recommendation: for a *controller-design* workflow, which contact model would you use? For an *RL-training* workflow (not here — mod-105 picks it up), which would you use?

## Requirements

- Code organised as:
  - `diagram.py` — Drake `DiagramBuilder` construction.
  - `impedance_system.py` — the `LeafSystem` implementation of the controller.
  - `sweep.py` — the Monte-Carlo trial driver.
  - `analysis.ipynb` — the plots and the hydroelastic-vs-point writeup.
- URDF / SDF paths are relative and documented; use `drake::multibody::parsing::ProcessModelDirectives` or the `Parser` API.
- Visualiser URL (`http://localhost:7000` by default) noted in the README; at least one screenshot of the peg entering the hole included in the writeup.

## Starter guidance

- Drake's `deepnote.com/@mit-drake-tutorials/` tutorials on "Manipulation" and "Rigid Bodies" ship close analogues to the diagram you need.
- The **tutorial on hydroelastic contact** (`drake/tutorials/authoring_multibody_simulation.ipynb`) is required reading before attempting Part C.
- When something is "not touching" that should be — check (a) the hydroelastic resolution hint is small enough to capture peg-hole clearance, (b) both bodies have hydroelastic properties set (point-hydro contact is a different ContactModel), (c) the SDFs define collision geometries (not just visual).
- Monte-Carlo trials parallelise trivially — run them in a `multiprocessing.Pool` or a `concurrent.futures.ProcessPoolExecutor`. Drake's `Simulator` is thread-safe within a process but not across trials cheaply; separate processes are easier.
- Set a Drake simulation realtime factor of 0 (go as fast as possible; no visualisation during sweeps). Only turn visualisation on for one named "gold" trial.

## Acceptance criteria

- [ ] Part A — diagram builds, visualises, and simulates for `3 s` without errors.
- [ ] Part B — impedance controller runs in-loop with Drake; EE tracking in free space (no hole) shows a stable step response.
- [ ] Part C — Monte-Carlo sweep runs; success-rate / max-force / insertion-time plots are produced.
- [ ] Part D — same sweep run with point contact; comparison plots and the one-paragraph recommendation are in `analysis.ipynb`.
- [ ] The engineer can speak to any plot without referring to the code — they understand what they ran.

## Stretch goals

- **Add a wrist-mounted force / torque sensor** (`drake::systems::sensors::ForceSensor` on the EE joint) and plot the measured wrench vs. the ground-truth contact wrench from Drake's `ContactResults`. Verify the sensor model is consistent.
- **Trajectory optimisation in Drake.** Use `drake::planning::trajectory_optimization::DirectCollocation` to plan an insertion trajectory under contact; compare to the reactive impedance controller.
- **Residual policy preview.** Train a tiny MLP that learns a 3D position residual from peg-tip-pose → correction, using 100 of the successful trials as demonstrations (behavior cloning). Evaluate on the lateral-offset failure cases; does the residual policy expand the success envelope? This is a live preview of chapter 07's residual-policy pattern.
- **Co-simulate with ROS 2.** Wrap the Drake plant inside a `ros_control`-compatible system, publish TF and joint states, and drive the reference pose from a ROS topic. This is a chapter-6-to-mod-104 transition exercise.
