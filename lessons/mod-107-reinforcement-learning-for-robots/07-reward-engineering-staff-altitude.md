# Reward Engineering at Staff Altitude

## Motivation

Chapter 03 pinned PPO, SAC, and TD3 as the production baselines; chapter 05 added offline RL; chapter 06 added DreamerV3. Each one is a different way to maximise a scalar reward. **None of them check whether the scalar reward is the right scalar.** The reward is upstream of every algorithm; if it is wrong the algorithm will exploit that wrongness with mathematical certainty. A staff engineer who defends an RL recipe at design review spends more review time on the reward than on the algorithm.

Reward engineering is where RL projects fail silently. Three things make it the staff-level deliverable:

1. **Reward hacking is the dominant failure mode of RL in production**, and the one most likely to escape eval. Amodei et al. (2016) *Concrete Problems in AI Safety* named it as an alignment concern; every robotics team ships against it.
2. **Sparse-reward tasks need curricula**, and curricula are a multi-month engineering project if written by hand.
3. **LLM-generated rewards (Eureka, 2023+)** change the shape of the work — they lower the cost of writing a reward at the cost of raising the cost of *evaluating* the reward. The staff engineer must defend when to use them and when not.

This chapter writes the reward-engineering discipline — shaping, sparse-reward curricula, LLM-generated rewards and their failure modes, and demonstration-aware RL patterns (DemoStart, FastImitation / reset-from-demo).

## Learning objectives

- Describe **reward hacking** by mechanism: proxy misspecification, unintended-channel optimisation, termination exploitation, and simulator-bug exploitation. State the mitigation for each.
- Ship **reward shaping with discipline** — Ng, Harada, Russell's 1999 potential-based-shaping theorem — and know when a shaping term is safe and when it is not.
- Author **sparse-reward curricula** using automatic domain randomisation (mod-105), task-stage curricula, and difficulty curricula. Know when a curriculum is required vs. when the base policy can bootstrap itself.
- Ship **LLM-generated reward functions (Eureka)** with the evaluation harness that makes them defensible; state the three dominant failure modes.
- Ship **demonstration-aware RL** patterns — **DemoStart** auto-curriculum, **FastImitation**-style reset-from-demo, Q-weighted BC bootstrapping — and defend the choice against pure online RL.
- Write the **reward-design-review checklist** every new RL reward passes before training starts.

## Reading pointers

- Dario Amodei, Chris Olah, Jacob Steinhardt, Paul Christiano, John Schulman, Dan Mané. *Concrete Problems in AI Safety*. [arXiv:1606.06565](https://arxiv.org/abs/1606.06565). Reward-hacking framing.
- Andrew Y. Ng, Daishi Harada, Stuart Russell. *Policy Invariance Under Reward Transformations: Theory and Application to Reward Shaping*. ICML 1999. [paper (Ng's site)](https://people.eecs.berkeley.edu/~russell/papers/ml99-shaping.pdf). The potential-based-shaping theorem.
- Victoria Krakovna et al. (DeepMind). *Specification gaming: the flip side of AI ingenuity*. 2020. [DeepMind blog](https://www.deepmind.com/blog/specification-gaming-the-flip-side-of-ai-ingenuity). The reward-hacking catalogue every roboticist reads.
- Yuri Burda et al. *Random Network Distillation (RND)*. [arXiv:1810.12894](https://arxiv.org/abs/1810.12894). Exploration bonus for sparse rewards.
- Marcin Andrychowicz et al. *Hindsight Experience Replay (HER)*. NeurIPS 2017. [arXiv:1707.01495](https://arxiv.org/abs/1707.01495). Goal-relabeling for sparse-reward tasks.
- OpenAI et al. *Automatic Domain Randomization (ADR) for sim-to-real*. 2019. The ADR paper mod-105 ch 02 ships; applied to curricula here.
- Yecheng Jason Ma, William Liang, Guanzhi Wang, De-An Huang, Osbert Bastani, Dinesh Jayaraman, Yuke Zhu, Linxi Fan, Anima Anandkumar. *Eureka: Human-Level Reward Design via Coding Large Language Models*. ICLR 2024. [arXiv:2310.12931](https://arxiv.org/abs/2310.12931).
- Yecheng Jason Ma, William Liang, Hungju Wang, Sam Wang, Yuke Zhu, Linxi Fan, Osbert Bastani, Dinesh Jayaraman. *DrEureka: Language Model Guided Sim-To-Real Transfer*. RSS 2024. [arXiv:2406.01967](https://arxiv.org/abs/2406.01967).
- Wenhao Yu, Nimrod Gileadi, Chuyuan Fu, Sean Kirmani, Kuang-Huei Lee, Montse Gonzalez Arenas, Hao-Tien Lewis Chiang, Tom Erez, Leonard Hasenclever, Jan Humplik, Brian Ichter, Ted Xiao, Peng Xu, Andy Zeng, Tingnan Zhang, Nicolas Heess, Dorsa Sadigh, Jie Tan, Yuval Tassa, Fei Xia. *Language to Rewards for Robotic Skill Synthesis*. CoRL 2023. [arXiv:2306.08647](https://arxiv.org/abs/2306.08647).
- Rutav Shah, Scott Reed, Google DeepMind Robotics team. *DemoStart: Demonstration-led auto-curriculum applied to sim-to-real with multi-fingered robots*. 2024. [arXiv:2409.06613](https://arxiv.org/abs/2409.06613).
- Aravind Rajeswaran, Vikash Kumar, Abhishek Gupta, Giulia Vezzani, John Schulman, Emanuel Todorov, Sergey Levine. *Learning Complex Dexterous Manipulation with Deep Reinforcement Learning and Demonstrations (DAPG)*. RSS 2018. [arXiv:1709.10087](https://arxiv.org/abs/1709.10087).
- Tim Salimans, Richard Chen. *Learning Montezuma's Revenge from a Single Demonstration*. 2018. [OpenAI blog](https://openai.com/research/learning-montezumas-revenge-from-a-single-demonstration) / [arXiv:1812.03381](https://arxiv.org/abs/1812.03381). Origin of the reset-from-demo pattern.

## Reward hacking — by mechanism

### 1. Proxy misspecification

The engineer writes a reward that correlates with success in the training distribution but not in the deployment distribution. Classic example: rewarding "object moved toward the goal" instead of "object reached the goal"; the policy learns to flick the object across the goal and back.

**Mitigations:**
- **Evaluate on a metric the reward does not optimise.** Success predicate at episode end; task-completion time; downstream-task performance. If the reward is up and the eval metric is flat, the reward is wrong.
- **Reward sparsification check.** Train a secondary policy on *only* the success predicate (no shaping). If it cannot learn at all, your shaping is doing all the work. The shaped-vs-sparse comparison is a chapter-08 reporting-standard requirement for any new reward.

### 2. Unintended-channel optimisation

The reward observes side-channels the task doesn't actually depend on: the step counter, the position of an unrelated object, a sensor the task should not use. The policy learns to game the side-channel.

**Mitigations:**
- **Reward can only read task-relevant state.** Code review the reward function like it is security-sensitive — every state key it reads is explicitly justified.
- **Interpretability sweep.** For each shaping term `s_i`, measure `corr(s_i, success)` over diverse rollouts. A near-zero correlation means the term is probably optimising something unrelated to success.

### 3. Termination exploitation

Episodes that terminate early with the same cumulative reward as a successful episode are a bug. The policy learns to crash the simulator, fall off the world, or trigger the timeout predicate.

**Mitigations:**
- **Negative reward on failure terminations.** A crash / fall / OOD-state termination costs more than a success. The reward difference must *rank* success above failure.
- **Audit the termination predicate.** Terminations should be "reach the goal," "fail catastrophically," or "run out the clock." Three cases; each one has its own reward handling.

### 4. Simulator-bug exploitation

The policy finds a simulator bug — impossible contact dynamics, infinite momentum, geometry clipping — that the reward unknowingly rewards. Krakovna et al.'s catalogue is a dozen pages of these.

**Mitigations:**
- **Reality check at every milestone.** A successful policy in sim should be *replayable* on the real robot (or on a high-fidelity sim) with no immediate catastrophic failure. If it fails because of the kind of motion no real robot would produce, the sim is being exploited.
- **Simulator-exploit audit.** Monthly: hand-roll a diverse set of policy evaluations; look for impossible-motion signatures (infinite joint velocity, geometry penetration, contact-force spikes >> task norm).

## Shaping with discipline — the Ng–Harada–Russell theorem

The theorem: if a shaped reward `R'(s, a, s') = R(s, a, s') + γ Φ(s') − Φ(s)` for some potential function `Φ: S → R`, then the optimal policy under `R'` is the same as under `R`. Potential-based shaping is **policy-invariant** — it changes only the learning dynamics, not the optimum.

Shaping terms that are **not** of this form can change the optimal policy. The engineer uses this as the first filter:

- **Potential-based shaping is safe.** Example: `Φ(s) = −‖end-effector − goal‖` for a reach task. Policy optimum is unchanged; learning is faster.
- **Non-potential-based shaping is suspect.** Example: a reward bonus for "gripper is open when near the object" is not a potential; it may push the optimal policy toward always-open-near-object, which may or may not be task-correct.

Not every useful shaping term is potential-based; the engineer may deliberately use a non-potential term for pedagogical reasons (a learning signal in a region the base reward is flat). The discipline: when a non-potential term is in the reward, the design doc states which policy-space it is biasing toward and why that bias is acceptable.

### Shaping checklist

- [ ] The base (sparse) reward is written down and evaluated separately.
- [ ] Each shaping term is labelled potential-based or not.
- [ ] Non-potential shaping terms have a written justification + evaluation metric.
- [ ] A **shaped-vs-sparse comparison** run is scheduled. If the sparse-reward run converges, the shaping is optional; if it does not, the shaping is doing work that must be defended.
- [ ] A **shaping-ablation** run is scheduled — drop each shaping term one at a time; measure the eval metric. Drops that do not matter are eligible for removal.

## Sparse-reward curricula

When the sparse reward is intractable alone, four scaffolds the engineer reaches for:

### 1. Automatic domain randomisation (ADR) curriculum (mod-105 ch 02)

Start with narrow DR; expand as the policy's performance crosses thresholds. Chapter-05 of mod-105 ships this. The curriculum automatically paces the task difficulty via the DR range, which for randomisable task parameters is the easy knob.

### 2. Task-stage curriculum (manual)

Break a long-horizon task into sub-tasks; train on each sub-task to a threshold; then train on the next. Classic example: *reach → grasp → lift → move → place*. Each stage's reward is unlocked when the previous stage's success rate crosses a bar. Risks: the stage transitions are a shaping choice; the policy can become brittle at the handoffs.

### 3. Difficulty curriculum (automatic)

Start with easy initial conditions (object close to gripper, goal close, low noise). As the policy succeeds, make them harder. Ride this on an online metric so it responds to actual competence, not a schedule.

### 4. Goal-relabeling / HER

Hindsight Experience Replay: in multi-goal tasks (reach-any-point), relabel failed episodes as "successful episodes of a different goal." Turns every episode into a useful training signal; a near-free sample-efficiency gain for goal-conditioned sparse-reward tasks.

### Curriculum design-review checklist

- [ ] A **no-curriculum baseline** run is scheduled (even if expected to fail) to measure curriculum value.
- [ ] The curriculum's advancement criterion is defined by a metric the reward does not optimise.
- [ ] The curriculum is **reversible** — if the policy regresses, the curriculum rolls back a stage.
- [ ] Each stage's transition is logged in the W&B run so the curve is interpretable.

## LLM-generated reward functions — Eureka and its descendants

### The pattern

An LLM is prompted with the task description, the simulator's environment API, and few-shot examples; it produces a Python reward function. The reward is evaluated by training a policy with it and reporting success. An outer loop iterates on the reward — the LLM reads the training curve + per-step reward decomposition and proposes revisions.

Ma et al. 2023's Eureka showed this outperforms engineer-written rewards on `dm_control` / Isaac tasks — not because LLMs are smarter than engineers, but because the **search over reward functions** the LLM runs is wider than any single engineer's draft.

Three descendants:

- **DrEureka** (Ma et al., RSS 2024) extends Eureka with LLM-generated **domain randomisation** configs; sim-to-real with the LLM in the loop.
- **Language to Rewards** (Yu et al., CoRL 2023) uses the LLM as a reward-model: natural-language instruction → scoring function.
- **Follow-up literature** (2024–2025) is active; the staff engineer tracks it but does not standardise on the latest unless it passes the review discipline below.

### Why the engineer still owns the reward

- **LLMs optimise the reward they are asked to write.** If the task description is ambiguous, the LLM picks the easiest-to-satisfy interpretation. A reward that optimises a near-success signal is a classic.
- **LLMs do not know your sim's bugs.** A reward that happens to exploit a contact-dynamics quirk will outperform one that doesn't; the LLM has no way of knowing it is cheating.
- **LLMs produce code that compiles, not code that is safe.** The reward function can read state the real task doesn't depend on. Unintended-channel optimisation (above) is more frequent with LLM-generated rewards than hand-written ones.

### The Eureka failure modes

1. **Specification gaming at the reward level.** The LLM writes a reward that is easy to maximise and plausibly task-relevant. The policy maximises it; the task is not solved. Mitigation: evaluate the Eureka run on the task's *success predicate*, not on the LLM-written reward.
2. **Over-fitting to the simulator.** The LLM produces a reward that exploits sim-specific quirks (contact fudging, friction model). The policy does not transfer. Mitigation: run the final Eureka reward under DR + a transfer-eval contract (mod-105 ch 07); treat the LLM-written reward as a candidate, not a deployable artefact.
3. **Irreproducibility.** LLM output depends on model version, temperature, seed, and prompt; chapter 09's provenance keys must include the LLM version and prompt hash. Without these a Eureka reward is a one-off artefact.

### The Eureka design-review discipline

- [ ] The LLM version, prompt, and seed are logged as provenance.
- [ ] The Eureka reward is **compared against the engineer's baseline reward** on the same task, with the same eval metric.
- [ ] A **transfer-eval contract** is run before the Eureka reward is accepted.
- [ ] The Eureka reward is **audited for unintended-channel reads** — every state key it reads is justified.
- [ ] A **shaped-vs-sparse comparison** is run with the Eureka reward as the shaped side.

The pattern: Eureka is a *reward proposer*; the engineer is the *reward reviewer*. The LLM lowers the cost of generating candidates; the engineer raises the cost of accepting a candidate.

## Demonstration-aware RL

Reward sparsity is the signal problem; **demonstration-aware RL** is the fix when demonstrations exist. Three production patterns:

### 1. DemoStart — demonstration-led auto-curriculum

Shah et al. 2024. The policy is trained from scratch, but episode initial conditions are drawn from a demonstration-weighted distribution: start close to demonstrated success states early; move the initial condition backwards through the demonstration as competence grows. Effectively a reversed-curriculum from the demonstrated success state to the environment's initial distribution.

Mechanism: the policy only has to learn *the last few steps* of the task initially, where the reward is dense (just finish from a near-goal state). As it learns, the task gets harder. Extremely sample-efficient on contact-rich manipulation.

### 2. Reset-from-demo (FastImitation / Montezuma's Revenge pattern)

Salimans & Chen 2018. The classic: start each episode at a state drawn from a demonstration trajectory, uniformly in `t`. Same idea as DemoStart but non-curricular: the policy immediately sees a wide variety of initial conditions, sampled from the demo.

Useful for exploration-hard tasks where the demonstration shows the policy *where* to explore from.

### 3. DAPG — Demo-Augmented Policy Gradient

Rajeswaran et al. 2018. Augment the PPO update with a BC-style term on demonstration trajectories. The policy stays close to the demos early, departs from them as the RL reward signal takes over.

### When to use which

| Pattern | Best for | Risk |
|---|---|---|
| **DemoStart** | Contact-rich tasks, sparse reward, few demos | Curriculum transitions can be brittle |
| **Reset-from-demo** | Exploration-hard tasks with demos | Depends on resettability of the sim (real robot: not an option) |
| **DAPG** | Dense-ish reward tasks with demos | BC weight tuning |
| **Hybrid BC + residual RL** (mod-106 ch 09) | Near-success demos, contact-level fix needed | Mod-106 is the authority here |
| **Offline RL + online fine-tune** (ch 05) | Large demo corpus, safety-critical | Chapter 05 is the authority |

The IL↔RL boundary runs through this chapter. The staff engineer's call: **IL alone** if demos are abundant and the task is tractable from them; **demonstration-aware RL** (one of the four patterns above) if demos exist but are insufficient; **RL from scratch with curricula** if no demos exist.

## The reward-design-review checklist

Every new RL run passes this before training starts:

- [ ] **Task success predicate** is written down separately from the shaped reward.
- [ ] **Shaping terms** are each potential-based or justified non-potential (see shaping checklist).
- [ ] **Unintended-channel audit** has been done — each state key the reward reads is justified.
- [ ] **Termination predicate** audit — success / failure / timeout each produce the correct cumulative-reward ranking.
- [ ] **Shaped-vs-sparse comparison** is scheduled.
- [ ] **Shaping ablation** is scheduled.
- [ ] **If the reward is LLM-generated:** LLM version, prompt, and seed logged; Eureka review discipline applied.
- [ ] **If a curriculum is used:** curriculum design-review checklist passed; no-curriculum baseline scheduled.
- [ ] **If demos are used:** the demo-collection provenance (mod-106 ch 06) is cited; the pattern (DemoStart / reset / DAPG) is named.
- [ ] **Metric panel** for the W&B run includes: reward decomposition per shaping term; success rate on the predicate; eval-metric the reward does not optimise; termination type histogram; (if MBRL) imagination-vs-real return.

Chapter 09's algorithm-library standard cites this checklist as part of the reward-engineering half of a design review.

## Common bugs

- **"Policy reward goes up and to the right; task success is flat."** Reward hacking; one of the four mechanisms above.
- **"Shaping ablation shows one term doing all the work."** Rename that term "the reward" and audit it accordingly.
- **"Curriculum stuck at stage N."** The advancement metric is correlated with the reward; the policy games the advancement check. Decouple the advancement metric from the reward.
- **"Eureka reward is great in sim; terrible in transfer."** The Eureka reward over-fit the sim; apply the transfer-eval contract (mod-105 ch 07).
- **"DemoStart curriculum regresses mid-training."** The curriculum advanced too fast; roll back a stage; raise the per-stage success threshold.
- **"Potential-based shaping, policy still gets stuck in a local optimum."** Potential-based shaping does not escape local optima, it only changes the learning dynamics. Combine with a curriculum or exploration bonus (RND, ICM).
- **"Reward on an F/T-equipped rig uses the force reading; the robot learns to minimise force by not moving."** Unintended-channel optimisation; add a task-progress term that force-minimisation cannot game.

## Summary

- **Reward hacking is the dominant failure mode of RL in production.** The engineer owns the defence — four mechanisms (proxy misspecification, unintended channel, termination exploitation, sim-bug exploitation) with explicit mitigations.
- **Shaping is disciplined** by Ng–Harada–Russell potential-based shaping; non-potential shaping requires a written justification and a shaped-vs-sparse comparison.
- **Sparse-reward curricula** are automatic-DR, task-stage, difficulty, or HER-style; each one has a design-review checklist.
- **LLM-generated rewards (Eureka)** are a reward *proposer*, not a reward *authoriser*; the engineer applies the review discipline (version provenance, transfer-eval contract, unintended-channel audit) before accepting.
- **Demonstration-aware RL** patterns — **DemoStart**, reset-from-demo, DAPG — cover the demos-exist-but-insufficient regime; the IL↔RL boundary runs through this chapter.
- Every new RL run passes the **reward-design-review checklist** before training starts; chapter 09's standard writes it in.

Chapter 08 picks up **benchmarking and the RL reporting standard** — MetaWorld, ManiSkill, HumanoidBench, LocoMuJoCo, dm_control, and the statistical discipline (curves, seeds, Wilson CIs, ablations) every published RL result adopts.
