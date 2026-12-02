# EKF, UKF, and Particle Filter at Engineering Depth

## Motivation

Chapter 01 framed state estimation as a recursive Bayes filter. This chapter picks up the three *concrete* representations the engineer ships: the **Extended Kalman Filter (EKF)** for small-covariance Gaussian beliefs, the **Unscented Kalman Filter (UKF)** when the non-linearity makes the Jacobian a liability, and the **particle filter (PF)** when the belief is multimodal and refuses to be summarised by a mean and covariance.

The engineering goal is not "know the formulas" — they are two pages in Thrun. The goal is to pick the right filter for a platform, implement it with the numerical-stability tricks that keep it alive on noisy real hardware, and debug it when its output disagrees with ground truth. The *same* filters recur under the hood in ROS 2's `robot_localization`, Nav2's AMCL, GTSAM's `ExtendedKalmanFilter`, every drone autopilot (PX4's EKF2, ArduPilot's EKF3), and the inner loop of every VIO backend you will meet in chapter 03.

## Learning objectives

- Implement an EKF from scratch for a floating-base robot fusing wheel odometry, IMU, and GPS / UWB; derive the Jacobians of `f` and `h` and understand *why* the first-order approximation sometimes diverges.
- Implement a UKF with the symmetric sigma-point scheme (Julier-Uhlmann); know the `α`, `β`, `κ` hyper-parameters and when to care.
- Implement a particle filter with importance sampling, systematic resampling, and low-variance resampling; understand *particle depletion* and how KLD-sampling fixes it.
- Run the **Normalised Innovation Squared (NIS)** and **Normalised Estimation Error Squared (NEES)** consistency checks on a filter to tell whether it is actually tracking or lying about its covariance.
- Pick a filter per platform (wheeled base, drone, legged robot, manipulator, moving-camera rig) with a one-paragraph justification and know which production system you would deploy (`robot_localization` EKF/UKF, Nav2 AMCL, custom GTSAM, `ekf-core`, `MSCKF` family).

## Reading pointers

- Thrun, Burgard, Fox *Probabilistic Robotics* chapter 3 (Gaussian filters — KF 3.2, EKF 3.3, UKF 3.4 (as "unscented KF"), information filter 3.5), chapter 4 (nonparametric filters — histogram 4.1, particle filter 4.3), chapters 7–8 (localisation — Markov 7, Monte Carlo 8), chapter 9 (occupancy-grid mapping).
- Simon J. Julier, Jeffrey K. Uhlmann. *Unscented filtering and nonlinear estimation*. Proceedings of the IEEE 92(3), 2004.
- Rudolph van der Merwe. *Sigma-point Kalman filters for probabilistic inference in dynamic state-space models*. PhD thesis, OGI, 2004. The canonical UKF reference the engineer should know exists.
- Dieter Fox. *KLD-sampling: Adaptive particle filters*. NeurIPS 2001. Why AMCL's particle count breathes with the belief entropy.
- Barfoot *State Estimation for Robotics* chapters 3–4 (Gaussian estimation, nonlinear non-Gaussian estimation).
- Y. Bar-Shalom, X. Rong Li, T. Kirubarajan. *Estimation with Applications to Tracking and Navigation*. Wiley, 2001. Chapter 5 for NIS / NEES consistency tests.

## Core concepts

### The Extended Kalman Filter

Assume the state transition and measurement functions are smooth and non-linear:

```
xₜ = f(xₜ₋₁, uₜ) + wₜ,          wₜ ∼ 𝒩(0, Q)
zₜ = h(xₜ)       + vₜ,          vₜ ∼ 𝒩(0, R)
```

The EKF represents the belief as `𝒩(μₜ, Σₜ)` and propagates it by **first-order Taylor linearisation** of `f` and `h` around the current mean.

```
# Predict
μ̄ₜ = f(μₜ₋₁, uₜ)
Fₜ = ∂f/∂x | (μₜ₋₁, uₜ)
Σ̄ₜ = Fₜ · Σₜ₋₁ · Fₜᵀ + Q

# Update
Hₜ = ∂h/∂x | μ̄ₜ
Sₜ = Hₜ · Σ̄ₜ · Hₜᵀ + R                 # innovation covariance
Kₜ = Σ̄ₜ · Hₜᵀ · Sₜ⁻¹                   # Kalman gain
yₜ = zₜ − h(μ̄ₜ)                        # innovation
μₜ = μ̄ₜ + Kₜ · yₜ
Σₜ = (I − Kₜ · Hₜ) · Σ̄ₜ               # standard form
Σₜ = (I − Kₜ · Hₜ) · Σ̄ₜ · (I − Kₜ · Hₜ)ᵀ + Kₜ · R · Kₜᵀ  # Joseph form, numerically stable
```

**Six things the engineer must internalise:**

1. **Always use the Joseph form of the covariance update** on hardware. The simpler `(I − KH)Σ̄` loses positive-definiteness when `S⁻¹` is ill-conditioned; Joseph preserves it at the cost of a few extra multiplications. ROS 2 `robot_localization` ships Joseph by default.
2. **Lie-algebra states need Lie-algebra EKFs.** For a state on `SE(3)`, the "+ K·y" step is on the manifold — `μ ← μ ⊞ (K·y)` where `⊞` is the retraction (`SE(3)` exponential). The Jacobians `F` and `H` live in the tangent space. Barfoot ch. 7 derives this cleanly; Mirror's *IEKF* and the *Invariant EKF* (Barrau & Bonnabel 2017) are the canonical production forms on legged robots and drones.
3. **Jacobians must be derived, not guessed.** Hand-derive against the motion model first, verify with numerical differentiation on a small test, *then* ship. Numerical differentiation of `f` in the filter at runtime is a last resort; it is slow and noisy.
4. **The process noise `Q` is a model, not a constant.** On a differential-drive base, `Q` scales with the commanded velocity (Thrun ch. 5). On an IMU-driven predict step, `Q` scales with the integration interval. Hard-coding a diagonal is the single most common failure mode of a newly deployed EKF.
5. **`R` is often heteroscedastic.** GPS covariance from a receiver reports `DOP`-scaled covariance per fix; a visual re-projection noise is a function of range and parallax. Feed the sensor's reported `R` through to the filter, not a constant.
6. **The EKF is a MAP estimator on the linearised graph.** If the linearisation point is bad (large initial covariance, aggressive manoeuvre, non-smooth `f`), the EKF can diverge silently. The fix is either a better initial estimate (usually from a UKF / PF warm-start) or a smoother that re-linearises; see `ekf-core`'s re-initialisation flow and chapter 03's local-BA.

### The Unscented Kalman Filter

Instead of linearising `f` and `h`, the UKF propagates a deterministic set of **sigma points** through them and reconstructs the Gaussian from the sample statistics. For a state of dimension `n`:

```
# Sigma points — 2n+1 deterministic samples around μ
χ₀ = μ
χᵢ = μ + ((n+λ)·Σ)^(1/2) [:, i]            for i = 1..n
χᵢ = μ − ((n+λ)·Σ)^(1/2) [:, i-n]          for i = n+1..2n
λ = α²·(n + κ) − n                          # spread; α small (1e-3), κ = 0 or 3-n

# Weights for mean and covariance recomposition
wᵐ₀ = λ/(n+λ)
wᶜ₀ = λ/(n+λ) + (1 − α² + β)               # β = 2 optimal for Gaussian
wᵐᵢ = wᶜᵢ = 1/(2(n+λ))                      for i = 1..2n
```

The predict step passes every sigma point through `f`; the mean and covariance of the resulting cloud (plus `Q`) are the predicted Gaussian. Update is symmetric: pass sigma points through `h`, reconstruct the innovation covariance `S` from the sample moments, compute cross-covariance, and apply the Kalman gain.

**When to prefer UKF over EKF:**

- `f` or `h` is **non-smooth or hard to differentiate** (e.g., the measurement model routes through a trig identity with branch cuts).
- `f` is **highly non-linear over the state's uncertainty range**, so the first-order Taylor expansion is a poor approximation of the propagated mean. The UKF captures posterior mean / covariance correct to third-order for Gaussian inputs and arbitrary non-linear `f`, where EKF is second-order.
- You want to **avoid shipping analytical Jacobians** — fast to iterate on a research platform, less fast at run-time than a hand-rolled EKF.

**When EKF still wins:**

- `n` is large (≥ 30), making `2n+1` sigma-point evaluations expensive.
- You have a good analytical Jacobian and a tight initial estimate — the EKF is cheaper and as accurate.

Note: `robot_localization` ships both `ekf_node` and `ukf_node`; the configuration file is almost identical. Try both and keep what has lower NIS on your logs.

### The particle filter

When the posterior is **multimodal** — the robot could be in either of two symmetric corridors, the tracked object could be partially occluded, loop closure has not yet disambiguated — a Gaussian lies to you. The particle filter represents `bel(xₜ)` by a weighted sample set `{(xᵢ, wᵢ)}ᴺ`:

```
# Importance-sampled predict + update per step
for i = 1..N:
    xᵢ_bar ← sample from p(xₜ | xᵢ_prev, uₜ)      # sample through motion model
    wᵢ      ← w_prev · p(zₜ | xᵢ_bar)              # reweight by measurement likelihood
normalise w

# Resample proportional to weights (periodically or when ESS drops)
if N_eff < N_eff_threshold:
    resample via low-variance / systematic sampling
```

Four engineering concerns dominate:

**Importance distribution.** Sampling from the motion-model prior is simplest but inefficient when the measurement is informative — most particles fall into low-likelihood regions. The *optimal* proposal `p(xₜ | xₜ₋₁, zₜ, u)` is intractable in general; approximations include UKF-proposal PF (PF-UKF), MPF-with-EKF proposals, and the Rao-Blackwellised PF (sample over non-linear states, Kalman-filter the linear ones, e.g., FastSLAM).

**Resampling.** Multinomial resampling adds variance. **Systematic resampling** (Kitagawa 1996) and **stratified resampling** have strictly lower variance; low-variance resampling (Thrun ch. 4.3) is the standard. Always resample based on effective sample size `N_eff = 1 / Σ wᵢ²`; resampling every step throws away diversity.

**Particle depletion.** If `N` is too small or the motion model too tight, the surviving particles all come from one corner of the belief and the filter collapses. KLD-sampling (Fox 2001) sizes `N` adaptively based on the belief entropy — growing when the belief is diffuse, shrinking as it concentrates. Nav2's AMCL uses it.

**Measurement likelihood scale.** Multiplying by `p(zₜ | xᵢ)` for a high-dimensional `z` (e.g., a LiDAR scan) under-flows to zero in single precision. Work in log-space: accumulate `log wᵢ`, subtract the max before exponentiating, then normalise. This is the single most common PF production bug.

### The Monte Carlo localisation pattern (AMCL)

The particle filter has a specific production form for mobile-base localisation on a known 2-D occupancy grid: **Monte Carlo Localisation (MCL)**. Each particle is a 2-D pose `(x, y, θ)`; the motion model is Thrun's odometry motion model; the measurement model is Thrun's likelihood-field model on a pre-computed distance transform. AMCL (the ROS package since ROS 1 `navigation`, now `nav2_amcl`) is this pattern end-to-end, with KLD-sampling for the particle count and an injection of random-pose particles to recover from the kidnapped-robot problem.

**AMCL knobs worth knowing:**

- `laser_model_type: likelihood_field` (fast) vs. `beam` (accurate but slow).
- `min_particles` / `max_particles` — AMCL's KLD-sampling will stay inside this band.
- `alpha1..alpha4` — odometry-motion-model noise parameters; calibrate on logged wheel-odometry data by matching residuals.
- `recovery_alpha_slow` and `recovery_alpha_fast` — the short- and long-term weight filters that trigger random-pose injection on persistent poor likelihood (kidnapped-robot recovery).

Engineer reality: you do not usually write AMCL. You configure it, tune the noise parameters, and verify it against a ground-truth motion-capture trace. Chapter 04 pairs this with Cartographer / RTAB-Map on the mapping side.

### Filter consistency — NIS and NEES

A filter that produces a confident-looking output can still be lying about its covariance. The two production diagnostics are:

- **NIS (Normalised Innovation Squared)**: `yᵀ · S⁻¹ · y`. For a consistent filter with correct `R`, NIS follows a χ² distribution with `dim(z)` degrees of freedom. Averaged over a batch, it should sit inside the 95 % χ² confidence bounds. Low mean NIS → filter is over-confident (`R` too small); high mean NIS → filter is under-confident or the motion model is wrong.
- **NEES (Normalised Estimation Error Squared)**: when you have ground truth, `(x_true − μ)ᵀ · Σ⁻¹ · (x_true − μ)`. χ² with `dim(x)` degrees of freedom; same consistency interpretation.

Every EKF / UKF in production should log NIS per update, and every filter used to generate a ground-truth corpus should be NEES-checked against motion-capture or RTK-GPS. A monotone-rising NEES in a logged dataset is the single clearest signal that your filter is diverging.

### Platform-filter mapping

A working-depth summary of what ships where:

| Platform | Primary estimator | Why |
| --- | --- | --- |
| Differential-drive mobile base, known 2-D map | AMCL (PF) | Multimodal recovery, mature in Nav2 |
| Mobile base + wheel + IMU + GPS/UWB in a known or metric frame | EKF or UKF (`robot_localization` / PX4 EKF2) | Unimodal belief, high-rate IMU fusion, latency-aware |
| Quadrotor / drone | EKF2 (PX4), MSCKF-based VIO | High-rate IMU, aggressive manoeuvres make UKF marginal cost worthwhile on research platforms |
| Legged / humanoid base state | Invariant EKF / Right-Invariant EKF on `SE(3)` (Barrau-Bonnabel) with pre-integrated IMU + contact factors | Preserves group symmetry; smaller linearisation error during aggressive gaits |
| Manipulator doing object-pose tracking | EKF per object + visual landmark features; or particle filter if occlusion is heavy | Depth-ambiguous monocular tracking is multimodal |
| Full SLAM / VIO | Fixed-lag factor-graph smoother (ORB-SLAM3 local-BA, Kimera-VIO, VINS-Fusion, iSAM2) | Needs loop closure to re-linearise |

The next chapters tour the SLAM-specific variants: chapter 03 opens VIO / Kimera, chapter 04 opens LiDAR SLAM.

## Concrete example — 2-D EKF for a differential-drive base

The next skeleton fuses wheel-odometry (motion model) and a 2-D range-bearing landmark observation (measurement model) for a differential-drive base with state `x = (p_x, p_y, θ)`. The engineer re-uses this pattern in exercise 01.

```python
import numpy as np

def f(x, u):
    """Odometry motion model, Thrun eq. 5.26 — control u = (δrot1, δtrans, δrot2)."""
    px, py, th = x
    drot1, dtrans, drot2 = u
    th_bar = th + drot1
    return np.array([px + dtrans * np.cos(th_bar),
                     py + dtrans * np.sin(th_bar),
                     wrap(th_bar + drot2)])

def F_jacobian(x, u):
    _, _, th = x
    drot1, dtrans, _ = u
    thb = th + drot1
    return np.array([[1, 0, -dtrans * np.sin(thb)],
                     [0, 1,  dtrans * np.cos(thb)],
                     [0, 0, 1]])

def h(x, landmark):
    """Range-bearing measurement model to a known landmark at (lx, ly)."""
    px, py, th = x
    dx, dy = landmark[0] - px, landmark[1] - py
    r = np.hypot(dx, dy)
    bearing = wrap(np.arctan2(dy, dx) - th)
    return np.array([r, bearing])

def H_jacobian(x, landmark):
    px, py, _ = x
    dx, dy = landmark[0] - px, landmark[1] - py
    r2 = dx * dx + dy * dy
    r  = np.sqrt(r2)
    return np.array([[-dx / r,     -dy / r,     0],
                     [ dy / r2,    -dx / r2,   -1]])

def ekf_step(mu, Sigma, u, Q, z, R, landmark):
    # Predict
    mu_bar    = f(mu, u)
    Fk        = F_jacobian(mu, u)
    Sigma_bar = Fk @ Sigma @ Fk.T + Q
    # Update
    Hk = H_jacobian(mu_bar, landmark)
    y  = z - h(mu_bar, landmark); y[1] = wrap(y[1])     # angle wrap on bearing
    S  = Hk @ Sigma_bar @ Hk.T + R
    K  = Sigma_bar @ Hk.T @ np.linalg.inv(S)
    mu_new    = mu_bar + K @ y
    mu_new[2] = wrap(mu_new[2])
    I_KH = np.eye(3) - K @ Hk
    Sigma_new = I_KH @ Sigma_bar @ I_KH.T + K @ R @ K.T   # Joseph form
    nis = float(y @ np.linalg.solve(S, y))                # log for consistency check
    return mu_new, Sigma_new, nis

def wrap(a): return (a + np.pi) % (2 * np.pi) - np.pi
```

Three things to study in this snippet:

1. **Every angle wrap** is explicit. Removing any one of them silently de-stabilises the filter over long trajectories.
2. **Joseph form** is used even though the textbook form looks tidier. Over a few thousand updates the standard form drifts to indefinite `Σ`.
3. **NIS is returned every step.** In production code this is logged to a time series and plotted during post-flight analysis; a mean NIS outside the χ²(2) 95 % band means the filter is miscalibrated.

## Concrete example — particle filter for 2-D global localisation

```python
import numpy as np

def pf_step(particles, weights, u, z_scan, motion_sample_fn, likelihood_fn):
    """particles: (N, 3), weights: (N,). Returns (particles, weights)."""
    # Predict — sample from motion model per particle
    particles = np.array([motion_sample_fn(x, u) for x in particles])

    # Update — reweight in log-space
    log_w = np.log(weights + 1e-300) + likelihood_fn(particles, z_scan)   # (N,)
    log_w -= log_w.max()
    weights = np.exp(log_w)
    weights /= weights.sum()

    # Resample based on effective sample size (low-variance resampling)
    N_eff = 1.0 / np.sum(weights ** 2)
    if N_eff < len(particles) / 2:
        particles, weights = low_variance_resample(particles, weights)
    return particles, weights

def low_variance_resample(particles, weights):
    N = len(particles); r = np.random.uniform(0, 1 / N)
    out = np.empty_like(particles); c = weights[0]; i = 0
    for m in range(N):
        U = r + m / N
        while U > c:
            i += 1; c += weights[i]
        out[m] = particles[i]
    return out, np.ones(N) / N
```

Study points:

- **Log-space likelihood** — absolutely required for a LiDAR likelihood with ~200 beams. Without it, you underflow in two measurement steps.
- **Low-variance resampling** — deterministic once you sample a single `r ∼ 𝒰(0, 1/N)`; the Nav2 AMCL C++ code implements this exact loop.
- **Resampling based on `N_eff`** — resampling every step is the textbook mistake. AMCL defaults to roughly `N/2`.

## Where production systems sit on this spectrum

- **`robot_localization`** — Tom Moore's EKF / UKF node, the ROS 2 default for odometry / IMU / GPS fusion on wheeled robots. Config-driven; expects you to specify each input source's covariance and which state components it observes.
- **`nav2_amcl`** — adaptive Monte Carlo localisation on a 2-D occupancy grid. The canonical PF deployment.
- **PX4 EKF2 (ecl/EKF)** — 24-state quaternion-based EKF for flight stacks. Fuses IMU + GPS + magnetometer + optical flow + rangefinder.
- **MSCKF / S-MSCKF / OpenVINS** — stochastic-cloning EKF for VIO; the backbone of many visual-inertial autonomy stacks. Kept here because it is still formally an EKF, even though its state augmentation blurs the line with a smoother.
- **GTSAM / iSAM2** — factor-graph smoother; preferred for SLAM backends. Can also be configured as an EKF by restricting the graph; the API `gtsam.ExtendedKalmanFilter` exists but is rarely the production choice.

A one-sentence rule for picking:

> If your belief fits in a Gaussian and `dim(x)` is small: EKF. If you cannot differentiate `f` or `h` cleanly: UKF. If the belief is multimodal: PF. If you have loop closures: smoother (chapter 03).

## Common bugs the engineer debugs quarterly

- **Covariance explodes without a measurement.** Process noise `Q` is set to zero because "the model is exact". Fix: `Q` is never zero; set it to the model-vs-reality mismatch budget.
- **Covariance stops shrinking despite many measurements.** `R` is too large. Also check: are the measurements actually independent? Chapter 01's Markov-violation list bites here.
- **NIS mean ≪ 1.** The filter is over-confident; measurements are fighting against the prior. Usually `R` is too small or `Q` is too small. Un-tune and re-log.
- **Filter is perfect on the sim bag, divergent on the robot.** Sensor time-stamping is wrong. Chapter 05 opens the ROS-2 `/clock` discipline; before then, gating on logged NIS vs. sim NIS is the diagnostic.
- **PF particles all collapse to one pose.** Resampling too often, or motion-model noise too tight. Fix: increase motion-model noise, raise `N_eff` resampling threshold toward `N/2` or `3N/4`, or inject KLD-sampled random particles.
- **PF likelihood under-flow.** Working in linear-space weights with a high-dimensional measurement. Fix: log-space accumulator, subtract max before exp.
- **Floating-base EKF rotates drift.** The covariance is being updated in the wrong frame or the quaternion is being Euclidean-averaged. Fix: switch to an invariant / Lie-group EKF (Barrau-Bonnabel) or a Lie-algebra integrator for the update.

## Summary

- Three canonical recursive filters — **EKF** (Gaussian belief, first-order linearisation of `f` / `h`), **UKF** (Gaussian belief, sigma-point propagation), **particle filter** (weighted samples) — cover unimodal fusion, hard-to-differentiate non-linear systems, and multimodal localisation respectively.
- Pick by belief shape and system non-linearity. On manifolds (`SE(3)`), use the Lie-group / invariant form (IEKF, right-invariant EKF) — the Euclidean form silently diverges under aggressive rotation.
- Ship the **Joseph covariance form** on hardware; log **NIS** and **NEES** to detect miscalibrated filters.
- The particle filter's production specialisation is **Monte Carlo localisation** (AMCL on a 2-D occupancy grid) with KLD-sampling for adaptive particle count.
- Production touchstones: `robot_localization`, `nav2_amcl`, PX4 EKF2, OpenVINS / MSCKF, GTSAM. The engineer should be able to pick one in a sentence and justify it in a paragraph.

Chapter 03 lifts the filter story into **visual-inertial SLAM** — where the belief is over a trajectory *and* a map and the back-end is a factor-graph smoother, not a filter.
