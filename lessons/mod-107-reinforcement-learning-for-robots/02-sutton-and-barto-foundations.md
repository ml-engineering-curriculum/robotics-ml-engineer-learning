# Sutton & Barto Foundations at Engineer Depth

## Motivation

Every deep-RL paper worth reading cites Sutton & Barto's *Reinforcement Learning: An Introduction* (2nd ed., MIT Press 2018) as if the reader already owns the first eight chapters. For the engineer training a PPO policy, that assumption is load-bearing: the clipped objective (chapter 03) only parses if you have the policy-gradient theorem in your head; the replay-buffer bias in off-policy learning (also chapter 03) only parses if you have the importance-sampling discussion in S&B chapter 5; the offline-RL conservatism penalty (chapter 05) only parses if you have Bellman-optimality in your head.

This chapter is not a replacement for the textbook — it is the engineer's reading guide to it. The deliverable is that when the rest of the module uses a term — *advantage*, *bootstrapping*, *off-policy*, *target network*, *GAE*, *action-value bias* — you parse it without looking it up.

## Learning objectives

- Translate the **MDP** definition — states, actions, transitions, rewards, discount — into the vocabulary of an RL training config.
- State **Bellman** equations for `V^π`, `Q^π`, `V*`, `Q*`; know when each one applies (prediction vs control; on-policy vs optimal).
- State the **policy-gradient theorem** and derive the **REINFORCE** update from it; state the control-variate (baseline) role of `V^π`.
- Compare **Monte-Carlo**, **n-step TD**, and **TD(λ)** returns on bias / variance / wall-clock.
- Compare **Q-learning** (off-policy, bootstrapped) with **SARSA** (on-policy, bootstrapped); explain when the two differ in practice.
- State the **Deadly Triad** — function approximation + bootstrapping + off-policy training — and the deep-RL patterns that keep it stable (target networks, clipping, replay, entropy).
- Explain the **planning vs learning** distinction and the model-based recipe as "learning a model, then planning in it" — the DreamerV3 (chapter 06) substrate.

## Reading pointers

- Richard S. Sutton, Andrew G. Barto. *Reinforcement Learning: An Introduction*, 2nd edition. MIT Press, 2018. [Author-hosted PDF](http://incompleteideas.net/book/the-book-2nd.html). The book this chapter annotates.
- Csaba Szepesvári. *Algorithms for Reinforcement Learning*. Morgan & Claypool, 2010. [Author page](https://sites.ualberta.ca/~szepesva/RLBook.html). The theory-first complement when S&B is too applied.
- Dimitri P. Bertsekas. *Reinforcement Learning and Optimal Control*. Athena Scientific, 2019. The control-theoretic framing.
- David Silver. [*UCL Reinforcement Learning course*](https://www.davidsilver.uk/teaching/) — the recorded lecture series that walks S&B at the pace most engineers absorb it.
- John Schulman et al. *High-Dimensional Continuous Control Using Generalized Advantage Estimation (GAE)*. ICLR 2016. [arXiv:1506.02438](https://arxiv.org/abs/1506.02438). The bridge from S&B TD(λ) to PPO's advantage estimator.
- Hado van Hasselt. *Double Q-learning*. NeurIPS 2010. [paper](https://papers.nips.cc/paper_files/paper/2010/hash/091d584fced301b442654dd8c23b3fc9-Abstract.html). The bias-correction chapter 03's TD3 inherits.

## S&B chapters 1–8 — the guided reading

### Chapter 1 — The RL problem (short)

The agent / environment / reward decomposition. One idea the engineer must internalise: **the reward is given, not designed by the algorithm**. Reward design is *your* job (chapter 07). A badly-designed reward will produce a badly-behaved optimal policy with mathematical certainty.

### Chapter 2 — Multi-armed bandits (practical)

Stateless RL. The `ε`-greedy, UCB, and gradient-bandit methods. Two takeaways for the production engineer:

- The **exploration–exploitation** trade-off never goes away. In deep RL it hides inside entropy regularisation (SAC), stochastic policies (PPO), epsilon schedules (DQN), and noise injection (TD3). Chapter 03's hyperparameters are *this* trade-off in disguise.
- The **gradient bandit** is the simplest policy-gradient algorithm in the textbook. REINFORCE is a direct generalisation.

Skim the convergence proofs; internalise the update rules.

### Chapter 3 — Finite MDPs (critical)

The MDP `⟨S, A, P, R, γ⟩`. Every RL algorithm in the module is a different way to solve this.

- `S` is the observation space you *choose* — proprioception, cameras, F/T, tactile. Observation design is upstream of algorithm choice.
- `A` is the action space the controller accepts — joint torques, joint velocities, Cartesian poses, gripper commands. The chapter-03 PPO baseline on torque control is a different animal from the same on end-effector pose.
- `P` is the environment dynamics. You don't write it; you *sample* from it (the simulator in mod-104 / mod-105; the real robot in mod-111).
- `R` is the reward. You write it. Chapter 07 is how.
- `γ` is the discount. For finite-horizon robotics tasks, `γ = 0.99` is the default; shorter tasks (`T < 100`) are often fine at `γ = 0.95`. `γ` tunes the **effective horizon**: `1 / (1 - γ)` steps.

Learn the Bellman expectation and optimality equations. Every subsequent chapter is a different way to turn them into an update.

### Chapter 4 — Dynamic programming (foundational)

Policy iteration (evaluate + improve, alternating) and value iteration (do them simultaneously). You will not use DP on a real robot — the state space is too large and you don't have `P`. But every deep-RL algorithm is a *noisy, sampled, bootstrapped approximation* of policy iteration or value iteration. Internalising DP makes the approximation visible:

- **Deep Q-learning ≈ sampled value iteration** on the optimal Bellman equation.
- **Actor-critic ≈ sampled policy iteration** — the critic evaluates, the actor improves.
- **PPO ≈ a trust-region policy iteration** step.

Chapter 06's model-based recipe (DreamerV3) brings DP-style planning back into the loop by learning the model `P`.

### Chapter 5 — Monte-Carlo methods

No bootstrapping; full-return estimation. For robotics the practical artefacts are:

- **On-policy MC** — the honest baseline. High variance, unbiased.
- **Off-policy MC with importance sampling** — the ratio `π / b` corrects the distribution; variance explodes when the ratio does. This is the deep reason off-policy RL needs to be careful about distribution shift (chapter 03's SAC replay-buffer discussion; chapter 05's offline-RL conservatism).
- **First-visit vs every-visit** returns. Minor detail; standard libraries pick one for you.

### Chapter 6 — Temporal-difference learning (critical)

TD(0), SARSA, Q-learning, Expected SARSA. The single most important chapter for the deep-RL engineer, because every modern algorithm is a TD algorithm at its heart:

- **TD(0) target:** `r + γ V(s')`. Bootstrapped — uses the current estimate of `V(s')` in the target. Lower variance than MC; introduces **bias** via the bootstrap.
- **SARSA:** on-policy TD control. Uses the action the policy *will take* in the target.
- **Q-learning:** off-policy TD control. Uses `max_a Q(s', a)` in the target; the policy that collects data can be different from the policy being evaluated. The foundation of DQN and, by extension, of modern off-policy actor-critic methods.
- **Expected SARSA:** same as SARSA but uses `E_π[Q(s', a)]` instead of the sampled action. Lower variance; chapter 03's SAC entropy-penalised target is a continuous variant.

Learn the **TD error** `δ = r + γ V(s') − V(s)`. It is the engineering primitive every advantage-based method (A2C, PPO, SAC) builds on.

### Chapter 7 — n-step and TD(λ)

The bias / variance knob. `n = 1` is TD(0) (biased, low variance); `n = ∞` is MC (unbiased, high variance); `TD(λ)` is an exponential blend. The deep-RL engineer meets this chapter again as:

- **GAE (Generalized Advantage Estimation)**, Schulman et al. 2016 — a specific `TD(λ)` applied to the advantage. `λ` is the PPO hyperparameter you tune alongside `γ`. Chapter 03 pins the GAE `λ = 0.95` default and explains when to deviate.
- **n-step DQN / Rainbow DQN** — the same idea applied to action-value learning.

### Chapter 8 — Planning and learning with tabular methods

Models and planning. **Dyna** — the recipe "sample from the real environment, also sample from a learned model, do updates on both." This is the tabular ancestor of the model-based deep-RL line:

- **MuZero, Dreamer, PlaNet, World Models** — all learn a latent model and plan in it.
- The chapter-06 model-based recipe (DreamerV3) is Dyna made deep.

Understand the tabular prioritised-sweeping algorithm — it motivates Prioritised Experience Replay in DQN / Rainbow and the data-selection discussion in offline RL.

## From tabular to deep RL — the **Deadly Triad**

S&B chapter 11 (which the module does not read at this depth) names the three ingredients that destabilise RL together:

1. **Function approximation** (neural nets).
2. **Bootstrapping** (TD updates use the current value estimate in the target).
3. **Off-policy** (training data from a different distribution than the current policy).

Any two of the three are stable; all three together diverge classically. Every modern off-policy deep-RL algorithm is a *technique for stabilising the triad*. The most common:

- **Target networks** (Mnih et al. 2015 DQN) — freeze a lagging copy of the value function for use in the TD target. Chapter 03's SAC / TD3 use this.
- **Experience replay** — decorrelate the sample distribution; a form of distribution-shift mitigation for the triad.
- **Clipping** — PPO's clipped surrogate; TD3's double-Q with min and delayed policy updates; CQL's conservative penalty.
- **Entropy regularisation** — SAC's maximum-entropy objective; keeps the policy from collapsing to a brittle optimum.

Chapter 03 names each stabiliser in the SB3 / CleanRL implementations.

## The policy-gradient theorem, written down

For completeness — the result every actor-critic method rests on. For a parametrised policy `π_θ(a | s)` and return `G`:

```
∇_θ J(θ) = E_{s ~ d^π, a ~ π_θ} [ ∇_θ log π_θ(a | s) · Q^π(s, a) ]
```

Three practical specialisations the module uses:

- **REINFORCE** — replace `Q^π` with the sampled return `G_t`. Unbiased, high variance, no bootstrap.
- **Actor-critic** — replace `Q^π` with a learned `V_φ`: `∇_θ log π_θ(a | s) · (G − V_φ(s))`. The `V_φ` is a **baseline** that reduces variance without biasing the estimate.
- **Advantage actor-critic (A2C / A3C / PPO)** — replace `Q^π(s, a) − V^π(s)` with `A^π(s, a)`, estimated via GAE.

PPO's clipped surrogate is a *trust-region approximation* of the natural-gradient policy update; chapter 03 writes it in code.

## Mapping each S&B concept to a module chapter

| S&B concept | Module chapter where it earns its keep |
|---|---|
| MDP tuple | Every chapter; chapter 01 rubric reasons about it |
| Bellman expectation | Chapters 03, 04 (actor-critic) |
| Bellman optimality | Chapter 03 (Q-learning / SAC target) |
| Policy-gradient theorem | Chapter 03 (PPO, SAC) |
| Advantage, baseline | Chapter 03 (PPO) |
| TD(λ) / GAE | Chapter 03 (PPO defaults) |
| Target network | Chapters 03 (SAC, TD3), 05 (offline RL) |
| Importance sampling | Chapters 03, 05 |
| Double / twin Q | Chapter 03 (TD3) |
| Dyna / model + plan | Chapter 06 (DreamerV3) |
| Prioritised sweeping | Chapter 03 (replay prioritisation); chapter 05 (offline sampling) |
| Deadly triad | Chapters 03 (off-policy stability), 05 (conservatism) |
| Reward design (ch 17) | Chapter 07 (reward engineering) |

## Working through the chapters — the engineer's regimen

The point of S&B is not to read it once; it is to *run the algorithms*. The reading pairs cleanly with these hands-on steps:

1. **Chapter 2 — bandits.** Code the ε-greedy and gradient-bandit updates on a 10-arm testbed. 30 minutes.
2. **Chapters 3–4 — DP.** Code value iteration on a `4 × 4` gridworld. 30 minutes. This is the first time you see Bellman convergence.
3. **Chapter 5 — MC.** Code first-visit MC prediction on the same gridworld. 30 minutes.
4. **Chapter 6 — TD.** Code SARSA and Q-learning on `CliffWalking-v0` (Gymnasium). 60 minutes. The textbook figure 6.5 reproduces here.
5. **Chapter 7 — n-step / TD(λ).** Code `n`-step SARSA; sweep `n`. 30 minutes.
6. **Chapter 8 — planning.** Code tabular Dyna-Q on the same gridworld. 60 minutes.

Those six exercises take an afternoon and give the engineer the operational understanding the rest of the module assumes. Exercise 01 of this module is the deep-RL analogue — PPO / SAC / TD3 on continuous-control tasks.

## Things S&B does **not** cover (that deep RL needs)

- **Deep function approximation stability tricks.** Target networks, replay, clipping — these appear in post-S&B papers. Chapter 03 names them.
- **Entropy regularisation as objective.** SAC's maximum-entropy MDP formulation is Haarnoja et al. 2018; S&B touches it in passing in chapter 13.
- **Model-based deep RL at scale.** DreamerV3's recurrent state-space model and symlog-two-hot reward head are post-textbook. Chapter 06 is the catch-up.
- **Offline RL.** The entire paradigm is post-2019; Levine et al.'s 2020 survey is the primary reference. Chapter 05 ships the recipe.
- **LLM-generated rewards.** The 2023 Eureka line. Chapter 07 covers it.
- **Robotics-specific gotchas.** Massively-parallel envs, sim-to-real DR, action-space choice (torque vs. velocity vs. position), observation-space design. Mod-105 / mod-104 / this module's chapter 03 cover them.

## Summary

- **Read S&B chapters 1–8** at the depth that makes the vocabulary — MDP, Bellman, policy gradient, TD(λ), bootstrap, importance sampling, planning — automatic. The rest of the module uses the vocabulary as if you own it.
- **The Deadly Triad** (function approximation + bootstrapping + off-policy) is the one thing you must carry into chapter 03. Every stabiliser in PPO / SAC / TD3 — target networks, clipping, replay, entropy — exists because of it.
- **The policy-gradient theorem** and its advantage-actor-critic specialisation are the lineage PPO sits on; chapter 03 writes it in code.
- **Dyna** is the lineage DreamerV3 sits on; chapter 06 writes it in code.
- **Reward is given, not designed by the algorithm** — a point the textbook repeats and chapter 07 enforces.

Chapter 03 opens the production-baseline catalogue — **PPO, SAC, and TD3** — and the Stable-Baselines3 / CleanRL reference implementations the organisation adopts.
