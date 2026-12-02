# exercise-06: MoveIt Manipulation Planning Recipe

**Estimated effort:** 1 hour

## Objective

Plan a manipulation motion in **MoveIt 2** on a 7-DoF arm URDF, through a cluttered scene, using at least two different planners (OMPL and Pilz or STOMP), and compare the resulting trajectories. Short, focused, and the first touchpoint with the ROS 2 side of the stack — mod-104 picks up ROS 2 depth; this exercise is the one-hour "I can get a plan out of MoveIt and I know what the levers are" check.

## Prerequisites

- Chapter 06 (Drake and MoveIt).
- A ROS 2 install (`humble` or `jazzy`) with MoveIt 2. The simplest path is the official `moveit2_tutorials` Docker image or devcontainer.
- A URDF + SRDF for a 7-DoF arm — `panda_moveit_config` or `moveit_resources_panda_moveit_config` ships one.
- `rviz2` for visualisation; `moveit_py` (Python API) is the fastest on-ramp.

## Problem statement

### Part A — Spin up the MoveIt pipeline

1. Clone or install `moveit_resources` + `moveit2_tutorials`. Launch the `demo.launch.py` that comes with `panda_moveit_config`. Confirm `rviz2` loads with the MoveIt motion planning plugin.
2. Verify the planning group `panda_arm` is visible and that you can drag the end-effector to a new pose and plan to it with the default planner.

### Part B — Scripted plan with `moveit_py`

3. Write a Python script using `moveit_py.MoveItPy` that:
   - Loads the planning scene.
   - Adds **collision objects** to the scene: a `0.4 × 0.4 × 0.8` table at the arm's base + a `0.1 × 0.1 × 0.2` obstacle box in the middle of the workspace at `(0.4, 0.0, 0.35)`.
   - Requests a plan to a target pose `(0.5, 0.2, 0.45)` with identity orientation, via two different planners:
     - `OMPL — RRT-Connect` (the MoveIt default).
     - `Pilz Industrial Motion Planner — PTP` (point-to-point, trapezoidal profile).
   - Executes the plan on the simulated joint-trajectory controller.
4. Report, for each planner: planning time, path length (sum of per-joint motion), peak joint velocity in the executed trajectory, success / failure.

### Part C — Pathological scenarios

5. Add a **narrow passage** to the scene (two tall boxes with a `10 cm` gap between them, between the start and the goal). Replan with OMPL RRT-Connect, OMPL BIT*, and Pilz PTP. Which planners find a solution? Which time out?
6. Set the goal pose to be **in self-collision** with the arm's forearm. Which planners detect the issue cleanly? Which return a mysterious failure?
7. Add a **path constraint**: keep the end-effector orientation within `±10°` of a vertical downward orientation (a pouring-liquid constraint). Which planners handle this? Compare.

### Part D — Hand-off to the controller

8. Explain in your notes: when MoveIt hands the trajectory to the `JointTrajectoryController`, at what rate does the controller interpolate between waypoints? How does the time-parameterisation (`IterativeParabolicTimeParameterization` vs. `TOTG`) affect the trajectory you see on the robot?
9. Modify the executed trajectory to re-sample from 10 Hz to 500 Hz with a cubic spline. Replay. Is the robot's motion visibly different?

## Requirements

- One script `plan_recipe.py` reproducing Parts B and C end-to-end (parameterised by scenario).
- `writeup.md` capturing the comparison table from Parts B and C and the answers from Part D.
- All MoveIt / OMPL / Pilz versions documented at the top of the writeup.

## Starter guidance

- The `moveit_py_motion_planning_python_api_tutorial.py` in `moveit2_tutorials` is the standard template for scripted MoveIt usage.
- OMPL planners expose a `planner_id` string in the `MotionPlanRequest`; switch between them via config (`ompl_planning.yaml`) or programmatically.
- Pilz planners require different request fields (velocity / acceleration scaling) — RTFM before being surprised.
- MoveIt's default planning time is 1 s; cluttered scenes often need 5–10 s. Set explicitly.
- `moveit::planning_interface::MoveGroupInterface::setPathConstraints` is the C++ path for orientation constraints; `moveit_py` exposes an equivalent.
- When a plan fails with no obvious reason, check the `moveit_commander` logs — collision checking disabled, SRDF group mismatched, or an invalid start state are the usual suspects.

## Acceptance criteria

- [ ] Part A — MoveIt pipeline runs; default plan works in RViz.
- [ ] Part B — both planners run; comparison table (planning time, path length, peak velocity, success) is in the writeup.
- [ ] Part C — all three scenarios tested; results reported.
- [ ] Part D — hand-off explanation and resampling experiment documented.

## Stretch goals

- **MoveIt Servo for task-space streaming.** Launch MoveIt Servo, publish a `TwistStamped` on the command topic, and demonstrate that the arm follows end-effector velocity commands at 100 Hz. This is the mode a VLA / MPC in chapter 07 would drive.
- **Collision model vs. visual model.** Swap the collision mesh for a coarser convex decomposition using `v-hacd` or trimesh. Re-run Part C and note the difference in planning time and success rate.
- **Hand-off to the chapter-03 impedance controller.** Instead of executing the MoveIt plan with the `JointTrajectoryController`, consume the trajectory as a reference inside your Cartesian impedance controller (exercise 02) and run it through Drake (exercise 05). Observe how the two controller choices interact on a close-to-collision trajectory.
- **Trajectory-optimisation second pass.** Pipe the OMPL output through STOMP as a smoothing stage. Compare path length and peak velocity before vs. after.
