# The RL Program and the Per-Task Decision Rubric

## Motivation

Mod-106 is the right starting point for this chapter even though the subject is RL. The IL program closed with a staff-level deliverable (the IL-recipe standard) and three deliberate exclusions: deep RL algorithms stayed in this module, locomotion / whole-body RL stayed in mod-110, and deep post-training on IL heads stayed with the `fine-tuning-engineer` peer. Those exclusions carve out the shape of the RL program this module authors.

Reinforcement learning is the paradigm every academic ML curriculum opens with, and the paradigm most organisations *over*-apply to robotics. At staff altitude the robotics-ML engineer does not ship "a PPO policy." They ship a standard that answers, per task family, four questions: *is RL even the right tool; which algorithm; trained offline on logged data, online in simulation, or hybrid; how do we benchmark and report the result so it survives peer review*. The rest of the module fills in each answer. This chapter writes the program, the decision rubric, and the boundaries to the rest of the curriculum.

## Learning objectives

- State the **three regimes** where RL earns its slot in this organisation's policy-training portfolio — reward-well-specified tasks, demonstration-infeasible tasks, and value-pretraining-from-logged-data pretrains.
- Name the **three algorithm families** the module ships — on-policy actor-critic (PPO), off-policy actor-critic (SAC / TD3), and offline Q-learning / advantage-weighted regression (IQL / CQL / BCQ) — and the task shape each one earns.
- Name the **model-based line** (DreamerV3) and the three regimes where it displaces model-free.
- State the **six deliverables** the module produces and how they flow into mod-108, mod-109, mod-110, mod-111, mod-112, and the `training-pipeline-engineer` / `model-evaluation-engineer` peers.
- Author a **per-task decision rubric** mapping *(task shape, demonstration budget, reward specifiability, sim fidelity, sample-efficiency bar)* to an algorithm choice.
- Pin the boundaries to mod-106 (IL), mod-110 (locomotion), mod-108 (VLA post-training), and the two peer tracks so the RL program plugs into the rest of the stack without re-authoring neighbours' work.

## Reading pointers

- Richard S. Sutton, Andrew G. Barto. *Reinforcement Learning: An Introduction*, 2nd edition. MIT Press, 2018. [Author-hosted PDF](http://incompleteideas.net/book/the-book-2nd.html). Chapters 1–8 are the next chapter of this module; chapter 1 frames the agent / environment / reward decomposition the rubric reasons against.
- Dimitri P. Bertsekas. *Reinforcement Learning and Optimal Control*. Athena Scientific, 2019. The complementary optimisation lens.
- John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, Oleg Klimov. *Proximal Policy Optimization Algorithms*. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347). The on-policy baseline the module ships in chapter 03.
- Tuomas Haarnoja, Aurick Zhou, Pieter Abbeel, Sergey Levine. *Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor*. ICML 2018. [arXiv:1801.01290](https://arxiv.org/abs/1801.01290). The off-policy baseline (continuous-action variant).
- Scott Fujimoto, Herke van Hoof, David Meger. *Addressing Function Approximation Error in Actor-Critic Methods (TD3)*. ICML 2018. [arXiv:1802.09477](https://arxiv.org/abs/1802.09477). The deterministic off-policy baseline.
- Sergey Levine, Aviral Kumar, George Tucker, Justin Fu. *Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems*. [arXiv:2005.01643](https://arxiv.org/abs/2005.01643). The canonical survey of the regime chapter 05 ships.
- Danijar Hafner, Jurgis Pasukonis, Jimmy Ba, Timothy Lillicrap. *Mastering Diverse Domains through World Models (DreamerV3)*. [arXiv:2301.04104](https://arxiv.org/abs/2301.04104). The model-based line chapter 06 ships.
- Yecheng Jason Ma, William Liang, Guanzhi Wang, De-An Huang, Osbert Bastani, Dinesh Jayaraman, Yuke Zhu, Linxi Fan, Anima Anandkumar. *Eureka: Human-Level Reward Design via Coding Large Language Models*. ICLR 2024. [arXiv:2310.12931](https://arxiv.org/abs/2310.12931). The LLM-generated reward recipe chapter 07 discusses.
- Rutav Shah et al. *DemoStart: Demonstration-led auto-curriculum applied to sim-to-real with multi-fingered robots*. 2024. [arXiv:2409.06613](https://arxiv.org/abs/2409.06613). The demonstration-aware RL pattern chapter 07 covers.
- Rishabh Agarwal, Max Schwarzer, Pablo Samuel Castro, Aaron Courville, Marc G. Bellemare. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264). The statistical-reporting discipline chapter 08 ships.

## Why RL, when the default is IL

The mod-106 program argued that IL wins the trade-off whenever the task is demonstrable, the episode is short, and the reward is hard to specify. That argument has a mirror image. RL wins the trade-off whenever the task is **not demonstrable** (an operator cannot do it well, or cannot do it at all), or the reward **is well-specified** (the engineer can write a scalar that correlates with success at every step), or the sim fidelity is high enough that a policy trained in sim will transfer. In 2026 these conditions are satisfied often enough that RL is the production tool for a specific slice of robot behaviours.

### The three regimes where RL earns its slot

1. **Reward-well-specified tasks.** Locomotion gait quality, athletic maneuvers, swerving around an obstacle, stable grasping at a known force threshold — tasks where a human can write a reward function in a few lines that correlates with success at every timestep. These are the tasks RL has decisively outperformed IL on since the 2017–2019 OpenAI Dactyl / Learning Dexterity series and the 2021 ANYmal / rsl_rl learning-to-walk-in-minutes line. Mod-110 (locomotion) consumes this module's PPO recipe for exactly these tasks.
2. **Demonstration-infeasible tasks.** In-hand reorientation at speeds the teleop rig cannot command, long-horizon exploration where no human knows the optimal policy, whole-body humanoid behaviours an operator cannot kinesthetically lead through. RL is the only tool. The reward design burden is higher (chapter 07) but there is no alternative.
3. **Value-pretraining on logged corpora.** Even when the production policy is an IL head, offline RL (chapter 05) can pretrain a value function or extract a Q-weighted BC that improves on vanilla BC. The logged demonstration corpus mod-106 ships is reusable here; the technique is cheap once the data exists.

Three regimes where RL is **not** the tool:

- **Demonstrable short-horizon manipulation.** Pick-and-place, pouring, drawer-open, folding. Mod-106 IL recipes dominate. RL is slower to converge and more expensive to maintain.
- **Rare-event safety edge-cases** where the reward signal is near-zero across normal operation. Supervised safety classifiers (mod-111) and shielding beat RL here.
- **Multi-task, cross-embodiment, language-conditioned generalists.** Mod-108 VLA fine-tune dominates. RL on logged corpora can pretrain the value function; it is not the primary training signal.

### The historical curve

- **1950s–1980s.** Classical RL from Bellman (dynamic programming) through Sutton & Barto's early TD / Q-learning work; the theory this module's chapter 02 draws from.
- **2013–2015 — Deep Q-Networks** (Mnih et al., DeepMind). RL at scale on pixel inputs, Atari-level. First credible deep-RL recipe.
- **2016–2018 — AlphaGo, AlphaZero, OpenAI Five, Dactyl.** RL at competitive-game scale and on the first dexterous-manipulation demonstration. Dactyl in particular — in-hand Rubik's cube reorientation on a Shadow hand — is the canonical "RL did what teleop could not" robotics result.
- **2017 — PPO** (Schulman et al.). The stable on-policy actor-critic that became the default for every large-scale RL project since.
- **2018 — SAC** (Haarnoja et al.) and **TD3** (Fujimoto et al.). The two off-policy continuous-action algorithms every robotics team now has in the kit.
- **2019 — BCQ** (Fujimoto et al.) opens the offline-RL regime. **CQL** (Kumar et al., 2020) and **IQL** (Kostrikov et al., 2021) make offline RL into a shippable practice.
- **2019 — DreamerV1** through **2023 — DreamerV3** (Hafner et al.). Model-based RL that is competitive on dense, pixel-based, and sparse-reward tasks at a single hyperparameter setting.
- **2021 — Learning to Walk in Minutes** (Rudin et al., ETH RSL). ANYmal quadruped policies trained in minutes on a single GPU. Validates the massively-parallel-env pattern mod-105 chapter 05 ships.
- **2023 — Eureka** (Ma et al., NVIDIA). LLM-generated reward functions that outperform engineer-written ones on dm_control / Isaac tasks. The recipe (and its failure modes) is chapter 07's subject.
- **2024 — DemoStart** (Shah et al., Google DeepMind), **FastImitation** / reset-from-demo patterns. Demonstration-aware RL closes the gap to IL on contact-rich manipulation.
- **2024–2026 — RL as an upstream to VLA.** Offline RL on Open X-Embodiment, RL fine-tunes of π0 / OpenVLA, Q-weighted value functions guiding diffusion-head sampling — all live in mod-108, with this module as their RL-algorithm substrate.

## The six module deliverables

| # | Deliverable | Shipped by chapter | Consumed by |
|---|-------------|-------------------|-------------|
| 1 | **RL algorithm catalogue** — PPO / SAC / TD3 as production-ready baselines with SB3 + CleanRL as reference impls; RLlib / Tianshou as the escalation path | Ch 03, Ch 04 | Mod-108, mod-109, mod-110, every new RL project |
| 2 | **Offline-RL recipe set** — IQL, CQL, BCQ, plus the offline-to-online fine-tune | Ch 05 | Mod-108 VLA value-pretrain; safety-critical settings in mod-111 |
| 3 | **Model-based RL recipe** — DreamerV3 and the sample-efficient-regime decision | Ch 06 | Sample-efficient real-robot training; mod-109 long-horizon |
| 4 | **Reward-engineering discipline** — shaping, curricula, Eureka LLM-rewards, DemoStart demonstration-aware RL | Ch 07 | Every RL project; mod-110 gait rewards |
| 5 | **Benchmark + reporting standard** — MetaWorld, ManiSkill, HumanoidBench, LocoMuJoCo, dm_control + curves / seeds / Wilson CIs / ablation discipline | Ch 08 | Every published RL result; mod-112 program-level reporting |
| 6 | **RL algorithm-library standard + peer hand-offs** — single-document version of (1)–(5) plus the contracts to `training-pipeline-engineer` and `model-evaluation-engineer` | Ch 09 | Mod-112 program leadership; every RL project |

## The decision rubric

A staff engineer facing a new task family asks five questions, in this order.

### Question 1 — Is the task demonstrable?

- **Yes, abundantly** (operator can produce 100+ good episodes per hour, task is short) → **IL** (mod-106). Stop. RL is not the primary tool.
- **Yes, scarcely** (a handful of good episodes exist but demo-collection is expensive) → **offline RL on the scarce demos + online fine-tune** (chapter 05), or **hybrid BC + residual RL** (mod-106 ch 09).
- **No / barely** (operator cannot do the task well, or at all) → **RL from scratch in sim** (chapters 03 / 06). Continue to question 2.

### Question 2 — On-policy or off-policy?

| Property | Favours on-policy (**PPO**) | Favours off-policy (**SAC / TD3**) |
|---|---|---|
| Sim throughput | Very high (massively-parallel envs, chapter 03) | Moderate; replay buffer helps when sim is expensive |
| Real-robot training | Avoid if possible | Preferred; replay reuses expensive real experience |
| Reward shape | Dense rewards and a well-behaved advantage | Any; SAC's entropy term helps sparse exploration |
| Hyperparameter sensitivity | High (clip range, GAE λ, LR schedule) | Moderate; SAC is the most forgiving |
| Published-recipe fit | Locomotion (Rudin et al.), Atari | MuJoCo continuous-control, offline-finetune |

Default: **PPO** for massively-parallel-sim locomotion and whole-body control (mod-110's territory), **SAC** for continuous-action real-robot or sample-efficient sim, **TD3** when you need a deterministic actor and SAC's entropy term misbehaves.

### Question 3 — Model-free or model-based?

Model-based (DreamerV3; chapter 06) earns its slot in three regimes:

- **Sample efficiency is hard-bounded** — on-robot training budget is tiny; sim is unavailable or low-fidelity.
- **Partial observability is first-class** — the recurrent world-model's belief state is a feature, not a bug.
- **A single hyperparameter setting must work across many task shapes** — DreamerV3's defaults are the most robust published.

Model-free (PPO / SAC / TD3) is the default otherwise. "Sim is cheap, I have a reward, I want a known-good recipe" → model-free.

### Question 4 — Where does the reward signal come from?

| Reward source | Chapter | Earns |
|---|---|---|
| Engineer-written, dense, carefully-shaped | Ch 07 §shaping discipline | Locomotion, reach, lift, well-defined success predicate |
| Engineer-written, sparse, with curriculum | Ch 07 §sparse-reward curricula | Long-horizon, success-only; curriculum lifts stage-by-stage |
| **LLM-generated** (Eureka) | Ch 07 §Eureka | Rapid prototyping; failure-mode-aware; must be evaluated against hand-written baselines |
| **Demonstration-aware** (DemoStart, reset-from-demo) | Ch 07 §DemoStart | Contact-rich or long-horizon tasks where sparse-reward exploration fails and a few demos exist |

Reward hacking is the single most common RL failure mode (chapter 07 is the long version). The rubric's rule-of-thumb: *if the reward can be gamed by a policy that does not solve the task, the reward is wrong*. Design, evaluate on multiple metrics the reward does not optimise, iterate.

### Question 5 — What is the benchmark + reporting regime?

| Task family | Primary benchmark | Chapter 08 role |
|---|---|---|
| Manipulation, multi-task | **MetaWorld** | Breadth; MT10 / MT50 / ML45 |
| Manipulation, visuomotor, long-horizon | **ManiSkill** (SAPIEN) | Visuomotor + large-scale eval |
| Humanoid whole-body | **HumanoidBench** | Whole-body benchmark the field standardised on |
| Locomotion | **LocoMuJoCo** | Imitation-aware locomotion benchmark |
| Classic continuous control | **dm_control** suite | PPO / SAC / TD3 sanity-check; algorithm-development baseline |

Every published RL result adopts the chapter-08 reporting discipline: **5+ seeds**, Wilson or Clopper-Pearson confidence intervals on success rate, bootstrap CIs on return, aggregate metrics via **`rliable`** (Agarwal et al., NeurIPS 2021), ablations on exactly one hyperparameter at a time. Chapter 09 pins this as the standard.

## Where the module meets the rest of the stack

```
                     +-----------------------------+
                     | Mod-104 — simulators         |
                     | Mod-105 — sim-to-real +      |
                     | massively-parallel harness   |
                     +--------------+---------------+
                                    | consumed
                                    v
    +-----------------+   +-------------------------------+   +----------------+
    | Mod-106 — IL +  |-->| Mod-107 — RL for robots       |<--| Mod-102 / 103 |
    | demos           |   | (THIS MODULE)                 |   | dynamics +    |
    +-----------------+   |                               |   | state est.    |
                          | • decision rubric             |   +----------------+
                          | • S&B foundations             |
                          | • PPO / SAC / TD3 catalogue   |
                          | • RLlib / Tianshou escalation |
                          | • offline RL (IQL/CQL/BCQ)    |
                          | • DreamerV3 model-based       |
                          | • reward-engineering          |
                          | • benchmark + reporting std   |
                          | • algorithm-library standard  |
                          +---------+---------------------+
                                    | consumed by
     +------------------------------+--------------------+
     v                              v                    v
+-----------+   +----------------+   +----------------+   +----------------+
| Mod-108   |   | Mod-109        |   | Mod-110        |   | Mod-111        |
| VLA /     |   | Manipulation   |   | Locomotion /   |   | Deployment +   |
| foundation|   | at depth       |   | whole-body     |   | safety         |
| models    |   |                |   | control        |   |                |
+-----+-----+   +--------+-------+   +--------+-------+   +--------+-------+
      |                  |                    |                     |
      +------------------+--------------------+---------------------+
                                  |
                                  v
                 +------------------------------+
                 | Mod-112 — program leadership |
                 | (quarterly reporting + std)  |
                 +------------------------------+
```

- **Upstream to mod-105 chapter 05** (massively-parallel RL harness). That chapter wrote the MJX / Isaac Lab training *loop*; this module writes the *algorithm* that runs inside the loop.
- **Upstream to mod-106 chapters 02, 09** (BC baseline, hybrid BC + residual RL). Offline RL (chapter 05 of this module) and the residual-RL recipe are the IL↔RL boundary.
- **Downstream to mod-108.** The offline-RL recipe from chapter 05 pretrains value functions on logged corpora the VLA consumes; the reward-engineering discipline from chapter 07 governs any RL fine-tune of a VLA head.
- **Downstream to mod-109 / mod-110.** Manipulation at depth and locomotion / whole-body control consume this module's **PPO** and **SAC** recipes directly; mod-110 is more than half RL-trained.
- **Downstream to mod-111.** The sim-to-real eval contract (mod-105 ch 07) consumes any RL-trained checkpoint; this module's reporting standard (chapter 08) is the published-result contract the eval ingests.
- **Sideways to `training-pipeline-engineer` peer** (level 25). That peer owns the distributed-training *platform* — the Kubernetes / Slurm job templates, the shared dataset layout, the model-registry integration, the checkpoint-store conventions. This module writes the RL-job contract (chapter 09) that the peer's platform runs.
- **Sideways to `model-evaluation-engineer` peer** (level 30). That peer owns the organisation's benchmark / statistical methodology at breadth — the generic `rliable`-style aggregation, the sweep-design conventions, the significance-test recipes. This module writes the *robotics-specific* benchmark portfolio and the per-algorithm reporting template; the deep statistical methodology defers to the peer.

## Common bugs the engineer debugs quarterly

- **"PPO reward is up and to the right, policy is useless on the real robot."** Reward hacking. The reward correlates with something *not* success. Chapter 07 is the long version; the shaping discipline says *evaluate on a metric the reward does not optimise, every run*.
- **"SAC learns in 1M env-steps in sim, learns nothing in 100k on-robot."** Replay-buffer bootstrapping bias plus bad entropy coefficient. Chapter 03's SAC checklist walks the fix.
- **"Offline RL beats behavioral cloning in sim but regresses on the real robot."** Conservatism was tuned for a sim-task-distribution the real deployment is OOD to. Chapter 05 ships the offline-to-online fine-tune pattern as the production answer.
- **"DreamerV3 trains in sim; we cannot explain *why* it works when we show it to the safety reviewer."** World-model interpretability is not free. Chapter 06 flags this and walks the mitigations.
- **"Published paper claims N% success on MetaWorld; we cannot reproduce."** Seed cherry-picking. Chapter 08's reporting standard requires 5+ seeds with IQM + Wilson CI; the paper's number is almost certainly inside your CI.
- **"Two engineers on the same team trained 'the same' PPO and got different numbers."** Config-hash discipline missing. Chapter 09's algorithm-library standard enforces the same provenance keys mod-105 ch 07 required.
- **"Eureka-generated reward produced a world-class policy on a task we then realised was not the task we meant."** The LLM optimised the written reward; the written reward was underspecified. Chapter 07 §Eureka failure modes is explicit about this.

## Summary

- RL earns its slot where IL cannot — **reward-well-specified** tasks, **demonstration-infeasible** tasks, and **value-pretraining** on logged corpora. Everywhere else, mod-106's IL program is the default.
- The module ships **three algorithm families** (on-policy PPO; off-policy SAC / TD3; offline IQL / CQL / BCQ) plus the **model-based DreamerV3** line; the per-task rubric picks between them on sample efficiency, sim throughput, reward shape, and demonstration availability.
- The module ships **six deliverables**: algorithm catalogue, offline-RL recipe set, model-based recipe, reward-engineering discipline, benchmark + reporting standard, and the RL algorithm-library standard plus peer hand-offs.
- Boundaries: **mod-105** is upstream (training harness); **mod-106** is sideways (IL baseline + hybrid recipe); **mod-108 / 109 / 110 / 111** are downstream; the **`training-pipeline-engineer` peer** owns the distributed-training platform; the **`model-evaluation-engineer` peer** owns the deep statistical methodology.

Chapter 02 reads **Sutton & Barto** chapters 1–8 at the depth the rest of the module assumes — the MDP, value functions, policy gradients, TD learning, and the planning / learning distinction DreamerV3 sits on.
