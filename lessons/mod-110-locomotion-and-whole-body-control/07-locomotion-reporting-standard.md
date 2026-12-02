# The Locomotion and Whole-Body-Control Reporting Standard — Energy, Stability, Disturbance, Terrain

## Motivation

A policy that walked in a demo video is not a promotable policy. A policy with a HumanoidBench score of 1200 is not a promotable policy either — the score alone does not tell the reviewer whether the policy is energy-efficient enough for a 30-minute battery, whether it recovers from a 20 N·s push, whether its reduced-order model has adequate margin, or what the terrain envelope is. Chapter 06 wrote the **benchmark** half of the story; this chapter writes the **reporting** half the organisation adopts on top of those benchmarks.

The four axes — **energy efficiency, stability margins, disturbance rejection, terrain diversity** — are not a complete list of everything a locomotion policy must demonstrate, but they are the four a design review has the vocabulary to interrogate. Below each axis is the metric, the measurement protocol, the pass/fail threshold language, and the common pitfalls.

## Learning objectives

- Define and measure **cost of transport (CoT)** and related energy-efficiency metrics.
- Define and measure **stability margins** — the reduced-order-model-based stability arguments the controls community uses, specialised to the deployed policy.
- Define and measure **disturbance rejection** — the impulse spectrum protocol that turns "survives a push" into a certifiable number.
- Define and measure **terrain diversity coverage** — the terrain-class envelope the policy is certified on, with statistical rigour.
- Author the **locomotion report** the organisation adopts: a one-page-per-policy summary with all four axes, explicit confidence intervals, and the sim-to-real gap.

## Axis 1 — Energy efficiency

### Primary metric: Cost of Transport (CoT)

The canonical energy-efficiency metric for a locomotion policy. Dimensionless; lower is better.

```
  CoT = P_mech / (m * g * v)
```

Where `P_mech` is the mechanical power at the joints (sum over joints of `max(0, τ_i * q̇_i)` — positive work only, as a battery-energy approximation), `m` is the total mass, `g = 9.81 m/s²`, and `v` is the forward speed.

**Reference ranges** (treat as order-of-magnitude anchors; precise numbers vary by platform and reference):

| Platform class | CoT typical range |
|---|---|
| Humans | ~0.2 |
| Quadrupeds on moderate terrain | 0.5 – 2.0 |
| Bipeds, SEA (Cassie-class) | 0.6 – 1.5 |
| Bipeds, QDD (Berkeley Humanoid class) | 1.0 – 3.0 |
| Full humanoids with upper body | 1.0 – 3.0 |

Policies trained with aggressive reward shaping often report high CoT (2–5× human). The engineering question: is the CoT compatible with the deployment's battery and thermal envelope?

### Secondary metric: electrical power

CoT is a *mechanical* metric. The battery sees **electrical power** including motor-copper losses, gearbox losses, and electronics overhead. Deployment-honest energy reporting adds:

```
  P_elec = Σ_i I²_i R_i + P_mech / η_drive + P_electronics_baseline
```

Where `I_i` is the per-joint current, `R_i` the winding resistance, `η_drive` the drive efficiency. For a hardware-deployed policy, the electrical power is what determines runtime; report both.

### Measurement protocol

- Measure over at least **30 s** of nominal operation at the target velocity (or the task duration if shorter).
- Record **per-joint torque and velocity** at the sim/control rate; integrate.
- Report **mean CoT and 95% CI across trials**.
- Report CoT at **multiple velocities** — a policy may be efficient at 1 m/s and wasteful at 2 m/s.

### Common pitfalls

- **"Our CoT is 0.3; the hardware's measured CoT is 1.5."** The sim model misses friction / electrical losses / gearbox losses. Chapter 05's actuator-ID step addresses most of the gap; expect a sim-to-real CoT gap of 1.5–3× regardless.
- **"We trained with action-rate penalty and CoT dropped."** Correct — action-rate penalty is a soft regulariser on jerk, which correlates with wasted mechanical work. Keep the penalty; it is doing its job.
- **"CoT computed over the full episode including startup."** Startup spends a lot of energy settling into gait. Restrict CoT measurement to steady-state operation.

## Axis 2 — Stability margins

### The reduced-order-model argument

The controls community describes stability through **reduced-order models** — simplifications of the full dynamics for which Lyapunov-style arguments are tractable. For legged robots the canonical ones:

- **Linear Inverted Pendulum Model (LIPM).** Centre-of-mass motion as a pendulum of fixed height; captures saggital-plane walking.
- **Spring-Loaded Inverted Pendulum (SLIP).** CoM as a mass on a spring leg; captures running and hopping.
- **Centroidal Momentum Model.** CoM + angular momentum dynamics; captures whole-body humanoid balance.

Mod-102 is the deeper treatment; this section writes the reporting responsibility.

### Measurable stability margins

Three stability measurements a locomotion report must include:

1. **Zero-Moment Point (ZMP) margin.** For a polygon-based support, the distance from the ZMP (or Centre-of-Pressure) to the nearest edge of the support polygon. Reported in metres; positive = inside polygon.
2. **Capture-point margin.** For a biped / humanoid, the distance from the capture point (CP = CoM projected forward by `v_CoM * sqrt(h/g)`) to the nearest polygon edge. Reported in metres.
3. **Divergent-component-of-motion (DCM) margin.** The LIPM-based "how much CoM velocity can I accommodate before the CP leaves the polygon" measure. Reported in metres.

A learned policy does **not** have an explicit stability argument like a model-based controller does, but it does have **measurable margins** during operation. Report the **minimum margin** over a representative episode set.

### Measurement protocol

- Run **50 trials per task** over the full task distribution (including perturbations).
- At each timestep compute ZMP, capture point, DCM.
- Report the **5th percentile margin** per trial (not the mean — the tail is what matters).
- Report the **worst-case margin** across trials.

### Pass criteria

For a production biped / humanoid, a reasonable production bar:

- **5th-percentile ZMP margin > 2 cm** during nominal operation.
- **5th-percentile capture-point margin > 5 cm** during nominal operation.
- **Worst-case DCM margin > 0 cm** (if DCM leaves the polygon the policy falls — the metric is whether it does).

For a quadruped:

- **5th-percentile ZMP margin > 5 cm** (wider polygon, higher bar is fine).

These numbers are platform-dependent; chapter 08's standard pins the per-platform thresholds for the organisation.

## Axis 3 — Disturbance rejection

### The impulse spectrum protocol

A locomotion policy's disturbance rejection is reported as the **impulse spectrum** — a grid of (impulse magnitude × application direction × application point × task) with the policy's recovery rate measured.

Standardised impulse protocol:

- **Magnitude levels:** 5, 10, 20, 40 N·s (apply in a short 0.1-second pulse so N·s approximates impulse).
- **Directions:** ±x (saggital), ±y (lateral), ±z (vertical), and at 45° combinations — 8 directions minimum.
- **Application points:** base / pelvis (for all platforms), torso (for humanoids), individual limbs (for perturbation stress-testing).
- **Timing:** during stance phase, during swing phase — both, separately.
- **Repetitions:** 20 per (magnitude × direction × point × timing) tuple.

Recovery is defined as: **the policy regains nominal gait within N timesteps without a fall**. `N` is platform-specific; a reasonable default is 2 gait cycles (at 50 Hz, ~1–2 seconds).

### Reported metrics

- **Recovery rate** per (magnitude × direction × point × timing) cell.
- **Highest-magnitude impulse the policy survives at ≥ 90% recovery** per direction.
- **Time-to-fall** distribution for the cells where recovery fails (tail-latency information).

### Common pitfalls

- **"We applied the push only in the saggital plane."** The lateral plane is where bipeds and humanoids most often fail. The protocol must cover lateral.
- **"Impulse was applied only at the base."** Limbs can be perturbed too — a bumped foot mid-swing is a different disturbance from a base push. Include limb pushes.
- **"We only pushed during stance."** During swing, the policy has less control authority; perturbation during swing is the harder test.
- **"Our policy survives 20 N·s in sim but hardware fails at 5 N·s."** Sim contact model is stiffer than real; the policy over-relied on the sim's contact dynamics. Chapter 05's residual-over-MPC composition typically rescues this; pure RL recipes may need DR on contact compliance.

## Axis 4 — Terrain diversity

### The envelope definition

A locomotion policy is **certified on a terrain envelope** — the set of terrain classes it was trained on and demonstrably generalises over. The envelope is specified as:

- **Slopes:** range of pitch and roll angles.
- **Steps / stairs:** step heights, step depths, stair angles.
- **Gaps:** maximum gap length as a function of forward speed.
- **Compliance:** range of ground stiffness (rigid → mud-compliant).
- **Friction:** range of ground friction coefficients.
- **Rubble / unstructured:** characterised by the terrain-generator's seed distribution or by a scene-complexity score.

The envelope is a **region in a high-dimensional terrain-class space**, not a list. Expressing it as a region is the chapter's point.

### Measurement protocol

- Sample terrain configurations from the **in-envelope distribution**; measure task-success at each.
- Sample terrain configurations from a **one-step-outside** distribution (slightly outside each axis); measure degradation.
- Report **IQM success rate in-envelope** and **IQM success rate one-step-outside**.
- Report the **drop-off rate** per axis (slope drop-off, step-height drop-off, etc.).

### Reporting template

A one-page policy report must include a **terrain coverage table**:

| Axis | In-envelope range | One-step-outside | Success in-envelope | Success outside | Drop-off |
|---|---|---|---|---|---|
| Slope pitch | [-15°, +15°] | [-25°, +25°] | 92% | 61% | 31 pp |
| Step height | [0, 10 cm] | [0, 20 cm] | 89% | 42% | 47 pp |
| Gap length | [0, 20 cm] @ v=1 m/s | [0, 35 cm] | 85% | 18% | 67 pp |
| Ground friction μ | [0.5, 1.2] | [0.3, 1.5] | 93% | 78% | 15 pp |

The drop-off per axis is the organisation's **envelope hardness** measure. A policy with 70+ pp drop-off on an axis is strongly in-distribution-dependent on that axis and needs curriculum extension (chapter 02 / 03) before promotion.

## Composing the four axes into the report

The one-page per-policy report the organisation adopts:

```
Policy: our_humanoid_ewbc_v3
Platform: Unitree H1
Training substrate: Isaac Lab, 8192 envs, 2.5B steps
Training distribution: AMASS-feasibility-filtered (14,500 motions),
                       slopes [-10°, +10°], steps up to 8 cm, μ in [0.5, 1.2]
Sim-to-real gap documented: yes (see sim-to-real appendix)

AXIS 1 — ENERGY
  CoT at 1 m/s steady-state: 1.3 (95% CI [1.2, 1.5]), 20 trials
  CoT at 1.5 m/s:            1.8 (95% CI [1.6, 2.0])
  Electrical power at 1 m/s: 185 W mean, 240 W p95

AXIS 2 — STABILITY
  5th-percentile ZMP margin (walk):        3.2 cm
  5th-percentile CP margin (walk):         6.8 cm
  Worst-case DCM margin over 50 trials:    1.1 cm (no fall)

AXIS 3 — DISTURBANCE REJECTION
  Max saggital impulse @ 90% recovery:     22 N·s (base, stance)
  Max lateral impulse @ 90% recovery:      14 N·s (base, stance)
  Max saggital impulse @ 90% recovery:     11 N·s (base, swing)
  (full impulse spectrum in appendix)

AXIS 4 — TERRAIN COVERAGE
  In-envelope IQM success:    88% [84%, 92%]
  One-step-outside IQM:       62% [55%, 69%]
  Dominant drop-off axis:     step height (−47 pp outside)

BENCHMARK (from chapter 06)
  HumanoidBench primary suite: IQM 0.71 [0.67, 0.75]
  LocoMuJoCo humanoid:         IQM 0.64 [0.60, 0.68]
  Sim-to-sim gap documented:   HumanoidBench > LocoMuJoCo by ~10%,
                               attributed to actuator model difference

SEEDS: 5 training seeds; IQM + 95% bootstrap CI over all seeds
```

This is the format the organisation adopts; chapter 08's standard pins it.

## Common bugs in reporting

- **"The policy walks at 1 m/s; we are done."** Single-number reporting; the four-axis protocol requires more.
- **"CoT was measured including startup."** Exclude startup; measure steady-state.
- **"Disturbance rejection was tested in only saggital plane."** Lateral is where the policy fails; include it.
- **"We have one seed."** Chapter 07 discipline is 5 seeds minimum, IQM + bootstrap CI.
- **"Terrain coverage table lists in-envelope only."** Include one-step-outside; the drop-off is the information.
- **"ZMP margin is reported as a mean."** The 5th percentile is what matters; reporting the mean hides the tail.
- **"HumanoidBench and our Isaac Lab results both at 0.7 — in agreement."** Different substrates; the 0.7 is a coincidence, not corroboration. Do not claim corroboration from matching numbers on different substrates without investigating.

## Summary

- The locomotion / whole-body-control reporting standard is **four-axis**: energy efficiency (CoT, electrical power), stability margins (ZMP, capture point, DCM), disturbance rejection (impulse spectrum), terrain diversity (envelope + drop-off per axis).
- Each axis has a **measurement protocol** and a **reporting template**; the organisation's standard pins the protocols so results across teams are comparable.
- Reports are **per-policy** and include the chapter 06 benchmark scores, the sim-to-real / sim-to-sim gaps, and the seed-discipline (5 seeds, IQM, bootstrap CI).
- Deliverable: **one-page per-policy report** in the templated format.

Chapter 08 picks up the vertical boundaries — mod-111 for ISO 13482 and humanoid-in-public safety, the future `robotics-hardware-engineer` track for actuator / SEA / torque-control bringup — and writes the module standard the organisation adopts.
