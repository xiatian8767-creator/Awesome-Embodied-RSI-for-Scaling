<div align="center">

# Awesome Embodied RSI for Scaling

**综述《Embodied Recursive Self-Improvement for Scaling: Mechanisms, Evidence, and Open Questions》配套论文与资源列表**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![核心研究](https://img.shields.io/badge/核心_RSI_研究-50篇-2b6cb0?style=flat-square)](#分类体系总览)
[![文献总数](https://img.shields.io/badge/参考文献总数-114篇-2f855a?style=flat-square)](#目录)
[![欢迎 PR](https://img.shields.io/badge/PRs-Welcome-d69e2e?style=flat-square)](CONTRIBUTING.md)

[English](README.md) | **[简体中文](README_zh.md)**

<img src="assets/fig1_overview.jpg" alt="具身递归自改进作为规模化扩展路径" width="95%" />

*具身 RSI 规模化路径示意图：Harness（执行框架）协调执行、恢复与校验；Environment（环境）维持并拓展练习条件；Optimizer（优化器）将交互经验转化为可留存的行为与学习程序改进。*

</div>

---

## 简介

要让具身智能在不断扩大的物体、场景与任务范围内实现能力扩展（Scaling），核心瓶颈在于**如何持续供给有价值的物理交互经验**。单纯提升单次任务执行能力，并不能自动消除重置场景、判定结果、设计新练习以及选择学习策略等支撑性工作。

**具身递归自改进（Embodied Recursive Self-Improvement, Embodied RSI）** 探索这样一条路径：让机器人已经习得的能力去承担并逐步改进这些支撑性工作，从而在不按比例增加人类准备与指导投入的前提下，依靠额外的机器人运行时间与算力，持续扩展并保留更广泛的能力。

本仓库系统整理了综述涵盖的全部 **114 篇文献**——包括 **50 篇核心具身 RSI 研究**（收录截至 2026 年 11 月 4 日）以及 **64 篇基础理论、相关机制、评测基准与人机教学文献**——围绕三大功能组件与两种复用模式组织：

- **Harness（执行框架：从已学技能拓展更多任务）**：负责技能组合、执行监控与恢复、技能/记忆库复用，以及程序诊断与回归验证。
- **Environment（环境：提升单位机器人小时的有效练习）**：负责场景重置与持续练习、结果判定与失败告警、任务选择与场景生成，以及基于学习世界模型的预测推演。
- **Optimizer（优化器：从每次运行中榨取更多学习收益）**：负责从混合质量轨迹与人工纠错中学习、利用早期策略供给数据、适配预训练策略、修订奖励与训练代码，以及保持旧能力不遗忘。
- **复用模式标识**：
  - `● R`（**递归复用 Recursive Reuse**，34/50 篇）：留存结果被复用于原任务执行之外的后续学习环节（如生成示教、学习重置、作为可调用技能、修订奖励/训练程序）。
  - `○ I`（**迭代改进 Iterative Improvement**，16/50 篇）：更新后的策略或规划模型继续执行并改进同一任务。

---

## 目录

- [分类体系总览](#分类体系总览)
- [1. 基础理论、Scaling Laws 与相关综述](#1-基础理论scaling-laws-与相关综述)
- [2. Harness：将执行转化为可复用能力](#2-harness将执行转化为可复用能力)
- [3. Environment：维持并拓展有效练习](#3-environment维持并拓展有效练习)
- [4. Optimizer：改进行为及其学习过程](#4-optimizer改进行为及其学习过程)
- [5. 应用分布、评测基准与实证证据](#5-应用分布评测基准与实证证据)
- [6. 人类输入与持续扩展对照实验协议](#6-人类输入与持续扩展对照实验协议)
- [参与贡献](#参与贡献)

---

## 分类体系总览

<div align="center">
  <img src="assets/fig2_taxonomy.png" alt="50 篇核心具身 RSI 研究的组件与机制图谱" width="88%" />
</div>

| 功能组件 | 核心研究数 | 类型 R（递归复用） | 类型 I（迭代改进） | 讨论的相关方法数 |
| :--- | :---: | :---: | :---: | :---: |
| **[Harness（执行框架）](#2-harness将执行转化为可复用能力)** | 12 | 12 | 0 | 16 |
| **[Environment（环境）](#3-environment维持并拓展有效练习)** | 18 | 12 | 6 | 12 |
| **[Optimizer（优化器）](#4-optimizer改进行为及其学习过程)** | 20 | 10 | 10 | 15 |
| **基础理论、综述、评测基准与人类输入** | — | — | — | 21 |
| **合计** | **50** | **34** | **16** | **64** *（共 114 篇）* |

---

## 1. 基础理论、Scaling Laws 与相关综述

### Scaling Laws、经验覆盖与迁移
- **Kaplan et al.** — [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) *(arXiv 2020)* `[1]` — 神经语言模型扩展定律，建立损失与数据、参数、算力规模的定量关系。
- **Chinchilla** — [Training Compute-Optimal Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2022/file/c1e2faff6f588870935f114ebe04a3e5-Paper-Conference.pdf) *(NeurIPS 2022)* `[2]` — 大语言模型算力最优训练扩展定律。
- **Data Scaling Laws in IL** — [Data Scaling Laws in Imitation Learning for Robotic Manipulation](https://proceedings.iclr.cc/paper_files/paper/2025/hash/88b7b2c896506daabc8d3fd587055167-Abstract-Conference.html) *(ICLR 2025)* `[3]` — 机器人模仿学习数据扩展定律：物体与环境覆盖度提升带来幂律级性能差距缩减。
- **Open X-Embodiment / RT-X** — [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://robotics-transformer-x.github.io/) *(ICRA 2024)* `[4]` — 大规模跨本体机器人数据集与正迁移验证。
- **Embodiment Scaling Laws** — [Towards Embodiment Scaling Laws in Robot Locomotion](https://proceedings.mlr.press/v305/ai25a.html) *(CoRL 2025)* `[12]` — 机器人运动控制中的本体形态扩展定律与未见本体泛化。
- **SPOC** — [SPOC: Imitating Shortest Paths in Simulation Enables Effective Navigation and Manipulation in the Real World](https://openaccess.thecvf.com/content/CVPR2024/html/Ehsani_SPOC_Imitating_Shortest_Paths_in_Simulation_Enables_Effective_Navigation_and_CVPR_2024_paper.html) *(CVPR 2024)* `[64]` — 固定总轨迹数下将仿真房屋覆盖从 100 增至 10,000，显著提升未见房屋导航成功率。
- **DAgger** — [A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning](https://proceedings.mlr.press/v15/ross11a.html) *(AISTATS 2011)* `[5]` — 经典交互式模仿学习算法，通过在策略访问状态查询专家动作缓解分布偏移。

### 相关综述
- **Robot RL Survey** — [Reinforcement Learning in Robotics: A Survey](https://doi.org/10.1177/0278364913495721) *(IJRR 2013)* `[7]` — 机器人强化学习经典综述。
- **Foundation Models in Robotics** — [Foundation Models in Robotics: Applications, Challenges, and the Future](https://doi.org/10.1177/02783649241281508) *(IJRR 2025)* `[8]` — 机器人基础模型的应用、挑战与未来综述。
- **Continual Learning Survey** — [A Comprehensive Survey of Continual Learning: Theory, Method and Application](https://doi.org/10.1109/TPAMI.2024.3367329) *(IEEE TPAMI 2024)* `[9]` — 持续学习理论、方法与应用的全面综述。
- **Physical AI RSI (Luo et al.)** — [Toward Recursive Self-Improvement in Physical AI](https://arxiv.org/abs/2610.29677v1) *(arXiv 2026)* `[10]` — 面向物理 AI 递归自改进的前沿综述。
- **Physical AI RSI (Han et al.)** — [Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation](https://arxiv.org/abs/2610.38266v1) *(arXiv 2026)* `[11]` — 物理 AI 递归自改进的机制、证据与评测综述。

---

## 2. Harness：将执行转化为可复用能力

<div align="center">
  <img src="assets/fig3_harness.png" alt="Harness 机制与方法汇总" width="92%" />
</div>

### 核心研究（12 篇）

| 研究 | 核心机制 | 类型 | 关联组件 | 发表出处 | 核心要点 |
| :--- | :--- | :---: | :---: | :--- | :--- |
| [**BOSS**](https://proceedings.mlr.press/v229/zhang23a.html) `[73]` | 技能组合与串联 | ● **R** | — | CoRL 2023 | 在 LLM 引导下将已练习的技能串联成更长时域的新技能。 |
| [**DROC**](https://arxiv.org/abs/2311.10678) `[66]` | 技能与记忆存储复用 | ● **R** | — | ICRA 2024 | 从在线语言纠错中提炼可泛化约束并存入可检索记忆库。 |
| [**GOLLUM**](https://doi.org/10.1177/02783649251336385) `[58]` | 技能与记忆存储复用 | ● **R** | — | IJRR 2025 | 面向新地形动态扩展并保留旧地形能力的可生长运动控制模块。 |
| [**LYRA**](https://arxiv.org/abs/2509.18597) `[67]` | 技能与记忆存储复用 | ● **R** | — | IEEE RA-L 2026 | 人类引导的终身代码生成框架，检索并组合历史习得的操作技能。 |
| [**HarnessPAI**](https://arxiv.org/abs/2609.29166v2) `[19]` | 技能与记忆存储复用 | ● **R** | — | arXiv 2026 | 将按工作流节点索引的问题-修复记录与可执行代码分离，支持持续演化。 |
| [**PyRUA-REAL**](https://arxiv.org/abs/2611.06768v1) `[86]` | 技能与记忆存储复用 | ● **R** | — | arXiv 2026 | 在真实机器人探索与自适应 RSI 中存储并复用可执行技能程序。 |
| [**AdaRSI**](https://arxiv.org/abs/2610.20474v2) `[47]` | 程序诊断与修订 | ● **R** | 优化器 | arXiv 2026 | 先修订指令与程序顺序，再通过临时微调探针诊断并按需训练子步骤专家策略。 |
| [**EmbodiedSmith**](https://arxiv.org/abs/2610.07969v1) `[83]` | 程序诊断与修订 | ● **R** | 环境 | arXiv 2026 | 基于执行反馈修订技能规划，驱动仿真环境中的 RSI 数据与场景飞轮。 |
| [**ETM**](https://arxiv.org/abs/2610.12369v1) `[84]` | 程序诊断与修订 | ● **R** | — | arXiv 2026 | 具身图灵机：通过可修订的有状态可执行代码实现机器人递归自改进。 |
| [**PhysEvo**](https://arxiv.org/abs/2610.08995) `[85]` | 程序诊断与修订 | ● **R** | — | arXiv 2026 | 从物理执行中诊断失败并持续修订共享例程与工作流。 |
| [**Robo-COP**](https://arxiv.org/abs/2610.09228v1) `[87]` | 程序诊断与修订 | ● **R** | — | CoRL Workshops 2026 | 在部署过程中协同演化机器人编排器与策略，并结合回放回归验证。 |
| [**RoboRSI**](https://arxiv.org/html/2610.12424v1) `[20]` | 程序诊断与修订 | ● **R** | 优化器 | arXiv 2026 | 追踪调用链至最早失效责任节点，修复分支并在发布前执行历史回放与回归测试。 |


### 相关 Harness 方法（16 篇）

- **§2.1 技能组合与任务编排**
  - **SayCan** — [Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://proceedings.mlr.press/v205/ichter23a.html) *(CoRL 2023)* `[13]` — 将语言相关性与当前状态下的技能可执行性（Affordance）结合。
  - **Code as Policies** — [Code as Policies: Language Model Programs for Embodied Control](https://doi.org/10.1109/ICRA48891.2023.10160591) *(ICRA 2023)* `[14]` — 用大语言模型生成包含条件、循环与几何逻辑的可复用控制代码。
  - **ProgPrompt** — [ProgPrompt: Generating Situated Robot Task Plans using Large Language Models](https://ieeexplore.ieee.org/document/10161317) *(ICRA 2023)* `[93]` — 生成面向具体情境的程序化机器人任务规划。
  - **LLM+P** — [LLM+P: Empowering Large Language Models with Optimal Planning Proficiency](https://arxiv.org/abs/2304.11477v3) *(arXiv 2023)* `[94]` — 将自然语言任务转化为符号 PDDL 问题以结合最优规划器。
  - **VoxPoser** — [VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models](https://proceedings.mlr.press/v229/huang23b.html) *(CoRL 2023)* `[92]` — 组合三维价值图以引导空间操作目标。
  - **PaLM-E** — [PaLM-E: An Embodied Multimodal Language Model](https://proceedings.mlr.press/v202/driess23a.html) *(ICML 2023)* `[95]` — 打通视觉感知、语言推理与底层控制的具身多模态大模型。
  - **RT-H** — [RT-H: Action Hierarchies Using Language](https://www.roboticsproceedings.org/rss20/p049.html) *(RSS 2024)* `[96]` — 用语言动作层级连接高层指令与底层机器人控制。
- **§2.2 执行监控与失败恢复**
  - **Inner Monologue** — [Inner Monologue: Embodied Reasoning through Planning with Language Models](https://proceedings.mlr.press/v205/huang23c.html) *(CoRL 2023)* `[15]` — 将执行结果检测、场景信息与人类反馈闭环输入规划器。
  - **LLM-Planner** — [LLM-Planner: Few-Shot Grounded Planning for Embodied Agents with Large Language Models](https://openaccess.thecvf.com/content/ICCV2023/papers/Song_LLM-Planner_Few-Shot_Grounded_Planning_for_Embodied_Agents_with_Large_Language_ICCV_2023_paper.pdf) *(ICCV 2023)* `[97]` — 基于执行反馈动态重规划的少样本具身规划方法。
  - **REFLECT** — [REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction](https://proceedings.mlr.press/v229/liu23g.html) *(CoRL 2023)* `[98]` — 汇总多模态机器人执行记录以解释失败原因并纠错。
  - **DoReMi** — [DoReMi: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment](https://ieeexplore.ieee.org/document/10802284) *(IROS 2024)* `[99]` — 在执行过程中检测并恢复规划-执行失配。
  - **Code-as-Monitor** — [Code-as-Monitor: Constraint-Aware Visual Programming for Reactive and Proactive Robotic Failure Detection](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhou_Code-as-Monitor_Constraint-aware_Visual_Programming_for_Reactive_and_Proactive_Robotic_Failure_CVPR_2025_paper.pdf) *(CVPR 2025)* `[100]` — 面向反应式与前瞻式机器人失败监控的约束感知视觉编程。
- **§2.3 技能与记忆存储复用**
  - **Reflexion** — [Reflexion: Language Agents with Verbal Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html) *(NeurIPS 2023)* `[16]` — 通过自然语言反思记忆实现语言智能体的跨轮次改进。
  - **ExpeL** — [ExpeL: LLM Agents Are Experiential Learners](https://ojs.aaai.org/index.php/AAAI/article/view/29936) *(AAAI 2024)* `[17]` — 从历史交互中提取规则并检索经验轨迹。
  - **TidyBot** — [TidyBot: Personalized Robot Assistance with Large Language Models](https://doi.org/10.1007/s10514-023-10139-z) *(Autonomous Robots 2023)* `[101]` — 归纳并复用家庭服务机器人中的个性化用户偏好。
  - **Voyager** — [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://openreview.net/forum?id=ehfRiF0R3a) *(TMLR 2024)* `[18]` — 在数字环境（Minecraft）中持续构建并复用可执行技能代码库。

---

## 3. Environment：维持并拓展有效练习

<div align="center">
  <img src="assets/fig4_environment.png" alt="Environment 机制与方法汇总" width="92%" />
</div>

### 核心研究（18 篇）

| 研究 | 核心机制 | 类型 | 关联组件 | 发表出处 | 核心要点 |
| :--- | :--- | :---: | :---: | :--- | :--- |
| [**QT-Opt**](https://proceedings.mlr.press/v87/kalashnikov18a.html) `[6]` | 重置与持续练习 | ○ **I** | — | CoRL 2018 | 结合固定料箱重置基础设施的大规模视觉离线强化学习抓取。 |
| [**MTRF**](https://arxiv.org/abs/2104.11203) `[22]` | 重置与持续练习 | ● **R** | — | ICRA 2021 | 基于人工构建的互补任务图实现任务间相互重置的无重置强化学习。 |
| [**MEDAL++**](https://proceedings.mlr.press/v229/sharma23b.html) `[23]` | 重置与持续练习 | ● **R** | — | CoRL 2023 | 交替训练正向与逆向视觉策略，并随新访问状态持续更新奖励判别器。 |
| [**RoboFuME**](https://doi.org/10.1109/ICRA57147.2024.10610421) `[24]` | 重置与持续练习 | ● **R** | — | ICRA 2024 | 正逆向任务共享指令条件策略，并结合视觉-语言预训练奖励实现自主微调。 |
| [**Robot Trains Robot**](https://proceedings.mlr.press/v305/hu25a.html) `[80]` | 重置与持续练习 | ○ **I** | — | CoRL 2025 | 由辅助机器人提供物理支撑与引导，实现人形机器人在真实世界的自主策略适应。 |
| [**RoboClaw**](https://arxiv.org/abs/2603.11558v3) `[89]` | 重置与持续练习 | ● **R** | 执行框架 | arXiv 2026 | 面向长时域任务的智能体框架，通过执行监控与工作单元恢复保障数据采集持续运行。 |
| [**ReLMM**](https://proceedings.mlr.press/v164/sun22a.html) `[55]` | 结果判定与失败告警 | ● **R** | — | CoRL 2022 | 全自主移动操作强化学习，用抓取结果作为导航技能的奖励反馈。 |
| [**ARMADA**](https://arxiv.org/abs/2510.02298) `[78]` | 结果判定与失败告警 | ● **R** | — | IEEE RA-L 2026 | 在线自主失败检测触发人类共享控制接管，赋能可扩展的真实部署与适应。 |
| [**HELP**](https://arxiv.org/abs/2607.09776v2) `[70]` | 结果判定与失败告警 | ● **R** | — | arXiv 2026 | 结合失败告警、轨迹分段与远程恢复示教的人类高效机器人后训练框架。 |
| [**EES**](https://www.roboticsproceedings.org/rss20/p040.html) `[56]` | 任务选择与场景生成 | ● **R** | — | RSS 2024 | 按技能胜任度分配空闲时间练习参数化技能，供后续规划器调用。 |
| [**Eurekaverse**](https://proceedings.mlr.press/v270/liang25a.html) `[57]` | 任务选择与场景生成 | ● **R** | — | CoRL 2025 | 基于大语言模型自动生成环境与地形课程以训练足式运动策略。 |
| [**SOAR**](https://proceedings.mlr.press/v270/zhou25b.html) `[36]` | 任务选择与场景生成 | ○ **I** | 优化器 | CoRL 2025 | 利用基础模型在真实场景中提出任务，按预测成功率过滤轨迹并重标注目标图像。 |
| [**FIND**](https://arxiv.org/abs/2609.32069v2) `[88]` | 任务选择与场景生成 | ● **R** | — | arXiv 2026 | 智能体真实世界 RL，主动发现 VLA 尚未掌握的能力短板并定向分配练习。 |
| [**PDDM**](https://proceedings.mlr.press/v100/nagabandi20a.html) `[72]` | 基于学习模型的预测 | ○ **I** | — | CoRL 2020 | 从物理交互中学习深度动力学模型并用于灵巧操作的在线规划。 |
| [**DayDreamer**](https://proceedings.mlr.press/v205/wu23c.html) `[32]` | 基于学习模型的预测 | ● **R** | — | CoRL 2023 | 从真实物理转移更新潜空间世界模型，并在想象轨迹中训练下一代控制器。 |
| [**SILVR**](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cde874a797a8300da693d5e412b7fdc0-Abstract-Conference.html) `[33]` | 基于学习模型的预测 | ○ **I** | — | ICLR 2026 | 预测视频规划并通过逆动力学推断动作的视觉规划自改进闭环。 |
| [**RISE**](https://www.roboticsproceedings.org/rss22/p012.html) `[34]` | 基于学习模型的预测 | ○ **I** | 优化器 | RSS 2026 | 将组合世界模型的短程想象轨迹与离线物理经验结合进行策略自改进。 |
| [**World-VLA-Loop**](https://arxiv.org/abs/2602.06508v2) `[28]` | 基于学习模型的预测 | ● **R** | — | arXiv 2026 | 视频世界模型与 VLA 策略的闭环协同学习，利用真实部署轨迹修正模型误差与策略投机。 |


### 相关 Environment 方法（12 篇）

- **§3.1 重置与持续练习**
  - **Leave No Trace** — [Leave No Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning](https://openreview.net/forum?id=S1vuO-bCW) *(ICLR 2018)* `[21]` — 联合学习任务策略与重置策略，并依据重置价值估计及时介入恢复。
  - **VaPRL** — [Autonomous Reinforcement Learning via Subgoal Curricula](https://proceedings.neurips.cc/paper/2021/hash/99c83c904d0d64fbef50d919a5c66a80-Abstract.html) *(NeurIPS 2021)* `[102]` — 基于子目标课程的自主强化学习。
  - *（另见下方评测基准 [EARL](#评测基准与仿真套件7-篇) `[25]`：限定外部重置间隔下的自主 RL 形式化与基准。）*
- **§3.2 结果判定与奖励反馈**
  - **RoboCLIP** — [RoboCLIP: One Demonstration is Enough to Learn Robot Policies](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ae54ce310476218f26dd48c1626d5187-Abstract-Conference.html) *(NeurIPS 2023)* `[103]` — 仅凭单条示教利用视觉-语言模型表征构建策略奖励。
  - **RL-VLM-F** — [RL-VLM-F: Reinforcement Learning from Vision Language Foundation Model Feedback](https://proceedings.mlr.press/v235/wang24bn.html) *(ICML 2024)* `[27]` — 基于视觉-语言大模型偏好反馈学习奖励函数。
- **§3.3 任务选择与场景生成**
  - **GoalGAN** — [Automatic Goal Generation for Reinforcement Learning Agents](https://proceedings.mlr.press/v80/florensa18a.html) *(ICML 2018)* `[29]` — 根据当前学习者水平自动生成中等难度的训练目标。
  - **ALP-GMM** — [Teacher algorithms for curriculum learning of Deep RL in continuously parameterized environments](https://proceedings.mlr.press/v100/portelas20a.html) *(CoRL 2020)* `[30]` — 按局部学习进展（Absolute Learning Progress）动态分配课程练习。
  - **PAIRED** — [Emergent Complexity and Zero-shot Transfer via Unsupervised Environment Design](https://proceedings.neurips.cc/paper/2020/hash/985e9a46e10005356bbaf194249f6856-Abstract.html) *(NeurIPS 2020)* `[104]` — 无监督环境设计，生成极大极小遗憾驱动的新挑战场景。
  - **Enhanced POET** — [Enhanced POET: Open-Ended Reinforcement Learning through Unbounded Invention of Learning Challenges and their Solutions](https://proceedings.mlr.press/v119/wang20l.html) *(ICML 2020)* `[105]` — 开放式共同演化环境挑战与智能体解法。
  - **AutoRT** — [AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents](https://openreview.net/forum?id=DYcCveNeR1) *(ICRA Workshop 2024)* `[106]` — 利用具身基础模型在真实场景中大规模编排并提出任务。
  - **GenSim** — [GenSim: Generating Robotic Simulation Tasks via Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/file/143ea4a156ef64f32d4d905206cf32e1-Paper-Conference.pdf) *(ICLR 2024)* `[107]` — 使用大语言模型自动生成多样化机器人仿真任务。
  - **RoboGen** — [RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation](https://proceedings.mlr.press/v235/wang24cc.html) *(ICML 2024)* `[108]` — 通过生成式仿真自动产出任务、场景与训练监督数据。
- **§3.4 学习世界模型推演**
  - **DreamerV3** — [Mastering diverse control tasks through world models](https://www.nature.com/articles/s41586-025-08744-2) *(Nature 2025)* `[109]` — 跨领域通用潜空间世界模型，通过想象轨迹掌握多样化控制任务。

---

## 4. Optimizer：改进行为及其学习过程

<div align="center">
  <img src="assets/fig5_optimizer.png" alt="Optimizer 机制与方法汇总" width="92%" />
</div>

### 核心研究（20 篇）

| 研究 | 核心机制 | 类型 | 关联组件 | 发表出处 | 核心要点 |
| :--- | :--- | :---: | :---: | :--- | :--- |
| [**RLIF**](https://openreview.net/forum?id=oLLZhbBSOU) `[74]` | 从执行与纠错中学习 | ○ **I** | — | ICLR 2024 | 将基于人类介入的交互式模仿学习统一建模为强化学习问题。 |
| [**HIL-SERL**](https://doi.org/10.1126/scirobotics.ads5033) `[26]` | 从执行与纠错中学习 | ○ **I** | 环境 | Science Robotics 2025 | 结合人工标注成功分类器与示教/在线混合回放的人机协同高效强化学习。 |
| [**Mirchandani et al.**](https://proceedings.mlr.press/v270/mirchandani25a.html) `[54]` | 从执行与纠错中学习 | ○ **I** | — | CoRL 2025 | 系统评估自主数据采集多轮迭代（如 HangTape），揭示自主采集中的非单调性能变化。 |
| [**Sirius**](https://journals.sagepub.com/doi/10.1177/02783649241273901) `[37]` | 从执行与纠错中学习 | ○ **I** | — | IJRR 2025 | 在部署中收集人类接管纠错，通过责任窗口加权与历史数据回放持续改进策略。 |
| [**RaC**](https://arxiv.org/abs/2509.07953) `[81]` | 从执行与纠错中学习 | ○ **I** | — | IEEE T-RO 2026 | 通过扩展人类介入产生的恢复与纠错轨迹来提升长时域操作任务表现。 |
| [**π\*0.6 / RECAP**](https://arxiv.org/html/2511.14759v2) `[41]` | 从执行与纠错中学习 | ○ **I** | — | arXiv 2025 | 基于二值优势条件的流匹配 VLA，从自主运行与人工纠错中学习并提升每小时任务完成量。 |
| [**Learning while Deploying**](https://arxiv.org/abs/2605.00416v4) `[90]` | 从执行与纠错中学习 | ○ **I** | — | arXiv 2026 | 面向通用机器人策略的机群规模部署期持续强化学习与历史回放。 |
| [**Pinto & Gupta**](https://doi.org/10.1109/ICRA.2016.7487517) `[71]` | 早期策略供给数据 | ● **R** | — | ICRA 2016 | 5 万次尝试与 700 机器人小时的自监督抓取，用已训练模型挑选后续探索样本。 |
| [**RoboCat**](https://openreview.net/forum?id=vsCpILiWHu) `[35]` | 早期策略供给数据 | ● **R** | — | TMLR 2023 | 微调后的专家策略生成含目标重标注的自主轨迹，用于训练更强的下一代通用策略。 |
| [**CASHER**](https://www.roboticsproceedings.org/rss21/p025.html) `[31]` | 早期策略供给数据 | ● **R** | 环境 | RSS 2025 | 在新场景数字孪生中复用通用策略引导局部策略训练，再将局部策略数据蒸馏至下一代通用策略。 |
| [**RLDG**](https://www.roboticsproceedings.org/rss21/p028.html) `[75]` | 早期策略供给数据 | ● **R** | — | RSS 2025 | 将强化学习训练的专家策略轨迹蒸馏到通用操作策略中。 |
| [**SRDF**](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3b00f67a2e03916b26f56b66b38445f7-Abstract-Conference.html) `[76]` | 早期策略供给数据 | ● **R** | — | ICLR 2025 | 面向语言导航的自精炼数据飞轮，两个模型互相重标注数据以持续提升能力。 |
| [**DexFlyWheel**](https://papers.nips.cc/paper_files/paper/2025/hash/066c5542795287822f4f076cf330e5a2-Abstract-Conference.html) `[79]` | 早期策略供给数据 | ● **R** | — | NeurIPS 2025 | 面向灵巧手操作的可扩展自改进数据飞轮，利用专家/残差策略持续生成新示教数据。 |
| [**SELFI**](https://proceedings.mlr.press/v270/hirose25a.html) `[77]` | 预训练策略适应 | ○ **I** | — | CoRL 2025 | 基于机器人自身运行轨迹的视觉社交导航自主在线强化学习自改进。 |
| [**Self-Improving EFMs**](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a3ac59dc0bf607fa35535f546110fc34-Abstract-Conference.html) `[82]` | 预训练策略适应 | ○ **I** | — | NeurIPS 2025 | 利用自主交互轨迹对具身基础模型进行在线强化学习自改进。 |
| [**SOE**](https://arxiv.org/abs/2509.19292v1) `[43]` | 预训练策略适应 | ● **R** | — | arXiv 2025 | 在策略潜空间流形上学习动作相关探索分支，采集高质量新数据反哺基础策略。 |
| [**Q-Planning**](https://arxiv.org/abs/2608.21204) `[91]` | 预训练策略适应 | ○ **I** | — | arXiv 2026 | 使用轻量级离线 Q 函数对冻结的预训练策略进行重加权与规划。 |
| [**Eureka**](https://proceedings.iclr.cc/paper_files/paper/2024/hash/70c26937fbf3d4600b69a129031b66ec-Abstract-Conference.html) `[45]` | 奖励与训练程序修订 | ● **R** | — | ICLR 2024 | 依据策略训练结果与奖励统计信息迭代搜索并修订可执行奖励代码。 |
| [**DrEureka**](https://www.roboticsproceedings.org/rss20/p094.html) `[46]` | 奖励与训练程序修订 | ● **R** | — | RSS 2024 | 利用策略探针反馈引导域随机化配置，提升仿真到现实迁移效果。 |
| [**ENPIRE**](https://openreview.net/forum?id=0cK9Wf9Eeq) `[48]` | 奖励与训练程序修订 | ● **R** | — | CoRL 2026 | 由机器人-智能体协同团队在真实机器人实验中直接修订、共享并验证训练代码。 |


### 相关 Optimizer 方法（15 篇）

- **§4.1 从失败中学习价值 / 离线到在线强化学习**
  - **SAC** — [Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor](https://proceedings.mlr.press/v80/haarnoja18b.html) *(ICML 2018)* `[110]` — 最大熵离线策略 Actor–Critic 强化学习算法。
  - **AWAC** — [AWAC: Accelerating Online Reinforcement Learning with Offline Datasets](https://arxiv.org/abs/2006.09359v6) *(arXiv 2021)* `[40]` — 用优势加权监督加速融合离线数据的在线强化学习。
  - **RLPD** — [Efficient Online Reinforcement Learning with Offline Data](https://proceedings.mlr.press/v202/ball23a.html) *(ICML 2023)* `[38]` — 等比例混合离线先验数据与在线回放的高效在线强化学习。
  - **Cal-QL** — [Cal-QL: Calibrated Offline RL Pre-Training for Efficient Online Fine-Tuning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/c44a04289beaf0a7d968a94066a1d696-Abstract-Conference.html) *(NeurIPS 2023)* `[39]` — 校准离线价值估计以支持稳定的在线微调。
  - **IBRL** — [Imitation Bootstrapped Reinforcement Learning](https://www.roboticsproceedings.org/rss20/p056.pdf) *(RSS 2024)* `[111]` — 模仿学习引导的强化学习框架。
  - **SERL** — [SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning](https://doi.org/10.1109/ICRA57147.2024.10610040) *(ICRA 2024)* `[112]` — 面向真实世界样本高效机器人强化学习的开源软件套件。
- **§4.2 预训练策略适配**
  - **FLaRe** — [FLaRe: Achieving Masterful and Adaptive Robot Policies with Large-Scale Reinforcement Learning Fine-Tuning](https://ieeexplore.ieee.org/abstract/document/11127934) *(ICRA 2025)* `[42]` — 小步长 PPO 稳定微调预训练机器人策略并实现真机迁移。
  - **DSRL** — [Steering Your Diffusion Policy with Latent Space Reinforcement Learning](https://proceedings.mlr.press/v305/wagenmaker25a.html) *(CoRL 2025)* `[44]` — 冻结扩散/流策略生成器，通过潜空间噪声强化学习引导行为探索。
- **§4.3 奖励与训练程序搜索**
  - **Text2Reward** — [Text2Reward: Reward Shaping with Language Models for Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2024/hash/9941833e8327910ef25daeb9005e4748-Abstract-Conference.html) *(ICLR 2024)* `[113]` — 由自然语言指令合成可解释的稠密奖励函数代码。
- **§4.4 学习可复用更新规则 *（目前 50 篇核心机器人研究中尚为空白）***
  - **MAML** — [Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks](https://proceedings.mlr.press/v70/finn17a.html) *(ICML 2017)* `[49]` — 模型无关元学习，学习易于快速适应的新任务初始化参数。
  - **Meta-Gradient RL** — [Meta-Gradient Reinforcement Learning](https://proceedings.neurips.cc/paper/2018/hash/2715518c875999308842e3455eda2fe3-Abstract.html) *(NeurIPS 2018)* `[114]` — 通过元梯度在线自适应优化强化学习超参数与回报目标。
  - **FRODO** — [Meta-Gradient Reinforcement Learning with an Objective Discovered Online](https://proceedings.neurips.cc/paper/2020/hash/ae3d525daf92cee0003a7f2d92c34ea3-Abstract.html) *(NeurIPS 2020)* `[50]` — 通过后续策略与价值更新的元梯度在线发现回报目标。
  - **DiscoRL** — [Discovering State-of-the-Art Reinforcement Learning Algorithms](https://www.nature.com/articles/s41586-025-09761-x) *(Nature 2025)* `[51]` — 在种群与多生命周期中自动发现并复用全新强化学习更新规则（数字环境）。
- **§4.5 保留已有能力（持续学习）**
  - **EWC** — [Overcoming catastrophic forgetting in neural networks](https://doi.org/10.1073/pnas.1611835114) *(PNAS 2017)* `[52]` — 弹性权重巩固，通过参数重要性正则化抑制灾难性遗忘。
  - **GEM** — [Gradient Episodic Memory for Continual Learning](https://proceedings.neurips.cc/paper/2017/hash/f87522788a2be2d171666752f97ddebb-Abstract.html) *(NeurIPS 2017)* `[53]` — 梯度情景记忆，通过梯度投影约束保护旧任务性能。

---

## 5. 应用分布、评测基准与实证证据

### 50 篇核心研究的应用子任务分布

<div align="center">
  <img src="assets/fig6_applications.png" alt="50 篇核心研究的应用领域与子任务分布" width="92%" />
</div>

| 应用领域 | 数量 | 评测子任务与代表研究 |
| :--- | :---: | :--- |
| **操作（Manipulation）** | **38** | **M1** 抓取与拾放（3：Pinto & Gupta, QT-Opt, CASHER）· **M2** 接触密集型插装与装配（8：HIL-SERL, Sirius, ENPIRE, Mirchandani et al.）· **M3** 灵巧操作与手内操作（4：MTRF, PDDM, Eureka, DexFlyWheel）· **M4** 柔性物体操作（2：MEDAL++, π\*0.6 / RECAP）· **M5** 长时域桌面与家庭任务（9：RoboClaw, PyRUA-REAL, DROC, HELP）· **M6** 多任务与语言条件桌面操作（12：RoboCat, SOAR, SILVR, FIND） |
| **移动操作与导航（Mobile Manipulation & Navigation）** | **7** | **N1** 导航含语言引导导航（2：SELFI, SRDF）· **N2** 室内与家庭移动操作（5：ReLMM, EES, RoboRSI, AdaRSI） |
| **运动与全身控制（Locomotion & Whole-Body）** | **5** | **L1** 足式运动控制（4：DayDreamer, DrEureka, Eurekaverse, GOLLUM）· **L2** 人形机器人全身控制（1：Robot Trains Robot） |
| *边界对照（未计入 50 篇）* | — | 自主科学实验室（如 *Mobile robotic chemist*, *A-Lab*）：迭代优化实验条件以加速科学发现，但机器人自身具身能力保持固定。 |

### 评测基准与仿真套件（7 篇）

- **EARL** — [Autonomous Reinforcement Learning: Formalism and Benchmarking](https://openreview.net/forum?id=nkaba3ND7B5) *(ICLR 2022)* `[25]` — 区分部署表现与训练奖励，在限定外部重置间隔下评测自主强化学习。
- **RLBench** — [RLBench: The Robot Learning Benchmark & Learning Environment](https://ieeexplore.ieee.org/document/9001253) *(IEEE RA-L 2020)* `[59]` — 显式规定目标示教预算的大规模机器人操作评测基准。
- **THE COLOSSEUM** — [THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation](https://roboticsconference.org/2024/program/papers/133/) *(RSS 2024)* `[60]` — 系统评测操作策略在视觉与物理扰动下的泛化能力。
- **CALVIN** — [CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks](https://ieeexplore.ieee.org/document/9788026) *(IEEE RA-L 2022)* `[61]` — 评测单一控制器连续执行长时域语言指令序列的能力。
- **LIBERO** — [LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8c3c666820ea055a77726d66fc7d447f-Abstract-Datasets_and_Benchmarks.html) *(NeurIPS 2023)* `[62]` — 面向终身机器人学习的前向迁移与旧任务保留基准。
- **Continual World** — [Continual World: A Robotic Benchmark For Continual Reinforcement Learning](https://proceedings.neurips.cc/paper/2021/hash/ef8446f35513a8d6aa2308357a268a7e-Abstract.html) *(NeurIPS 2021)* `[63]` — 面向持续强化学习的机器人迁移与遗忘评测基准。
- **RoboCasa365** — [RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) *(ICLR 2026)* `[65]` — 大规模通用机器人仿真框架，支持预训练迁移与顺序训练遗忘重测。

### 同研究内实证证据汇总（Table 1 与 Fig. 7）

<div align="center">
  <img src="assets/fig7_evidence.png" alt="性能改进、复用与遗忘重测的实证证据" width="92%" />
</div>

| 研究 | 问题维度 | 对比变量 | 实证结果 | 解释边界 |
| :--- | :---: | :--- | :--- | :--- |
| **HangTape** `[54]` | **Q1（当前任务）** | 同一真机任务的多轮自主采集 | 成功率：44% → 55% → 50% | 增量变号（呈现非单调波动） |
| **SILVR** `[33]` | **Q1（当前任务）** | 第 5–9 轮迭代，同一组 12 个仿真目标 | 成功率：51.1% → 53.1% | 已练习任务上的后期小幅增益 |
| **AdaRSI** `[47]` | **资源分配** | 按需选择性训练/路由 vs. 全子步骤微调（16 目标） | 成功率 13.3% vs. 11.1%；2,106 vs. 6,113 GPU 分钟 | 整体系统配置不同；已计入探针训练开销 |
| **SPOC** `[64]` | **Q2（迁移）** | 固定 10 万条轨迹，训练房屋从 100 增至 10,000 | 未见房屋成功率：43.5% → 57.0% | 隔离的是覆盖度效应而非递归自改进 |
| **RoboCat** `[35]` | **Q3 代理** | 固定人类数据与模型规模，加入专家自采轨迹 | 堆叠 27% → 46%；抓取水果 1% → 13% | 仅验证单代后继者；仍存在额外采集与训练成本 |
| **CASHER** `[31]` | **Q3 代理** | 由前序通用策略在后续新场景批次中提供示教 | 需人工示教的场景比例：100% → ~40% | 分母为场景数；各批次场景组成不同 |
| **RoboCasa365** `[65]` | **能力保留** | 顺序仅用当前组数据微调，重测预训练旧任务组 | 原子任务 41.5% → 10.6% *（2–3 阶段：24.5% → 1.7%）* | 无旧数据回放的仿真基线 |

---

## 6. 人类输入与持续扩展对照实验协议

### 人类输入与人机协同教学（2 篇）
- **Human–Robot Cross-Training** — Human-Robot Cross-Training: Computational Formulation, Modeling and Evaluation of a Human Team Training Strategy *(HRI 2013)* `[68]` — 展示人机角色互换交叉训练如何改变协作装配中的团队对齐。
- **RoboTeach** — [RoboTeach: How Student Robots’ Preexisting Proficiency and Learning Rate Affect Human Teachers Demonstrating Object Placement](https://doi.org/10.1145/3706598.3713113) *(CHI 2025)* `[69]` — 揭示机器人已有熟练度与学习速度如何反向影响人类教师的示教时长与信心。

### 检验持续扩展的核心对照协议建议（§6.2）
1. **分项核算人类时间成本**：将场景准备、教学示教、接管纠错、结果验证、运行监控、人工等待与重置分别记账，避免仅统计轨迹条数而掩盖隐性人力开销。
2. **跨轮次三条件对照实验**：在不断扩展的场景序列上，对比 **无生成器（纯人工基线）**、**冻结早期策略（隔离单次复用收益）** 与 **持续更新策略（隔离递归更新的累积增益）**。
3. **双视角资源–能力测试**：
   - 在人类准备与指导受限时，变化机器人运行时长与算力预算，测量**可保留的能力覆盖范围**；
   - 在同等自主性能下，分单位对比人类分钟、机器人小时、仿真步数、加速器小时与墙钟时间。
4. **强制旧任务重测与独立验真**：每轮更新后重测历史任务组、对新策略轨迹进行独立人工标注以排除评估器漂移，并在真机上验证修订后的技能接口衔接。

---

## 参与贡献

欢迎通过 Issue 或 Pull Request 补充新的具身递归自改进论文、开源框架或评测基准！提交规范详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
