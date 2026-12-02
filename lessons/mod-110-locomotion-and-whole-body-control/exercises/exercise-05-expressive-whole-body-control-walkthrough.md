# exercise-05: Expressive Whole-Body Control Walkthrough

**Estimated effort:** 2.5 hours

## Objective

Walk through the **Expressive Whole-Body Control (EWBC)** composition from chapter 04 at the interface level, and prototype the whole-body-controller ↔ upper-body-policy stack a real humanoid deployment uses.

By the end you have:

1. A working EWBC-shaped whole-body policy — trained with a lower-body reference and a decoupled upper-body command path (or loaded from a published checkpoint).
2. A wired interface to a **mock upper-body policy** (either a mod-109 ACT / Diffusion policy stub or a scripted motion).
3. Measurements of the four interface-contract items from chapter 04 (action-space partitioning, rate matching, safety saturation, failure handover).
4. The chapter-07 four-axis report on the composed stack under both nominal and adversarial upper-body commands.

This exercise is **about composition**, not training from scratch. If training a full EWBC policy exceeds your compute budget, load a released EWBC checkpoint or scale down to a short training run; the exercise's value is in the interface prototyping.

## Prerequisites

- Chapter 04 (EWBC section).
- Chapter 05 (hybrid-architecture background — informs the saturation + handover design).
- Chapter 07 (reporting standard).
- Mod-109 (manipulation) for the upper-body policy context.
- Linux + GPU as per earlier exercises.
- Isaac Lab or MuJoCo + a humanoid URDF (Unitree H1 preferred; the chapter-06 benchmark alignment matters).
- Wandb project `robotics-ml-mod-110-ex05`.

## Problem statement

### Part A — Obtain or train an EWBC-shaped policy

You have three options; pick one:

1. **Load a published EWBC checkpoint** on a supported humanoid. Document the checkpoint's source and version.
2. **Train a short EWBC-style policy** — a whole-body policy that tracks a lower-body reference motion and accepts a decoupled upper-body command. Train for a reduced budget (~500M env steps) on a small motion subset.
3. **Simulate an EWBC-shaped policy** — if neither of the above is feasible, build a scripted stand-in: a whole-body QP (chapter 05) with a lower-body reference and an upper-body command-pass-through. This is less interesting but usable for the interface work.

Produce `policy-source.md` describing which option and why.

### Part B — Wire a mock upper-body policy

Build a mock upper-body policy that emits arm-pose commands at a configurable rate:

```python
class MockUpperBody:
    def __init__(self, mode, rate_hz):
        self.mode = mode      # one of: "idle", "wave", "reach_forward", "adversarial"
        self.rate = rate_hz   # one of: 10, 20, 50

    def get_command(self, t):
        # return a target arm pose (shoulder_pitch, shoulder_roll, elbow, wrist, ...)
        if self.mode == "idle":    return default_arm_pose()
        if self.mode == "wave":    return wave_arm_pose(t)
        if self.mode == "reach_forward": return reach_pose(t)
        if self.mode == "adversarial":   return full_extension_pose(t)
```

The modes exercise the four interface-contract axes.

### Part C — Measure the interface contract

For each `(mode, rate) ∈ {idle, wave, reach_forward, adversarial} × {10, 20, 50}` run a 60-second simulated episode and record:

1. **Action-space partitioning.** Does the whole-body controller override any upper-body DoF? Log every override event.
2. **Rate matching.** When the upper-body policy runs slower than the whole-body controller, does the interpolation work? Log the arm-command velocity profile at the whole-body-controller rate.
3. **Safety saturation.** For `adversarial` mode, measure how often the whole-body controller saturates the upper-body command. Log the saturation events with magnitudes.
4. **Failure handover.** Drive the humanoid toward a fall (adversarial mode at 10 Hz + a push). Verify the whole-body controller overrides the upper-body command to a recovery pose and the upper-body policy observes the override.

Produce `interface-measurements.md` with the 12 (mode × rate) cells + interpretation.

### Part D — Four-axis report under upper-body variation

Run the chapter-07 four-axis report in each of three regimes:

- **Nominal:** upper-body `idle`, 20 Hz.
- **Working:** upper-body `wave + reach_forward` mixture at 20 Hz.
- **Adversarial:** upper-body `adversarial` at 10 Hz (mimics a VLA policy commanding a reach at full extension).

Produce `four-axis-under-upper-body.md` with three reports side-by-side.

### Part E — Defend the interface contract for production

In `interface-contract-production.md`, write the chapter-08 standard's interface contract for this humanoid + EWBC policy + VLA / manipulation upper body:

- Action-space partition spec.
- Rate-matching interpolation rule.
- Saturation limits (per joint, as a fraction of joint range).
- Failure-handover protocol.
- The latency budget between upper-body command arrival and whole-body-controller consumption.

### Part F — Rehearse the defence

In `rehearsal.md`, write 5 Q&A pairs you would use to defend the composed stack at design review:

- "What happens if the VLA commands full arm extension while the humanoid is on a 10° slope?"
- "Why do you interpolate arm commands rather than hold-last?"
- "If the upper-body policy fails (NaN output, long stall), how does the whole-body controller behave?"
- "The EWBC paper reports success on motions near the training distribution — what is your out-of-distribution envelope?"
- "Why not drive both the upper and lower body with one VLA policy?"

## Requirements

- EWBC-shaped policy obtained (via one of the three Part A options); `policy-source.md` documents which.
- Mock upper-body policy with four modes and three rates.
- `interface-measurements.md` covers 12 (mode × rate) cells.
- `four-axis-under-upper-body.md` reports under three upper-body regimes.
- `interface-contract-production.md` is a chapter-08-grade spec.
- `rehearsal.md` has 5 substantive Q&A pairs.

## Starter guidance

- **The interpolation between upper-body command arrivals** is the subtle part. Linear interpolation on joint positions is the default; quaternion-SLERP for orientation targets. Document the choice.
- **Saturation** is a bounded-magnitude projection — if the upper-body policy commands joint positions outside the humanoid's balance envelope, project onto the envelope boundary. The envelope can be approximated as "upper-body CoM offset from base < X cm".
- **Failure handover** needs a **recovery arm pose** — arms-out is the standard "inertia management" pose. The whole-body controller overrides when its stability margin (chapter 07) drops below a threshold.
- **An adversarial upper-body policy** is what a mod-108 VLA will produce at out-of-distribution commands. Testing against it is not pessimism — it is the production case.
- **Rate matching failure** typically manifests as **arm-command jitter at the LCM-rate** — easily visible in a velocity plot.
- **Four-axis report on composed stacks** requires a stable lower-body reference. Use a slow walk at the training-distribution centre as the default reference.

## Acceptance criteria

- [ ] EWBC-shaped policy obtained; source documented.
- [ ] Mock upper-body policy operational with four modes × three rates.
- [ ] `interface-measurements.md` reports all 12 cells.
- [ ] `four-axis-under-upper-body.md` reports under three upper-body regimes.
- [ ] `interface-contract-production.md` is a chapter-08-grade interface spec.
- [ ] `rehearsal.md` has 5 Q&A pairs.

## Stretch goals

- **Compose with a real mod-109 policy** — swap the mock upper-body for an ACT / Diffusion-Policy / VLA checkpoint from mod-109. Measure the interface contract and the four-axis report with the real policy's behavioural distribution.
- **Measure sim-to-sim gap** — run the composed stack on HumanoidBench and on LocoMuJoCo's humanoid. Compare.
- **Add a residual over the EWBC policy** (chapter 05 composition 2) — measure whether the residual reduces saturation events or improves stability margin.
- **Author the chapter-08 standard entry** for the composed stack (EWBC + mod-109 upper-body) — pin per-platform thresholds + interface contract + known failure modes.
- **OmniH2O swap** — if an OmniH2O checkpoint is available, swap it in for the EWBC and compare. Does OmniH2O's universal-retargeting training generalise better to your humanoid?
- **Teleoperation mode** — hook a VR headset or a simple keyboard+mouse interface into the upper-body command path. Pilot the humanoid live. This is the H2O/OmniH2O teleoperation use case from chapter 04.
