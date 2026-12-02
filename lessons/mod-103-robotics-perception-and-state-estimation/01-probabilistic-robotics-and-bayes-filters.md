# Probabilistic Robotics and the Recursive Bayes Filter

## Motivation

Mod-102 handed you a controller that consumes a state `x` — a joint configuration, a floating-base pose, a Cartesian end-effector pose — and produces a torque or a velocity command. That controller assumes `x` is *known*. On a real robot it is not. Encoders drift. The camera gives pixels, not poses. The IMU integrates its own bias into any motion you integrate from it. LiDAR returns a point cloud that is consistent with thousands of plausible poses. The state is a **belief** — a probability distribution over all configurations consistent with every noisy measurement the robot has seen so far — and the engineering job of this module is to maintain that belief in real time.

This chapter opens the probabilistic-robotics layer of the curriculum. The next chapter picks up the three concrete recursive filters — EKF, UKF, particle filter — that every working-depth state estimator builds on; chapters 03–04 pick up the SLAM systems (ORB-SLAM3, Kimera, Cartographer, RTAB-Map) that do localisation *and* mapping at the same time; chapter 05 wires the multi-modal sensor stack to a shared clock; chapters 06–07 pin the contracts to the CV engineer upstream and the policy / controller downstream.

Read **Thrun, Burgard, Fox *Probabilistic Robotics*** chapters 1–4 in parallel with this chapter — it is the shared vocabulary of every author in the next four chapters and of every open-source estimator you will touch.

## Learning objectives

- Formulate robot state estimation as **recursive Bayesian inference**: prior, motion model (predict), observation model (update), posterior.
- Write out the **motion model** `p(xₜ | xₜ₋₁, uₜ)` and the **measurement model** `p(zₜ | xₜ)` for a mobile base, a wheeled robot, a quadruped's floating base, and a manipulator's end-effector.
- Identify where the **Markov assumption** holds, where it breaks, and what the engineering consequences are — pre-integrated IMU factors, out-of-order sensor messages, and delayed measurements (mod-103 chapter 05 opens this engineering depth).
- State and apply the **Bayes-filter algorithm** as pseudocode, and know why every downstream filter (EKF, UKF, PF, Rao-Blackwellised PF, iSAM2 / GTSAM factor-graph smoother) is a specific *representation* of the same recursion.
- Distinguish **filtering** (posterior over `xₜ` only) from **smoothing** (posterior over `x₀:ₜ`), and know when a SLAM backend needs one vs. the other.

## Reading pointers

- Thrun, Burgard, Fox. *Probabilistic Robotics* chapters 1–2 (introduction, recursive state estimation), chapter 4.1 (Bayes filter), chapter 5 (motion models — velocity motion, odometry motion), chapter 6 (measurement models — range finders, feature-based measurements).
- Barfoot. *State Estimation for Robotics* chapters 2–3 (probability refresher + batch and recursive estimation on Lie groups). Cambridge, 2017 — free PDF on Barfoot's site.
- Dellaert, Kaess. *Factor Graphs for Robot Perception* (Foundations and Trends in Robotics 6:1-2, 2017). The factor-graph view of the same recursion — essential for chapter 03.

## Core concepts

### The state, the control, the observation

A time-indexed state-space model is the common language:

- `xₜ ∈ ℝⁿ` or `xₜ ∈ SE(3)` — the state at step `t`. For a differential-drive base it may be `(x, y, θ)`. For a quadruped's floating base it is `(p, q, v, ω) ∈ SE(3) × ℝ⁶` plus IMU biases. For a manipulator doing object pose estimation it is a joint-state concatenated with each tracked object's `SE(3)` pose.
- `uₜ` — the *control input* applied between `t-1` and `t`. On a mobile base this is `(v, ω)` commands; on a manipulator it is joint-torque commands; on a free-flying drone it is `(thrust, moment)`. When no proprioceptive control is available (e.g. we are tracking someone else's robot), `uₜ` is empty and the motion model becomes a pure prior.
- `zₜ` — the *measurement* received at step `t`. It may be dense (a LiDAR scan, a depth image), sparse (detected ArUco tags), or compound (RGB + IMU + joint encoders).
- `mₜ` — the *map*, which is a latent variable in SLAM and a known quantity in pure localisation.

The joint distribution is:

```
p(x₀:ₜ, z₁:ₜ | u₁:ₜ, m) = p(x₀) · Π_{k=1..t} p(xₖ | xₖ₋₁, uₖ) · p(zₖ | xₖ, m)
```

Two conditional densities carry the engineering content:

- **Motion model** `p(xₜ | xₜ₋₁, uₜ)` — the probability that applying `uₜ` from `xₜ₋₁` lands you at `xₜ`. On a differential-drive base this is a noisy forward Euler step with additive Gaussian noise on translational and rotational odometry (Thrun ch. 5); on a floating-base legged robot with IMU this is the **pre-integrated IMU factor** of Forster et al. (chapter 03); on a factory arm it is the forward-kinematics map on top of a joint-encoder noise model.
- **Measurement model** `p(zₜ | xₜ, m)` — the probability of observing `zₜ` from state `xₜ` with map `m`. For a LiDAR this is a beam model (Thrun ch. 6.3) or a likelihood-field model (ch. 6.4). For a monocular camera observing landmarks this is the re-projection of 3D points through the intrinsics plus pixel noise. For an IMU this is the specific-force / angular-velocity model minus a bias plus Gaussian noise.

These two models — and nothing else — define the estimation problem. Chapter 2 of *Probabilistic Robotics* spends 30 pages making this point; it is worth reading end-to-end.

### The Markov assumption

The Bayes filter is derived under two assumptions:

1. **Markov state.** Given `xₜ`, the next state `xₜ₊₁` is independent of all history before `t`, and the observation `zₜ` is independent of all history and all future states: `p(zₜ | x₀:ₜ, z₁:ₜ₋₁, u₁:ₜ) = p(zₜ | xₜ)`.
2. **Independent measurement noise.** Each observation's noise is conditionally independent of all other observations given the state trajectory.

These assumptions do not hold on a real robot *as literally stated*. Three concrete ways they break:

- **IMU integration** is not Markov in pose alone — the IMU bias is part of the state. Fix: augment `x` with bias terms.
- **Un-modelled wheel slip** correlates one odometry reading with the next. Fix: inflate the motion-model noise term (Thrun ch. 5 uses a six-parameter noise model) or move to a factor-graph smoother that can re-linearise history when new evidence contradicts it.
- **Delayed or out-of-order sensors** — the GPS arrives 100 ms late, the vision update arrives 60 ms late — look non-Markov relative to a naïve wall-clock-ordered filter. Fix: back-propagate with time-aligned fusion (chapter 05) or run a fixed-lag smoother.

Chapter 05 opens the engineering of these fixes; this chapter is about recognising them in the math.

### The recursive Bayes-filter algorithm

The posterior over the current state, called the **belief** `bel(xₜ) := p(xₜ | z₁:ₜ, u₁:ₜ)`, obeys the two-step recursion:

```
# Predict — propagate the belief through the motion model
bar_bel(xₜ) = ∫ p(xₜ | xₜ₋₁, uₜ) · bel(xₜ₋₁) · dxₜ₋₁

# Update — correct with the new measurement
bel(xₜ) = η · p(zₜ | xₜ) · bar_bel(xₜ)
```

where `η` is the normalising constant. Every working-depth estimator in the next three chapters is a specific choice of how to represent `bel` and how to approximate these two operations:

| Filter | Representation of `bel(xₜ)` | Predict | Update | When to reach for it |
| --- | --- | --- | --- | --- |
| Kalman filter (KF) | Gaussian `𝒩(μ, Σ)` | Linear propagation | Linear-Gaussian correction | Linear system with Gaussian noise (rare — mostly a teaching tool) |
| Extended KF (EKF) | Gaussian `𝒩(μ, Σ)` | First-order Taylor linearisation of `f(x, u)` | First-order linearisation of `h(x)` | Mildly non-linear systems with small covariance; the workhorse for GPS / IMU / odometry fusion on wheeled robots and drones |
| Unscented KF (UKF) | Gaussian represented by sigma points | Unscented transform of `f` | Unscented transform of `h` | Moderately non-linear systems where Jacobians are inconvenient or inaccurate |
| Particle filter (PF) | Weighted sample set `{(xᵢ, wᵢ)}` | Sample from `p(xₜ | xₜ₋₁, uₜ)` | Reweight by `p(zₜ | xₜ)` | Highly multimodal beliefs — global localisation (AMCL), occlusion-heavy object tracking |
| Factor-graph smoother (iSAM2) | MAP estimate over `x₀:ₜ` with marginal covariance | Linearised factor insertion | QR update / variable re-ordering | Modern SLAM / VIO back-ends; a smoother, not a filter, but reads the same models |

Chapter 02 opens the EKF / UKF / PF engineering; chapter 03 opens the factor-graph view.

### Motion models you will implement

**Velocity motion model (Thrun ch. 5.3)** — control is `uₜ = (v, ω)` from a velocity command. Propagate on `SE(2)`:

```
if |ω| > ε:
    θ' = θ + ω·Δt
    x' = x - (v/ω)·sin(θ) + (v/ω)·sin(θ')
    y' = y + (v/ω)·cos(θ) - (v/ω)·cos(θ')
else:
    x' = x + v·cos(θ)·Δt
    y' = y + v·sin(θ)·Δt
    θ' = θ
```

Add Gaussian noise on `(v, ω)` with a diagonal that scales with the commanded magnitudes (`σ_v² = α₁·v² + α₂·ω²`, etc. — the full six-parameter form is in Thrun eq. 5.10). That is literally all `nav2`'s DWB controller assumes about the base.

**Odometry motion model (Thrun ch. 5.4)** — control is a wheel-odometry delta `(δ_rot1, δ_trans, δ_rot2)` between two timestamps:

```
θ_bar = θ + δ_rot1
x' = x + δ_trans · cos(θ_bar)
y' = y + δ_trans · sin(θ_bar)
θ' = θ_bar + δ_rot2
```

Noise is additive on each of the three decomposed steps. This is the canonical model AMCL uses on a differential-drive base.

**IMU pre-integration (Forster et al., RSS 2015, T-RO 2017)** — for VIO and legged-robot state estimation the IMU runs at 200–1000 Hz, and you *cannot* re-integrate it from scratch every time you re-linearise. The pre-integrated factor lumps IMU samples between two camera frames into a single relative-motion constraint that can be re-linearised without re-integrating raw IMU data. Chapter 03 picks this up.

### Measurement models you will implement

**Range-finder beam model (Thrun ch. 6.3)** — each LiDAR beam is a mixture of (correct hit on an obstacle, random obstruction, max-range failure, uniform background noise). The mixture weights are learned on logged data by EM. Accurate but slow.

**Likelihood-field model (Thrun ch. 6.4)** — pre-compute a distance transform of the occupancy map; score each beam endpoint against the distance transform. Much faster than the beam model and is what AMCL ships by default.

**Feature-based measurement (Thrun ch. 6.6)** — the sensor extracts features (ArUco tags, re-projected visual landmarks, April-tags, LiDAR corner features in the LOAM family). The measurement model is the predicted feature position (and / or descriptor) given the state and map, with Gaussian noise in sensor coordinates.

**Visual re-projection** — a 3D landmark `p_w ∈ ℝ³` seen from a pinhole camera with intrinsics `K`, pose `T_wc`, and distortion `d` predicts a pixel `ẑ = π(K, T_cw · p_w; d)` with isotropic (or heteroscedastic) Gaussian pixel noise. Every structure-from-motion and VIO measurement model in chapter 03 starts here.

### Filtering vs. smoothing

**Filtering** returns `p(xₜ | z₁:ₜ, u₁:ₜ)` — the posterior over the *current* state only. Delivers an output at every step in bounded time.

**Smoothing** returns `p(x₀:ₜ | z₁:ₜ, u₁:ₜ)` — the posterior over the *entire trajectory*. Lets you re-linearise history when new evidence arrives, which is essential for loop closure in SLAM: observing a landmark you saw 30 seconds ago is *useless* to a filter (the earlier state has already been marginalised out) but dramatically tightens a smoother's estimate.

Rule of thumb engineering choice:

- Pure *localisation* with a known map → filter (EKF or AMCL particle filter).
- *SLAM* with loop closure → smoother (GTSAM / iSAM2 / Ceres pose-graph backend).
- *Real-time control input* for a legged / humanoid robot → filter on a **fixed-lag smoother window** (the past 1–2 s) that behaves like a smoother for loop closure but a filter for latency. VINS-Mono, OKVIS, Kimera-VIO, ORB-SLAM3's local bundle adjustment all sit here.

Chapter 03 re-opens this in the SLAM context.

## Concrete example — a 1-D Bayes filter end-to-end

Below is a histogram-filter sanity check on a 1-D corridor, used to make the predict / update recursion feel concrete. The engineer should be able to read and write this in sleep.

```python
import numpy as np

# World: 1-D corridor of length 20, discretised into 20 cells.
# Three doors are at cells 3, 10, 16 (observed as z=1); rest observe z=0.
world = np.zeros(20, dtype=int); world[[3, 10, 16]] = 1

def motion_update(bel, u, p_exact=0.8, p_overshoot=0.1, p_undershoot=0.1):
    """Convolve the belief with a noisy ±1 step motion model."""
    n = len(bel); out = np.zeros_like(bel)
    for i in range(n):
        out[(i + u) % n]            += p_exact      * bel[i]
        out[(i + u + 1) % n]        += p_overshoot  * bel[i]
        out[(i + u - 1) % n]        += p_undershoot * bel[i]
    return out

def measurement_update(bel, z, p_hit=0.9, p_miss=0.2):
    """Multiply by the measurement likelihood and renormalise."""
    like = np.where(world == z, p_hit, p_miss)
    out = bel * like
    return out / out.sum()

# Start with uniform prior over all 20 cells.
bel = np.ones(20) / 20

# Run three steps with controls u=[1,1,1] and measurements z=[1,0,1].
for u, z in [(1, 1), (1, 0), (1, 1)]:
    bel = motion_update(bel, u)
    bel = measurement_update(bel, z)
print(bel.argmax(), bel.max())
```

Four things are worth internalising:

1. **Predict is a convolution; update is a Hadamard product.** This is literally all the Bayes filter is in the discrete case. The Gaussian case replaces the convolution with a summed covariance and the Hadamard product with a Kalman gain.
2. **Normalising after `measurement_update`** is where `η` lives. Chapter 02's EKF re-derives this `η` implicitly in the Kalman-gain formula.
3. **The initial prior matters.** A uniform prior encodes "I don't know where I am" and is why AMCL ships a *global* localisation mode. A tight Gaussian prior encodes "I was here, then I moved a known amount" and is why an EKF often tracks but cannot recover from the kidnapped-robot problem.
4. **The discretisation bites hard in higher dimensions.** A 3-D pose grid at 1 cm / 1° resolution over a 10×10×2 m room is 10⁹ cells — the particle filter (chapter 02) is literally the trick of replacing this grid with a sample set drawn from the posterior.

## Factor-graph view

The recursion above has a second life as a **factor graph** — a bipartite graph of variable nodes (states `xₜ` and map points) and factor nodes (motion-model priors, measurement likelihoods, IMU pre-integrated factors, loop-closure constraints). Every node contributes a term to the negative log-posterior; the MAP estimate minimises the sum:

```
x̂ = argmin Σ_motion ‖f(xₜ₋₁, uₜ) − xₜ‖_{Σ_mot}² + Σ_meas ‖h(xₜ) − zₜ‖_{Σ_meas}² + Σ_prior ‖xₜ − μ_prior‖_{Σ_prior}²
```

Three points to carry into chapter 03:

- **EKF ≡ fixed-lag smoother with one state.** The Kalman update is literally the Gauss-Newton solve of the factor graph collapsed to the current `xₜ`.
- **GTSAM / Ceres build the full graph** and solve it with sparse Gauss-Newton or Levenberg-Marquardt. iSAM2 (Kaess et al. 2012) incrementally re-solves as factors arrive, re-linearising only variables whose linearisation point drifted past a threshold.
- **Loop closure is a single new factor** — a measurement-model factor connecting two non-adjacent states — that radically changes which linearisations need to be refreshed. This is why factor-graph SLAM wins on long trajectories.

Dellaert & Kaess's *Factor Graphs for Robot Perception* is the single reference the engineer should read once end-to-end; chapter 03 cites it in anger.

## Common bugs the engineer debugs quarterly

- **Time-indexed state with wall-clock-indexed measurements.** If `zₜ` arrives tagged with a wall-clock timestamp but the filter is stepping at a different rate, the measurement must be re-associated with the correct `xₜ` or back-propagated. Chapter 05 opens this.
- **Angles that wrap.** `θ` and `θ + 2π` are the same state but a naïve filter averages them and produces nonsense. Fix: subtract heading estimates on the manifold (angle-wrap to `(-π, π]`) or move the state to a 2-vector `(cos θ, sin θ)` or, for 3-D rotations, a quaternion / rotation matrix with Lie-algebra updates. Barfoot ch. 7 and chapter 03 expand this.
- **Noise covariance that is the identity scaled by "a reasonable number".** A filter's output quality is *dominated* by the covariance tuning. The engineer should log residuals and verify the Normalised Innovation Squared (NIS) sits inside the χ² confidence band expected by the measurement dimension; chapter 02 picks this up as the EKF consistency check.
- **Markov violation from a correlated sensor.** A visual-odometry step that re-uses features from the last frame is *not* an independent measurement of this frame's pose. Fix: either collapse the correlated sub-sequence into a single factor (IMU pre-integration pattern) or model the correlation explicitly (e.g., stochastic cloning in MSCKF).
- **Mixing representations.** Quaternion `wxyz` vs. `xyzw`, rotation-matrix row-major vs. column-major, Jacobian in body vs. world frame. Mod-102 ch. 01 opened this debug vocabulary; every filter in chapter 02 re-triggers it.

## Summary

- Robot state estimation is **recursive Bayesian inference** over a hidden state, with a motion model `p(xₜ | xₜ₋₁, uₜ)` and a measurement model `p(zₜ | xₜ, m)`.
- The Bayes filter is a two-step recursion — **predict** (propagate through motion model), **update** (correct with measurement likelihood) — and every working-depth estimator (KF, EKF, UKF, PF, iSAM2) is a representation choice for the belief.
- The **Markov assumption** is the mathematical spine; in practice we patch its three violations (integrated biases, correlated noise, delayed sensors) with state augmentation, IMU pre-integration, and fixed-lag smoothing.
- **Filtering** returns the posterior over the current state; **smoothing** returns the posterior over the whole trajectory. SLAM backends need smoothing to exploit loop closure.
- The **factor-graph** view is the smoother's data structure and the connective tissue to chapter 03's VIO backends.

Chapter 02 picks up the three canonical recursive filters — EKF, UKF, particle filter — and the consistency checks that distinguish a working filter from a plausible-looking but silently diverging one.
