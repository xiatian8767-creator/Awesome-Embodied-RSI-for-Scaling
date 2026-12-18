<div align="center">

# Awesome Embodied RSI for Scaling

**A Curated Resource List for *Embodied Recursive Self-Improvement for Scaling: Mechanisms, Evidence, and Open Questions***

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Core Studies](https://img.shields.io/badge/Core_RSI_Studies-50-2b6cb0?style=flat-square)](#taxonomy-overview)
[![Total Papers](https://img.shields.io/badge/Total_References-114-2f855a?style=flat-square)](#contents)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-d69e2e?style=flat-square)](CONTRIBUTING.md)

**[English](README.md)** | [简体中文](README_zh.md)

<img src="assets/fig1_overview.jpg" alt="Embodied RSI as a route to scaling" width="95%" />

*Embodied RSI as a route to scaling: Harness coordinates execution, recovery, and checks; Environment sustains and expands practice; Optimizer converts experience into retained improvements in behavior and learning procedures.*

</div>

---

## Overview

Scaling embodied intelligence across growing ranges of objects, scenes, and tasks faces a central bottleneck: **sustaining useful physical experience**. Better task execution alone does not eliminate the recurring work of resetting scenes, judging outcomes, preparing new practice, or choosing how to learn.

**Embodied Recursive Self-Improvement (RSI)** investigates how acquired capabilities can perform and progressively improve these supporting functions so that additional robot operation and computation yield broader, retained capabilities without proportional increases in human preparation and guidance.

This repository organizes all **114 papers** cited in the survey — including **50 core robot RSI studies** (public by 4 November 2026) and **64 foundational, related-mechanism, benchmark, and human-teaching works** — around three interacting functional components and two reuse modes:

- **Harness** *(more tasks from learned skills)* — coordinates skill composition, execution monitoring, skill/memory reuse, and validated program repair.
- **Environment** *(more practice per robot hour)* — sustains practice via resets, outcome judging & failure alarms, task/scene generation, and predictive world models.
- **Optimizer** *(more learning from each run)* — converts mixed-quality experience into policy updates, successor data, pretrained policy adaptation, revised training procedures, and retained capabilities.
- **Reuse Modes**:
  - `● R` (**Recursive Reuse**, 34/50 studies): retained outcomes are reused *beyond* executing the original task (e.g., demonstration generation, learned resets, callable skills, revised reward/training code).
  - `○ I` (**Iterative Improvement**, 16/50 studies): updated policies or planning models re-execute and refine the same task.

---

## Contents

- [Taxonomy Overview](#taxonomy-overview)
- [1. Foundations, Scaling Laws & Surveys](#1-foundations-scaling-laws--surveys)
- [2. Harness: Turning Execution into Reusable Capability](#2-harness-turning-execution-into-reusable-capability)
- [3. Environment: Sustaining and Expanding Useful Practice](#3-environment-sustaining-and-expanding-useful-practice)
- [4. Optimizer: Improving Behavior and Its Learning Process](#4-optimizer-improving-behavior-and-its-learning-process)
- [5. Applications, Benchmarks & Empirical Evidence](#5-applications-benchmarks--empirical-evidence)
- [6. Human Input & Controlled Evaluation Protocol](#6-human-input--controlled-evaluation-protocol)
- [Contributing](#contributing)

---

## Taxonomy Overview

<div align="center">
  <img src="assets/fig2_taxonomy.png" alt="Taxonomy of 50 Core Embodied RSI Studies" width="88%" />
</div>

| Component | Core Studies | Type R (Recursive Reuse) | Type I (Iterative Improvement) | Related Methods Discussed |
| :--- | :---: | :---: | :---: | :---: |
| **[Harness](#2-harness-turning-execution-into-reusable-capability)** | 12 | 12 | 0 | 16 |
| **[Environment](#3-environment-sustaining-and-expanding-useful-practice)** | 18 | 12 | 6 | 12 |
| **[Optimizer](#4-optimizer-improving-behavior-and-its-learning-process)** | 20 | 10 | 10 | 15 |
| **Foundations, Surveys, Benchmarks & Human Input** | — | — | — | 21 |
| **Total** | **50** | **34** | **16** | **64** *(114 papers total)* |

---

## 1. Foundations, Scaling Laws & Surveys

### Scaling Laws, Coverage & Transfer
- **Kaplan et al.** — [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) *(arXiv 2020)* `[1]` — Neural language model scaling laws relating loss to data, parameters, and compute.
- **Chinchilla** — [Training Compute-Optimal Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2022/file/c1e2faff6f588870935f114ebe04a3e5-Paper-Conference.pdf) *(NeurIPS 2022)* `[2]` — Compute-optimal training scaling laws for large language models.
- **Data Scaling Laws in IL** — [Data Scaling Laws in Imitation Learning for Robotic Manipulation](https://proceedings.iclr.cc/paper_files/paper/2025/hash/88b7b2c896506daabc8d3fd587055167-Abstract-Conference.html) *(ICLR 2025)* `[3]` — Empirical power-law gap reduction with object/environment coverage in robotic manipulation.
- **Open X-Embodiment / RT-X** — [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://robotics-transformer-x.github.io/) *(ICRA 2024)* `[4]` — Large-scale multi-embodiment robotic datasets and cross-embodiment positive transfer.
- **Embodiment Scaling Laws** — [Towards Embodiment Scaling Laws in Robot Locomotion](https://proceedings.mlr.press/v305/ai25a.html) *(CoRL 2025)* `[12]` — Scaling training morphologies for held-out body transfer in robot locomotion.
- **SPOC** — [SPOC: Imitating Shortest Paths in Simulation Enables Effective Navigation and Manipulation in the Real World](https://openaccess.thecvf.com/content/CVPR2024/html/Ehsani_SPOC_Imitating_Shortest_Paths_in_Simulation_Enables_Effective_Navigation_and_CVPR_2024_paper.html) *(CVPR 2024)* `[64]` — Scaling simulation house coverage (100 to 10,000 houses) improves unseen-house object navigation.
- **DAgger** — [A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning](https://proceedings.mlr.press/v15/ross11a.html) *(AISTATS 2011)* `[5]` — Foundational interactive imitation learning addressing covariate shift via expert queries.

### Related Surveys
- **Robot RL Survey** — [Reinforcement Learning in Robotics: A Survey](https://doi.org/10.1177/0278364913495721) *(IJRR 2013)* `[7]` — Classic survey of reinforcement learning in robotics.
- **Foundation Models in Robotics** — [Foundation Models in Robotics: Applications, Challenges, and the Future](https://doi.org/10.1177/02783649241281508) *(IJRR 2025)* `[8]` — Survey of foundation models for robotic perception, planning, and control.
- **Continual Learning Survey** — [A Comprehensive Survey of Continual Learning: Theory, Method and Application](https://doi.org/10.1109/TPAMI.2024.3367329) *(IEEE TPAMI 2024)* `[9]` — Comprehensive survey of continual learning theory, methods, and retention.
- **Physical AI RSI (Luo et al.)** — [Toward Recursive Self-Improvement in Physical AI](https://arxiv.org/abs/2610.29677v1) *(arXiv 2026)* `[10]` — Toward recursive self-improvement in physical AI.
- **Physical AI RSI (Han et al.)** — [Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation](https://arxiv.org/abs/2610.38266v1) *(arXiv 2026)* `[11]` — Recursive self-improvement in physical AI: mechanisms, evidence, and evaluation.

---

## 2. Harness: Turning Execution into Reusable Capability

<div align="center">
  <img src="assets/fig3_harness.png" alt="Harness Mechanisms and Methods" width="92%" />
</div>

### Core Studies (12)

| Study | Mechanism | Type | Also in | Venue | Key Contribution |
| :--- | :--- | :---: | :---: | :--- | :--- |
| [**BOSS**](https://proceedings.mlr.press/v229/zhang23a.html) `[73]` | Compose & chain skills | ● **R** | — | CoRL 2023 | Chains practiced skills into longer-horizon skills with LLM guidance. |
| [**DROC**](https://arxiv.org/abs/2311.10678) `[66]` | Store & reuse skills/memory | ● **R** | — | ICRA 2024 | Distills generalizable constraints from online language corrections into retrievable memory. |
| [**GOLLUM**](https://doi.org/10.1177/02783649251336385) `[58]` | Store & reuse skills/memory | ● **R** | — | IJRR 2025 | Growable neural locomotion modules that expand for new terrains and retain prior terrains. |
| [**LYRA**](https://arxiv.org/abs/2509.18597) `[67]` | Store & reuse skills/memory | ● **R** | — | IEEE RA-L 2026 | Human-guided lifelong code generation recalling and combining modular manipulation skills. |
| [**HarnessPAI**](https://arxiv.org/abs/2609.29166v2) `[19]` | Store & reuse skills/memory | ● **R** | — | arXiv 2026 | Separates workflow-node-indexed problem–repair records from executable code for evolving harnesses. |
| [**PyRUA-REAL**](https://arxiv.org/abs/2611.06768v1) `[86]` | Store & reuse skills/memory | ● **R** | — | arXiv 2026 | Stores and reuses executable skill programs for real-world exploration and adaptive RSI. |
| [**AdaRSI**](https://arxiv.org/abs/2610.20474v2) `[47]` | Diagnose & revise programs | ● **R** | Optimizer | arXiv 2026 | Revises instructions/order and uses temporary probe fits to selectively train substep specialists. |
| [**EmbodiedSmith**](https://arxiv.org/abs/2610.07969v1) `[83]` | Diagnose & revise programs | ● **R** | Environment | arXiv 2026 | Revises skill plans from execution feedback within a simulation RSI data/scene flywheel. |
| [**ETM**](https://arxiv.org/abs/2610.12369v1) `[84]` | Diagnose & revise programs | ● **R** | — | arXiv 2026 | Embodied Turing Machines: stateful executable code routines revised across robot RSI cycles. |
| [**PhysEvo**](https://arxiv.org/abs/2610.08995) `[85]` | Diagnose & revise programs | ● **R** | — | arXiv 2026 | Diagnoses failures and revises shared physical execution routines and workflows. |
| [**Robo-COP**](https://arxiv.org/abs/2610.09228v1) `[87]` | Diagnose & revise programs | ● **R** | — | CoRL Workshops 2026 | Co-evolves robot orchestrators and low-level policies through deployment with regression checks. |
| [**RoboRSI**](https://arxiv.org/html/2610.12424v1) `[20]` | Diagnose & revise programs | ● **R** | Optimizer | arXiv 2026 | Traces calls to the earliest failing responsibility, repairs branches, and replay/regression-tests before release. |


### Related Harness Methods (16)

- **§2.1 Compose Skills into Tasks**
  - **SayCan** — [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://proceedings.mlr.press/v205/ichter23a.html) *(CoRL 2023)* `[13]` — Grounds language instructions in executable robotic affordances.
  - **Code as Policies** — [Code as Policies: Language Model Programs for Embodied Control](https://doi.org/10.1109/ICRA48891.2023.10160591) *(ICRA 2023)* `[14]` — Generates reusable robot control programs from language models.
  - **ProgPrompt** — [ProgPrompt: Generating Situated Robot Task Plans using Large Language Models](https://ieeexplore.ieee.org/document/10161317) *(ICRA 2023)* `[93]` — Generates situated programmatic robot task plans.
  - **LLM+P** — [LLM+P: Empowering Large Language Models with Optimal Planning Proficiency](https://arxiv.org/abs/2304.11477v3) *(arXiv 2023)* `[94]` — Translates language tasks into symbolic PDDL problems for optimal planning.
  - **VoxPoser** — [VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models](https://proceedings.mlr.press/v229/huang23b.html) *(CoRL 2023)* `[92]` — Composes 3D value maps for spatial manipulation goals.
  - **PaLM-E** — [PaLM-E: An Embodied Multimodal Language Model](https://proceedings.mlr.press/v202/driess23a.html) *(ICML 2023)* `[95]` — Embodied multimodal language model linking perception and language to control.
  - **RT-H** — [RT-H: Action Hierarchies Using Language](https://www.roboticsproceedings.org/rss20/p049.html) *(RSS 2024)* `[96]` — Connects language hierarchies to low-level robotic action execution.
- **§2.2 Monitor Execution and Recover**
  - **Inner Monologue** — [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://proceedings.mlr.press/v205/huang23c.html) *(CoRL 2023)* `[15]` — Feeds outcome checks, scene feedback, and human input back into planning.
  - **LLM-Planner** — [LLM-Planner: Few-Shot Grounded Planning for Embodied Agents with Large Language Models](https://openaccess.thecvf.com/content/ICCV2023/papers/Song_LLM-Planner_Few-Shot_Grounded_Planning_for_Embodied_Agents_with_Large_Language_ICCV_2023_paper.pdf) *(ICCV 2023)* `[97]` — Few-shot grounded planning with dynamic replanning from execution feedback.
  - **REFLECT** — [REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction](https://proceedings.mlr.press/v229/liu23g.html) *(CoRL 2023)* `[98]` — Summarizes multimodal robot execution records for failure explanation and correction.
  - **DoReMi** — [DoReMi: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment](https://ieeexplore.ieee.org/document/10802284) *(IROS 2024)* `[99]` — Detects and recovers from plan-execution misalignment during rollouts.
  - **Code-as-Monitor** — [Code-as-Monitor: Constraint-Aware Visual Programming for Reactive and Proactive Robotic Failure Detection](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhou_Code-as-Monitor_Constraint-aware_Visual_Programming_for_Reactive_and_Proactive_Robotic_Failure_CVPR_2025_paper.pdf) *(CVPR 2025)* `[100]` — Constraint-aware visual programming for reactive and proactive failure monitoring.
- **§2.3 Store and Reuse Skills and Memory**
  - **Reflexion** — [Reflexion: Language Agents with Verbal Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html) *(NeurIPS 2023)* `[16]` — Verbal reinforcement learning retaining episodic reflections across trials.
  - **ExpeL** — [ExpeL: LLM Agents Are Experiential Learners](https://ojs.aaai.org/index.php/AAAI/article/view/29936) *(AAAI 2024)* `[17]` — Extracts reusable rules and retrieves past experiential trajectories.
  - **TidyBot** — [TidyBot: Personalized Robot Assistance with Large Language Models](https://doi.org/10.1007/s10514-023-10139-z) *(Autonomous Robots 2023)* `[101]` — Summarizes and reuses personalized user preferences for household robotics.
  - **Voyager** — [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://openreview.net/forum?id=ehfRiF0R3a) *(TMLR 2024)* `[18]` — Open-ended lifelong agent storing and composing executable skill libraries in Minecraft.

---

## 3. Environment: Sustaining and Expanding Useful Practice

<div align="center">
  <img src="assets/fig4_environment.png" alt="Environment Mechanisms and Methods" width="92%" />
</div>

### Core Studies (18)

| Study | Mechanism | Type | Also in | Venue | Key Contribution |
| :--- | :--- | :---: | :---: | :--- | :--- |
| [**QT-Opt**](https://proceedings.mlr.press/v87/kalashnikov18a.html) `[6]` | Reset & keep practicing | ○ **I** | — | CoRL 2018 | Scalable vision-based off-policy RL grasping supported by fixed bin reset infrastructure. |
| [**MTRF**](https://arxiv.org/abs/2104.11203) `[22]` | Reset & keep practicing | ● **R** | — | ICRA 2021 | Reset-free RL using a human-specified graph of mutually resetting complementary tasks. |
| [**MEDAL++**](https://proceedings.mlr.press/v229/sharma23b.html) `[23]` | Reset & keep practicing | ● **R** | — | CoRL 2023 | Alternates forward and backward visuomotor policies while updating discriminators on new states. |
| [**RoboFuME**](https://doi.org/10.1109/ICRA57147.2024.10610421) `[24]` | Reset & keep practicing | ● **R** | — | ICRA 2024 | Shares an instruction-conditioned policy across forward/reverse tasks with VLM-pretrained rewards. |
| [**Robot Trains Robot**](https://proceedings.mlr.press/v305/hu25a.html) `[80]` | Reset & keep practicing | ○ **I** | — | CoRL 2025 | Uses a supporting robot to physically assist and adapt humanoid policies in the real world. |
| [**RoboClaw**](https://arxiv.org/abs/2603.11558v3) `[89]` | Reset & keep practicing | ● **R** | Harness | arXiv 2026 | Agentic long-horizon framework that monitors execution and restores workcells so collection continues. |
| [**ReLMM**](https://proceedings.mlr.press/v164/sun22a.html) `[55]` | Judge outcomes & flag failures | ● **R** | — | CoRL 2022 | Autonomous mobile manipulation RL where grasping outcomes supply reward feedback for navigation. |
| [**ARMADA**](https://arxiv.org/abs/2510.02298) `[78]` | Judge outcomes & flag failures | ● **R** | — | IEEE RA-L 2026 | Autonomous online failure detection alarms requesting human shared control for scalable adaptation. |
| [**HELP**](https://arxiv.org/abs/2607.09776v2) `[70]` | Judge outcomes & flag failures | ● **R** | — | arXiv 2026 | Failure alarms, rollout segmentation, and remote recovery demonstrations for human-efficient post-training. |
| [**EES**](https://www.roboticsproceedings.org/rss20/p040.html) `[56]` | Select tasks & generate scenes | ● **R** | — | RSS 2024 | Allocates idle practice by competence to parameterized skills later called by a task planner. |
| [**Eurekaverse**](https://proceedings.mlr.press/v270/liang25a.html) `[57]` | Select tasks & generate scenes | ● **R** | — | CoRL 2025 | LLM-generated environment and terrain curricula for legged locomotion. |
| [**SOAR**](https://proceedings.mlr.press/v270/zhou25b.html) `[36]` | Select tasks & generate scenes | ○ **I** | Optimizer | CoRL 2025 | Proposes real-scene tasks via foundation models, filters rollouts by predicted success, and relabels goals. |
| [**FIND**](https://arxiv.org/abs/2609.32069v2) `[88]` | Select tasks & generate scenes | ● **R** | — | arXiv 2026 | Agentic real-world RL actively discovering tasks a VLA cannot yet solve and practicing them. |
| [**PDDM**](https://proceedings.mlr.press/v100/nagabandi20a.html) `[72]` | Predict with learned models | ○ **I** | — | CoRL 2020 | Learns deep dynamics models from physical transitions for planning dexterous manipulation. |
| [**DayDreamer**](https://proceedings.mlr.press/v205/wu23c.html) `[32]` | Predict with learned models | ● **R** | — | CoRL 2023 | Updates a latent world model from physical experience and trains controllers on imagined rollouts. |
| [**SILVR**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cde874a797a8300da693d5e412b7fdc0-Abstract-Conference.html) `[33]` | Predict with learned models | ○ **I** | — | ICLR 2026 | Self-improving visual planning loop predicting video plans and inferring actions via inverse dynamics. |
| [**RISE**](https://www.roboticsproceedings.org/rss22/p012.html) `[34]` | Predict with learned models | ○ **I** | Optimizer | RSS 2026 | Combines short imagined rollouts from a compositional world model with offline physical experience. |
| [**World-VLA-Loop**](https://arxiv.org/abs/2602.06508v2) `[28]` | Predict with learned models | ● **R** | — | arXiv 2026 | Closed-loop co-learning of a video world model and VLA policy using real rollouts to fix model drift. |


### Related Environment Methods (12)

- **§3.1 Reset and Keep Practicing**
  - **Leave No Trace** — [Leave No Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning](https://openreview.net/forum?id=S1vuO-bCW) *(ICLR 2018)* `[21]` — Jointly learns task and reset policies, using reset-value estimates to trigger safe recovery.
  - **VaPRL** — [Autonomous Reinforcement Learning via Subgoal Curricula](https://proceedings.neurips.cc/paper/2021/hash/99c83c904d0d64fbef50d919a5c66a80-Abstract.html) *(NeurIPS 2021)* `[102]` — Autonomous reinforcement learning via value-accelerated subgoal curricula.
  - *(See also [EARL](#benchmarks--evaluation-suites-7) `[25]` for autonomous RL evaluation with minimal human resets.)*
- **§3.2 Judge Outcomes and Flag Failures**
  - **RoboCLIP** — [RoboCLIP: One Demonstration is Enough to Learn Robot Policies](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ae54ce310476218f26dd48c1626d5187-Abstract-Conference.html) *(NeurIPS 2023)* `[103]` — Computes zero-shot reward signals from vision–language embeddings using a single demonstration.
  - **RL-VLM-F** — [RL-VLM-F: Reinforcement Learning from Vision Language Foundation Model Feedback](https://proceedings.mlr.press/v235/wang24bn.html) *(ICML 2024)* `[27]` — Learns reward functions from vision–language foundation model preferences.
- **§3.3 Select Tasks and Generate Scenes**
  - **GoalGAN** — [Automatic Goal Generation for Reinforcement Learning Agents](https://proceedings.mlr.press/v80/florensa18a.html) *(ICML 2018)* `[29]` — Generates intermediate-difficulty goals tailored to the learner’s current competence.
  - **ALP-GMM** — [Teacher algorithms for curriculum learning of Deep RL in continuously parameterized environments](https://proceedings.mlr.press/v100/portelas20a.html) *(CoRL 2020)* `[30]` — Allocates curriculum practice based on absolute learning progress.
  - **PAIRED** — [Emergent Complexity and Zero-shot Transfer via Unsupervised Environment Design](https://proceedings.neurips.cc/paper/2020/hash/985e9a46e10005356bbaf194249f6856-Abstract.html) *(NeurIPS 2020)* `[104]` — Unsupervised environment design generating minimax-regret challenges.
  - **Enhanced POET** — [Enhanced POET: Open-Ended Reinforcement Learning through Unbounded Invention of Learning Challenges and their Solutions](https://proceedings.mlr.press/v119/wang20l.html) *(ICML 2020)* `[105]` — Open-ended co-evolution of environmental challenges and agent solutions.
  - **AutoRT** — [AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents](https://openreview.net/forum?id=DYcCveNeR1) *(ICRA Workshop 2024)* `[106]` — Orchestrates large-scale real-world task proposals using embodied foundation models.
  - **GenSim** — [GenSim: Generating Robotic Simulation Tasks via Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/file/143ea4a156ef64f32d4d905206cf32e1-Paper-Conference.pdf) *(ICLR 2024)* `[107]` — Generates diverse robotic simulation tasks automatically via LLMs.
  - **RoboGen** — [RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation](https://proceedings.mlr.press/v235/wang24cc.html) *(ICML 2024)* `[108]` — Generative simulation pipeline creating tasks, scenes, and training supervision.
- **§3.4 Predict with Learned Models**
  - **DreamerV3** — [Mastering diverse control tasks through world models](https://www.nature.com/articles/s41586-025-08744-2) *(Nature 2025)* `[109]` — General-purpose latent world model mastering diverse control tasks via imagination.

---

## 4. Optimizer: Improving Behavior and Its Learning Process

<div align="center">
  <img src="assets/fig5_optimizer.png" alt="Optimizer Mechanisms and Methods" width="92%" />
</div>

### Core Studies (20)

| Study | Mechanism | Type | Also in | Venue | Key Contribution |
| :--- | :--- | :---: | :---: | :--- | :--- |
| [**RLIF**](https://openreview.net/forum?id=oLLZhbBSOU) `[74]` | Learn from runs & corrections | ○ **I** | — | ICLR 2024 | Formulates interactive imitation learning from human interventions as reinforcement learning. |
| [**HIL-SERL**](https://doi.org/10.1126/scirobotics.ads5033) `[26]` | Learn from runs & corrections | ○ **I** | Environment | Science Robotics 2025 | Human-in-the-loop sample-efficient RL with learned success classifiers and mixed demo/online replay. |
| [**Mirchandani et al.**](https://proceedings.mlr.press/v270/mirchandani25a.html) `[54]` | Learn from runs & corrections | ○ **I** | — | CoRL 2025 | Empirical study of autonomous data collection rounds (e.g., HangTape), revealing non-monotonic gains. |
| [**Sirius**](https://journals.sagepub.com/doi/10.1177/02783649241273901) `[37]` | Learn from runs & corrections | ○ **I** | — | IJRR 2025 | Learns from human deployment interventions by upweighting corrective windows and replaying prior data. |
| [**RaC**](https://arxiv.org/abs/2509.07953) `[81]` | Learn from runs & corrections | ○ **I** | — | IEEE T-RO 2026 | Scales recovery and correction trajectories from human interventions for long-horizon manipulation. |
| [**π\*0.6 / RECAP**](https://arxiv.org/html/2511.14759v2) `[41]` | Learn from runs & corrections | ○ **I** | — | arXiv 2025 | Advantage-conditioned flow-matching VLA learning from autonomous runs and interventions. |
| [**Learning while Deploying**](https://arxiv.org/abs/2605.00416v4) `[90]` | Learn from runs & corrections | ○ **I** | — | arXiv 2026 | Fleet-scale reinforcement learning continuously updating generalist robot policies during deployment. |
| [**Pinto & Gupta**](https://doi.org/10.1109/ICRA.2016.7487517) `[71]` | Earlier policies supply data | ● **R** | — | ICRA 2016 | Self-supervised grasping over 50K tries and 700 robot hours where trained models select hard attempts. |
| [**RoboCat**](https://openreview.net/forum?id=vsCpILiWHu) `[35]` | Earlier policies supply data | ● **R** | — | TMLR 2023 | Adapted specialist policies generate relabeled autonomous trajectories to train a stronger generalist. |
| [**CASHER**](https://www.roboticsproceedings.org/rss21/p025.html) `[31]` | Earlier policies supply data | ● **R** | Environment | RSS 2025 | Reuses a generalist in scanned digital twins to bootstrap local policies and distill data into the next generalist. |
| [**RLDG**](https://www.roboticsproceedings.org/rss21/p028.html) `[75]` | Earlier policies supply data | ● **R** | — | RSS 2025 | Distills trajectories from RL-trained specialist policies into generalist robot policies. |
| [**SRDF**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3b00f67a2e03916b26f56b66b38445f7-Abstract-Conference.html) `[76]` | Earlier policies supply data | ● **R** | — | ICLR 2025 | Self-refining data flywheel for language-guided navigation where two models relabel each other’s data. |
| [**DexFlyWheel**](https://papers.nips.cc/paper_files/paper/2025/hash/066c5542795287822f4f076cf330e5a2-Abstract-Conference.html) `[79]` | Earlier policies supply data | ● **R** | — | NeurIPS 2025 | Scalable self-improving data generation flywheel using residual/expert policies for dexterous hands. |
| [**SELFI**](https://proceedings.mlr.press/v270/hirose25a.html) `[77]` | Adapt pretrained policies | ○ **I** | — | CoRL 2025 | Autonomous online RL self-improvement for vision-based social navigation from own rollouts. |
| [**Self-Improving EFMs**](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a3ac59dc0bf607fa35535f546110fc34-Abstract-Conference.html) `[82]` | Adapt pretrained policies | ○ **I** | — | NeurIPS 2025 | Online reinforcement learning to self-improve embodied foundation models from autonomous rollouts. |
| [**SOE**](https://arxiv.org/abs/2509.19292v1) `[43]` | Adapt pretrained policies | ● **R** | — | arXiv 2025 | Learns an on-manifold latent exploration branch to collect informative data for updating the base policy. |
| [**Q-Planning**](https://arxiv.org/abs/2608.21204) `[91]` | Adapt pretrained policies | ○ **I** | — | arXiv 2026 | Reweights a frozen pretrained policy using a lightweight off-policy Q-function for self-improvement. |
| [**Eureka**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/70c26937fbf3d4600b69a129031b66ec-Abstract-Conference.html) `[45]` | Revise rewards & training | ● **R** | — | ICLR 2024 | Iteratively revises executable reward code from policy-training outcomes and reward statistics. |
| [**DrEureka**](https://www.roboticsproceedings.org/rss20/p094.html) `[46]` | Revise rewards & training | ● **R** | — | RSS 2024 | Uses policy probes to guide LLM-configured domain randomization before sim-to-real transfer. |
| [**ENPIRE**](https://openreview.net/forum?id=0cK9Wf9Eeq) `[48]` | Revise rewards & training | ● **R** | — | CoRL 2026 | Robot–agent teams revise and benchmark training code directly through real-world robot experiments. |


### Related Optimizer Methods (15)

- **§4.1 Learn Values from Failures & Offline-to-Online RL**
  - **SAC** — [Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor](https://proceedings.mlr.press/v80/haarnoja18b.html) *(ICML 2018)* `[110]` — Off-policy maximum-entropy actor–critic reinforcement learning.
  - **AWAC** — [AWAC: Accelerating Online Reinforcement Learning with Offline Datasets](https://arxiv.org/abs/2006.09359v6) *(arXiv 2021)* `[40]` — Advantage-weighted actor–critic accelerating online RL with offline data.
  - **RLPD** — [Efficient Online Reinforcement Learning with Offline Data](https://proceedings.mlr.press/v202/ball23a.html) *(ICML 2023)* `[38]` — Sample-efficient online RL mixing prior offline data and online replay equally.
  - **Cal-QL** — [Cal-QL: Calibrated Offline RL Pre-Training for Efficient Online Fine-Tuning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/c44a04289beaf0a7d968a94066a1d696-Abstract-Conference.html) *(NeurIPS 2023)* `[39]` — Calibrated offline Q-learning pre-training for stable online fine-tuning.
  - **IBRL** — [Imitation Bootstrapped Reinforcement Learning](https://www.roboticsproceedings.org/rss20/p056.pdf) *(RSS 2024)* `[111]` — Imitation-bootstrapped RL accelerating manipulation policy learning.
  - **SERL** — [SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning](https://doi.org/10.1109/ICRA57147.2024.10610040) *(ICRA 2024)* `[112]` — Software suite for sample-efficient real-world robotic reinforcement learning.
- **§4.2 Adapt Pretrained Policies**
  - **FLaRe** — [FLaRe: Achieving Masterful and Adaptive Robot Policies with Large-Scale Reinforcement Learning Fine-Tuning](https://ieeexplore.ieee.org/abstract/document/11127934) *(ICRA 2025)* `[42]` — Stable large-scale PPO fine-tuning of pretrained robot policies with sim-to-real transfer.
  - **DSRL** — [Steering Your Diffusion Policy with Latent Space Reinforcement Learning](https://proceedings.mlr.press/v305/wagenmaker25a.html) *(CoRL 2025)* `[44]` — Steers a frozen diffusion/flow policy by learning latent noise via RL.
- **§4.3 Revise Rewards and Training**
  - **Text2Reward** — [Text2Reward: Reward Shaping with Language Models for Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2024/hash/9941833e8327910ef25daeb9005e4748-Abstract-Conference.html) *(ICLR 2024)* `[113]` — Synthesizes dense interpretable reward code from language instructions.
- **§4.4 Learn Reusable Update Rules *(No counted robot study yet)***
  - **MAML** — [Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks](https://proceedings.mlr.press/v70/finn17a.html) *(ICML 2017)* `[49]` — Model-agnostic meta-learning of fast-adapting parameter initializations.
  - **Meta-Gradient RL** — [Meta-Gradient Reinforcement Learning](https://proceedings.neurips.cc/paper/2018/hash/2715518c875999308842e3455eda2fe3-Abstract.html) *(NeurIPS 2018)* `[114]` — Adapts reinforcement learning hyperparameters and return targets online via meta-gradients.
  - **FRODO** — [Meta-Gradient Reinforcement Learning with an Objective Discovered Online](https://proceedings.neurips.cc/paper/2020/hash/ae3d525daf92cee0003a7f2d92c34ea3-Abstract.html) *(NeurIPS 2020)* `[50]` — Discovers online RL update objectives via meta-gradients across trajectories.
  - **DiscoRL** — [Discovering State-of-the-Art Reinforcement Learning Algorithms](https://www.nature.com/articles/s41586-025-09761-x) *(Nature 2025)* `[51]` — Discovers reusable RL update rules over populations and lifetimes in digital environments.
- **§4.5 Retain Earlier Capabilities (Continual Learning)**
  - **EWC** — [Overcoming catastrophic forgetting in neural networks](https://doi.org/10.1073/pnas.1611835114) *(PNAS 2017)* `[52]` — Elastic Weight Consolidation constraining important weights to mitigate catastrophic forgetting.
  - **GEM** — [Gradient Episodic Memory for Continual Learning](https://proceedings.neurips.cc/paper/2017/hash/f87522788a2be2d171666752f97ddebb-Abstract.html) *(NeurIPS 2017)* `[53]` — Gradient Episodic Memory constraining parameter updates to preserve prior task performance.

---

## 5. Applications, Benchmarks & Empirical Evidence

### Applications Across the 50 Core Studies

<div align="center">
  <img src="assets/fig6_applications.png" alt="Applications and Evaluated Subtasks" width="92%" />
</div>

| Application Domain | Count | Evaluated Subtasks & Representative Studies |
| :--- | :---: | :--- |
| **Manipulation** | **38** | **M1** Grasping & pick-and-place (3: Pinto & Gupta, QT-Opt, CASHER) · **M2** Contact-rich insertion & assembly (8: HIL-SERL, Sirius, ENPIRE, Mirchandani et al.) · **M3** Dexterous & in-hand manipulation (4: MTRF, PDDM, Eureka, DexFlyWheel) · **M4** Deformable-object manipulation (2: MEDAL++, π\*0.6 / RECAP) · **M5** Long-horizon tabletop & household (9: RoboClaw, PyRUA-REAL, DROC, HELP) · **M6** Multi-task & language-conditioned tabletop (12: RoboCat, SOAR, SILVR, FIND) |
| **Mobile Manipulation & Navigation** | **7** | **N1** Navigation incl. language-guided (2: SELFI, SRDF) · **N2** Indoor & household mobile manipulation (5: ReLMM, EES, RoboRSI, AdaRSI) |
| **Locomotion & Whole-Body Control** | **5** | **L1** Legged locomotion (4: DayDreamer, DrEureka, Eurekaverse, GOLLUM) · **L2** Humanoid whole-body control (1: Robot Trains Robot) |
| *Boundary (Not Counted)* | — | Autonomous scientific laboratories *(e.g., Mobile robotic chemist, A-Lab)* — select experiment conditions while robot capabilities remain fixed. |

### Benchmarks & Evaluation Suites (7)

- **EARL** — [Autonomous Reinforcement Learning: Formalism and Benchmarking](https://openreview.net/forum?id=nkaba3ND7B5) *(ICLR 2022)* `[25]` — Formalism and benchmark separating deployment performance from training reward under bounded external resets.
- **RLBench** — [RLBench: The Robot Learning Benchmark & Learning Environment](https://ieeexplore.ieee.org/document/9001253) *(IEEE RA-L 2020)* `[59]` — Large-scale manipulation benchmark making target-demonstration budgets explicit.
- **THE COLOSSEUM** — [THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation](https://roboticsconference.org/2024/program/papers/133/) *(RSS 2024)* `[60]` — Evaluates generalization under systematic visual and physical perturbations.
- **CALVIN** — [CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks](https://ieeexplore.ieee.org/document/9788026) *(IEEE RA-L 2022)* `[61]` — Evaluates long-horizon sequential language instructions executed by a single controller.
- **LIBERO** — [LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8c3c666820ea055a77726d66fc7d447f-Abstract-Datasets_and_Benchmarks.html) *(NeurIPS 2023)* `[62]` — Benchmarks forward transfer and retention across sequential lifelong robot learning tasks.
- **Continual World** — [Continual World: A Robotic Benchmark For Continual Reinforcement Learning](https://proceedings.neurips.cc/paper/2021/hash/ef8446f35513a8d6aa2308357a268a7e-Abstract.html) *(NeurIPS 2021)* `[63]` — Robotic continual reinforcement learning benchmark measuring transfer and forgetting.
- **RoboCasa365** — [RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) *(ICLR 2026)* `[65]` — Large-scale simulation suite benchmarking pretraining transfer and sequential continual-learning retention.

### Within-Study Empirical Evidence (Table 1 & Fig. 7)

<div align="center">
  <img src="assets/fig7_evidence.png" alt="Within-Study Evidence for Improvement, Reuse, and Retention" width="92%" />
</div>

| Study | Question | Change Under Comparison | Result | Interpretation Boundary |
| :--- | :---: | :--- | :--- | :--- |
| **HangTape** `[54]` | **Q1** | Autonomous collection rounds, same physical task | SR: 44% → 55% → 50% | Increment changes sign (non-monotonic) |
| **SILVR** `[33]` | **Q1** | Rounds 5–9, same 12 simulated targets | SR: 51.1% → 53.1% | Late-round gains on practiced tasks |
| **AdaRSI** `[47]` | **Allocation** | Selective training/routing vs. all substeps, 16 targets | 13.3% vs. 11.1% SR; 2,106 vs. 6,113 GPU min | Complete arrangements differ; probe training counted |
| **SPOC** `[64]` | **Q2** | 100 → 10,000 houses, 100,000 fixed episodes | Unseen-house SR: 43.5% → 57.0% | Isolates broader coverage (not RSI) |
| **RoboCat** `[35]` | **Q3 proxy** | Add specialist trajectories at fixed human data & model size | Stacking: 27% → 46%; Fruit: 1% → 13% SR | One successor cycle; extra collection & training remain |
| **CASHER** `[31]` | **Q3 proxy** | Earlier generalist supplies demos in later batches | Human-guided scenes: 100% → ~40% | Scene share denominator; changing batch composition |
| **RoboCasa365** `[65]` | **Retention** | Sequential current-group training, old groups retested | Atomic SR: 41.5% → 10.6% *(2–3 stages: 24.5% → 1.7%)* | Simulated baseline without old-data replay |

---

## 6. Human Input & Controlled Evaluation Protocol

### Human–Robot Teaching & Co-Adaptation (2)
- **Human–Robot Cross-Training** — Human-Robot Cross-Training: Computational Formulation, Modeling and Evaluation of a Human Team Training Strategy *(HRI 2013)* `[68]` — Demonstrates how role-switching cross-training changes human–robot alignment in collaborative assembly.
- **RoboTeach** — [RoboTeach: How Student Robots’ Preexisting Proficiency and Learning Rate Affect Human Teachers Demonstrating Object Placement](https://doi.org/10.1145/3706598.3713113) *(CHI 2025)* `[69]` — Shows how robot proficiency and learning rate alter human teachers’ demonstration time and confidence.

### Key Protocol Recommendations for Testing Sustained Scaling (§6.2)
1. **Separate human-minute accounting**: log preparation, teaching, takeovers, verification, monitoring, waiting, and resets independently rather than only counting trajectories.
2. **Three-condition controlled comparison across expanding scene batches**:
   - *No generator* (human baseline) vs. *Frozen early policy* (isolates one-time reuse) vs. *Updated policy* (isolates cumulative recursive improvement).
3. **Matched-budget & matched-performance dual tests**:
   - At bounded human effort, vary robot-hours and compute to measure **retained capability coverage**.
   - At matched autonomous performance, compare human minutes, robot-hours, simulated steps, accelerator-hours, and wall-clock time without collapsing distinct units.
4. **Mandatory retention & independent validation**: retest earlier task groups after every batch, independently label new-policy outcomes to rule out evaluator drift, and physically validate revised skill handoffs.

---

## Contributing

Contributions are warmly welcome! If you have a relevant paper, open-source framework, or benchmark on Embodied RSI, please open a Pull Request or Issue following [CONTRIBUTING.md](CONTRIBUTING.md).
