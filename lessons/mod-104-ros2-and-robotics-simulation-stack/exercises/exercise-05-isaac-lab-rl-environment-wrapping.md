# exercise-05: Isaac Lab RL Environment Wrapping

**Estimated effort:** 2 hours

## Objective

Wrap your digital twin from exercise 04 (or a simpler stock robot) as an **Isaac Lab RL environment** and train a minimal PPO policy on it. The exercise is scoped tight — the goal is to internalise the Isaac Lab env structure (Managers, Scene, Cfg, observation / action / reward / termination composition) and the training-loop plumbing, *not* to beat state-of-the-art RL benchmarks. Mod-107 picks up the serious RL engineering; this exercise is the onboarding ramp.

## Prerequisites

- Chapters 05 and 06.
- A workstation with an Ampere / Ada / Blackwell NVIDIA GPU with ≥ 12 GB VRAM.
- **Isaac Sim 4.x** and **Isaac Lab 2.x** installed and verified running the shipped `Isaac-Cartpole-v0` example (`./isaaclab.sh -p scripts/environments/zero_agent.py --task Isaac-Cartpole-v0`).
- Your `my_robot_description` USD from exercise 04, or a stock asset (Franka Panda, Allegro Hand, or Cartpole).
- Exercise 04's `test_round_trip.py` passing (if you are using your own digital twin).

## Problem statement

Build a small, self-contained task — reach-to-pose for a 6-DoF arm, or balance-cartpole, or cube-lift — as an Isaac Lab `ManagerBasedRLEnv`.

### Part A — Env scaffolding

1. Create a package `my_isaaclab_task/` under your Isaac Lab tasks directory (or as a separate Python package that registers the task via `gym.register`).
2. Define `MyTaskSceneCfg(InteractiveSceneCfg)`:
   - `robot: ArticulationCfg` pointing to your USD (or a stock one).
   - `ground: AssetBaseCfg`.
   - A lighting prim.
   - For a reach task: a `target: VisualOnlyAssetBaseCfg` (a marker sphere).
   - For a lift task: a `cube: RigidObjectCfg`.
3. Define `MyTaskCfg(ManagerBasedRLEnvCfg)`:
   - `scene = MyTaskSceneCfg(num_envs=4096, env_spacing=2.5)`.
   - `decimation = 2`, `episode_length_s = 5.0`.
   - `actions = ActionsCfg()`, `observations = ObservationsCfg()`, `rewards = RewardsCfg()`, `terminations = TerminationsCfg()`, `events = EventCfg()`, `curriculum = CurriculumCfg()`.
4. Register the env:
   ```python
   gym.register(
       id="Isaac-MyTask-v0",
       entry_point="isaaclab.envs:ManagerBasedRLEnv",
       kwargs={"env_cfg_entry_point": MyTaskCfg},
   )
   ```

### Part B — Fill in the managers

5. `ActionsCfg`: a `JointPositionActionCfg` or `JointEffortActionCfg` on your actuated joints with a sensible scale (e.g. `scale=0.5`).
6. `ObservationsCfg`: at minimum:
   - Joint positions (relative to default).
   - Joint velocities.
   - Target pose relative to end-effector (reach) or cube pose relative to end-effector (lift).
   - Last action.
   Concatenate into a single `policy` group. Return raw tensors — no Python side effects.
7. `RewardsCfg`:
   - A distance-to-target term, scaled.
   - An action-rate penalty (penalise `||a_t - a_{t-1}||^2` to encourage smoothness).
   - An alive bonus.
   - Any task-specific sub-reward.
8. `TerminationsCfg`:
   - `time_out` after `episode_length_s`.
   - For reach: terminate on robot self-collision or on reaching a tight distance threshold.
9. `EventCfg`:
   - On `reset`: randomise joint positions within ± 10 % of nominal (the sim-to-real cue from mod-105 ch. domain randomisation).
   - On `reset`: randomise target pose within a reachable workspace box.
10. `CurriculumCfg`: optional — start with an empty curriculum, add difficulty scheduling as a stretch goal.

### Part C — Training run

11. Pick an RL backend; the smallest-friction option is `rsl_rl` with the stock PPO. The Isaac Lab repo ships `scripts/reinforcement_learning/rsl_rl/train.py` — use it unmodified; your env registration and config are the delta.
12. Train for ~5 minutes on a workstation GPU with `num_envs=4096`; smaller GPUs may need `num_envs=1024`.
13. Log:
    - `rollout/ep_rew_mean` over training.
    - `rollout/ep_len_mean`.
    - Policy throughput (steps/s).
14. Save the final checkpoint under `logs/rsl_rl/my_task/<timestamp>/model.pt`.

### Part D — Evaluation and Gazebo round-trip

15. Run the stock `scripts/reinforcement_learning/rsl_rl/play.py --task Isaac-MyTask-v0 --num_envs 32 --headless` against your checkpoint. Verify the policy succeeds > 80 % of episodes.
16. Export the policy to TorchScript (`torch.jit.script` or `torch.jit.trace` on a representative observation) and save alongside the checkpoint.
17. Author a thin `rclpy` evaluator node (`my_isaaclab_task/eval_in_gazebo.py`) that:
    - Loads the TorchScript policy.
    - Subscribes to `/joint_states` and the task-specific state topics in Gazebo.
    - Publishes joint commands to `joint_trajectory_controller` on `FollowJointTrajectory`.
    - Reports success rate over 20 Gazebo episodes.
18. Write up the gap between Isaac Lab eval success and Gazebo eval success in a `REPORT.md`.

## Requirements

- The env registers and launches; `Isaac-MyTask-v0` is listed by `scripts/environments/list_envs.py`.
- A training run completes on your workstation in under 15 minutes and produces a checkpoint whose `ep_rew_mean` monotonically increases over the first 100 epochs.
- `play.py` succeeds > 80 % of episodes on the final checkpoint.
- The TorchScript export loads cleanly in a plain PyTorch process (no Isaac Lab imports needed at inference time).
- `eval_in_gazebo.py` runs end-to-end and the Gazebo success-rate / Isaac-Lab success-rate delta is captured in the report.
- The config files are documented (inline comments on every non-default value); the `REPORT.md` cites each reward term's intent and the sim-to-real gap.

## Starter guidance

- **Start from a shipped Isaac Lab task** (e.g. `Isaac-Reach-Franka-v0`) and transplant the Managers one at a time into your task. Do **not** start from blank files.
- Keep `num_envs` low (256–1024) during debugging; crank it up only when the env runs clean.
- The number-one Isaac Lab gotcha is Python side effects inside `observations` / `rewards` — anything that is not a tensor op kills throughput. Use `torch.where`, `torch.linalg.norm`, `tensor_utils.quat_mul`, etc.
- Set deterministic seeds via the env config (`seed=42`) and verify reproducibility across a short training run.
- For the Gazebo round-trip, downsample the observation rate to the simulator's `joint_states` rate and clamp the policy output to the controller's velocity / effort limits.
- If `play.py` succeeds in sim and fails in Gazebo, suspect four things first: (1) joint-ordering mismatch between Isaac Sim and Gazebo, (2) action-space scaling drift, (3) observation normalisation applied in training but not in eval, (4) controller gain mismatch making the Gazebo `joint_trajectory_controller` slower than the Isaac Sim drive.

## Acceptance criteria

- [ ] `Isaac-MyTask-v0` registers and is listable.
- [ ] Training run completes and produces a monotonic reward curve in the first 100 epochs.
- [ ] Final policy passes > 80 % in `play.py`.
- [ ] TorchScript export loads in a stock `python -c "import torch; m = torch.jit.load(...)"`.
- [ ] `eval_in_gazebo.py` runs 20 episodes and reports a success rate.
- [ ] `REPORT.md` includes reward-term rationale, training curves, Isaac-Lab eval rate, Gazebo eval rate, and a paragraph on where the sim-to-sim gap comes from.

## Stretch goals

- **Domain randomisation sweep.** Randomise mass, friction, controller damping, and sensor noise in `EventCfg` and sweep the sweep range in three steps. Report how the Isaac-Lab / Gazebo gap narrows (or widens).
- **`DirectRLEnv` port.** Re-author the same task in the direct API (`DirectRLEnv`) and compare throughput against the manager-based version.
- **Vision observation.** Add a camera observation (`UsdGeomCamera` + RTX render) to the obs space; confirm throughput still exceeds 10k steps/s on your GPU.
- **Distributed training.** Launch the training with `torchrun --nproc_per_node=2` and verify linear scaling; coordinate with `ai-infra-ml-platform` on the container / job spec from chapter 06.
- **ROS 2 bridge during training.** Keep Isaac Sim's ROS 2 bridge active during a slow-sim rollout and verify the perception stack of mod-103 sees expected sensor streams — handy for perception-in-the-loop debugging.
