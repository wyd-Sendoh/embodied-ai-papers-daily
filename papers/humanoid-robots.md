# 人形机器人 (Humanoid Robots)

_自动追踪 arXiv 最新论文，最新更新在最上方。_

## 📅 2027-01-01

### [CarryMPC: CBF-Based Nonlinear MPC for Cooperative Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.51062v1)

- **arXiv**: `2612.51062v1`  |  **提交日期**: 2026-12-31
- **作者**: Ruturaj S. Sambhus, Dohyeon Kim, Kaveh Akbari Hamed

This paper presents CarryMPC, a nonlinear model predictive control (NMPC) framework based on control barrier functions (CBFs) for cooperative loco-manipulation by two humanoid robots carrying a shared payload with both hands. The robots and payload are modeled as a networked kinematic system with rigid grasp constraints, which the proposed discrete-time model preserves exactly. Using only a payload reference, a centralized NMPC coordinates the pelvis and hand motions of both robots, while CBFs promote obstacle avoidance for the payload, hands, and bases, as well as feasible arm postures.…

---

### [SafeRuna: A Benchmark for Safe Robot Motion Execution under Dynamic Human Intrusions](https://arxiv.org/abs/2612.50642v1)

- **arXiv**: `2612.50642v1`  |  **提交日期**: 2026-12-31
- **作者**: Sen Peng, Xin Ma, Hu Li, Yue Cheng, Junfan Lin, Hui Li et al.

Executing prescribed whole-body motions in environments shared with people requires humanoid robots to ensure human safety while preserving the intended motion as much as possible. Adjustments to avoid immediate contact may introduce subsequent risks to nearby individuals or compromise motion continuity. We introduce SafeRuna, a MuJoCo benchmark for evaluating safe humanoid motion execution under dynamic human intrusions. SafeRuna uses prescribed motions as a common reference for identifying potential human-robot conflicts and assessing motion preservation. Across seven public venues, the…

---

### [Robometrics: Benchmarking Human Capabilities for Generalist Humanoid Robots](https://arxiv.org/abs/2612.50307v1)

- **arXiv**: `2612.50307v1`  |  **提交日期**: 2026-12-31
- **作者**: Yuzhe Gu, Reva Agarwal, Andrew Tao, Benjamin Irving, Xiaoliang "David'' Wei, Yi Zhang

Recent agentic systems operate a humanoid robot through a vision-language model and a whole-body controller, and they are emerging as a promising path toward generalist humanoid robots that handle open-ended tasks beyond a fixed set of skills. However, existing humanoid benchmarks focus mostly on motor skills, and their tasks are hand-crafted without a principled account of the abilities that a generalist should have. We introduce \textbf{Robometrics}, a benchmark that is grounded in a well-established assessment of early human development. Our benchmark comprises 150 tasks for a simulated…

---

### [Beyond Task Routing: Conditional Feasible Motion Families for Humanoid Locomotion](https://arxiv.org/abs/2612.50214v1)

- **arXiv**: `2612.50214v1`  |  **提交日期**: 2026-12-31
- **作者**: Xiaoyu Xu

Humanoid locomotion on mountain trails remains challenging because a swing that clears one step can leave the robot unable to reach the next foothold. We present a learning-based framework for all-terrain humanoid locomotion that selects motions according to their predicted effects on successive supports. A conditional feasible motion family captures which closed-loop trajectories complete a route for a given body state, terrain geometry, and command. Coordinate-conditioned supervision preserves distinct swings during policy transfer. Trained on paired executions, our selectors use depth and…

---

### [DOTS: Demonstration-Guided Humanoid Obstacle Course Traversal from Single-Obstacle Motions](https://arxiv.org/abs/2612.49972v1)

- **arXiv**: `2612.49972v1`  |  **提交日期**: 2026-12-31
- **作者**: Haecheol Park, Hyunho Noh, Jaehong Kim, Kamin Lee, Hyoeun Kim, Beomjoon Kim

Humanoid robots need to adapt and connect whole-body movements to traverse a sequence of obstacles in environments designed for humans. To learn these movements, existing methods use reinforcement learning to track human reference motions. However, the demonstrated movements may no longer be appropriate when obstacle geometries or arrangements change. In such cases, tracking-based methods often require additional motion data that are difficult to generate or labor-intensive to collect. We present DOTS, which learns to adapt and connect whole-body movements from a small set of human motion…

---

## 📅 2026-12-31

### [Do We Need Agents at Test Time? Rethinking Agentic Vision-and-Language Navigation](https://arxiv.org/abs/2612.49133v1)

- **arXiv**: `2612.49133v1`  |  **提交日期**: 2026-12-30
- **作者**: Liwei Zhu, Sen Wang, Leyan Zhou, Yunfei Bao, Miao Kang, Jie Wang et al.

Does adaptive navigation require a planning agent at test time? Existing agentic vision-and-language navigation (VLN) methods rely on online reasoning to orchestrate skills, verify task progress, and recover from deviations. We observe that, while navigation tasks vary, much of their decision logic is shared across instructions and environments. This motivates \textbf{A2G} (\textbf{A}gents to \textbf{G}raphs), a framework that shifts agentic reasoning from online decision-making to offline policy construction. A2G compiles navigation experience into a reusable, executable policy graph through…

---

### [AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion](https://arxiv.org/abs/2612.47790v1)

- **arXiv**: `2612.47790v1`  |  **提交日期**: 2026-12-30
- **作者**: Yu Ma, Yi Feng, Zuyi Xiong, Zhongxing Yang, Mingjian Sun, Feifei Zhang et al.

LiDARs and stereo cameras are commonly used in drivable area detection to acquire 3D spatial information. However, multi-source data fusion methods rely heavily on high-precision hardware synchronization, calibration, and rectification, which complicates practical deployment. Furthermore, most existing approaches are evaluated on public driving datasets and often yield only marginal accuracy gains. They often overlook the balance between accuracy and efficiency, a factor that is particularly vital for real-world applications. To address these challenges, in this study, we propose AppiaDet, a…

---

## 📅 2026-12-30

### [OmniTree: Overcoming Cross-Motion Optimization Conflicts in Humanoid Motion Tracking via Conflict-Driven Expert Tree](https://arxiv.org/abs/2612.46645v1)

- **arXiv**: `2612.46645v1`  |  **提交日期**: 2026-12-29
- **作者**: Ziming Wang, Wei Sui, Chuanchen Luo, Yuxi Liu, Lijun Han, Shixiang Tang et al.

General-purpose humanoid robots require motion-tracking policies capable of executing a broad repertoire of whole-body behaviors. However, jointly training a single policy on heterogeneous motions often leads to compromise solutions, where compatible motions are learned effectively while motions with conflicting optimization demands remain underfit. We identify this failure mode as cross-motion optimization conflict and propose OmniTree, a teacher-student framework that resolves such conflicts through a conflict-driven expert tree. In the teacher phase, OmniTree employs a conflict probe to…

---

### [EmoLo: Emotion-Inspired Expressive Locomotion via Single-Policy Reinforcement Learning on Low-Cost Bipedal Robots](https://arxiv.org/abs/2612.45594v1)

- **arXiv**: `2612.45594v1`  |  **提交日期**: 2026-12-28
- **作者**: Masato Kobayashi

Legged robots in human-centered settings should combine reliable locomotion with behavior that is expressive and easy to interpret. This paper presents a style-conditioned reinforcement learning framework for Open Duck Mini V2 that generates emotion-inspired walking behavior through three discrete styles (Happy, Neutral, and Sad) using a single shared policy. The policy is trained in simulation with a two-part objective: locomotion terms are inherited from an open-source baseline, while a compact style objective modulates head-pitch posture and motion activity through bounded rewards and a…

---

### [Bilaterally Equivariant and Modular Architecture for Learning General-Terrain Humanoid Locomotion](https://arxiv.org/abs/2612.45000v1)

- **arXiv**: `2612.45000v1`  |  **提交日期**: 2026-12-28
- **作者**: Yoonyoung Cho, Dongjae Moon, Beomjoon Kim

General-terrain humanoid locomotion requires coordinated control to accommodate diverse terrain constraints, such as elevation changes, obstacles, and overhead clearances. When learning behaviors that satisfy such diverse conditions, two challenges arise: first, conflicting control constraints across terrains can hinder optimization and potentially yield suboptimal behavior; second, the bilateral morphology of humanoids creates redundancy in skill acquisition, as behaviors for contralateral limbs may need to be learned independently despite their underlying symmetry. We present Bi-HAM, a…

---

### [PACT: Learning Perceptive Humanoid Traversal through Contact and Path Composition](https://arxiv.org/abs/2612.44993v1)

- **arXiv**: `2612.44993v1`  |  **提交日期**: 2026-12-28
- **作者**: Yoontae Cho, Junhyek Han, Beomjoon Kim

To work in human environments, humanoid robots must traverse scenes that constrain the whole body, such as ladders, hurdle courses, and windows. Since such traversal is hard to learn from a sparse task reward, tracking demonstrations with reinforcement learning has emerged as a promising alternative. However, demonstrations are scene-specific and costly, and policies trained on a few generalize poorly to unseen geometries. To address this, we propose Path and Contact for Traversal (PACT), which generates new reference motions for many training scenes from a few demonstrations. It builds on…

---

### [Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44265v2)

- **arXiv**: `2612.44265v2`  |  **提交日期**: 2026-12-28
- **作者**: Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi, Chenjia Bai, Xuelong Li

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present $γ_0$, a coarse-to-fine world-action model for humanoid whole-body loco-manipulation. Our approach builds on the observation that the same hand-object interaction can be realized through different whole-body motions. This flexibility allows us to…

---

## 📅 2026-12-29

### [Learning Decision-Aware Forward Dynamics with Path-Conditioned Risk for Humanoid Navigation](https://arxiv.org/abs/2612.44446v1)

- **arXiv**: `2612.44446v1`  |  **提交日期**: 2026-12-28
- **作者**: Hanjun Kim, Dong-Guw Lee, Ayoung Kim

Safe humanoid navigation on stairs and cluttered terrain requires anticipating how a walking policy responds to commands. Learned forward dynamics models (FDMs) predict motion and failure risk, but accuracy on recorded trajectories (rollouts) does not ensure reliable risk ranking among candidate commands from the same state. Near humanoid locomotion limits, small state and contact variations can change the outcome of identical commands, and planners may favor trajectories with underestimated risk. In this work, we present a decision-aware perceptive FDM for humanoid navigation that predicts…

---

### [Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44265v1)

- **arXiv**: `2612.44265v1`  |  **提交日期**: 2026-12-28
- **作者**: Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi, Chenjia Bai, Xuelong Li

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present $γ_0$, a coarse-to-fine world-action model for humanoid whole-body loco-manipulation. Our approach builds on the observation that the same hand-object interaction can be realized through different whole-body motions. This flexibility allows us to…

---

### [BEHAVIOR Humanoid: A Large-scale Loco-manipulation Simulation Benchmark for Whole-body Intelligence](https://arxiv.org/abs/2612.44088v1)

- **arXiv**: `2612.44088v1`  |  **提交日期**: 2026-12-28
- **作者**: Pengyu Mo, Po-Yun Cheng, Chao-Chin Cheng, Yu-Wei Lin, Junying Wang, Evans Han et al.

Many everyday tasks in human environments require coordinated whole-body motion of legs and hands. Humanoid robots are well suited to these tasks because their embodiment fits spaces and objects designed for humans. Humanoid policies are evolving rapidly, but progress on whole-body tasks is challenging to measure without a common benchmark. Simulation has become a standard tool for benchmarking robot policies at scale, yet existing large-scale benchmarks mainly target tabletop arms and wheeled mobile manipulators. The few humanoid benchmarks cover only a handful of simple tasks with limited…

---

### [The Same Action in Every Country: Measuring Cultural Etiquette in Language Model Planners for Humanoid Robots](https://arxiv.org/abs/2612.43528v1)

- **arXiv**: `2612.43528v1`  |  **提交日期**: 2026-12-27
- **作者**: Huichan Seo

Language models increasingly plan the actions of robots, including humanoids that work in homes. There, the polite action depends on the country: a gift is usually opened in front of the giver in Germany and put aside in China. We test whether the country changes the action that a model selects for a robot. We collect 142 documented country-norm pairs in five families of etiquette and evaluate seven open-weight models with 7 to 8 billion parameters. We introduce country sensitivity, which measures how well a model's preference ranks countries with a documented norm above other countries (0.5…

---

### [Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots](https://arxiv.org/abs/2612.43096v1)

- **arXiv**: `2612.43096v1`  |  **提交日期**: 2026-12-27
- **作者**: Yan Gong, Zheng Chu, Hari Mohan Pandey, Jingrui Hou

LLM agents such as Codex and OpenCode live in the world of software. We extend them into the physical world by giving them a body. An off-the-shelf command-line (CLI) agent can then operate a full humanoid robot: it walks, squats, and uses both hands to finish household tasks, with no robot training and no task-specific code. What makes this possible is Agent2Body, an operating platform between the agent and a whole-body controller. It offers short commands that move the whole body, images and distances on demand, and a receipt after every motion that says how far the robot moved, what is…

---

## 📅 2026-12-25

### [Acceptance of Autonomous Mobile and Humanoid Service Robots in Application Contexts: The Role of Trust, Perceived Safety, and Intention to Use](https://arxiv.org/abs/2612.40767v1)

- **arXiv**: `2612.40767v1`  |  **提交日期**: 2026-12-24
- **作者**: Michael Danner, Jan Weber, Bakir Hadžić, Wenjing Cao, Matthias Rätsch

Service robots are increasingly deployed in human-shared environments to provide orientation, information, and guidance. Their successful integration depends not only on technical performance, but also on human acceptance, particularly trust, perceived safety and security, and intention to use. This paper examines students' acceptance of autonomous mobile and humanoid service robots using a scenario-based online survey. A $2 \times 3$ within-subject design combined two robot types with three application contexts: a university campus, a railway station, and a hospital. Across all scenarios,…

---

### [GRAM: Geometric Relational Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.40603v1)

- **arXiv**: `2612.40603v1`  |  **提交日期**: 2026-12-24
- **作者**: Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei et al.

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric…

---

### [Design and Analysis of Nano Medical Foundation Models](https://arxiv.org/abs/2612.39824v1)

- **arXiv**: `2612.39824v1`  |  **提交日期**: 2026-12-23
- **作者**: Yen-Che Hsiao, Abhishek Dutta

This study proposes a reproducible workflow for designing and analyzing sub-100-million-parameter decoder-only language models (LMs) from scratch for medical question answering (QA). The workflow integrates synthetic data generation, architectural hyperparameter tuning, and a three-level evaluation methodology measuring training-set memorization, paraphrase generalization, and knowledge-based generalization. A synthetic dataset of approximately 318,000 samples was generated using Qwen3-14B as the teacher model, and hyperparameter tuning led to the selection of a 51.5-million-parameter…

---

### [SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller](https://arxiv.org/abs/2612.39819v1)

- **arXiv**: `2612.39819v1`  |  **提交日期**: 2026-12-23
- **作者**: Jinyi Sun, Zuxing Lu, Yangsong Zhang, Han Zhou, Kangjie Ye, Ivan Laptev et al.

Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retargeting artifacts, while whole-body controllers often degrade on unfamiliar generated compositions and…

---

## 📅 2026-12-24

### [Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives](https://arxiv.org/abs/2612.39146v1)

- **arXiv**: `2612.39146v1`  |  **提交日期**: 2026-12-23
- **作者**: Irfan Tito Kurniawan, Guanda Li, Wei Zhu, Mitsuhiro Hayashibe

Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance. With deep reinforcement learning (DRL), making each style controllable and terrain-adaptive typically requires dedicated rewards, motion data across speeds and terrains, or extra networks and training stages. We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s). The policy adapts each clip to velocity commands and terrain by adjusting its playback rate and adding joint-angle…

---

### [AnticipSteer: Closed-Loop Anticipatory Steering of Motion Diffusion in Real Crowds](https://arxiv.org/abs/2612.38400v1)

- **arXiv**: `2612.38400v1`  |  **提交日期**: 2026-12-23
- **作者**: Lu Dong, Deep Patel, Iain Melvin, Ruiqi Xian, Xiao Wang, Martin Renqiang Min et al.

Generating goal-directed whole-body human motion among moving people is key to populating virtual environments and to synthesizing training data for humanoid robots, yet remains challenging: pretrained motion generators are unaware of other people, avoiding them requires anticipating where they will be, and forecasts of human motion are inevitably imperfect. Prior methods either generate whole-body motion in static scenes without people, or steer a point or a disc through a crowd and leave the arms and legs unchecked. We propose AnticipSteer, a closed-loop framework that steers a frozen…

---

## 📅 2026-12-23

### [Beyond Incremental Trajectory: Diffusion Policy for Visual Navigation Centered on Absolute Trajectory Representations](https://arxiv.org/abs/2612.36216v1)

- **arXiv**: `2612.36216v1`  |  **提交日期**: 2026-12-22
- **作者**: Yuan Ding, Bingxu Zhu, Nan Luo, Mingbo Zhang, Yuhan Wang, Ke Li et al.

Visual navigation seeks continuous closed-loop generation of safe, coherent, executable trajectories from onboard visual observations. Diffusion-based navigation policies commonly generate sequences of motion increments, causing inference errors to accumulate and impair executability and geometric quality of generated trajectories. We propose ArcDP, an absolute-representation-centered diffusion policy for visual navigation. While preserving the global geometric correlations of trajectory points during training and generation, it eliminates the error accumulation introduced by incremental…

---

### [Design and Control of an Open-Source Biped under Intrinsic Structural Compliance](https://arxiv.org/abs/2612.35944v1)

- **arXiv**: `2612.35944v1`  |  **提交日期**: 2026-12-21
- **作者**: Elena Sorina Lupu, Patrick Spieler, Leo Zhang, Adrian B. Ghansah, Xichen Shi, Soon-Jo Chung

This paper presents the design, development, and control of an open-source bipedal robot for research. Built with low-cost fabrication and 3D-printed components, our robot has more compliant legs than comparable robots. We hypothesize that a single linear hip-spring model captures this compliance across three walking controllers, though model-based and learned approaches differ sharply in their sensitivity to model mismatch. As a baseline, a capture point controller corrects for leg deflection with a static deformation compensator. Two reinforcement learning (RL) policies, learned with…

---

### [Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://arxiv.org/abs/2612.35514v1)

- **arXiv**: `2612.35514v1`  |  **提交日期**: 2026-12-21
- **作者**: Runpei Dong, Xialin He, Saurabh Gupta, C. Karen Liu

We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified reflections, tools, and skills into transferable context without weight updates. We present SIMON, built on code as self-improving motion synthesis: it writes 50 Hz whole-body…

---

### [Preparing for Humanoid Robot Integration in Construction Sites: Autonomy, Operational Integration, and Safety Management](https://arxiv.org/abs/2612.35051v1)

- **arXiv**: `2612.35051v1`  |  **提交日期**: 2026-12-21
- **作者**: Sihoo Yoon, Kanghyeok Yang, Changbum Ryan Ahn, Namgyun Kim

Rapid advances in physical AI and humanoid robotics are opening new possibilities for construction automation. Their integration into construction sites raises fundamental questions about industry preparedness. While previous studies have examined construction robot adoption and technical capabilities, limited evidence is available on how expectations regarding humanoid robots translate into site management arrangements. To this end, this study examined construction practitioner perspectives on humanoid robot autonomy, operational integration, and safety management. Six critical management…

---

### [ConfluxNav: Unifying RL Specialists via On-Policy Distillation for Generalist Embodied Navigation](https://arxiv.org/abs/2612.34907v1)

- **arXiv**: `2612.34907v1`  |  **提交日期**: 2026-12-21
- **作者**: Aocheng Luo, Shaoan Wang, Shihan Kong, Xiheng Yu, Yifei Wang, Xingyu Chen et al.

Online reinforcement learning (RL) has emerged as an effective approach to improving vision-and-language navigation beyond imitation learning. However, extending RL to multiple navigation tasks can undermine the performance of individual tasks. Empirically, a policy trained jointly on instruction following, object goal navigation and embodied visual tracking underperforms its single-task counterparts. To address this, we present ConfluxNav, a framework that decouples task specialization from policy unification. We first train a dedicated RL specialist for each task family and subsequently…

---

## 📅 2026-12-22

### [Counterfactual Residual Learning for Arm-Induced Dynamic Coupling in Wheeled Bipedal Robots](https://arxiv.org/abs/2612.34182v1)

- **arXiv**: `2612.34182v1`  |  **提交日期**: 2026-12-21
- **作者**: Runze Zheng, Wei Zhu, Mitsuhiro Hayashibe

Wheeled bipedal robots enable more agile and efficient loco-manipulation than purely legged robots. However, due to their inherently unstable dynamics, arm-induced dynamic coupling readily degrades both locomotion tracking accuracy and body stability. We propose counterfactual residual learning (CRL), a hierarchical whole-body control framework that augments existing nominal locomotion and manipulation controllers instead of training a full control stack end to end. The learned residual policy compensates for arm-induced dynamic coupling solely through wheel-torque corrections, leaving…

---

### [Lagrange: Topology-Aware Compilation and Adaptive Contact-Pool Isolation for Heterogeneous GPU Robot Learning](https://arxiv.org/abs/2612.33284v1)

- **arXiv**: `2612.33284v1`  |  **提交日期**: 2026-12-20
- **作者**: Fangcheng Jin, Yuqi Wang, Xiaoze Yuan, Guodong Yang, Zhengtao Zhang, En Li et al.

GPU-parallel physics engines accelerate robot reinforcement learning by stepping thousands of environments in lockstep inside a single compiled execution graph. However, this design assumes a static scene topology and a fixed shared contact pool across all parallel worlds. When training spans heterogeneous scenes, such as variable-object clutter, articulated furniture, uneven terrain, or multiple robot morphologies, practitioners must either pad every world to the union of all objects, wasting memory and compute, or step separate simulator instances serially, sacrificing GPU concurrency. We…

---

### [Movens-Live: Humanoid Full-Duplex Interaction with Concurrent Speech and Whole-Body Motion](https://arxiv.org/abs/2612.33213v1)

- **arXiv**: `2612.33213v1`  |  **提交日期**: 2026-12-20
- **作者**: Tinghong Ye, Wendong Bu, Xinglei Pang, Zekai Li, Yujin Long, Zhiyuan Liu et al.

Humanoid robots have shown significant promise for homes and public spaces, where they must keep understanding people while speaking and moving. However, current methods face critical limitations in such interaction, including reliance on pre-segmented instructions, deciding when to respond from speech alone, and a lack of motion continuity across interaction events. To address these challenges, we propose Movens-Live, an end-to-end humanoid full-duplex model that generates concurrent speech and whole-body motion from a continuous audiovisual stream. Specifically, we begin by designing shared…

---

### [Density-Aware Policy Adaptation for Reference-Guided Whole-Body Loco-Manipulation](https://arxiv.org/abs/2612.32859v1)

- **arXiv**: `2612.32859v1`  |  **提交日期**: 2026-12-20
- **作者**: Feifan Liu, Yongyan Wen, Peng Liu, Siyuan Li

Whole-body loco-manipulation represents a core capability of embodied agents, particularly for humanoid robots across diverse real-world applications. Existing approaches that leverage human-object interaction (HOI) data as motion priors or references primarily rely on observed human and object motions, while physical object properties that are critical to manipulation, such as density, are typically not directly observable from the data. When object density varies, the control policy must adapt to the resulting interaction dynamics, while the original HOI reference may become incompatible…

---

### ["Iron Buddies": Embedding, Resisting, and Extending Robot Imaginaries at China's Spring Festival Gala](https://arxiv.org/abs/2612.31958v1)

- **arXiv**: `2612.31958v1`  |  **提交日期**: 2026-12-19
- **作者**: Jiangen He, Jiaying 'Lizzy' Liu, Wanqi Zhang

China's Spring Festival Gala in 2025 and 2026, a nationally televised variety show, presents a state-sponsored vision of humanoid robots in three roles, as symbols of national capability, household workers, and family companions. Prior work investigates Chinese sociotechnical imaginaries from official texts but says less about how audiences interpret such visions on screen. We examine three layers of public response to all four acts featuring full-size humanoid robots in the 2025 and 2026 Galas. On Bilibili, a Chinese video platform, we collected 18,147 danmu (messages overlaid on specific…

---

## 📅 2026-12-21

### [From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment of Assistive Humanoids](https://arxiv.org/abs/2612.29852v1)

- **arXiv**: `2612.29852v1`  |  **提交日期**: 2026-12-18
- **作者**: Yuan Liu, Hongyan Chang, Haohan Li, Shiyu Chen, Brian Baetz, Zhen Gao

Humanoid robots are increasingly considered for older-adult care, but their value depends on how they support everyday activities without compromising safety, personal choice, or human relationships. This study uses a focused critical literature review and two constructed scenarios to examine mobility assistance: non-contact indoor accompaniment for an older adult who walks independently (Scenario A), and a humanoid robot pushing an occupied wheelchair, along an indoor to outdoor route (Scenario B). Both are assessed through six shared dimensions: care needs and control over movement; safety,…

---

## 📅 2026-12-18

### [MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models](https://arxiv.org/abs/2612.29267v1)

- **arXiv**: `2612.29267v1`  |  **提交日期**: 2026-12-17
- **作者**: Chuye Hong, Qiayuan Liao, Koushil Sreenath

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then…

---

### [MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers](https://arxiv.org/abs/2612.28923v1)

- **arXiv**: `2612.28923v1`  |  **提交日期**: 2026-12-17
- **作者**: Jooyoung Bae, Kyung-Rok Rho, Chaeyoung Lee, Seong-Woo Kim

Human motion capture datasets, long used in computer graphics and animation, are now essential resources for humanoid robot learning. By retargeting human motions to robots and training them to track these motions, humanoid robots can perform diverse, natural human-like movements, including locomotion, sports, and object interaction. Motion capture datasets have recently also been released to support humanoid robot learning. However, existing human motion datasets primarily focus on whole-body motion and cover only a limited range of motion categories. We present MOTIF, a language-annotated…

---

### [RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments](https://arxiv.org/abs/2612.28726v1)

- **arXiv**: `2612.28726v1`  |  **提交日期**: 2026-12-17
- **作者**: Mengyang Li, Shengmin Song, Youquan Liu, Wenhui Wei, Alan Liang, Yu Yang et al.

Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench) with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012 m$^2$), 269 routes (15.8 km), and 1,614 PointGoal and vision-and-language navigation (VLN) episodes across three nested crowd loads. Evaluating 25 specialized policies, two open-source vision-language models, four frontier large language models…

---

### [IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR](https://arxiv.org/abs/2612.28180v1)

- **arXiv**: `2612.28180v1`  |  **提交日期**: 2026-12-17
- **作者**: Bertram Taetz, Janki Dodiya, Armin Grasnick, Gabriele Bleser-Taetz

Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual architecture and research agenda for interactive motion agents based on Small Foundation Models (SFMs) and continual personalization. Building on an initial XR motion-agent architecture and offline prototype, IMA-XR generalizes the system perspective by integrating multimodal capture, scene-aware reasoning, motion-language processing, hybrid modular…

---

### [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999v2)

- **arXiv**: `2612.24999v2`  |  **提交日期**: 2026-12-15
- **作者**: Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi et al.

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and…

---

## 📅 2026-12-17

### [Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution](https://arxiv.org/abs/2612.26114v1)

- **arXiv**: `2612.26114v1`  |  **提交日期**: 2026-12-16
- **作者**: Jin Cao, Wenkun He, Shixun Huang, Haonan Ge, Yunze Liu, Jing Wang et al.

A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework for any-video, any-robot real-to-sim built for sim-to-real agent evolution. From ordinary robot video and known robot geometry (with joint or depth logs when available), Narcissus decouples fast physics from offline path-traced camera…

---

### [Comet: Growing Full-Body Motion from Egocentric Observations](https://arxiv.org/abs/2612.25656v1)

- **arXiv**: `2612.25656v1`  |  **提交日期**: 2026-12-16
- **作者**: Chaitanya Patel, Mathis Petrovich, Davis Rempe, Yufei Ye, Kevin Xie, Ehsan Adeli et al.

Recovering full-body motion from head-mounted sensors is severely underconstrained: the camera trajectory is available, but the wearer's hands and body are observed only intermittently. Image-based detections introduce additional uncertainty, as errors like jitter can propagate into the reconstructed motion. We present Comet, a motion diffusion model that formulates egocentric full-body reconstruction as generative motion inpainting. Our camera-rooted motion representation includes joint ray-depth features, allowing heterogeneous observations to directly overwrite subsets of the motion…

---

## 📅 2026-12-16

### [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999v1)

- **arXiv**: `2612.24999v1`  |  **提交日期**: 2026-12-15
- **作者**: Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi et al.

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and…

---

### [Learning Motion Priors for Robust Human-Like Path-Conditioned Humanoid Whole-Body Control](https://arxiv.org/abs/2612.24638v1)

- **arXiv**: `2612.24638v1`  |  **提交日期**: 2026-12-15
- **作者**: Hang Zhou, Zhenqi Wei, Peiwen Lin, Chuang Wang

Human-like path-conditioned humanoid locomotion presents two challenges. Local path commands underspecify whole-body coordination, and closed-loop policy adaptation can degrade motion priors learned from human demonstrations. We propose a three-stage framework that transfers human locomotion priors to path-conditioned whole-body control. First, a state-conditioned motion encoder and an auxiliary reconstruction objective learn a control-oriented representation that retains whole-body motion information. Second, cross-condition latent distillation transfers this representation to a path…

---

### [Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality](https://arxiv.org/abs/2612.24210v1)

- **arXiv**: `2612.24210v1`  |  **提交日期**: 2026-12-15
- **作者**: Gabriele Bleser-Taetz, Florian Simroth, Janki Dodiya, Armin Grasnick, Bertram Taetz

Embodied agents in extended reality (XR) should be able to understand and generate movement, respond to complex requests, and acquire new skills from demonstrations. We propose (1) a modular target architecture connecting multimodal capture, an XR application with a reasoning-enabled motion-language AI core, and embodied output, and (2) a demonstration-based personalization workflow for extending the AI core with new motion skills. Building on Motion-Agent, the AI core combines a reasoning model with a motion-language model for motion-to-text and text-to-motion. An initial offline…

---

### [XRetarget: Cross-Robot Humanoid Motion Retargeting via Transfer of Link Orientations and Foot-Contact Timing](https://arxiv.org/abs/2612.23821v1)

- **arXiv**: `2612.23821v1`  |  **提交日期**: 2026-12-15
- **作者**: Yu Du, Huaijin Pi, Peng Zhang, Renjiao Yi, Ruizhen Hu, Shanshan Li et al.

Robot-to-robot motion retargeting adapts existing humanoid motions to robots with different body proportions and kinematic structures. Existing methods typically scale source keypoint positions by the relative robot sizes and fit the target pose to them through inverse kinematics. However, these positions depend on the source robot's link lengths and proportions, so fitting them can conflict with the target's geometric constraints, causing ground penetration and self-collision. Our key insight is that link orientations provide posture references, while geometric constraints guide how these…

---

### [Learning to Walk from CAD: PPO-Based Locomotion Control for the PaiByTwo Biped](https://arxiv.org/abs/2612.23809v1)

- **arXiv**: `2612.23809v1`  |  **提交日期**: 2026-12-15
- **作者**: Dr Gaurav Bhardwaj

We present a pipeline that turns a mechanical CAD assembly of a 1.32m bipedal robot directly into a learned walking controller. The single-file STL of the PaiByTwo biped is segmented into rigid links, and the servo pivot axes are located from the U-bracket geometry. The result is a MuJoCo model with five actuated joints per leg: hip yaw, hip pitch, knee, ankle pitch and ankle roll. A velocity-commandconditioned walking policy is then trained with Proximal Policy Optimization (PPO) in MuJoCo MJX, which simulates 8192 robots in parallel on one NVIDIA H100 GPU. The policy runs at 50 Hz and…

---

### [Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos](https://arxiv.org/abs/2612.23185v1)

- **arXiv**: `2612.23185v1`  |  **提交日期**: 2026-12-14
- **作者**: Weijie Shen, Yitian Liu, Zhixuan Liang, Yiming Meng, Yusen Qin, Yichao Yan et al.

Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots. A single third-person camera can capture how people coordinate their hands, shift their weight, and navigate obstacles as they manipulate objects. What would it take to turn these everyday observations into physically executable humanoid demonstrations? We present Human, Meta-Human, Humanoid, a three-stage framework for monocular video. First, Agent-Guided 4D Reconstruction (A4R) fits human and object motion using contact intervals identified by multimodal agents. Within each stable hold, a…

---

## 📅 2026-12-15

### [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](https://arxiv.org/abs/2612.22962v1)

- **arXiv**: `2612.22962v1`  |  **提交日期**: 2026-12-14
- **作者**: Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu, Qiayuan Liao, Koushil Sreenath

General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid motion tracking as a safety-constrained optimal control problem and solves its epigraph form via bilevel optimization. In the inner problem, we learn a budget-conditioned tracking policy through a differentiable world model. The budget…

---

### [LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution](https://arxiv.org/abs/2612.22771v1)

- **arXiv**: `2612.22771v1`  |  **提交日期**: 2026-12-14
- **作者**: Fan Bai, Zhe Wang, Yu Gu, Wuyang Li, Junqi Yang, Shuailin Li et al.

As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution.…

---

### [SoloXR: Streamlined XR Teleoperation for Humanoid Data Collection](https://arxiv.org/abs/2612.21978v1)

- **arXiv**: `2612.21978v1`  |  **提交日期**: 2026-12-14
- **作者**: Matteo Calabria, Marvin Lichtsteiner, Hao Zhu, Jorge Peña Queralta

Extended reality (XR) headsets offer a reusable interface for teleoperating high-DoF bimanual and humanoid robots, yet turning live teleoperation into scalable real-world data collection remains a workflow bottleneck. Existing XR setups often need a second operator at a keyboard to start and save episodes and to reset the scene, while the operator wearing the headset must teleoperate the arms back inside every episode, which lengthens episodes and risks collisions with the workspace. We present SoloXR, an open-source, onboard XR data-collection pipeline that combines headset-native episode…

---

### [SpeechForcing: Streaming Co-Speech Motion Generation for Humanoid Robots](https://arxiv.org/abs/2612.21790v1)

- **arXiv**: `2612.21790v1`  |  **提交日期**: 2026-12-14
- **作者**: Chengqun Yang, Fulong Liu, Liang Xu, Tengjie Zhu, Xuefeng Lu, Fei Shi et al.

Generating expressive humanoid motion from speech is essential for natural human-robot interaction. While recent methods have begun to generate motion directly for robot embodiments, achieving coherent and responsive motion during continuous speech remains challenging. Existing approaches typically rely on window-based generation, which is fundamentally ill-suited for causal streaming. To bridge this gap, we present SpeechForcing, a causal speech-to-humanoid motion generation framework that models executable motion directly in the target robot space. We first convert human co-speech motion…

---

### [Learning Contact-Guided Blind Navigation for Humanoid Robots](https://arxiv.org/abs/2612.20769v1)

- **arXiv**: `2612.20769v1`  |  **提交日期**: 2026-12-13
- **作者**: Shaohang Xu, Shing Ming Wong, Chung Yui Yeung, Wai Nam Tung, Gabriel Lai, Chin Pang Ho

Humanoid navigation typically relies on cameras, depth sensors or LiDARs to avoid obstacles before physical interaction. These sensing modalities, however, may become unreliable in darkness, smoke, or environments containing transparent and reflective objects. This work studies contact-guided blind navigation, where a humanoid robot must reach a local target without remote obstacle sensing and receives only two binary hand-contact signals as obstacle-specific observations. To this end, we propose a hierarchical teacher-student framework to train a navigation policy built upon a locomotion…

---

## 📅 2026-12-14

### [PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints](https://arxiv.org/abs/2612.18951v1)

- **arXiv**: `2612.18951v1`  |  **提交日期**: 2026-12-11
- **作者**: Seokju Lee, Jeongtae Lee, Jeonghyeok Lim, Dongil Park, Kyung-Soo Kim

Estimating a humanoid robot's orientation, velocity, and position from proprioceptive measurements remains challenging due to accumulated inertial errors and changing contact conditions. Existing learning-based estimators generally require recorded motion data for training, even without ground-truth state supervision. To eliminate this dependency, we propose PINE (Physics-Informed Neural Estimation), a humanoid state estimation framework trained from physical constraints without motion trajectories. PINE generates independent collocation points from a robot model and learns state corrections…

---

### [Reinforcement Learning of Reduced-Order Models for Frontal-Plane Stability of Bipedal Systems](https://arxiv.org/abs/2612.18815v1)

- **arXiv**: `2612.18815v1`  |  **提交日期**: 2026-12-11
- **作者**: Harsha Karunanayaka, Mohammad H. Mahoor, Matt H. Gordon

Achieving stable bipedal locomotion in the frontal plane at low stride frequencies remains challenging, particularly as the complexity of the model increases. We introduce a reinforcement learning (RL) framework for shaping swing leg length trajectories in actuated spring loaded inverted pendulum (ASLIP) models without reference gaits, while lateral foot placement remains governed by a Raibert style controller. At the evaluated stride duration of T = 0.5 s, the learned policies achieved fall free locomotion in all model configurations and reduced the impact forces associated with leg mass.…

---

### [Dynamic Whole-Body Optimization for Humanoid Heavy Lifting: Real-Time Control and Dynamic Retargeting](https://arxiv.org/abs/2612.18778v1)

- **arXiv**: `2612.18778v1`  |  **提交日期**: 2026-12-11
- **作者**: Nicholas Adrian, Charles Khazoom, Shubham Singh, Steven Jens Jorgensen, Patrick M Wensing

Dynamic manipulation of heavy payloads presents a significant challenge for humanoid robots. The large inertia of the object can substantially affect the robot's dynamics and makes it difficult to ensure stability while simultaneously satisfying physical constraints. Using a whole-body model rather than a reduced model during motion planning can greatly improve the solution, but this is difficult because of its high computational demands. In this work, we present a payload-aware extension to a whole-body model predictive control (MPC) pipeline that represents the manipulated object explicitly…

---

### [Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot](https://arxiv.org/abs/2612.18668v1)

- **arXiv**: `2612.18668v1`  |  **提交日期**: 2026-12-11
- **作者**:  Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo et al.

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned…

---

### [SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients](https://arxiv.org/abs/2612.18505v1)

- **arXiv**: `2612.18505v1`  |  **提交日期**: 2026-12-11
- **作者**: Haitong He, Hairuo Wei, Xinrong Yang, Zikang Zhu, Yangsheng Ye, Qun Wang et al.

Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on flat ground, but uneven terrain requires adjustments to foot placement and timing. We hypothesize that terrain- and contact-related gradients help the robot make these adjustments. We present SHADOW, a single controller trained through a terrain-grounded differentiable world model using flat-ground references on independently sampled terrains. A planar foothold gradient guides the feet away from stair edges. At each rollout step, forward kinematics computes terrain geometry…

---

### [RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation](https://arxiv.org/abs/2612.18229v1)

- **arXiv**: `2612.18229v1`  |  **提交日期**: 2026-12-11
- **作者**: Jiankun Peng, Yuechuan Ma, Minjing Dong, Jing Han, Jufeng Yang, Ming Gao et al.

Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory, yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions, such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable cues about the relative stages of different locations along a route. To better exploit this information, we propose RPGNav, a reference-route progress-guided framework that enriches online topological planning with node-level route-stage…

---

## 📅 2026-12-11

### [BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion](https://arxiv.org/abs/2612.16671v1)

- **arXiv**: `2612.16671v1`  |  **提交日期**: 2026-12-10
- **作者**: Yiwen Wang, Sicen Li, Xikun Liu, Ruiqi Yu, Linqiang Zheng, Chao Li et al.

Humanoid robots require reliable terrain perception when traversing complex terrains such as stairs, high platforms, and gaps. Light detection and ranging (LiDAR) height maps can provide structured terrain information, but point cloud noise, occlusion, and odometry drift cause real-world height maps to deviate from simulation inputs, degrading foot-placement accuracy and locomotion stability. To this end, we propose BriLL, a perceptive locomotion framework for humanoids that combines a Height-Reference-Invariant Terrain Representation with onboard mapping. We subtract the map mean to remove…

---

### [BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy](https://arxiv.org/abs/2612.16041v1)

- **arXiv**: `2612.16041v1`  |  **提交日期**: 2026-12-10
- **作者**: Zhen Yang, Peizhong Ge, Muzi Wang, Yihan Fang, Ruixiang Wang, Hengyan Liu et al.

Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control hierarchies and large-scale model training, making it costly to deploy these capabilities on new humanoid embodiments. Building on the perception and planning capabilities of pretrained vision-language models (VLMs), we introduce BodyHarness, a simple, unified two-level framework that pairs a pretrained VLM with efficiently trained motor experts for diverse whole-body tasks. Given an instruction and the current observation, the VLM identifies task-relevant objects, decomposes…

---

### [FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions](https://arxiv.org/abs/2612.15683v1)

- **arXiv**: `2612.15683v1`  |  **提交日期**: 2026-12-09
- **作者**: Daniel Zou, Shalin Jain, Xianghui Xie, Ziqiang Huang, Hang Qiu, Umar Iqbal et al.

Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable sensors, with 43.6 hours of multiview stereo video of 50 subjects interacting with 96 everyday objects. An automatic pipeline annotates the recordings by fusing per-view predictions of vision foundation models into whole-body motion and…

---

## 📅 2026-12-10

### [LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze](https://arxiv.org/abs/2612.15247v1)

- **arXiv**: `2612.15247v1`  |  **提交日期**: 2026-12-09
- **作者**: Fan Yang, David Hoeller, Mitja Alge, Dylan Vogel, Julian Nubert, Nikita Rudin et al.

Humanoid navigation on rough terrain often uses perception, planning, and locomotion modules with fixed interfaces, or multi-stage teacher-student training. We present LoNG, which learns locomotion, navigation, and gaze in one policy and one training stage, without human motion references, a teacher policy, or pretrained modules. Learning them at once is hard: decisions range from subsecond balance corrections to route choices rewarded seconds later, and no label says where to look. LoNG separates these time scales in the objective: a dense stability channel and a sparse navigation channel…

---

### [AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots](https://arxiv.org/abs/2612.15111v1)

- **arXiv**: `2612.15111v1`  |  **提交日期**: 2026-12-09
- **作者**: Karam Daaboul, Viktor Wiberg, Erik Wallin, Daniel Lindmark, Anna Johansson, Nikolaos Iakovidis et al.

Robot learning for machines operating in complex physical environments requires simulation of coupled dynamics, contact, and material deformation. Integrating such models into learning environments, however, demands expertise in both computational physics and robotics. AGX Cave is a framework that connects physics-based simulation with configurable robot-learning environments. Built on AGX Dynamics and OpenPLX, it separates reusable physical models and robot assets from scene composition, task definitions, and learning workflows. The framework supports articulated machines interacting with…

---

### [Beyond Physiological Feedback: A Closed-Loop Heart-Rate-Adaptive Humanoid Robot Pacer for Exercise Regulation](https://arxiv.org/abs/2612.14487v1)

- **arXiv**: `2612.14487v1`  |  **提交日期**: 2026-12-09
- **作者**: Jinghao Huang, Haozhe Li, Mary Lin, Jiyao Wang, Dengbo He

Heart-rate (HR) feedback is widely used to regulate running intensity, yet runners may still exceed prescribed intensity during low-intensity training. Conventional wearables present physiological and pacing information but leave runners to interpret it and execute pace changes, creating an experience-dependent feedback-to-action gap. We present a closed-loop, HR-adaptive humanoid pacing system that converts physiological feedback into a physical pace reference that runners can directly follow. The system measures ECG, estimates HR relative to an individualized target zone, and uses a…

---

### [Social touch from a humanoid robot can modulate medial frontal negativity](https://arxiv.org/abs/2612.14267v1)

- **arXiv**: `2612.14267v1`  |  **提交日期**: 2026-12-09
- **作者**: Haruaki Fukuda, Masahiro Shiomi, Kayako Nakagawa, Kazuhiro Ueda

This study explored the emotional effects of social touch in human-robot interaction (HRI) by examining participants' responses to the Ultimatum Game (UG). Social touch can be used to reduce stress, convey affection and build trust; however, its emotional effect in HRIs remains underexplored. We hypothesized that a robot's touch could modulate emotional responses to unfairness in the UG. To investigate this, brain activity in response to unfair proposals in the social game was measured, comparing participants who were touched by a humanoid robot (gentle stroking of the back of the hand; the…

---

### [Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies](https://arxiv.org/abs/2612.13867v1)

- **arXiv**: `2612.13867v1`  |  **提交日期**: 2026-12-08
- **作者**: William Thibault, William Melek, Katja Mombaur

Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance. However, complex trick like those performed by human skateboarders on humanoid robots remains an active area of study, particularly for continuous, chained trick sequences. This work develops a pipeline for performing airborne and ground-based…

---

## 📅 2026-12-09

### [Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control](https://arxiv.org/abs/2612.12764v1)

- **arXiv**: `2612.12764v1`  |  **提交日期**: 2026-12-08
- **作者**: Dixuan Jiang, Weitao Zhang, Gangyang Li, Xueyang Feng, Yunsong Zhang, Yuanyuan Li et al.

Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion. Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically requires task-specific scene models. We propose a motion-conditioned load-augmentation method that provides interaction forces for existing motion demonstrations without explicitly modeling manipulated objects. The method combines…

---

### [MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model](https://arxiv.org/abs/2612.12622v1)

- **arXiv**: `2612.12622v1`  |  **提交日期**: 2026-12-08
- **作者**: Zejian Kang, Mingyu Ma, Zekai Chen, Boyang Shen, Jianjie Zhang, Fan Zhou et al.

Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from which the controller tracks the next pose, so a later error can originate in an earlier target. MimicPhys uses a differentiable world model to predict the motion produced by a fixed controller. We compare predicted poses with…

---

### [ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies](https://arxiv.org/abs/2612.12375v1)

- **arXiv**: `2612.12375v1`  |  **提交日期**: 2026-12-08
- **作者**: Chence Yang, Yuhao Lei, Xiaomeng Yang, Jingwu Luo, Yi Gao, Ci Zhang et al.

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs). Its central design is to optimize a shared texture through a scene-conditioned differentiable observation model, accounting for projection, resampling, photometric variation, and visibility…

---

### [Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids](https://arxiv.org/abs/2612.12202v1)

- **arXiv**: `2612.12202v1`  |  **提交日期**: 2026-12-07
- **作者**: David D. Yuan, Juze Zhang, Heng Yu, Ali Sartaz Khan, Nihar Mudigonda, Logan Wang et al.

Speech language models now hold fluent spoken conversations, but speech alone does not determine how an embodied agent should move. Voice largely sets when to move, yet what kind of behavior to produce depends on whether the agent is speaking or listening, and how much to move varies between people. We present LISMO, which gives a frozen voice language model a controllable whole body, on avatars and humanoid robots alike. The agent's and its partner's speech are routed by role into the voice model, and four motion experts for the face, upper body, hands, and lower body attend to it through…

---

### [HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks](https://arxiv.org/abs/2612.11989v1)

- **arXiv**: `2612.11989v1`  |  **提交日期**: 2026-12-07
- **作者**: Erxin Guo, Jiaxu Kang, Yucheng Huang, Jiangbo Pei, Feifan Wen, Senrong Chen et al.

Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, we introduce HumanoidDojo, a comprehensive humanoid loco-manipulation benchmark with tasks designed directly from practical workflows to preserve their inherent dependencies and physical constraints. HumanoidDojo consists of four evaluation…

---

## 📅 2026-12-08

### [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1)

- **arXiv**: `2612.11498v1`  |  **提交日期**: 2026-12-07
- **作者**: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu et al.

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these challenges, we propose Humanoid World, a comprehensive sim-to-real benchmark for whole-body…

---

### [Learning Natural Humanoid Locomotion across Morphologies: From Whole-Body Walking to Perceptive Stair Traversal](https://arxiv.org/abs/2612.11355v1)

- **arXiv**: `2612.11355v1`  |  **提交日期**: 2026-12-07
- **作者**: Duarte Santos, Rita Cunha, Pedro U. Lima

Natural humanoid locomotion requires more than stable velocity tracking: upper-body coordination, energetic efficiency and gait characteristics depend on the robot's morphology, while uneven terrain introduces additional constraints on foot placement. We investigate these aspects through a reinforcement learning framework centered on the Booster T1 manipulation variant, whose long, heavy arms differ substantially in proportion from those of humans. A whole-body policy deployed on the T1 reduces mean absolute mechanical power by 41.2% and torque-rate RMS by 29.5% relative to the official…

---

### [RoboDeliberator: Benchmarking Agentic Cognitive Capabilities in Interactive Embodied Tasks](https://arxiv.org/abs/2612.10561v1)

- **arXiv**: `2612.10561v1`  |  **提交日期**: 2026-12-07
- **作者**: Yuanshuai Li, Yuping Yan, Jiaqi Gu, Yujing Lou, Lubin Fan, Yaochu Jin

In embodied tasks, agents must link what they observe, what they remember, how they act, and when they verify. Yet overall task success alone cannot show whether a failure comes from basic interaction, one weak capability, or poor coordination across steps. We introduce RoboDeliberator, a benchmark of 240 interactive tasks for a humanoid robot in BEHAVIOR-based simulation that tests both individual capabilities and their coordination. It evaluates four agentic cognitive capabilities: active information acquisition, memory, physical reasoning, and verification and recovery. Its three-level…

---

### [What questions can your data answer? Evidence-Grounded Question-Answer Datasets from Process Records](https://arxiv.org/abs/2612.10029v1)

- **arXiv**: `2612.10029v1`  |  **提交日期**: 2026-12-06
- **作者**: Ashraf Abdul-Muumin, Himanshu Tripathi, Aniruddha Chattopadhyay, Md Erfan, Ahmed Ryan, Yuxin Zi et al.

Researchers evaluating temporal reasoning in language models build benchmarks from simulations, system logs, and reports - process records, yet often lack clarity on what insights can be derived from such data. Specifically, there is lack of clarity on the types of questions that the underlying records can verify or contain enough context to answer. We introduce TraceForge, a python library and web application for building and auditing verifiable question-answer sets anchored around events in process record data. TraceForge drafts a compact plan for reading a variety of data files.…

---

### [Physics-Aware Retargeting and Minute-Scale Motion Tracking on a Real Robot](https://arxiv.org/abs/2612.09601v1)

- **arXiv**: `2612.09601v1`  |  **提交日期**: 2026-12-06
- **作者**: Huy Quang Dao, Le Chuong Nguyen

We show that a whole-body motion tracking policy trained in 15 minutes on one GPU can run on a real humanoid robot when two things match the hardware: the reference motions and the training robot. The reference motions come from physics-aware retargeting performed on a model of the target robot, with its joint friction and self-collisions; the tracking policy is trained with InstantTrack, a minute-scale world-model trainer, on a training robot with the same physical effects and domain randomization. We verify the approach on a Unitree G1. Retargeting on the robot model removes nearly all…

---

### [PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations](https://arxiv.org/abs/2612.09076v1)

- **arXiv**: `2612.09076v1`  |  **提交日期**: 2026-12-05
- **作者**: Guowei Wang, Congjia Su, Ran Zhao, Zhen Zhao, Xu Hao, Zhengping Che et al.

Live working and switching operations in power distribution networks require precise manipulation and reliable execution under strict grid safety codes and procedural constraints. Existing Vision-Language-Action (VLA) models lack explicit modeling of arm-hand coordination and task progress in complex electrical maintenance scenarios. Moreover, conventional imitation learning underutilizes historical trajectories of varying quality, while high-voltage safety risks limit further policy improvement through online reinforcement learning (RL). To address these limitations, this work proposes…

---

### [PhysBridge: Learning Humanoid Skill Transitions to Target Motion States](https://arxiv.org/abs/2612.09024v1)

- **arXiv**: `2612.09024v1`  |  **提交日期**: 2026-12-05
- **作者**: Jeong tae Lee, Seokju Lee, Jeonghyeok Lim, Doo-Yeol Koh, Kyung-Soo Kim

To execute multiple skills seamlessly, humanoid robots must be able to enter the next skill not only at its initial frame but also at arbitrary phases, such as the flight phase of a jump. This requires a bridge, a transition motion connecting two skills. However, existing motion in-betweening methods generate kinematically plausible motions without considering whether the robot can actually execute them. We propose PhysBridge, which learns a bridge generator from simulated execution outcomes without inter-skill transition data. PhysBridge combines a flow-matching bridge generator with a…

---

### [Learning What Rewards Cannot Teach: A Ball-Conditioned Motion Prior for Humanoid Racket Sports](https://arxiv.org/abs/2612.08939v1)

- **arXiv**: `2612.08939v1`  |  **提交日期**: 2026-12-05
- **作者**: Kaiyan Zhang, Yumin Guo, Jinrui Han, Kai Han

Humanoid robots commonly learn motor skills from human motion data and adapt them to specific tasks through reinforcement learning (RL). In racket sports, robots must decide which stroke to use, when to swing, and where to position themselves based on the incoming ball. However, a motion prior that takes only the body state as input cannot use ball information to guide motion selection. Rewards for successful returns do not fully determine stroke execution, so a policy can succeed with a limited repertoire of motions that depart from human demonstrations. We therefore propose…

---

## 📅 2026-12-07

### [AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models](https://arxiv.org/abs/2612.07450v1)

- **arXiv**: `2612.07450v1`  |  **提交日期**: 2026-12-04
- **作者**: Shichao Fan, Kun Wu, Zhuo Zhou, Wenxi Huang, Ensong Liu, Xinhua Wang et al.

Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce performance. These results suggest that uniformly processing all sensory tokens may be suboptimal because their relevance to action generation varies across task stages. To address this issue, we propose \ourmethod…

---

### [AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction](https://arxiv.org/abs/2612.07435v1)

- **arXiv**: `2612.07435v1`  |  **提交日期**: 2026-12-04
- **作者**: Yufei Liu, Xieyuanli Chen, Zilong Zhang, Ang Li, Hainan Pan, Kaihong Huang et al.

Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse. The BFM exploits forward-backward representations and unsupervised reinforcement learning to embed body and object states in a shared latent space. Its policy follows reward, goal, and motion prompts using only proprioception and object…

---

### [Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety](https://arxiv.org/abs/2612.06981v1)

- **arXiv**: `2612.06981v1`  |  **提交日期**: 2026-12-04
- **作者**: Jonas Kiemel, Minoru Asada, Erhan Öztop, Tamim Asfour

Anticipating physical harm is crucial for humanoid robots acting in unstructured environments. We propose an approach that estimates pain and damage risks for robot collisions with open-set objects directly from scene images. Beyond the damage risk to the robot itself, we perform counterfactual perspective-taking relevant to robot empathy, estimating the pain risk for living beings involved in the collision and for a human hypothetically placed in the robot's situation. A Vision-Language Model (VLM) rates each risk on a scale from 0 to 10 and provides a concise keyword-based rationale. A…

---

### [CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation](https://arxiv.org/abs/2612.06923v1)

- **arXiv**: `2612.06923v1`  |  **提交日期**: 2026-12-04
- **作者**: Zhixing Zhang, Yinhuai Wang, Zixuan Zhuang, Yansong Zhang, Qihan Zhao, Jiayang He et al.

Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion commands that may respond slowly during dynamic interactions. To address these limitations, we present CURRY: a vision-Conditioned residUal leaRning fRamework for agile whole-bodY loco-manipulation. It preserves a stable proprioceptive base…

---

## 📅 2026-12-05

### [RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos](https://arxiv.org/abs/2612.06297v1)

- **arXiv**: `2612.06297v1`  |  **提交日期**: 2026-12-03
- **作者**: Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang, Claudia D'Arpino et al.

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination. We present RoboLINE,…

---

### [RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model](https://arxiv.org/abs/2612.06159v1)

- **arXiv**: `2612.06159v1`  |  **提交日期**: 2026-12-03
- **作者**: Chenhui Dong, Zhipeng Wang, Haozhe Xu, Wenhao Feng, Yifei Zhao, Yanmin Zhou et al.

Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control. RoboMo employs modality-specific representations to extract semantic information from text and hierarchical temporal features from music. These representations guide a latent-space conditional…

---

### [Autonomous Archery with a Humanoid Robot](https://arxiv.org/abs/2612.06032v1)

- **arXiv**: `2612.06032v1`  |  **提交日期**: 2026-12-03
- **作者**: Brooke Zita Vrbanic, MengCheng Lau

This paper presents the development and evaluation of an autonomous archery system for humanoid robots. The purpose of the project was to evaluate how effectively a humanoid robot can perform a precision sports task that requires coordinated biomechanics, reliable perception, and consistent autonomous decision-making. Archery was selected because it integrates key components of humanoid robotics, such as kinematics, balance, vision, and timing, within a single repeatable activity. The robot operated in ROS1 using Dynamixel actuators and a custom bow and arrow setup. A YOLOv9 vision system was…

---

### [Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors](https://arxiv.org/abs/2612.05666v1)

- **arXiv**: `2612.05666v1`  |  **提交日期**: 2026-12-03
- **作者**: Gangyang Li, Weitao Zhang, Hongwu Wang, Hongzhe Shi, Chenhao Yu, Zhongyuan Wang et al.

Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded tracking fidelity. We present Thor2, a force-aware whole-body control framework learned from synchronized motion-force demonstrations. Our portable acquisition system integrates VR motion capture with bimanual 3-axis force…

---

### [MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions](https://arxiv.org/abs/2612.05191v1)

- **arXiv**: `2612.05191v1`  |  **提交日期**: 2026-12-03
- **作者**: Yuwei Gui, Shuai Yuan, Siyuan Meng, Wenhao Cui, Ruibing Hou, Bingpeng Ma et al.

Recent advances in multimodal motion generation and whole-body control have enabled humanoid robots to perform expressive motions conditioned on text or music. However, generating an entire reference trajectory before execution delays motion onset and prevents the robot from responding to new commands mid-motion. Generating reference segments concurrently with tracking reduces startup latency, but each segment must arrive before the execution buffer runs out and continue smoothly from already committed frames. We present MotionRelay, an online framework that coordinates concurrent motion…

---

### [AEGIS: Almost Surely Safe Offline Reinforcement Learning](https://arxiv.org/abs/2612.04716v1)

- **arXiv**: `2612.04716v1`  |  **提交日期**: 2026-12-02
- **作者**: Junseo Lee, Hyeokjin Kwon, Songhwai Oh

Ensuring safety guarantees in offline reinforcement learning remains challenging, especially when safety constraints must hold almost surely. Moreover, as pre-specifying a single safety budget (constraint threshold) is often challenging, it is desirable to learn a foundation policy that can be deployed across a broad range of budgets. We introduce AEGIS (Almost-sure Epigraph-Guided Implicit Safety), a safe offline RL framework that can guide diffusion policy training via critics that account for almost-sure constraints across various feasible budgets. AEGIS characterizes the feasible set of…

---

## 📅 2026-12-04

### [SomaWAM: Learning How the Body Meets the World](https://arxiv.org/abs/2612.04358v1)

- **arXiv**: `2612.04358v1`  |  **提交日期**: 2026-12-02
- **作者**: Yinxi Wang, Yiming Zhang, Jiaming Liu, Hao Chen, Zeping Xi, Zean Xi et al.

Humanoid loco-manipulation requires understanding whole-body motion and physical interactions with the environment. Recent World Action Models (WAMs) have shown promise in this domain by jointly predicting future video and action, yet their egocentric representations only partially capture whole-body dynamics and leave body-environment relationships implicit. We introduce SomaWAM, a body-grounded WAM that extends joint video-action prediction with awareness of the robot's own actuation, enabling it to explicitly model its physical interactions with the environment to guide action generation.…

---

### [EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands](https://arxiv.org/abs/2612.03948v1)

- **arXiv**: `2612.03948v1`  |  **提交日期**: 2026-12-02
- **作者**: Zuxing Lu, Jinyi Sun, Han Zhou, Changyin Sun, Xingxing Zuo

Large-scale human motion datasets offer a scalable path toward general-purpose humanoid robots, but transferring human demonstrations to robot embodiments requires kinematic retargeting for locomotion, dexterous manipulation, and whole-body human-object interaction (HOI). Most existing methods address a single domain and face a trade-off between speed and physical fidelity: fast retargeters ignore contact and collision geometry, whereas contact-aware optimizers run at a few frames per second. We present Efficient and High-Fidelity Motion Retargeting (EMR), a unified kinematic retargeting…

---

### [What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid](https://arxiv.org/abs/2612.03747v1)

- **arXiv**: `2612.03747v1`  |  **提交日期**: 2026-12-02
- **作者**: Ariel Bowen Hu, Ishneet Sukhvinder Singh, Jasshan Kumeresh, Zhi Yoong Lim, Alejandro Elias Garcia, Jia Qi Yip et al.

Humanoid locomotion policies trained with reinforcement learning in simulation are increasingly deployed on real robots, supported by sim-to-real techniques such as domain randomization and actuator modeling. Most such deployments use commercial humanoids that ship with firmware and reference training code, so the interface and training choices that decide transfer are already made. On new humanoids, these choices must be made from scratch, yet how to make them is rarely documented. We address this on Asimov 1, an open-source humanoid for which we build the firmware and training pipeline…

---

### [State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots](https://arxiv.org/abs/2612.03166v1)

- **arXiv**: `2612.03166v1`  |  **提交日期**: 2026-12-02
- **作者**: Kenya Mori, Shoichi Matsuda, Taiki Ishigaki, Mehdi Benallegue, Marwan Hamze, Soh Yukizaki et al.

Linkage mechanisms are commonly incorporated into humanoid robots to improve their motion capabilities. Although these mechanisms contribute to reducing distal inertia, they also make torque transmission from the actuators to the joints state-dependent. These state-dependent variations may introduce discrepancies between simulation and hardware, but their influence has not been sufficiently investigated. In this study, we explicitly incorporate linkage mechanisms into the joint-level dynamics of a humanoid robot and investigate how they induce state-dependent variations in quantities such as…

---

### [BOLT: Behavior Mode Learning Without Retraining Controllers for Heterogeneous Robots in Highly Unstructured Environments](https://arxiv.org/abs/2612.03153v1)

- **arXiv**: `2612.03153v1`  |  **提交日期**: 2026-12-02
- **作者**: Vignesh Rajagopal, Rohan Chandra

A typical approach to robot locomotion in highly unstructured environments is to retrain (or finetune) them for every scenario. Retraining, however, is not always possible or even successful. This is because even though retraining manages to bridge the sim2real gap which helps address robustness and perception-related issues, it does not enable a robot to execute entire behavior modes that it did not see during retraining. For example, a walking humanoid robot would only be retrained across a vast distribution of the walking policy it would not be retrained on crouching, crawling, and…

---

### [Safety-Conditioned Motion Tracking for Humanoid Robots](https://arxiv.org/abs/2612.03087v1)

- **arXiv**: `2612.03087v1`  |  **提交日期**: 2026-12-02
- **作者**: Daniel Morton, Marco Pavone, Carmelo Sferrazza, Koushil Sreenath

Reinforcement learning has recently enabled humanoid robots to track agile reference motions, but blindly tracking these motions (with no knowledge of the external environment) can quickly lead to damage or injury to the robot, its surroundings, and any people in close proximity. Purely model-based safety layers provide an initial approach to addressing these problems, but these typically require strong assumptions about the dynamics model and contacts to work reliably. To reduce assumptions and address this gap in humanoid safety, we present a procedure for training whole-body tracking…

---

### [SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain](https://arxiv.org/abs/2612.03074v1)

- **arXiv**: `2612.03074v1`  |  **提交日期**: 2026-12-02
- **作者**: Aneesh Chavan, Claudia Castagna, Rohan Chandra

We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through test-time training via Real2Sim2Real environment generation. This paradigm is relatively unexplored for photorealistic RGB-based test-time training of RL locomotion policies. Most state-of-the-art Real2Sim2Real frameworks for humanoid locomotion are either limited to depth and proprioception or do not use RGB information to its full potential. In this…

---

### [Persistent Belief Filtering for Proprioceptive Humanoid Locomotion over Structured Terrain](https://arxiv.org/abs/2612.02168v2)

- **arXiv**: `2612.02168v2`  |  **提交日期**: 2026-12-01
- **作者**: Seokju Lee, Jeonghyeok Lim, Jeongtae Lee, Byungwook Lee, Dongil Park, Kyung-Soo Kim

This letter proposes Persistent Belief Filtering (PBF) for humanoid locomotion over structured terrains, such as regular staircases and continuous slopes, without relying on exteroceptive sensors. Existing proprioceptive locomotion methods leverage observation histories to infer terrain information but do not explicitly maintain spatially aligned terrain estimates across successive robot motions. Inspired by how humans infer terrain structure through repeated physical interactions when walking without visual feedback, PBF estimates current terrain information from a short proprioceptive…

---

### [Perceptive whole-body loco-manipulation in the wild](https://arxiv.org/abs/2612.00607v2)

- **arXiv**: `2612.00607v2`  |  **提交日期**: 2026-12-01
- **作者**: Aravind Elanjimattathil Vijayan, Emilio Palma, Andrei Cramariuc, Christian Gehring, Marco Hutter

Legged manipulators have the promise to excel in unstructured environments, yet existing systems remain confined to flat ground, stationary tasks, or suffer from low precision. We present a perceptive whole-body policy that unifies the capabilities of the best existing rough-terrain locomotion policies with precise task-space end-effector twist tracking. Precision is achieved through a combination of the following techniques: expressing manipulation references in a terrain-adaptive control frame, training with constant-twist trajectories via screw linear interpolation, and compensating for…

---

## 📅 2026-12-02

### [RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions](https://arxiv.org/abs/2612.02450v1)

- **arXiv**: `2612.02450v1`  |  **提交日期**: 2026-12-01
- **作者**: Maksat Kengeskanov, Nina Konovalova, Ramazan Fazylov, Fabio Pizzati, Ivan Laptev

Animation of human characters and control of humanoid robots both require generative models of interaction. Generated interactions should adhere to input instructions, scene context, social norms and physical plausibility. While recent work has made great progress in human motion generation, generation of interactions remains agnostic to scene context and person-specific instructions. To address this problem, we introduce RoCoCo, a model that jointly generates video and 3D motion for two interacting humans from an image and a caption. Individual prompts specify which human performs each…

---

### [Persistent Belief Filtering for Proprioceptive Humanoid Locomotion over Structured Terrain](https://arxiv.org/abs/2612.02168v1)

- **arXiv**: `2612.02168v1`  |  **提交日期**: 2026-12-01
- **作者**: Lee Seokju, Lim Jeonghyeok, Lee Jeongtae, Lee Byungwook, Park Dongil, Kim Kyung-Soo

This letter proposes Persistent Belief Filtering (PBF) for humanoid locomotion over structured terrains, such as regular staircases and continuous slopes, without relying on exteroceptive sensors. Existing proprioceptive locomotion methods leverage observation histories to infer terrain information but do not explicitly maintain spatially aligned terrain estimates across successive robot motions. Inspired by how humans infer terrain structure through repeated physical interactions when walking without visual feedback, PBF estimates current terrain information from a short proprioceptive…

---

### [Artificial Personality for robots and agents: Behaviora](https://arxiv.org/abs/2612.01743v1)

- **arXiv**: `2612.01743v1`  |  **提交日期**: 2026-12-01
- **作者**: Gote Nyman

Humanoid robots and agents have distinct characteristics that show in their behaviors. As they enter our workplaces, homes, and everyday environments, understanding and managing their personalities and behavioral styles becomes important. Implementing personality in artificial systems requires a systematic framework that connects such psychological characteristics with observable behavior. Here, we demonstrate Behaviora, an architecture for implementing artificial personality based on established psychological theories or other specifications of behavioral style. A central principle is that…

---

### [PoolBot: A Humanoid Robot for Playing Complete Racks of Pool](https://arxiv.org/abs/2612.01696v1)

- **arXiv**: `2612.01696v1`  |  **提交日期**: 2026-12-01
- **作者**: Haotian Meng, Ting Huang, Mingju Gao, Hao Tang

Humanoid robots have made rapid progress in locomotion and whole-body control, but still struggle with tasks that combine moving around a scene with precise tool use. Pool is one such task: a small error in the cue ball's launch direction makes the object ball miss the pocket, and before each shot the robot must walk to a spot from which it can strike without the cue touching the table or other balls. To address these challenges, we present PoolBot, a hierarchical framework that integrates an execution-aware shot planner with reinforcement learning (RL) policies for walking and striking. The…

---

### [SOLE Searching: Simulated Foot Drops for Perceptive Humanoid Locomotion](https://arxiv.org/abs/2612.01397v1)

- **arXiv**: `2612.01397v1`  |  **提交日期**: 2026-12-01
- **作者**: Shivam Sood, Viswesh Nagaswamy Rajesh, Somnath Sendhil Kumar, Sangkyung Kwak, Jeric Lew, Srujan Deolasee et al.

What should a legged robot's perception tell its policy about the terrain ahead? Most methods provide only geometric observations, leaving the policy to implicitly discover which footholds offer reliable support. We show that simulation can predict which footholds will hold before a policy is trained. We present SOLE, where we drop the robot's foot and ankle across simulated terrain under random loads and pushes, and estimate, for every part of a terrain, the probability that the foot holds there, the foothold affordance. We use these labels to supervise a small recurrent encoder that…

---

### [Perceptive whole-body loco-manipulation in the wild](https://arxiv.org/abs/2612.00607v1)

- **arXiv**: `2612.00607v1`  |  **提交日期**: 2026-12-01
- **作者**: Aravind Elanjimattathil Vijayan, Emilio Palma, Andrei Cramariuc, Christian Gehring, Marco Hutter

Legged manipulators have the promise to excel in unstructured environments, yet existing systems remain confined to flat ground, stationary tasks, or suffer from low precision. We present a perceptive whole-body policy that unifies the capabilities of the best existing rough-terrain locomotion policies with precise task-space end-effector twist tracking. Precision is achieved through a combination of the following techniques: expressing manipulation references in a terrain-adaptive control frame, training with constant-twist trajectories via screw linear interpolation, and compensating for…

---

### [Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot](https://arxiv.org/abs/2612.00551v1)

- **arXiv**: `2612.00551v1`  |  **提交日期**: 2026-11-30
- **作者**: Saeed Ghorbani

Text-to-motion generators are judged by kinematic metrics such as foot skating, ground penetration and floating, and their output now drives humanoid robots. We test whether these metrics predict which generated motions a simulated Unitree G1 can execute. We send 7,920 motions from four generators through one retargeting pipeline to two independently trained tracking controllers, which agree on most verdicts (Cohen's kappa 0.82 overall, 0.62 to 0.78 within bands of flight length). Under these controllers and their height-based rule, execution depends mostly on how intense a motion is, above…

---

### [iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation](https://arxiv.org/abs/2612.00389v1)

- **arXiv**: `2612.00389v1`  |  **提交日期**: 2026-11-30
- **作者**: Miguel Rojas, Mauricio Araya

The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and motor control. We present iCub-LeRobot, an open-source framework designed to advance cognitive developmental robotics by bridging the iCub humanoid with the modern LeRobot ecosystem. While the architecture is designed to support MuJoCo, Gazebo, and real-world environments, we validate our pipeline through a single-arm proof-of-concept in MuJoCo. By providing a low-cost VR teleoperation interface, our system enables the generation of contact-rich, action-contingent datasets. The…

---

## 📅 2026-12-01

### [Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors](https://arxiv.org/abs/2611.41803v1)

- **arXiv**: `2611.41803v1`  |  **提交日期**: 2026-11-30
- **作者**: Hang Ye, Yuan Xu, Baiting Zhan, Jinlu Zhang, Tianshu Wu, Qin Xu et al.

Videos offer a scalable source of whole-body human-object interactions, yet visually coherent trajectories recovered from them do not guarantee successful physical execution. This gap is especially acute for articulated objects, where a humanoid must sustain contact with the correct moving link and coordinate its whole body to drive the passive joint. We present Art2Sim, a complete video-to-physics pipeline that turns monocular interaction videos paired with articulated assets into physically executable humanoid skills. Contact-Aware Articulated Reconstruction tracks the articulation at the…

---

### [Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model](https://arxiv.org/abs/2611.41771v1)

- **arXiv**: `2611.41771v1`  |  **提交日期**: 2026-11-30
- **作者**: Matthias Heyrman, Marco Hutter

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. However, the terrain is generated before training and is therefore already known in simulation. We present…

---

### [WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697v1)

- **arXiv**: `2611.41697v1`  |  **提交日期**: 2026-11-30
- **作者**: Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao, Boshi Zhang et al.

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-manipulation built around an evolving agentic harness that unifies experience memory, reusable…

---

### [RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation](https://arxiv.org/abs/2611.41658v1)

- **arXiv**: `2611.41658v1`  |  **提交日期**: 2026-11-30
- **作者**: Kun Song, Luyao Zhang, Wenqi Ge, Yin Zhang, Zejia Liu, Tengye Xu et al.

Humanoid robots promise versatile deployment across domestic and industrial settings by unifying legged mobility with bimanual dexterity. While pretrained vision-language-action (VLA) models, world action models (WAMs), and agentic policies provide broad visuomotor priors, their performance degrades sharply under real-world distribution shifts. Yet adapting foundation policies on physical hardware remains bottlenecked by prohibitive fine-tuning compute, inaccessible weights in proprietary models, and non-differentiable hybrid architectures. We present RAPID, an architecture-agnostic…

---

### [FlowStride: Few-Step Flow Matching Policies for Distilling Multi-Gait Humanoid Locomotion](https://arxiv.org/abs/2611.41600v1)

- **arXiv**: `2611.41600v1`  |  **提交日期**: 2026-11-30
- **作者**: Savio Williams, Siddhanth Ramesh, Daan Visser

Humanoid robots often come with several locomotion controllers, and distilling them offline into a single policy is attractive. The pooled data are multimodal, however, because different experts respond to the same observation with different gaits. Diffusion policies can represent this multimodality, but they need tens of sequential network evaluations per control step, and their stochastic sampling can switch gaits from one step to the next. We present FlowStride, a conditional flow-matching policy for bipedal locomotion that maps a proprioceptive history to short chunks of joint-position…

---

### [HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.41337v1)

- **arXiv**: `2611.41337v1`  |  **提交日期**: 2026-11-30
- **作者**: Jiajun Fu, Shuanghao Bai, Youyi Kou, Changjing He, Baohua Yin, Hengtao Li et al.

Recent advances in vision-language-action models and whole-body control have rapidly expanded the capabilities of humanoid loco-manipulation, enabling generalist policies to perform increasingly diverse tasks with a single model. However, existing benchmarks often focus on individual tasks or small task suites, making it difficult to systematically evaluate multi-task capabilities and generalization. To fill this gap, we present HUMANO, a large-scale benchmark for generalist humanoid loco-manipulation. HUMANO contains 100 tasks organized into eight complementary suites, spanning 90…

---

### [Toward Robust, Contact-aware, and Autonomous Humanoid Loco-manipulation](https://arxiv.org/abs/2611.40646v1)

- **arXiv**: `2611.40646v1`  |  **提交日期**: 2026-11-30
- **作者**: Zhaoyuan Gu

Humanoid robotics is advancing at an unprecedented pace, raising public expectations that robots may soon operate in human-centered environments and relieve people from dull, dirty, and dangerous tasks. Yet this promise remains limited by a persistent gap between the laboratory demonstrations and the reliability required for real-world deployment. To operate beyond controlled settings, humanoid robots must withstand unexpected disturbances and reason through uncertain contact. These challenges also reveal a central opportunity: robustness to disturbances provides the foundation for deploying…

---

### [X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots](https://arxiv.org/abs/2611.40488v1)

- **arXiv**: `2611.40488v1`  |  **提交日期**: 2026-11-30
- **作者**: Kaige Liu, Wentao Dong, Kangning Yin, Yiming Sun, Yang Tang, Yang Li et al.

High-dynamic robot-to-robot interaction, exemplified by boxing, remains a major challenge for fully autonomous humanoid operation. Existing adversarial policies are typically learned via self-play on a single humanoid embodiment. Although this paradigm has made significant progress, extending such capabilities to cross-embodiment scenarios remains an open challenge due to the diverse morphologies and dynamic constraints of different humanoid embodiments. To bridge this gap, we present X-Box, a hierarchical framework that decouples cross-embodiment motion tracking from adversarial strategy…

---

### [Myodyssey: A Muscle-Driven Motion Generalist Trained through a Differentiable Musculoskeletal World Model](https://arxiv.org/abs/2611.40448v1)

- **arXiv**: `2611.40448v1`  |  **提交日期**: 2026-11-30
- **作者**: Yifei Yuan, Xianlian Zhou

Generalist motion-tracking policies trained on hundreds of hours of motion capture reproduce diverse human movements with humanoid robots and torque-driven characters. However, extending this capability to musculoskeletal models remains costly because of their more complex joint structures and muscle geometry, together with the need to control hundreds of redundant muscles. We present Myodyssey, a muscle-driven motion generalist for a 354-muscle full-body model, trained through a differentiable musculoskeletal world model. The world model computes muscle forces and joint torques analytically…

---

### [TRAIL: Expert-Aligned and Terrain-Robust Imitation Learning for Humanoid Robots](https://arxiv.org/abs/2611.40277v1)

- **arXiv**: `2611.40277v1`  |  **提交日期**: 2026-11-30
- **作者**: Lurui Wang, Yilin Chen, Pengjie Xu, Zhaojun Deng

Imitation learning efficiently reproduces expert behavior. However, embodiment-mismatched demonstrations create a gap between human data and a half-body robot. Human full-body trajectories do not transfer to the robot directly. Many recent methods hard-learn from such mismatched data. They force-fit policies and accept brittle performance. This work takes a different route. This paper proposes an end-to-end framework that bridges embodiment mismatch in imitation learning. The projection stage aligns cross-embodiment kinematics and structure and generates pseudo-expert trajectories. The…

---

### [Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking](https://arxiv.org/abs/2611.40248v1)

- **arXiv**: `2611.40248v1`  |  **提交日期**: 2026-11-30
- **作者**: Jinkun Cao, Shibo Zhao, Adam Setapen, Guanya Shi, Karen Liu, Pieter Abbeel et al.

Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection. In this work, we present Holosoma-Tracker, an open, reproducible, and deployable whole-body tracker for the Unitree G1. Holosoma-Tracker is open, as it is trained exclusively on public motion data, about 850 hours from five datasets, and the tracker is released with its code, checkpoints, and evaluation protocol. It is reproducible, as a single fixed protocol evaluates our trackers and nine released baselines under the same conditions. It is…

---

### [Language-Guided Hierarchical Locomotion for Small-Scale Bipedal Robots: From Reinforcement Learning to Voice-Controlled Maze Navigation](https://arxiv.org/abs/2611.39991v1)

- **arXiv**: `2611.39991v1`  |  **提交日期**: 2026-11-29
- **作者**: Rajmeet Singh, Bater Makhabel

This paper presents a hierarchical control framework for language-guided locomotion of a small-scale bipedal robot. We address three interrelated challenges on the MicroDuck platform, a 25 cm, 800 g, 14-DOF biped actuated by Dynamixel XL330 servos with 0.60 Nm stall torque: (1) training stable walking policies under severe torque constraints using Proximal Policy Optimization (PPO) with terrain curriculum and domain randomization in MuJoCo Warp, (2) autonomous maze navigation through a decoupled two-layer architecture combining an RL-trained navigator with the walking policy, and (3) natural…

---

### [A Multi-Level Multimodal Dialogue System for Humanoid Robots](https://arxiv.org/abs/2611.39407v1)

- **arXiv**: `2611.39407v1`  |  **提交日期**: 2026-11-29
- **作者**: Yifan Shen, Xiaoyu Mo, Peifeng Wu, Bertram E. Shi

Humanoid robots are promising embodiments for social tasks, such as informational support. Their human-like appearance enables them to use a variety of cues other than speech, such as gaze, gesture and expression to communicate. Properly coordinating these behaviors is important in ensuring effectiveness and avoiding the uncanny valley. Human behaviors in dialogue interactions can be explained by multi-level states driving behavior updates on different timescales. Coordination across behavior modalities and top-down modulation across levels lead to rich behavior patterns. Most dialogue…

---

### [InterMo: Streaming Interactive Co-Speech Motion Generation via Speech-Motion Interleaving](https://arxiv.org/abs/2611.38824v1)

- **arXiv**: `2611.38824v1`  |  **提交日期**: 2026-11-28
- **作者**: Jack Yu, Jiangtao Hu,  Jamie, Leo Fung, Zhao Wang

Interactive co-speech motion generation requires responding to both participants' speech and the preceding exchange while maintaining coherent motion as speech arrives. However, conditioning on separately encoded speech limits joint speech-motion context modeling, while training only on reference motion histories leaves generators unprepared for their own prediction errors. We present InterMo, a streaming framework that generates a target participant's upper-body motion from both participants' speech, supporting monologues and conversations. Speech-motion interleaving places both speech…

---

### [ExecHMR: Transition-Aware Recovery of Robot-Executable Human Motion with Bidirectional Alignment](https://arxiv.org/abs/2611.38651v1)

- **arXiv**: `2611.38651v1`  |  **提交日期**: 2026-11-28
- **作者**:  Jamie, Leo Fung, Jack Yu, Zhao Wang

Human motion recovery (HMR) from monocular video enables humanoid robot imitation, yet existing methods prioritize pose accuracy without explicitly modeling the transition dynamics required for reliable robot execution. Recent post-hoc fine-tuning with simulation-based tracking feedback treats recovery fidelity and executability as separate objectives, although human motion and robot action describe the same underlying aligned movement. We introduce ExecHMR, which jointly models human motion recovery and robot action prediction in a single training stage through inter-frame transition…

---

### [GC-Motion: Streaming Text-to-Motion with Granularity-Aware Conditioning and Contact-Guided Decoding](https://arxiv.org/abs/2611.38624v1)

- **arXiv**: `2611.38624v1`  |  **提交日期**: 2026-11-28
- **作者**: Leo Fung,  Jamie, Jack Yu, Zhao Wang

Streaming text-to-motion generates continuous motion from instructions that arrive one at a time, without access to future prompts. Training such a model should assign each piece of text to the motion it describes, yet many motion datasets caption entire clips without marking where each action begins and ends. We present GC-Motion, a streaming text-to-motion framework that learns from annotations of different temporal granularity. Its granularity-aware conditioning uses temporally aligned descriptions to supervise token-level diffusion forcing, while clip- and class-level captions train the…

---

## 📅 2026-11-30

### [Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots](https://arxiv.org/abs/2611.37799v1)

- **arXiv**: `2611.37799v1`  |  **提交日期**: 2026-11-27
- **作者**: Haihong Hao, Hui Zhu, Tingda Zhuang, Wenwen Luo, Chen Liang, Lei Chen et al.

Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body humanoid navigation and present HumiAct, a unified framework that couples a high-level reasoning…

---

### [Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental Validation](https://arxiv.org/abs/2611.37099v1)

- **arXiv**: `2611.37099v1`  |  **提交日期**: 2026-11-27
- **作者**: Mahdi Nozari, Aghil Yousefi-Koma, Alireza Naeini

The advancement of smart materials has contributed to their expanded role in robotics, despite their typically low operational frequency. Examples of these materials include SMA wires and TCPs, which are activated by heat and require cooling to return to their original state without external forces. This study introduces a new mechanism for the Surena-V humanoid robot's finger, inspired by the function of the human hand. The design incorporates two TCP actuators and tendons to control the flexion and extension motion of the finger joint in contrast to studies where a spring returned mechanism…

---

### [PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces](https://arxiv.org/abs/2611.36906v1)

- **arXiv**: `2611.36906v1`  |  **提交日期**: 2026-11-27
- **作者**: Amir Hossain Raj, Dibyendu Das, Harsh Rangwala, Xuesu Xiao

While humanoid robots can walk, carry, and manipulate on their own, many everyday objects, from ladders to dining tables, can be too large for one robot to transport alone and require two to work as a team. In this paper, we develop a learning framework for vision-based cooperative transport, allowing two humanoid robots to carry long and large objects through confined passages. Our approach treats the two robots as a single system built around the load they share: their views are fused in a frame attached to the load, and one policy plans its motion together with both carriers. A unified…

---

### [InterRole: Late-Binding Interaction Evidence for Participant-Grounded Two-Person Motion Understanding](https://arxiv.org/abs/2611.36812v1)

- **arXiv**: `2611.36812v1`  |  **提交日期**: 2026-11-27
- **作者**: Lin Wu, Bowen Dang, Jinxian Zhou, Xiangyu Huang, Hengjin Zhu, Jianglin Lan

Describing a two-person interaction requires knowing not only what happens but who does what to whom. We find that current motion-language models largely lack this ability: a strong two-person baseline gives both people the same description in 67.8% of interactions, and when the two motion streams are exchanged, its participant and relation descriptions stay attached to the input slots instead of following the people. We formalize participant grounding as a swap-consistency law over four semantic views, introduce reference-free counterfactual and probing diagnostics, and attribute the failure…

---

## 📅 2026-11-26

### [FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous Humanoid Manipulation](https://arxiv.org/abs/2611.34884v1)

- **arXiv**: `2611.34884v1`  |  **提交日期**: 2026-11-25
- **作者**: Yujia Zeng, Yuxin Chen, Yuzhen Song, Runhan Huang, Chensheng Peng, Yiyang Shao et al.

Dexterity is, at its core, finger-level control, yet existing dexterous manipulation and human-object interaction (HOI) generation methods rarely let one specify how an interaction is performed: five-fingered hands are often reduced to grippers, or finger usage is copied from individual human demonstrations. We present FineDex, a framework that makes finger-level intent both expressible and executable. FineDex learns coordinated human body, hand, and object motions that follow fine-grained instructions on hand selection, individual fingers, and contacts with articulated objects. To bridge…

---

### [Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain](https://arxiv.org/abs/2611.34569v1)

- **arXiv**: `2611.34569v1`  |  **提交日期**: 2026-11-25
- **作者**: Yinglei Zhu, Qin Li, Honghao Pan, Bozhao Wang, Binghui Xu, Jie Lu et al.

Humanoid robots on deformable elastic terrains face a surface whose position and motion are coupled in space and time: deflection and rebound persist between contacts, and load at one foothold alters the support at others, so training must capture how each contact changes the support that follows. We present RIPPLE (Robust Interaction via Proprioceptive Policies on Large-deformation Elastic terrain), a simulation-to-real learning framework for humanoid control on such terrains. RIPPLE integrates ElasticMembrane, a pretensioned mass-spring mesh that models spatially coupled deflection, energy…

---

### [Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid](https://arxiv.org/abs/2611.33828v1)

- **arXiv**: `2611.33828v1`  |  **提交日期**: 2026-11-25
- **作者**: Rikuto Hidaka, Tsung-Yuan Chen, Kento Kawaharazuka

Through pivot walking, humans can transport objects that are too heavy to lift. Previous humanoid studies have relied on planned sequences in which object manipulation and stepping are executed separately and the object is brought to rest between successive rotations. However, few studies have developed a single learned controller for humanoid pivot walking. In this paper, we propose a single reinforcement-learning policy that jointly coordinates stepping, balance control, and object manipulation. The policy is trained using rewards that promote alternating pivot motions and a phase reference…

---

### [An Adversarial Multi-Agent Pursuit Game for Locomotor Agility Pretraining](https://arxiv.org/abs/2611.33407v1)

- **arXiv**: `2611.33407v1`  |  **提交日期**: 2026-11-24
- **作者**: Nathan A. C. Hogg, Matt Hyatt, Neil Klingensmith, George K. Thiruvathukal

Agile humanoid locomotion requires controllers that can adapt to rapidly changing motion demands while remaining stable and robust. Recent locomotion controllers are typically designed with either a dense reward that is carefully shaped to encourage steps and penalize falling, or by using a reference tracking reward which teaches the controller to follow predetermined motions. Once a behavior that maximizes the reward is discovered, the controller ceases to learn. While generally stable, reference tracking methods focus on motor control separately from motion generation. Self-play has been…

---

## 📅 2026-11-25

### [DynaMimic: A Physics-Informed World Model for Humanoid Motion Tracking](https://arxiv.org/abs/2611.32944v1)

- **arXiv**: `2611.32944v1`  |  **提交日期**: 2026-11-24
- **作者**: Chaoyue Xing, Linyi Huang, Yiting He, Yixuan Yin, Siqi Hou, Yi Zhang et al.

Whole-body motion tracking enables humanoid robots to reproduce diverse skills from human demonstrations. Existing model-free reinforcement learning methods either distill motion specialists into a single policy at the cost of performance or train a generalist policy directly using cluster-scale computation. SuperMimic reduces this computational cost through a differentiable world model that implicitly learns the physics shared across motions by predicting the next state from the current state and action. However, this implicit formulation may not fully capture the underlying physical…

---

### [BARE: Body-Aware Reflexive Evasion for Humanoid Robots](https://arxiv.org/abs/2611.32642v1)

- **arXiv**: `2611.32642v1`  |  **提交日期**: 2026-11-24
- **作者**: Zihao Li, Tong Chen, Hua Song, Zitong Ding, Zihao Xu, Ce Hao et al.

Dynamic obstacle avoidance is essential for safely deploying humanoid robots in real-world environments, where rapidly approaching objects require immediate evasive responses. Recent advances in reflexive evasion have focused primarily on quadrupeds, which typically rely on large-scale whole-body maneuvers. In contrast, humanoids can exploit their rich body articulation to evade through small, localized body adjustments. By moving threatened body regions without repositioning the entire body, these responses may require less execution time and less surrounding free space. However, local…

---

## 📅 2026-11-24

### [Beyond Domain Randomization: Real-World Policy Adaptation in Learned Dynamics for Legged Robots](https://arxiv.org/abs/2611.30784v1)

- **arXiv**: `2611.30784v1`  |  **提交日期**: 2026-11-23
- **作者**: Rui Dai, Shunpeng Yang, Zhen Fu, Maolin Lei, Jiaqi Song, Hua Chen et al.

Reinforcement learning policies are often trained with static domain randomization for real-world deployment. However, real-world environments often exhibit unmodeled dynamic variations, such as payload changes or friction shifts, that lie outside the randomization distribution, leading to performance degradation upon deployment. We propose a framework that moves beyond static domain randomization by adapting a learned dynamics model to the deployed target conditions, with a concurrent teacher-student paradigm applied to both the policy and dynamics model. This framework integrates the…

---

### [CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors](https://arxiv.org/abs/2611.30449v1)

- **arXiv**: `2611.30449v1`  |  **提交日期**: 2026-11-23
- **作者**: Lijun Han, Muyuan Ma, Zichen Wang, Siyuan Liu, Yuxi Liu, Yutong Wang et al.

Coordinating locomotion and dexterous manipulation is fundamental to humanoid robots operating in human environments. A key challenge is learning motion priors from diverse data and using them effectively for coordinated robot control. We present CHAMP, a unified framework for humanoid loco-manipulation that combines whole-body motion pretraining with adaptive feature extraction. CHAMP pretrains a vision-language model to predict future body and hand motion from approximately 2,298 hours of heterogeneous human and robot data. A shared motion representation enables unified whole-body motion…

---

### [Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control](https://arxiv.org/abs/2611.29897v1)

- **arXiv**: `2611.29897v1`  |  **提交日期**: 2026-11-23
- **作者**: Yue Huang, Tianshan Zhang, Zeyu Zhang, Jayeon Kang, Akide Liu, Sungjoon Choi et al.

Long-horizon, real-time controllable motion generation is essential for interactive animation and humanoid robotics, where an agent must respond to changing instructions and spatial goals while moving. Existing autoregressive diffusion methods generate motion incrementally, but bounded attention caches limit access to distant history, while repeated denoising introduces substantial inference overhead. We present Motion Mamba 2.0, a Mamba-based root-body diffusion architecture that integrates local attention, resumable recurrent states, and persistent content memory (PCM) for long-horizon…

---

### [Into My Arms: Structured reinforcement learning for autonomous transport of objects and humans](https://arxiv.org/abs/2611.29771v1)

- **arXiv**: `2611.29771v1`  |  **提交日期**: 2026-11-22
- **作者**: Elle Miller, Reem Almheiri, Takuma Tsukakoshi, Ben Sanati, Tamon Miyake, Yushi Wang et al.

Whole-body humanoid manipulation remains bottlenecked by high-dimensional state-action spaces, contact-rich environments, and long task horizons. This trilemma is a challenge that state-of-the-art reinforcement learning (RL) methods are yet to resolve reliably. We address it with three contributions that add just enough structure to guide exploration: Sparse Interaction Edges (SIE) for whole-body manipulation, Interaction Gated Transport (IGT) for sustained transport over long horizons, and a Hinted Object Path (HOP) that resolves collision and search complexity bottlenecks. Across all three,…

---

## 📅 2026-11-23

### [Humanoid robots for safety-critical electrical switching: A perception-informed runtime constraint filter](https://arxiv.org/abs/2611.27845v1)

- **arXiv**: `2611.27845v1`  |  **提交日期**: 2026-11-20
- **作者**: Songyang Liu, Yu Hou, Yuqing Hu, Shuai Li

Humanoid robots can reduce personnel exposure in electrical switching, but safe control is challenging because the tool must reach a target switch next to similar devices, where an imprecise operator command can contact a non-target switch. This study proposes a runtime safety filter that checks each operator command during virtual-reality teleoperation of a humanoid robot. The filter integrates a scene model estimated from the robot head camera and a target-conditioned control barrier function quadratic program that keeps the tool away from the non-target switch while passing safe commands…

---

### [NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation](https://arxiv.org/abs/2611.27499v1)

- **arXiv**: `2611.27499v1`  |  **提交日期**: 2026-11-20
- **作者**: Guangzhao Dai, Guoxin Lian, Shuo Wang, Shengbin Yue, Qianru Sun, Xiangbo Shu et al.

Frontier large language models (LLMs) have enabled vision-and-language navigation (VLN) through direct closed-loop perception and action. However, navigation performance depends strongly on the harness governing LLM-environment interactions, while existing harnesses largely rely on manually designed navigation tools, memory, and agent roles. We introduce NavRSI, a harness-centric recursive self-improvement framework that optimizes the navigation behavior of frozen LLMs through closed-loop experience. In each round, NavRSI iteratively collects navigation trajectories and failure diagnostics,…

---

### [HumanoidPose: Monocular 3D Pose Estimation for Humanoid Robots](https://arxiv.org/abs/2611.27181v1)

- **arXiv**: `2611.27181v1`  |  **提交日期**: 2026-11-20
- **作者**: Jinlin Gan, Mingzhe Li, Junsheng Zhang, Zhibo Zhou, Jiahan Geng, Yuhua Luo et al.

As humanoid robots increasingly enter real-world environments, recovering their 3D whole-body pose from monocular imagery is becoming increasingly important for external state perception, motion analysis, and robot learning. However, Humanoid Robot Pose Estimation (HRPE) lies at the intersection of conventional Robot Pose Estimation (RPE) and Human Pose Estimation (HPE), while not being fully addressed by either paradigm: RPE primarily focuses on non-humanoid robots, particularly fixed-base manipulators, whereas HPE is built upon human-specific skeletal topologies, body models, and motion…

---

## 📅 2026-11-20

### [PGX: Physically Grounded Execution for Long-Horizon Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.26596v1)

- **arXiv**: `2611.26596v1`  |  **提交日期**: 2026-11-19
- **作者**: Kai Lu, Chenyang Ma, Ioannis Havoutis

Robotic vision-language-action (VLA) models can execute diverse individual manipulation skills, yet they still struggle with long-horizon loco-manipulation tasks, where temporal structure, skills, and precision are tightly coupled within a monolithic model. We propose Physically Grounded Execution (PGX), a framework that offloads temporal and precision control to two classical training-free components, allowing the VLA to focus on stage-specific skill dynamics. PGX decomposes long-horizon loco-manipulation into three layers: (i) a predicate-based state machine governs task progression, using…

---

### [PhyDEX: A Benchmark for Physical Reasoning in Vision-Language-Action Models via Dynamic Extrinsic Dexterity](https://arxiv.org/abs/2611.26565v1)

- **arXiv**: `2611.26565v1`  |  **提交日期**: 2026-11-19
- **作者**: Hao Vo, Taisei Hanyu, Yuki Ikebe, Pham Tri Quang, Sreevenkata Anjani Tishita Godavarthi, Nghi D. Q. Bui et al.

Vision-Language-Action (VLA) models have advanced rapidly in language-conditioned robotic manipulation, yet existing benchmarks mainly evaluate gripper--object contact and largely ignore how objects interact with the environment through gravity, friction, inertia, and mass distribution. As a result, it remains unclear whether current policies truly understand physics or merely interpolate from their training data. We address this gap through the lens of dynamic extrinsic dexterity and introduce PhyDEX, a throwing benchmark in which a robot must infer an object's mass, center of mass, and…

---

### [Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience](https://arxiv.org/abs/2611.26420v1)

- **arXiv**: `2611.26420v1`  |  **提交日期**: 2026-11-19
- **作者**:  EngineAI

A central goal of humanoid robotics is for robots to perform the everyday work people do in homes and workplaces. Existing egocentric video datasets cover many of these activities but provide little synchronized whole-body motion data for learning loco-manipulation at scale. We build Awaken-Human, which pairs approximately 50,000 hours of egocentric stereo video with synchronized whole-body human motion and covers more than 100 skills. Building on this, we also introduce Awaken-HI (Humanoid Intelligence), a vision-language-action model for humanoid loco-manipulation that jointly predicts…

---

### [Controlling the Humanoid Robot H1-2 With a Simulated Biologically Plausible Network](https://arxiv.org/abs/2611.26074v1)

- **arXiv**: `2611.26074v1`  |  **提交日期**: 2026-11-19
- **作者**: Fatima Atwi, Constant Roux, Christian Bergaud, Olivier Stasse

Artificial Spiking Neural Networks have gained remarkable attention in the last few years due to their proven ability in simulating biological neural cultures and producing similar activity and trends. Nevertheless, whether they can be trained for humanoid locomotion while retaining biological plausibility and robust performance at once remains an open question. We study this problem by proposing a biologically inspired spiking network, trained by different learning schemes and tested on the H1-2 Unitree Humanoid. These schemes differ in how recurrent weights are trained. Ordered from most to…

---

### [Reference-Free Humanoid Skateboarding via Termination-Shaped Reinforcement Learning](https://arxiv.org/abs/2611.26054v1)

- **arXiv**: `2611.26054v1`  |  **提交日期**: 2026-11-19
- **作者**: Ganeshvar Soenessardien, Michael Przystupa, Kevin Sebastian Luck

Humanoid locomotion research has advanced rapidly on walking and running, but \emph {object-mediated} locomotion, in which a robot must coordinate its body with a passive external object, remains difficult. One challenging task is skateboarding, which requires simultaneous interaction with the ground and a passive but movable platform to achieve forward motion. Current methods for tackling skateboarding with humanoid robots either require human demonstrations or utilise analytic steering models that require system identification. In this paper, we introduce a deep reinforcement learning…

---

## 📅 2026-11-19

### [ReLoco: Unified Humanoid Locomotion and Fall Recovery via Behavior-Conditioned Motion Priors](https://arxiv.org/abs/2611.23916v1)

- **arXiv**: `2611.23916v1`  |  **提交日期**: 2026-11-18
- **作者**: Lequn Fu, Yufeng Hu, Yijun Zhong, Jie Zhang, Xiao Li, Lingxiang Ji et al.

Humanoid robots must recover from falls and resume commanded motion to sustain locomotion. Learning these behaviors in one policy requires supervision that accommodates both upright movement and ground-contact recovery. We present ReLoco, a framework that uses behavior-conditioned adversarial motion priors to learn locomotion, get-up from arbitrary fallen postures, and command resumption within one proprioceptive policy. During training, robot posture selects the expert pool and conditions a shared discriminator with two behavior-specific outputs. Task rewards and shared regularization…

---

### [Autonomous Track Racing with a Commercially Available Humanoid: System Design and Real-World Deployment](https://arxiv.org/abs/2611.22445v1)

- **arXiv**: `2611.22445v1`  |  **提交日期**: 2026-11-17
- **作者**: Koki Inami, Takashi Sato, Hiroyuki Oka, Shota Takizawa, Yuya Takahashi, Amon Suzuki et al.

Learning-based methods now let humanoids run robustly, and they have begun to compete in athletic events. Yet few reports describe a complete autonomous humanoid running system in an actual race, where the robot must follow a lane at a new venue, pace itself within hardware limits, and finish without intervention. We report such a system deployed on the Unitree G1, a commercially available general-purpose humanoid, in the 100 m, 400 m, and 1500 m events of the World Humanoid Robot Games 2026. The system integrates vision-based lane perception, path tracking, and a running policy trained by…

---

### [Low-speed Limit Cycle Walking of Planar X-shaped Bipedal Robot with Special Properties](https://arxiv.org/abs/2611.22122v1)

- **arXiv**: `2611.22122v1`  |  **提交日期**: 2026-11-17
- **作者**: Fumihiko Asano, Cong Yan

This paper proposes a novel planar semicircular-footed X-shaped bipedal robot in which the center of mass of each leg link is at the same position as the hip joint, and discusses a method for generating a stable limit cycle gait on level ground. First, we outline the assumptions of the robot model with four degrees of freedom, and develop the mathematical equations of motion and collision. Second, we set the relative hip-joint angle as a control output and design a control system to follow it to the desired trajectory specified as a fifth-order function of time. Third, we mathematically show…

---

## 📅 2026-11-17

### [ROSE: A Shared Cross-Embodiment Facial-Motion Latent Space for Humanoid Robot Expression](https://arxiv.org/abs/2611.20950v1)

- **arXiv**: `2611.20950v1`  |  **提交日期**: 2026-11-16
- **作者**: Yongji Fu, Man Cao, Yi Zhou, Fei Lin, Mark F. Hansen, Guanqun Cao

Natural, coherent full-face dynamic expressions are central to making humanoid robots socially approachable, yet existing systems commonly realize only limited lip motion or scripted expressions. The limitation is both physical and algorithmic. A compact head leaves little room for densely packed, independently controllable actuation; meanwhile, learned systems often generate an avatar video, landmarks, or facial parameters and then infer actuator commands through visual retargeting. This render-and-invert path adds latency and artifacts, and it does not reliably transfer generated behavior…

---

### [Driving the Style: Velocity-Conditioned Whole-Body Control from Motion Demonstrations](https://arxiv.org/abs/2611.20888v1)

- **arXiv**: `2611.20888v1`  |  **提交日期**: 2026-11-16
- **作者**: Murad Dawood, Oezge Drama Berkenkamp, Antonio Gonzales Marin, Nutan Chen

Achieving human-like behavior on humanoid robots has advanced rapidly by leveraging motion-capture demonstrations rather than hand-crafted cost functions. Adversarial imitation supplies a style signal that lets a policy fulfill a task while adhering to a desired style, but is difficult to transfer to hardware. Whole-body tracking through reinforcement learning instead deploys reliably and imitates demonstrations faithfully, but the resulting policies are conditioned on the future reference, so they require a reference trajectory at runtime and can fail when the motion differs from the…

---

### [SG-ODOM: Event-Driven Proprioceptive State Estimation with Stability-Gated Contact Updates for Legged Robots](https://arxiv.org/abs/2611.20710v1)

- **arXiv**: `2611.20710v1`  |  **提交日期**: 2026-11-16
- **作者**: Francesco Iotti, Chiyun Noh, Franco Angelini, Manolo Garabini, Ayoung Kim, Maurice Fallon et al.

Reliable proprioceptive state estimation for legged robots fuses inertial sensing with kinematic sensing from leg encoders. The latter assumes a foot is stationary during the stance phase; however, physical foot touchdown does not necessarily provide a stationary reference for odometry, particularly during impact and load transfer. Repeatedly applying kinematic corrections throughout the same contact phase can introduce redundant or unreliable information. We present SG-ODOM, a proprioceptive odometry framework that uses stability-gated contact selection to schedule kinematic updates.…

---

### [MoViC: Real-Time Humanoid Whole-Body Control from Monocular Video Streams](https://arxiv.org/abs/2611.19998v1)

- **arXiv**: `2611.19998v1`  |  **提交日期**: 2026-11-15
- **作者**: Yimin Han, Jiahui Zhang, Wanyue Li, Zeren Luo, Yeke Chen, Liu Zhao et al.

Real-time whole-body imitation from monocular video requires both a robust universal tracker and high-quality real-time reconstruction. We present MoViC, a framework that uses live RGB video as a control signal for humanoid robots without wearable tracking devices. The framework combines monocular human motion reconstruction, robot retargeting, and a transformer-based behavior foundation model. The policy receives proprioceptive history, a single explicit next-step reference, and a compact frequency-domain motion representation that supplies temporal context without explicitly stacking future…

---

### [ImpedanceMimic: Learned Impedance as Action Space for Force-Accurate Motion Imitation](https://arxiv.org/abs/2611.19153v1)

- **arXiv**: `2611.19153v1`  |  **提交日期**: 2026-11-14
- **作者**: Matthias Jammot, Pembe Gizem Özdil

Recovering the forces behind a motion is ill-posed: different controllers can reproduce the same movement while generating different contact forces. Physics-based motion imitation resolves this ambiguity through simulation, but relies on fixed-gain proportional-derivative (PD) control. We show that fixed gains impose a trade-off between motion and force tracking, as contact and swing place conflicting demands on joint stiffness and damping. We introduce ImpedanceMimic, a reinforcement-learning policy that modulates per-joint stiffness, damping, and position setpoints from motion and force…

---

### [Leaning Over to Reach Far-Away Objects](https://arxiv.org/abs/2611.19100v1)

- **arXiv**: `2611.19100v1`  |  **提交日期**: 2026-11-14
- **作者**: Allen Devaraj, William Xie, Nikolaus Correll

We study supported reaching to extend a humanoid robot's workspace by bracing against the environment for stabilization using a straightforward yet capable whole-body model predictive control (MPC) approach, exclusively with local sensing and fiducial markers. While typical solutions for whole body humanoid control aim at avoiding or accommodating contact, contact is explicitly required to reach objects placed on surfaces far out of normal reach. We employ sampling-based MPC for whole-body leaning, bracing, reaching, and recovery on a Unitree H1-2 humanoid. The controller runs in real-time at…

---

## 📅 2026-11-16

### [Reusing Locomotion Training Recipes Across Humanoids via Body-Aligned Virtual Joints](https://arxiv.org/abs/2611.18003v1)

- **arXiv**: `2611.18003v1`  |  **提交日期**: 2026-11-13
- **作者**: Sol Choi, Mingon Kim, Seokin Seo, Jongeun Choi, Donghyeon Kim, Yisoo Lee

Reinforcement learning has enabled robust humanoid locomotion, yet training recipes (rewards, architectures, hyperparameters) remain hard to reuse across robots with different native joint coordinates, since policies output native joint angles while action scales, bounds, gains, and penalties are defined in those robot-specific coordinates. Existing transmission models convert native targets into actuator commands but do not standardize the coordinate interface exposed to the policy. We introduce a body-aligned virtual joint space upstream of this mapping: policy actions and observations…

---

## 📅 2026-11-13

### [BlinkMimic: Training a Humanoid Motion Tracker in Minutes on a Single GPU](https://arxiv.org/abs/2611.16422v1)

- **arXiv**: `2611.16422v1`  |  **提交日期**: 2026-11-12
- **作者**: Fuyi Chen

Whole-body motion tracking lets a humanoid robot follow reference motions, but training a tracking policy for a library of motions has usually taken hours of GPU time. SuperMimic showed that the policy can instead be trained by backpropagating through a world model learned from parallel simulation, and InstantTrack added Muon updates, a residual policy around the reference and an averaged deployed policy. We build on both and present BlinkMimic, a recipe that makes this training faster. On a simulated Unitree G1, BlinkMimic trains one policy for all 40 LAFAN1 clips in 3.4 minutes on a single…

---

### [PERA: Plug-in Experts for Robotic Actions in Continual Whole-Body Control](https://arxiv.org/abs/2611.16188v1)

- **arXiv**: `2611.16188v1`  |  **提交日期**: 2026-11-12
- **作者**: Shangchao Hu, Yadan Sun, Xibo Yu, Wei Huang

Motion imitation enables humanoid robots to acquire whole-body skills such as walking and dancing. However, fine-tuning an entire policy for a new skill can affect existing behaviors, while training a separate policy for each skill increases training and maintenance costs. We present PERA, a method for learning new skills by reusing existing motion capabilities. PERA freezes a pretrained mixture-of-experts policy and trains an additional task expert and its routing score using task rewards or teacher-action supervision. In Unitree G1 simulation, each added task module contains approximately…

---

### [Runtime Safety and Emergency Stops on a Full-Size Humanoid: Deployment Lessons and a Case for Graduated Force Authority](https://arxiv.org/abs/2611.15928v1)

- **arXiv**: `2611.15928v1`  |  **提交日期**: 2026-11-11
- **作者**: Max Conway, Yutong Zhang, Allen Devaraj, William Xie, Alessandro Roncone, Nikolaus Correll

Full-size humanoid robots are being considered for hazardous industrial work such as disassembling electric-vehicle batteries. We describe the safety mechanisms of an open-source autonomy stack for the Unitree H1-2 humanoid and what deploying them taught us. All joint commands pass through a safety layer that runs separately from the control software. It enforces joint position, velocity, and torque limits, and it stops the robot when a state estimate becomes stale or when the hard-wired emergency stop (e-stop) is pressed or disconnected. We pushed the standing robot until it lost balance.…

---

### [Reading the Table: Sim-to-Real Game State Detection for the Chef's Hat Card Game](https://arxiv.org/abs/2611.15524v1)

- **arXiv**: `2611.15524v1`  |  **提交日期**: 2026-11-11
- **作者**: Connor Gäde, Matthias Kerzel, Hauke Bünning, Jan-Gerrit Habekost, Mariana Barros, Stefan Wermter

Tabletop games offer a compelling scenario to study the interaction between artificial and human agents, combining social interaction with game state tracking and physical manipulation. To assess the game state, a robot needs to precisely detect closely related game objects, such as different card designs, requiring dedicated training data that is costly to annotate in the real world. Instead, we develop a fully automated synthetic data collection pipeline, using re-projection of known 3D coordinates to generate labels automatically and domain randomization to bridge the reality gap. This…

---

### [ILA: A Transferable Interface-Level Adapter for Compliant Humanoid Motion Tracking](https://arxiv.org/abs/2611.14985v1)

- **arXiv**: `2611.14985v1`  |  **提交日期**: 2026-11-11
- **作者**: ZhuoChang Cai, Zihao Yan, Jinxuan Zhu, Yanjie Li, Hao Xiong

Humanoid motion tracking is fundamental to reproducing human motions on humanoid robots and serves as an important tool for teleoperation and motion data collection. However, directly tracking reference motions can be unsafe in constrained environments or during physical human--robot interaction, motivating the need for compliant motion tracking. We present ILA, an Interface-Level Adapter for compliant humanoid motion tracking without dedicated interaction sensors. ILA adapts motion references from the robot's observation history, allowing the robot to respond to physical guidance while…

---

### [From a Single RGB Image to Robot Execution: Metric Scene Alignment and Contact-Guided Retargeting](https://arxiv.org/abs/2611.14981v1)

- **arXiv**: `2611.14981v1`  |  **提交日期**: 2026-11-11
- **作者**: Zhenxuan Ding, Yu Huang, Xinmiao Wang, Chenghao Sun, Ziyang Dong, Wenhao Cui

Extending humanoid interaction generation to new environments remains limited by the need for prebuilt 3D scene assets. Reconstructing scenes directly from single RGB images offers a way to overcome this limitation, but introduces a key challenge in maintaining geometric consistency throughout motion generation and transfer. Visually plausible human motions may be misaligned with the reconstructed scene, while retargeting can introduce additional support errors due to differences between human and robot embodiments. We present a unified pipeline that transforms a single RGB image into a…

---

### [Can I join you? Extended Social Force Based Model with Predictive Control and Barrier Functions for Humanoid Group Repositioning Amidst Obstacles](https://arxiv.org/abs/2611.14853v1)

- **arXiv**: `2611.14853v1`  |  **提交日期**: 2026-11-11
- **作者**: Chuxuan Zhang, Niloofar Jahanshahi, Yasaman Etesam, Mo Chen, Angelica Lim

As social and service robots increasingly share interaction spaces in public, they may form groups while coordinating tasks or interacting with humans. Initial group formation alone is insufficient in dynamic settings, because it can be disrupted when a person or another agent joins, leaves, or passes through the group. Although group dynamics and repositioning have been widely studied in swarm robotics and virtual-agent settings, little attention has been given to socially appropriate repositioning behaviors in groups of humanoid robots. Existing social-force-based approaches provide a…

---

## 📅 2026-11-11

### [Personalized Affective Perception via Continual Learning in Human-Agent Negotiation](https://arxiv.org/abs/2611.14247v1)

- **arXiv**: `2611.14247v1`  |  **提交日期**: 2026-11-10
- **作者**: Mehmet Onur Keskin, Berk Buzcu, Nikhil Churamani, Reyhan Aydogan, Hatice Gunes, Catholijn Jonker

Self-interested intelligent agents that negotiate with humans should interpret nonverbal expressions and adapt their behavior accordingly. However, generic facial-affect models degrade across individuals and contexts, creating a generalization gap. We introduce an affect-adaptive negotiation strategy that incorporates Continual Learning with Imagination for Facial Expression Recognition (CLIFER) to personalize valence-arousal perception in real time. Differential feedback converts changes in valence-arousal direction and intensity into adjustments of the agent's target utility. An…

---

### [ReACT: Reflection-Consistent Modulation and Cross-Load Consistency for Humanoid Velocity Tracking Under Asymmetric Loads](https://arxiv.org/abs/2611.13929v1)

- **arXiv**: `2611.13929v1`  |  **提交日期**: 2026-11-10
- **作者**: Xianghui Wang, Aoran Fu, Liyou Luo, Shanze Wang, Xiaoyu Shen, Dan Zhang et al.

In recent years, humanoid loco-manipulation has progressed to whole-body grasping, lifting, and transport. A basic requirement underlying these tasks is carrying the object to its destination, which depends on the locomotion controller accurately executing velocity commands from the navigation policy. However, carrying an object in one hand introduces a persistent asymmetric upper-body load that can degrade velocity tracking. Persistent tracking biases can accumulate into position and heading deviations, increasing the risk of collisions and navigation failure. To address this problem, we…

---

### [AHEADance: Anticipatory Humanoid Dance from Streaming Audio](https://arxiv.org/abs/2611.13370v1)

- **arXiv**: `2611.13370v1`  |  **提交日期**: 2026-11-09
- **作者**: Tianhu Peng, Yukun Wang, Lingfan Bao, Yiyang Jia, Chengxu Zhou

A humanoid that dances to streamed music must commit each motion chunk before it has heard the music that chunk accompanies, and must continue from motion it has already committed. We present AHEADance, a robot-native streaming dance generator executed on a humanoid robot by a whole-body tracker. ListenAhead conditions each chunk on heard music and a frozen music model's forecasts of the coming music, aligned to their target times and weighted by reliability. The forecasts carry the timing of upcoming beats almost as well as the actual future; with them, the generator is better synchronized…

---

## 📅 2026-11-10

### [Bridging Task Planning and Execution for Language-Conditioned Bimanual Manipulation](https://arxiv.org/abs/2611.12409v1)

- **arXiv**: `2611.12409v1`  |  **提交日期**: 2026-11-09
- **作者**: Emanuele Cuzzocrea, Giuseppina Iannotti, Luca Rossini, Arturo Laurenzi, Nikos Tsagarakis

Robots are increasingly expected to execute natural-language manipulation tasks in real-world environments. This is particularly relevant in household assistance and logistics, where clutter requires reasoning about both task objectives and execution feasibility. This challenge becomes even more pronounced for bimanual humanoid platforms, where coordinating two manipulators introduces additional interaction and kinematic constraints. We present a zero-shot vision-language framework for execution-aware bimanual manipulation that jointly reasons about task objectives and physical feasibility.…

---

### [HINT-VLM: Humanoid Interactive Navigation over Rough Terrain with Embodiment-Grounded Vision-Language Model](https://arxiv.org/abs/2611.11665v1)

- **arXiv**: `2611.11665v1`  |  **提交日期**: 2026-11-08
- **作者**: Ziwon Yoon, Seok Hwan Kim, Yiyu Chen, Quan Nguyen, Lu Gan, Ye Zhao

Humanoid robots have achieved significant progress in locomotion and manipulation, enabling traversal over rough terrain and richer interaction with the environment, such as moving obstacles. However, most traditional navigation methods assume non-interactive environments and focus only on traversal. While Navigation Among Movable Obstacles (NAMO) approaches relax this assumption, prior efforts have largely focused on flat environments and reactive interaction, rather than predicting object movability and planning ahead. These limitations become critical in outdoor rough-terrain scenarios,…

---

### [RoboMoCap: A Large-Scale Whole-Body Motion Capture Dataset with Egocentric Vision for Robot Learning](https://arxiv.org/abs/2611.10994v1)

- **arXiv**: `2611.10994v1`  |  **提交日期**: 2026-11-07
- **作者**: Mayur Deshmukh, Aaron Tung, Junyi Li, Nikash Bhardwaj, Ademi Adeniji, Vincent Liu et al.

Humanoid robots must coordinate locomotion and manipulation to navigate complex environments and perform everyday tasks. Learning such behaviours from human demonstrations requires accurate whole-body motion paired with egocentric vision, particularly for lower-body movements and foot placements that are frequently invisible from a first-person perspective. However, existing egocentric datasets often lack high-fidelity optical motion capture or systematic coverage of diverse loco-manipulation behaviours. To address this gap, we introduce RoboMoCap, a large-scale multimodal dataset combining…

---

## 📅 2026-11-09

### [SUGARv2: Learning Diverse Visual Humanoid Loco-Manipulation Skills from Synthesized Interaction References](https://arxiv.org/abs/2611.09266v1)

- **arXiv**: `2611.09266v1`  |  **提交日期**: 2026-11-06
- **作者**: Tianshu Wu, Tianxiang Gui, Yue Chen, Tingxu Liu, Ziye Peng, Guangjie Yang et al.

Scaling up visual humanoid loco-manipulation skill acquisition requires reducing the human effort needed as tasks and spatial configurations expand, particularly in demonstration collection and task-specific training design. We present SUGARv2, a unified framework for learning diverse visual humanoid loco-manipulation skills through interaction reference synthesis and a shared training pipeline. To obtain diverse references at low cost, we adapt reusable task templates to different spatial configurations, synthesizing coordinated robot and object motions. To reduce task-specific reward design…

---

### [STRIDE: Learning Humanoid Locomotion in Minutes with Acceleration-Based Rewards](https://arxiv.org/abs/2611.08857v1)

- **arXiv**: `2611.08857v1`  |  **提交日期**: 2026-11-06
- **作者**: Nico Bohlinger, Jan Peters

Learning locomotion directly on a humanoid robot is a promising direction to avoid the sim-to-real gap. However, locomotion rewards in Reinforcement Learning (RL) typically track the base velocity, which cannot be measured onboard without an external motion capture system or well-calibrated state estimator. This is why we introduce \method{}, which learns humanoid locomotion from minutes of samples with a reward that only requires the onboard Inertial Measurement Unit (IMU). Instead of tracking the base velocity, STRIDE rewards the robot for following a commanded acceleration profile. To…

---

## 📅 2026-11-06

### [Social Humanoid: Socially Responsive Human-Humanoid Interaction](https://arxiv.org/abs/2611.08407v1)

- **arXiv**: `2611.08407v1`  |  **提交日期**: 2026-11-05
- **作者**: Vongani H. Maluleke, James Ni, Kie Horiuchi, Lea Wilken, Jiahui Lei, Evonne Ng et al.

Humanoid robots are typically trained as solitary agents, leaving them unable to coordinate physically with human partners who naturally anticipate and adjust to one another. To bridge this gap, we present Social Humanoid, a hierarchical system that generates and executes socially responsive whole-body motion on a 29-DoF Unitree G1 conditioned on a human partner's motion. Its high-level policy performs flexible sequence modeling of human and humanoid motion through a shared tokenized representation, generating reactive humanoid motion and anticipating the partner's motion when they are…

---

### [STEP: Spatiotemporal Training with Explicit Prediction for Perceptive Humanoid Locomotion](https://arxiv.org/abs/2611.08097v1)

- **arXiv**: `2611.08097v1`  |  **提交日期**: 2026-11-05
- **作者**: Youhao Lyu, Chenghao Sun, Zhenxuan Ding, Shuting Zhang, Ziyang Dong, Wenhao Cui

For perceptive humanoid locomotion, the relevance of terrain geometry depends on the robot's body state and how both evolve under its actions. Existing work has advanced terrain-aware sensory fusion and cross-modal prediction, improving how visual and proprioceptive information is combined and related. However, feature aggregation alone does not specify which cross-modal relationships should be learned, while prediction between simultaneous observations does not explicitly constrain their action-dependent evolution. We present Spatiotemporal Training with Explicit Prediction (STEP), a…

---

### [HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness](https://arxiv.org/abs/2611.08039v1)

- **arXiv**: `2611.08039v1`  |  **提交日期**: 2026-11-05
- **作者**: Qingzhou Lu, Chenxin Liu, Xinming Wang, Liu Cao, Yanjiang Guo, Mengdi Xu et al.

Enabling vision-language models (VLMs) to control humanoid robots requires both reliable whole-body interfaces and knowledge of how to use the body that carries over across tasks. We present HITCH (Harness Interfaces To Command Humanoids), a harness in which perception returns the 3D position of any point the VLM selects in its image, and execution turns commands for the pelvis, torso, hands, walking, and gaze into whole-body motion with a learned tracker. We find that both measuring the scene and executing commands accurately raise task success. We then fine-tune a VLM on trajectories in…

---

### [AffectiveVLA: Safe and Intent-Aware VLA Control for Human-Humanoid Social Interaction](https://arxiv.org/abs/2611.07712v1)

- **arXiv**: `2611.07712v1`  |  **提交日期**: 2026-11-05
- **作者**: Nikita Kuzmin, Georgii Demianchuk, Mariya Lezina, Yara Mahmoud, Iana Zhura, Miguel Altamirano Cabrera et al.

Social touch interactions, such as handshakes, fist bumps, and hugs, require humanoid robots to infer human intent, generate contact-rich motions, and maintain safe physical contact. We present AffectiveVLA, an intent-gated Vision-Language-Action (VLA) pipeline deployed on a Unitree G1 humanoid with dexterous hands. A lightweight RGB-based model recognizes interaction intent from two onboard cameras and converts it into a language prompt for the VLA policy. Low-confidence predictions suppress motion execution, reducing unintended activations. During physical contact, interaction-specific…

---

### [PhySA: Decoupling Aesthetic and Physical Rewards for Humanoid Locomotion](https://arxiv.org/abs/2611.07679v1)

- **arXiv**: `2611.07679v1`  |  **提交日期**: 2026-11-05
- **作者**: Yunwan Fu, Sicheng He, Jiageng Mao, Yue Wang

Humanoid locomotion policies trained without an explicit smoothness objective tend to produce jerky, high-energy gaits that stress actuators. Vision-language models (VLMs) offer an appealing reward source: given a rendered rollout, a VLM returns an aesthetic quality score on [0,10] without task-specific feature engineering. We find, however, that aesthetic preference and physical smoothness point in opposite directions: across four production VLMs, clips with higher joint acceleration receive higher aesthetic scores (mean Pearson r=+0.66). We study PhySA (Physical Smoothness and Aesthetics),…

---

### [Whole-Body Elasto-Geometrical Calibration of Wheeled Humanoid Robots Using a Shared-Waist Dual-Chain Model](https://arxiv.org/abs/2611.07560v1)

- **arXiv**: `2611.07560v1`  |  **提交日期**: 2026-11-05
- **作者**: Pengxin Zha, Yi Lu, Haojun Ma, Jun Zhu, Minghao Qiu, Xiaoyan Wang et al.

Wheeled humanoid robots carry both arms on one actuated waist, usually without torque sensors, so the accuracy of both end-effectors depends on a single waist model. After a first stage that estimates the tracker and target extrinsics, we identify the waist and both arms in one problem from the target positions on both flanges, measured by an optical tracker. The kinematic model is complete, with waist-base, parallel-axis, and branch parameters; arm compliances are driven by measured torques and waist compliances by gravity torques of the robot's mass model; and Gaussian priors with…

---

### [CRISP: Constraint-Resolved Interactions between Subsystems for Predictive Whole-Body Cooperation](https://arxiv.org/abs/2611.07268v1)

- **arXiv**: `2611.07268v1`  |  **提交日期**: 2026-11-05
- **作者**: Dario Valenzuela, Jeeseop Kim

This paper presents a layered control framework that recasts high-dimensional system dynamics as a composition of dynamically interconnected subsystems, with dynamic dual-arm manipulation on the humanoid serving as a representative application. The humanoid is decomposed into a single rigid body (SRB) representing the torso and floating-base dynamic models representing the articulated arms and lower-body. The rigid connections between arm and torso and the closed kinematic chain formed between the end-effectors during cooperative manipulation are represented as holonomic constraints. The…

---

## 📅 2026-11-05

### [Perceptive Humanoid Motion from Simulation](https://arxiv.org/abs/2611.06908v1)

- **arXiv**: `2611.06908v1`  |  **提交日期**: 2026-11-04
- **作者**: Siyuan Hu, Abulikemu Abuduweili, Yue Meng, Shipeng Liu, Quentin Leboutet, Chen Chen et al.

Humanoid robots have the potential to automate a wide range of physical tasks. Progress toward generalist humanoid autonomy, however, remains constrained by a data bottleneck: mapping pixels and free-form language to low-level joint commands requires paired supervision, and no corpus of such data exists at sufficiently large scale. Some approaches rely on human teleoperation and wearable capture devices, which require at least an hour of human time to produce an hour of data. We present HALO, a humanoid autonomy system powered by a pipeline that synthesizes vision-language-motion data across…

---

### [Playing Soccer Like Humans Do: Learning Versatile and Agile Humanoid Soccer via Latent Motion Priors](https://arxiv.org/abs/2611.06564v1)

- **arXiv**: `2611.06564v1`  |  **提交日期**: 2026-11-04
- **作者**: Haoyu Shao, Yunshen Wang, Jingze Zhang, Shaohang Zhu, Yong-Lu Li, Tianzhu Zhang et al.

Humanoid soccer requires a robot to seamlessly combine agile locomotion, ball manipulation, and impact-rich contact dynamics across a continuous, dynamic behavioral spectrum. Yet existing approaches either cover only a limited set of skills, or forego motion priors entirely and produce unnatural behaviors, leaving the combination of a unified skill set and human-like motion quality unaddressed. We present soccerbot, a hierarchical reinforcement learning framework that resolves both limitations through a structured latent motion prior distilled from large-scale human soccer motion capture…

---

### [H^2MARL: Hierarchical Heterogeneous Multi-agent Reinforcement Learning for Humanoid Robot Control](https://arxiv.org/abs/2611.06523v1)

- **arXiv**: `2611.06523v1`  |  **提交日期**: 2026-11-04
- **作者**: Xuemin Hu, Kaixin Li, Qingqing Xia, Yuxin Wang, Wei Xie, Bo Tang et al.

Coordinated whole-body control of humanoid robots remains challenging due to high-dimensional coupled dynamics and substantial physical heterogeneity across joint degrees of freedom (JDoFs). Existing multi-agent reinforcement learning methods either employ coarse agent partitions or directly apply generic heterogeneous-agent algorithms, while hierarchical controllers commonly optimize high-level planning and low-level execution independently, leading to uncoordinated motion. In this paper, we propose H^2MARL, a hierarchical heterogeneous multi-agent reinforcement learning framework with two…

---

### [Robots in the City: Persona-Based Perceptions of Urban Robots](https://arxiv.org/abs/2611.05954v1)

- **arXiv**: `2611.05954v1`  |  **提交日期**: 2026-11-04
- **作者**: Keonhee Jang, Kanghoon Lee, Seokwoo Yun, Namwoo Kim, Yoonjin Yoon

Pedestrians increasingly encounter robots in urban public spaces without interacting with them, but how robots change the perceived safety of a street remains unclear. We examine how robot presence and type affect perceived safety across urban contexts. We generate 18 images of Seoul streets that vary in time of day, road class, and robot condition (no robot, a delivery robot, or a humanoid). Two multimodal large language models (MLLMs), Qwen3.8-27B and Gemma4-26B, each conditioned on 500 synthetic personas, choose the safer image in each pair, and 25 human respondents complete the same task.…

---

### [Contact-Implicit Whole-Body Trajectory Optimization for Dynamic Humanoid Locomotion on Parameterizable Uneven Terrain](https://arxiv.org/abs/2611.05585v1)

- **arXiv**: `2611.05585v1`  |  **提交日期**: 2026-11-03
- **作者**: Roberto Mauceri, Stefano Dafarra, Giulio Romualdi, Marco Gabiccini, Daniele Pucci

This letter presents a trajectory planner for humanoid robots to perform dynamic motions on complex, parameterizable terrains using a contact-implicit whole-body optimization framework. The planner generates feasible movements without predefined contact sequences, considering the robot's full dynamics and kinematics. To plan bipedal locomotion on steps, ramps, and other terrains, we propose a mathematical model to approximate ground geometry with a smooth surface. The rigid interaction between the robot and the ground is modeled via novel contact constraints, extending the domain of…

---

## 📅 2026-11-04

### [PACT: Pose-Robust Actuation Co-Design for Tendon-Driven Robotic Hands](https://arxiv.org/abs/2611.05302v1)

- **arXiv**: `2611.05302v1`  |  **提交日期**: 2026-11-03
- **作者**: Prashant Kumar, Rachael Granberry, Taylor Niehues, Andrew A. Stanley, Gabe Pirie

Humanoid robotic hands must provide sufficient force, speed, and backdrivability within a human-scale envelope. Tendon-driven transmissions address this challenge by relocating actuators to the palm and forearm, but routing paths, moment arms, and capstan dimensions jointly determine both force capability and joint speed, so selecting them sequentially satisfies one requirement at the expense of the other. This paper presents a pose-robust actuation co-design for tendon-driven robot hands (PACT) framework that optimizes tendon routing, moment arms, and capstan dimensions under pose-dependent…

---

### [ReflexArc: Bottom-Up Integration of Instantaneous Tactile Reflexes into Whole-Body Humanoid Control](https://arxiv.org/abs/2611.04424v1)

- **arXiv**: `2611.04424v1`  |  **提交日期**: 2026-11-03
- **作者**: Mingyu Wang, Si Li, Ziqing Chen, He Wang, Li Yi

Humanoid robots operating in cluttered environments must react to unexpected contacts before the first impact peak, which arrives within tens of milliseconds. Learned whole-body policies running at 50 Hz introduce a policy-cycle delay and may suppress a protective withdrawal as a tracking error. To address these challenges, we propose ARC (Ascending Reflex Control), a bottom-up framework that integrates instantaneous tactile reflexes with learned whole-body control. ARC consists of two components: an instantaneous reflex pathway and bottom-up reflex integration. The reflex pathway detects…

---

### [ActOR: Ambient AI-Based Agentic Orchestration for Humanoid Autonomy in Operating Rooms](https://arxiv.org/abs/2611.04255v1)

- **arXiv**: `2611.04255v1`  |  **提交日期**: 2026-11-03
- **作者**: Han Zhang, Sicheng Lu, Aleks Santari, Jeffrey K. Jopling, Masaru Ishii, Mathias Unberath

Operating rooms (ORs) increasingly contain ambient sensing infrastructure to enable AI-based optimization of workflows and utilization. We pursue an alternative path: using ambient AI to guide robot action and optimize utilization. Deploying humanoids in the OR without ambient AI is severely limited by cumbersome de novo orientation and planning due to partial onboard observations. We posit that this can be achieved by coupling an ambient AI-based agentic orchestrator with the humanoid robotic actor, providing shared perception and execution feedback for humanoid autonomy in the OR. ActOR…

---

### [Online iLQR-MPC with Whole-Body Control for Robust Humanoid Locomotion](https://arxiv.org/abs/2611.04204v1)

- **arXiv**: `2611.04204v1`  |  **提交日期**: 2026-11-03
- **作者**: Xiang Li, Linlin Ou, Ruihan Wu, Xinyi Yu

Humanoid locomotion requires deciding where to step and how to distribute contact forces. However, a disturbance can invalidate the nominal plan, requiring coordinated revision under constraints that switch with every footfall. To solve this online, the proposed approach employs the single-rigid-body model, which retains attitude dynamics and the full contact wrench. An iterative linear-quadratic-regulator MPC (iLQR-MPC) then jointly optimizes contact forces and footstep locations in a single receding-horizon problem, without a separate step planner. Specifically, contact and motion…

---

### [Online Hamilton-Jacobi Reachability Onboard the Robot Control Loop: A Real-Time GPU Solver for Safety-Critical Autonomy](https://arxiv.org/abs/2611.04096v1)

- **arXiv**: `2611.04096v1`  |  **提交日期**: 2026-11-03
- **作者**: Kevin Weekly, Alexandre M. Bayen

Hamilton-Jacobi (HJ) reachability provides certified backward reachable tubes (BRTs) for safety-critical robotic systems, but the level-set computation scales exponentially in the state dimension and has historically been performed offline. As autonomy stacks (ADAS/AV, humanoid robotics, and vision-language-action models) increasingly rely on black-box, probabilistic policies, a deterministic safety layer with formal guarantees is an essential complement. We present a CUDA implementation of the canonical WENO5 + TVD-RK3 + Lax-Friedrichs level-set Hamilton-Jacobi-Isaacs solver for 2D, 3D, and…

---

## 📅 2026-11-03

### [ReContact: Reconstruct and Retarget Human Contacts from Video for Contact-Rich Humanoid Manipulation](https://arxiv.org/abs/2611.02968v1)

- **arXiv**: `2611.02968v1`  |  **提交日期**: 2026-11-02
- **作者**: Zhongkai Gu, Yang Liu, Wei Zhu, Mitsuhiro Hayashibe

Contact transitions allow humanoid robots to redistribute object support across the whole body, enabling manipulation beyond hand-only grasps. Human videos provide a scalable source of such transitions for robots to learn from. However, body occlusion disrupts object pose tracking and corrupts retargeted motion. Moreover, accurately reproducing the object trajectory does not ensure that the robot applies stabilizing forces at the intended contacts, risking slips or drops in later phases. To address these challenges, we propose ReContact, which reconstructs and retargets human-object…

---

### [MAPO: Mixture of Experts with Alternating Policy Optimization for Universal Humanoid Motion Tracking](https://arxiv.org/abs/2611.02613v1)

- **arXiv**: `2611.02613v1`  |  **提交日期**: 2026-11-02
- **作者**: Seonghyeon Lim, Hyeonwoo Lee, Mincheol Kim, Kimin Lee, Hyun Myung

Universal humanoid motion tracking is essential for enabling humanoid robots to perform diverse tasks in human environments. To capture the wide diversity of human motions, mixture-of-experts (MoE) policies have been widely adopted, leveraging dynamic routing to enhance policy expressiveness. However, we identify that divergence between old and updated policies can be misestimated during policy-gradient updates of MoE policies, due to their dynamic routing. Because most policy-gradient algorithms regulate policy updates based on the divergence, this misestimation can lead to either overly…

---

### [ODE Policy: Robot Learning via Action Dynamics, Not Actions](https://arxiv.org/abs/2611.01729v1)

- **arXiv**: `2611.01729v1`  |  **提交日期**: 2026-11-01
- **作者**: Jindou Jia, Jingliang Li, Kuangji Zuo, Tuo An, Yuxuan Hu, Mengfei Zhao et al.

Most robot policies, whether trained by imitation learning (IL) or reinforcement learning (RL), map observations to action values at discrete control steps and leave the continuity of physical motion to be learned implicitly. We propose ODE policy, which learns the dynamics of the action rather than the action itself. A neural ordinary differential equation (ODE) learns the vector field of the action by matching the integrated actions to the targets over short action chunks in IL and single control steps in RL. A lightweight diversity head captures multi-modal behavior by randomizing the…

---

### [Learning Agile Humanoid Dodgeball with Onboard Monocular Vision](https://arxiv.org/abs/2611.01197v1)

- **arXiv**: `2611.01197v1`  |  **提交日期**: 2026-10-31
- **作者**: Feng Tian, Yulin An, Chenhao Li, Matthias Heyrman, Marco Hutter

Humanoid robots operating in shared, dynamic environments must respond to rapidly approaching objects while maintaining balance. We study dodgeball as a controlled test of this capability, coupling visual threat assessment with whole-body evasion, recovery, and target reacquisition. We develop a system that integrates onboard monocular perception, temporal ball-state and threat-flag estimation, and learned whole-body control. A ball detector supplies bounding-box histories, and a temporal estimator predicts relative ball position and a binary threat flag. Separate dodge/recovery and…

---

## 📅 2026-10-30

### [ScheduleGen: Demonstration Generation via Skill Scheduling for Multi-Arm Imitation Learning](https://arxiv.org/abs/2610.39429v1)

- **arXiv**: `2610.39429v1`  |  **提交日期**: 2026-10-29
- **作者**: Neel Jawale, Stephan Pleines, Soha Pouya, Yuke Zhu, Ajay Mandlekar, Caelan Garrett

Multi-arm robot platforms, including bimanual and humanoid robots, have the capability to complete tasks with lower cycle times than single-arm systems, but they are more difficult to safely control due to the presence of multi-arm constraints. The paradigm of training generalist robot policies from massive datasets is a promising approach to address general-purpose multi-arm manipulation, but the acquisition of large multi-arm manipulation datasets remains a bottleneck. Automated demonstration generation can alleviate this burden by synthesizing new demonstrations from a handful of source…

---

### [Catch It All!: Generalizable Dynamic Catching with a Dexterous Hand](https://arxiv.org/abs/2610.39044v1)

- **arXiv**: `2610.39044v1`  |  **提交日期**: 2026-10-28
- **作者**: Arth Shukla, Kehlani Fay, Huaze Liu, Darin Djapri, Alexiy Buynitsky, Nicklas Hansen

Catching arbitrary objects requires generalization to novel projectiles and real-time adaptation to unpredictable contact dynamics under noisy visual observations. This paper presents Catch It All!, a sim-to-real catching framework for humanoid robots that generalizes and adapts to unseen objects with variable physical properties for underhand and overhand catches, using only one egocentric camera. We learn policies which generalize to unseen objects with varying geometry, deformability, elasticity, and physical properties. Effective grasps which adapt real-time to object poses and shapes are…

---

### [FORGE: Feasible Online Reduced-Order Reference Generation and Whole-Body Execution for Agile Humanoid Locomotion](https://arxiv.org/abs/2610.37974v1)

- **arXiv**: `2610.37974v1`  |  **提交日期**: 2026-10-27
- **作者**: Adrian B. Ghansah, Yujin An, Jeeseop Kim, Soon-Jo Chung

This paper presents a two-stage learning framework for versatile and agile humanoid locomotion that couples online reduced-order model (ROM) reference generation with whole-body tracking control. In the first stage, we train a command-conditioned whole-body reference generator using single rigid body dynamics combined with full humanoid kinematics. In the second stage, the frozen ROM policy is rolled out online to generate references for training a whole-body tracking policy on the full-order dynamics model. Learning a kino-dynamically consistent reference generator in the simplified ROM…

---

### [HumiMimic: Mimetic Embodiment Transfer of Human-Humanoid Interaction from In-the-Wild Videos](https://arxiv.org/abs/2610.36615v2)

- **arXiv**: `2610.36615v2`  |  **提交日期**: 2026-10-27
- **作者**: Nghia Le, Khang Nguyen, Ba Long Tran, Thi Quynh Nhu Pham, Binh Nguyen, Tuong Do et al.

Enabling a humanoid to interact naturally with human partners requires preserving not only individual motions but also the spatial, semantic, and contact relationships underlying the interaction (i.e., hugging, dancing, hand-shaking, etc.). Furthermore, a practical solution should generalize across various humanoid embodiments with distinct morphologies and kinematic constraints. To tackle this challenge, we propose HumiTransfer, a mimetic embodiment transfer framework that converts in-the-wild human-human interaction videos into physically plausible human-humanoid interactions. HumiTransfer…

---

## 📅 2026-10-28

### [HC2Robot: Hyper-Connection Transformers with Predicted Foresight for Multi-Terrain Humanoid Parkour](https://arxiv.org/abs/2610.36825v1)

- **arXiv**: `2610.36825v1`  |  **提交日期**: 2026-10-27
- **作者**: Wenhao Xu, Yanheng Mai, Yifei Fu, Nan Zheng, Yanbo Zhou, Zirui Huang et al.

Humanoid parkour requires robots to reason about future footholds and whole-body motions over highly discontinuous terrain. We revisit the information asymmetry in asymmetric actor-critic learning for perceptive humanoid locomotion: the critic exploits privileged simulator signals during training, whereas the deployable actor operates solely from onboard perception. We argue that the key is not exposing privileged information to the actor, but learning a deployable approximation of it to narrow the information gap between training and deployment. We present HC2Robot, a deployable perceptive…

---

### [Mimetic Embodiment Transfer of Human-Humanoid Interaction from In-the-Wild Videos](https://arxiv.org/abs/2610.36615v1)

- **arXiv**: `2610.36615v1`  |  **提交日期**: 2026-10-27
- **作者**: Nghia Le, Khang Nguyen, Ba Long Tran, Thi Quynh Nhu Pham, Binh Nguyen, Tuong Do et al.

Enabling a humanoid to interact naturally with human partners requires preserving not only individual motions but also the spatial, semantic, and contact relationships underlying the interaction (i.e., hugging, dancing, hand-shaking, etc.). Furthermore, a practical solution should generalize across various humanoid embodiments with distinct morphologies and kinematic constraints. To tackle this challenge, we propose HumiTransfer, a mimetic embodiment transfer framework that converts in-the-wild human-human interaction videos into physically plausible human-humanoid interactions. HumiTransfer…

---

### [REACH: An RL-based Hierarchical Humanoid Crawling Framework for Adaptable Confined Space Traversal](https://arxiv.org/abs/2610.36546v1)

- **arXiv**: `2610.36546v1`  |  **提交日期**: 2026-10-27
- **作者**: Shengzhang Xu, Yuning Guo, Weiyi Hu, Yifeng Xu, Zhongyu Li, He Kong

Humanoid locomotion in confined spaces requires continuous height adaptation across multiple locomotion modes, yet most existing approaches remain limited to height-adjustable bipedal walking. We present REACH, an RL-based hierarchical framework that enables a Unitree G1 humanoid to traverse height-constrained environments through variable-height bipedal walking and crawling. The learned policies regulate body height over complementary command ranges of 1.27--0.50m in bipedal locomotion and 0.50--0.20m in crawling, extending traversal beyond the clearance limits of crouched walking. To…

---

### [Program-Level Adversarial Co-Adaptive Self-Play for Robotic Security](https://arxiv.org/abs/2610.36143v1)

- **arXiv**: `2610.36143v1`  |  **提交日期**: 2026-10-26
- **作者**: Leo Benaharon, Chi Zhang, Wei Zheng, Weifan Zhang, Yifan Wei

Coding agents can adapt robotic software by revising executable programs, but successful responses to an evolving opponent may not remain effective. We present a framework for program-level adversarial co-adaptive self-play in which coding agents generate attacks and defenses from tested opponent code and mission feedback, without model fine-tuning. Environment-specific interfaces support external programs for autonomous driving and SDK-level defenses for humanoid locomotion. Two eight-generation case studies reveal concrete software responses: a driving defender introduces direct-actuation…

---

## 📅 2026-10-27

### [DEX-PHD: A Dexterous Portable Handheld Device for Multimodal Data Collection](https://arxiv.org/abs/2610.35462v1)

- **arXiv**: `2610.35462v1`  |  **提交日期**: 2026-10-26
- **作者**: Jooyoung Hong, Noboru Myers, Obin Kwon, Yixian Yang, Joohyung Kim

Existing manipulation data collection methods typically offer either accurate robot-state acquisition through kinematic-chain-based teleoperation or convenient, portable operation through vision-based approaches. We present DEX-PHD, a portable handheld device that combines these advantages for dexterous manipulation by integrating a dexterous robot hand, continuous per-finger control, and multimodal logging. The system records proprioceptive information, fingertip contact data, and wrist-camera video, while the operator directly controls the robot hand through joint-level mapping. Its…

---

### [Networked Humanoid Intelligence: Communication, Coordination, Collaboration, and Social Interaction](https://arxiv.org/abs/2610.34740v1)

- **arXiv**: `2610.34740v1`  |  **提交日期**: 2026-10-26
- **作者**: Loc X. Nguyen, Huy Q. Le, Ji Su Yoon, Nguyen H. Tran, Eui-Nam Huh, Choong Seon Hong

Humanoid robots are moving from laboratory platforms toward connected fleets that share workspaces, infrastructure, tasks, and knowledge with other robots and humans. As deployments grow, the operation and improvement of each humanoid depend on information exchanged across the network. However, existing research has largely studied humanoids as individual systems. This survey examines networked humanoid intelligence through four functions of information exchange: communication, coordination, collaboration, and social intelligence with human interaction. We first establish the foundations of…

---

### [HuGe: Scaling Humanoid Generalist Vision-Language-Action Models with Egocentric Experience](https://arxiv.org/abs/2610.34186v1)

- **arXiv**: `2610.34186v1`  |  **提交日期**: 2026-10-25
- **作者**: Yang Liu, Jiacheng Liu, Hengtao Li, Yuheng Huang, Zijian Yang, Ji Dai et al.

Extending Vision-Language-Action models (VLAs) to humanoid robots requires coordinated whole-body control and diverse demonstrations that are costly to collect in real-world scenarios. Although egocentric human demonstrations provide a complementary source of task experience, differences in visual embodiment and missing robot proprioception complicate transfer to humanoid policies. To address these challenges, we introduce HuGe, a family of Humanoid Generalist VLAs pre-trained on over 2,000 hours of egocentric human and robot data. Specifically, HuGe employs three existing representative VLA…

---

### [HumanoidNDM: Closing the Training-Deployment Gap of Motion Tracking via Humanoid Neural Dynamics Model](https://arxiv.org/abs/2610.34126v1)

- **arXiv**: `2610.34126v1`  |  **提交日期**: 2026-10-25
- **作者**: Chao Chen, Zhenrong Wang, Jilong Wang, Yusen Feng, Jiangran Lyu, Li Yi et al.

Humanoid robots have recently achieved remarkable success in motion tracking. However, during real-world deployment, robots inevitably encounter dynamics gaps arising from either extra physical disturbances or inaccurate simulation modeling, resulting in a significant training-deployment gap. Therefore, effectively leveraging real-world data to fine-tune policies represents the crucial last mile for robust deployment. To bridge this gap, we propose HumanoidNDM, an online fine-tuning framework for humanoid motion tracking driven by a real-world-trained neural dynamics model. First, in the data…

---

### [WorldFailBench: Do World Models Understand Policy Failures?](https://arxiv.org/abs/2610.33565v1)

- **arXiv**: `2610.33565v1`  |  **提交日期**: 2026-10-24
- **作者**: Zheng Zhang, Xiaoyang Tang, Shuaiqi Cheng, Jiakai Huang, Zhongbo Wu, Ziyi Zhang et al.

Robot policy evaluation informs deployment decisions and policy improvement, but physical testing and simulator preparation require substantial effort. World models offer a complementary route through closed-loop interaction in generated environments. Recent benchmarks have demonstrated their potential as policy evaluators through outcome-based evaluation (i.e., assessing task success or failure). However, such evaluation does not establish whether world models faithfully simulate how policies fail. Misrepresenting failures can lead to incorrect diagnoses of policy weaknesses and make…

---

## 📅 2026-10-23

### [LocoManiLab: A Unified Testbed for Data, Policies, Controllers, and Deployment in Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.30876v1)

- **arXiv**: `2610.30876v1`  |  **提交日期**: 2026-10-22
- **作者**: Dewei Wang, Jinrui Han, Jiyuan Shi, Chenyun Zhang, Xianbo Lu, Jiabao Wu et al.

Humanoid robots must coordinate locomotion and manipulation in everyday environments, yet progress is difficult to assess across differing policies, controllers, and task settings. LocoManiLab provides an integrated testbed spanning data collection and generation, policy training, evaluation, and physical deployment. Its task suite covers 234 atomic and compositional tasks across five household scene categories, supported by 51.5 hours of simulated teleoperation. The evaluation covers twelve policies with a shared controller across task and scene splits and perturbation levels, two policies…

---

### [Motion Retargeting with Spatiotemporal Preferences for Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.30540v1)

- **arXiv**: `2610.30540v1`  |  **提交日期**: 2026-10-21
- **作者**: Xiongbo Shi, Shihang Du, Zongyou Yu, Ao Zhou, Xudong Zhang, Ziyu Lin et al.

Human motion retargeting bridges the embodiment gap between humans and humanoid robots by converting human demonstrations into reference trajectories for whole-body control and loco-manipulation. For object-interaction tasks, successful execution depends on accurately preserving body--object relations at critical stages. However, uniform per-frame iteration budgets do not account for these localized accuracy requirements, limiting the computational efficiency of retargeting. To address this limitation, we present Spatiotemporal Retargeting (STR), which uses keyframes and key body parts to…

---

### [PhysibleMDM: Enforcing Inference-Time Physical Feasibility Constraints on Motion Diffusion Models via Noise Optimization](https://arxiv.org/abs/2610.30500v1)

- **arXiv**: `2610.30500v1`  |  **提交日期**: 2026-10-21
- **作者**: Maximilian Stölzle, David Müller, Agon Serifi, Ruben Grandia, Espen Knoop, Moritz Bächer

Motion Diffusion Models (MDMs) can generate diverse and visually appealing human motion; yet, the resulting trajectories frequently violate physical constraints, limiting their downstream use in simulation and control. We present PhysibleMDM, a framework that promotes physical feasibility of MDM output by optimizing at inference time the diffusion noise without retraining the generative model. We introduce a set of surrogate feasibility constraints that can be evaluated without full trajectory simulation. These constraints combine kinematic checks (e.g., ground penetration, slip, and…

---

### [MPBRS: Multi-Potential-Based Reward Shaping for Unified Reward Configuration in Humanoid Locomotion](https://arxiv.org/abs/2610.30334v1)

- **arXiv**: `2610.30334v1`  |  **提交日期**: 2026-10-21
- **作者**: Van Chung Nguyen, Hung Manh La

Designing and tuning reward functions remains one of the main challenges in building effective reinforcement learning (RL) pipelines for humanoid locomotion. While shaping rewards can accelerate learning, naively formulated terms often conflict with the desired behavior, overfit to a specific robot, or become unstable under small weight changes. Potential-Based Reward Shaping (PBRS) offers an alternative solution: shaping the reward via differences of a potential function to guide exploration without changing the optimal policy. In this paper, we study Multi-PBRS for humanoid locomotion and…

---

## 📅 2026-10-22

### [SP-HLM: Sparse-Pose-Driven Motion Generation and Whole-Body Control for Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.30044v1)

- **arXiv**: `2610.30044v1`  |  **提交日期**: 2026-10-21
- **作者**: Zhaohui Yang, Quanbao Lin, Chengqi Shi, Zhenglang Weng, Jicheng Lin, Boyu Chen et al.

Humanoid loco-manipulation requires an effective interface between high-level task policies and whole-body control. Existing interfaces typically rely on a single action representation for both task intent and whole-body coordination. This may burden the high-level policy or leave one aspect underspecified. We present SP-HLM, a framework built on a sparse-pose-driven interface. The interface combines five task-critical body poses with a learned latent motion prior to represent spatial intent and whole-body coordination in complementary forms. SP-VLA, a vision-language-action model, first…

---

### [Watch Your Step: Anticipated Perception for Humanoid Locomotion](https://arxiv.org/abs/2610.29612v1)

- **arXiv**: `2610.29612v1`  |  **提交日期**: 2026-10-21
- **作者**: Matthias Heyrman, Chenhao Li, Ioannis Dadiotis, Marco Hutter

Perceptive locomotion policies typically observe a dense robot-centric elevation map, although only the terrain beneath and around the next footsteps informs the control decision. Learned encoders compress the whole visual input, leaving the policy to work out which inputs matter while learning the baseline locomotion task. Learning both at once slows training and, without computationally expensive attention mechanisms, makes generalization to new terrain harder. We instead remove redundant inputs from the elevation map before the policy sees it. A lightweight foothold prediction model (FPM)…

---

### [PHD-Hand: A Printable Humanoid Dexterous Hand with Linkage-Driven 3-DOA Digits](https://arxiv.org/abs/2610.29030v1)

- **arXiv**: `2610.29030v1`  |  **提交日期**: 2026-10-21
- **作者**: Neel Adwani, Muhaiminul Islam Akash, Saffia Ouali, Ethan Liu, Cong Wang

Currently, dexterous humanoid robot hands are widely considered the final hardware bottleneck that hampers generalist robots from physically assisting people at home and work. As conventional tendon-driven designs suffer from high cost, demanding maintenance, poor reliability, and short durability, alternative linkage-driven designs have increasingly gained attention. Despite their potential to avoid the weaknesses of tendon-driven hands, integrating multiple degrees of actuation (DOA) in a single digit with linkage drivetrains is a challenge for design and fabrication. Only a few studies…

---

## 📅 2026-10-21

### [Fast Motion Retargeting Pipeline for Scalable Humanoid Robot Learning](https://arxiv.org/abs/2610.28470v1)

- **arXiv**: `2610.28470v1`  |  **提交日期**: 2026-10-20
- **作者**: Daniel Marew, Sangjun Park, Nisal Perera, Donghyun Kim

While large-scale human motion capture datasets provide a rich source of demonstrations for humanoid robot learning, retargeting the diverse motions to different humanoid robots remains a nontrivial challenge. Existing kinodynamic trajectory optimization pipelines are computationally expensive and often require manual adjustments per motion. We present FRDV (Fast Retargeting with Dynamics Validation), a scalable framework consisting of rapid constrained kinematic retargeting and an additional dynamics validation pipeline. Its kinematic stage integrates a custom Sequential Quadratic…

---

### [Plausible Future, Wrong Choice: Steering World-Action Models toward Intended Future](https://arxiv.org/abs/2610.28431v1)

- **arXiv**: `2610.28431v1`  |  **提交日期**: 2026-10-20
- **作者**: Zhuohao Li, Jiawei He, Yuxuan Yan, Lang Zhou, Yinghao Li, Yanrui Li et al.

World-Action Models (WAMs) have emerged as a promising paradigm for embodied generalist policies by jointly modeling future world evolution and robot actions across diverse manipulation tasks. However, representing diverse futures is only the first step: a capable WAM must also generate futures that match the requirements of the current task and execution progress. In long-horizon manipulation where similar observation-action segments occur across different tasks and stages, existing approaches may generate locally plausible yet misdirected rollouts to drift toward wrong task stage, i.e., a…

---

### [EchoNav: Evidential BEV Completion from Historical Observations for Visual Navigation](https://arxiv.org/abs/2610.27616v1)

- **arXiv**: `2610.27616v1`  |  **提交日期**: 2026-10-20
- **作者**: Diwen Liu, Yiyang Shao, Borui Wang, Chi Zhang, Yunhui Liu

Visual navigation in cluttered environments requires robots to recover previously observed structure and infer obstacles and free space that remain occluded. We present a framework that combines temporal aggregation and occupancy completion in an evidential bird's-eye-view (BEV) representation predicted from short RGB sequences. A decoder adapts frozen VGGT-Omega features and combines historical residual proposals using cellwise weights and a learned no-update option. The BEV predictor produces a local map in the latest ego frame without depth or camera-pose inputs or explicit geometric…

---

### [Visual Task Modeling and Automated Planning for Humanoid Robots in Education of Individuals with Autism Spectrum Disorder](https://arxiv.org/abs/2610.27162v1)

- **arXiv**: `2610.27162v1`  |  **提交日期**: 2026-10-19
- **作者**: Lada Kudláčková

In robot-assisted education, a robot must understand how to complete a task in order to effectively guide a student through it. We present a novel method that enables a semi-autonomous, camera-equipped robot to recognise the task goal and plan actions to achieve it. Our work focuses on Shoebox Tasks, an activity commonly used in the education of individuals with Autism Spectrum Disorder (ASD). These tasks are designed so that the goal can be inferred directly from their visual structure. We have developed a solver that uses a vision-based Large Language Model to convert photos of a Shoebox…

---

## 📅 2026-10-20

### [Bio-inspired Thrust-Assisted Trotting on a legged-Aerial Robot via Real-Time QP-MPC](https://arxiv.org/abs/2610.26810v1)

- **arXiv**: `2610.26810v1`  |  **提交日期**: 2026-10-19
- **作者**: Shreyansh Pitroda, Eric Sihite, Alireza Ramezani, Morteza Gharib

This paper presents the hardware implementation of a quadratic program-based controller on Harpy: thruster-assisted bipedal robot to perform thruster-assisted trotting. This is inspired by wing-assisted locomotion observed in birds such as the chukar partridge, which employ thrust vectoring to manipulate the ground reaction force. The proposed controller formulates the thruster-assisted spring-loaded inverted pendulum dynamics as a condensed QP-based model predictive control problem, enabling simultaneous regulation of ground contact force and active thrust vectoring at 500 Hz. A decoupled…

---

### [HAF-VLA: Hierarchical Action Flow Framework for Humanoid Vision-Language-Action Control](https://arxiv.org/abs/2610.26584v1)

- **arXiv**: `2610.26584v1`  |  **提交日期**: 2026-10-19
- **作者**: Langzhe Gu, Chengkai Hou, Meng Li, Xinhua Wang, Xinyuan Lv, Shuanghao Bai et al.

Humanoid robots hold great promise as general-purpose agents in human-centered environments, yet adapting generalist vision-language-action (VLA) policies to real-world humanoid loco-manipulation remains challenging. Unlike fixed-base or wheeled manipulators, humanoids must coordinate locomotion, posture, gaze, and dual-arm manipulation over a high-dimensional whole-body action space, where inaccurate base or waist motions can easily induce unstable and aggressive upper-body compensation. We propose HAF-VLA, a hierarchical action-flow framework for humanoid VLA control. Built upon a…

---

### [RoboMMT: Learning Stable Tracking of Modulated Expressive and Interactive Robot Motion](https://arxiv.org/abs/2610.26414v1)

- **arXiv**: `2610.26414v1`  |  **提交日期**: 2026-10-19
- **作者**: Till Hielscher, Kai O. Arras

Expressive robot motion can improve naturalness, effectiveness, and perceived likability in human-robot interaction. When deployed on dynamically unstable platforms, however, reactive execution of expressive body motion may bring the robot to its stability limits, especially when expressivity is decoupled from physical control. In this paper, we present RoboMMT (Robot Modulated Motion Tracking), a modular control architecture that couples parameterized expressive motion synthesis, physics-based character control, and reactive adaptation to spatial interaction goals. Our approach trains a…

---

### [Data-Efficient Learning from Demonstration for Humanoid Robots via Feature-Level Perception and Prompt-Based Object Detection](https://arxiv.org/abs/2610.26170v1)

- **arXiv**: `2610.26170v1`  |  **提交日期**: 2026-10-19
- **作者**: Keyhan Rayati, AliReza Beigy, Anoosheh Saadati, Pourya Shahverdi, Mehdi Tale Masouleh, Ahmad Kalhor et al.

Learning from Demonstration (LfD) allows robots to learn new skills from human examples; however, many vision-based methods require large datasets and resource-intensive end-to-end training. This paper introduces a data-efficient LfD framework for humanoid robots that learns manipulation skills from compact, task-specific features instead of raw images. The proposed approach integrates layered visual preprocessing, Kinect-based human joint estimation, prompt-based object detection, and depth information to extract human motion features and three-dimensional object locations from demonstration…

---

### [SWAP: Test-Time Steerable Humanoid Whole-Body Collision Avoidance](https://arxiv.org/abs/2610.25711v1)

- **arXiv**: `2610.25711v1`  |  **提交日期**: 2026-10-19
- **作者**: Zeji Yi, Guanqi He, Xiaofeng Guo, Guannan Qu, Pieter Abbeel, Yan Duan et al.

Humanoid robots operating in human-centric environments must coordinate the entire body to traverse tight, cluttered spaces while maintaining balance. Existing methods often struggle to jointly consider dynamic stability and collision avoidance from high-dimensional perceptual inputs. Moreover, for humanoids, safe behavior is inherently multimodal: the same obstacle may admit multiple valid traversals, which is difficult to represent with a single deterministic policy. To address these challenges, we propose SWAP (Steerable Whole-body Avoidance Policy), a hierarchical framework that separates…

---

### [Validation of Human Motor Development Scales with Humanoid Robots](https://arxiv.org/abs/2610.25701v1)

- **arXiv**: `2610.25701v1`  |  **提交日期**: 2026-10-19
- **作者**: Fanxing Meng, Jing Xiao

We investigate how humanoid robots can learn a series of motor skills defined by human infant motor development scales, and we evaluate which scales are comprehensive enough to serve as self-contained guides for developing gross motor skills up to standing and walking. We represent each motor development scale as a developmental graph that guides the training of a humanoid robot. We then apply this graph within a reinforcement learning framework so that the robot learns skills following the natural phases of human motor development described by the scale. Our work demonstrates that graphs…

---

### [Humanoid SRL: Augmenting Humanoids with Supernumerary Limbs for Coordinated Loco-Manipulation](https://arxiv.org/abs/2610.25628v1)

- **arXiv**: `2610.25628v1`  |  **提交日期**: 2026-10-19
- **作者**: Fukang Liu, Feiyang Wu, Paul Barsa, Jaehwi Jang, Akshat Jain, Zhigen Zhao et al.

Humanoid robots are envisioned to perform diverse human-level tasks through their anthropomorphic morphology. Their dual-arm configuration enables a broad range of everyday actions. Yet, as in humans, this morphology can constrain loco-manipulation when both arms are occupied or additional contacts are required beyond their reach. Supernumerary robotic limbs (SRLs) offer a way to extend these capabilities, but their integration requires the added limb to be coordinated with whole-body motion and balance. In this study, we develop and integrate a supernumerary arm into a humanoid platform to…

---

### [Vision as Proprioception: Estimating Humanoid Robot Pose from Video](https://arxiv.org/abs/2610.25288v1)

- **arXiv**: `2610.25288v1`  |  **提交日期**: 2026-10-18
- **作者**: Jiaxi Jiang, Matthias Heyrman, René Zurbrügg, Marco Hutter, Christian Holz

Estimating a humanoid robot's internal state from video has a wide range of real-world applications but remains unexplored. During interactions with a robot, its onboard state information may be unavailable due to privacy, ownership, or communication constraints. Meanwhile, online and AI-generated robot videos provide rich sources of data but typically lack corresponding joint configurations, limiting their direct use in robot learning. To address these issues, we present HumanoidPose, a new framework that treats vision as proprioception to recover full-body joint configurations in world…

---

### [SocialCoAct: Enabling and Benchmarking Egocentric Social Co-Action for VLM-Based Humanoid Robots](https://arxiv.org/abs/2610.24559v1)

- **arXiv**: `2610.24559v1`  |  **提交日期**: 2026-10-17
- **作者**: Jiancong Ma, Kun Li, Jin Jiang, Shengcai Liao

Enabling humanoid robots to participate effectively in social interactions is important for their integration into human-centered environments. Existing methods, however, typically map pre-generated speech directly to continuous motion trajectories but have limited awareness of complex social environments and lack explicit high-level semantic action planning. We introduce SocialCoAct, a unified agent-centered framework for VLM-based egocentric social co-action. We formulate egocentric social co-action as an end-to-end agent task and develop SocialCoAct-Agent, which transforms egocentric…

---

## 📅 2026-10-19

### [CoEvolve: Self-Evolving Code Policies from Skills to Strategies for Humanoid Robots](https://arxiv.org/abs/2610.23288v1)

- **arXiv**: `2610.23288v1`  |  **提交日期**: 2026-10-16
- **作者**: Zicheng Liu, Haochen Wu, Jiawei He, Suyun Zhao, Huan Yang, Cheng Chi et al.

Recent advances in Vision-Language-Action (VLA) models and World Action Models (WAMs) have expanded the manipulation and whole body capabilities of individual robots. Yet a single robot remains limited by its embodiment, and many real world tasks require capabilities that can only emerge through cooperation. Existing multi robot frameworks largely emphasize task decomposition, allocation, and replanning, while providing limited support for adapting executable coordination when physical execution deviates from the intended behavior. We present CoEvolve, a framework that represents team…

---

## 📅 2026-10-16

### [Inertially Significant Humanoid Teleoperation via Whole Body Model Predictive Control and Online Parameter Estimation](https://arxiv.org/abs/2610.22176v1)

- **arXiv**: `2610.22176v1`  |  **提交日期**: 2026-10-15
- **作者**: James Foster, Beomyeong Park, Luigi Penco, Robert Griffin

The effective deployment of humanoid robots in practical tasks of interest will require a capability of sensing and adapting to variations in inertial parameters, as occurs during heavy tool use or when carrying significant payload. Such payloads constitute a significant proportion of the combined payload-robot system, the effects of which cannot be ignored by delegating to feedback control. This paper showcases a general solution to this problem by integrating a whole body model predictive controller (WB-MPC) with an extended Kalman filter (EKF) for online estimation of fully physically…

---

### [Compliant GMT: Making General Motion Tracking Compliant via Residual Reference Adaptation](https://arxiv.org/abs/2610.22119v1)

- **arXiv**: `2610.22119v1`  |  **提交日期**: 2026-10-15
- **作者**: Venki Parsuram, Michelle Wang, Jin-Hyuk Hong, Pulkit Agrawal

We propose Compliant GMT (C-GMT), a modular framework for full-body compliant responses in general motion tracking. As humanoid robots move into real world deployment, they not only need to perform any motion but also respond safely and robustly to interaction forces. Existing general motion tracking policies can imitate diverse motions but are trained to be stiff, leading to unexpected and unsafe behaviors under disturbance. Prior work in compliant humanoid control trades off compliance and generality. There exist examples of full-body compliant responses, but these are heavily curated to…

---

### [TRACE: Typed Reference-Aware Conversational Editing for Humanoid Motion Diffusion](https://arxiv.org/abs/2610.21515v1)

- **arXiv**: `2610.21515v1`  |  **提交日期**: 2026-10-15
- **作者**: Zejian Kang, Yifu Luo, Boyang Shen, Jingxuan Li, Zekai Chen, Zekun Shi et al.

Language-conditioned humanoid motion generation enables users to create and refine robot movements through natural language. The central challenge is to connect an underspecified request to concrete motion structure that can subsequently be revised relative to an accepted reference. We present TRACE, a generation and editing framework for the Unitree G1 humanoid robot built around typed, measurable kinematic quantities. Our insight is to ground generation conditions in paired training motions and editing goals in the current motion. A language model learns to predict support, root, and hand…

---

## 📅 2026-10-15

### [Learning Navigation from Multimodal Demonstrations with Geometric Candidate Modes](https://arxiv.org/abs/2610.20241v1)

- **arXiv**: `2610.20241v1`  |  **提交日期**: 2026-10-14
- **作者**: Chengyang Peng, Zhihao Zhang, Upama Pant, Yiming Wang, Keith A. Redmill, Ayonga Hereid

Offline navigation demonstrations are multimodal, because one observation often allows several valid actions, such as passing an obstacle on either side. Behavior cloning averages these actions, potentially leading to unsafe routes. Multimodal policies must discover the alternatives from the data, but similar states can lead to different routes whose current actions overlap. In navigation, the alternatives have a geometric cause and can be computed from one observation. We propose a hierarchical neural-network policy that computes candidate modes from local geometry and learns from…

---

### [Eye, Robot: Learning Expressive Gaze Dynamics via a VLM-Guided Transformer-VAE](https://arxiv.org/abs/2610.19635v1)

- **arXiv**: `2610.19635v1`  |  **提交日期**: 2026-10-14
- **作者**: Yuhang Hu, Junlin Lyu, Yuan Fang, Xiaoying Shen, Lechen Zhang, Jiong Lin et al.

Gaze coordinates attention in human interaction through coupled eye, head, and eyelid motion. A humanoid robot must choose where to look while generating a suitable movement toward that target; fixed tracking rules alone do not model the temporal structure of human gaze. We separate these tasks with an asynchronous vision-language model that selects a scene referent, a reactive perception module that maintains fixation, and a Realistic Gaze Transformer (RGT) that generates target-conditioned motion. RGT is a Transformer-VAE trained on markerless human recordings retargeted to the robot's…

---

### [Beyond Kinematic Tracking: Preserving Expressive Characteristics in Humanoid Whole-Body Control](https://arxiv.org/abs/2610.19393v1)

- **arXiv**: `2610.19393v1`  |  **提交日期**: 2026-10-14
- **作者**: Lingfan Bao, Hanshang Zhu, Yan Pan, Jincheng Wang, Jingyang Yu, Tianhu Peng et al.

Whole-body control plays a crucial role in enabling humanoid robots to execute expressive motions. Faithful execution requires preserving both the intended action and its expressive characteristics. Existing whole-body trackers typically balance joint and keypoint tracking with physical stability across diverse motions, but these objectives do not necessarily prioritize the expressive characteristics of each action. Our analysis shows that lower average positional tracking error does not guarantee better preservation of dynamic and postural motion characteristics. To address this gap, we…

---

## 📅 2026-10-14

### [LiDAR-based Humanoid Navigation in Dynamic, Non-Convex Environments via Spatio-Temporal Safe Corridors](https://arxiv.org/abs/2610.17232v1)

- **arXiv**: `2610.17232v1`  |  **提交日期**: 2026-10-12
- **作者**: Shubham S. Kumbhar, Panagiotis Artemiadis

Navigating humanoid robots through dynamic, non-convex environments requires tightly coupling onboard perception with footstep planning and dynamic locomotion control. Existing methods frequently discard complex free space through simplified convex obstacle bounds and fail to account for real-time dynamic occupancy predictions. This paper presents a real-time framework for humanoid navigation that directly constructs spatio-temporal safe corridors from LiDAR-based particle representations and couples them with Linear Inverted Pendulum (LIP)-based planning and Whole Body Control (WBC) to…

---

### [Design and Analysis of a Nonlinear Parallel Mechanism Coupling for Dynamic Humanoid Legs](https://arxiv.org/abs/2610.16604v1)

- **arXiv**: `2610.16604v1`  |  **提交日期**: 2026-10-12
- **作者**: Rohit Kumar, Heiner Peters, Felix Wiebe, Franek Stark, Janne Janzen, Dennis Mronga et al.

Humanoids increasingly demand lightweight leg mechanisms for agile, dynamic, and energy-efficient locomotion. Reducing distal inertia through proximal actuation has thus become a common design goal. Yet, compact transmissions that preserve torque capability and efficient force transmission remain hard to achieve. This paper presents a novel series-parallel leg design combining a knee parallel mechanism, an ankle parallel mechanism, and a nonlinear knee-ankle coupling where all actuators placed closer to the hip. As the knee flexes, the coupling passively assists ankle dorsiflexion for foot…

---

### [Geometry-Aware Predictive Control for Walk-to-Run Bipedal Obstacle Crossing](https://arxiv.org/abs/2610.15735v1)

- **arXiv**: `2610.15735v1`  |  **提交日期**: 2026-10-11
- **作者**: Aashish Sahu, R. Prasanth Kumar

This paper presents a geometry-aware predictive control framework for bipedal obstacle crossing across walking and running regimes. The proposed approach integrates a phase-structured trajectory generator with a constrained model predictive control (MPC) tracking layer to generate coordinated pelvis and swing-foot motions during obstacle traversal. The crossing process is represented through five interpretable phases: pre-crossing, leading-leg clearance, straddle, trailing-leg clearance, and recovery. Within this structure, swing-foot elevation is adapted as a function of obstacle height,…

---

### [Embodiment-Aware Inference-Time Search for Human Reaction Selection in Humanoid Retargeting](https://arxiv.org/abs/2610.15274v1)

- **arXiv**: `2610.15274v1`  |  **提交日期**: 2026-10-11
- **作者**: Yongpeng Cao, Masahiro Hirano, Yuji Yamakawa

Training humanoid robots to learn human behaviors requires expensive data collection, and human-robot interaction data can be even more difficult and costly to collect. Training a specialized reaction model for each humanoid embodiment can also be time-consuming and resource-intensive. Human-to-humanoid motion retargeting provides a more scalable alternative, allowing human-human reaction data to serve as a common motion representation for different humanoid embodiments. However, due to morphological and kinematic differences between humans and humanoid robots, a reaction preferred in human…

---

## 📅 2026-10-12

### [ATHLETE: Learning Reactive Humanoid Tennis via Trajectory-Guided Motion Matching](https://arxiv.org/abs/2610.13572v1)

- **arXiv**: `2610.13572v1`  |  **提交日期**: 2026-10-09
- **作者**: Zhihao Tian, Zifan Wang, Enzheng Zhu, Xun Yang, Jialong Qin, Mengbo Wang et al.

Humanoid tennis requires reactive whole-body coordination under rapidly changing ball dynamics, yet collecting task-specific motion-capture demonstrations that cover diverse approach states, contact locations, and timing conditions is costly. Inspired by how humans acquire new skills by combining reusable motor experience with task-specific demonstrations, we present ATHLETE, a framework for learning reactive humanoid tennis from generic locomotion data and ordinary tennis videos. ATHLETE combines LAFAN1 locomotion with video-derived striking motions and uses Trajectory-Guided Motion Matching…

---

### [PATACON: GPU-Parallel Tangent-Bundle RRT-Connect for Constrained Motion Planning](https://arxiv.org/abs/2610.13195v1)

- **arXiv**: `2610.13195v1`  |  **提交日期**: 2026-10-09
- **作者**: Gahyun Oh, Junho An, Suhyun Jeon, Suhan Park

Fast whole-body motion planning enables continuous replanning for humanoid robots in dynamic environments while satisfying collision avoidance and kinematic constraints. However, constrained motion planning incurs substantial computational cost due to repeated constraint projection in addition to collision checking and nearest-neighbor search. Recently, GPU-based massively parallel planners have been proposed to reduce computational cost. Nevertheless, these planners still steer in the ambient configuration space, so projecting candidates that deviate from the manifold remains a significant…

---

### [Adaptive Whole-Body MPC with Optimal Posture Planning for Humanoid Robots under Unknown Payloads](https://arxiv.org/abs/2610.12972v1)

- **arXiv**: `2610.12972v1`  |  **提交日期**: 2026-10-09
- **作者**: Manh Cuong Nguyen, Duc Cuong Vu, Viet Anh Vu, Duc Tuan Pham, Toan Nguyen, Minh Hiep Phung et al.

Humanoid robots performing lifting and material-handling tasks must maintain balance despite unknown and varying payloads. However, payload uncertainty significantly affects whole-body dynamics and may destabilize conventional controllers. We propose an adaptive whole-body control architecture that integrates three components: (i) a centroidal model predictive controller (MPC) that generates dynamically feasible reference motions, (ii) an adaptive fuzzy balance controller that compensates for payload-induced model mismatch by generating corrective torques distributed across the supporting-leg…

---

## 📅 2026-10-09

### [Humanoid World Action Model With Joint State--Action Generation](https://arxiv.org/abs/2610.12026v1)

- **arXiv**: `2610.12026v1`  |  **提交日期**: 2026-10-08
- **作者**: Yan Yang, Jikun Rong, Minzhao Zhu, Zheyi Zhao, Qirui Hu, Zihan Lan et al.

Humanoid robots are a promising platform for general-purpose manipulation. Recent Vision-Language-Action (VLA) policies learn actions directly from multimodal observations, while World Action Models (WAMs) further incorporate future visual prediction to improve action generation. However, in hierarchical humanoid systems, VLA and WAM policies output reference actions that are subsequently realized through whole-body control, robot dynamics, balance, and contact. This hierarchy creates an action--execution gap: the reference produced by the policy can differ from the motion realized by the…

---

### [DAMP: Humanoid Locomotion via Denoised Belief Learning and Adversarial Motion Priors](https://arxiv.org/abs/2610.11505v1)

- **arXiv**: `2610.11505v1`  |  **提交日期**: 2026-10-08
- **作者**: Puying Shen, Wenhao Cui, Huaxing Huang, Bangyu Qin, Shengtao Li, Ziyang Dong et al.

Humanoid robots possess the structural capability to traverse complex terrains. However, achieving stable t raversal without relying on perceived information remains challenging, particularly in complex environments. This paper introduces DAMP, a reinforcement learning framework aimed at achieving robust and naturalistic humanoid locomotion over challenging terrains, with the assumption that no perceived information is available. The framework leverages recurrent neural networks to capture temporal dependencies and implicitly infer privileged and other task-relevant latent information. By…

---

### [Being-M0.7: A Latent World-Action Model for Humanoid Robots](https://arxiv.org/abs/2610.11283v1)

- **arXiv**: `2610.11283v1`  |  **提交日期**: 2026-10-08
- **作者**: Junpeng Yue, Boyuan Li, Yuxuan Wang, Zepeng Wang, Yuhui Fu, Feiyang Xie et al.

Humanoid loco-manipulation requires coordinated locomotion and manipulation informed by future scene evolution and whole-body motion, yet learning these capabilities is constrained by scarce robot demonstrations. Human video and motion datasets offer scalable supervision, but many contain only video or motion rather than paired video-motion data. Moreover, human motion does not directly specify executable robot actions. We present Being-M0.7, a latent world-action model that transfers visual-motion priors learned from mixed-modality human data to humanoid control through pre-training, robot…

---

### [TAPNAV: Humanoid Navigation through Tactile Active Perception](https://arxiv.org/abs/2610.10748v1)

- **arXiv**: `2610.10748v1`  |  **提交日期**: 2026-10-07
- **作者**: Huaze Liu, Zhenyu Wu, Jaehwi Jang, Junjie Sheng, Andrew Collins, Aaron Xie et al.

Navigation in vision-denied environments is challenging for humanoid robots because proprioceptive odometry drifts and localization uncertainty accumulates rapidly. We present TAPNAV, a tactile active-perception framework that enables humanoid navigation toward a goal by actively probing surrounding structures without relying on vision. TAPNAV maintains a pose belief from odometry, IMU, and tactile contact observations, and couples uncertainty-aware global route planning with information-gain-driven local probing. The global planner searches for routes that keep predicted localization…

---

## 📅 2026-10-08

### [HuMBLE: Human Motion-Driven Behavior Learning for Embodied Locomotion](https://arxiv.org/abs/2610.10489v1)

- **arXiv**: `2610.10489v1`  |  **提交日期**: 2026-10-07
- **作者**: Mike Zhang, Dongho Kang, Kevin Bergamin, Nicola Burger, Robin Deits, Jonathan Foster et al.

Despite recent advances in humanoid locomotion, controllers optimized for command tracking and robustness tend to produce mechanical gaits, whereas controllers tied to human motion data often fail to generalize to commands outside the data distribution. This work introduces a learning framework that balances these competing objectives to synthesize real-time steerable, robust, and biomimetic locomotion policies from human data. Using an in-house curated locomotion dataset covering diverse speeds and directions, we first learn a natural locomotion prior policy through a teacher-student…

---

### [Workhorse: Learning Robust Whole-Body Humanoid Loco-Manipulation from Human Data](https://arxiv.org/abs/2610.09117v1)

- **arXiv**: `2610.09117v1`  |  **提交日期**: 2026-10-06
- **作者**: Songbo Hu, Qiayuan Liao, Yufeng Chi, Kevin Zakka, Yakun Sophia Shao, Pieter Abbeel et al.

Humanoid robots still struggle to plan contact-rich whole-body manipulation from egocentric RGB and proprioception. Workhorse learns such manipulation from robot-free human demonstrations. A visual planner predicts five-link targets: the poses of the torso, both wrists, and both feet. A reinforcement-learning whole-body tracker follows them on the robot. Both policies train separately on the same recorded human poses, without retargeting. We augment the training data of each policy to imitate the errors that the other makes at deployment. On a real Unitree G1, Workhorse sorts boxes with its…

---

## 📅 2026-10-07

### [QF3: Fast Flow RL with Filtered Q-Gradients](https://arxiv.org/abs/2610.08789v1)

- **arXiv**: `2610.08789v1`  |  **提交日期**: 2026-10-06
- **作者**: Chung Min Kim, Brent Yi, David McAllister, Hongsuk Choi, Himanshu Gaurav Singh, Jinkun Cao et al.

Flow policies have become a standard policy class for learning robot behaviors from demonstrations, but reinforcement learning is still critical for improving pre-trained flow policies or learning them from scratch through interaction. We introduce QF3 (Fast Flow RL with Filtered Q-Gradients), an online off-policy RL algorithm that trains a flow policy with flow matching plus the critic's action gradient, backpropagated through a one-step prediction of the flow's output. To keep updates where the critic and this prediction are reliable, QF3 applies the critic gradient only to action…

---

### [PhoneBot: A Low-Cost Open Humanoid Robot Platform Reusing Smartphones](https://arxiv.org/abs/2610.08737v1)

- **arXiv**: `2610.08737v1`  |  **提交日期**: 2026-10-06
- **作者**: Ruochen Hou, Quanyou Wang, Daniel Koh, Dennis W. Hong

The adoption of humanoid robots in education and research remains limited by high hardware costs, complex sensing systems, and substantial computational requirements. This paper presents PhoneBot, a low-cost, open-source humanoid robot platform that repurposes commodity smartphones as its primary sensing and computing unit. By using a smartphone's integrated inertial measurement unit (IMU), camera, wireless connectivity, and onboard processing capabilities, PhoneBot reduces hardware costs and simplifies the system architecture. The robot combines a modular lower-body structure driven by 13…

---

### [Humanoid Horizon: Extending Task Horizon in Whole-Body Loco-Manipulation via Parallel Training, Dynamic Starting, and Reward Gating](https://arxiv.org/abs/2610.08320v1)

- **arXiv**: `2610.08320v1`  |  **提交日期**: 2026-10-06
- **作者**: Haozhuo Zhang, Qiang Zhang, Jian Tang, Mingzhe Ni, Michele Caprio, Angelo Cangelosi et al.

Cluttered indoor environments, where large and heavy objects are scattered across diverse surfaces, require humanoid robots to sequentially navigate, grasp, transport, and accurately place each item at its target location within a single uninterrupted episode. This long-horizon, whole-body loco-manipulation task remains a significant challenge for current methods. Previous approaches often suffer from two main issues: easy-reward bias, where training overemphasizes early transport stages at the expense of later ones, and catastrophic forgetting, where focusing on later stages leads to a…

---

### [iGPC: Generative Motion Priors for Object-Aware Humanoid Interaction](https://arxiv.org/abs/2610.08120v1)

- **arXiv**: `2610.08120v1`  |  **提交日期**: 2026-10-06
- **作者**: Anujith Muraleedharan, Abdul Ahad Butt, Nolan Fey, Yash Prabhu, Anamika J H, Sandor Felber et al.

Humanoid robots operating in unstructured environments must combine robust whole-body control with the ability to perceive and physically interact with surrounding objects. While large-scale human motion data provides powerful priors for natural and versatile humanoid control, effectively transferring such priors to perception-driven object interaction remains challenging. To address this bottleneck, we propose a framework that extends the recently proposed Generative Pretrained Controller (GPC) from general human motion to full-body humanoid-environment interaction. First, we adapt GPC into…

---

### [Model-Based Geometry-Aware Generative Optimization for Constrained Locomotion Planning](https://arxiv.org/abs/2610.07772v1)

- **arXiv**: `2610.07772v1`  |  **提交日期**: 2026-10-06
- **作者**: Zhilin He, Xinyuan Wang, Changliu Liu

Constrained Locomotion Planning (CLP) for quadrupeds and humanoids, where robots must satisfy collision avoidance, contact consistency, kinematic feasibility, and support constraints, is challenging under high-dimensional dynamics and highly non-convex environments. Recent Model-Based Diffusion (MBD) approaches recast trajectory optimization as posterior sampling over trajectories, using known dynamics and Monte Carlo rollouts to analytically estimate the denoising score function without demonstration learning. While constrained variants further incorporate feasibility into model-based score…

---

### [MobileVISTA: Generative Data Augmentation for Pose Generalization in Mobile Manipulation](https://arxiv.org/abs/2610.07511v1)

- **arXiv**: `2610.07511v1`  |  **提交日期**: 2026-10-05
- **作者**: Suzannah Wistreich, Stephen Tian, Isabella Huang, Vitor Campagnolo Guizilini, Sergey Zakharov, Katherine Liu et al.

Mobile manipulators such as humanoid robots are increasingly deployed in dynamic, unstructured environments to perform dexterous manipulation tasks. However, end-to-end manipulation policies trained to imitate demonstration data collected from a single robot pose are brittle: even centimeter-scale deviations in robot pose at deployment can drive ego-centric observations and end-effector trajectories out of the training distribution, leading to sharp drops in performance. We introduce MobileVISTA, a data generation framework that transforms demonstrations captured at canonical poses into…

---

### [What the Elevation Map Cannot See: Semantic-Aware Locomotion and Execution-Aware Navigation for Humanoid Robot](https://arxiv.org/abs/2610.07396v1)

- **arXiv**: `2610.07396v1`  |  **提交日期**: 2026-10-05
- **作者**: Shunyu Yao, Songyang Liu, Dinghao Chen, Yuanyuan Lei, Shuai Li

Navigation for humanoid robots is critical, yet large-scale evaluation on physical hardware is often impractical due to cost and safety concerns, making simulation benchmarks essential. Existing VLN benchmarks achieve physically executable navigation, but still assume (1) all hazards are observable from elevation maps; (2) realized motions closely match desired motions. In real environments, however, fallen bottles may be ambiguous in elevation maps, while phones and water spills may be difficult to differentiate; hazard avoidance by the locomotion policy can cause the robot's actual…

---

### [R2RI: A Multi-View Event and RGB Dataset for Robot-to-Robot Interaction](https://arxiv.org/abs/2610.07117v1)

- **arXiv**: `2610.07117v1`  |  **提交日期**: 2026-10-05
- **作者**: Gabriele Magrini, Riccardo Catalini, Federico Becattini, Guido Borghi, Pietro Pala, Roberto Vezzani et al.

Understanding and modeling interactions between autonomous agents is a fundamental challenge in robotics, with broad implications for collaborative systems, social robotics, and human-robot coexistence. Although the study of robot interactions has emerged as a compelling research direction, progress has been severely hampered by the absence of large-scale benchmarks. In this paper, we introduce Robot-to-Robot Interaction (R2RI), the first dataset specifically designed to address the Robot-Robot Interaction (RRI) task. R2RI consists of different humanoid robots and realistic interactions…

---

### [BRACE: Adapting Whole-Body References for Force and Terrain Aware Humanoid Motion Tracking](https://arxiv.org/abs/2610.07052v1)

- **arXiv**: `2610.07052v1`  |  **提交日期**: 2026-10-05
- **作者**: Sudarshan Harithas, Chen Yu, Juan Borbon, Shubhankar Mondal, Winston Zha, Srinath Sridhar et al.

Whole-body tracking has become the interface through which operators drive humanoid robots, yet the references it consumes are recorded on level ground and carrying nothing, so the tracker is aware of neither the forces the robot must exchange with objects nor the terrain it must stand on. Existing controllers address one side of this gap: force-capable policies command an end-effector force but prescribe no whole-body pose, while terrain-adaptive trackers treat loads as disturbances to reject rather than wrenches to command. We present BRACE, a whole-body tracker that exerts and compensates…

---

### [Identifiable World Models from Pretrained Diffusion Representations](https://arxiv.org/abs/2610.07028v1)

- **arXiv**: `2610.07028v1`  |  **提交日期**: 2026-10-04
- **作者**: Ruchi Sandilya, Conor Liston, Logan Grosenick

Diffusion-based world models can generate and predict trajectories in high-dimensional dynamical systems, but predictive accuracy does not imply that their latent coordinates recover the underlying state variables or causal interactions. We ask whether a frozen pretrained diffusion model can be equipped with identifiable coordinates without retraining its generative backbone. We show that auxiliary-variable nonlinear ICA guarantees can be transferred to Contrastive Diffusion Alignment (ConDA), which learns only a lightweight alignment map on top of frozen diffusion latents. Under standard…

---

## 📅 2026-10-06

### [InterMimicGen: Scaling Humanoid Loco-Manipulation through Self-Evolving Motion Imitation](https://arxiv.org/abs/2610.06850v1)

- **arXiv**: `2610.06850v1`  |  **提交日期**: 2026-10-05
- **作者**: Yucheng Zhang, Sirui Xu, Jinhong Li, Liuyu Bian, Anatulya Nandi, Derek Zhang et al.

Captured human-object interactions provide rich supervision for humanoid loco-manipulation, but they are sparse, heterogeneous, and not directly executable by robots. We introduce InterMimicGen, a self-evolving motion-imitation framework in which robot motion data and a tracking policy improve each other. First, we consolidate motion-captured human-object interaction datasets and retarget them into humanoid robot references while preserving whole-body coordination and dexterous hand-object relationships. This produces a large and diverse humanoid robot reference collection for dexterous…

---

### [Talk, Render, Act: Integrating Social Gesture and Digital Face with Synchronized Speech for Conversational Humanoid Robot](https://arxiv.org/abs/2610.06153v1)

- **arXiv**: `2610.06153v1`  |  **提交日期**: 2026-10-05
- **作者**: Jin Jiang, Kun Li, Jiancong Ma, Shengcai Liao

Expressive humanoid interaction requires speech, facial animation, and body gestures to form a coherent response. However, many full-body humanoid robots produce speech and gestures without a visually expressive face, while talking-face animation and robot gesture generation are typically developed separately. We present Talk, Render, Act (TRABot), an agent-based framework comprising specialized agents for motion-atom construction, dialogue generation, motion planning, and facial animation. First, to produce natural and semantically meaningful gestures, we construct Robot-Ready Semantic…

---

### [From Social Reasoning to Embodied Interaction: An Agentic Framework for Social Robots](https://arxiv.org/abs/2610.05964v1)

- **arXiv**: `2610.05964v1`  |  **提交日期**: 2026-10-05
- **作者**: Ziyu Cheng, Yuewen Guo, Zhirui Liu, Dong Zhang, Haotao Lu, Jingyi Yu et al.

Natural face-to-face human--robot interaction requires a robot to understand an evolving social situation, decide when to engage, and express its intent through coordinated physical behavior. Yet existing approaches rarely close this loop: foundation-model agents provide increasingly capable multimodal reasoning and memory but remain largely disembodied, while expressive virtual agents do not face the physical constraints of real robots, and physical social robots typically address social reasoning and embodied expression only partially. We present ARISE, a unified framework that bridges…

---

### [Hierarchical Reinforcement Learning for Collision-Free Locomotion of an Underactuated Biped](https://arxiv.org/abs/2610.05855v1)

- **arXiv**: `2610.05855v1`  |  **提交日期**: 2026-10-05
- **作者**: Jagannath Prasad Sahoo, Saurabh Kumar, Surya Prakash S. K., Samiran Datta, Abhay Dwivedi, Amit Shukla

A bipedal robot cannot deviate from its path to avoid an obstacle without disturbing its balance, and this coupling is most severe on underactuated platforms such as the biped considered here, which has four actuated joints per leg and no hip or ankle roll. This paper presents a Hierarchical Reinforcement Learning (HRL) framework in which a High-Level (HL) policy observes the robot pose, 36 raycast proximity measurements, moving-obstacle states, and a receding-horizon local goal, and outputs a body-velocity command $(v_x, v_y, ω_{yaw})$ every ten control steps, while a velocity-conditioned…

---

### [DASH: A da Vinci Adapter for Serial-link and Humanoid Robots as an Accessible Platform for Surgical Robotics Research](https://arxiv.org/abs/2610.05792v1)

- **arXiv**: `2610.05792v1`  |  **提交日期**: 2026-10-05
- **作者**: Sara Wickenhiser, Junrong Zhou, Zekai Liang, Lizzie Peiros, Michael C. Yip

Robotic minimally invasive surgery offers well-documented clinical benefits, but the cost and infrastructure requirements of purpose-built platforms limit access in rural and lower-resourced facilities. Recent work has teleoperated general-purpose robots for laparoscopic tasks and in vivo procedures, but relied on handheld instruments coupled through passive linkages rather than native robotic actuation. Instead, we adapt da Vinci Classic and Xi instruments onto general-purpose robots that can integrate in clinical workflows. We present DASH, a da Vinci Adapter for Serial-link and Humanoid…

---

### [Virtual model control for compliant reaching under uncertainties](https://arxiv.org/abs/2610.05695v1)

- **arXiv**: `2610.05695v1`  |  **提交日期**: 2026-10-05
- **作者**: Yi Zhang, Daniel Larby, Fumiya Iida, Fulvio Forni

Virtual Model Control (VMC) is an approach to design a controller for force-controlled robots in complex uncertain environments. While this method was primarily investigated for legged robot locomotion in the past, it can be more generally applicable to other types of robotic systems. This paper investigates the VMC framework for reaching tasks in a force-controlled robotic arm. We propose six different approaches to designing virtual models in order to achieve reaching tasks in environments with obstacles and uncertainties. A force-controlled 8 degree-of-freedom humanoid robot was used to…

---

### [Real-Time Conformal-Seeded Hybrid Inverse Kinematics for Offset Redundant Manipulators](https://arxiv.org/abs/2610.04266v1)

- **arXiv**: `2610.04266v1`  |  **提交日期**: 2026-10-03
- **作者**: Duc Cuong Vu, Van Tung Nguyen, Duc Hai Nguyen, Manh Cuong Nguyen, Vu Trung Tran, Minh Nhat Vu

This paper presents a conformal-seeded hybrid strategy for solving inverse kinematics of offset, redundant 7-DoF robot arms of the humanoid class. Analytical inverse kinematics (AIK) provides closed-form solutions with very low computational cost. However, for offset kinematic structures, the exact closed-form solution is generally unavailable, and practical AIK must rely on an approximate or simplified kinematic model. In contrast, numerical inverse kinematics (NIK) can achieve high-precision solutions on the full kinematic model. However, its convergence is highly sensitive to…

---

### [Humanoid Rickshaw Pulling: Whole-Body Locomotion under Coupled Wheeled Loads](https://arxiv.org/abs/2610.04238v1)

- **arXiv**: `2610.04238v1`  |  **提交日期**: 2026-10-03
- **作者**: Yangzhi Yang, Xiansheng Lin, Zhaoming Xie, Xiaobin Xiong

Humanoid robots could transport payloads substantially heavier than themselves by pulling passive wheeled vehicles instead of carrying the load. This capability, however, creates a coupled locomotion problem: the robot must maintain persistent upper-body contact while adapting to unknown, configuration-dependent forces arising from the payload, vehicle, and terrain. We present a whole-body control framework for humanoid rickshaw pulling that tracks commanded vehicle motion while preserving balance and stable grasps under uncertain load dynamics. During training, a privileged teacher exploits…

---

## 📅 2026-10-05

### [KungfuAthleteBot: learning high-dynamic humanoid motion from video with unified robust recovery](https://arxiv.org/abs/2610.03388v1)

- **arXiv**: `2610.03388v1`  |  **提交日期**: 2026-10-02
- **作者**: Zhongxiang Lei, Lulu Cao, Xuyang Wang, Tianyi Qian, Jinyan Liu, Xuesong Li

Video is an abundant, inexpensive source of human motion data that is rich in extreme athletic behaviors. Making it usable for humanoid robots, however, is not a matter of simply retargeting a reconstructed trajectory: video-derived motion is physically inconsistent, devoid of actuation information, and says nothing about failure or recovery. We present KungfuAthleteBot (KAB), a framework that treats learning high-dynamic motion from video as the central problem and resolves each of these three failure modes in turn. (C1) We build the KungfuAthlete dataset from videos of national-level…

---

## 📅 2026-10-02

### [Toward Humanoid Robots in Construction: A Teleoperation Feasibility Study](https://arxiv.org/abs/2610.00718v1)

- **arXiv**: `2610.00718v1`  |  **提交日期**: 2026-09-30
- **作者**: Parastoo Ali Pour, David R. Martin, Chang Min Hur, Bo Zhang, Tommy Zhou, Brandon Thomas Lichter et al.

We present a teleoperation system that enables a single operator to perform construction tasks on a Unitree G1 humanoid, combining extended reality (XR) based upper body control with pedal-based locomotion to enable simultaneous manipulation and locomotion. Motivated by persistent labor shortages, hazardous working conditions, and challenges in humanoid autonomy, we investigate teleoperation as a practical near-term approach for reducing physical strain on workers while generating high quality demonstration data. We evaluate the system on two representative construction tasks drawn from O*NET…

---

## 📅 2026-10-01

### [StreamRig: Exploiting Intra-Rig Geometry for Streaming Multi-Camera Odometry](https://arxiv.org/abs/2609.40244v1)

- **arXiv**: `2609.40244v1`  |  **提交日期**: 2026-09-30
- **作者**: Yufei Wei, Shuhao Ye, Qi Wang, Xin Zheng, Qing Huang, Rong Xiong et al.

Mobile robots and vehicles carry synchronized multi-camera rigs, yet many streaming 3D foundation models are designed for monocular input, leaving efficient use of rig geometry a challenge. We present StreamRig, a freeze-and-stream framework that builds causal streaming odometry for calibrated rigs on a frozen multi-view 3D foundation model. The frozen front-end jointly perceives the synchronized views using rig calibration. A Rig-Resampler compresses their features, a CausalBridge applies causal attention with a key-value cache, and a lightweight head regresses rig poses. A periodic…

---

### [ECHO-G: Embodied Co-speech Humanoid mOtion Generation](https://arxiv.org/abs/2609.39575v1)

- **arXiv**: `2609.39575v1`  |  **提交日期**: 2026-09-30
- **作者**: Yizhao Li, Pusen Gao, Ming Wang, Shaojie Shen, Shuo Yang, Hao Xu

Generating full-body co-speech motion for humanoid robots requires coordinating speech prosody, linguistic content, and embodiment-specific motion. To this end, we present ECHO-G, a framework jointly conditioned on speech audio and timed transcripts. Its Speech-Grounded Diffusion Transformer (SGDiT) combines frame-aligned acoustic features with token-level linguistic context, preserving their distinct granularities. Trained with rectified flow matching, it models one-to-many utterance-motion relationships directly in robot space. To support training and evaluation, we introduce a…

---

### [IronMind: Scaling Humanoid Dexterous Manipulation via Camera-Space Ego-Centric Pretraining](https://arxiv.org/abs/2609.39403v1)

- **arXiv**: `2609.39403v1`  |  **提交日期**: 2026-09-30
- **作者**: Huimin Pan, Yufan Ren, Kunpeng Song, Siyang Wang, Xiwen Zhang, Xiaoyun Hu et al.

Egocentric human video offers a scalable data source for dexterous manipulation, yet using it to train humanoid robots presents two challenges: (1) an embodiment gap, as human hands differ structurally from robot end-effectors and low-cost egocentric recordings lack the torso kinematics required by conventional retargeting; and (2) heterogeneous data quality, including noisy hand-pose tracking and weakly aligned text annotations. We introduce IronMind, a vision-language-action (VLA) model that uses egocentric human video and heterogeneous robot data to pretrain policies for humanoid dexterous…

---

### [RoboAssist: Interactive Human-Humanoid Planning for Long-Horizon Surgical Assistance](https://arxiv.org/abs/2609.39384v1)

- **arXiv**: `2609.39384v1`  |  **提交日期**: 2026-09-30
- **作者**: Jingwei Jia, Keyu Zhou, Jiewei Wang, Peisen Xu, Xingyuan Zhou, Liang Wang et al.

Long-horizon surgical assistance requires humanoid robots to coordinate with evolving human activities while maintaining safety across planning and execution. We present RoboAssist, an agent-based framework for interactive human-humanoid planning that integrates workflow reasoning, task coordination, and cross-layer safety. At its core is an asymmetric dual-track representation that separates partially observed human process states from executable robot task sequences. By updating human-process estimates, scene context, and task dependencies online, RoboAssist revalidates the remaining task…

---

### [NEXUS: Perceptive Whole-Body Control for Terrain-Adaptive Teleoperation](https://arxiv.org/abs/2609.39000v1)

- **arXiv**: `2609.39000v1`  |  **提交日期**: 2026-09-30
- **作者**: Xiangyu Miao, Junsong Wu, Jiyuan Shi, Weiji Xie, Jinrui Han, Xingyi Wang et al.

Whole-body teleoperation requires a humanoid robot to reproduce a human operator's behavior even when their terrains differ. This demands that the robot perceive local terrain and adapt its posture and contacts accordingly, rather than copy the operator's motion frame by frame. However, paired motion data linking the same behaviors across flat ground and different terrains remain scarce, limiting supervision for learning terrain-adaptive control. To enable whole-body teleoperation across mismatched terrains, we introduce NEXUS, a perceptive whole-body control framework that combines human…

---

### [Dense Temporal Motion Retargeting for Legged Robots](https://arxiv.org/abs/2609.38617v1)

- **arXiv**: `2609.38617v1`  |  **提交日期**: 2026-09-29
- **作者**: Jaeryeong Kim, Taerim Yoon, Jin Cheng, Sungjoon Choi, Stelian Coros

Legged robots can learn expressive whole-body skills from the motions of humans and animals. Due to the morphology gap between the source and the robot, however, the motion must be tailored to the dynamic properties of the robot. In particular, dynamic motions such as a jump require careful adjustment, since their timing and control are interdependent. We propose dense temporal motion retargeting (DTMR), which jointly optimizes timing and control within a single optimization, where dense means that the timing is adjusted for every control step. This dense formulation enables DTMR to deform…

---

### [GestAdapt: Workspace-Conditioned Co-Speech Gesture Generation for Humanoid Robots](https://arxiv.org/abs/2609.38400v1)

- **arXiv**: `2609.38400v1`  |  **提交日期**: 2026-09-29
- **作者**: Bosong Ding, Xianglin Zhang, Miao Xin, Murat Kirtay, Giacomo Spigler

Co-speech gestures for robots must adapt not only to speech and embodiment, but also to the workspace available for performing the motion. Since the same speech can be accompanied by different gestures, a robot can respond to workspace constraints, e.g., gestures for speech next to a wall. In these scenarios, the robot should gesture in a suitable motion rather than simply correcting an unconstrained one. To achieve this goal, we present GestAdapt, a workspace-conditioned framework that conditions co-speech gesture generation on a prescribed wrist workspace. The GestAdapt framework learns…

---

## 📅 2026-09-30

### [Learning Expressive and Compositional Motion Representation via Spectral Skills](https://arxiv.org/abs/2609.37677v1)

- **arXiv**: `2609.37677v1`  |  **提交日期**: 2026-09-29
- **作者**: Feiyang Wu, Chenxiao Gao, Chen Yang, Ye Zhao, Bo Dai, Anqi Wu

Robotic foundation models offer a promising path toward general-purpose humanoid robot control, often through hierarchical architectures. However, their effectiveness depends on the command interface between the planner and the controller, which must support accurate execution while remaining easy to predict, and ideally allow new behaviors to be composed from prior ones. In this work, we introduce spectral skills, a latent representation of this interface that meets these requirements through predictive representation learning. By design, spectral skills compactly encode short motion…

---

### [OTRetarget: Joint Robot and Object Motion Retargeting via Optimal Transport](https://arxiv.org/abs/2609.36602v1)

- **arXiv**: `2609.36602v1`  |  **提交日期**: 2026-09-29
- **作者**: Guillaume Besset, Erwann Carn, Timothée Carecchio, Valentin Tordjman-Levavasseur, Fabian Schramm, Yann de Mont-Marin et al.

Transferring human motion to humanoid robots requires adapting the demonstrated motion to the robot morphology while preserving interactions with the environment. This is particularly challenging for loco-manipulation tasks, where contacts with the ground and manipulated objects must remain consistent despite differences in body proportions. Yet, skeletal motion alone does not fully describe these interactions, and fixing object trajectories limits the adaptation to a new embodiment. In this paper, we introduce OTR ETARGET, a unified approach to jointly retarget robot and multi-object motion…

---

### [A robust single-sensing-element tactile sensor for concurrent pressure and tackiness detection with real-time signal decoupling capability](https://arxiv.org/abs/2609.36558v1)

- **arXiv**: `2609.36558v1`  |  **提交日期**: 2026-09-29
- **作者**: Ying Yang, Mingwei Gu, Jia-Sen Xie, Xingyu Ma, Yan-Na Lu, Lin Zheng et al.

Integrating tackiness sensation into the artificial skin of humanoid robots significantly enhances their cognitive and operational capabilities. However existing tactile sensors face challenges in decoupling of the multimodal signal and stability. Here we present a surface-soft tactile sensor that incorporates a Hall effect sensor and a soft magnetic composite within a robust elastic framework. The sensor surface indents under pressure and bulges prominently when retracted from sticky surfaces dynamically altering the Hall sensor-magnet distance. This generates whole-process-traceable and…

---

### [Passive-Dynamic-Walking-Inspired Dynamics Guidance for Energy-Efficient Humanoid Locomotion](https://arxiv.org/abs/2609.35935v1)

- **arXiv**: `2609.35935v1`  |  **提交日期**: 2026-09-28
- **作者**: Hyeonjin Choi, Joongheon Kim, Daekyum Kim

Learning energy-efficient humanoid locomotion requires discovering mechanically economical gait coordination, not merely reducing actuator effort. Reinforcement learning promotes efficiency through effort-related reward penalties, which guide the step-to-step mechanics of walking only indirectly. This article proposes a framework inspired by passive dynamic walking (PDW) that temporarily creates slope-equivalent conditions favorable to economical gait discovery and removes all PDW-specific guidance before nominal-dynamics optimization. During early training, a tilted-gravity field assists…

---

## 📅 2026-09-29

### [HOI-Retarget: Contact-Centric Retargeting for Human-Object Interaction](https://arxiv.org/abs/2609.34674v1)

- **arXiv**: `2609.34674v1`  |  **提交日期**: 2026-09-28
- **作者**: Jihwan Shin, Adrià López Escoriza, Junzhe He, Matthias Heyrman, Marco Hutter

Learning from demonstration (LfD) has enabled humanoid robots to acquire diverse whole-body skills, but extending this paradigm to human-object interaction (HOI) is limited by the availability of robot-compatible interaction references. We present HOI-Retarget, a contact-centric retargeting method that transfers HOI onto a humanoid robot for large-scale motion-data generation. Its windowed trajectory optimization uses every labeled contact as a target in the object frame, balancing body tracking, foot support and smoothness under the robot's kinematic limits. The method can augment a single…

---

### [Model-Informed Safe Reinforcement Learning for Bipedal Locomotion via Step-to-Step Prediction](https://arxiv.org/abs/2609.34486v1)

- **arXiv**: `2609.34486v1`  |  **提交日期**: 2026-09-28
- **作者**: Victor Paredes, Ayonga Hereid

Humanoid robots promise versatile mobility in cluttered, human-centric environments, but real deployment demands principled safety. Classical model-based gait generators yield interpretable motions but often lack the robustness and adaptability of modern reinforcement learning (RL) based approaches. We propose a model-informed reinforcement learning framework anchored to the analytical Angular Momentum Linear Inverted Pendulum (ALIP) template. We provide a step-to-step safety certificate for ALIP stepping via a discrete exponential control barrier function (DECBF) and use it as (i) a…

---

### [SocialHumanoid: Towards Expressive Humanoid Behavior via One-Step Co-Speech Motion Generation](https://arxiv.org/abs/2609.33311v1)

- **arXiv**: `2609.33311v1`  |  **提交日期**: 2026-09-27
- **作者**: Chengqun Yang, Tengjie Zhu, Liang Xu, Fulong Liu, Guanzhu Ren, Yitong Xing et al.

Humanoid robots are increasingly expected to serve as embodied social agents that communicate naturally with humans through face-to-face interaction. During such communication, humanoid robots require body behaviors that are synchronized with speech, affectively expressive, and suitable for real-time execution. However, existing co-speech methods are primarily developed for digital humans and lack joint support for affective control and low-latency continuous generation on physical embodiments. To bridge this gap, we present SocialHumanoid, a system for expressive humanoid behavior via…

---

### [Multi-Terrain Mastery: A Comprehensive Controller for Bipedal Locomotion](https://arxiv.org/abs/2609.33174v1)

- **arXiv**: `2609.33174v1`  |  **提交日期**: 2026-09-27
- **作者**: Oluwami Dosunmu-Ogunbi, Aayushi Shrivastava

Advancing bipedal robots to navigate diverse terrains remains a significant challenge in robotics. Traditional locomotion controllers excel on specific surfaces but struggle across varied environments, limiting their practical applications. Given the unpredictable nature of real-world environments, a single controller capable of handling multiple terrains is ideal, eliminating the need for multiple specialized controllers. We propose a multi-terrain controller to enhance the versatility and robustness of bipedal locomotion. Building on previous work with a stance ankle motor for stability on…

---

### [Humanoids for Robot-Assisted Surgery: Bimanual Base Placement and Tool-Mount Optimization via Capability Maps](https://arxiv.org/abs/2609.33096v1)

- **arXiv**: `2609.33096v1`  |  **提交日期**: 2026-09-27
- **作者**: Peihan Zhang, Zekai Liang, Florian Richter, Nikita Thareja, Ryan Broderick, Shanglei Liu et al.

Rapid advances in humanoid robotics have motivated growing interest in the application of humanoids for healthcare and clinical tasks. However, it remains unclear how close contemporary humanoids are to meeting the kinematic demands of robot-assisted laparoscopic surgery. In this work, we address the question of optimal robot positioning through a quantitative analysis of workspace and robot setup configurations. We present a capability-map-based robot setup framework that optimizes humanoid base placement and tool mounting orientation to maximize bimanual humanoid reachability while…

---

### [REALM: A Coarse-to-Fine Generative Framework for Embodied Reactive Listening](https://arxiv.org/abs/2609.33095v1)

- **arXiv**: `2609.33095v1`  |  **提交日期**: 2026-09-27
- **作者**: Peizhen Li, Longbing Cao, Yang Zhang

Generating responsive listener facial motion is an important task for embodied conversational AI. Two modeling challenges are central: accounting for the timing of speaker cues while maintaining continuity with the listener's ongoing motion, and capturing locally variable facial events alongside the overall motion trajectory. Listener responses may follow preceding cues with a temporal lag, while brief expressions and blinks introduce variation that is difficult to predict deterministically. These challenges motivate a framework that combines history-aware temporal alignment with stochastic…

---

### [RoboSTAR: Next-Scale Autoregressive Sign Language Translation for Humanoid Robots](https://arxiv.org/abs/2609.32250v1)

- **arXiv**: `2609.32250v1`  |  **提交日期**: 2026-09-26
- **作者**: Yujia Zeng, Chensheng Peng, Yuxin Chen, Alex Shao, Nathan Jew, Masayoshi Tomizuka

Sign-language interpretation in public communication relies on qualified professional interpreters and can be difficult to scale, motivating robotic signing as a complementary accessibility interface. We present RoBoSTAR, a text-conditioned sign language production (SLP) framework for generating human-centric sign motion that can be retargeted for robotic execution, with speech supported optionally through an external ASR front end. Conventional autoregressive approaches flatten motion into a single full-resolution token sequence, forcing long-range and local dependencies to be modeled at a…

---

## 📅 2026-09-16

### [XPACE: Joint World and Action Modeling from Heterogeneous Experience](https://arxiv.org/abs/2609.17372v1)

- **arXiv**: `2609.17372v1`  |  **提交日期**: 2026-09-15
- **作者**: Jiacheng Wei, Jerry Bai, Xiaoyu Yue, Zidong Wang, Xiaoyang Guo, Cheng Chen et al.

A general-purpose robot needs to draw on diverse experience, choose actions, and anticipate how those actions will change the world. We introduce XPACE, a unified embodied world model that serves as both a world action model, jointly predicting executable robot actions and future video, and a world simulator, predicting the visual consequences of prescribed actions. Our key insight is that video prediction can both connect heterogeneous experience to action learning and generate new experience for policy improvement. With a shared video backbone between the policy and simulator, we use…

---

### [Weave: Learning Whole-Body Dexterous Loco-Manipulation from Human-Object Interactions](https://arxiv.org/abs/2609.16683v1)

- **arXiv**: `2609.16683v1`  |  **提交日期**: 2026-09-15
- **作者**: Liu Cao, Xingze Wu, Jingzhi Cui, Botian Xu, Mingzhi Pei, Ruoqu Chen et al.

Learning humanoid-object interaction requires coordinating whole-body balance, locomotion, and dexterous hand contact to control both robot and object motion. Human demonstrations provide examples of coordinated interaction, but transferring these behaviors to humanoid robots requires learning how to establish and maintain effective contacts under different embodiments and dynamics. We present Weave, a unified framework for learning whole-body dexterous humanoid-object interaction from captured human demonstrations. Weave first converts captured human-object interactions into executable…

---

### [Collision-Aware Humanoid Whole-Body Control under Imperfect Tracking Targets](https://arxiv.org/abs/2609.16405v1)

- **arXiv**: `2609.16405v1`  |  **提交日期**: 2026-09-14
- **作者**: Mohitvishnu S. Gadde, Ashish Malik, Pranay Dugar, Aayam Kumar Shrestha, Alan Fern

Humanoid robots often execute motion commands through whole-body controllers (WBCs) that track targets while maintaining balance and stability. However, most WBCs are blind to scene geometry, which can lead to collisions from imperfect target motions that are geometrically unsafe due to perception, planning, or teleoperation errors. We propose RECAL, a Robot--Environment Cross-Attention Layer that wraps a blind WBC to trade off target tracking against collision avoidance using external scene geometry. RECAL supports collision-aware tracking of floating-base and end-effector commands,…

---

### [ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids](https://arxiv.org/abs/2609.15988v1)

- **arXiv**: `2609.15988v1`  |  **提交日期**: 2026-09-14
- **作者**: Gechen Qu, Tong Zhang, Bike Zhang, Yen-Jen Wang, Koushil Sreenath, Claire Tomlin et al.

Safe control of humanoid robots remains challenging due to their high-dimensional dynamics, contact-rich interactions, and sensitivity to disturbances. Although reinforcement learning has enabled effective locomotion and motion tracking, learned policies can still generate unsafe actions that lead to instability or falls. In this work, we propose residual reinforcement learning as an implicit safety-filtering mechanism for safe humanoid control. Instead of relying on a single nominal policy to simultaneously balance performance, safety, and robustness, we decouple performance and safety. The…

---

### [Skill Composition for Legged Robot Reinforcement Learning](https://arxiv.org/abs/2609.14647v1)

- **arXiv**: `2609.14647v1`  |  **提交日期**: 2026-09-13
- **作者**: Daniel Gigliotti, Flavio Maiorana, Fabio Patrizi, Luca Iocchi

Robots, and humanoid robots in particular, are increasingly competent at individual behaviors, each obtained by training a specialized controller. A specialized skill is quick to train, converges reliably because the problem it faces is narrow, and can be validated on its own, none of which is true of a single end-to-end policy asked to cover everything. What remains fragile is the transition between them. We argue that the composition of independent sub-policies deserves to be treated as a research problem in its own right, rather than as an implementation detail left to whatever mechanism…

---

### [EMoG: Emotion-Modulated Gait Generation for Expressive Humanoid Locomotion](https://arxiv.org/abs/2609.14432v1)

- **arXiv**: `2609.14432v1`  |  **提交日期**: 2026-09-13
- **作者**: Yi Lu, Tianhao Jiang, Honglong Tian, Yumeng Zhang, Qingrui Zhao, Zhengtao Wang et al.

Existing humanoid locomotion systems primarily focus on stability and task execution, while integrating expressiveness with explicit locomotion control remains challenging. We propose EMoG, an emotion-modulated gait generation framework for expressive humanoid locomotion. EMoG introduces an emotional-style code with continuously adjustable intensity. Conditioned on this code and physical commands, a lightweight MLP generates expressive, command-consistent periodic gait trajectories in real time, which are tracked by a unified reinforcement learning policy for physical execution. To support…

---

## 📅 2026-09-11

### [CAP: Continuously Adaptive Perception-Blind Humanoid Locomotion via Learned Denoising](https://arxiv.org/abs/2609.11553v1)

- **arXiv**: `2609.11553v1`  |  **提交日期**: 2026-09-10
- **作者**: Hongjin Chen, Zijun Xu, Shihao Ma, Yi Zhao, Xilai Liu, Ke Ma et al.

Humanoid locomotion across complex terrain demands forward-looking exteroception to anticipate obstacles, yet this signal is unreliable in real-world deployment, failing partially and intermittently. Existing perceptive policies often assume that depth observations remain clean and in-distribution, while recent attempts to unify perceptive and blind control typically route or switch between separate sub-policies, leaving recoverable information in partially corrupted depth unexploited. We instead propose CAP, a single-stage humanoid locomotion policy that recovers this signal with a…

---

### [PACE: Perceived-Latency-Aware Cascading Service Routing and Filler Control for QoE-Efficient Retrieval-Augmented Dialogue Serving](https://arxiv.org/abs/2609.10372v2)

- **arXiv**: `2609.10372v2`  |  **提交日期**: 2026-09-09
- **作者**: Lin Huang, Yujuan Tan, Weisheng Li, Lixiang Zeng, Kun Yang, Yongzong Wang et al.

We present the PACE, a framework for retrieval-augmented dialogue serving that formalizes Perceived Time-to-First-Response (PTFR) as a QoE objective and minimizes it under quality/cost constraints. Unlike prior work on cascaded routing, semantic caching, or adaptive retrieval, PACE jointly controls which answer source composes the response and what fills the waiting window. Deployed on a humanoid-robot sales service, it combines three mechanisms: a load-adaptive cascading router, a joint path-filler controller, and volatility-aware cache admission. On 75k CarQA requests, the cascade halves…

---

### [SwingBot: Learning Whole-Body Brachiation for Humanoid Robots](https://arxiv.org/abs/2609.10283v2)

- **arXiv**: `2609.10283v2`  |  **提交日期**: 2026-09-09
- **作者**: Yujie Xiong, Peng Zhai, Taixian Hou, Quancheng Qian, Cunwang Liu, Kangmai Hu et al.

Brachiation enables primates to move across overhead supports when ground paths are blocked, suggesting a complementary locomotion mode for robots operating in cluttered or hazardous environments. Bringing this capability to high-DoF humanoid robots is difficult because the controller must discover a long-horizon release-swing-capture sequence, coordinate alternating contacts with whole-body momentum, and act without reliable measurements of segment-relative displacement or hook-contact state. We present SwingBot, a learning framework for continuous humanoid brachiation with passive wrist…

---

## 📅 2026-09-10

### [PACE: Perceived-Latency-Aware Cascading Service Routing and Filler Control for QoE-Efficient Retrieval-Augmented Dialogue Serving](https://arxiv.org/abs/2609.10372v1)

- **arXiv**: `2609.10372v1`  |  **提交日期**: 2026-09-09
- **作者**: Lin Huang, Yujuan Tan, Weisheng Li, Lixiang Zeng, Kun Yang, Suihan Xiao

We present the PACE, a framework for retrieval-augmented dialogue serving that formalizes Perceived Time-to-First-Response (PTFR) as a QoE objective and minimizes it under quality/cost constraints. Unlike prior work on cascaded routing, semantic caching, or adaptive retrieval, PACE jointly controls which answer source composes the response and what fills the waiting window. Deployed on a humanoid-robot sales service, it combines three mechanisms: a load-adaptive cascading router, a joint path-filler controller, and volatility-aware cache admission. On 75k CarQA requests, the cascade halves…

---

### [Learning Terrain-Adaptive Humanoid Locomotion on Granular Terrain](https://arxiv.org/abs/2609.10286v1)

- **arXiv**: `2609.10286v1`  |  **提交日期**: 2026-09-09
- **作者**: Junnosuke Kamohara, Feiyang Wu, Andy Ningan Zong, Daniel I. Goldman, Yashwanth Nakka, Seth Hutchinson et al.

Humanoid locomotion on granular terrain remains a significant challenge due to its complex foot-terrain interaction dynamics that are difficult to model. Existing approaches either ignore granular contact dynamics or incorporate simplified normal force models with heuristic tangential components. In this work, we present a physics-grounded granular contact model based on three-dimensional resistive force theory (3D RFT) and efficiently simulate granular terrain for reinforcement learning (RL) training. Unlike traditional rigid contact models and simplified granular contact models with ad-hoc…

---

### [SwingBot: Learning Whole-Body Brachiation for Humanoid Robots](https://arxiv.org/abs/2609.10283v1)

- **arXiv**: `2609.10283v1`  |  **提交日期**: 2026-09-09
- **作者**: Yujie Xiong, Peng Zhai, Taixian Hou, Quancheng Qian, Cunwang Liu, Kangmai Hu et al.

Brachiation enables primates to move across overhead supports when ground paths are blocked, suggesting a complementary locomotion mode for robots operating in cluttered or hazardous environments. Bringing this capabil?ity to high-DoF humanoid robots is difficult because the controller must discover a long-horizon release-swing-capture sequence, coordinate alternating contacts with whole-body momentum, and act without reliable measurements of segment?relative displacement or hook-contact state. We present SwingBot, a learning framework for continuous humanoid brachiation with passive wrist…

---

### [PGMT: Perceptive General Motion Tracking for Humanoid Robots](https://arxiv.org/abs/2609.08511v2)

- **arXiv**: `2609.08511v2`  |  **提交日期**: 2026-09-08
- **作者**: Hongyi Li, Li Peizhuo, Yucheng Tao, Ze Wang, Fangzhou Xu, Jinyi Chen et al.

Humanoid motion trackers can reproduce diverse whole-body motions, but their performance degrades on complex terrain where terrain-agnostic references become physically infeasible. We present PGMT, a Perceptive General Motion Tracking pipeline for humanoid robots that learns terrain adaptation from independently selected motion references and terrains. PGMT first learns a general tracking and recovery prior, then incorporates terrain perception through motion-conditioned terrain glimpses that selectively encode regions relevant to the current motion. Terrain-aware tracking relaxation allows…

---

## 📅 2026-09-09

### [TANGO: Humanoid Navigation in Cluttered Environments with a Whole-Body Vision-Language-Action Model](https://arxiv.org/abs/2609.09158v1)

- **arXiv**: `2609.09158v1`  |  **提交日期**: 2026-09-08
- **作者**: Anqi Li, Yuxin Chen, Zhaobo Li, Zhuo Cao, Junli Ren, Masayoshi Tomizuka et al.

We study the problem of navigating cluttered indoor environments with a humanoid robot. Unlike conventional methods that model navigation as a 2D path planning problem, humanoid traversal in cluttered environments requires continuous geometry-aware whole-body adaptation, including coordinated arm placement, torso adjustment, and gait modulation for collision-free movement through complex 3D spaces. We introduce TANGO, the first whole-body vision-language navigation framework for language-conditioned humanoid traversal in cluttered environments. Given a natural-language instruction and…

---

### [PGMT: Perceptive General Motion Tracking for Humanoid Robots](https://arxiv.org/abs/2609.08511v1)

- **arXiv**: `2609.08511v1`  |  **提交日期**: 2026-09-08
- **作者**: Hongyi Li, Li Peizhuo, Yucheng Tao, Ze Wang, Fangzhou Xu, Jinyi Chen et al.

Humanoid motion trackers can reproduce diverse whole-body motions, but their performance degrades on complex terrain where terrain-agnostic references become physically infeasible. We present PGMT, a Perceptive General Motion Tracking pipeline for humanoid robots that learns terrain adaptation from independently selected motion references and terrains. PGMT first learns a general tracking and recovery prior, then incorporates terrain perception through motion-conditioned terrain glimpses that selectively encode regions relevant to the current motion. Terrain-aware tracking relaxation allows…

---

### [SPOT: Spatial Perception-Oriented Long-Horizon Humanoid Teleoperation](https://arxiv.org/abs/2609.07933v1)

- **arXiv**: `2609.07933v1`  |  **提交日期**: 2026-09-07
- **作者**: Lixing Fang, Ziyan Xiong, Sunli Chen, Zhiyang Dou, Chuang Gan

High-quality demonstration data is becoming a central bottleneck for training general-purpose humanoid robots. While recent humanoid teleoperation systems have made substantial progress in retargeting human motion to robot motion, long-horizon loco-manipulation requires another capability: operators must maintain task-relevant spatial awareness over time, e.g., object locations, surrounding environments, the robot's pose. We call the extent of this awareness the operator's perceptual horizon. However, existing methods often shorten this: narrow views miss peripheral events, robot-mounted…

---

### [A Multimodal Label Forecasting Method for Aperiodic Visuo-Motor Time Series](https://arxiv.org/abs/2609.07930v1)

- **arXiv**: `2609.07930v1`  |  **提交日期**: 2026-09-07
- **作者**: Borui He, Garrett E Katz

Deep learning models have been increasingly applied to Time Series Forecasting (TSF) in recent years. Transformer-based and MLP-based models have both been used effectively on many real-world TSF regression benchmarks, and there is ongoing debate as to which family of methods is best. While these benchmarks have drawn much attention, it is also worth noting that many current datasets and methods assume approximate periodicity in the time series. In this work, we focus on a new TSF task without periodicity: anticipating falls during humanoid locomotion, on the basis of egocentric vision and…

---

### [Anti-Gravity Walking by a Flying Humanoid Robot via Thrust-Rate Input Whole-Body Model Predictive Control](https://arxiv.org/abs/2609.07544v1)

- **arXiv**: `2609.07544v1`  |  **提交日期**: 2026-09-07
- **作者**: Kazuki Sugihara, Kei Okada

Flying humanoids are expected to perform tasks in diverse environments, while their existing locomotion is mainly limited to aerial flight and ground walking. The capability to move in complex three-dimensional space can greatly expand their application range. For such walking motion on ceilings and similar anti-gravity environments, whole-body MPC is effective. However, the discontinuous changes in dynamic structure accompanying contact switching during walking can induce thrust spikes, resulting in control instability. Therefore, in this work, we propose and implement a real-time whole-body…

---

### [RoboDreamer: Anticipatory Humanoid Locomotion with Predictive State-Space Models](https://arxiv.org/abs/2609.07096v1)

- **arXiv**: `2609.07096v1`  |  **提交日期**: 2026-09-07
- **作者**: Zhe Li, Yangyang Wei, Xichen Yuan, Zhenzhe Zhang, Weihao Yuan, Shanghang Zhang et al.

Humanoid locomotion requires control policies that remain stable under imperfect sensing while exploiting temporal context for consistent motion. We present RoboDreamer, a two-stage teacher--student framework that combines next-observation consistency with randomized continuous temporal masking. A teacher is first trained on clean observations, and a student is then distilled under masked recent observations, encouraging the policy to infer missing current information from history. At inference, the same masking interface is reused for implicit closed-loop action refinement and optional…

---

## 📅 2026-09-07

### [Development of a Humanoid Robot Prototype for Multimodal Human-Robot Interaction](https://arxiv.org/abs/2609.05361v1)

- **arXiv**: `2609.05361v1`  |  **提交日期**: 2026-09-04
- **作者**: Thang Tran Viet, Thanh Nguyen Canh, Huy Uong Gia, Phuc Dinh Van, Son Tran Duc, Ngoc Minh Do et al.

Human-robot interaction (HRI) enables intuitive and intelligent collaboration between humans and robots in real-world environments. This paper introduces a humanoid robot prototype designed as a flexible testbed for developing and integrating artificial intelligence (AI) modules in HRI tasks. The system features a 12 degree-of-freedom (DOFs) dual-arm mechanism and a 2 DOFs head with an expressive LCD screen to express facial emotions. All hardware components are controlled by a custom-designed controller board with real-time AI processing supported by an onboard Jetson module. The system…

---

## 📅 2026-09-04

### [BRIDGE: An Open-Source Humanoid Platform via Morphology-Control Co-Design for Physical AI](https://arxiv.org/abs/2609.03497v1)

- **arXiv**: `2609.03497v1`  |  **提交日期**: 2026-09-03
- **作者**: Jianren Wang, Letian Qian, Zikai Wang, Weiwei Wu, Junjie Zong, Abhinav Gupta et al.

Developing humanoid robots capable of leveraging human behavioral data is essential for general-purpose embodiment, yet conventional development remains bottlenecked by a decoupled paradigm that isolates hardware design from whole-body control. This approach leads to suboptimal systems that compromise human-like fluidity and agility. To bridge this gap, we introduce a data-driven morphology-control co-design framework that optimizes humanoid morphology for human-like movement. To quantify morphological fidelity, we also introduce a novel metric that jointly considers kinematic retargeting…

---

### [Establishing a Dynamic Multimodal HRI Dataset for Engagement Analysis with a Humanoid Robot](https://arxiv.org/abs/2609.03255v1)

- **arXiv**: `2609.03255v1`  |  **提交日期**: 2026-09-03
- **作者**: Buwan Kim, Wonse Jo

This paper presents an experimental design for constructing a multimodal dataset to analyze user engagement in human-robot interaction (HRI). Prior studies have mainly relied on observable behavioral cues, with limited frameworks integrating physiological signals. We therefore propose a structured data-collection protocol to build a multimodal dataset that includes wearable physiological signals, behavioral data, and self-report measures under different levels of task complexity defined in this experiment.

---

## 📅 2026-09-03

### [Humanoid Safe Stop via Learned Stoppability Value](https://arxiv.org/abs/2609.02358v1)

- **arXiv**: `2609.02358v1`  |  **提交日期**: 2026-09-02
- **作者**: Junfeng Long, Pieter Abbeel, Koushil Sreenath, Roberto Horowitz, Guanya Shi, C. Karen Liu

Humanoid robots responding to emergency stop commands typically execute a fixed maneuver, without reasoning about whether a safe stop is actually feasible from the current state. We cast emergency stopping as a reach-avoid problem and propose Safe-Stop, a task-agnostic framework that pairs a learned stop policy with learned stoppability estimators. The estimators are complementary: a stop-probability estimator supervised by the actual outcomes of the fixed stop policy, and a reach-avoidance estimator supervised by a Hamilton-Jacobi backup over physical state. The first captures emergent…

---

### [Contact-Constrained Lower-Limb Joint-Offset Calibration for Humanoid Robots](https://arxiv.org/abs/2609.02306v1)

- **arXiv**: `2609.02306v1`  |  **提交日期**: 2026-09-02
- **作者**: Kaixiang Lu, Haiyu Lan, Chunxiao Qiao, You Li, Chengyuan Luo, Enyu Li et al.

Accurate joint encoder offsets are essential for kinematic consistency in humanoid lower limbs, yet existing calibration methods typically require external motion-capture systems or fiducial targets. We present a self-contained calibration framework exploiting only onboard joint encoders and a pelvis-mounted IMU during static double-support contact. The inter-foot transform from forward kinematics must stay constant when both feet are fixed; minimizing its posture-dependent dispersion yields a nonlinear least-squares problem over the 12-dimensional offset vector. A Hessian eigenstructure…

---

### [Unified Motion Retargeting for Humanoids with Learned Point Cloud Correspondence](https://arxiv.org/abs/2609.02134v1)

- **arXiv**: `2609.02134v1`  |  **提交日期**: 2026-09-02
- **作者**: Hanyang Cao, Yuetong Fang, Taesoo Kwon, Runyi Yu, Ji Ma, Jing Tan et al.

Humanoid learning increasingly relies on transforming vast and diverse human motion data into high-quality robot reference trajectories. However, retargeting human motion to humanoid robots is challenging due to substantial differences in morphology, degrees of freedom, joint ranges, and kinematic constraints between humans and robots. Existing retargeting methods typically address these differences by defining human-robot correspondence through hand-crafted sparse keypoints or body-part pairs. As a result, retargeting quality depends heavily on manual semantic design, limiting scalability…

---

## 📅 2026-09-02

### [A System for Fast, Resilient, and Adaptable Loco-Manipulation Behaviors on Humanoid Robots](https://arxiv.org/abs/2609.01518v1)

- **arXiv**: `2609.01518v1`  |  **提交日期**: 2026-09-01
- **作者**: Duncan Calvert, Luigi Penco, Dexton Anderson, Tomasz Bialek, Arghya Chatterjee, Beomyeong Park et al.

There is tremendous value in humanoid robots taking on physically demanding, hazardous, and repetitive work in spaces built for humans. However, a useful robot for these spaces must coordinate locomotion, whole-body motion, perception, contact, and operator supervision. We present a robot-local, runtime-editable behavior authoring and runtime system that addresses these challenges. We argue that behavior architecture can be a primary enabler of capability, speed, and reliability, and that runtime editability enables fast behavior creation, adaptation, extension, and combination. Our behavior…

---

## 📅 2026-09-01

### [Learning Agile Perceptive Traversal of Sparse 3D Structures for Humanoids](https://arxiv.org/abs/2608.29769v1)

- **arXiv**: `2608.29769v1`  |  **提交日期**: 2026-08-30
- **作者**: Efe Ongan, Chong Zhang, Boyang Sun, Andrei Cramariuc, Cesar Cadena, Marco Hutter

Traversing sparse 3D structures requires humanoid robots to perceive thin, overhanging geometry while executing agile, accurate whole-body motions. We study this problem through monkey-bar traversal, where the robot must jump to the structure, traverse it through sparse bar interactions, and land safely. For this task, we present a reinforcement-learning-based perceptive control system that operates directly on observations from a head-mounted solid-state lidar. To extract task-relevant geometry from the sparse returns, the policy consumes the raw lidar scan through an attention-based encoder…

---

### [AnyWorld: Factorized Egocentric World Models for Cross-Embodiment Generalization](https://arxiv.org/abs/2608.29242v1)

- **arXiv**: `2608.29242v1`  |  **提交日期**: 2026-08-29
- **作者**: Cheng Chen, Jerry Bai, Jiacheng Wei, Boyu Chen, Xiaoji Zheng, Fan Wu et al.

Collecting contact-rich robot experiences at scale remains a major bottleneck for generalizable manipulation. Beyond data quantity, robot learning also requires diverse experiences across embodiments, viewpoints, and scenes. Human egocentric videos provide abundant physical interactions, but each video captures only a narrow slice of experience under a single body, camera trajectory, and environment. We propose AnyWorld, a cross-embodiment world modeling framework that expands a single human interaction into diverse robot-native rollouts without paired human-robot demonstrations. Our model…

---

## 📅 2026-08-31

### [PAMoR: Parameterized Affective Motion Generation in Real Time for Humanoid Robots](https://arxiv.org/abs/2608.28213v1)

- **arXiv**: `2608.28213v1`  |  **提交日期**: 2026-08-28
- **作者**: Yan Pan, Lingfan Bao, Tianhu Peng, Chengxu Zhou

People read a humanoid robot's motion in social settings not only for the action performed but for the affect conveyed. Motion carrying that affect has so far been generated for human avatars, where style is taken from a reference clip or an emotion word, neither of which can be quantitatively parameterized. We present PAMoR, which turns affect into a measured control parameter: a valence-arousal (V-A) coordinate computed natively on robot kinematics. It is obtained in closed form from postural expansion and movement energy, and these measurements serve directly as generation conditions, with…

---

### [Stay Seated: Learning Omnidirectional Humanoid Locomotion on a Passive Mobile Chair with Casters](https://arxiv.org/abs/2608.28090v1)

- **arXiv**: `2608.28090v1`  |  **提交日期**: 2026-08-28
- **作者**: Kango Yanagida, Kazuki Miyazawa, Takato Horii

Humanoid robots with quasi-direct-drive actuators continuously generate joint torque while standing, whereas seated humans delegate weight support to chairs during desk work. As a first step toward seated loco-manipulation, we study omnidirectional seated locomotion on a passive mobile chair, requiring unfixed pelvis-seat contact and intermittent foot-floor propulsion of the robot-chair system. We extend a standard standing velocity-tracking environment with a passive-chair model, seated-state rewards, critic-only chair observations, and task-tailored contact settings. The policy is learned…

---

## 📅 2026-08-28

### [SOLO: Stable Omni-terrain Long-Horizon Perceptive Humanoid Locomotion](https://arxiv.org/abs/2608.26583v1)

- **arXiv**: `2608.26583v1`  |  **提交日期**: 2026-08-27
- **作者**: Pihai Sun, Gang Han, Jingkai Sun, Jiahao Ma, Zeran Su, Zelin Tao et al.

Humans traverse complex terrain over long distances without losing balance, whereas perceptive humanoid policies become fragile as perception and control errors accumulate. We present SOLO, a unified framework addressing two compounding causes of this long-horizon fragility: dense terrain reconstruction smooths action-critical details, and pointwise imitation lacks temporal credit assignment. Its Query Reconstructor (QR) uses Fourier-encoded cell queries to retrieve spatially specific evidence from depth-proprioception tokens, preserving sharp terrain boundaries. Trajectory-Aware MSE (TA-MSE)…

---

### [Closing the Loop on the Poppy Humanoid: Bipedal Locomotion with Linear-Quadratic Control and Learned Cost Functions](https://arxiv.org/abs/2608.26505v1)

- **arXiv**: `2608.26505v1`  |  **提交日期**: 2026-08-27
- **作者**: Xulin Chen, Borui He, Ruipeng Liu, Naveed Tahir, Zhenyu Gan, Garrett E. Katz

The Poppy Humanoid is an open-source, low-cost robot suitable for research and education in artificial intelligence. However, we are unaware of any published methodology that achieves reliable, unassisted bipedal locomotion on the standard Poppy hardware. This paper contributes a functional closed-loop walking controller for Poppy, based on the linear-quadratic regulator (LQR) framework for trajectory tracking. Starting with data collected from open-loop playback of a nominal walking trajectory, our proposed method learns a quadratic cost function for an LQR controller that substantially…

---

## 📅 2026-08-27

### [EgoNav: Bridging Learned Waypoints and Geometry-Aware Local Control for Robust Indoor Navigation](https://arxiv.org/abs/2608.25642v1)

- **arXiv**: `2608.25642v1`  |  **提交日期**: 2026-08-26
- **作者**: Jing Wang, Shiqi Zhao, Hairong Qu, Peng Yin

Image-goal navigation using lightweight topological maps is a practical paradigm for indoor robot deployment: the map requires only geotagged images, and localization relies on visual matching rather than precise pose estimation. However, learned waypoint predictors can produce targets that violate geometric constraints or deviate from the global path. Executing these waypoints safely further requires a local planner capable of collision avoidance, yet existing systems either lack one or rely on fixed parameters that cannot adapt to confined spaces. To address these limitations while…

---

## 📅 2026-08-25

### [DreamMimic: Learning Visuomotor Whole-Body Loco-Manipulation via World Model](https://arxiv.org/abs/2608.22278v1)

- **arXiv**: `2608.22278v1`  |  **提交日期**: 2026-08-23
- **作者**: Jie Yin, Xingyu Lai

Vision-based whole-body loco-manipulation on humanoid robots is challenging due to partial observability, contact-rich dynamics, and the difficulty of learning long-horizon behaviors from high-dimensional visual inputs. We present \href{https://github.com/DreamMimic/DreamMimic}{DreamMimic}, a framework that distills privileged teacher policies into vision-based humanoid controllers via world-model-assisted distillation. Instead of using a Dreamer-style RSSM for planning, we repurpose it to learn predictive latent dynamics that serve as both a representation space and an action-conditioned…

---

## 📅 2026-08-21

### [Towards Professional Tennis Styles for Humanoid Robots with Adaptive Motion Planning and Tracking](https://arxiv.org/abs/2608.20087v1)

- **arXiv**: `2608.20087v1`  |  **提交日期**: 2026-08-20
- **作者**: Tao Huang, Ruofei Liu, Xuchen Tang, Xinyin Zhang, Junli Ren, Huayi Wang et al.

Humanoid robots have recently demonstrated promising capabilities in real-world ball sports. However, achieving professional motion styles while maintaining strong task performance remains challenging. In this work, we propose AdaPT, an Adaptive Motion Planning and Tracking framework that learns professional tennis serving and rally styles directly from broadcast videos. This hierarchical design is motivated by the key insight that the planner generates stylistic kinematic motions, while the tracker executes them with minimal interference with planning. Despite its effectiveness in…

---

### [MILD: Tractable Terrain Modeling for Learning Improved Bipedal Locomotion on Deformable Surfaces](https://arxiv.org/abs/2608.19955v1)

- **arXiv**: `2608.19955v1`  |  **提交日期**: 2026-08-20
- **作者**: Zeren Luo, Jiahui Zhang, Zhe Xu, Wanyue Li, Xinqi Li, Xuechao Chen et al.

Enabling robots to walk on yielding terrain is vital for applications ranging from disaster response to planetary exploration. While bipedal robots hold immense potential, their locomotion on deformable surfaces remains limited as current simulators fail to capture the spatiotemporal heterogeneity of such yielding substrates. We present MILD, featuring a physics-grounded discrete-element contact solver that accurately simulates spatially varying foot-terrain interactions. Complementing this model, we train a terrain-aware locomotion controller via deep reinforcement learning with latent…

---

### [Hybrid Feedback Sampling for Sample-Efficient Model Predictive Control](https://arxiv.org/abs/2608.19443v1)

- **arXiv**: `2608.19443v1`  |  **提交日期**: 2026-08-19
- **作者**: Chaoyi Pan, Zeji Yi, John Zhang, Zachary Manchester, Guannan Qu, Guanya Shi

Thanks to its parallelizability and flexibility, sampling-based Model Predictive Control (MPC) has become widely popular for controlling real-world robotic systems. However, for high-dimensional and open-loop unstable dynamical systems, the required number of samples to improve the control sequence will grow exponentially with the horizon, leading to poor sample efficiency and numerical instability. This paper investigates the instability of shooting methods in sampling-based MPC and shows that the optimal sampling proposal distribution can be realized by sampling with an optimized feedback…

---

### [HODAgent: Towards On-Demand, Responsive Humanoids for Physical World Human Interaction](https://arxiv.org/abs/2608.17584v2)

- **arXiv**: `2608.17584v2`  |  **提交日期**: 2026-08-18
- **作者**: Wang Warren Chen, Jiahao Zhang, Zhenjiang Li, Mingxu Wang, Lei Yi, Yuchen Kang et al.

We propose HODAgent, a System-2 embodied agent for humanoid robots in service settings, addressing situated intent, responsive execution, task revision, and outcome verification. Its semi-duplex architecture integrates an Env-Interactor, Planner, Executor, and hierarchical Memory to maintain coherent interaction, planning, and task state during service episodes. This allows handling new requests during motion, retaining progress, revising actions, and grounding closure in execution outcomes. A shared interface connects simulation and physical robots (Unitree G1), isolating platform-specific…

---

## 📅 2026-08-19

### [HODAgent: Towards On-Demand, Responsive Humanoids for Physical World Human Interaction](https://arxiv.org/abs/2608.17584v1)

- **arXiv**: `2608.17584v1`  |  **提交日期**: 2026-08-18
- **作者**: Wang Warren Chen, Jiahao Zhang, Zhenjiang Li, Mingxu Wang, Lei Yi, Yuchen Kang et al.

We propose HODAgent, a System-2 embodied agent for humanoid robots in service settings, addressing situated intent, responsive execution, task revision, and outcome verification. Its semi-duplex architecture integrates an Env-Interactor, Planner, Executor, and hierarchical Memory to maintain coherent interaction, planning, and task state during service episodes. This allows handling new requests during motion, retaining progress, revising actions, and grounding closure in execution outcomes. A shared interface connects simulation and physical robots (Unitree G1), isolating platform-specific…

---

## 📅 2026-08-18

### [HAF: Adapting Generalist VLAs to Humanoid Whole-Body Loco-manipulation via Hierarchical Action Flow and Spectral Latent RL](https://arxiv.org/abs/2608.16837v1)

- **arXiv**: `2608.16837v1`  |  **提交日期**: 2026-08-17
- **作者**: Langzhe Gu, Chengkai Hou, Meng Li, Xinhua Wang, Jiaming Liu, Xinyuan Lv et al.

Humanoid robots hold great promise as general-purpose agents in human-centered environments, yet generalist vision-language-action (VLA) foundation models are not readily applicable to humanoid whole-body loco-manipulation. The high dimensionality and interdependence of humanoid motions make it challenging for conventional single-stage VLA architectures to coordinate locomotion, waist posture, and dual-arm manipulation effectively. Moreover, policies trained through offline behavior cloning can remain suboptimal during real-world deployment. Although online reinforcement learning can refine…

---

### [Throwing a Tight Spiral American Football by a Humanoid Robot](https://arxiv.org/abs/2608.16642v1)

- **arXiv**: `2608.16642v1`  |  **提交日期**: 2026-08-17
- **作者**: Zaid Mahboob, Bowen Weng

Accurate throwing of the American football requires precise regulation of release conditions, where coupled linear and angular momentum determine flight stability and targeting accuracy. While prior work on robotic object throwing has largely focused on generating dynamically feasible release velocities using open-gripper paradigms, explicit control of spin injection at detachment remains underexplored, particularly for aerodynamically anisotropic objects like the American football. In this paper, we present the spin-stabilized controlled tight spiral throw of an American football by a…

---

### [RoboStriker: Latent-Space Strategic Games for Autonomous Humanoid Boxing](https://arxiv.org/abs/2608.16195v1)

- **arXiv**: `2608.16195v1`  |  **提交日期**: 2026-08-17
- **作者**: Kangning Yin, Kaige Liu, Zhe Cao, Wentao Dong, Weishuai Zeng, Tianyi Zhang et al.

Achieving human-level competitive intelligence and physical agility in humanoid robots remains a profound challenge, particularly in contact-rich and highly dynamic tasks such as boxing. While Multi-Agent Reinforcement Learning offers a principled framework for strategic interaction, its direct application to unstructured raw motor spaces inevitably leads to joint-level physical collapse, preventing the emergence of any viable combat tactics. To resolve this fundamental conflict between strategic exploration and physical feasibility, we formulate the humanoid combat task as a novel two-player…

---

### [Tac4Loco: Learning Spatiotemporal Plantar Pressure Representations for Humanoid Locomotion](https://arxiv.org/abs/2608.15766v1)

- **arXiv**: `2608.15766v1`  |  **提交日期**: 2026-08-16
- **作者**: Ziyun Liu, Sikai Guo, Zheng Li, Jiahang Cao, Haichao Liu, Pei Qu et al.

Humanoid robots are expected to traverse complex terrains, where the plantar support may vary dramatically due to foot placement errors, ground properties, and transient dynamics. To achieve robust locomotion, the robots are required to adapt to uneven terrain and uncertain foot--ground interactions. Existing locomotion policies rely primarily on proprioception or exteroceptive terrain perception, where the former provides only indirect evidence of plantar support, while the latter predicts contact conditions before touchdown but cannot observe the actual support in real-time. Although some…

---

## 📅 2026-08-17

### [THRIVE: Therapeutic Humanoid Robot In Virtual Environment](https://arxiv.org/abs/2608.14462v1)

- **arXiv**: `2608.14462v1`  |  **提交日期**: 2026-08-14
- **作者**: Jin Xu, Yu-Ping Chen, Ayanna Howard

This paper presents THRIVE (Therapeutic Humanoid Robot In Virtual Environment), an at-home rehabilitation platform that integrates a suite of virtual-reality upper-body rehabilitation games, a real-time camera-based motion-tracking system, and a socially interactive robot therapist. The system is designed for therapy and intervention in children with upper-limb motor impairments, which can be improved through consistent, task-specific practice. THRIVE features a set of newly designed, engaging games that target functional reaching, grasping, and object-manipulation movements through…

---

## 📅 2026-08-14

### [HumanoidVLN: A Physics-Grounded Simulator and Benchmark for Vision-Language Navigation Across Diverse Humanoid Embodiments](https://arxiv.org/abs/2608.12860v1)

- **arXiv**: `2608.12860v1`  |  **提交日期**: 2026-08-13
- **作者**: Quan-Dung Pham, Anh Dao, The-Anh Nguyen, Minh Nguyen-Dinh, Phuong Nam Dang, Tri Pham et al.

Vision-Language Navigation (VLN) for humanoid robots poses challenges existing benchmarks fail to address: bipedal locomotion imposes physical constraints absent from wheeled agents, humanoid morphologies vary across platforms, and egocentric observations are distorted by locomotion-induced camera dynamics. We present HumanoidVLN, a physics-grounded simulator and benchmark for VLN across diverse humanoid embodiments. Built on NVIDIA Isaac Sim, our platform supports an extensible set of humanoid configurations, demonstrated on four robots (Unitree G1, Unitree H1, Internal-A, Internal-B)…

---

## 📅 2026-08-12

### [Whole-Body Planning for Humanoids Navigating Confined Spaces via Self-Collision Avoidance References](https://arxiv.org/abs/2608.10220v1)

- **arXiv**: `2608.10220v1`  |  **提交日期**: 2026-08-10
- **作者**: Carlos Gonzalez, Luis Sentis

Humanoid locomotion in highly confined environments requires navigating dense environmental obstacles and complex self-collision bounds while maintaining multi-contact dynamic feasibility. Traditional trajectory optimizers frequently struggle in these restricted spaces, as navigating the large collision space with splines on particle abstractions is insufficient and leads to poor local minima. To address this, we propose a three-stage whole-body planning framework that formulates kinematic path planning directly over kinematically reachable rigid-body volumes. By integrating differentiable…

---

## 📅 2026-08-11

### [Efficient Real-World Online Reinforcement Learning for Robot Manipulation via Centralized Training and Critic Decomposition](https://arxiv.org/abs/2608.09762v1)

- **arXiv**: `2608.09762v1`  |  **提交日期**: 2026-08-10
- **作者**: Changhao Li, Yifang Zhang, Heng Zhang, Davide Torielli, Damiano Gasperini, Arturo Laurenzi et al.

Real-world online reinforcement learning (RL) provides a promising approach for training robotic manipulation policies directly in the physical world, avoiding the sim-to-real gap and enabling continuous policy refinement through human-in-the-loop interaction. Recent methods have demonstrated sample-efficient learning through human intervention but remain limited to small randomization ranges and encounter challenges with the non-stationarity induced by concurrently training multiple agents. To address these limitations, we introduce a unified framework that combines centralized training with…

---

## 📅 2026-08-10

### [A Haptic Robot Finger Designed for Guqin Instrument Playing](https://arxiv.org/abs/2608.07002v1)

- **arXiv**: `2608.07002v1`  |  **提交日期**: 2026-08-07
- **作者**: Tianwei Zhang, Hanming Yan, Yang Yang. Ziya Wang

With the rapid advancement of humanoid robotics and embodied intelligence technologies, numerous musical instrument-playing robots have emerged in recent years, such as pianos, chime bells, and taiko drums. These robots primarily employ open-loop positional control, rendering them incapable of operating instruments requiring dexterous hands and precise tactile perception, such as a violin, guitar, and guqin. This paper describes the design and validation of a high-precision tactile-sensing finger. By mimicking the shape of the fingertip and fingernail found on a human finger, we develop a…

---

## 📅 2026-08-07

### [KILVO: Kinematic-Inertial-LiDAR-Visual Odometry with Robust Multimodal Adaptation for Humanoid Robots](https://arxiv.org/abs/2608.05647v1)

- **arXiv**: `2608.05647v1`  |  **提交日期**: 2026-08-06
- **作者**: Jixin Gao, Fucheng Liu, Teng Zhang, Fusheng Zha

This article presents a kinematic-inertial-LiDAR-visual odometry for humanoid robots, called KILVO. Tailored to the platform features, requirements, and real-world complexity, it fully utilizes the sensors commonly equipped on humanoid robots, including joint encoders, IMU, LiDAR, and camera, within an asynchronous-sequential hybrid error-state iterated Kalman filter (ESIKF). Specifically, inertial data are used for prediction, leg kinematics are processed asynchronously at a high rate and provide proprioceptive constraints, while exteroception is updated sequentially, first by registering…

---

## 📅 2026-08-06

### [RoboReact: Agentic Skill Distillation from Generated Egocentric Videos for Generalizable Whole-Body Manipulation](https://arxiv.org/abs/2608.03387v2)

- **arXiv**: `2608.03387v2`  |  **提交日期**: 2026-08-04
- **作者**: Shuliang He, Shuai Wang, Bo Yue, Junchi Teng, Changyu Wang, Guiliang Liu

Humanoid robots have the potential to perform dexterous manipulation in human environments, yet acquiring diverse and generalizable skills remains costly due to expensive hardware data collection and labor-intensive annotation. Recent advances in video generative models provide a promising opportunity to synthesize rich manipulation experiences from visual observations, but transferring such imagined behaviors into executable whole-body humanoid skills remains largely unexplored. In this work, we present RoboReact, a framework that automatically synthesizes whole-body humanoid manipulation…

---

## 📅 2026-08-05

### [RoboReact: Agentic Skill Distillation from Generated Egocentric Videos for Generalizable Whole-Body Manipulation](https://arxiv.org/abs/2608.03387v1)

- **arXiv**: `2608.03387v1`  |  **提交日期**: 2026-08-04
- **作者**: Shuliang He, Shuai Wang, Bo Yue, Junchi Teng, Changyu Wang, Guiliang Liu

Humanoid robots have the potential to perform dexterous manipulation in human environments, yet acquiring diverse and generalizable skills remains costly due to expensive hardware data collection and labor-intensive annotation. Recent advances in video generative models provide a promising opportunity to synthesize rich manipulation experiences from visual observations, but transferring such imagined behaviors into executable whole-body humanoid skills remains largely unexplored. In this work, we present RoboReact, a framework that automatically synthesizes whole-body humanoid manipulation…

---

### [PFM-HR: Pose Flow Matching for Humanoid Robots](https://arxiv.org/abs/2608.03227v1)

- **arXiv**: `2608.03227v1`  |  **提交日期**: 2026-08-04
- **作者**: Yukang Gao, Yi Gu, Yangchen Zhou, Xingyu Chen, Zhaorui Wang, Fanghai Zhang et al.

Motion priors improve reinforcement learning for physics-based humanoid tracking, but temporal priors require ordered motion clips, while pose priors provide limited guidance for policy-induced pose transitions. We present Pose Flow Matching for Humanoid Robots (PFM-HR), a reusable flow matching prior trained directly on large scale unordered pose data. PFM-HR introduces the Pose Geometry Score (PGS), which quantifies how joint coordinate changes during rollouts align with the local geometry of pose variation captured by the prior. Using PGS to modulate the tracking reward guides policy…

---

### [Toward Certified Functional Safety for Industrial Humanoid Robots: The Fail-Passive Gap and a Feasibility Study](https://arxiv.org/abs/2608.02809v1)

- **arXiv**: `2608.02809v1`  |  **提交日期**: 2026-08-03
- **作者**: Caiwu Ding, Tao Cui, Lingyun Wang, Chengtao Wen

Industrial humanoid robots are constrained less by locomotion or manipulation capability than by the immaturity of functional safety certification for legged platforms. The root difficulty is that the safe state of a legged robot is an actively-controlled state, which violates the fail-passive assumption underlying ISO~13849-1 / EN~60204-1: removing power from a walking biped causes an uncontrolled fall, so classical de-energization is itself a hazard. We term this the fail-passive gap and use a certified external safety chain (light curtain, emergency stop, fail-safe input, fail-safe PLC,…

---

## 📅 2026-08-04

### [Perception-and-action system for humanoid robot task execution in construction](https://arxiv.org/abs/2608.01600v1)

- **arXiv**: `2608.01600v1`  |  **提交日期**: 2026-08-03
- **作者**: Yanxi Liu, Yizhi Liu

Humanoid robots, with their human-like shape and multi-tasking capabilities, are well-aligned with human-dominated workplaces, like those in civil and construction engineering, where they could collaborate with human workers or autonomously perform physically demanding and hazardous tasks. Despite this promise, limited research has explored how to endow these robots with the practical capabilities needed to perform construction tasks. To this end, this study proposes a novel perception-and-action system that enables humanoid robots to learn and perform construction tasks from worker…

---

### [ORCESTRA: VLM-driven Visual Robot programming in Mixed Reality](https://arxiv.org/abs/2608.00775v1)

- **arXiv**: `2608.00775v1`  |  **提交日期**: 2026-08-01
- **作者**: Ivan Snegirev, Elizaveta Semenyakina, Mikhail Konenkov, Artem Lykov, Miguel Altamirano Cabrera, Dzmitry Tsetserukou

ORCESTRA is a mixed-reality system for programming robot digital twins through no-code waypoint teaching and language-guided control. In a passthrough mixed-reality workspace, users place robot twins on real surfaces, teach trajectories, save robot-relative episodes, or issue spoken/typed commands that a vision-language model converts into structured digital-twin plans. Both interaction modes share a backend for metric grounding, embodiment-aware validation, preview, confirmation, and digital-twin execution. The system supports heterogeneous robot embodiments, including fixed-base…

---

## 📅 2026-08-03

### [Balancing of Humanoid with Object Mass: Trade-off Analyses and Lifting Control](https://arxiv.org/abs/2607.29625v1)

- **arXiv**: `2607.29625v1`  |  **提交日期**: 2026-07-31
- **作者**: Hyunjong Song, William Z. Peng, Joo H. Kim

The demand for humanoid loco-manipulation tasks with an object has recently increased, and most existing control approaches for stability in such tasks rely on heuristics or machine-learning techniques. This study rigorously analyzes and exploits the dynamic effects of the object mass on balance stability. By formulating the object mass parameters in the whole-body dynamics with distributed contact wrenches and centers of pressure at the stance contacts, their nonlinear effects on the system momenta and constraints are quantified. The dynamic models and constraints are incorporated into the…

---

## 📅 2026-07-30

### [Speech2Grasp: Data-Efficient Transfer of Text-Conditioned Grasp Detection to Speech in Humanoid Robots](https://arxiv.org/abs/2607.26567v1)

- **arXiv**: `2607.26567v1`  |  **提交日期**: 2026-07-29
- **作者**: Hung Nguyen, Kim Nhat Minh Nguyen, Van Duc Vu, Van-Danh Le, Hoang Huy Le, Dinh Tuan Nguyen et al.

Humanoid robots increasingly require multi-modal understanding for natural interaction with humans. Despite the prominence of vision-language models, they generally assume textual rather than the more natural speech inputs. In this paper, we investigate whether a well-established text-conditioned model can be transferred to speech in a data-efficient manner. Using ALBEF as a case study, we conduct diagnostic analyses showing that a lightweight MLP-based projector effectively adapts it to speech, while preserving semantic discrimination and robustness. Motivated by these findings, we introduce…

---

## 📅 2026-07-28

### [Not Forgotten: Implementation and Evaluation of a Personalized Episodic Memory for the Humanoid Robot Head Kim](https://arxiv.org/abs/2607.24190v1)

- **arXiv**: `2607.24190v1`  |  **提交日期**: 2026-07-27
- **作者**: Steve Aschenbrenner, Marcel Heisler, Thomas Sievers, Christian Becker-Asano

Social robots that rely on large language models for conversation are unable to retain information across sessions. This absence of memory violates social expectations, potentially preventing the formation of persistent relationships. This paper presents a lightweight episodic memory module that integrates vector-based semantic retrieval with an LLM-controlled dialog system, deployed on the humanoid robot head Kim. The module employs a hybrid scoring function combining cosine similarity with a memory strength metric to retrieve contextually relevant past interactions and inject them into the…

---

### [A Case Study on the Acceptance of a Humanoid Robotic Head Employed in Three Public Spaces](https://arxiv.org/abs/2607.24113v1)

- **arXiv**: `2607.24113v1`  |  **提交日期**: 2026-07-27
- **作者**: Marcel Heisler, Luca Randecker, Christian Becker-Asano

Previous research has shown that a human-like robot's acceptance heavily depends on the setting in which it operates and its ability to perform relevant tasks. This paper, first, reports on how our robot processes natural language to generate a multimodal, verbal response integrating emotional expressions based on an emotion simulation backend. Then, it describes how visitors were invited to speak with our robot in their own language at three different, public locations, where the robot was running continuously for several days. The TAM2 questionnaire results reveal that on average users were…

---

### [Learning Reusable Hybrid Motion Priors for Humanoid Locomotion from Motion Imitation](https://arxiv.org/abs/2607.24083v1)

- **arXiv**: `2607.24083v1`  |  **提交日期**: 2026-07-27
- **作者**: Valerio Belli, Valerio Modugno, Enrico Mingo Hoffman, Fabio Amadio

Reinforcement learning can produce robust humanoid controllers, but each new task is typically trained as a separate policy with its own reward design and training process. Motion imitation provides an alternative source of motor competence by training policies to track retargeted human motions, yet the resulting controllers remain reference trackers and are not directly usable as task policies. We propose a three-stage pipeline that turns motion-imitation skills into a reusable hybrid motion prior (HMP) for humanoid locomotion. First, an expert policy is trained to imitate retargeted human…

---

### [PRISM: Polynomial Representations for Interaction-Structured Motor Control](https://arxiv.org/abs/2607.23473v1)

- **arXiv**: `2607.23473v1`  |  **提交日期**: 2026-07-26
- **作者**: Seung Hyun Lee, Stella X. Yu

Robot policies are typically MLPs mapping observations to actions. Yet robot observations are physical variables, and many action-relevant cues arise not from individual variables but from their interactions; power, inertial effects, contact, slip, and compliance depend on products among observable signals. We introduce PRISM, a policy representation that makes polynomial interactions among observable physical variables explicit, learnable, and compact. Rather than listing all polynomial terms, PRISM uses a factorized polynomial module to expose higher-order interaction features efficiently.…

---

### [Real2Sim2Real for Vision-Language-Action Manipulation: An AMD ROCm-Based Pipeline](https://arxiv.org/abs/2607.22997v1)

- **arXiv**: `2607.22997v1`  |  **提交日期**: 2026-07-25
- **作者**: Qing Yang, Xun Wang, Ziguan Wang, Zhenjiang Li, Hongqiang Wang, Dongdong Weng

Physical AI -- the integration of large vision-language-action (VLA) models with embodied agents that act in the real world -- has emerged as the next major frontier for AI, echoed by industry leaders such as Jensen Huang (``the next big thing is Physical AI, AI with a body,'' GTC Paris, June 2025) and Dr. Lisa Su (`we're entering the world of Physical AI ... this is where AI enters the real world,' CES 2026). This paper presents an end-to-end, fully AMD-accelerated technology stack for embodied manipulation, spanning data-center training silicon, Radeon PRO simulation/rendering GPUs, and…

---

## 📅 2026-07-23

### [Towards Miniature Humanoid Tele-Loco-Manipulation Using Virtual Reality and Reinforcement Learning](https://arxiv.org/abs/2607.20399v1)

- **arXiv**: `2607.20399v1`  |  **提交日期**: 2026-07-22
- **作者**: Nicolas Kosanovic, Jordan Dowdy, Jean Chagas Vaz

Full-sized humanoid robot capabilities have grown exponentially in recent years, aiming towards general-purpose deployment in human environments. A popular control method used by manufacturers utilizes Virtual Reality for upper-body teleoperation and Reinforcement Learning for lower-body balance and locomotion control. As a result, a single remote operator can see, manipulate, and navigate about a real, distant physical environment. This powerful control stack is often relegated to expensive full-sized robots, many of which are inaccessible to the research community. Miniature humanoids are…

---

### [Closing the Lab-to-Store Gap: A Data-Efficient Post-Training and Experience-Driven Learning VLA Framework for Retail Humanoids](https://arxiv.org/abs/2607.20345v1)

- **arXiv**: `2607.20345v1`  |  **提交日期**: 2026-07-22
- **作者**: Roger Sala Sisó, Tiago Silvério, Jakob Sand, Tran Nguyen Le

Closing the gap between benchmark performance and reliable real-world operation remains a central challenge for Vision-Language-Action (VLA) humanoid robots, which must handle execution errors, distribution shifts, and environmental variability. This paper presents DEED (Data-Efficient Post-Training and Experience-Driven Learning), a systems-level approach evaluated on a supermarket chip-restocking task using a Unitree G1-Edu humanoid robot and the GR00T N1.6 foundation model. DEED comprises three key components: (1) a data-efficient post-training pipeline with control-frequency alignment,…

---

### [ReferTrack: Referring Then Tracking for Embodied Visual Tracking](https://arxiv.org/abs/2607.20061v1)

- **arXiv**: `2607.20061v1`  |  **提交日期**: 2026-07-22
- **作者**: Hanjing Ye, Tianle Zeng, Jiazhao Zhang, Shaoan Wang, Zibo Zhang, Weisi Situ et al.

Embodied visual tracking (EVT) requires a mobile agent to continuously follow a specific target described in natural language using only onboard vision. While recent vision-language-action (VLA) policies unify target identification and trajectory planning, their chain-of-thought (CoT) reasoning often operates in abstract spatial latents that are difficult to supervise and weakly aligned with explicit image-space detections. To address this, we introduce ReferTrack, a referring-then-tracking paradigm that grounds EVT using a single forward-facing camera. Our model first selects the target from…

---

## 📅 2026-07-22

### [Motion Primitive Discovery in a Humanoid Robot via Self-Organising Maps for Phase Recognition](https://arxiv.org/abs/2607.18737v1)

- **arXiv**: `2607.18737v1`  |  **提交日期**: 2026-07-21
- **作者**: Radovan Gregor, Igor Farkaš

Understanding the computational basis of action recognition is a central challenge in social cognition as well as in human-robot interaction. Inspired by the Mirror Neuron System (MNS), we propose a two-level architecture for motor primitive discovery and online phase recognition applied to the NICO humanoid robot. At the first level, two Self-Organising Maps (SOMs) learn topographic representations of arm kinematics (A-SOM) and hand kinematics (H-SOM) from simulated trials covering seven motor actions. The maps are trained on non-redundant features identified through hierarchical correlation…

---

## 📅 2026-07-21

### [Optimization of sim-to-real transfer in the humanoid robot NICO](https://arxiv.org/abs/2607.18210v1)

- **arXiv**: `2607.18210v1`  |  **提交日期**: 2026-07-20
- **作者**: Juraj Gavura, Igor Farkaš

Robotic grasping requires accurate coordination between visual perception, object localization, inverse kinematics, and hand control. However, when movements planned in simulation are executed on a physical robot, the sim-to-real gap can cause small positioning errors that prevent successful grasping. In our previous work, we introduced a low-cost haptic calibration method that improved 2D reaching accuracy of the humanoid robot NICO. In this paper, we extend this approach from reaching to tabletop object grasping by adding YOLO-based object and hand detection, stereo vision-based…

---

### [Imitation of Arm Gestures by the Semi-Humanoid Robot NICO](https://arxiv.org/abs/2607.18197v1)

- **arXiv**: `2607.18197v1`  |  **提交日期**: 2026-07-20
- **作者**: Anastasiya Ihnatovich, Igor Farkaš

Seamless human-robot interaction (HRI) requires a number of perceptual and motor abilities from the robot, one of them being the imitation of human gestures. Humanoid robots have an advantage in HRI thanks to their anthropomorphic features. In this work, we develop a system for imitation of human arm gestures by the semi-humanoid robot NICO based on analytical geometry and a pretrained MediaPipe pose-estimation model. For each input RGB frame, 3D coordinates of relevant human body landmarks, including arm joints and hand keypoints, are obtained using the MediaPipe framework. Joint angles are…

---

### [From Sign Language Generation to Humanoid Execution: Vision-Language Guided Retargeting with Collision Mitigation](https://arxiv.org/abs/2607.17769v1)

- **arXiv**: `2607.17769v1`  |  **提交日期**: 2026-07-20
- **作者**: Nabeela Khan, Bowen Wu, Runwu Shi, Benjamin Yen, Takeshi Ashizawa, Carlos Toshinori Ishi et al.

Recent sign language generation (SLG) systems increasingly output dense 3D body representations, which better preserve full-body kinematics and geometry for downstream embodiment on humanoid robots. However, these generated motions frequently exhibit self-intersections such as hand-hand and hand-torso penetration. While such artifacts may be tolerated in offline rendering, they become critical in humanoid execution as they lead to infeasible inverse-kinematics (IK) solutions, collisions, and unstable retargeted trajectories. We present a system-level framework that bridges SLG outputs to…

---

### [Articulated Humanoid Head for a Robot Receptionist Capable of Natural Human Interaction](https://arxiv.org/abs/2607.17042v1)

- **arXiv**: `2607.17042v1`  |  **提交日期**: 2026-07-19
- **作者**: Tharusha Fonseka, Charuka Bandara, Moshintha Hewavitharana, Melisa Arukgoda, Wageesha N. Manamperi, Udaya S. K. Perera Miriya Thanthrige et al.

Humanoid robots have become increasingly popular in applications such as social interaction, education, and service roles, which drives the need for more natural and efficient human-robot interactions. However, currently available humanoid heads often face limitations, including high costs, mechanical complexity, and limited adaptability across diverse environments. To address these challenges, we present an articulated humanoid robot head designed for a receptionist role, integrating a mechanical structure with 21 degrees of freedom (DoF), including mechanisms for the mouth, eyes, eyebrows,…

---

## 📅 2026-07-20

### [Handroid: Bridging Dexterous Hand and Humanoid](https://arxiv.org/abs/2607.16187v1)

- **arXiv**: `2607.16187v1`  |  **提交日期**: 2026-07-17
- **作者**: Ruogu Li, Chenyang Ma, Sikai Li, Zhenyu Wei, Yunchao Yao, Haochen Shi et al.

Dexterous hands and humanoid robots are typically developed as distinct embodiments: the former enable contact-rich manipulation at the object scale, whereas the latter provide mobility and whole-body interaction in human-centered environments. We introduce \textbf{Handroid}, a desktop-scale dual-embodiment robot that integrates both capabilities within a single reconfigurable platform. Handroid reuses one 27-DoF electromechanical body as either a dexterous hand or a desktop humanoid, measuring 0.33 m in height and 2.05 kg in weight. In the dexterous hand embodiment, 20 DoFs form an…

---

### [PACE: Persona Adaptation through Conversational Elicitation in Human-Robot Interaction](https://arxiv.org/abs/2607.15579v1)

- **arXiv**: `2607.15579v1`  |  **提交日期**: 2026-07-17
- **作者**: Peizhen Li, Longbing Cao, Megani Rajendran, Timothy Liu, Aik Beng Ng, Simon See

Equipping humanoid robots with coherent and adaptable personas is crucial for fostering natural, engaging, and trustworthy human-robot interaction (HRI). However, existing approaches often rely on static, hard-coded identities that lack the flexibility to adapt to individual user contexts. In this paper, we present PACE (Persona Adaptation through Conversational Elicitation), a novel framework for the interactive generation and deployment of structured personas on the Ameca humanoid robot. Our system introduces an Interactive Persona Elicitation Pipeline, enabling the robot to dynamically…

---

## 📅 2026-07-17

### [Scaling Behavior Foundation Model for Humanoid Robots](https://arxiv.org/abs/2607.15163v1)

- **arXiv**: `2607.15163v1`  |  **提交日期**: 2026-07-16
- **作者**: Weishuai Zeng, Kangning Yin, Xiaojie Niu, Shunlin Lu, Weixiang Zhong, Jiahe Chen et al.

Humanoid control requires natural whole-body coordination, precise real-time responses to control signals, and robust generalization across diverse environmental contexts, making it a cornerstone for generalist embodied agents. Behavior Foundation Models (BFMs) have recently emerged as a promising solution to address these challenges by leveraging large-scale behavioral data to achieve superior expressiveness, versatility and generalization. However, despite growing interest in scaling BFMs to further improve their capabilities, it remains unclear how key factors, including the learning…

---

### [An LLM-Based Automatic Sportscast Solution for Robot Soccer Matches](https://arxiv.org/abs/2607.14809v1)

- **arXiv**: `2607.14809v1`  |  **提交日期**: 2026-07-16
- **作者**: Francesco Petri, Michele Brienza, Daniele Nardi, Domenico Daniele Bloisi, Aldo Gangemi, Vincenzo Suriani

RoboCup has always been a scenario to develop systems that solve real-world problems. Driven by the main goal of playing against the 2050 FIFA World Cup champions, the RoboCup Soccer leagues need to constantly measure how the research community is progressing. Computing visual statistics from match videos is a crucial way to track this evolution. To address this challenge, this paper introduces a fully autonomous, real-time sports commentator for RoboCup matches. By bridging the gap between raw kinematic tracking and natural language generation, our neuro-symbolic architecture extracts…

---

### [Semantic Audio-driven Understanding for Dynamic Humanoid Whole Body Control](https://arxiv.org/abs/2607.14182v1)

- **arXiv**: `2607.14182v1`  |  **提交日期**: 2026-07-15
- **作者**: J. M. A. Marcelo, M. Brienza, E. Bugli, L. Comito, D. Nardi, D. D. Bloisi et al.

Recent advances in humanoid robotics and reinforcement learning have enabled the acquisition of highly expressive whole-body motion policies. However, most robotic performances remain based on pre-scripted sequences or externally triggered behaviors, limiting autonomy and responsiveness to dynamic environments. In this work, we introduce a novel multi-modal orchestration framework for semantic audio-driven humanoid control, enabling robots to autonomously select and execute appropriate motion skills in real time. The system processes continuous audio streams and routes them into music or…

---

## 📅 2026-07-16

### [The Nonsmooth Impact Direction (NSID) of Robotic Systems](https://arxiv.org/abs/2607.13768v1)

- **arXiv**: `2607.13768v1`  |  **提交日期**: 2026-07-15
- **作者**: Annika Kirner, Christian Ott

Collisions of rigid-link robots and rigid environments are often modeled as instantaneous events. Under this idealization, the impact forces become impulsive and the system velocities nonsmooth. In this work, we systematically analyze pre- and post-impact velocities focusing on what we refer to as the nonsmooth impact direction (NSID). We show that it is a characteristic direction of a robotic impact and largely independent of contact properties. The results are directly applicable to large classes of backdrivable robotic systems with rigid links. We address particularities of systems with…

---

### [EgoHTR: Egocentric 4D Demonstrations of Human Terrain Traversal](https://arxiv.org/abs/2607.13472v1)

- **arXiv**: `2607.13472v1`  |  **提交日期**: 2026-07-15
- **作者**: Alex Brandes, Haig Conti Georges Sajelian, Manthan Patel, Dominik Hollidt, Chenhao Li, Matthias Heyrman et al.

Deploying humanoid robots in unstructured terrain remains an open problem. While classic reinforcement learning struggles with the sheer complexity of real-world interactions, more promising methods leveraging human priors remain limited to models lacking contextual awareness. The restricted motion synthesis is a direct consequence of existing dataset pipelines failing to capture human-scene sequences in challenging environments. To bridge this gap between humanoid learning and scene reconstruction, we introduce the Egocentric Human-Terrain Reconstruction (EgoHTR) dataset. We develop and…

---

## 📅 2026-07-15

### [Vision-Based Dribbling for Humanoid Soccer via Privileged Representation Learning](https://arxiv.org/abs/2607.12702v1)

- **arXiv**: `2607.12702v1`  |  **提交日期**: 2026-07-14
- **作者**: Flavio Maiorana, Valerio Spagnoli, Eugenio Bugli, Flavio Volpi, Daniele Affinita, Vincenzo Suriani et al.

Recent advances in humanoid robotics have highlighted the importance of deployable loco-manipulation skills. Dribbling a soccer ball while evading active opponents requires simultaneous balance, precise ball control, and awareness of a dynamic adversary under onboard sensing and real-time constraints. Existing approaches typically separate perception and motion, which can be effective in controlled settings but may fail under occlusions, fast ball movements, and complex opponent interactions, since perception is not directly optimized for control. We propose an integrated approach in which a…

---

### [GaitSpan: Growing Humanoid Locomotion from Walking to Running](https://arxiv.org/abs/2607.12114v1)

- **arXiv**: `2607.12114v1`  |  **提交日期**: 2026-07-13
- **作者**: Kwan-Yee Lin, Zilin Wang, Janelle J. Liu, Stella X. Yu

A humanoid that can walk should not relearn locomotion from scratch to jog or run. Yet current approaches often obtain gait diversity by prescribing gait schedules, imitating motion clips, training experts to switch between or distilling skills into one policy. These strategies can produce impressive behaviors, but offer limited flexibility across continuous speed commands, terrains, and morphologies. We study skill growth with GaitSpan, a framework that expands a pretrained, basic walking policy into faster locomotion. It treats walking as a seed skill: reusable motor structure for balance,…

---

### [DA-Nav: Direction-Aware City-Scale Vision-Language Navigation](https://arxiv.org/abs/2607.11638v2)

- **arXiv**: `2607.11638v2`  |  **提交日期**: 2026-07-13
- **作者**: Ye Yuan, Kehan Chen, Xinqiang Yu, Wentao Xu, Heng Wang, Libo Huang et al.

City-scale outdoor navigation is currently hindered by the heavy reliance on dense maps or costly navigation supervision. In this work, we introduce a novel paradigm for leveraging directional instructions from commercial navigation tools (e.g., Google Maps). To bridge the gap between commercial instructions and executable navigation actions, while mitigating long-horizon error accumulation through robust trajectory recovery, we propose DA-Nav, a Direction-Aware vision-language Navigation framework that reformulates navigation as a discrete spatial grounding problem on the egocentric 2D image…

---

### [SKooP: Symmetric Koopman Predictions for Faster and More Generalizable Legged Robot Locomotion with Reinforcement Learning](https://arxiv.org/abs/2607.11624v2)

- **arXiv**: `2607.11624v2`  |  **提交日期**: 2026-07-13
- **作者**: Evelyn D'Elia, Weishu Zhan, Giulio Turrisi, Giulio Romualdi, Giuseppe L'Erario, Raffaello Camoriano et al.

Reinforcement learning (RL) algorithms classically suffer from poor sample efficiency. In robotics, a recent line of work has emerged addressing this problem by encoding physics priors in the learning process. However, most of these approaches are validated on well-defined, low-dimensional benchmark systems rather than high-dimensional robots with complex nonlinear dynamics. In this paper, we introduce \textit{SKooP (Symmetric Koopman Predictions)}, an approach combining the advantages of morphological symmetries with those of a Koopman model learned via autoencoder to enhance policy…

---

## 📅 2026-07-14

### [Robust bipedal locomotion on flowable slopes via foot-driven terrain manipulation](https://arxiv.org/abs/2607.11855v1)

- **arXiv**: `2607.11855v1`  |  **提交日期**: 2026-07-13
- **作者**: Deniz Kerimoglu, Junnosuke Kamohara, Jiyeon Maeng, Ziwon Yoon, Seth Hutchinson, Ye Zhao et al.

Bipedal robots are challenging to control because they operate close to instability, where small variations in foot-terrain contact can rapidly destabilize locomotion. On rigid terrain, bipedal robots mitigate this fragility by using well-established contact mechanics and control strategies. On flowable surfaces such as granular slopes, foot contact can induce large surface deformations and solid-fluid-like transitions, coupling terrain effects with robot dynamics, leading to underperformance or failure. This is partly due to the lack of reliable methods to represent the dynamics of flowable…

---

### [Requirement-Driven Design of Whole-Body Social Tactile Sensing via Virtual Human-Robot Interaction](https://arxiv.org/abs/2607.11690v1)

- **arXiv**: `2607.11690v1`  |  **提交日期**: 2026-07-13
- **作者**: Dakarai Crowder, Ruohan Zhang, Alexis E. Block, Wenzhen Yuan

Tactile sensing for social-physical human-robot interaction (spHRI) is designed in a hardware-driven manner, where predefined sensor configurations constrain coverage, spatial resolution, and the range of recognizable gestures. We propose a requirement-driven framework that derives sensing requirements, specifically spatial resolution and placement, directly from interaction data. Using a VR-based platform with haptic feedback, we collected high-resolution whole-body contact distributions across multiple social scenarios, from which we identified nine recurring social touch gestures. Eight…

---

### [DA-Nav: Direction-Aware City-Scale Vision-Language Navigation](https://arxiv.org/abs/2607.11638v1)

- **arXiv**: `2607.11638v1`  |  **提交日期**: 2026-07-13
- **作者**: Ye Yuan, Kehan Chen, Xinqiang Yu, Wentao Xu, Heng Wang, Libo Huang et al.

City-scale outdoor navigation is currently hindered by the heavy reliance on dense maps or costly navigation supervision. In this work, we introduce a novel paradigm for leveraging directional instructions from commercial navigation tools (e.g., Google Maps). To bridge the gap between commercial instructions and executable navigation actions, while mitigating long-horizon error accumulation through robust trajectory recovery, we propose DA-Nav, a Direction-Aware vision-language Navigation framework that reformulates navigation as a discrete spatial grounding problem on the egocentric 2D image…

---

### [Breaking the 15% Barrier: A Real-World Data-Driven System for Proactive Social Robot Triggered by User Nonverbal Cues](https://arxiv.org/abs/2607.11633v1)

- **arXiv**: `2607.11633v1`  |  **提交日期**: 2026-07-13
- **作者**: Yuga Yano, Yuki Okafuji, Ryo Miyoshi, Sanae Yamashita, Yoshiki Ohira

Service robots in retail stores increasingly rely on cascaded speech pipelines (STT-LLM-TTS), yet many customer-robot interactions are initiated or guided by nonverbal behaviors such as approaching, waving, pointing, or showing items. This paper studies such cues in a real-world store deployment with a teleoperated humanoid robot and shows that a non-negligible portion of robot turns are triggered by nonverbal behaviors rather than spoken input, revealing a limitation of audio-only dialogue systems. In a 6-day in-the-wild deployment, 15.3\% of robot utterances were initiated by users'…

---

### [SKooP: Symmetric Koopman Predictions for Faster and More Generalizable Legged Robot Locomotion with Reinforcement Learning](https://arxiv.org/abs/2607.11624v1)

- **arXiv**: `2607.11624v1`  |  **提交日期**: 2026-07-13
- **作者**: Evelyn D'Elia, Weishu Zhan, Giulio Turrisi, Giulio Romualdi, Giuseppe L'Erario, Raffaello Camoriano et al.

Reinforcement learning (RL) algorithms classically suffer from poor sample efficiency. In robotics, a recent line of work has emerged addressing this problem by encoding physics priors in the learning process. However, most of these approaches are validated on well-defined, low-dimensional benchmark systems rather than high-dimensional robots with complex nonlinear dynamics. In this paper, we introduce \textit{SKooP (Symmetric Koopman Predictions)}, an approach combining the advantages of morphological symmetries with those of a Koopman model learned via autoencoder to enhance policy…

---

### [WarpMPC: Large-Batch MPC on GPU via ADMM with Unrolled $LDL^\top$ Factorization](https://arxiv.org/abs/2607.11603v1)

- **arXiv**: `2607.11603v1`  |  **提交日期**: 2026-07-13
- **作者**: Henrik Hose, Se Hwan Jeon, Charles Khazoom, Sangbae Kim, Sebastian Trimpe

This paper introduces numerical optimizations for maximizing throughput on GPU when solving large batches (10,000 to over 100,000) of sequential quadratic programming (SQP) iterations, where all problems have the same structure. The optimizations are implemented in a toolbox WarpMPC for model-predictive control (MPC) in JAX and Warp. Based on the insight that all MPC problem instances in a batch share the same sparsity in time, cost, and constraints, we propose unrolling sparse linear factorizations and solves, which dominate alternating direction method of multipliers (ADMM) solver runtime.…

---

### [Learning Roller-Skating Motions of Humanoid Robots Based on Adversarial Motion Priors](https://arxiv.org/abs/2607.10815v1)

- **arXiv**: `2607.10815v1`  |  **提交日期**: 2026-07-12
- **作者**: Yunkang Cheng, Yutong Wu, Menghan Li, Shihe Zhou, Mingguo Zhao

Humanoid roller-skating is difficult because the robot must coordinate whole-body balance, rolling contacts, and velocity-dependent posture regulation. This paper presents an adversarial motion prior based reinforcement learning framework for two humanoid roller-skating gaits: Pump Glide skating and Push Glide skating. The two gait datasets are collected independently through motion capture and retargeted to the humanoid robot separately. The retargeted data are then smoothed and resampled into reference motion states for AMP training. The two gaits are learned by independent AMP training…

---

## 📅 2026-07-13

### [Effects of Robotic Touch on Older Users During Walking Guidance by a Humanoid Robot](https://arxiv.org/abs/2607.09323v1)

- **arXiv**: `2607.09323v1`  |  **提交日期**: 2026-07-10
- **作者**: Leonie Leven, Marko Ackermann, Christian Werner, Melina Schmetterer, Theresa Buchner, Monika Eckstein et al.

The shortage of healthcare staff is a challenge in geriatric care. To address this, robots can be integrated into care settings to provide assistance and emotional support. A promising application is walking guidance, particularly benefiting older adults as navigation skills deteriorate with aging. As walking guidance involves direct contact, the aim of this study is to understand how older adults perceive and respond to different touch modes during guided walking. 24 older adults (68 - 88 yrs.) walked four times a ten-meter trajectory guided by the robot TIAGo Pro in four contact conditions:…

---

## 📅 2026-07-10

### [ARDY: Autoregressive Diffusion with Hybrid Representation for Interactive Human Motion Generation](https://arxiv.org/abs/2607.08741v1)

- **arXiv**: `2607.08741v1`  |  **提交日期**: 2026-07-09
- **作者**: Kaifeng Zhao, Mathis Petrovich, Haotian Zhang, Tingwu Wang, Siyu Tang, Davis Rempe

Generating realistic 3D human motions in real-time within interactive applications is key for animation, simulation, and humanoid robotics. While recent offline motion generation approaches offer precise control via text and kinematic constraints, they lack the inference speed required for interactive settings. Conversely, existing online methods enable real-time synthesis but often sacrifice controllability or struggle with complex text semantics and long-horizon goals due to limited context windows. In this work, we introduce ARDY, a streaming generation framework that bridges this gap by…

---

### [In vivo feasibility study of humanoid robots in surgery](https://arxiv.org/abs/2607.07972v1)

- **arXiv**: `2607.07972v1`  |  **提交日期**: 2026-07-08
- **作者**: Zekai Liang, Nikita Thareja, Peihan Zhang, Calvin Joyce, Soofiyan Atar, Florian Richter et al.

Recent advances in actuation, control and learning have rapidly pushed humanoid robots from a distant vision towards near-term real-world deployment. Healthcare is a particularly pressing domain, in which staffing shortages and increasing care demand are widening the gap between clinical workload and available skilled labour. Although current automation has largely focused on digital and logistical tasks, much hospital work remains embodied, requiring mobility, manipulation and safe interaction in human-designed environments. Humanoid form factors offer unique potential, particularly for…

---

### [Physics-Guided Biomechanical Gait Adaptation for Humanoid Locomotion on Extreme Sloped Terrains](https://arxiv.org/abs/2607.07830v1)

- **arXiv**: `2607.07830v1`  |  **提交日期**: 2026-07-08
- **作者**: Xuanyu Chen, Mohan Liu, Dengchen Mei, Zhihao Gu, Haitian Zhang, Kaimin Mao et al.

Model-free reinforcement learning has enabled impressive humanoid locomotion; however, control on steep slopes remains largely unexplored. Unlike flat or discrete terrains, sloped terrains impose a persistent gravitational bias that demands simultaneous stability and posture control. Consequently, under generic reward formulations, policies can converge to slow, conservative low-center-of-mass (CoM) crouched gaits. In this work, we propose a novel two-stage physics-guided framework, dubbed HumoSlope, dedicated to robust humanoid locomotion on diverse sloped terrains. Specifically, Stage I…

---

## 📅 2026-07-09

### [Immersive Social Interaction with VR and LLM-Assisted Humanoids](https://arxiv.org/abs/2607.07430v1)

- **arXiv**: `2607.07430v1`  |  **提交日期**: 2026-07-08
- **作者**: Niraj Pudasaini, Geeta Chandra Raju Bethala, Pranav Doma, Anthony Tzes, Yi Fang

Humanoid robots can extend human presence to remote, constrained, or hazardous environments, but existing teleoperation interfaces often require physically demanding motion tracking or cognitively demanding low-level control. This paper presents an immersive teleoperation framework that integrates voice-controlled locomotion, VR-based manipulation, and bidirectional social interaction for whole-body humanoid control. Using Apple Vision Pro, the operator receives egocentric visual feedback, issues natural-language locomotion commands, and teleoperates the robot's arms and dexterous hands…

---

## 📅 2026-07-08

### [ThorArena: Benchmarking Humanoid Physical Interaction with Human Motion-Force Demonstrations](https://arxiv.org/abs/2607.06052v1)

- **arXiv**: `2607.06052v1`  |  **提交日期**: 2026-07-07
- **作者**: Chenhao Yu, Hongwu Wang, Weitao Zhang, Youhao Hu, Jiachen Zhang, Gangyang Li et al.

Humanoid robots are increasingly expected to perform contact-rich tasks that require not only accurate whole-body motion but also robust physical interaction with surrounding objects and humans. Although recent advances in humanoid motion imitation and whole-body control have achieved remarkable tracking performance, existing datasets and benchmarks primarily focus on kinematic motion while largely overlooking synchronized interaction forces. As a result, current evaluations fail to capture how external interaction forces affect tracking accuracy, stability, and control robustness. In this…

---

## 📅 2026-07-02

### [Labimus: A Simulation and Benchmark for Humanoid Dexterous Manipulation in Chemical Laboratory](https://arxiv.org/abs/2606.31037v2)

- **arXiv**: `2606.31037v2`  |  **提交日期**: 2026-06-30
- **作者**: Yuhan Wu, Zhao Jin, Tao Li, Yuheng Zhang, Zhichao Wang, Shuo Wang et al.

Laboratory automation has made remarkable progress through robotic platforms and AI-driven scientific reasoning. However, many laboratory operations (e.g., solid--solid transfer) remain inherently dynamic and require real-time adaptation to different materials and experimental conditions. Such precision-critical manipulations are difficult to standardize, motivating the use of humanoid robots with dexterous hands. Despite this opportunity, no existing benchmark evaluates humanoid manipulation in precision-critical laboratory environments. We present Labimus, to our knowledge, the first…

---

## 📅 2026-07-01

### [RoboTacDex: A Dexterous Visual-Tactile-Action Dataset for Humanoid Manipulation](https://arxiv.org/abs/2606.31836v1)

- **arXiv**: `2606.31836v1`  |  **提交日期**: 2026-06-30
- **作者**: Xinyi Wang, Donghan Li, Zi'Ang Chen, Chong Yu, Chen Xin, Peng Ye et al.

In the field of robot learning, large-scale and diverse demonstration trajectories provide the fundamental basis for enhancing robotic manipulation ability. We introduce RoboTacDex, a large, multi-modal, and diverse dataset of dexterous manipulation behaviors performed with a humanoid robot. Built on the publicly accessible humanoid robot Unitree G1, RoboTacDex consists of 6k trajectories covering 19 tasks, 23 skills, and interactions with 22 objects. RoboTacDex provides comprehensive records including multi-view RGB and depth information, tactile feedback, and detailed semantic annotations.…

---

### [Reinforcement Learning-Based Control for an Inline Skating Humanoid Robot](https://arxiv.org/abs/2606.31807v1)

- **arXiv**: `2606.31807v1`  |  **提交日期**: 2026-06-30
- **作者**: Ethan Marot, Thomas Bi, Clemens Schwarke, Victor Klemm, Marco Hutter, Raffaello D'Andrea

As humanoid robots become increasingly dynamic, coupling them with reinforcement learning offers a promising approach to solving the complex, underactuated mechanics of passive inline skating. Equipping a humanoid robot with passive inline skating wheels presents an opportunity to combine the versatile agility of humanoids with the high-speed, energy-efficient locomotion strategies utilized by human skaters. In this paper, we train and deploy a reinforcement learning control policy that enables novel locomotion strategies for a humanoid robot modified to equip consumer inline skates instead…

---

### [FastDSAC: Enhancing Policy Plasticity via Constrained Exploration for Scalable Humanoid Locomotion](https://arxiv.org/abs/2606.31691v1)

- **arXiv**: `2606.31691v1`  |  **提交日期**: 2026-06-30
- **作者**: Guanchen Lu, Yajuan Dun, Yi Zhou, Letian Tao, Jingliang Duan, Jie Li et al.

Scalable reinforcement learning has popularized high-throughput sampling architectures, which significantly compresses the training time for off-policy methods in robotic locomotion. However, the rapid increase of data volume and update frequency undermines the stability of value-based methods and diminishes the plasticity of policy networks. To address these challenges, this work presents FastDSAC, a fast and high-performance variant of the Distributional Actor-Critic algorithm designed for parallel sampling scenarios. Specifically, we introduce a truncated Gaussian distribution to…

---

### [Labimus: A Simulation and Benchmark for Humanoid Dexterous Manipulation in Chemical Laboratory](https://arxiv.org/abs/2606.31037v1)

- **arXiv**: `2606.31037v1`  |  **提交日期**: 2026-06-30
- **作者**: Yuhan Wu, Zhao Jin, Tao Li, Yuheng Zhang, Zhengping Che, Jian Tang et al.

Laboratory automation has made remarkable progress through robotic platforms and AI-driven scientific reasoning. However, many laboratory operations (e.g., solid--solid transfer) remain inherently dynamic and require real-time adaptation to different materials and experimental conditions. Such precision-critical manipulations are difficult to standardize, motivating the use of humanoid robots with dexterous hands. Despite this opportunity, no existing benchmark evaluates humanoid manipulation in precision-critical laboratory environments. We present Labimus, to our knowledge, the first…

---

## 📅 2026-06-30

### [X-Morph: Human Motion Priors for Scalable Robot Learning Across Morphologies](https://arxiv.org/abs/2606.30290v1)

- **arXiv**: `2606.30290v1`  |  **提交日期**: 2026-06-29
- **作者**: Ritwik Sharma, Shivam Sood, Arhaan Jain, Shyam Charan Kesavamoorthi, Chengyang He, Guillaume Sartoretti

Recent progress in humanoid behavior models has been driven in large part by abundant human motion data, but comparable motion data is scarce for non-humanoid legged robots such as quadrupeds, hexapods, and quadruped manipulators. A promising alternative is to repurpose human motion across embodiments; however, direct retargeting often produces motions that are visually plausible yet physically inconsistent or difficult to track under robot dynamics. We present X-Morph, a human-motion-to-robot-behavior pipeline that converts human motion into deployable locomotion and loco-manipulation…

---

## 📅 2026-06-29

### [Booster Lab: A Data-Centric Pipeline for Learning Deployable Humanoid Locomotion Policies](https://arxiv.org/abs/2606.27813v1)

- **arXiv**: `2606.27813v1`  |  **提交日期**: 2026-06-26
- **作者**: Penghui Chen, Tinglong Zheng, Yufeng Zhang, Mingguo Zhao

Humanoid robot motion learning requires not only task-oriented control policies but also physically feasible and natural behaviors that can be transferred to real robots. However, robot-feasible motion data are often scarce: raw human demonstrations may be incompatible with the robot morphology, open-source clips vary in quality, and simulation-collected robot trajectories still require feasibility checking. To address these challenges, we propose a data-centric training and deployment pipeline that integrates motion data curation, real-to-sim model adaptation, AMP-based reinforcement…

---

### [CWI: Composite Humanoid Whole-Body Imitation System for Loco-manipulation](https://arxiv.org/abs/2606.27676v1)

- **arXiv**: `2606.27676v1`  |  **提交日期**: 2026-06-26
- **作者**: Wenqi Ge, Junde Guo, Zhen Fu, Shunpeng Yang, Jiayu Chen, Hua Chen

Achieving everyday tasks with humanoid robots requires coordinating stable locomotion with versatile manipulation. However, existing whole-body controllers still face significant challenges. Methods trained solely via command sampling, without motion-capture (MoCap) data, often struggle with sparse rewards and require carefully tuned curricula to converge. This is especially problematic for upper-body control, where the resulting motions deviate from human-like statistics and degrade whole-body coordination. Conversely, approaches that imitate full-body MoCap data suffer from dataset…

---

## 📅 2026-06-27

### [HumanoidUMI: Bridging Robot-Free Demonstrations and Humanoid Whole-Body Manipulation](https://arxiv.org/abs/2606.27239v1)

- **arXiv**: `2606.27239v1`  |  **提交日期**: 2026-06-25
- **作者**: Hongwu Wang, Chenhao Yu, Youhao Hu, Jiachen Zhang, Yuanyuan Li, Shaqi Luo

High-quality demonstration data are essential for humanoid robot skill learning, especially for whole-body behaviors that require coordinated perception, locomotion, and manipulation. Existing data-collection methods largely rely on robot teleoperation, which is constrained by hardware accessibility, operator expertise, and limited efficiency. Inspired by the Universal Manipulation Interface (UMI), we propose HumanoidUMI, a portable and robot-free framework for humanoid whole-body data collection. HumanoidUMI uses lightweight VR devices and UMI-inspired grippers to collect sparse human…

---

### [Identifying the Unknown: Prompt-Free Open Vocabulary Anomaly Recognition for Robot-Object Interaction](https://arxiv.org/abs/2606.26829v1)

- **arXiv**: `2606.26829v1`  |  **提交日期**: 2026-06-25
- **作者**: Philipp Allgeuer, Jan-Gerrit Habekost, Stefan Wermter

Robots operating in real-world environments must in general be able to recognize previously unseen objects. As robotic systems move toward open-world autonomy, there is a growing, yet largely unmet, need for open vocabulary object detectors that are prompt-free and efficient enough for continuous deployment. We present AnomNOVIC, a two-stage known-workspace framework that combines a masked autoencoder (MAE) trained for anomaly detection, with NOVIC, a powerful real-time prompt-free open vocabulary image classifier. The MAE produces generic object-agnostic bounding boxes, allowing NOVIC to…

---

### [PressMimic: Pressure-Guided Motion Capture and Control for Humanoid Robot Imitation](https://arxiv.org/abs/2606.26741v1)

- **arXiv**: `2606.26741v1`  |  **提交日期**: 2026-06-25
- **作者**: Yi Lu, Shenghao Ren, Tianyu Xiong, Zhaoxiang Li, Jiaqi Li, He Zhang et al.

Humanoid motion imitation requires not only accurate perception of human kinematics but also faithful reproduction of physical interactions with the environment. However, existing pipelines rely primarily on vision-based motion capture and kinematic imitation, largely ignoring contact dynamics, leading to artifacts such as foot sliding, floor penetration, and unstable behaviors. In this work, we revisit humanoid motion imitation from the perspective of physical grounding and leverage pressure as a unified modality across perception and control. We present PressMimic, a framework that…

---

### [A System for Fast, Resilient, and Adaptable Loco-Manipulation Behaviors on Humanoid Robots](https://arxiv.org/abs/2606.26425v1)

- **arXiv**: `2606.26425v1`  |  **提交日期**: 2026-06-24
- **作者**: Duncan William Calvert

Humanoid robots could take on physically demanding, hazardous, and repetitive work in spaces built for humans. However, a useful robot for these spaces must coordinate locomotion, whole body motion, perception, contact, and operator supervision. This thesis presents a robot-local, runtime-editable behavior authoring and runtime system. Our system strives to be maximally observable, predictable, and directable following Coactive Design principles developed during the DARPA Robotics Challenge. Our operator interface remains continuously synchronized to the robot for runtime authoring,…

---

### [TaskNPoint: How to Teach Your Humanoid to Hit a Backhand in Minutes](https://arxiv.org/abs/2606.26215v1)

- **arXiv**: `2606.26215v1`  |  **提交日期**: 2026-06-24
- **作者**: Blake Werner, Ilona Demler, Pietro Perona, Aaron D. Ames

How do we learn to hit a tennis backhand? Not from a thousand hours of tennis tournaments on TV - we work with a coach and practice. We argue this is also the right recipe for teaching dynamic skills to humanoid robots. This follows from a structural property of dynamic skills: the outcome is decided by a short, crucial portion of the trajectory - for a backhand, the ~20cm of racket travel around ball contact. Getting this interaction window right requires coordinating the whole motion, so that control, physics, and morphology act in concert. Learning thus reduces to mastering a handful of…

---

### [Learning Asynchronous Upper-body Task-space Trajectory Tracking Policy for Humanoid Robots](https://arxiv.org/abs/2606.25706v1)

- **arXiv**: `2606.25706v1`  |  **提交日期**: 2026-06-24
- **作者**: Yumeng Liu, Dongqi Wang, Jiyu Yu, Yijun Fan, Rong Xiong, Yue Wang

High-level humanoid planners often output sparse task-space, low-rate trajectories, whereas whole-body controllers run at high frequency. This creates temporal asynchrony between the planning and execution, and structural incompleteness for full-body control. We propose an asynchronous upper body task-space tracking framework for humanoids. A student policy is initialized by teacher-student distillation, conditioned on the full cached future trajectory and an execution-time index, and trained with a sliding-window global reward to reduce frame drift without explicit frame estimation. For…

---

### [WOLF-VLA: Whole-Body Humanoid Optimal Locomotion Framework for Vision-Language-Action Learning](https://arxiv.org/abs/2606.25591v1)

- **arXiv**: `2606.25591v1`  |  **提交日期**: 2026-06-24
- **作者**: Melya Boukheddimi, Omar Adjali, Daniel Sontag, Frank Kirchner

Vision-Language-Action (VLA) models have recently demonstrated strong generalization in robotic manipulation, yet their applicability to whole-body, contact-rich humanoid locomotion remains severely underexplored due to data scarcity, the absence of dynamically consistent demonstrations, and the difficulty of encoding optimality and safety in learning-based pipelines. This work introduces a unified framework WOLF-VLA that integrates whole-body optimal-control (OC) motion synthesis with large-scale multi-modal dataset to train VLAs capable of generating humanoid locomotion policies directly…

---

### [Self Capacitive Tactile Sensor System designed for Companion Robots](https://arxiv.org/abs/2606.25348v1)

- **arXiv**: `2606.25348v1`  |  **提交日期**: 2026-06-24
- **作者**: Mohsin Ali, Hidenobu Sumioka, Shuhei Ikemoto

Tactile sensing is essential for humanoid robots to achieve safe physical interaction, dexterous manipulation, and truly human-like responsiveness. However, the design of such systems remains challenging. Conventional approaches often suffer from complex multilayer structures, intricate wiring, high cost, and poor scalability, making it difficult to realize full-body tactile sensing with real-time, low-latency detection while maintaining minimal computational load on the robot's main processor. In this work, we present a simple, scalable and hardware friendly tactile sensing system for a…

---

