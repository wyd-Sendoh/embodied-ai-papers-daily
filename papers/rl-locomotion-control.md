# 强化学习运动控制 (RL Locomotion & Control)

_自动追踪 arXiv 最新论文，最新更新在最上方。_

## 📅 2027-01-01

### [Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms](https://arxiv.org/abs/2612.51061v1)

- **arXiv**: `2612.51061v1`  |  **提交日期**: 2026-12-31
- **作者**: Lunjun Zhang, Jimmy Ba

Humans develop a mechanistic model of the physical world through interpretable theories, and improve them with data using the scientific method. Video world models also improve with data, but store their knowledge in weights rather than verifiable symbolic laws. How can a physics simulator, which expresses such laws in code, learn from data as well? We show that a physics simulator can be evolved by minimizing next-frame prediction error on real-world robot videos, with agent swarms in place of gradient descent. The agents reconstruct a 3D world from past frames, unroll the robot's next…

---

### [AutoStriking: Agile and Autonomous Robot Tennis with Onboard Perception](https://arxiv.org/abs/2612.50881v1)

- **arXiv**: `2612.50881v1`  |  **提交日期**: 2026-12-31
- **作者**: Pengfei Guo, He Kong

A robot playing tennis must judge incoming shots while moving, even as its motion changes what it can observe and which strokes remain feasible on the next shot. We present AutoStriking, a legged manipulation system that learns to sustain rallies without a prescribed stroke for each shot. Two task rewards evaluate the swing and the outgoing ball. A generalized impact time lets us score alignment and normal closing speed for both hits and near misses. On contact, we compute a generalized return trajectory to score clearance and landing position even when the net stops the ball. We train a…

---

### [EchoLoco: Adapting Kinematic Motion Planners to Pre-Trained Humanoid Whole-Body Controllers](https://arxiv.org/abs/2612.50194v1)

- **arXiv**: `2612.50194v1`  |  **提交日期**: 2026-12-31
- **作者**: Siyuan Fan, Weijie Dong, Lijuan Ma, Xuefeng Lu, Fei Shi, Ling Liu et al.

Pairing a kinematic motion planner trained on human motion data with a pre-trained whole-body tracking controller, or tracker, gives humanoids natural gaits, but the tracker does not execute the plan exactly. Their tracking errors accumulate into drift and differ between trackers. Existing remedies fine-tune the planner or the tracker with reinforcement learning (RL) in simulation for every new tracker, or rely on external localization. We present EchoLoco, which adapts a single planner to a given tracker without modifying either network. The planner is conditioned on the remaining heading…

---

### [MixWorld: Sim-and-Real Co-Training for Robotic World Models](https://arxiv.org/abs/2612.47093v2)

- **arXiv**: `2612.47093v2`  |  **提交日期**: 2026-12-29
- **作者**: Lei Huang, Abhay Deshpande, Samuel M. Bateman, Edison Zhu, Muhammad Zubair Irshad, Sergey Zakharov et al.

Action-conditioned world models require training data spanning diverse interactions and camera viewpoints to generalize reliably, yet collecting such data at scale in the real world is challenging. Physics simulators offer a scalable alternative that can generate off-nominal interactions, such as retries and inter-object contacts, across diverse camera viewpoints. In this paper, we investigate whether large-scale simulation data can complement limited real-world data for training robotic world models. We present MixWorld, a family of world models jointly trained on real-world and simulated…

---

## 📅 2026-12-31

### [DS-TFCNet: style-invariant temporal reasoning under domain shift](https://arxiv.org/abs/2612.48380v1)

- **arXiv**: `2612.48380v1`  |  **提交日期**: 2026-12-30
- **作者**: Jose E. Lorenzo, Juan F. Quintero, Pedro R. Felix, Enrique D. Gallardo

Video temporal reasoning models are commonly evaluated on static-unbiased benchmarks such as CATER and Diving48, where background and object cues are controlled within each dataset. However, controlling static bias inside a single visual domain does not guarantee robustness to appearance and style distribution shifts at test time. In this paper, we investigate the generalization and robustness of Temporal Fully Connected Networks (TFCNets) under visual domain shifts. First, we introduce a content-preserving robustness benchmark suite, CATER-Style and Diving48-Style, constructed by…

---

### [RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks](https://arxiv.org/abs/2612.47917v1)

- **arXiv**: `2612.47917v1`  |  **提交日期**: 2026-12-30
- **作者**: Dooyeol Koh, Yeong Sang Park, Jieyeon Woo, Yerin Kim, Sungho Jung, Chang-Hyun Kim et al.

Deploying general-purpose service robots in everyday environments requires solving diverse, long-horizon tasks reliably with practical amounts of demonstration data. Monolithic end-to-end policies struggle with long-horizon compounding errors, whereas purely symbolic pipelines lack perceptual and execution adaptability. We present RoGeTA(Robot General Task AI), a hierarchical Real-to-Sim-to-Real agentic AI framework that integrates task data acquisition, physics-based scene virtualization, and physically grounded execution. Rather than relying on a single end-to-end policy for every decision,…

---

### [A Modular and Auditable Policy-to-Controller Contract for Learned Residual Motion on Industry Robot](https://arxiv.org/abs/2612.47760v1)

- **arXiv**: `2612.47760v1`  |  **提交日期**: 2026-12-30
- **作者**: Yichen Jiang, Tian Lyu, Hong Cheng, Jinzheng Dai, Zhi Zeng, Qingwei Ji et al.

Learning-based seam tracking remains vulnerable to the sim-to-real gap, where policies that perform reliably in simulation may fail when deployed on physical robots. Observation fields, task-space actions, coordinate frames, units, timing, command freshness, and controller ownership are often specified by different software layers. We present ABBpy as a modular, auditable, executable, and measurable policy-to- controller contract for executing a learned residual policy on an ABB robot. The contract fixes a Compact18 observation, bounded seam-frame residuals, sequence and acknowledgement…

---

### [One Trajectory, Whole-Body Control](https://arxiv.org/abs/2612.47406v1)

- **arXiv**: `2612.47406v1`  |  **提交日期**: 2026-12-29
- **作者**: Zhongxiang Lei, Jinyan Liu, Xuesong Li

AI agents increasingly invoke manipulation skills by specifying end-effector trajectories. How much information must an agent provide to control a humanoid? For the motions studied, one timed XYZ path for a wrist or ankle suffices. The agent gives the path in the initial upright frame. The policy tracks the selected endpoint in space and uses the other three as body-relative posture cues. In simulations with ideal proprioception, the robot estimates base displacement from joint and inertial signals without external motion capture. The agent prescribes no gait, base motion, joint trajectories…

---

### [Photorealism Is Overrated: Cheap 2.5D Synthesis Matches Path-Traced Rendering for SKU Recognition from Thumbnails](https://arxiv.org/abs/2612.47361v1)

- **arXiv**: `2612.47361v1`  |  **提交日期**: 2026-12-29
- **作者**: Balakumaran Nandagopal

A new product reaches the shelf with a pack-shot thumbnail and no labelled shelf images. We study how to train a stock-keeping-unit (SKU) classifier from that thumbnail alone, and how much rendering realism the task needs. The answer is very little. Our synthesis is deliberately cheap: the thumbnail's silhouette becomes a thin mesh, simplex noise crumples it, and Blender's real-time rasteriser renders it under a few lights and rotations, in about 0.1 seconds per image and with no product-specific 3D model. On a benchmark of 190 salty-snack SKUs photographed on real retail shelves, a small…

---

## 📅 2026-12-30

### [MixWorld: Sim-and-Real Co-Training for Robotic World Models](https://arxiv.org/abs/2612.47093v1)

- **arXiv**: `2612.47093v1`  |  **提交日期**: 2026-12-29
- **作者**: Lei Huang, Abhay Deshpande, Samuel M. Batema, Edison Zhu, Muhammad Zubair Irshad, Sergey Zakharov et al.

Action-conditioned world models require training data spanning diverse interactions and camera viewpoints to generalize reliably, yet collecting such data at scale in the real world is challenging. Physics simulators offer a scalable alternative that can generate off-nominal interactions, such as retries and inter-object contacts, across diverse camera viewpoints. In this paper, we investigate whether large-scale simulation data can complement limited real-world data for training robotic world models. We present MixWorld, a family of world models jointly trained on real-world and simulated…

---

### [Code-Guided Policy Learning](https://arxiv.org/abs/2612.46251v1)

- **arXiv**: `2612.46251v1`  |  **提交日期**: 2026-12-29
- **作者**: Yaoyutong Shen, Di Wu, Dongchen Zheng, Jiahui Chen, Feiran You, Jiayu Chen et al.

Recent advances in coding agents have demonstrated remarkable capabilities in solving complex robotic manipulation tasks by generating and iteratively refining executable programs. However, current methods either rely on agents for direct robot control, incurring high latency and inference costs, or deploy executable programs, whose development requires considerable effort to ensure robustness in real-world environments. A promising solution is to distill the task-solving capabilities of coding agents into neural policies, but existing approaches primarily rely on offline demonstration…

---

### [Recursive Sim-to-Real: Co-Evolving a Simulator and a Policy through Physical Self-Improvement](https://arxiv.org/abs/2612.46234v1)

- **arXiv**: `2612.46234v1`  |  **提交日期**: 2026-12-29
- **作者**: Hanjiang Hu, Silong Yong, Cheng Yang, Menglei Chai, Spencer Ma, Bowei Li et al.

Reinforcement learning (RL) is cheap in simulation, but its result is judged on the real robot. The sim-to-real gap is difficult to close because a policy can learn to exploit small errors in the simulator. To narrow this gap, we study how the simulator and the policy co-evolve. Recursive Sim-to-Real (RS2R) alternates between two parameter spaces. In the policy space, it trains a residual policy on a reference trajectory by safe RL in the current simulator. In the simulation space, it keeps the played trajectories fixed and re-fits the simulator's physical parameters to what the robot did.…

---

### [Which Parts of a Dance Must Change? Event-Preserving Whole-Body Control for Humanoid Dancing](https://arxiv.org/abs/2612.45721v1)

- **arXiv**: `2612.45721v1`  |  **提交日期**: 2026-12-29
- **作者**: Zheng Pan, Peilin Li, Xinxiang Huang, Hao Sun, Yan Ma, Liang Yu et al.

A humanoid may complete a dance without performing its intended jump, or finish a turn and lose balance on the next step. We investigate how the choice of contact forces and local changes to a reference motion affect both event fidelity and balance. A centroidal model predictive controller and an inverse-dynamics whole-body controller executed nine individually prepared dances in torque-driven simulation. All nine ended in a stable hold under nominal conditions. With identical forefoot motion objectives, the robot completed the dance only when forces were restricted to the two front…

---

### [An Interactive Self-driving Laboratory for Robot Component Discovery: Fingertip Design as a Case Study](https://arxiv.org/abs/2612.45486v1)

- **arXiv**: `2612.45486v1`  |  **提交日期**: 2026-12-28
- **作者**: Johannes Ringwald, Sami Haddadin

Robot deployment in contact-rich real-world tasks remains constrained by a slow, error-prone, and sim-to-real gap-plagued hardware design process. To address this challenge, we introduce Cooperative Robot Discovery and Synthesis (CRDS) as an interactive expert-centered paradigm for robot and engineering embodiment discovery, combining human expertise with AI design assistance and experiment outcome-based feedback for exogenous physical evolutionary optimization. CRDS extends the self-driving laboratory paradigm from automated scientific experimentation to expert-centered engineering…

---

## 📅 2026-12-29

### [Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents](https://arxiv.org/abs/2612.44020v1)

- **arXiv**: `2612.44020v1`  |  **提交日期**: 2026-12-27
- **作者**: Emmanuel A. Olowe, Danial Chitnis

Measurement automation is a long-horizon task in which later steps depend on earlier instrument states and readings. An autonomous agent must verify instrument identity, match load, range and time base to the signal, allow circuits to settle, acquire fresh readings after each change and safely disable all outputs. A wrong load setting or a stale waveform can invalidate subsequent measurements even when the final report appears plausible. Small language models can run on laboratory hardware, yet they lack the instrumentation knowledge of frontier models and drift over long procedures.…

---

### [Value Sim-to-Real: Simulation Values for Efficient Real-World RL](https://arxiv.org/abs/2612.43279v1)

- **arXiv**: `2612.43279v1`  |  **提交日期**: 2026-12-27
- **作者**: Weijun Dong, Yilin Wang, Jiawei Fu, Yuchen Zhou, Henrik I. Christensen, Zhao-Heng Yin et al.

Real-world reinforcement learning (RL) is a promising approach for advancing robotic manipulation, but how to obtain informative and robust reward signals remains a central challenge. Recent works have explored reward models trained on real robotic data to enable efficient real-world RL. However, this formulation can be expensive and infeasible due to the high-dimensional state space and its dependence on high-quality human data collection or annotation. In this paper, we propose Value Sim-to-Real (VSR), a novel framework that learns state-value functions in simulation to provide dense reward…

---

### [FakeVLA: A Probe for Analyzing Visual Representations for Robot Actions](https://arxiv.org/abs/2612.42822v1)

- **arXiv**: `2612.42822v1`  |  **提交日期**: 2026-12-26
- **作者**: Yaman Yeşilnur, Ahmet Eren Çolak, Aytaç Sekmen, Muhammet Ali Şentürk, Deniz Aynur, Murat Kantaş et al.

Frozen vision encoders are commonly evaluated through downstream probes. In robotic manipulation, however, visual representations are typically evaluated within complete visuomotor policies, making it difficult to separate representation quality from downstream control. We propose FakeVLA, a framework for probing frozen visual representations through manipulation-specific tests connecting feature geometry to action selection. FakeVLA uses nearest-neighbor (NN) retrieval to select actions from demonstrations. We introduce Drift, the distance between the end-effector positions of demonstrations…

---

### [MELT: Multiscale Point Tokens for Zero-Shot Sim-to-Real Pick-and-Place](https://arxiv.org/abs/2612.42819v1)

- **arXiv**: `2612.42819v1`  |  **提交日期**: 2026-12-26
- **作者**: Wenjing Qiu, Wenqing Xu, Yufei Jin, Yidong Xu, Heng Tao Shen, Yunfan Ren

Grasping is fundamental to robotic manipulation. Evaluations often focus on grasp success rate, but productivity in continuous pick-and-place depends on the number of successful placements per minute. To sustain high throughput, the robot needs low-latency visual feedback to correct alignment errors before the gripper closes. Recent methods distill privileged teachers into visual policies for zero-shot grasping. However, the sim-to-real gap in throughput can vary substantially across visual representations, even when policies achieve nearly identical placement rates in simulation. We…

---

### [RoboTisan: Robotic English-Wheel Forming with Vision-Language Planning and Online Adaptation](https://arxiv.org/abs/2612.42508v1)

- **arXiv**: `2612.42508v1`  |  **提交日期**: 2026-12-26
- **作者**: Xiangyu Shi, Putong Kang, Danish Tiro Galebotswe, Zahra Sadeghi, Guanzhong Hu, Yi-Ping Chen et al.

Artisan-type manufacturing is flexible but depends on skilled operators, which limits its throughput and repeatability. Automating it with a robot raises two challenges: solving a complex inverse problem to plan where to apply the tool, and adapting to physical uncertainty when errors cannot be undone. To address these challenges, we present RoboTisan, a closed-loop robotic system for English-wheel forming, a representative artisan-type task in which repeated rolling passes transform flat sheet metal into curved panels. Our hypothesis is that a planner trained in simulation can decide the…

---

## 📅 2026-12-25

### [COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback](https://arxiv.org/abs/2612.41132v1)

- **arXiv**: `2612.41132v1`  |  **提交日期**: 2026-12-24
- **作者**: Xing Liu, Jun Wan, Haochen Liu, Zhenyu Zou, Yunlong Dong

Dexterous trajectories learned by reinforcement learning in simulation often fail on the real robot because of small contact and alignment errors. They are easy to see but hard to turn into corrections of a high-dimensional joint trajectory. We present COLD, which corrects such trajectories with a large language model and human feedback, without retraining the policy. In each iteration, the robot replays the current trajectory open loop, and the operator says in one or two sentences what went wrong. The model analyzes the recorded video, point clouds, and joint data, finds the cause, and…

---

### [From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf](https://arxiv.org/abs/2612.40954v1)

- **arXiv**: `2612.40954v1`  |  **提交日期**: 2026-12-24
- **作者**: Yichong Zhang, Jiayi Qian, Yanxiang Zhu, Zizhuo Wang, Jason Jabbour, Zishen Wan

Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level policies and low-level control, and (3) often use inference metrics as a proxy for task-level efficiency. As a result, published efficiency numbers are hard to compare and hide control delays and task costs. We present EmbodiedPerf, a benchmark…

---

### [LitchiCore: A Task-Oriented Physics Engine for Real-to-Sim-to-Real Robot Learning](https://arxiv.org/abs/2612.40699v1)

- **arXiv**: `2612.40699v1`  |  **提交日期**: 2026-12-24
- **作者**: Jiankun Zhong, Kexu Li, Tianyu Xin, Wanqi Zhong, Jiakang Jin, Fanghao Li et al.

Simulation is to physical AI what a coding environment is to software agents: the place where ideas are run, tested, and improved. Its value depends on whether what a robot learns in simulation still works on real hardware, and that depends on whether the simulator captures the physics and sensing each task relies on. We present LitchiCore, the engine and development harness behind the Litchi simulators, built on two ideas. First, physics is task-oriented: for each task, we identify the physical mechanisms it requires, reuse the solvers that already model them, and add only what is missing.…

---

### [SteerWBC: Precise and Steerable Whole-Body Control for Humanoids](https://arxiv.org/abs/2612.40660v1)

- **arXiv**: `2612.40660v1`  |  **提交日期**: 2026-12-24
- **作者**: Jingze Zhang, Ziyu Meng, Dianyi Yang, Min Yang, Haoyu Shao, Xianhao Wang et al.

Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trackers, often lacking global position feedback, drift by several centimeters, whereas decoupled controllers recover end-effector precision at the cost of whole-body coordination. We present SteerWBC, a whole-body controller built to execute…

---

### [Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion](https://arxiv.org/abs/2612.40013v1)

- **arXiv**: `2612.40013v1`  |  **提交日期**: 2026-12-23
- **作者**: Kai Pei, Jiaqi Shan, Boyu Yang, Chencheng Wu, Siqi Zhang, Jiakang Wang et al.

Simulation offers scalable demonstrations for precision insertion, but vision-language-action (VLA) policies fine-tuned on them face two sim-to-real gaps, namely an appearance gap and an in-hand offset that long parts amplify until insertion fails. An intuitive fix rotates the gripper to align the part with the socket. However, it fails even in simulation, since the rotated gripper is out-of-distribution. Grasp randomization requires new training data and retraining, and in simulation its success drops to 34% at a $45^\circ$ in-hand tilt, beyond the randomized range. We propose Virtual Hand,…

---

### [From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets](https://arxiv.org/abs/2612.39800v1)

- **arXiv**: `2612.39800v1`  |  **提交日期**: 2026-12-23
- **作者**: Xinyu Lian, Jian Mao, Wanshui Gan, Jinghao Yan, Kaixu Chen, Manwen Liao et al.

Recent advances in 3D generation have enabled high-quality object synthesis, yet most generated assets remain static, limiting their use in physical simulation and embodied learning. A simulation-ready articulated asset must specify not only its geometry and appearance, but also how its components are organized, how they move, and which physical properties govern their interactions. Existing approaches often recover articulation after geometry generation or represent geometric parts and kinematic links at the same granularity, making it difficult to preserve fine details while maintaining a…

---

## 📅 2026-12-24

### [LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control](https://arxiv.org/abs/2612.39159v1)

- **arXiv**: `2612.39159v1`  |  **提交日期**: 2026-12-23
- **作者**: Zeru Zhao, Junhao Li, Yujun Liang, Yuzhi Jiang, Aoyang Li, Han Ding et al.

Behavioral Foundation Models (BFMs) unify pose goals, motion tracking, and reward-driven humanoid control under one promptable policy. However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control. We propose LatentBFM, which replaces FB with TD-JEPA to jointly learn state and task representations by predicting future latent features, relaxing heavy orthonormality constraints for a physically richer latent space. Extending TD-JEPA…

---

### [LATCH: Sim-to-Real Visual-Force Learning to Assemble a Terminal into a Connector Housing with Recovery](https://arxiv.org/abs/2612.38887v1)

- **arXiv**: `2612.38887v1`  |  **提交日期**: 2026-12-23
- **作者**: Jaehyeok Oh, Yongmyeong Kwon, Joonhee Ryoo, Minho Hwang

Inserting a crimped terminal into a connector housing is challenging because the flexible cable deforms and the housing occludes the terminal. A blocked terminal can bend the cable under further pushing. Real-world recovery demonstrations are costly. We present LATCH, a sim-to-real visual-force imitation learning framework for insertion and recovery. We incorporate measured latching force profiles and sensor characteristics into the simulated force signals. Using privileged simulator states, a scripted teacher demonstrates nominal insertion and recovery from deliberately induced failures. We…

---

### [Generalizable Racing at the Limit Directly from Hardware Interaction via Reinforcement Learning](https://arxiv.org/abs/2612.38754v1)

- **arXiv**: `2612.38754v1`  |  **提交日期**: 2026-12-23
- **作者**: Devdutt Subhasish, Henrik Hose, Bernd Frauenknecht, Sebastian Trimpe

Reinforcement learning (RL) is a popular method for pushing agile robots to their performance limits. Most RL approaches train policies in randomized simulation and deploy them on hardware. However, doing so requires substantial engineering to design accurate simulators and domain randomization strategies that capture complex near-limit dynamics. In this work, we instead learn aggressive, generalizable racing directly from hardware interaction on a challenging, unstable platform, the Mini Wheelbot. Central to our approach is Infoprop Dyna, a recent model-based RL algorithm whose principled…

---

## 📅 2026-12-23

### [Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?](https://arxiv.org/abs/2612.37522v1)

- **arXiv**: `2612.37522v1`  |  **提交日期**: 2026-12-22
- **作者**: Douyu Wu, Yinghua Hong, Gengxiong Zhuang, Zhixu Yue, Zhiyuan Zhu, Hong-Wei Ding et al.

We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Prior surveys largely study mobile manipulation by embodiment, planning method, or learning paradigm in isolation rather than comparing how systems coordinate. That comparison is pressing as module boundaries blur: robot-use agents issue…

---

### [Generalizable Hip Exoskeleton Control for Community Ambulation via Sim-to-real Reinforcement Learning and Online Optimization](https://arxiv.org/abs/2612.36710v1)

- **arXiv**: `2612.36710v1`  |  **提交日期**: 2026-12-22
- **作者**: Zenian Liang, Zhimin Hou, Bin Li, Dian Zhang, Chenglong Fu

Providing effective exoskeleton assistance during community ambulation remains challenging due to diverse mechanical energy demands across locomotion modes and frequent mode transitions. This paper proposes a framework that integrates sim-to-real reinforcement learning~(RL) and efficient online optimization to achieve generalizable hip exoskeleton control. First, five locomotion-specific exoskeleton control policies are learned in musculoskeletal simulation using an energy-aware reward function that can regulate mechanical energy delivery and absorption. The pretrained policies are…

---

### [Hydrodynamics-Aware Sim-to-Real Direct-Thruster Control for Underwater Robots under Coupled Motion and Flow Disturbances](https://arxiv.org/abs/2612.36147v1)

- **arXiv**: `2612.36147v1`  |  **提交日期**: 2026-12-22
- **作者**: Jining Yang, Likang Song, Haodong Lu, Hang Xu, Yanhe Tang, Dixia Fan

Direct-thruster policies map feedback directly to actuator commands, making physical deployment sensitive to hydrodynamic mismatch, actuator dynamics, and partially observed flow disturbances. We present a sim-to-real direct-thruster policy for six-degree-of-freedom (6-DoF) underwater trajectory tracking. The policy conditions on recent state--action history and is trained with a computational-fluid-dynamics-informed relative-flow model, measured actuator dynamics, progressive dynamics randomization, and temporal command regularization. We evaluate the policy on a physical eight-thruster…

---

### [Driving-LRM: 4D Large Reconstruction Model for Driving Scenes](https://arxiv.org/abs/2612.35513v1)

- **arXiv**: `2612.35513v1`  |  **提交日期**: 2026-12-21
- **作者**: Junge Zhang, Yanqi Jia, Runze Liao, Xiangbo Gao, Zhengzhong Tu, Jiachen Li

High-fidelity driving simulation is essential for advancing autonomous driving systems in perception, planning, and policy learning. As simulation becomes a scalable alternative to real-world data collection, photorealistic and spatio-temporally consistent rendering is critical for bridging the sim-to-real gap. However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data. To address these, we propose Driving-LRM, a 4D large reconstruction model for driving scenes built around a…

---

### [RF-DROPO: Data-Efficient Adaptive Domain Randomization for Zero-Shot Sim-to-Real Transfer of Soft Robot Control Policies](https://arxiv.org/abs/2612.34831v1)

- **arXiv**: `2612.34831v1`  |  **提交日期**: 2026-12-21
- **作者**: Andrea Protopapa, Gabriele Tiboni, Julien Vandaele, Tatiana Tommasi, Raffaello Camoriano, Christian Duriez et al.

Soft robots offer many advantages over their rigid counterparts, including safer interaction, better adaptability to the environment, and greater resilience to deformation. However, a major challenge limiting their wide applicability is the difficulty of providing accurate modeling of their infinite-DoFs dynamics. This is a problem not only for purely model-based control, which suffers from the lack of explicit closed-form representations, but also for learning-based approaches, which need to learn from experience using accurate simulators. This challenge makes Reinforcement Learning (RL)…

---

### [Think Slow, Act Fast: Distilling Slow Frontier Agents for Dynamic Manipulation](https://arxiv.org/abs/2612.32909v2)

- **arXiv**: `2612.32909v2`  |  **提交日期**: 2026-12-20
- **作者**: Yu Chan, Shao-Xiang Yuan, Wen-Ai Ho, Chen-Yu Lin, Shao-Hua Sun

Frontier agents can solve manipulation tasks without task-specific training, but their inference latency prevents them from handling moving objects. We introduce Think Slow, Act Fast (TSAF): a real-to-sim-to-real framework that distills frontier agents into real-time visuomotor policies for dynamic manipulation. Our key insight is that pausing the simulation while the agent reasons lets it demonstrate dynamic tasks regardless of its latency. From a short real-world recording without expert demonstrations, TSAF reconstructs the task in simulation, where the agent demonstrates it while deciding…

---

## 📅 2026-12-22

### [Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation](https://arxiv.org/abs/2612.34667v1)

- **arXiv**: `2612.34667v1`  |  **提交日期**: 2026-12-21
- **作者**: Xiangzhu Kong, Shaokun Wang, Peng Zhang, Yiming Nie, Weili Guan

Vision-and-language navigation (VLN) requires agents to ground language instructions in visual observations and make sequential navigation decisions in unseen environments. However, generalization across diverse scenes, instruction styles, and tasks, as well as sim-to-real transfer, remains challenging. We therefore propose FLARE-Nav, a Frequency-Guided Learning and Action REfinement method for General VLN, and evaluate it across these four dimensions. First, to improve spatial understanding for generalization, we introduce an \textbf{angular low-frequency spatial representation} of panoramic…

---

### [CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](https://arxiv.org/abs/2612.34071v1)

- **arXiv**: `2612.34071v1`  |  **提交日期**: 2026-12-21
- **作者**: Yongwei Chen, Zexin He, Zhi Hou, Xingang Pan

Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the core of CoSiT is a simulation system that combines physical fidelity with photorealistic rendering. A vision-language agent writes code to construct a 3D scene from a visual observation of the real world. A physics engine simulates robot-object interactions, which we render as physical proxy videos using simplified…

---

### [RITE: Reference Interrupts for Time-Critical Evasion in Humanoids](https://arxiv.org/abs/2612.33269v1)

- **arXiv**: `2612.33269v1`  |  **提交日期**: 2026-12-20
- **作者**: Rui Song, Shuyang Shi, Zheyan Xu, Tianshu Wu, Tianxiang Gui, Jingya Wang et al.

Animals can interrupt ongoing activity with an innate protective reflex when danger appears. A humanoid facing an incoming threat must detect it, choose an escape, and move clear within the available warning time, while making protection reusable across ongoing tasks without retraining task policies or whole-body controllers. We propose Reference Interrupts for Time-Critical Evasion (RITE), a reflex layer between a high-level task source and a frozen whole-body tracker. RITE predicts contact from head-mounted depth, gives a protective motion temporary priority independently of task updates,…

---

### [Certified Exciting Trajectories to Identify the Limbs of a Full-Size Humanoid for Sim-to-Real Imitation](https://arxiv.org/abs/2612.33252v1)

- **arXiv**: `2612.33252v1`  |  **提交日期**: 2026-12-20
- **作者**: Constant Roux, Mathias Gatineau, Vincent Bonnet, Thomas Flayols, Olivier Stasse, Philippe Souères

Humanoid policies are often trained with the manufacturer's (CAD) model, which differs from the robot. Classical exciting trajectories fix the duration and optimize a global criterion. We instead bound the accuracy and the coupling of each parameter, and the duration becomes the result. We minimize it by column generation over brief collision-free minimum-time motions. The certificate is checked before the experiment, for a rigid model and a reference noise. On a simulated Unitree H1-2, certified trajectories last 74 s for an arm and 24 s for the legs, at most half as long as literature…

---

### [Think Slow, Act Fast: Distilling Slow Frontier Agents for Dynamic Manipulation](https://arxiv.org/abs/2612.32909v1)

- **arXiv**: `2612.32909v1`  |  **提交日期**: 2026-12-20
- **作者**: Yu Chan, Shao-Xiang Yuan, Wen-Ai Ho, Chen-Yu Lin, Shao-Hua Sun

Frontier agents can solve manipulation tasks without task-specific training, but their inference latency prevents them from handling moving objects. We introduce \ours{} (TSAF): a real-to-sim-to-real framework that distills frontier agents into real-time visuomotor policies for dynamic manipulation. Our key insight is that pausing the simulation while the agent reasons lets it demonstrate dynamic tasks regardless of its latency. From a short real-world recording without expert demonstrations, TSAF reconstructs the task in simulation, where the agent demonstrates it while deciding how long the…

---

### [WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control](https://arxiv.org/abs/2612.32725v1)

- **arXiv**: `2612.32725v1`  |  **提交日期**: 2026-12-20
- **作者**: Siheng Zhao, Toan Nguyen, Ting-Hsuan Chen, Louison Lu, Daniel Seita, Yue Wang

Scaling autonomous self-improvement offers a path toward general-purpose humanoids whose capabilities continually expand through experience. Existing agentic frameworks developed primarily for robotic manipulation struggle to bridge the gap between agent reasoning and the real-time, high-dimensional demands of whole-body control. We introduce WBC-Agent, a framework for scaling humanoid self-improvement through open-ended exploration. A Skill Development Agent uses simulation feedback to develop and refine skill programs that selectively specify body-part goals, while a promptable whole-body…

---

### [DANCER: Learning Agile Visual Flight through Clutter](https://arxiv.org/abs/2612.32090v1)

- **arXiv**: `2612.32090v1`  |  **提交日期**: 2026-12-19
- **作者**: Xin Guan, Yuanli Feng, Shengyang Wang, Xian Wang, Fanxing Li, Chengcheng Zhao et al.

Maintaining dynamically feasible high-speed flight with reliable obstacle avoidance remains challenging for vision-based quadrotor navigation under limited onboard sensing. We present DANCER, a single-stage differentiable reinforcement learning framework for agile flight in clutter. A multimodal context estimator jointly estimates velocity and infers latent context from state and depth-image histories, helping the actor mitigate local trapping under partial observability. To improve dynamic feasibility, a flatness-based regularizer incorporates thrust and body rate limits into point-mass…

---

### [Demystifying Cross-Domain Policy Adaptation with World Models](https://arxiv.org/abs/2612.31964v1)

- **arXiv**: `2612.31964v1`  |  **提交日期**: 2026-12-19
- **作者**: Chenyang Cao, Yifan Ruan, Ali Pesaranghader, Igor Gilitschenski, Nicholas Rhinehart

Cross-domain policy adaptation seeks to reuse source-domain knowledge under dynamics shifts with limited target-domain interaction. Model-based methods address this problem by adapting source-pretrained world models, but we find that their apparent sample-efficiency advantage partly arises from value transfer: model-based methods often retain source-trained value functions, while model-free baselines learn critics from scratch. When we give model-free baselines the same source-trained critic, they initially adapt faster than their Dyna-style model-based counterparts. Our further analysis…

---

### [When Does a Spare Arm Steady the Torso? Reach-Dependent Counterbalancing on a Full-Size Humanoid with Learned Locomotion Policies](https://arxiv.org/abs/2612.31783v1)

- **arXiv**: `2612.31783v1`  |  **提交日期**: 2026-12-19
- **作者**: Yutong Zhang, Alessandro Roncone, Nikolaus Correll

When a standing humanoid moves one arm along a prescribed path, the reaction tilts and turns its torso. We ask when the other arm, used as a counter arm, reduces this sway on a full-size humanoid with a fixed learned locomotion policy. Reducing the robot to a double inverted pendulum with a hip, we show that the counter arm's weight holds at most 15 N m against the 57-115 N m the soles allow, and that its momentum only redistributes the disturbance in time. For a policy that partly anticipates the arm motion and also responds to the counter arm, we derive sufficient conditions for the counter…

---

## 📅 2026-12-21

### [Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis](https://arxiv.org/abs/2612.31359v1)

- **arXiv**: `2612.31359v1`  |  **提交日期**: 2026-12-18
- **作者**: Yifan Lin, Bowen Li, Ziyong Ma, Patrick Yin, Wenshan Wang, Sebastian Scherer

Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore alternative strategies in simulation. We hypothesize that when learning contact-rich skills on high-degree-of-freedom robots, the benefit of diverse resets depends on the range of intermediate interactions the robot can…

---

### [PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose](https://arxiv.org/abs/2612.30626v1)

- **arXiv**: `2612.30626v1`  |  **提交日期**: 2026-12-18
- **作者**: Keyu Ji

A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity and carries the executed center of mass (CoM) off the stance foot. We argue that the command that keeps the executed robot balanced is neither the kinematic pose targeted by retargeters nor the executed state imitated by distillation-based methods, but a pre-compensated command that deliberately biases the reference against controller sag. We learn this command as a lightweight residual (PhyRes, +104k parameters) on…

---

### [CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence](https://arxiv.org/abs/2612.30179v1)

- **arXiv**: `2612.30179v1`  |  **提交日期**: 2026-12-18
- **作者**: Peng Yin, Hairong Qu, Hongyu Ma, Kai Shi, Shiqi Zhao, Xin You et al.

CUDA gave researchers a common way to specify work on a GPU, unlocking predictable scaling laws for digital intelligence. Robotics uses that infrastructure to train models, yet deploying intelligence into factories and laboratories stalls on a deeper bottleneck: generating, verifying, and governing physical evidence. Whereas digital compute runs on uniform silicon, physical intelligence depends on three non-interchangeable sources of reality: human interaction, physics and neural simulation, and robotic execution. We define the Physical Processing Unit (PPU) as the GPU of the physical AI era…

---

## 📅 2026-12-18

### [Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics](https://arxiv.org/abs/2612.29337v1)

- **arXiv**: `2612.29337v1`  |  **提交日期**: 2026-12-17
- **作者**: Erwin Coumans, Eric Heiden, Stan Birchfield

Metamorphysics (MMP) is a GPU physics engine for real-to-sim modeling, policy training in simulation and sim-to-real transfer. It combines Bullet 4, the next generation of Bullet Physics, with articulated dynamics from the Tiny Differentiable Simulator and supports analytical and neural solvers. MMP runs a calibrated digital twin alongside a real robot. The twin tracks the robot and objects online, comparing observed and predicted motion to reveal gaps between simulation and reality. The robot can preview policies and select camera views to recover the pose of an occluded part. Under…

---

### [ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement](https://arxiv.org/abs/2612.28589v1)

- **arXiv**: `2612.28589v1`  |  **提交日期**: 2026-12-17
- **作者**: Xiefeng Wu, Shu Zhang, Gengyou Liu, Yilan Lv, Qixiang Han, Zhiyang Han et al.

Humanoid soccer skills are usually learned on top of a motion prior built from human motion capture, or one skill per run and then combined, and widening them to the full range of initial conditions stays manual and costly -- published systems report 158-192 GPU hours for one such skill -- because each redesign needs a mechanism built for the knowledge it reuses. We propose a human-in-the-loop recursive improvement loop built on parallel offline-to-online Q-learning that needs no motion-capture dataset and can converge in a few GPU hours. Each version starts from fresh weights and an offline…

---

## 📅 2026-12-17

### [Hearing the Vehicle's Shadow: Vehicle-Related Transfer Functions for Acoustic Digital Twins](https://arxiv.org/abs/2612.26433v1)

- **arXiv**: `2612.26433v1`  |  **提交日期**: 2026-12-16
- **作者**: Marvin Seegert, Johannes Betz

Microphones on autonomous vehicles can detect sirens and occluded road users, and road-acoustics simulators increasingly supply training and test data for these functions. Yet these acoustic digital twins model microphones as points above ground, whereas sound from the far side reaches body-mounted microphones only around the vehicle, weaker and later. We introduce the Vehicle-Related Transfer Function (VRTF), which describes this change in level and arrival time per microphone and direction, and estimate it between 315 Hz and 8 kHz from balloon bursts around the vehicle. Referencing each…

---

### [Extending Behavior Foundation Models for Interaction-Aware Humanoid Control](https://arxiv.org/abs/2612.26057v1)

- **arXiv**: `2612.26057v1`  |  **提交日期**: 2026-12-16
- **作者**: Kangning Yin, Weishuai Zeng, Xiang Zhuo, Qiang Zhang, Yang Li, Kailin Li et al.

Humanoid control requires accurate responses to diverse commands, coordinated whole-body motion, and robust generalization across environments. Behavior Foundation Models (BFMs) have recently emerged as a promising paradigm for achieving these capabilities. By decoupling behavior learning from task specifications, BFMs enable large-scale pretraining of general humanoid controllers that respond reliably to diverse behavioral specifications. Despite their strong performance in locomotion, however, existing BFMs struggle to achieve comparable proficiency in interaction tasks. In this work, we…

---

## 📅 2026-12-16

### [Plann3r: Predicting Planning Costs Grounded in 3D](https://arxiv.org/abs/2612.24826v1)

- **arXiv**: `2612.24826v1`  |  **提交日期**: 2026-12-15
- **作者**: Aditya Vadali, Krish Pandya, Vansh Garg, Nishant Chandna, Dustin Craggs, Feras Dayoub et al.

Planning paths or trajectories for robot navigation requires understanding scene geometry and traversability. Classic approaches rely on accurate 3D maps to define occupancy based planning costs. Learning-based alternatives predict planning costs either in terms of distance to goal or temporal distance between images. However, the former overfits to the scene layout and the latter lacks geometric understanding. Moreover, most of these methods estimate image-level scalar costs, which are not sufficiently informative to effectively guide the robot. In this paper, we propose Plann3r as a 3D…

---

### [INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.23888v1)

- **arXiv**: `2612.23888v1`  |  **提交日期**: 2026-12-15
- **作者**: Sunshine Jiang, Shuo Cheng, Francois Robert Hogan, Matthew Chang, Tingfan Wu, Jitendra Malik et al.

Humans know to act consistently across real and simulated environments because they can abstract away visual appearance to what matters for the task. Can robots achieve similar visual invariance? We present INVAR, a visual representation for zero-shot sim-to-real transfer. While classic sim-to-real methods rely on task-specific domain randomization (DR) to train visual encoders and action policies, INVAR distills diverse simulation randomizations into an invariant visual encoder that is self-supervised and scalable. It leverages self-distillation over an unlabeled corpus of simulated play…

---

### [SurgForge: A Multi-Physics Simulation and Synthetic Data Platform for Surgical Robot Learning](https://arxiv.org/abs/2612.23756v1)

- **arXiv**: `2612.23756v1`  |  **提交日期**: 2026-12-15
- **作者**: Yunxi Tang, Shutao Zhang, Zixing Jiang, Yiguo Fan, Patrick Chau, Lin Zhang et al.

Autonomous surgical robotics has made signifi- cant progress in both ex vivo and in vivo settings. However, real-world surgical interaction data, particularly synchronized robot states, actions, and visual observations, remain scarce. Simulation is therefore essential for scalable data generation, policy development, and systematic evaluation. Yet, existing platforms are often tied to specific physics solvers or ren- derings, limiting their extensibility across robotic systems and learning workflows. To address these challenges, we present SurgForge, a GPU-accelerated simulation platform for…

---

### [Super Visual Mimic: Learning Perceptive Humanoid Control in Hours](https://arxiv.org/abs/2612.23596v1)

- **arXiv**: `2612.23596v1`  |  **提交日期**: 2026-12-15
- **作者**: Yilang Liu, Haoxiang You, Xihang Yu, Eric Yang Yu, Yandong Ji, Songyuan Zhang et al.

While recent model-based methods have made learning humanoid whole-body control highly efficient, learning generalist \textit{perceptive} controllers remains computationally expensive and typically relies on multi-stage training pipelines. We introduce Super Visual Mimic, an efficient model-based learning framework that trains image-conditioned humanoid controllers over challenging terrains in a single stage. Our approach learns a terrain-aware differentiable world model and jointly optimizes a privileged motion tracker and a visual policy with a shared motor decoder. On challenging parkour…

---

## 📅 2026-12-15

### [DynaFlow+: Unifying Humanoid Motion Tracking and Generation via Dynamics-Embedded Flow Matching](https://arxiv.org/abs/2612.22298v1)

- **arXiv**: `2612.22298v1`  |  **提交日期**: 2026-12-14
- **作者**: Dongyun Kang, Sowoo Lee, Ahmed Hamza Dahioui, Seungbin Oh, Sehoon Ha, Hae-Won Park

While motion tracking has advanced humanoid whole-body control, versatile control further requires generative capabilities to produce behaviors from sparse or even absent specifications. Existing methods build these capabilities through fragmented, multi-stage designs, such as hierarchical planner-tracker pipelines or expert-student distillation, which introduce planning-execution or expert-student gaps that require additional alignment stages to mitigate. Our key insight is that embedding differentiable dynamics into flow matching allows motion tracking and generation to be learned jointly…

---

### [InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930v1)

- **arXiv**: `2612.21930v1`  |  **提交日期**: 2026-12-14
- **作者**:  InSpatio Team, Bo Xu, Buqing Nie, Chupeng Liu, Guofeng Zhang, Haomin Liu et al.

Simulation scales robot manipulation data with compute rather than human labor. Given a task scene and a privileged-state planning expert, demonstrations can be generated in parallel without per-trajectory teleoperation. We introduce InSpatio-R2S2R, an open-source real-to-sim-to-real system for developing manipulation policies in simulation and deploying them zero-shot on physical robots. The system automatically estimates arm base poses and camera extrinsics to build calibrated workcell twins, and converts real objects into physics-checked simulation assets from a few photos. It also offers…

---

### [Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model](https://arxiv.org/abs/2612.20732v1)

- **arXiv**: `2612.20732v1`  |  **提交日期**: 2026-12-13
- **作者**: Jiahang Liu, Tianyu Xu, Wenbo Cui, Renshuo Chi, Zhiyong Wang, Lu Yue et al.

General-purpose household robots are expected to follow language instructions across rooms, integrating long-horizon navigation with precise object interaction. However, the separation of navigation and manipulation introduces brittle execution handoffs, hindering reliable mobile manipulation and scalable learning from heterogeneous embodied data. We introduce Nav2Manip, to our knowledge the first unified model for Vision-Language Navigation and Manipulation (VLNM) that continuously follows route-level language instructions from long-horizon navigation across rooms through physical grasping,…

---

### [SeeBFM: Behavior Foundation Model That Sees](https://arxiv.org/abs/2612.20633v1)

- **arXiv**: `2612.20633v1`  |  **提交日期**: 2026-12-13
- **作者**: Thanh Ly, Truong-Duy Dang, Hung Nguyen, Duy M. H. Nguyen, Vien Ngo, An T. Le

Can a humanoid climb stairs with the same prompt it uses to walk on flat ground? We introduce SeeBFM, a behavior foundation model for humanoid whole-body control. We fine-tune BFM-Zero on motions paired with terrain. A local height scan lets the policy adjust its gait, while the task encoder uses only body states. We test both controllers on a simulated Unitree G1 with six reward prompts computed before fine-tuning. With training perturbations enabled, SeeBFM completes 48.1% of stair ascents, and BFM-Zero completes none. In a separate test with recomputed prompts, we estimate the scan from…

---

### [LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636v1)

- **arXiv**: `2612.19636v1`  |  **提交日期**: 2026-12-12
- **作者**: Xuanwei Chang, Fangjie Li, Ayberk Acar, Jie Ying Wu

Generating training data through surgical simulation provides an alternative to collecting data from real laparoscopic procedures. However, the visual domain gap between simulated and real surgical scenes limits the use of synthetic data for robotic learning. Existing image and video translation methods can improve visual realism, but maintaining temporal and geometric consistency while enabling real-time interaction remains challenging. We propose a sim-to-real framework that uses video diffusion for appearance initialization and Gaussian Splatting for real-time laparoscopic rendering. We…

---

## 📅 2026-12-14

### [Monocular-Inertial Multi-Gate State Estimation for Real-Time Autonomous Drone Racing](https://arxiv.org/abs/2612.19001v1)

- **arXiv**: `2612.19001v1`  |  **提交日期**: 2026-12-11
- **作者**: Rodrigo Da-Silva-Gomez, Javier Melero-Deza, Rafael Perez-Segui, Miguel Fernandez-Cortizas, Martín Molina, Pascual Campoy

Autonomous drone racing requires traversing a known sequence of gates at high speed while localizing onboard without GPS, where small errors rapidly lead to failure. Visual-inertial odometry (VIO), the standard solution, accumulates drift and degrades under motion blur in aggressive flight. Gates at known positions can remove this drift, as each detection provides an absolute, drift-free geometric constraint. Several recent systems still keep VIO alongside the gates, with its cost and blur sensitivity, while gate-only pipelines are limited by how precisely gates are detected and how fully…

---

### [$Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration](https://arxiv.org/abs/2612.18396v1)

- **arXiv**: `2612.18396v1`  |  **提交日期**: 2026-12-11
- **作者**: Sheng Yin, Rui Li, Jiabao Tang, Yingzhu Wang, Hanfang Liang, Qingyao Xu et al.

Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper and wrist camera are replicated on the robot, while controller-native interfaces such as SONIC's motion tokens are tied to their source robot-controller configuration and require frequent re-adaptation as that configuration changes. This…

---

### [DexGS: Learning Dynamic Dexterous Grasping via Large-Scale Reverse Trajectory Pre-Training](https://arxiv.org/abs/2612.18062v1)

- **arXiv**: `2612.18062v1`  |  **提交日期**: 2026-12-11
- **作者**: Fuqiang Zhao, Wenjun Zhu, Qian Liu

Dynamic multi-fingered grasping is limited by scarce sequence data and costly planning in high-DoF hand-arm spaces. Synthesizing such data via forward-chaining reinforcement learning often exploits simulation loopholes, yielding unnatural and physically unexecutable hand configurations. To circumvent these limitations, we introduce the Reverse Trajectory Strategy (RTS), an efficient data synthesis framework that generates physically feasible sequences by planning backward from verified, high-quality static grasps. Utilizing RTS, we develop DexGS, a large-scale synthetic dataset of 5 million…

---

### [Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice](https://arxiv.org/abs/2612.18043v1)

- **arXiv**: `2612.18043v1`  |  **提交日期**: 2026-12-11
- **作者**: Zhiling Chen, Jingzhan Ge, Guanxiang Jing, Ruimin Chen, Mohsen Imani, Farhad Imani

Precision assembly can leave parts tilted or partially seated even when visual observations suggest success. Learning to recover requires practice that captures these physical failures and adapts to the robot's changing capabilities. We present RePract, a real-to-sim-to-real framework that couples recovery skill learning with adaptive practice generation. Starting from a frozen nominal assembly program, RePract uses laser inspection to identify geometric deviations and collect deployment failure records. These records guide the selection of simulation models whose rollouts reproduce the…

---

### [Sim-to-Real Policy Repair using Weight-Space Programming](https://arxiv.org/abs/2612.17806v1)

- **arXiv**: `2612.17806v1`  |  **提交日期**: 2026-12-11
- **作者**: Minahil Raza, Yunsen Xing, Muhammed Gohar Javed, Joni Pajarinen

Sim-to-real transfer remains a critical challenge in reinforcement learning for robotics. When policies that perform reliably in simulation fail in the real world, practitioners typically must retrain with modified simulator physics or finetune directly on the robot. Both paths demand heavy engineering effort, and real-world finetuning is often impractical or unsafe. Our hypothesis is that these deployment failures are not random: the sim-to-real gap systematically alters policy observations and action effects, causing the network to fail in structured, localized ways. Given only a small set…

---

## 📅 2026-12-11

### [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072v1)

- **arXiv**: `2612.17072v1`  |  **提交日期**: 2026-12-10
- **作者**: Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang, Xiyu Zhu, Tianle Jin et al.

Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agent can adapt to a different robot without new data or retraining. To validate this possibility, we introduce OpenSauce, a framework and sharing platform that separates platform-agnostic task skills from platform-bound environment MCPs…

---

### [Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control](https://arxiv.org/abs/2612.16461v1)

- **arXiv**: `2612.16461v1`  |  **提交日期**: 2026-12-10
- **作者**: Yeonseok Lee

Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 68 GB/s edge module needs at least 353 ms for one four-token command. Vision-Predictor-Action (VPA) and Aero-VPA remove language decoding from the loop and run a sub-20M-parameter latent predictor with a two-step flow-matching solver, but their preprints show that such a loop is neither a semantic planner nor safe without a deterministic shield. We therefore treat VPA as a…

---

### [Reflexshield: force-estimated action blending for compliant humanoid control](https://arxiv.org/abs/2612.16264v1)

- **arXiv**: `2612.16264v1`  |  **提交日期**: 2026-12-10
- **作者**: Cunwang Liu, Zhixiang Liu

Unexpected contact alters the control requirements while the task objective remains unchanged. Inspired by the human withdrawal reflex, we add a learned safety layer to a loco- motion policy while leaving the nominal policy frozen. The layer estimates a seven-dimensional interaction signal from proprioceptive history, predicts per-joint action-authority co- efficients, and blends the nominal action with a dynamically relaxed target. A torso-force channel reduces lower-body action authority during suspension and restores nominal con- trol after release; independent hand-force channels produce…

---

### [OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation](https://arxiv.org/abs/2612.16075v1)

- **arXiv**: `2612.16075v1`  |  **提交日期**: 2026-12-10
- **作者**: Keqi Zhu, Zhengyao Wang, Zixuan Li, Chenhan Xiong, Haoyang Li, Liyun Yan et al.

Whole-body controllers keep humanoids balanced, but adapting them to precision manipulation typically requires retraining. Retraining lower bodies or learning task-specific residuals is costly and range-limited, whereas directly overriding arm joints alters encoder feedback to the base policy and triggers arm-body conflict. We present OnCue, a deployment-time method that reuses a fixed whole-body policy alongside an independent arm controller and optional torso support. OnCue predicts the command-induced joint motion with a causal joint-response model and subtracts it from measured joint…

---

### [RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.12589v2)

- **arXiv**: `2612.12589v2`  |  **提交日期**: 2026-12-08
- **作者**: Zengxiang Huang, Zhexiong Wang, Zhengyi Fang, Yuchen Bian, Hanbing Zhang, Qimai Yan et al.

Collecting real-world interaction data is expensive, limiting the scalability of robotic manipulation policies; synthesizing data at scale in simulation for zero-shot real-world transfer is a key path to overcoming this bottleneck. However, real robots and simulators suffer from simultaneous kinematic, sensing, and control mismatches, and existing work lacks an end-to-end Real-to-Sim-to-Real (R2S2R) pipeline connecting calibration with domain randomization (DR). To address this gap, we present RoboRAS (Robot Reality-Alignment System), a unified cross-embodiment R2S2R calibration and…

---

## 📅 2026-12-10

### [Large Language Models Can Edit Robot Policies in Weight Space](https://arxiv.org/abs/2612.14417v1)

- **arXiv**: `2612.14417v1`  |  **提交日期**: 2026-12-09
- **作者**: Sungmin Cho, Jangwon Kim, Soohee Han

Recent studies show that large language models can directly edit neural network weights without backpropagation. However, this capability remains largely unexplored in robot control, where policies must operate through continuous physical interaction. Here, we introduce EDIT (Editing Deployed Policies at Inference Time), a framework in which a large language model directly modifies the weights of a deployed locomotion policy without retraining. EDIT builds on the dual-system architecture common in robot foundation models, which pairs high-level reasoning (System 2) with low-level control…

---

### [Loom: Leveraging In-situ Smart Speakers for Scalable Neural Floorplan Inference](https://arxiv.org/abs/2612.14390v1)

- **arXiv**: `2612.14390v1`  |  **提交日期**: 2026-12-09
- **作者**: Sheng Lyu, Yuemin Yu, Chenshu Wu

Accurate indoor floorplans are foundational for emerging smart home applications. Yet, acquiring this geometry typically relies on intrusive dedicated hardware or active crowdsourced scanning, rendering widespread adoption impractical. In this paper, we present Loom, the first neural floorplan inference system that recovers room geometry using in-situ, commodity smart speakers without any active user intervention. However, translating sparse, stationary acoustic signals into geometric boundaries is a highly ambiguous, ill-posed inverse problem. Loom breaks this physical barrier through three…

---

### [Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.14359v1)

- **arXiv**: `2612.14359v1`  |  **提交日期**: 2026-12-09
- **作者**: Sehyeok Kang, Se-Young Yun

In many reinforcement learning settings, observations are treated as fixed inputs provided by the environment. However, embodied agents can often control how they acquire information, requiring them to determine both how to act and what to observe. This challenge becomes more pronounced in multi-agent systems, where agents must adapt their sensing decisions to local situations and roles while coordinating toward a shared objective. To formalize active sensing in such cooperative settings, we introduce Sensing Control for Optimized Perception and Execution in MARL (SCOPE), a cooperative…

---

### [WiMLoGeR: Spatially Resolved Multi-Person Gesture Recognition with Distributed Radar](https://arxiv.org/abs/2612.14047v1)

- **arXiv**: `2612.14047v1`  |  **提交日期**: 2026-12-08
- **作者**: Aritrik Ghosh, Vijay Kumar Singh, Mukulika Maity, Nirupam Roy

Jointly recognizing the gestures of multiple people and where each occurs enables a range of applications in shared spaces, including location-specific device control, behavior monitoring, and anomaly detection. Achieving this with wireless signals raises three intertwined challenges: which regions can be told apart depends on the collective geometry of the transceivers, the reflections of people gesturing at the same time overlap and the same gesture looks different from each sensing viewpoint, and training a model for every deployment is prohibitively labor-intensive. We propose WiMLoGeR, a…

---

### [RobotDLSS: Sim-to-Real Rendering from Reference Images](https://arxiv.org/abs/2612.14021v1)

- **arXiv**: `2612.14021v1`  |  **提交日期**: 2026-12-08
- **作者**: Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han et al.

Simulation is fundamental to scaling robot learning, yet images rendered in simulation differ significantly from real images. This visual sim-to-real gap limits the use of simulated data. No standardized sim-to-real rendering technique yet exists for robotics. Existing methods generalize poorly beyond specific scenarios, have weak geometric consistency, and lack flexibility across robotics applications. We present RobotDLSS, a one-step diffusion renderer inspired by DLSS for video games. Given simulated images and a few reference real images of target scenes and objects, RobotDLSS synthesizes…

---

## 📅 2026-12-09

### [LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping](https://arxiv.org/abs/2612.13117v1)

- **arXiv**: `2612.13117v1`  |  **提交日期**: 2026-12-08
- **作者**: Yupeng Zhou, Deyun Qin, Hanqian Luo, Zezhi Liu, Shuaijie Li, Yongchun Fang

Task-oriented grasping requires more than physical stability: for many tools, contacting the wrong functional part or adopting an incompatible orientation can render a stable grasp unusable. However, existing language-guided methods mainly infer grasp regions, while task-relevant orientations are obtained from demonstrations, retrieval, or post-hoc filtering, limiting explicit language control. We formulate this problem as language-guided 6-DoF grasp generation jointly conditioned on the target functional part and task-relevant orientation. In this paper, we propose LOD-Grasp…

---

### [State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning](https://arxiv.org/abs/2612.12715v1)

- **arXiv**: `2612.12715v1`  |  **提交日期**: 2026-12-08
- **作者**: Barry Menglong Yao, Zaishuo Xia, Dechen Gao, Gang Cheng, Lifu Huang

Goal-oriented multimodal planning aims to predict actions that carry the world from its current state to a desired goal state, where states and actions are represented as video, images or text. However, continuously improving such planners remains challenging: existing approaches rely on either costly simulation environments that suffer from sim-to-real gaps or fixed annotated video datasets that cannot adapt to a planner's evolving weaknesses. We propose STAMP, a two-stage proposer-planner co-evolution framework that adaptively synthesizes training tasks to address these limitations. In…

---

### [HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning](https://arxiv.org/abs/2612.12609v1)

- **arXiv**: `2612.12609v1`  |  **提交日期**: 2026-12-08
- **作者**: Wei Zhu, Zhongkai Gu, Irfan Tito Kurniawan, Mitsuhiro Hayashibe

This article introduces HU2NUT, a hierarchical deep reinforcement learning (H-DRL) framework for HUman-aware HUmanoid Navigation over Uneven Terrain. Conventional humanoid navigation frameworks plan motions on simplified robot models, neglecting the low-level whole-body dynamics and the roughness of the terrain, while locomotion controllers trained with pure DRL tend to produce unnatural gaits. We propose a two-stage training framework comprising four learning pipelines. In the first stage, a low-level locomotion teacher policy is trained with imitation-based DRL, in which privileged terrain…

---

### [RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.12589v1)

- **arXiv**: `2612.12589v1`  |  **提交日期**: 2026-12-08
- **作者**: Zengxiang Huang, Zhexiong Wang, Zhengyi Fang, Yuchen Bian, Hanbing Zhang, Qimai Yan et al.

Collecting real-world interaction data is expensive, limiting the scalability of robotic manipulation policies; synthesizing data at scale in simulation for zero-shot real-world transfer is a key path to overcoming this bottleneck. However, real robots and simulators suffer from simultaneous kinematic, sensing, and control mismatches, and existing work lacks an end-to-end Real-to-Sim-to-Real (R2S2R) pipeline connecting calibration with domain randomization (DR). To address this gap, we present RoboRAS (Robot Reality-Alignment System), a unified cross-embodiment R2S2R calibration and…

---

### [Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448v1)

- **arXiv**: `2612.12448v1`  |  **提交日期**: 2026-12-08
- **作者**: Chenxiao Gao, Rushi Qiang, Haitong Ma, Yizhou Zhao, Huijie Tang, Yuyang Zhang et al.

Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools that cannot accumulate experience. We present the Kinex agent, which equips any foundation model with a general and self-improving robotics harness, allowing it to operate across diverse robot morphologies in both simulation and the real world. Kinex structures robot control into three layers, comprising a Device layer…

---

### [AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing](https://arxiv.org/abs/2612.12289v1)

- **arXiv**: `2612.12289v1`  |  **提交日期**: 2026-12-08
- **作者**: Jason Chen, Toan Nguyen, Yue Wang, Daniel Seita

Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, without gradient-based training. Editing the weights does not require GPU training, the original training data, or its training pipeline. Since each edit is derived by reasoning about how the network controls the robot, editing weights enables a…

---

## 📅 2026-12-08

### [The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception](https://arxiv.org/abs/2612.11084v1)

- **arXiv**: `2612.11084v1`  |  **提交日期**: 2026-12-07
- **作者**: Aditya Bhatt, Ansh Prakash, João Carvalho, Puze Liu, Jan Peters

Skateboarding combines dynamic whole-body control with manipulation of an underactuated object. We present, to our knowledge, the first humanoid system to execute skateboard tricks, with a diverse skill library comprising mounting, pushing, dismounting, manuals, ollies, shove-its, kickflips, and walk-the-dog. Crucially, these skills are \textit{blind}: they rely on the robot's onboard proprioception alone, without any access to board pose, vision, tracking markers, tactile sensors, or force/torque feedback. To make narrow reference-imitation policies usable from diverse initial states, we…

---

### [OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination](https://arxiv.org/abs/2612.10940v1)

- **arXiv**: `2612.10940v1`  |  **提交日期**: 2026-12-07
- **作者**: Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu et al.

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning. This paper proposes OneExo, a real-to-sim-to-real framework that enables scalable humanoid whole-body trajectory synthesis and body-anchored exocentric representation learning through a shared digital twin, using…

---

### [AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation](https://arxiv.org/abs/2612.10836v1)

- **arXiv**: `2612.10836v1`  |  **提交日期**: 2026-12-07
- **作者**: Yuhan Gao, Shuhan Jiang, Zhi Jing, Jicong Ao, Peng Liu, Chenjia Bai

Interaction-ready articulated 3D assets require accurate geometry, kinematic structures, and localized affordances for robotic manipulation. Existing articulated asset generation methods primarily focus on geometry and kinematics, with only a few providing part-level affordances that offer limited guidance for identifying local contact regions. To address this limitation, we propose AffordArt, an affordance-aware framework that takes a single image, its 2D part masks, and the total number of parts as input to jointly generate geometry, part segmentation, joint parameters, and voxel-level…

---

### [WE-Dream: Generalizable Humanoid World-Action Models with Latent-Action Pretraining and Routed Attention](https://arxiv.org/abs/2612.10741v1)

- **arXiv**: `2612.10741v1`  |  **提交日期**: 2026-12-07
- **作者**: Liang Heng, Boqian Li, Weiduo Yuan, Hongyi Jing, Songlin Wei, Jionghao Wang et al.

We introduce WE-Dream, a 16B-parameter humanoid world-action foundation model that transfers experience from up to 10k hours of human egocentric video to whole-body control through latent-action pretraining. We equip WE-Dream with routed attention to enable efficient action-only inference without generating future video. To evaluate both task acquisition and generalization, we introduce a room-scale real-robot benchmark built around nine long-horizon household tasks. We jointly post-train WE-Dream on these tasks to obtain a single generalist policy for Unitree G1, and evaluate its…

---

### [Feasibility Over Force: A Friction-Cone Wrench Representation for Tactile Dexterous Manipulation](https://arxiv.org/abs/2612.10615v1)

- **arXiv**: `2612.10615v1`  |  **提交日期**: 2026-12-07
- **作者**: Yihang Li, Tianyu Sun, Zhicheng Song, Sicheng Xuan, Shuo Jiang, Bin He

Dexterous manipulation requires tactile feedback to perceive and regulate physical contact. However, tactile sim-to-real reinforcement learning (RL) faces a clear trade-off: binary contact signals transfer easily yet discard directional force capability and slip boundaries, whereas high-fidelity force simulations preserve richer physics yet are costly to compute and sensitive to modeling and calibration errors. To bridge this gap, we introduce a physics-based tactile representation that shifts tactile modeling from exact instantaneous contact forces to object-centric task-relevant wrench…

---

### [LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator](https://arxiv.org/abs/2612.10559v1)

- **arXiv**: `2612.10559v1`  |  **提交日期**: 2026-12-07
- **作者**: Hongyu Yan, Jiahang Cao, Hang Lai, Hangjun Ye, Tao Kong, Xinghang Li et al.

Robot policy learning requires extensive interaction, yet exploration on physical hardware is costly and poses safety risks. A substantial sim-to-real gap limits the transfer of policies trained in physics-based simulators. To address these challenges, we introduce LinearEWM, a video world model that acts as a fast, closed-loop simulator for robot manipulation. Given a sequence of end-effector poses and gripper states, it predicts what the head camera and the two wrist cameras will see next. Our robot action positional embedding RPE encodes dual-wrist poses using per-token ray-coordinate…

---

### [TCSC: Time-Consistent Synchronization and Completion for Bridging the Temporal Sim-to-Real Gap in Embodied Intelligence](https://arxiv.org/abs/2612.10438v1)

- **arXiv**: `2612.10438v1`  |  **提交日期**: 2026-12-07
- **作者**: Yizhe Chen, Zhibo Pang, Jia Wang, Yu Liu, Dapeng Lan, Chuanfen Feng

Temporal misalignment arising from heterogeneous hardware sampling rates and network jitter poses a critical challenge in embodied intelligence, especially for consumer-grade domestic robots, creating a fundamental mismatch between the policy's perceived state and the physical world. Standard approaches typically rely on implicit alignment or rigid synchronization, which fail to balance temporal fidelity with information completeness. In this work, we introduce Time-Consistent Synchronization and Completion (TCSC), a unified protocol designed to mitigate this mismatch without altering policy…

---

### [MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects](https://arxiv.org/abs/2612.10181v1)

- **arXiv**: `2612.10181v1`  |  **提交日期**: 2026-12-07
- **作者**: Haoyang He, Jay Karhade, Karan Khanna, Jinyao Zhou, Abhishek Iyer, Ali-akbar Agha-mohammadi et al.

Recent advances in humanoid whole-body control have enabled robots to reproduce diverse human motions, yet dexterously manipulating heavy objects remains a significant challenge. Heavy loads push a humanoid against its hardware limits in two ways: joint torques can exceed their limits, and even below them, sustained load heats the motors until they shut down mid-task. To enable humanoids to manipulate heavy objects, we present MuscleMan, a general constraint-aware framework for whole-body dexterous loco-manipulation, which we apply to torque and thermal limits. MuscleMan fuses separately…

---

### [ActuatorTwin: Physics-Guided Actuator Modeling for Sim-to-Real Transfer and Diagnosis](https://arxiv.org/abs/2612.10060v1)

- **arXiv**: `2612.10060v1`  |  **提交日期**: 2026-12-06
- **作者**: Chun Yuan, Zhiyong He, Zixuan Lu, Yanjia Huang, Dewen Guo, Yumeng He et al.

Accurate actuator dynamics are essential for sim-to-real manipulation, yet standard simulators rarely capture joint nonlinearities, stiction, and directional asymmetry. Recovering these effects without external sensors is difficult because gravity, rotor inertia, and friction are tightly coupled in noisy motion. We present ActuatorTwin, a physics-guided, task-agnostic framework that identifies reusable joint dynamics from generic motions using commands and encoders. Mapping torque- and position-controlled arms into a unified torque domain, we isolate gravity via bidirectional quasi-static…

---

### [Pinpointing Targets Beyond Line of Sight: Zero-Shot Wi-Fi Grounding for VLM Navigation](https://arxiv.org/abs/2612.09771v1)

- **arXiv**: `2612.09771v1`  |  **提交日期**: 2026-12-06
- **作者**: Lihao Wang, Jienan Chen, Yunze Xiao, Zihan Wang, Tianmin Shu, Renjie Zhao

Robots that search for an object with a camera can explore where it is likely to be, but they find the target only once it comes into view and cannot tell it from other objects of its kind. Many target devices already emit wireless signals (such as Wi-Fi and BLE), which pass through walls and could tell the robot where to search and which object is the target. However, existing wireless navigation methods rely on policies trained in simulation, which face a sim-to-real gap, are tied to one kind of robot and its sensors, and stop near the signal's source without identifying the target.…

---

### [SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control](https://arxiv.org/abs/2612.09664v1)

- **arXiv**: `2612.09664v1`  |  **提交日期**: 2026-12-06
- **作者**: Chongyang Xu, Zipeng Ye, Yuchen Xie, Ziliang Feng

Generating humanoid loco-manipulation traditionally requires high-dimensional control, demonstrations, video priors, or contact-breaking shortcuts like arm inverse kinematics (IK) and sticky grasps. Yet most tasks depend little on internal joint posture and succeed whenever six semantic keypoints (two hands, pelvis, torso orientation, and two feet) follow feasible 3D curves with articulated five-finger contact. Exploiting this structure, we present SparseToBody, an agentic sparse whole-body control (WBC) harness in MuJoCo 4.0 that delegates bipedal balance to frozen 50 Hz sparse WBCs…

---

### [SpikeWAM: Spike-Based World Action Model](https://arxiv.org/abs/2612.09558v1)

- **arXiv**: `2612.09558v1`  |  **提交日期**: 2026-12-06
- **作者**: Xiaoli Liu, Malu Zhang

World action models (WAMs) connect future prediction with action generation, but dense computation limits their deployment on resource-constrained platforms. Spiking Neural Networks (SNNs) offer an energy-efficient alternative through sparse, spike-driven computation. To support embodied intelligence on edge devices, we propose SpikeWAM, the first SNN-based WAM, to our knowledge. Its shared Spiking Diffusion Transformer (SpikingDiT) combines bidirectional spiking attention and continuous readouts to jointly generate continuous actions and predict future visual latents. We introduce…

---

### [Swim-out-of-Sim: Precise and Robust Underwater Manipulation with Sim-to-Real Controller](https://arxiv.org/abs/2612.09232v1)

- **arXiv**: `2612.09232v1`  |  **提交日期**: 2026-12-05
- **作者**: Juhyun Jung, Hao Li, Max Du, Jaden Clark, Keunjae Kwak, Joshua Citron et al.

Precise manipulation with a free-floating underwater vehicle needs a policy that decides where the end-effector should go and a controller that moves the vehicle there against currents and drag; prior work provides one or the other. We combine a UMI-style policy trained only on land demonstrations with an RL controller trained only in simulation, which tracks the policy's end-effector trajectories on a real ROV; neither uses in-water data. The simulator's drag model is a neural surrogate fitted to CFD simulations of our vehicle. We hypothesize that hydrodynamics can be confined to the…

---

### [From Foresight to Insight: Grounding Robotic Manipulation in Physical Dynamics](https://arxiv.org/abs/2612.09072v1)

- **arXiv**: `2612.09072v1`  |  **提交日期**: 2026-12-05
- **作者**: Zican Hu, Jinmei Liu, Xuyang Hu, Xinyi Xie, Zhimin Gao, Linjie Li et al.

World Action Models (WAMs) learn to act by predicting how scenes evolve, yet what this prediction contributes to action learning remains unclear. Our diagnosis shows that removing future modeling barely affects in-domain performance but substantially degrades out-of-domain generalization. This motivates revisiting what prediction teaches the policy, as standard onboard-view targets leave manipulation-relevant structure implicit. **GRIP** (**G**rounding **R**obotic **I**pulation in **P**hysical Dynamics) is a general framework that turns visual **foresight** into physical **insight** through…

---

### [Who Moved the Robot? Humanoid Datasets Remember Their Operators](https://arxiv.org/abs/2612.08583v1)

- **arXiv**: `2612.08583v1`  |  **提交日期**: 2026-12-05
- **作者**: Sihat Afnan, Unnat Jain, Habiba Farrukh

Human-to-humanoid motion retargeting is the central operation in teleoperation data collection: it projects operator demonstrations onto a shared robot skeleton, discarding body-shape parameters, to produce training data for whole-body controllers and foundation models. We report a surprising property of this transform: operator movement dynamics survive retargeting. On BONES-SEED (522 operators, 142K sequences), retargeted Unitree G1 trajectories support gender classification at 96.0% and operator re-identification at 97.2% Top-1; on operators never seen during training, gender holds at…

---

## 📅 2026-12-07

### [SynQBench: Hardware-Grounded Synthetic Benchmarks for Neural Quantum Error Correction Decoders](https://arxiv.org/abs/2612.07034v1)

- **arXiv**: `2612.07034v1`  |  **提交日期**: 2026-12-04
- **作者**: Adrian Liu, Yifei Cui, Boyu Jin, Wan-Hsuan Lin, Hanyu Wang, Jason Cong

Neural decoders for quantum error correction (QEC) rely heavily on synthetic data for both training and evaluation. However, the field currently lacks standardized, hardware-grounded benchmarks. Consequently, existing studies commonly depend on custom datasets with simplified noise assumptions, compromising the data quality and limiting the hardware relevance of resulting conclusions. In this work, we introduce SynQBench, a hardware-grounded synthetic benchmark for neural QEC decoders. SynQBench integrates device-dependent physical profiles and empirical calibrations into a circuit-aware…

---

### [EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model](https://arxiv.org/abs/2612.07016v1)

- **arXiv**: `2612.07016v1`  |  **提交日期**: 2026-12-04
- **作者**: Yitong Li, Zhen Luo, Luyang Mei, Jinchuan Zhang, Ziquan Lan, Wanyu Li et al.

Embodied agents are moving from the laboratory into the open human world, making courteous navigation among people a defining requirement for human-robot coexistence. Elevators, which robots must share with people to serve multi-floor buildings, pose this requirement at its most demanding: within a narrow doorway and a fleeting time window, a robot must resolve right-of-way conflicts with exiting, entering, and crossing pedestrians. We present EleNav, which learns such courtesy entirely in simulation and transfers it zero-shot to a real robot. A code world model generates the worlds in which…

---

## 📅 2026-12-05

### [UniKey: Keypoints as a Unified Interface for Scalable Data Generation and Policy Learning](https://arxiv.org/abs/2612.05265v1)

- **arXiv**: `2612.05265v1`  |  **提交日期**: 2026-12-03
- **作者**: Yuan Fang, Yixuan Wang, Peng-Hao Hsu, Richard Cheng, Changxi Zheng, Katherine Liu et al.

Imitation learning policies are prone to compounding errors during rollout. Improving robustness typically requires multiple iterations of policy evaluation and human corrective demonstrations around failure regions, which is costly and difficult to scale. In this work, we introduce UniKey that uses keypoints as a unified interface for policy monitoring and motion planning, which automates corrective data collection, enabling robust policy performance. We formulate manipulation tasks as an optimization problem over relational keypoints. Additionally, we reuse the same set of keypoints to…

---

## 📅 2026-12-04

### [Real-to-Sim-to-Real Apple Picking: Targeted Domain Randomization via System Identification](https://arxiv.org/abs/2612.03552v1)

- **arXiv**: `2612.03552v1`  |  **提交日期**: 2026-12-02
- **作者**: Abhinav Jain, Stefan Lee, Cindy Grimm

Automated apple harvesting remains a challenging domain for robotics due to large variation in tree structures and deformable branches and stems. While data-driven manipulation strategies offer a promising solution, training robust picking policies requires vast amounts of interaction data that are difficult to obtain for apples that grow seasonally. Simulation provides a scalable alternative for data generation, but existing simulators poorly capture the compliance of real trees, creating a sim-to-real gap that prevents learned policies from being deployed reliably on physical hardware. In…

---

### [MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation](https://arxiv.org/abs/2612.03290v1)

- **arXiv**: `2612.03290v1`  |  **提交日期**: 2026-12-02
- **作者**: Xiwen Chen, Zelin Li, Zhiruo Zhou, Yinghao Wang, Xiaojun Zhu, Houde Liu

Robot manipulation depends on metric state: object and end-effector positions and orientations in physical units. Vision-language-action models encode this information in latent features, making state errors difficult to measure or link to failures. We present MetricBridge, the first metric state interface between a frozen embodied vision-language model and a shared multi-embodiment policy. A lightweight readout head estimates state from the frozen model's features. A dynamics prediction module, learned autonomously from positions, provides controller states unavailable from images. A shared…

---

### [EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding](https://arxiv.org/abs/2612.03156v1)

- **arXiv**: `2612.03156v1`  |  **提交日期**: 2026-12-02
- **作者**: Hongbo Lan, Junbo Li, Jiaying Du, Zhenlin An, Minghan Li, Longfei Shangguan

Future personal agents will rely on battery-powered edge devices to capture visual input and on vision-language models (VLMs) to interpret these visual signals. Most methods for improving video-VLM efficiency reduce the visual tokens the VLM processes after RGB capture. However, the edge device still keeps capturing and encoding redundant frames that the VLM never uses, resulting in significant computation and energy waste. We introduce EventBridgeVLM, a novel VLM paradigm that keeps a low-power event camera active and uses its stream both to decide when to capture RGB frames and to represent…

---

### [AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment](https://arxiv.org/abs/2612.03001v1)

- **arXiv**: `2612.03001v1`  |  **提交日期**: 2026-12-02
- **作者**: Peng Xu, Chengcheng Wang, Linbo Wang, Xiaoheng Deng, Shaohua Wan

Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To address these limitations, we propose AeroVLA, a minimalist end-to-end vision-language-action framework. First, we introduce a dual-view perception strategy that reduces visual redundancy while preserving cues for forward navigation and…

---

### [DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://arxiv.org/abs/2612.02821v1)

- **arXiv**: `2612.02821v1`  |  **提交日期**: 2026-12-01
- **作者**: Zijian Chen, Gonçalo Faria, Jingming Zhuo, Rulin Shao, Shashank Gupta, Dongfu Jiang et al.

Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environment construction for coding agents, we introduce DR-Anything, a framework that co-designs research tasks and simulated search environments for long-horizon RL. Given a document collection and a small set of seeds, DR-Anything uses a Deep Research agent to synthesize questions and verifiers grounded in the collection,…

---

### [LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678v2)

- **arXiv**: `2612.01678v2`  |  **提交日期**: 2026-12-01
- **作者**: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma et al.

Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of humanoid capabilities. We introduce LocoMan, a large-scale dataset and benchmark comprising 121 tasks across six capability categories, emphasizing active lower-body engagement, coordinated manipulation, and long-horizon execution. With…

---

## 📅 2026-12-02

### [GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](https://arxiv.org/abs/2612.02290v1)

- **arXiv**: `2612.02290v1`  |  **提交日期**: 2026-12-01
- **作者**: Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov, Aleksei Staroverov, Anatoly Onishchenko, Damir Shodiev et al.

Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinement, and reuse of robot controllers. The framework combines coding agents, rollout-driven program refinement, and quality-diversity search to evolve executable closed-loop controllers operating on RGB or RGB-D observations and proprioception. Evaluating each offspring and its parent on identical task configurations…

---

### [Validity Matters: Few-Shot Adaptive Curation of Simulation Trajectories for Sim-to-Real Robot Imitation Learning](https://arxiv.org/abs/2612.01738v1)

- **arXiv**: `2612.01738v1`  |  **提交日期**: 2026-12-01
- **作者**: Shanshan Wang, Anlan Yu, Zaishu Chen, Wenjun Lyu, Haotian Wang, Sijing Duan et al.

Simulation offers a scalable source of demonstrations for robot imitation learning. However, demonstrations that successfully complete tasks in the source simulator may lead to task failures when replayed in the target environment due to discrepancies in dynamics and control conditions, potentially compromising downstream policy sim-to-real performance. Assessing this demonstration reliability through physical robot replays requires costly execution and limits the available target environment feedback for data curation. We introduce CAST, a few-shot adaptive curation framework based on replay…

---

### [LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.01678v1)

- **arXiv**: `2612.01678v1`  |  **提交日期**: 2026-12-01
- **作者**: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma et al.

Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of humanoid capabilities. We introduce LocoMan, a large-scale dataset and benchmark comprising 121 tasks across six capability categories, emphasizing active lower-body engagement, coordinated manipulation, and long-horizon execution. With…

---

### [Re-enact, Don't Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data](https://arxiv.org/abs/2612.01632v1)

- **arXiv**: `2612.01632v1`  |  **提交日期**: 2026-12-01
- **作者**: Zhuo Chen, Yuyu Yang, Heyang Zhang, Chengkun Li, Chenglei Li, Zhongxing Ren et al.

Useful demonstrations for humanoid learning span diverse scenes and tasks, satisfy physical constraints, and carry dense per-frame annotations. Human videos are a scalable source, typically used by reconstructing and retargeting human and object motion. However, monocular reconstruction errors often leave the robot penetrating surfaces or losing contact, and the problem becomes ill-posed in egocentric views where most of the body is out of sight. We argue that human video is most valuable for what happens (scene, objects, and actions) rather than how pixels move. We present ReEnact, a data…

---

### [From Sim to Real and Back: A Physics Simulator for FIRST Tech Challenge](https://arxiv.org/abs/2612.00691v1)

- **arXiv**: `2612.00691v1`  |  **提交日期**: 2026-12-01
- **作者**: Lening Li, Na Li

For low-cost robots such as those of FIRST Tech Challenge (FTC), we argue that much of the gap between simulation and the real robot lies in the control stack between robot code and motors, not in the rigid-body dynamics. Motor velocity and position loops run in the REV hub's firmware, and every hardware call takes time, so code tuned in a simulator that leaves these out can meet a different loop rate and motor response on the robot. None of the FTC simulators we found documents a model of either. We present an open-source simulator that runs teams' own robot code, compiled unmodified,…

---

### [Towards Adaptive Whole-Body Control for Humanoid Loco-Manipulation of Coupled Loads](https://arxiv.org/abs/2612.00188v1)

- **arXiv**: `2612.00188v1`  |  **提交日期**: 2026-11-30
- **作者**: Sri Aditya Deevi, Guillem Casadesus Vila, Grace X. Gao

Humanoids sent to disaster sites, remote facilities, or space habitats will need to move equipment and clear paths. This can mean walking while pushing or pulling an object such as a cart, a trolley, or a chair. A common design pairs a learned locomotion policy with a separate upper-body controller, which is convenient as long as the hands carry nothing. Once the hands close on such an object, the arms stay in a posture the locomotion policy may never have seen, and the object pushes back with forces that depend on how the robot moves. We study this coupling in simulation on the Fauna Sprout…

---

### [RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement](https://arxiv.org/abs/2611.41908v2)

- **arXiv**: `2611.41908v2`  |  **提交日期**: 2026-11-30
- **作者**: Xueyi Liu, Haozhe Cui, Xizhe Feng, He Wang, Li Yi

Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting. The framework uses real-world experience to improve both the training simulator and the deployed controller. Offline human guidance and coarse-physics-guided analysis…

---

## 📅 2026-12-01

### [RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement](https://arxiv.org/abs/2611.41908v1)

- **arXiv**: `2611.41908v1`  |  **提交日期**: 2026-11-30
- **作者**: Xueyi Liu, Haozhe Cui, Xizhe Feng, He Wang, Li Yi

Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting. The framework uses real-world experience to improve both the training simulator and the deployed controller. Offline human guidance and coarse-physics-guided analysis…

---

### [SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning](https://arxiv.org/abs/2611.41502v1)

- **arXiv**: `2611.41502v1`  |  **提交日期**: 2026-11-30
- **作者**: Tianyuan Dai, Kevin Lin, Yunfan Jiang, Minghuan Liu, Junhong Xu, Justin Tran et al.

Simulation offers a scalable source of robot training data, but constructing diverse, physically plausible assets and generating demonstrations across their different geometries remain two major bottlenecks. We introduce SimScale, an agentic synthetic data generation framework for policy generalization across diverse object geometries. Given a short description of an object category, SimScale searches diverse internet images and distills their shared structures and geometric variations into a category-level procedural generator. The generator is iteratively revised until it passes independent…

---

### [Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation](https://arxiv.org/abs/2611.39453v1)

- **arXiv**: `2611.39453v1`  |  **提交日期**: 2026-11-29
- **作者**: Zijian Xiao, Jinkun Hao, Yibin Liu, Zipeng Ye, Zilin Zhou, Zihan Gao et al.

Robo-use agents can accumulate reusable skills, but learning dexterous manipulation from scratch is costly. Egocentric human videos offer interaction priors whose transfer requires interactive scene reconstruction and cross-embodiment motion adaptation. We present Demo2Skill, a Real-to-sim-to-real framework that converts demonstrations into executable trajectories and callable skills. Agentic code-based Real2Sim grounds a parameterized scene in video, then refines its geometry and dynamics through multi-view comparison and MuJoCo tests, retaining verified modeling procedures. Agent-driven…

---

### [Intent-Aware Whole-Body Coordination for Human-Humanoid Collaborative Transport](https://arxiv.org/abs/2611.39356v1)

- **arXiv**: `2611.39356v1`  |  **提交日期**: 2026-11-29
- **作者**: Zhiyuan Song, Dezhi Qin, Zhihai Bi, Jinglan Xu, Kai Chen, Hang Zhao et al.

Human-humanoid collaborative transport combines human guidance with robotic load support to alleviate the physical demands of object transport. However, human partners convey motion intent through interaction forces, which also increase their physical burden and make reliable intent inference with reduced guiding force challenging. Furthermore, the robot must translate the inferred intent into coordinated whole-body motion to achieve object translation and tilting while maintaining balance under varying payloads. To address these limitations, we propose a hierarchical learning framework for…

---

## 📅 2026-11-26

### [What a Drop Reveals: Sim-to-Real Material Estimation for Deformable Objects from Video](https://arxiv.org/abs/2611.34894v1)

- **arXiv**: `2611.34894v1`  |  **提交日期**: 2026-11-25
- **作者**: Ziyue Peng, Yanxi Hu, Junyoung Kim, Andrew Chen, Jin Yang, Chandrajit L. Bajaj et al.

How an object deforms when it hits the ground reveals what it is made of. From a single real video of a drop, we estimate a deformable object's density-normalized stiffness $E/ρ$, and its yield stress $σ_Y/ρ$ when the impact causes plastic deformation, with a feed-forward predictor trained only in simulation. Real videos carry no material labels, so such predictors are developed and validated on synthetic data alone. We show that synthetic validation ranks their geometric inputs in the wrong order. Material acts through 3D deformation, and tracklets lifted to 3D with estimated depth are…

---

### [A 3D Simulator for Passive SPAD Imaging](https://arxiv.org/abs/2611.33498v1)

- **arXiv**: `2611.33498v1`  |  **提交日期**: 2026-11-24
- **作者**: Elia Mergaert, Rong Zou, Roberto Pellerito, Simone Nascivera, Davide Scaramuzza

Passive single-photon avalanche diode (SPAD) cameras provide short-exposure observations for low-light perception, but collecting task annotations for these sensors remains difficult, and annotated datasets are scarce. We present a 3D simulation pipeline that generates realistic photon detections together with camera-motion and semantic labels, enabling perception models to be trained on synthetic SPAD observations and applied directly to real-world data. The pipeline couples controllable scene geometry and motion with a sensor-informed observation model that accounts for photon shot noise,…

---

### [DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models](https://arxiv.org/abs/2611.32665v2)

- **arXiv**: `2611.32665v2`  |  **提交日期**: 2026-11-24
- **作者**: Sichen Wu, Qian Sun, Mengfan Liu, Weikai Qin, Bike Zhu, Hesheng Wang

Vision-language-action (VLA) models have achieved strong results in arm-centric manipulation, yet humanoid whole-body control (WBC) requires dynamic balance and tightly coupled full-body coordination. Existing hierarchical humanoid VLAs typically decouple motion generation from physical execution, leaving tracking and balance errors unable to directly optimize the VLA generator. We propose DiffGR00T, an end-to-end differentiable training framework that couples GR00T N1.7 with SONIC, a pretrained whole-body behavior foundation model. To enable execution-aware differentiable training, we…

---

## 📅 2026-11-25

### [DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models](https://arxiv.org/abs/2611.32665v1)

- **arXiv**: `2611.32665v1`  |  **提交日期**: 2026-11-24
- **作者**: Sichen Wu, Qian Sun, Mengfan Liu, Weikai Qin, Bike Zhu, Hesheng Wang

Vision-language-action (VLA) models have achieved strong results in arm-centric manipulation, yet humanoid whole-body control (WBC) requires dynamic balance and tightly coupled full-body coordination. Existing hierarchical humanoid VLAs typically decouple motion generation from physical execution, leaving tracking and balance errors unable to directly optimize the VLA generator. We propose DiffGR00T, an end-to-end differentiable training framework that couples GR00T N1.7 with SONIC, a pretrained whole-body behavior foundation model. To enable execution-aware differentiable training, we…

---

### [SkillHarness: Execution-Aware Coordination with Plug-and-Play Skills for Long-Horizon Traversal](https://arxiv.org/abs/2611.32186v1)

- **arXiv**: `2611.32186v1`  |  **提交日期**: 2026-11-24
- **作者**: Bailin He, Xiting Zhao, Kang Wang, Xinyu Zhou, Yongxing Cui, Haojie Liu et al.

Traversing complex terrain requires robots to coordinate diverse locomotion skills while adapting to unseen obstacles and changing environments. Although perceptive reinforcement learning enables agile locomotion, conventional multi-terrain locomotion rely on fixed policy, limiting adaptability and skill extensibility. Perceptual disturbances and unreliable skill transitions further challenge robust execution. To address these challenges, we propose SkillHarness, an execution-aware coordination framework that integrates a flexible, plug-and-play locomotion skill library. To enhance traversal…

---

### [Ada-BFM: Adapting Behavior Foundation Models for Humanoid Scene Interaction](https://arxiv.org/abs/2611.31863v1)

- **arXiv**: `2611.31863v1`  |  **提交日期**: 2026-11-24
- **作者**: Furui Xu, Weishuai Zeng, Zirui Wang, Kangning Yin, Jiacheng Bao, Huayi Wang et al.

Behavior Foundation Models (BFMs) have emerged as a promising paradigm for general-purpose humanoid control through pretraining on large-scale behavioral data. However, their proficiency in whole-body coordination does not readily extend to scene interaction, which requires adapting motion to scene-dependent geometric constraints and contact dynamics. To bridge this gap, we introduce Ada-BFM, a post-training framework that adapts pretrained BFMs for humanoid scene interaction. Ada-BFM augments the original architecture with a lightweight adapter, enabling interaction-specific adjustments…

---

### [One Phase Is Enough: Sim-to-Real Transfer with Direct Visual Reinforcement Learning](https://arxiv.org/abs/2611.31588v1)

- **arXiv**: `2611.31588v1`  |  **提交日期**: 2026-11-23
- **作者**: John Marangola, Antonia Bronars, Younghyo Park, Stephen Andrews, Kushal Kedia, Pulkit Agrawal

Sim-to-real reinforcement learning (RL) has enabled impressive robotic behaviors, yet deploying policies directly from vision remains challenging. A common approach first trains a teacher policy with RL using privileged state observations, then distills its behavior into a vision-based student via imitation. However, the resulting student can substantially underperform its teacher. Directly training visual policies with RL offers a promising alternative, but learning task-relevant visual representations from scratch can be sample-inefficient, making one-phase visual RL intractable. We propose…

---

## 📅 2026-11-24

### [Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation](https://arxiv.org/abs/2611.31098v1)

- **arXiv**: `2611.31098v1`  |  **提交日期**: 2026-11-23
- **作者**: Jinzhong Gu, Jiakai Chen, Xinyi Cao, Yan Shen, Hangke Sui, Shutian Zheng et al.

Scaling robot manipulation learning remains challenging due to the high cost of collecting real-world interaction data. Real-to-Sim-to-Real (Real2Sim2Real) offers a promising route by enabling policy learning in simulation grounded in real-world observations, yet scaling this paradigm across diverse tasks and physical interactions remains difficult. We introduce Real2Worlds2Real, a self-improving agentic framework that integrates scalable simulation-world construction with policy development. Given limited visual observations and task descriptions, its tool-orchestration harness constructs…

---

### [Part-wise Certified State Estimation of Articulated Objects from Passive Stereo](https://arxiv.org/abs/2611.30646v1)

- **arXiv**: `2611.30646v1`  |  **提交日期**: 2026-11-23
- **作者**: Orion Desbonnet, Kei Higuchi, Alex Sykes, Ayush Deshmukh, Victor Leve, Joao Moura et al.

Robots in manufacturing often handle thin, hinged objects known from CAD models that change shape during the task, like folding cartons. Monitoring such tasks requires estimating the object's articulation state, its pose and the shape of any semi-deformable part. Learning-based estimators generalise across objects but lose precision while handling thin parts. Model-based fitting is precise but often needs accurate depth, a close initial estimate and a clean object mask. We present part-wise certification of an articulated object's state, estimated from passive stereo. Our estimator rivals the…

---

### [Arcadian: Open-Source Humanoid Ecosystem for Accessible and Customizable Research and Education](https://arxiv.org/abs/2611.29868v1)

- **arXiv**: `2611.29868v1`  |  **提交日期**: 2026-11-23
- **作者**: Zelin Shen, Gabriel Ramos Salinas, Qiyu Zhang, Yue Qin, Chen Qian, Yanran Ding

Reproducing and modifying a meter-scale humanoid remains challenging for research and teaching groups with limited fabrication resources and engineering support. This paper presents Arcadian, an open-source humanoid ecosystem that offers accessible and customizable humanoid hardware and software with community support. Arcadian aims to strike a balance among cost-effectiveness, structural durability, and full customizability, lowering the barrier to entry for research and education. Specifically, this meter-scale humanoid adopts metal-embedded 3D printing to achieve a high strength-to-cost…

---

### [Tacinf: A Unified Tactile Infrastructure for Robot Manipulation](https://arxiv.org/abs/2611.29240v1)

- **arXiv**: `2611.29240v1`  |  **提交日期**: 2026-11-22
- **作者**: Qiwei Wu, Xiangyu Chen, Xin Xiang, Rui Zhang, Yihang Kang, Weiran Chen et al.

Force-aware manipulation requires robots to infer appropriate interaction forces from task context and tactile feedback. We present Tacinf, a low-cost, modular infrastructure that enables policies to predict robot actions and fingertip forces from task language, vision, and touch. Task instructions can optionally specify the desired force level. Tacinf integrates simulation data synthesis and tactile benchmarking (Tabero), vision-tactile-language-action (VTLA) policy learning, handheld data collection using the same gripper as robot deployment (Tacumi), and task-aligned sim-to-real evaluation…

---

### [Fast World Planner: Advantage-Aware Action-Chunk Policy for Online Planning](https://arxiv.org/abs/2611.28616v1)

- **arXiv**: `2611.28616v1`  |  **提交日期**: 2026-11-21
- **作者**: Jiangtao Kong, Yuchen Wang, Yandong Luo, Rongchao Xu, Guang Wang, Yanbing Mao et al.

Model Predictive Path Integral (MPPI) control is central to online planning for model-based reinforcement learning (MBRL), but its iterative refinement incurs planning latency. Reducing refinement iterations often degrades performance, motivating stronger policy guidance learned from the planner. However, existing methods typically learn from the planner through action-level alignment, which does not directly capture the complete $H$-step planner proposal. Moreover, planner imitation leaves further target improvement to online refinement. To address these limitations, we propose FaSt World…

---

## 📅 2026-11-20

### [Domain-Aware Conformal Prediction for Trustworthy Spacecraft Pose Estimation under Sim-to-Real Shift](https://arxiv.org/abs/2611.26065v1)

- **arXiv**: `2611.26065v1`  |  **提交日期**: 2026-11-19
- **作者**: Nidhal Eddine Chenni, Arunkumar Rathinam, Djamila Aouada

Autonomous rendezvous and proximity operations require not only an accurate estimate of the pose of the target spacecraft, but also a reliable indication of when this estimate can be trusted. Conformal prediction provides such an indication with a formal guarantee, by producing pose uncertainty sets that contain the true pose with a specified probability. Such a guarantee, however, assumes that calibration and test data follow the same distribution, an assumption that is violated in orbital perception, where labelled calibration images are available only from synthetic renderings while…

---

### [Fixing the Twin, Not the Detector: Sim-to-Real Roadside LiDAR Detection from Digital-Twin Data](https://arxiv.org/abs/2611.26035v1)

- **arXiv**: `2611.26035v1`  |  **提交日期**: 2026-11-19
- **作者**: KuanLin Chen, Feng-jui Kuo

Roadside LiDAR detectors are expensive to train on real labels, and digital twins promise to replace these labels, but a detector trained on a twin meets a different sensor, different objects and different annotation conventions on the real site. We describe the pipeline that placed first in the LUMPI track of the UrbanTwin Sim2Real LiDAR Challenge (IEEE BigData 2026 Cup, 0.5541 combined score) and fifth on its V2X-Real track (0.8102). Every detector is a CenterPoint model trained only on synthetic data, on a single 8 GB laptop GPU. Most of the gain came from correcting differences between…

---

### [ECHO: In-Context Behavior foundation model for Humanoid Whole-Body Control](https://arxiv.org/abs/2611.25778v1)

- **arXiv**: `2611.25778v1`  |  **提交日期**: 2026-11-19
- **作者**: Xingyi Wang, Bin Li, Jiyuan Shi, Chenyun Zhang, Weiji Xie, Xiangyu Miao et al.

Humanoid behavior foundation models (BFMs) acquire diverse skills through large-scale motion imitation and massively parallel reinforcement learning, yet broad behavioral capability does not ensure precise execution across physical conditions. Without distinguishing the underlying dynamics, policies may favor conservative compromises over environment-specific precision. We introduce ECHO, an in-context BFM that turns interaction experience into environment-specific control, separating general behavioral capability from dynamics-specific execution. Mixed and Annealed Sampling first establishes…

---

### [WEVO: World Model-Enabled VLA Optimization for Whole-Body Loco-Manipulation](https://arxiv.org/abs/2611.25251v1)

- **arXiv**: `2611.25251v1`  |  **提交日期**: 2026-11-18
- **作者**: Qianzhong Chen, Muyuan Lin, Yuyin Sun, Mac Schwager, Cheng-Hao Kuo, Roberto Martín-Martín

Reinforcement learning (RL) can improve vision-language-action (VLA) policies beyond imitation, but humanoid exploration is unsafe and simulator RL can exploit residual sim-to-real gaps. We present WEVO, a teleoperation-free framework for post-training a whole-body humanoid VLA in an action-conditioned video world model (WM). Simulated manipulation and locomotion play data improve contact-dynamics and viewpoint-change prediction. A VLA trained on synthetic demonstrations collects 20 autonomous real robot rollouts per task to align the WM with deployment observations. The VLA, whole-body…

---

## 📅 2026-11-19

### [Pixel2Perspective: A Benchmark for Multi-Modal and Multi-View Generalization in Vision-Language Models](https://arxiv.org/abs/2611.24327v1)

- **arXiv**: `2611.24327v1`  |  **提交日期**: 2026-11-18
- **作者**: Aditya Gandhamal, Aniruddh Sikdar, Arya Kishor, Suresh Sundaram

Embodied AI systems, such as drones and autonomous vehicles, improve navigation by enhancing perception in environments containing unseen objects. While Visual Language Models (VLMs) offer strong image understanding, their real-world application is underexplored. For effective deployment, open-vocabulary semantic segmentation (OVSS) models, leveraging models like CLIP to assign pixel-level labels from text, must be robust to outdoor conditions, adverse weather, and varying viewpoints. Despite their potential, these models encounter significant challenges in cross-domain generalization,…

---

### [EyeDiT: Anatomy-Grounded Multi-Modal Eye Generation and Simulation](https://arxiv.org/abs/2611.23670v1)

- **arXiv**: `2611.23670v1`  |  **提交日期**: 2026-11-18
- **作者**: Yonghan Lee, Zachary Willms, Kun Liu, Pushkar Anand, Ali Behrooz, Dmitri Model et al.

Synthetic eye data are critical for rapid development of eye tracking (ET) in AR/VR applications. However, existing synthetic eye generators are largely image-centric and lack a high-quality underlying 3D anatomy of the eye, which limits their control mainly to the gaze and provides no anatomical labels. To address this problem, we propose EyeDiT, an anatomy-grounded, multi-modal 3D eye generation and simulation model trained with optical coherence tomography (OCT), labeled anatomy point clouds and near-eye images. Our pipeline first trains a Multi-Modal Anatomy Variational Autoencoder (VAE),…

---

### [RFW-S: Everyday Deformable Objects with Independent Simulation Verification](https://arxiv.org/abs/2611.23056v2)

- **arXiv**: `2611.23056v2`  |  **提交日期**: 2026-11-17
- **作者**: Jiarui Guo, Saining Zhang, Jiaying Wan, Jiawei Weng, Junhao Chen, Rui Zhang et al.

Large-scale robotic simulation requires diverse deformable objects with executable physical properties and realistic interaction behaviors. However, existing 3D asset collections primarily emphasize visual diversity, while scalable physical construction and verification remain challenging. We introduce RFW-S, a large-scale dataset of 83,365 simulation-verified assets spanning 485 everyday categories across five structural families: soft solids, cloth sheets, shells, garments, and bags. We develop an automated pipeline integrating reference-guided 3D generation, structure-aware physical…

---

### [Exploring the link between predictive uncertainty and the sim-to-real gap in deep learning models utilizing synthetic data](https://arxiv.org/abs/2611.21365v2)

- **arXiv**: `2611.21365v2`  |  **提交日期**: 2026-11-16
- **作者**: Alexander Moriz, Lukas Krebs, Amon Göppert, Robert H. Schmitt

Today, state-of-the-art methods for quality control (QC) are based on Machine Vision, combining deep learning (DL) models with camera-based inspection. Yet, the integration of such solutions in industrial applications is often impeded by data sparsity and trust in model reliability. While synthetic data offers a promising approach to generate the necessary data with perfect annotations, it poses risks related to performance degradation due to the possible occurrence of the sim-to-real gap. This study conducts experiments using the ensemble method to estimate the predictive uncertainty of DL…

---

## 📅 2026-11-18

### [RFW-S: Everyday Deformable Objects with Independent Simulation Verification](https://arxiv.org/abs/2611.23056v1)

- **arXiv**: `2611.23056v1`  |  **提交日期**: 2026-11-17
- **作者**: Jiarui Guo, Saining Zhang, Jiaying Wan, Jiawei Weng, Junhao Chen, Rui Zhang et al.

Large-scale robotic simulation requires diverse deformable objects with executable physical properties and realistic interaction behaviors. However, existing 3D asset collections primarily emphasize visual diversity, while scalable physical construction and verification remain challenging. We introduce RFW-S, a large-scale dataset of 83,365 simulation-verified assets spanning 485 everyday categories across five structural families: soft solids, cloth sheets, shells, garments, and bags. We develop an automated pipeline integrating reference-guided 3D generation, structure-aware physical…

---

### [Practice in Text, Act in Pixels: Correcting Where Perception Fails](https://arxiv.org/abs/2611.22722v1)

- **arXiv**: `2611.22722v1`  |  **提交日期**: 2026-11-17
- **作者**: Zhongling Xu, Hairong Wang

GUI agents can learn cheaply from a text view of an interface and act on screenshots through a vision-language screen reader. Yet on a simulated mobile platform with a low-cost reader, policies that complete most tasks in text fail on many of the same tasks on screenshots. We ask where a small budget of real screenshots is best spent to close this gap. We find that the reader's misreads are systematic and recur on the same interface elements. Noise matched to the reader's error rates, a natural sim-to-real remedy, misses this structure, and in a pre-specified comparison it did not beat…

---

### [ASTRA: ASV Simulator for Transferable Realistic Autonomy](https://arxiv.org/abs/2611.21789v1)

- **arXiv**: `2611.21789v1`  |  **提交日期**: 2026-11-16
- **作者**: Tsimafei Lazouski, Cody Sheltraw, Alan Papalia, Maani Ghaffari

Autonomy development for marine autonomous surface vehicles (ASVs) remains challenging because field testing is costly and difficult to reproduce. Existing marine simulation tools provide mature capabilities in vessel dynamics, robotics integration, and visual rendering, but these strengths are emphasized differently across platforms. This paper presents ASTRA, an ASV simulation framework built in NVIDIA Isaac Sim that combines marine vehicle dynamics, photorealistic perception, and Robot Operating System (ROS 2) autonomy interfaces within a common environment. ASTRA incorporates a…

---

## 📅 2026-11-17

### [Exploring the link between predictive uncertainty and the sim-to-real gap in deep learning models utilizing synthetic data](https://arxiv.org/abs/2611.21365v1)

- **arXiv**: `2611.21365v1`  |  **提交日期**: 2026-11-16
- **作者**: Alexander Moriz, Lukas Krebs, Amon Göppert, Robert H. Schmitt

Today, state-of-the-art methods for quality control (QC) are based on Machine Vision, combining deep learning (DL) models with camera-based inspection. Yet, the integration of such solutions in industrial applications is often impeded by data sparsity and trust in model reliability. While synthetic data offers a promising approach to generate the necessary data with perfect annotations, it poses risks related to performance degradation due to the possible occurrence of the sim-to-real gap. This study conducts experiments using the ensemble method to estimate the predictive uncertainty of DL…

---

### [QTOP: Scaling Humanoid Motion Tracking with Quantile Critics](https://arxiv.org/abs/2611.20791v1)

- **arXiv**: `2611.20791v1`  |  **提交日期**: 2026-11-16
- **作者**: Markus Peschl, Dana Kianfar, Daniel Dijkman

Learning human motion tracking policies through reinforcement learning (RL) has emerged as a core capability that underpins a majority of recent progress in humanoid whole-body control. However, achieving generalization to unseen motions at high fidelity requires jointly scaling training to thousands of GPU and dataset hours. This work hypothesizes that motion tracking is inherently compute-bound because training on a diverse set of motions introduces learning interference, similar to multi-task RL. To tackle this, we propose Quantile Tracking Optimization (QTOP), which improves sample…

---

### [Unreasonable Confidence from Simulator Misspecification: Directional Robustness on the SPEED+ Sim-to-Real Benchmark](https://arxiv.org/abs/2611.20321v1)

- **arXiv**: `2611.20321v1`  |  **提交日期**: 2026-11-15
- **作者**: Nikolay Dolgov

Vision-based navigation systems for orbit must be trained almost entirely on synthetic imagery, because real labelled images of a given spacecraft in flight rarely exist. Benchmarks like SPEED+ are built for that situation: the training set comes from a simulator, and the test sets are real images of a satellite mockup under two kinds of lighting. That simulator approximates how light reflects off mylar and aluminium, and like every scientific simulator it is misspecified. Its error is radiometric, since it misses the specular highlights, hard shadows and sensor saturation common in real…

---

### [DAPPT: Domain-Aware Policies from Procedural Trajectories for Sim-to-Real Dexterous Tool Use](https://arxiv.org/abs/2611.20202v1)

- **arXiv**: `2611.20202v1`  |  **提交日期**: 2026-11-15
- **作者**: Beining Han, Jia Deng

Sim-to-real RL has achieved impressive results in dexterous manipulation but remains limited to tasks with accurate rigid-body simulation. However, these methods cannot be applied to skills that involve deformable and particles, with which the simulation speed will become too slow for large-scale RL learning. We present DAPPT, a sim-to-real framework for end-to-end dexterous tool-use manipulation skills, e.g., sand scooping, play-dough rod-rolling, without simulating non-rigid materials. Our method learns a domain-aware RL policy by tracking procedural trajectories parameterized by domain…

---

### [Sim-to-Real Room-Mediated Object-Goal Navigation with ROS 2 and Nav2](https://arxiv.org/abs/2611.19720v1)

- **arXiv**: `2611.19720v1`  |  **提交日期**: 2026-11-15
- **作者**: Matthew Chua, Adam Scicluna, Gavin Paul

Although object-goal navigation (ObjectNav) approaches are usually evaluated in simulation, which offers scale and repeatable environments, real-world deployments are rarely examined beyond feasibility demonstrations. This paper presents the deployment of Room-Mediated Co-occurrence, an ObjectNav policy that reasons over Room Probability Vectors (RPVs), on two robotic platforms (Boston Dynamics Spot and Clearpath Robotics TurtleBot 4) through a robot-agnostic ROS 2 bridge. We study how these semantic priors generalise to physical environments and describe the adaptations required to transfer…

---

### [Towards Probabilistically Safe Reinforcement Learning: Theory and Deployment on Humanoid and Aerial Robots](https://arxiv.org/abs/2611.19616v1)

- **arXiv**: `2611.19616v1`  |  **提交日期**: 2026-11-14
- **作者**: Pol Mestres, Varun Gabbita, Jason H. K. Siu, Sergio A. Esteban, Hampus Serneke, Joel W. Burdick et al.

Reinforcement learning (RL) enables robots to acquire complex skills, but standard RL formulations do not guarantee that learned policies satisfy safety constraints, which limits their use in safety-critical settings. Existing safe RL methods with provable guarantees typically support only restricted classes of constraints and require unbiased estimators of the objective and constraint functions, which prevents their direct integration with state-of-the-art algorithms such as proximal policy optimization (PPO). In this paper, we extend the recently introduced robust safe gradient flow-based…

---

### [Residual Reinforcement Learning for Visual Servo Control with Zero-Shot Sim-to-Real Transfer](https://arxiv.org/abs/2611.19318v1)

- **arXiv**: `2611.19318v1`  |  **提交日期**: 2026-11-14
- **作者**: Mahdi Nobar, Alisa Rupenyan, John Lygeros, Jürg Keller

We address tracking a moving object on a conveyor with a Franka Emika Panda robot arm, despite an imprecise digital twin, measurement errors, and noise. Our novel approach augments a loop-shaped inverse-Jacobian PI controller with a residual policy learned via Soft Actor-Critic in the digital twin. A delay-compensated Kalman filter fuses out-of-sequence camera measurements to provide latency-aware moving target position estimates. We compare the achieved performance to a performance bound for a class of model-based controllers derived from a frequency-domain sensitivity analysis, quantifying…

---

### [A Unified Control Framework, Mathematical Model, and Five-layer Closed-loop Case Study for Embodied Intelligence Control Systems](https://arxiv.org/abs/2611.19187v1)

- **arXiv**: `2611.19187v1`  |  **提交日期**: 2026-11-14
- **作者**: Yiwei Zhou, Zhongcheng Lei, Xiaoran Dai, Wenshan Hu, Hong Zhou

Embodied intelligence holds that an agent develops cognition and behavior through real-time body-environment interaction, so its control system must tightly couple perception, decision making, learning, optimization, constraints, and physical execution. This report asks whether a unified framework exists, how its mathematical models unify, and how the framework is realized computably. Four conclusions emerge. (1) No single framework is accepted, but the field converges on a common skeleton: from operational-space and whole-body control to MPC, reinforcement learning, active inference, and…

---

## 📅 2026-11-16

### [Heavy Metal Acrobatics: Learning Dynamic Control for Skid-Steer Loaders](https://arxiv.org/abs/2611.18365v1)

- **arXiv**: `2611.18365v1`  |  **提交日期**: 2026-11-13
- **作者**: Pierre-Jean Lorentz, Pascal Egli, Edo Jelavic, Cliff Li, Ramitha Sundar, Harikrishnan Suresh et al.

Automation of heavy machinery offers the opportunity to improve productivity in mechanized industries such as construction, mining, and material handling. Yet, automation of such machines is challenged by their complex dynamics, in part because of hydraulic actuation that involves fluids, flexible elements, and nonlinear delays. A concomitant challenge is the size and weight of these machines, which can make experiments on the physical systems exceedingly dangerous. Here, we show that \ac{RL} in simulation, followed by transfer of the learned policies from simulation to reality, can…

---

### [TouchTwin: Scaling Human Touch Data via Real-to-Sim-to-Real](https://arxiv.org/abs/2611.17619v1)

- **arXiv**: `2611.17619v1`  |  **提交日期**: 2026-11-13
- **作者**: Huiwen Han, Nuo Chen, Ziyao Zeng, Dayou Li, Hao Wang, Amir Hossein Rahmati et al.

Human demonstrations are becoming the main source of data for dexterous manipulation, and real-to-sim-to-real pipelines multiply each demonstration in simulation. These pipelines rebuild the interaction from vision, which recovers how the hand moves. Which fingers touch, when, and how hard remain unobserved, because a hand pose shows where each finger stops on the surface rather than how far it is driven to close. This gap is a force gap: on held-out recordings, a hand policy that imitates the observed pose grips with 0.31x the recorded force, and a policy trained on physics replays of…

---

## 📅 2026-11-13

### [Fog-FWL: A Large-Scale Full-Waveform LiDAR Dataset for Recovering Fog-Hidden Objects](https://arxiv.org/abs/2611.16742v1)

- **arXiv**: `2611.16742v1`  |  **提交日期**: 2026-11-12
- **作者**: Kazuma Ikeda, Kotaro Oishi, Ryosei Hara, Ryo Yoshida, Takahiro Kado, Ibuki Fujioka et al.

LiDAR is a core sensor for autonomous driving, yet it is highly vulnerable to fog. Fog scattering produces strong backscatter near the sensor and attenuates reflections from objects behind it, so weak object returns are often discarded by the peak detection that converts received signals into point clouds. Full-waveform LiDAR (FWL), which records the received optical signal before peak detection, retains these weak returns, but the lack of suitable data has prevented research on recovering fog-hidden objects from FWL. We present Fog-FWL, a dataset foundation for this task that consists of a…

---

### [Memory-Efficient Parallel Policy Learning for Collapse-Reactive Retreat via Hybrid Terrain Modeling](https://arxiv.org/abs/2611.16337v1)

- **arXiv**: `2611.16337v1`  |  **提交日期**: 2026-11-12
- **作者**: Yuki Kadokawa, Ritsuki Matsunaga, Yuqi Yang, Edgar Anarossi, Takamitsu Matsubara

At disaster sites and on unstable slopes, robot contact can collapse uninspected terrain, requiring retreat upon support loss. Massively parallel reinforcement learning of collapse-reactive retreat requires independent state--action experiences. However, on shared rigid-body collapsible terrain, one robot's collapse alters others' contacts without direct interaction. We call this indirect interference. Duplicating terrain objects prevents this but is memory-intensive, limiting parallel sampling. Our key insight is that policy learning does not necessarily require rigid-body collapse modeling,…

---

### [Embedded Sim-to-Real Visual Servoing: Learned Reaching and Force-Guided Placement](https://arxiv.org/abs/2611.15658v1)

- **arXiv**: `2611.15658v1`  |  **提交日期**: 2026-11-11
- **作者**: Dezhi Sun, Duy Khang Banh, Kenan Niu

Embedded perception-to-control systems must combine visual targeting with reliable contact handling under tight computational constraints. We present a shared architecture on an NVIDIA Jetson AGX Orin controlling a Franka Research 3 through Cartesian impedance control. RealSense D435i observations, YOLO11-seg segmentation, depth back-projection, and hand--eye calibration provide metric robot-frame targets. We compare two strategies: compact proximal policy optimization (PPO) policies transferred from simulation for object- and hole-region reaching, and force-guided Cartesian placement using…

---

### [Sim-to-Real Powertrain Vibration Control via Model-Based Assisted Domain-Randomized Reinforcement Learning](https://arxiv.org/abs/2611.15133v1)

- **arXiv**: `2611.15133v1`  |  **提交日期**: 2026-11-11
- **作者**: Heisei Yonezawa, Ansei Yonezawa, Itsuro Kajiwara

Controllers designed from nominal models often degrade on mechanical systems with nonlinearities and parametric variations, such as automotive powertrains with backlash. Deep reinforcement learning (DRL) with domain randomization can acquire robustness to such model discrepancies, but wide randomization destabilizes training and yields conservative policies, and experimental transfer of such policies has rarely been demonstrated in vibration control. This paper presents model-based controller assisted domain randomization (MBCADR), a framework that integrates model-based control into…

---

### [CFGComposer: Compositional Audio-Text-to-Motion Generation via Copula Score Correction](https://arxiv.org/abs/2611.15101v1)

- **arXiv**: `2611.15101v1`  |  **提交日期**: 2026-11-11
- **作者**: Pengyang Shi, Jinlu Zhang, Chunze Lin, Yizhou Wang, Li Yi

Generating whole-body gestures that are simultaneously rhythmically synchronized with speech audio and semantically aligned with text descriptions is a fundamental challenge in embodied AI and social robotics. We tackle this Audio-Text-to-Motion (AT2M) problem by composing two independently-trained diffusion models at inference time and refine bias in joint inference by modeling the copula score $s_I$. A rigorous theoretical analysis reveals that naive epsilon blending corresponds to a Product-of-Experts formulation that omits the copula score $s_I$: the cross-modal interaction between audio…

---

### [MiniPose: Miniature-Based Real Data Collection for 6D Pose Estimation of Large Industrial Pipe Segments](https://arxiv.org/abs/2611.15066v1)

- **arXiv**: `2611.15066v1`  |  **提交日期**: 2026-11-11
- **作者**: Hyunjun Kim, Youngjin Seo, Sungwon Seo, Jiyou Shin, Kunwoo Kim, Chanyong Park et al.

6-DOF pose estimation of large and heavy industrial objects, such as large piping systems in shipyards and structural components in petrochemical plants, remains relatively underexplored in robotic perception. Repeatedly repositioning large objects is physically and spatially demanding, making it difficult to acquire real training data with sufficient pose diversity. Synthetic data offer a scalable alternative, but faithfully reproducing real RGB-D observations, particularly the structured measurement errors of real depth sensors, remains difficult. We propose MiniPose, a practical pipeline…

---

### [Genie Sim Benchmark: Real-to-Sim Fidelity and Evaluation](https://arxiv.org/abs/2611.15020v1)

- **arXiv**: `2611.15020v1`  |  **提交日期**: 2026-11-11
- **作者**: Di Yang, Da Huang, Yang Lv, Fan Yang, Yi Lu, Zheyuan Xing et al.

We evaluate Genie Sim Benchmark through paired real-simulation tasks and complementary system-identification studies. Across 22 robot-task pairs spanning 16 task names, task-specific pi0.5 policies fine-tuned on real-robot data achieve a descriptive Score correlation of 0.9686, MAE 0.0405, RMSE 0.0520, with simulation-real differences from -0.110 to +0.080. G2 crsB experiments assess long-horizon closed-loop position and joint-side torque agreement, while five representative object cases examine identification and cross-engine contact transfer. A separate 32.6503 s teleoperation trajectory,…

---

## 📅 2026-11-11

### [RedirectMimic: Local Motion Content Redaction for Humanoid Whole-Body Control](https://arxiv.org/abs/2611.14049v1)

- **arXiv**: `2611.14049v1`  |  **提交日期**: 2026-11-10
- **作者**: Zepeng Wang, Xiaochuan Shi

Humanoid motion interfaces should accommodate application-specific movement constraints while retaining useful reference behavior. Local content redaction requires a controller to replace selected movements even when it continues to receive the original reference. Removing the tracking incentive for those movements leaves their replacement unspecified. We introduce RedirectMimic, which separates the reference observed by the actor from the target used to train its execution. A rule-generated edited reference guides tracking rewards during proximal policy optimization, while the deployed…

---

### [DeRep: Learning Depth Representations for End-to-End Navigation in Cluttered Environments](https://arxiv.org/abs/2611.13499v1)

- **arXiv**: `2611.13499v1`  |  **提交日期**: 2026-11-10
- **作者**: Hanyu Jin, Kenji Shimada

End-to-end navigation in cluttered environments relies on compact visual representations to support collision avoidance and goal-directed motion. Existing methods typically learn these representations jointly with the policy or through observation reconstruction, which does not explicitly specify what information the representation should preserve. Moreover, they are usually evaluated with a single downstream policy learner, although the benefit of a representation may depend on how the policy is learned. It therefore remains unclear how different representation-learning objectives affect…

---

## 📅 2026-11-10

### [Embodied First Exam](https://arxiv.org/abs/2611.12177v1)

- **arXiv**: `2611.12177v1`  |  **提交日期**: 2026-11-09
- **作者**: Kangrui Wang, Qineng Wang, Changhe Chen, Pingyue Zhang, Chi Gui, Feishi Wang et al.

Early successes on agentic robotics point to a potential paradigm shift toward using coding agents to control robots. Existing robotics benchmarks are built around visuomotor policy learning, leaving it open whether coding agents can reliably control diverse robots under physical-world constraints. We therefore introduce the Embodied First Exam, a unified, comprehensive, and agent-native evaluation framework where coding agents can choose their own control approach: direct control, code to control, or train a policy to control. We hope it serves as a first exam for coding agents before they…

---

### [LHNav: Long-Horizon Humanoid Navigation via Multirate Coordination and Physics-Grounded Action Data](https://arxiv.org/abs/2611.12136v1)

- **arXiv**: `2611.12136v1`  |  **提交日期**: 2026-11-09
- **作者**: Xueyang Wang, Zehong Shen, Dingkun Wei, Huaijin Pi, Changpeng Wang, Xing Zhu et al.

We study humanoid navigation across multiple destinations under long-horizon language instructions. This task is challenging because robots must maintain progress across successive goals while continuously producing natural, stable whole-body motion through confined spaces. However, task decomposition in existing methods does not by itself ensure progress throughout execution, while waypoint-based navigation does not guarantee natural, route-faithful whole-body motion. Our key idea is to organize navigation into three complementary roles operating at different time scales: a Brain for task…

---

### [From Festival Video to the Stage: A Sim-to-Real Ladder for Long-Horizon Expressive Whole-Body Dance on a Commercial Humanoid](https://arxiv.org/abs/2611.11127v1)

- **arXiv**: `2611.11127v1`  |  **提交日期**: 2026-11-08
- **作者**: Hesham Shehata

We present a pipeline for transferring Awa Odori, a traditional Japanese festival dance, from monocular video to a commercial Unitree G1 EDU humanoid. The pipeline combines human mesh recovery, kinematic retargeting, reinforcement learning for motion tracking in simulation, and onboard deployment via ONNX. Training ran on a single RTX 5070 GPU. An eleven-version deployment ladder evaluated on hardware examines three interventions. We detect and repair silent corruption of deployment artifacts, model state-estimator drift during training, and edit the reference motion to support stable…

---

### [Zero-Shot VLA Adaptation with Retrieved Guidance](https://arxiv.org/abs/2611.10894v1)

- **arXiv**: `2611.10894v1`  |  **提交日期**: 2026-11-07
- **作者**: Subin Kim, Anh-Quan Pham, Dinesh Jayaraman

Pre-training large parametric "Vision-Language-Action" (VLA) models on large demonstration datasets has recently yielded promising results for general-purpose manipulation. However, these models still struggle under even small domain shifts relative to the training data, such as changes in camera viewpoint, background, object identity, or robot morphology. Motivated by the success of Retrieval-Augmented Generation (RAG) in language models, we pursue retrieval to boost VLA performance. Specifically, we seek to leverage retrieval from domain-mismatched, "in-the-wild" demonstration datasets like…

---

### [GUARD: Anomaly-Informed Q-Steering for Generative Robot Policies in Dexterous Manipulation](https://arxiv.org/abs/2611.10343v1)

- **arXiv**: `2611.10343v1`  |  **提交日期**: 2026-11-07
- **作者**: Aryaman Gupta, Xiaoyue Wu, Rana Soltani Zarrin, Mark Van der Merwe

Generative robot policies based on diffusion and flow matching can model complex, multimodal behaviors, but remain susceptible to covariate shift during closed-loop execution. Existing approaches mitigate such failures through additional demonstrations, policy fine-tuning, or test-time guidance, but often require human intervention, engineered rewards, or other task-specific signals. We introduce GUARD, an anomaly-informed Q-steering framework that leverages the policy's training distribution to construct a dense, failure-anticipatory steering signal. GUARD pairs sparse task rewards with…

---

## 📅 2026-11-09

### [Autonomous Particle Image Velocimetry Using Zero-Shot Sim-to-Real Reinforcement Learning](https://arxiv.org/abs/2611.09679v1)

- **arXiv**: `2611.09679v1`  |  **提交日期**: 2026-11-06
- **作者**: Chang Rajani, Luke Sebastien Marsden, Stephan Kunz, Claudio Mucignat, Ivan Lunati

Particle image velocimetry (PIV) reconstructs a flow field from the motion of tracer particles but the reconstruction quality is bounded by how well the flow structure of interest is resolved in the images. The acquisition position is typically fixed by the operator before the measurement. We cast camera placement as a sequential decision-making problem and train a reinforcement learning agent to control a 6-DoF manipulator equipped with a camera, enabling it to locate, frame and resolve a hydrofoil wake in a water tunnel. The agent commands the camera pose and observes the scene only through…

---

### [DKWBC: Decoupling Motion Tracking and Balancing for Humanoid Whole-Body Control](https://arxiv.org/abs/2611.09605v1)

- **arXiv**: `2611.09605v1`  |  **提交日期**: 2026-11-06
- **作者**: Dingkun Wei, Zehong Shen, Huaijin Pi, Xueyang Wang, Xing Zhu, Hujun Bao et al.

Humanoid whole-body control requires a robot to track diverse reference motions while maintaining balance under gravity, torque limits, contact switching, and external disturbances. Existing reinforcement-learning-based trackers typically learn control outputs that jointly address motion tracking and balance. However, similar reference poses can correspond to substantially different dynamic demands, requiring a unified policy to learn motion-dependent control requirements alongside balance corrections. This can complicate learning and lead to high-frequency fluctuations in control outputs. We…

---

### [Probably Safe Sim-to-Real Transfer with Lifetime Validity](https://arxiv.org/abs/2611.09344v1)

- **arXiv**: `2611.09344v1`  |  **提交日期**: 2026-11-06
- **作者**: Rohan Tangri, Jan-Peter Calliess

We present Dejavu, a method that makes sim-to-real transfer of reinforcement learning policies in constrained Markov decision processes probably safe over an unbounded sequence of policy updates. An anytime valid test using per-decision importance sampling and a betting confidence sequence certifies each candidate trained in simulation before deployment using only trajectories collected by a safe baseline policy operating in production. Simulation quality does not affect the safety guarantee, only the production sample efficiency of the method. Finally, a summable per-test failure probability…

---

### [RevoSim: Scalable Multimodal Tactile Simulation for Dexterous Manipulation](https://arxiv.org/abs/2611.08939v1)

- **arXiv**: `2611.08939v1`  |  **提交日期**: 2026-11-06
- **作者**: Ke Zhang, Lixin Xu, Ziyi Wang, Xiyue Dong, Jie Tan, Lianghu Shao et al.

We present RevoSim, a scalable and high-fidelity multimodal tactile simulator for the BrainCo Revo3 hand that jointly models 285 piezoresistive taxels and five visuotactile fingertips. RevoSim efficiently generates synchronized pressure, depth, RGB, and marker-displacement observations; on a single RTX 5090, its depth-conditioned marker-displacement configuration supports up to 4,096 parallel environments. We train in-hand manipulation and grasping policies entirely in simulation, establishing a foundation for future sim-to-real transfer. Project page:…

---

## 📅 2026-11-06

### [TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation](https://arxiv.org/abs/2611.07881v1)

- **arXiv**: `2611.07881v1`  |  **提交日期**: 2026-11-05
- **作者**: Yijiong Lin, Wenhao He, Toby Jack, Max Yang, Haoran Li, Nathan F. Lepora

Robotic simulators that represent shear within tactile sensing are becoming increasingly important for contact-rich manipulation. However, simulating contact shear with high-fidelity deformable or soft-body simulation is computationally demanding, limiting scalability to large-scale reinforcement learning. Here we introduce \textit{TactileLab}, a scalable multimodal tactile simulation framework built on IsaacLab, with a particular focus on a new optical-flow-based tactile representation termed \textit{simulated tactile flow}. Instead of relying on soft-body physics to model shear deformation,…

---

### [An Empirical Study of Reinforcement Learning for Keypoint Positioning of Deformable Linear Objects](https://arxiv.org/abs/2611.07261v1)

- **arXiv**: `2611.07261v1`  |  **提交日期**: 2026-11-05
- **作者**: Vinay Rodrigues, Sara Zeynalpour, Gokhan Solak, Sebastian Hjorth, Arash Ajoudani

Deformable linear object (DLO) manipulation is challenging because high-dimensional configurations, nonlinear contact dynamics, and diverse material and geometric properties produce a broad range of object responses that are both difficult to model and data-intensive to learn. This work studies reinforcement learning for planar manipulation of a one-end-grasped DLO, focusing on training efficiency, observation design, robustness, and zero-shot sim-to-real transfer. We compare three Proximal Policy Optimization training stacks and find that the GPU-parallel MuJoCo Playground stack enables…

---

## 📅 2026-11-04

### [HLO-AMP: Hierarchical Loco-Manipulation from Object-Aware Motion Priors](https://arxiv.org/abs/2611.05113v1)

- **arXiv**: `2611.05113v1`  |  **提交日期**: 2026-11-03
- **作者**: Jean-Pierre Sleiman, Bilal Hammoud, He Li, Jonathan Foster, Sylvain Bertrand, Jessica K. Hodgins et al.

Hierarchical pipelines for humanoid loco-manipulation typically pair a task-agnostic whole-body controller (WBC) with a downstream task policy. Such WBCs are often trained through manual reward shaping, which yields visibly machine-like motions; more consequentially, they are trained without the manipulated object in the scene. Object dynamics are instead approximated through randomized end-effector force disturbances, a proxy that fails to reproduce the distributed multi-contact wrench a real payload applies across the arms and torso, with the gap becoming critical near the platform's…

---

### [MABEL: An Open Anthropomorphic Mobile Bimanual Platform for Teleoperation and Learning](https://arxiv.org/abs/2611.04083v1)

- **arXiv**: `2611.04083v1`  |  **提交日期**: 2026-11-02
- **作者**: Qilong Cheng, Rooholla Khorrambakht, Mohamed Yassine Kabouri, Quang Nam Nguyen, Luca Macesanu, Haoran Zhou et al.

As robot learning moves beyond the tabletop, many tasks require mobility, adjustable reach, active perception, and bimanual dexterity. Commercial platforms combining these capabilities are costly, while affordable open-source alternatives cover only a subset and require software integration. We present MABEL, an open-source anthropomorphic mobile bimanual robot with 56 degrees of freedom (DOF) and a US$8.1k parts cost. It combines two 7-DOF arms with 17-DOF hands, a pitching torso, a lift, a 3-DOF neck, and a holonomic base. Back-drivable arms and torso support compliant interaction, with…

---

### [A Practical Causal Framework for Autonomous Mobile Robots: From Simulation to Real-World Human Environments](https://arxiv.org/abs/2611.04027v1)

- **arXiv**: `2611.04027v1`  |  **提交日期**: 2026-11-02
- **作者**: Luca Castri, Gloria Beraldo, Nicola Bellotto

Causal inference has emerged as a powerful paradigm enabling robots to make safe, efficient decisions by reasoning about the ``why'' behind events. However, its real-world application is hindered by the difficulty of collecting causal data, especially in human-populated environments where training takes time, while users expect immediate operation. To this end, we tackle the challenge of transferring simulation-learnt causal relations to the real world with minimal effort. While retaining the invariant high-level causal structure, we empirically demonstrate the system adapts efficiently to…

---

### [FlowBench: Counterfactual Imagination Training for Spatial Intelligence](https://arxiv.org/abs/2611.03937v1)

- **arXiv**: `2611.03937v1`  |  **提交日期**: 2026-11-02
- **作者**: Yifan Liu, Baihan Zhang, Khai Loong Aw, Klemen Kotar, Daniel L. K. Yamins

Humans imagine scene changes under hypothetical motions, an ability central to spatial reasoning and robotic planning. However, this capability remains underexplored in vision-language models and world models. We formalize this capability as Counterfactual Spatial Imagination (CSI) and introduce FlowBench, a resource for training and evaluating both, with 428K training examples spanning simulated and real-world scenes, household environments and tabletop manipulation, and diverse question types. A scalable, fully automatic pipeline pairs each hypothetical motion with spatial questions and, in…

---

### [Clinician-AI Collaboration in Endovascular Neurointerventions: In-Vitro User Study of Copilot Assistance Modes for Robotic Navigation Across the Autonomy Spectrum](https://arxiv.org/abs/2611.03446v2)

- **arXiv**: `2611.03446v2`  |  **提交日期**: 2026-11-02
- **作者**: Nikola Fischer, Harry Robertshaw, S. M. Hadi Sadati, Xingyu Chen, Weiyuan Deng, Benjamin Jackson et al.

Mechanical thrombectomy (MT) is an effective treatment for acute ischemic stroke, yet access remains limited by the availability of neurointerventional expertise. Telerobotic and AI-assisted systems may help address this challenge, but it remains unclear how clinicians interact with different levels of autonomy and how autonomous navigation systems perform in realistic environments. This work introduces Copilot Assistance Modes (CAMs), a framework for clinician-AI collaboration in robotic endovascular navigation spanning the autonomy spectrum from manual operation to full autonomy. In the…

---

## 📅 2026-11-03

### [Pixel: A Co-Designed Full-Stack Robot System for Learning General-Purpose Mobile Manipulation](https://arxiv.org/abs/2611.03648v1)

- **arXiv**: `2611.03648v1`  |  **提交日期**: 2026-11-02
- **作者**: Tony Tao, Jason Jingzhou Liu, Ruslan Salakhutdinov, Deepak Pathak

General-purpose mobile manipulation requires a combination of capable robot hardware, scalable demonstration collection, expressive whole-body control, and effective policy learning. Yet these components are often developed independently, creating mismatches that limit the capabilities of the complete system. We present Pixel, a co-designed full-stack system for learning general-purpose mobile manipulation. Pixel combines a low-cost wheeled humanoid with human-aligned kinematics and compliant grippers, multiple teleoperation and robot-free human data-collection interfaces, a unified…

---

### [Clinician-AI Collaboration in Endovascular Neurointerventions: In-Vitro User Study of Copilot Assistance Modes for Robotic Navigation Across the Autonomy Spectrum](https://arxiv.org/abs/2611.03446v1)

- **arXiv**: `2611.03446v1`  |  **提交日期**: 2026-11-02
- **作者**: Nikola Fischer, Harry Robertshaw, S. M. Hadi Sadati, Xingyu Chen, Weiyuan Deng, Benjamin Jackson et al.

Mechanical thrombectomy (MT) is an effective treatment for acute ischemic stroke, yet access remains limited by the availability of neurointerventional expertise. Telerobotic and AI-assisted systems may help address this challenge, but it remains unclear how clinicians interact with different levels of autonomy and how autonomous navigation systems perform in realistic environments. This work introduces Copilot Assistance Modes (CAMs), a framework for clinician-AI collaboration in robotic endovascular navigation spanning the autonomy spectrum from manual operation to full autonomy. In the…

---

### [KlaskTron: An Open-Source Platform for Physical Adversarial Multi-Agent RL](https://arxiv.org/abs/2611.03138v1)

- **arXiv**: `2611.03138v1`  |  **提交日期**: 2026-11-02
- **作者**: Aswin Ramachandran, Jona Schulz, Maurus Derungs, Carlo Angelini, Tobias Meier, Raffaello D'Andrea

Progress in robot learning, particularly physical multi-agent reinforcement learning (MARL), is currently challenged by a limited availability of accessible, standardized benchmarks. While simulation-based MARL has produced remarkable emergent behaviors, from coordinated team play to complex tool use, translating these advances to physical systems remains difficult. A key barrier is infrastructural: physical platforms are often prohibitively expensive, require specialized facilities, or lack open mechanisms and designs for reproducibility. We introduce KlaskTron, an open-source, low-cost…

---

### [KlaskTron-IL: A Contact-Rich Adversarial Imitation Learning Benchmark with a Validated Sim-to-Real Bridge](https://arxiv.org/abs/2611.03091v1)

- **arXiv**: `2611.03091v1`  |  **提交日期**: 2026-11-02
- **作者**: Nicklas Sohm, Aswin Ramachandran, Raffaello D'Andrea

KlaskTron is an open-hardware physical platform for two-player adversarial reinforcement learning, with a learned actuator model that supports zero-shot sim-to-real transfer of trained policies. Building on this platform, we contribute KlaskTron-IL: a multi-tier imitation learning dataset (80k human demonstration timesteps collected directly on the physical robot, 320k symmetry-augmented timesteps, and synthetic expert trajectories up to 5M steps generated by the zero-shot-validated PPO policy), and diagnostic baselines that expose three characteristic failure modes of standard IL methods…

---

### [Training-Time Domain Transfer for Generator-Free Diagnostics on Novel Modalities in Computational Pathology](https://arxiv.org/abs/2611.02931v1)

- **arXiv**: `2611.02931v1`  |  **提交日期**: 2026-11-02
- **作者**: Julia A. Mielcarz, Andrea Camilloni, Nita Mulliqi, Jessica A. Frank, Anders Blilie, Emilius A. M. Janssen et al.

Novel imaging modalities promise improved diagnostics, but AI development is constrained by scarce training data. Inference-time domain transfer can address this by mapping novel modalities to established ones, enabling reuse of existing diagnostic models. However, this introduces hallucination risks, computational overhead, and regulatory complexity. Inspired by sim-to-real transfer, we propose training-time domain transfer, generating synthetic target-domain training data from archived routine samples to enable direct diagnosis on real inputs without inference-time generation. Using…

---

### [ReGATE: Recurrent Gated Visual Fusion for Reactive Humanoid-Object Interaction](https://arxiv.org/abs/2611.02871v1)

- **arXiv**: `2611.02871v1`  |  **提交日期**: 2026-11-02
- **作者**: Hao Zhu, Jorge Peña-Queralta

Humanoid loco-manipulation requires coordinating object acquisition, transport, and release from onboard sensing while responding to user commands and incomplete visual observations. We present ReGATE, a whole-body controller that combines egocentric depth, proprioception, and online locomotion and contact commands. Built on a teacher-student framework, ReGATE integrates interaction-state estimation through a recurrent adapter that predicts object geometry and physical contact without an external object-pose estimator. Head-wise and global gates regulate visual updates to a proprioceptive…

---

### [Energy-Based Policy Orchestration](https://arxiv.org/abs/2611.02546v1)

- **arXiv**: `2611.02546v1`  |  **提交日期**: 2026-11-02
- **作者**: Weirui Ye, Yen-Jen Wang, Elvis Hsieh, Zhiyang Dou, Shibo Zhao, Pieter Abbeel et al.

Hierarchical control scales robot behavior by separating task-level planning from low-level control. In dynamic, high-dimensional tasks, however, a fixed planner-to-policy interface can fail when contacts, balance, or disturbances evolve faster than high-level policy updates. Execution therefore requires choosing not only which low-level policy to run, but also which policy-specific goal should be given to it. We formulate this problem as policy orchestration: runtime selection of a policy-goal pair that is likely to remain feasible while tracking the planner target. We develop EPO, an…

---

### [Beyond Ensemble Disagreement: Predictive STL Monitoring of RL Locomotion under Distribution Shift](https://arxiv.org/abs/2611.02218v1)

- **arXiv**: `2611.02218v1`  |  **提交日期**: 2026-11-01
- **作者**: Qurban Ali, Badaruddin Chachar, Maqsood Ali, Sajjad Ali Rajper

RL locomotion policies trained under nominal simulation conditions may encounter distribution shifts that compromise safety. Predictive monitors could anticipate violations, but their world-model forecasts may become unreliable under shift, and ensemble disagreement is not calibrated. We evaluate predictive Signal Temporal Logic (STL) monitoring for frozen Ant-v5 and HalfCheetah-v5 policies using closed-loop world-model rollouts and a three-model ensemble. Across external-force, observation-noise, and mass shifts, predicted robustness ranks HalfCheetah's future STL violations strongly,…

---

### [GoalDex: Learning Image-Goal-Conditioned Policies for Dexterous In-Hand Manipulation](https://arxiv.org/abs/2611.02171v1)

- **arXiv**: `2611.02171v1`  |  **提交日期**: 2026-11-01
- **作者**: Arjun Bhardwaj, Mayank Mittal, Maximum Wilder-Smith, Vaishakh Patil, Marco Hutter

Dexterous in-hand manipulation is commonly formulated around explicit object pose estimation, yet reliable pose tracking is challenging under severe hand-object occlusions and often requires object-specific supervision. This dependence creates a bottleneck between perception and control that can limit robustness and scalability. We present an end-to-end visuomotor framework for dexterous in-hand reorientation that operates on RGB observations and proprioception without intermediate pose estimation. Our approach jointly learns visual representations and control policies through behavior…

---

### [Reinforcement Learning in High-Energy Physics: A Survey from Accelerator Control to Theory Exploration](https://arxiv.org/abs/2611.02049v1)

- **arXiv**: `2611.02049v1`  |  **提交日期**: 2026-11-01
- **作者**: Luca Anzalone

Reinforcement learning (RL) is a machine learning paradigm in which an agent learns a decision-making policy by interacting with an environment, guided by a scalar reward rather than explicit supervision. Supervised and unsupervised learning have become indispensable tools in high-energy physics (HEP), but they learn from fixed datasets, whereas many HEP tasks are closed-loop decisions: the data an algorithm observes depend on its choices, the feedback is sparse or delayed, and the objective is often measured on a real machine or in a stochastic simulation, not by a differentiable model. This…

---

## 📅 2026-11-02

### [REA: A Routed Embodied Agent Runtime for Asynchronous Brain-Cerebellum Control](https://arxiv.org/abs/2610.42053v1)

- **arXiv**: `2610.42053v1`  |  **提交日期**: 2026-10-30
- **作者**: Pengfei Zhou, Yixing Ma, Zhengfeiyang Zhang, Haoyuan Chen, Zhenglin Wan, Hexin Wang et al.

Foundation models are becoming remarkably reliable at high-level reasoning, yet they remain too slow and costly to serve as fine-grained controllers. Conversely, fast policies like VLAs and whole-body controllers offer more efficient reflexes, but struggle to generalize. While pairing a deliberative brain (foundation models) with a reactive cerebellum (fast policies) seems natural for embodied systems, two obstacles remain: methods are built and scored on incompatible stacks, and their asynchronous coordination is difficult. For example, an agent that calls the VLA in the agentic loop can…

---

### [Online Learning of Heterogeneous Locomotion Dynamics under Reinforcement Learning Policies for Precise Loco-Manipulation](https://arxiv.org/abs/2610.41892v1)

- **arXiv**: `2610.41892v1`  |  **提交日期**: 2026-10-30
- **作者**: Tianlin Zhang, Weipeng Xia, Lingwei Zhang, Yiyang Shao, Zhongyu Li, Yun-Hui Liu

How to reuse a pretrained locomotion policy for precise loco-manipulation is still an open problem. We propose an online method to learn the closed-loop dynamics under a frozen locomotion policy. The learned model predicts floating-base motion and improves loco-manipulation accuracy. However, unobserved latent conditions of the policy introduce heterogeneous responses, meaning that the same observed state will lead to different motions. Direct learning without accounting for this heterogeneity introduces bias and fluctuations into dynamics estimates, degrading floating-base prediction and…

---

### [$\nabla$Mimic: Ultra-Efficient Humanoid Control with Differentiable Simulation](https://arxiv.org/abs/2610.41654v1)

- **arXiv**: `2610.41654v1`  |  **提交日期**: 2026-10-30
- **作者**: Weyl Lu, Yubei Chen

Robot policy learning is dominated by zeroth-order methods such as PPO, which treat the simulator as a black box and pay for it with enormous sample counts. First-order policy learning differentiates through the dynamics, but on contact-rich whole-body control it has rarely worked: its gradients explode. A recent world-model method showed that derivative information can make humanoid motion tracking far more efficient, using surrogate gradients of a learned model. We show that exact gradients of the simulator itself do better, once two obstacles are removed. Exact gradients contain rare…

---

### [DiffWBC: Unlocking Steerable General Humanoid Motion Tracking via One-Step Diffusion Whole-Body Control](https://arxiv.org/abs/2610.41354v1)

- **arXiv**: `2610.41354v1`  |  **提交日期**: 2026-10-30
- **作者**: Yifei Huang, Yazhao Yang, Weijia Li, Zhiheng Ma, Dian Shen

General humanoid motion trackers typically rely on deterministic policies that cannot adapt online without brittle reference editing or costly retraining. We present DiffWBC, shifting whole-body control to a generative paradigm via a one-step diffusion model. By modeling distributions over future trajectories, DiffWBC unifies general tracking, test-time steering, and simulation-free failure discovery within a single controller: (1) Generative general tracking: DiffWBC requires a single forward pass per 50 Hz control step and can be distilled from an RL teacher or trained from scratch via…

---

### [FlowMoDE: Coarse-to-fine Flow Matching for Detail-aware Sim-to-Real Monocular Depth Estimation](https://arxiv.org/abs/2610.41190v1)

- **arXiv**: `2610.41190v1`  |  **提交日期**: 2026-10-30
- **作者**: Liangjing Shao, Wanhao Liu, Jinsong Lin, Zhiwei Fang, Hongliang Ren

Monocular depth estimation is a fundamental capability for 3D spatial perception in robotic and intelligent systems. While data-driven discriminative methods have achieved compelling performance for monocular depth estimation, generative approaches can reconstruct fine structural details with stronger generalization. However, most existing generative diffusion models suffer from low inference efficiency caused by multi-step sampling, whereas single-step diffusion models struggle to recover high-fidelity depth maps. To mitigate these drawbacks, this paper presents FlowMoDE, a coarse-to-fine…

---

## 📅 2026-10-30

### [Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation](https://arxiv.org/abs/2610.38657v1)

- **arXiv**: `2610.38657v1`  |  **提交日期**: 2026-10-28
- **作者**: Jacob Levy, Arthur Bouton, Tristan D. Hassler, Hari Nayar, David Fridovich-Keil

Future planetary rovers will traverse steep, deformable terrain where slip, sinkage, and terrain deformation can threaten mobility. Although simulation can capture some wheel-soil effects, unmodeled deformable-terrain phenomena create sim-to-real gaps requiring deployment-time adaptation. Yet, rover operations leave little room for extensive trial-and-error. We introduce TERRA (Targeted Exploration for Reward-Relevant Adaptation), an online adaptation framework that efficiently seeks deployment data exposing task-relevant model errors and corrects them. TERRA adapts a simulation-trained world…

---

### [SimRetract: Zero-Shot Sim-to-Real Robotic Assistance for Retractor Take-Over in Open Surgery](https://arxiv.org/abs/2610.38234v1)

- **arXiv**: `2610.38234v1`  |  **提交日期**: 2026-10-28
- **作者**: Xucheng Wang, Zhizhou Yang, Sung Eun Kim, Romain Hardy, Michael P. Sampson, Aakash Reddy et al.

We demonstrate the first zero-shot sim-to-real transfer for a surgeon-robot collaboration task in open surgery: retractor take-over. A robot arm takes a retractor from the surgeon's hand and preserves retraction at handoff, using a policy trained only on simulated demonstrations, without human demonstrations or real-world fine-tuning. Imitation learning from real demonstrations is limited by collection and labeling costs, and by performance degradation when the environment changes. Our framework, SimRetract, generates simulated demonstrations designed for transfer: the policy observes masked…

---

### [From Biological Curves to Soft Modular Robots: Learning-Based Inverse Design with Uncertainty-Guided Refinement](https://arxiv.org/abs/2610.36681v2)

- **arXiv**: `2610.36681v2`  |  **提交日期**: 2026-10-27
- **作者**: Dixiang Wang, Minghao Zha, Arifur Rahman, Yinhong Qin, Yitao Jiang, Shiyang Lu et al.

Animals exhibit diverse shape-changing behaviors, from the undulatory swimming of eels to the arching movements of inchworms. Reproducing these biological shapes with modular soft robots offers a promising approach to developing versatile bioinspired robotic systems. However, translating a desired shape into a feasible robotic configuration remains challenging. Existing cable-driven modular soft robots rely on computationally expensive physics-based modeling and combinatorial search for inverse design, making it difficult to efficiently reproduce diverse target shapes. To address this…

---

## 📅 2026-10-28

### [Omni-IGN: Onboard Image-Goal Navigation for Drones with Omnidirectional Vision](https://arxiv.org/abs/2610.36968v1)

- **arXiv**: `2610.36968v1`  |  **提交日期**: 2026-10-27
- **作者**: Zichen Yan, Rui Huang, Shenao Wang, Yucong Wang, Nuthasith Gerdpratoom, Lin Zhao

Image-goal navigation (ImageNav) requires an agent to reach a location specified by a goal image in an unknown environment. For drones, this task demands exploration, goal- directed navigation, and collision avoidance under limited onboard computing resources. Existing aerial ImageNav methods are built on single-view observations, requiring additional rotation and exploration to search for goal-relevant cues outside the field of view. In this paper, we present Omni-IGN, a fully onboard ImageNav system that integrates quad-fisheye perception, an attention-based reinforcement learning (RL)…

---

### [ActiveAlign: Aligning Egocentric Manipulation via Active Perception](https://arxiv.org/abs/2610.36859v1)

- **arXiv**: `2610.36859v1`  |  **提交日期**: 2026-10-27
- **作者**: Ri-Zhao Qiu, Bowen Wen, Yifeng Jiang, Chen Tessler, Eric Heiden, Xue Bin Peng et al.

Real-to-Sim-to-Real (Real2Sim2Real) enables structured world representations for planning, interpretability, and safe execution. Most existing approaches rely on passive perception, which creates real2sim gaps due to imperfect observation. Inspired by how humans perceive actively through actions, we propose ActiveAlign, a framework that leverages active perception to align the Real2Sim2Real gap from interactions. ActiveAlign introduces two complementary modules: (i) ActiveAlign-Waving, which performs hand-eye calibration by exploiting active hand motions and differentiable rendering, and (ii)…

---

### [When Black-Box Robot Policies Fail: Online Sensor Diagnosis and Repair with a Transparent Surrogate](https://arxiv.org/abs/2610.36852v1)

- **arXiv**: `2610.36852v1`  |  **提交日期**: 2026-10-27
- **作者**: Marc Ziegler, Batu Özen, Sami Mentes, Thomas Waschulzik, Alois Knoll

Robot foundation models may generalize across tasks and embodiments, but their actions still depend on sensors that can fail. When the policy is frozen or inaccessible, can an external monitor diagnose and repair corrupted inputs without access to its internals? We test a structured surrogate that separates periodic gait from sensor-dependent corrections to guide input repair around a frozen locomotion policy. On simulated Go2, offline diagnosis raises walking success from 259/640 to 429/640 episodes; online repair reaches 382/640, with no triggers in 64 held-out fault-free episodes. A…

---

### [From Biological Curves to Soft Modular Robots: Learning-Based Inverse Design with Uncertainty-Guided Refinement](https://arxiv.org/abs/2610.36681v1)

- **arXiv**: `2610.36681v1`  |  **提交日期**: 2026-10-27
- **作者**: Dixiang Wang, Minghao Zha, Arifur Rahman, Yinhong Qin, Yitao Jiang, Shiyang Lu et al.

Animals exhibit diverse shape-changing behaviors, from the undulatory swimming of eels to the arching movements of inchworms. Reproducing these biological shapes with modular soft robots offers a promising approach to developing versatile bioinspired robotic systems. However, translating a desired shape into a feasible robotic configuration remains challenging. Existing cable-driven modular soft robots rely on computationally expensive physics-based modeling and combinatorial search for inverse design, making it difficult to efficiently reproduce diverse target shapes. To address this…

---

## 📅 2026-10-27

### [Learning Force-Reactive Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.35862v1)

- **arXiv**: `2610.35862v1`  |  **提交日期**: 2026-10-26
- **作者**: Sihang Li, Xiaofeng Guo, Jinkun Cao, Charlie Cheng, Ruihan Yang, Chen Feng et al.

Many everyday tasks require controlling contact force as well as motion. On a humanoid, this force must often be coordinated across both hands and the whole body, and cannot be specified by kinematic trajectories alone. Therefore, we present FLORE, a framework for learning force-reactive humanoid loco-manipulation. We collect robot-free demonstrations using two force-sensing UMI-style handheld grippers for hand motion and contact wrenches, and wearable trackers for body motion. A force-reactive diffusion policy takes vision, proprioception, and measured wrenches as input, then predicts…

---

### [Provably Efficient Q-learning for Robust Reinforcement Learning](https://arxiv.org/abs/2610.35656v1)

- **arXiv**: `2610.35656v1`  |  **提交日期**: 2026-10-26
- **作者**: Yuchen Jiao, Gen Li

Standard reinforcement learning (RL) algorithms based on Markov Decision Processes (MDPs) are vulnerable to sim-to-real gaps. To address this issue, distributionally robust RL algorithms based on robust MDPs (RMDPs) have been proposed, for ensuring that agents can perform reliably to unpredictable conditions in real-world environments. Despite of the rich literature, \revision{an efficient model-free method is still lacking} for robust RL, particularly for Markovian data, which is more relevant in practical applications. In this work, we take a step towards settling this problem by proposing…

---

### [Zero-HLM: Generalizable Humanoid Loco-Manipulation without Real Robot Data](https://arxiv.org/abs/2610.35075v1)

- **arXiv**: `2610.35075v1`  |  **提交日期**: 2026-10-26
- **作者**: Dianyi Yang, Mengya Liu, Zhumei Wang, Yu Liu, Xiaochen Zhang, Yixuan Li et al.

Learning generalizable humanoid loco-manipulation remains bottlenecked by costly real-world demonstrations. Simulation provides a scalable alternative, but requires visually faithful, physics-ready scenes and executable whole-body motions. We present Zero-HLM, a real-to-sim-to-real framework that transforms smartphone captures and simulated source demonstrations into scalable training data for humanoid loco-manipulation. Gaussian-guided agentic real-to-sim reconstruction aligns visual and physical scenes; motion-environment co-adaptation uses rollout feedback to correct whole-body references…

---

### [Dream to Assist: Intent-Conditioned World Models for Shared Vehicle Control](https://arxiv.org/abs/2610.34650v1)

- **arXiv**: `2610.34650v1`  |  **提交日期**: 2026-10-26
- **作者**: Jonathan DeCastro, Thomas Balch, Emily Sumner, Deepak Gopinath, Laporsha Dees, Patricio Reyes Gomez et al.

Assistive agents in shared-control settings face a dual challenge: acting proactively to align with the human's intentions while remaining legible enough for the human to comprehend and fluently respond in real time. We present Dream2Assist, a model-based reinforcement learning framework for tightly-coupled shared decision making that addresses both sides of this challenge. Our approach extends a recurrent state-space world model with intent inference, enabling an assistive policy trained via fictitious co-play to anticipate and support discrete human objectives without overriding human…

---

### [ThinkLocoManip: A Whole-Body Control Agentic Harness for Legged Loco-Manipulation](https://arxiv.org/abs/2610.34370v1)

- **arXiv**: `2610.34370v1`  |  **提交日期**: 2026-10-25
- **作者**: Nuo Chen, Shizeng Zhang, Yujie Yang, Jinghong Wang, Zhenyang Qu, Xiao-Ming Wu et al.

In this paper, we propose ThinkLocoManip, an agentic harness for legged loco-manipulation designed to tackle complex, long-horizon tasks in large-scale environments. Existing approaches typically follow either direct action generation or a plan-then-act paradigm, both of which can struggle with the generalization and error-recovery capabilities required for extended task execution. In contrast, ThinkLocoManip adopts an interleaved reasoning-and-acting paradigm, allowing the agent to continuously reason about its current state, execute actions, observe their outcomes, and adapt its strategy…

---

### [Learning Interaction-Aware Path Corrections from Unlabeled Trajectories: A LiDAR-Based Sim-to-Real GNN Framework for Construction Robots](https://arxiv.org/abs/2610.34060v1)

- **arXiv**: `2610.34060v1`  |  **提交日期**: 2026-10-25
- **作者**: Yilong Chen, Yong K. Cho

Construction robots operating near workers require navigation that can anticipate human motion while remaining robust to dynamic and unstructured site conditions. However, existing social navigation methods depend on hand-crafted interaction rules, labeled demonstrations, or robot-specific control policies, limiting their scalability and transferability in construction environments. We propose a real-time, LiDAR-only framework that learns interaction-aware path corrections from unlabeled demonstrations. Constant-velocity extrapolation generates residual learning targets, while a GNN models…

---

### [AdaDexTrack: Dynamic Modulation for Adaptive and Generalizable Dexterous Manipulation Tracking](https://arxiv.org/abs/2610.33852v1)

- **arXiv**: `2610.33852v1`  |  **提交日期**: 2026-10-24
- **作者**: Jianibieke Adalibieke, Qianwei Han, Xueyi Liu, Yuzhe Qin, Li Yi

Language is a natural way to command robots, but converting a single instruction into a long-horizon, contact-rich hand-object interaction remains challenging: synthesized references are noisy, human-to-robot retargeting introduces embodiment bias, and fixed-reference tracking lets small errors snowball. We address this with AdaDexTrack, a modulator-in-the-loop framework for language-conditioned manipulation tracking. A distilled generalist tracker serves as the skill carrier, while a tightly aligned modulator performs three feedback corrections: reference modulation (continual adjustment of…

---

## 📅 2026-10-26

### [HoloBoxing: A Simple Recipe for Humanoid Boxing with 7 Minutes of Single-GPU Training](https://arxiv.org/abs/2610.32909v1)

- **arXiv**: `2610.32909v1`  |  **提交日期**: 2026-10-23
- **作者**: Xihan Ma, Bo Zhang, Boxiong Li, Yuhan Bao, Ziyue Liu, Yucheng Wang

HoloBoxing presents a simple recipe for learning humanoid boxing by building on a pretrained whole-body controller. The recipe separates reusable motor skills from task decisions: a compact planner requests future body-point targets, while the frozen controller handles joint-level execution. A learned decoder maps 32-dimensional actions to structured target windows, and measured-state imitation initializes the planner before reinforcement learning. Task learning then refines interaction behavior while reusing the decoder and controller, avoiding the need to relearn whole-body control. This…

---

### [Regularised RL improves sim-to-real transfer](https://arxiv.org/abs/2610.32855v1)

- **arXiv**: `2610.32855v1`  |  **提交日期**: 2026-10-23
- **作者**: Danilo Vucetic, Mohamad H. Danesh, Florence Clerc, Hsiu-Chin Lin, Jonathan Tremblay

Regularised reinforcement learning (RL) has provable robustness guarantees that should ease the transfer of policies from simulation to robots, known as sim-to-real. Yet, weakly regularised algorithms like Proximal Policy Optimisation (PPO) remain the de facto choice in sim-to-real pipelines, while the practical benefits of regularisation for transfer remain poorly characterised. In this work, we study the sim-to-real performance of commonly used RL algorithms, with the aim of characterising the effects of regularisation on robotic performance. To that end, we derive Soft MellowMax…

---

### [CoCarry: Contact-Support-Structured Retargeting for Dual-Humanoid Cooperative Carrying](https://arxiv.org/abs/2610.32460v1)

- **arXiv**: `2610.32460v1`  |  **提交日期**: 2026-10-23
- **作者**: Ziyu Lin, Shihang Du, Tianhang Wang, Xiaodong Liu, Runze Zhang, Zongyou Yu et al.

Recent advances in large-scale human motion data, motion retargeting, and motion imitation have enabled increasingly capable whole-body control for individual humanoids. Cooperative carrying is more challenging because successful coordination requires not only plausible individual motions, but also consistent cross-agent and agent-object relations, including shared grasp, relative configuration, and whole-body support. We introduce CoCarry, a cooperative-carrying dataset containing 220 synchronized two-person sequences across 21 task schemes, five shared-object geometries, four terrain types,…

---

### [SKG in Practice: OOD Generalization Cases Across FourDomains](https://arxiv.org/abs/2610.32314v1)

- **arXiv**: `2610.32314v1`  |  **提交日期**: 2026-10-23
- **作者**: Jian An, Chaoshi Wu, Xinpan Luo

This paper presents the engineering implementation methods of the SKG inference framework and provides complete case studies across four domains. Case 1, 2D Dissipative Mechanical System: OOD MSE is 1.69 to 4.12 times lower than the best neural baseline; the state-dependent metric yields a 10^8-order improvement under controlled conditions. Case 2, Target Detection Sim-to-Real: Real-machine mAP increases from 0.2564 to 0.4964 (+24.00 points, single-run experiment, 32 images, point estimate), and AP75 increases from 0.1736 to 0.5765 (+40.29 points), with no real-machine retraining required.…

---

## 📅 2026-10-23

### [In-Context Learning World Models for Robot Dual-Arm Manipulation of Soft Garment with Partial Observations](https://arxiv.org/abs/2610.30988v1)

- **arXiv**: `2610.30988v1`  |  **提交日期**: 2026-10-22
- **作者**: Hengyi Sim, Quentin Rouxel, Dennis Hong, Darwin Caldwell, Fei Chen

Robust manipulation of soft objects, such as garments, is a critical skill for service and household robots to adopt, but remains challenging due to its high-dimensional state space, and material-dependent deformations. Humans address this challenge by using mental world models that "imagine" the shape and material properties from partial observations, which enables them to predict how actions affect future states. As such, embedding such world models in robots allows for better generalization in manipulating a wide variety of garments in the real world. However, learned world models…

---

## 📅 2026-10-22

### [Distance Field Driven Reinforcement Learning for Reactive and Robust Collision Avoidance](https://arxiv.org/abs/2610.29452v1)

- **arXiv**: `2610.29452v1`  |  **提交日期**: 2026-10-21
- **作者**: Taiga Ikeshima, Sheila Sutjipto, Lan Wu, Francisco J. Naranjo-Campos, Taiki Ishigaki, Taisuke Kobayashi et al.

Robust and reactive collision avoidance remains a central challenge for deploying Reinforcement Learning (RL) policies on real robotic manipulators, particularly when transferring behaviours learned in simulation to the physical world. This paper presents an RL framework that integrates the Euclidean Distance Field (EDF) directly into the observation space, providing the agent with continuous geometric cues that support stable and responsive avoidance behaviours. By leveraging the rich spatial information encoded in the EDF, the method enables a streamlined reward formulation that achieves…

---

### [PRISM: Learning Realistic Depth via Physics-Grounded Noise Disentanglement with Semantic-Geometric Collaboration](https://arxiv.org/abs/2610.29432v1)

- **arXiv**: `2610.29432v1`  |  **提交日期**: 2026-10-21
- **作者**: Xiujian Liang, Jiacheng Liu, Mingyang Sun, Qichen He, Anda Cheng, Cewu Lu et al.

Real-world physical sensing exhibits complex, heterogeneous noise patterns that deviate significantly from idealized simulation, posing a fundamental bottleneck for sim-to-real transfer. Existing sensor modelings typically treat depth noise as a monolithic black-box process, overlooking the distinct physical mechanisms that govern different error modalities. In this work, we introduce a physics-grounded paradigm that disentangles monolithic noise into two complementary modalities: \textbf{sensing invalidation} and \textbf{measurement inaccuracy}, enabling a tailored treatment of noise sources…

---

### [NeuralSRender: G-Buffer Guided Video Diffusion for Sim-to-Real Rendering](https://arxiv.org/abs/2610.29200v1)

- **arXiv**: `2610.29200v1`  |  **提交日期**: 2026-10-21
- **作者**: Yipeng Lu, Youqi Liao, Zhenyu Wang, Yuning Peng, Zhen Dong

The scarcity of high-quality annotated visual data remains a critical bottleneck for autonomous-driving perception. Simulators provide training data at scale, but the limited realism of synthetic videos compromises perception performance in real-world applications. To address this limitation, we propose NeuralSRender, a sim-to-real video translation framework that enhances the photorealism of synthetic videos while maintaining geometric consistency with the source scenes. Built on a pretrained video diffusion transformer (DiT), NeuralSRender uses a lightweight projector to inject geometric…

---

### [SMR: Learning streaming motion retargeting for humanoids from human semantic](https://arxiv.org/abs/2610.29169v1)

- **arXiv**: `2610.29169v1`  |  **提交日期**: 2026-10-21
- **作者**: Chun Gu, Juntong Zhang, Jingyu Li, Li Zhang

Retargeting human motion to humanoids requires preserving motion semantics while accounting for the robot's physical constraints. Kinematic pipelines prescribe a robot trajectory through geometric matching, without establishing whether it can be executed under the robot's dynamics. Prior physics-supervised neural methods train bidirectional full-sequence models on physics-refined kinematic trajectories, remaining tied to prescribed kinematic solutions and requiring noncausal context. We propose SMR, a streaming neural motion retargeter learned from semantic-conditioned physics experts. We…

---

### [COWBOY: A Scalable Sim-to-Real Framework for Learning Contextual Whole-Body Manipulation](https://arxiv.org/abs/2610.28948v1)

- **arXiv**: `2610.28948v1`  |  **提交日期**: 2026-10-20
- **作者**: Jiahui Yang, Jason Jingzhou Liu, Ray Muxin Liu, Andrew E. Wang, Kenneth Shaw, Deepak Pathak et al.

Mobile manipulators must adapt not only to objects, but also to the spatial context in which they appear: where to position the base, how to manipulate, and where to look while navigating surrounding scene geometry. To address this, we present COWBOY, a scalable sim-to-real framework for learning such contextual whole-body manipulation. On whole-body dexterous grasping, COWBOY transfers zero-shot to hundreds of objects and diverse in-the-wild scenes, spanning cluttered tabletops, shelves, drawers, and other unstructured settings. Rather than learning scene adaptation directly with RL in…

---

### [Physical AI for Intralogistics: Benchmarking the NVIDIA Sim-to-Real Ecosystem for Cosmos-Enhanced COMPASS Navigation on Industrial Mobile Robots](https://arxiv.org/abs/2610.28432v2)

- **arXiv**: `2610.28432v2`  |  **提交日期**: 2026-10-20
- **作者**: Charbel Abi Hana, Rayan Zaitouni, Kameel Amareen, Mohamad Mostafa, Hasan Sayour, Wei Liu et al.

Classical robot navigation stacks are reliable but often require re-engineering for each new robot type and site. Learning-based navigation shifts this effort from hand-tuned parameters to data generation and training, where a policy adapts to each new embodiment or facility by fine-tuning in simulation. Whether policies adapted this way stay reliable on real industrial robots has seen little systematic testing. We study this for NVIDIA's X-Mobility and COMPASS workflow for training learned navigation policies on Idealworks robots. In simulation, we extend the COMPASS benchmark with two…

---

### [PCLA-Bridge: A Framework for Cross-Domain Deployment of CARLA Agents](https://arxiv.org/abs/2610.28696v1)

- **arXiv**: `2610.28696v1`  |  **提交日期**: 2026-10-20
- **作者**: Masoud Jamshidiyan Tehrani, Jinhan Kim, Paolo Tonella

Most high-performing end-to-end autonomous driving agents (ADAs) are developed for the CARLA Leaderboard, tightly coupling them to CARLA's APIs, sensor layouts, coordinate systems, and internal clock. Reusing these models on real datasets, alternative simulators, or physical platforms necessitates substantial manual re-engineering. We present PCLA-Bridge, a deployable tool that runs unmodified CARLA Leaderboard agents from any sensor source to any control destination without an active CARLA server. With PCLA-Bridge handling dependency isolation, tensor marshalling, routing, and synthetic…

---

## 📅 2026-10-21

### [SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model](https://arxiv.org/abs/2610.28480v1)

- **arXiv**: `2610.28480v1`  |  **提交日期**: 2026-10-20
- **作者**: Qiayuan Liao, Yiyang Shao, Junfeng Long, Kevin Zakka, Roberto Horowitz, Pieter Abbeel et al.

Tracking large human-motion datasets has become the dominant route to general, expressive humanoid whole-body control, but scaling across many motions is expensive. Current pipelines use model-free reinforcement learning, either merging per-motion specialists through lossy distillation, or brute-forcing a single policy with cluster-scale compute. SuperMimic amortizes learning across all motions with one differentiable world model of their shared dynamics, fit from logged transitions of a standard rigid-body simulator. The world model and the tracking policy train together in one loop, and…

---

### [Physical AI for Intralogistics: Benchmarking the NVIDIA Sim-to-Real Ecosystem for Cosmos-Enhanced COMPASS Navigation on Industrial Mobile Robots](https://arxiv.org/abs/2610.28432v1)

- **arXiv**: `2610.28432v1`  |  **提交日期**: 2026-10-20
- **作者**: Charbel Abi Hana, Rayan Zaitouni, Kameel Amareen, Mohamad Mostafa, Hasan Sayour, Wei Liu et al.

Classical robot navigation stacks are reliable but often require re-engineering for each new robot type and site. Learning-based navigation shifts this effort from hand-tuned parameters to data generation and training, where a policy adapts to each new embodiment or facility by fine-tuning in simulation. Whether policies adapted this way stay reliable on real industrial robots has seen little systematic testing. We study this for NVIDIA's X-Mobility and COMPASS workflow for training learned navigation policies on Idealworks robots. In simulation, we extend the COMPASS benchmark with two…

---

### [Physical AI: Concepts, Techniques, and Challenges](https://arxiv.org/abs/2610.27045v1)

- **arXiv**: `2610.27045v1`  |  **提交日期**: 2026-10-19
- **作者**: Weinan Zhang, Chunhua Shen, Tianfan Xue, Bin Zhao, Bingqi Jiang, Zihan Guo et al.

In recent years, physical artificial intelligence (physical AI) has experienced rapid development, capturing significant attention in academia and industry. However, the field has yet to reach consensus on its definition, technical landscape, and core challenges. To address this gap, this monograph seeks to define physical AI, present its technical landscape, and examine each key technical subfield in depth. In doing so, it establishes a unified framework for Physical AI: artificial systems that perceive, model, and act upon the physical world through continuous feedback under real-world…

---

## 📅 2026-10-20

### [HandsOn: A Large-Scale Simulation Benchmark for Generalizable Dexterous Manipulation](https://arxiv.org/abs/2610.26765v1)

- **arXiv**: `2610.26765v1`  |  **提交日期**: 2026-10-19
- **作者**: Tianwei Luo, Yiming He, Hongjin Wu, Ting Pan, Debin Ren, Haorui Guo et al.

General-purpose manipulation requires reliable behavior across embodiments, objects, and task demands. We introduce HandsOn, a composable simulation platform and benchmark for cross-embodiment dexterous manipulation. It supports five robotic arms, six dexterous hands, and approximately 200 rigid, articulated, and deformable assets in randomized scenes. The benchmark pairs 18,000 curated human demonstrations with 66 human-verified tasks: Core-50 supports demonstration-based learning and execution tests, while Transfer-16 evaluates asset and relation transfer, skill composition, and deformable…

---

### [RoboValue: A Fine-Grained Sim-and-Real Benchmark for Unified Evaluation of Robotic Value Models](https://arxiv.org/abs/2610.26663v1)

- **arXiv**: `2610.26663v1`  |  **提交日期**: 2026-10-19
- **作者**: Shengbang Liu, Zhengye Du, Zhilong Wan, Honghao Su, Chenxiang Xia, Chang Ge et al.

Robotic value models assess task execution from visual observations and instructions, providing feedback for policy learning and execution monitoring. However, existing evaluations cover only selected aspects of execution understanding, leaving the reliability of value feedback insufficiently tested. We introduce RoboValue, a fine-grained sim-and-real benchmark for unified evaluation of robotic value models. Its framework evaluates four complementary capability dimensions through shared interfaces: task-state understanding, temporal progress monitoring, failure and recovery reasoning, and…

---

### [ReDOA: Real-World Distillation via Observation Alignment for Image-Based Manipulation Policy Learning](https://arxiv.org/abs/2610.25691v1)

- **arXiv**: `2610.25691v1`  |  **提交日期**: 2026-10-19
- **作者**: Kotaro Kajitsuka, Masaki Murooka, Fumio Kanehiro

Data-driven learning for general-purpose robotic manipulation presents a fundamental trade-off between data-collection cost and adaptability to real-world environments. Imitation learning (IL) requires costly human demonstrations, whereas simulation-based learning is vulnerable to sim-to-real gaps in dynamics and sensor observations. We propose ReDOA (Real-World Distillation via Observation Alignment), a framework that decouples control learning from perception learning to learn image-based policies in the real world. A state-based teacher policy trained in simulation is executed on a real…

---

### [Action-Aligned Latent Planning for Versatile Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.24675v1)

- **arXiv**: `2610.24675v1`  |  **提交日期**: 2026-10-17
- **作者**: Yutang Lin, Guanya Shi, C. Karen Liu

Learning a single perceptive policy for diverse humanoid loco-manipulation requires unifying high-level task decisions without losing the state-dependent physical responses that make each interaction succeed. This makes the representation between high-level planning and whole-body control critical: kinematic or contact targets provide compact abstractions but do not directly encode interaction-specific control responses, while directly predicting low-level actions requires the planner to model high-frequency closed-loop feedback. We propose FIBER, a framework that uses the executable latent…

---

### [BodyBridge: Grounded Body Layers for Sim-to-Real Translation of Vulnerable Road Users](https://arxiv.org/abs/2610.24436v1)

- **arXiv**: `2610.24436v1`  |  **提交日期**: 2026-10-17
- **作者**: Mark Azer, Fabian B. Flohr

Simulation-to-real driving video diffusion models can translate photorealistic scenes, but they typically represent pedestrians and cyclists, vulnerable road users (VRUs), as generic object classes. This is insufficient for vulnerable road users whose safety-relevant appearance depends on articulated pose and identity. We present BodyBridge and Grounded Body Layers (GBL), a simulator-derived, pixel-aligned representation that combines scene geometry, canonical per-pixel body correspondence, and exact VRU masks. GBL provides explicit articulation to the video diffusion model, emphasizes VRU…

---

## 📅 2026-10-19

### [Quality-of-Transmission Estimation in Quantum Networks: Compute, Simulate, or Learn?](https://arxiv.org/abs/2610.23827v1)

- **arXiv**: `2610.23827v1`  |  **提交日期**: 2026-10-16
- **作者**: Anis Bekri, Amar Abane, Van Sy Mai, Abdella Battou, Saddek Bensalem

Future quantum networks will rely on control-plane decisions such as routing, scheduling, entanglement provisioning, purification, and memory allocation. Each decision depends on a timely and reliable estimate of the quality of the entanglement that a candidate path can deliver, with end-to-end fidelity as a central metric. Inspired by the optical-networking experience with quality-of-transmission (QoT) estimation, this article asks when a quantum controller should compute fidelity analytically, simulate it, or learn a surrogate model. The optical analogy is useful but incomplete: optical QoT…

---

### [No Eyes, No Problem: What Does Touch Contribute to Blind Baoding Ball Manipulation?](https://arxiv.org/abs/2610.23438v1)

- **arXiv**: `2610.23438v1`  |  **提交日期**: 2026-10-16
- **作者**: Ayush Deshmukh, Nalin Agarwal, Elle Miller, Sethu Vijayakumar

Humans manipulate objects within their hands through touch alone with remarkable ease, but for robots, achieving sustained real-world manipulation without vision remains an open challenge. Although reinforcement learning (RL) can generate sophisticated blind manipulation policies in simulation, transferring them to a real dexterous hand remains hindered by continuously changing contacts, motion-induced tactile information drift, and the gap between simulated and physical dynamics. We study this problem through Baoding ball rotation on the Shadow Dexterous Hand Lite, using only proprioception…

---

### [PASS: A Trustworthy Precision Approach Simulation System for CAT III Integrity Algorithm Development](https://arxiv.org/abs/2610.23019v1)

- **arXiv**: `2610.23019v1`  |  **提交日期**: 2026-10-16
- **作者**: Lang Zhu, Xin Zhang, Yulong Sun, Nan Liu, Jiahe Shen, Xiaodong Zhang et al.

For fixed-wing aircraft, reliable localization during approach and landing is critical to flight safety. Visual--inertial navigation is promising, but aircraft navigation also requires integrity: trustworthy outputs and timely warnings when they should not be used. Real approach data are costly to collect, while many visual errors and failures required for integrity algorithm development are difficult to reproduce safely. We present PASS, a trustworthy Precision Approach Simulation System for CAT III integrity algorithm development. In a unified temporal and geometric framework, PASS…

---

## 📅 2026-10-16

### [Dexterity from Supervised Play](https://arxiv.org/abs/2610.22340v1)

- **arXiv**: `2610.22340v1`  |  **提交日期**: 2026-10-15
- **作者**: Botao He, Yiming Dou, Yiannis Aloimonos, Jitendra Malik, Akash Sharma, Ruoshi Liu

How can robots autonomously collect the contact-rich experience needed to learn dexterous manipulation? We present DSP: Dexterity from supervised play, a framework in which a robot learns a play policy from minutes of human play through behavior cloning, then deploys it autonomously to collect hours of interaction data to train a world model. During inference, the same play policy then guides model-predictive control (MPC) by proposing candidate action sequences for evaluation under the learned world model. To accelerate inference, we also introduce a method for distilling a closed-loop,…

---

### [Sim-to-Real Reinforcement Learning for Path-Safe Target Reaching in Robotic Harvesting of Hydroponic Lettuce](https://arxiv.org/abs/2610.22337v1)

- **arXiv**: `2610.22337v1`  |  **提交日期**: 2026-10-15
- **作者**: Al Bashir, Partho Ghose, Yibin Wang, Robert G. Hardin, Joshua Peeples, Genhua Niu et al.

Robotic harvesting requires precise manipulation to ensure accurate positioning of the end-effector, especially in a constraint workspace. This study introduces the Path-Safe Approach Proximal Policy Optimization (PSA-PPO), a target-conditioned local reaching framework designed for robotic harvesting of nutrient film technique (NFT)-hydroponic lettuce in greenhouses. The proposed PSA-PPO preserves the standard clipped PPO objective while introducing a harvesting-oriented policy formulation that integrates target-conditioned observations, corridor-aware spatial constraints,…

---

### [Whole-Body Dexterity](https://arxiv.org/abs/2610.22184v1)

- **arXiv**: `2610.22184v1`  |  **提交日期**: 2026-10-15
- **作者**: Conor Mc Gartoll, An Dang, Pranay Thangeda, Arjun Gupta, Carolina Higuera, Nima Fazeli et al.

Current humanoid dexterous manipulation remains largely confined to end-effectors and simple grasps, falling short of humans' ability to engage the entire body by bracing and sliding bulky objects against the arms and torso. We introduce Whole-Body Dexterity (WBD), a general framework that uses the robot's body and appendages as contact surfaces to grasp and manipulate objects. Our sim-to-real pipeline first generates a dataset of feasible whole-body grasps, then trains reinforcement-learning experts on a general any-to-any repositioning objective by sampling initial and goal grasps from the…

---

### [CQDC-Warp: GPU-Accelerated Differentiable Quasi-Dynamic Simulation for Contact-Rich Manipulation](https://arxiv.org/abs/2610.21349v1)

- **arXiv**: `2610.21349v1`  |  **提交日期**: 2026-10-15
- **作者**: Yanchen Ding, Jiayi Chen, Jianfeng Xu, Wei Zhao, Li Yi, He Wang

Efficient synthesis of contact-rich manipulation trajectories is essential for downstream robot learning. Gradient-based planning offers a promising approach, but jointly optimizing motion and contact decisions remains challenging. Meanwhile, many existing planners run on CPUs with limited throughput. We present CQDC-Warp, a GPU-accelerated differentiable quasi-dynamic simulator for batched model predictive control (MPC). We use it to study contact-guided trajectory optimization, in which intended robot--object contacts are specified before planning and encouraged through soft costs, while…

---

### [KODA: Kinematics--Observation Data Alignment for Humanoid Learning from Human Egocentric Demonstration](https://arxiv.org/abs/2610.21152v1)

- **arXiv**: `2610.21152v1`  |  **提交日期**: 2026-10-15
- **作者**: Zibo Zhou, Yueru Chen, Junsong Wu, Weiji Xie, Qingyao Xu, Sheng Yin et al.

Training humanoid whole-body vision-language-action (VLA) policies requires costly robot demonstrations with aligned robot-view observations and controller-compatible whole-body state-action labels. Egocentric human demonstrations offer scalable supervision but have misaligned views and sparse motion cues. Existing approaches either pretrain policies that still require robot data for adaptation or generate controller-specific commands that limit reuse. Conversion also requires robot-view observations aligned with the generated whole-body motion. We present KODA (Kinematics-Observation Data…

---

### [SNOAR: Self-training with Noise filtering, Observation adding, and Remixing for Speech Denoising Without Clean References](https://arxiv.org/abs/2610.20863v1)

- **arXiv**: `2610.20863v1`  |  **提交日期**: 2026-10-14
- **作者**: Samuele Cornell, Matthew Maciejewski

Unsupervised speech denoising methods such as MixIT and noisy-target training can be trained directly on noisy recordings, avoiding the sim-to-real gap of synthetic training data, but remain well below supervised performance. Teacher--student self-training, as in RemixIT, narrows this gap by remixing a teacher's estimates into new mixtures that supervise a student; however, since the student is trained only toward the teacher's estimates, teacher errors, in particular over-suppressed speech, are never recovered and propagate as the teacher is updated from the student. We propose SNOAR, a…

---

## 📅 2026-10-15

### [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](https://arxiv.org/abs/2610.20336v1)

- **arXiv**: `2610.20336v1`  |  **提交日期**: 2026-10-14
- **作者**: Jiawei Zhang, Chang Liu, Litao Deng, Tao Zhang, Qin Jin

Scaling embodied robot learning requires large and diverse manipulation datasets, but collecting real-world demonstrations remains expensive in human effort and robot time. Simulation provides a scalable alternative, yet converting a real workspace into a robot-learning-ready environment still requires substantial manual effort for object extraction, asset processing, coordinate calibration, and trajectory specification. We present AutoRSR, a highly automated real-to-sim-to real framework that converts scanned real-world workspaces into reusable embodied simulation assets and scalable…

---

### [Runtime Monitoring of Supermartingale Certificates](https://arxiv.org/abs/2610.19701v1)

- **arXiv**: `2610.19701v1`  |  **提交日期**: 2026-10-14
- **作者**: Mirco Giacobbe, Thomas A. Henzinger, Konstantin Kueffner, Emily Yu, Đorđe Žikelić

Supermartingale certificates formally guarantee temporal properties of discrete and continuous-time stochastic dynamical systems. However, these guarantees rely on a mathematical model of the world, leaving a sim-to-real gap that can invalidate them for the deployed system. We formulate the runtime monitoring problem for supermartingale certificates, in which a monitor observes a single system trajectory and raises an alarm when there is sufficient statistical evidence that the supermartingale certificate has been violated during execution. We present an algorithm to automatically construct a…

---

### [Active Generative Simulation: Meta-Learning What to Simulate for Sim-and-Real Policy Co-Training](https://arxiv.org/abs/2610.19479v1)

- **arXiv**: `2610.19479v1`  |  **提交日期**: 2026-10-14
- **作者**: Liqian Ma, Vaibhav Saxena, Utkarsh Aashu Mishra, Shuo Cheng, Yongxin Chen, Danfei Xu

Sim-and-real co-training is an effective way to scale robot learning by augmenting limited real-world demonstrations with simulation data. However, existing approaches typically treat simulators as fixed data sources, relying on uniform generation, offline retrieval, or manual parameter alignment by domain experts. We formulate \textit{Active Generative Simulation}: optimizing a simulator's data-generation distribution to maximize downstream real-world performance. To solve this problem, we propose MetaGenSim, a meta-learning framework that trains an auxiliary rater network via meta-gradients…

---

### [Collective Learning for Unified Robotic Manipulation via Predictive Dynamics Adaptation](https://arxiv.org/abs/2610.19141v1)

- **arXiv**: `2610.19141v1`  |  **提交日期**: 2026-10-13
- **作者**: Shaocheng Liu, Yuan Meng, Zhenshan Bing, Alois Knoll

Learning a collective policy for state-based Cartesian manipulation across diverse robotic embodiments presents a fundamental challenge due to embodiment-dependent transition dynamics. Collective learning aggregates multi-robot experience to discover shared task structure, yet naive aggregation can average incompatible action modes when different embodiments realize the same Cartesian command through different transition behavior. This leads to strategy ambiguity and performance collapse on dynamically outlying embodiments. To address this, we propose PACE, a two-stage collective learning…

---

### [Contact-UAN: Unsupervised Actuator Networks as a Residual World Model for Humanoid Control](https://arxiv.org/abs/2610.18991v1)

- **arXiv**: `2610.18991v1`  |  **提交日期**: 2026-10-13
- **作者**: Nolan Fey, Khai Nguyen, Yash Prabhu, Gabriel B. Margolis, Pulkit Agrawal

Humanoid policies trained in simulation can transfer qualitatively to hardware while failing to transfer the force interactions learned during training, compromising torque efficiency, load regulation, and robustness to impacts. This failure can arise from actuator sim-to-real gaps because forces depend on actuator torques. We introduce Contact-UAN, a residual world model that preserves a simulator's physics priors while correcting actuator dynamics to align simulated rollouts with recorded hardware rollouts. For humanoid motion with contact, this requires contact-consistent replay: if…

---

## 📅 2026-10-14

### [EgoExplorer: A Vision-Motion-Touch Observatory for Human Loco-Manipulation In Situ](https://arxiv.org/abs/2610.18872v1)

- **arXiv**: `2610.18872v1`  |  **提交日期**: 2026-10-13
- **作者**: Yunsong Zhou, Xuekun Jiang, Haiqi Shen, Hangxu Liu, Chaojian Shi, Yujie Liu et al.

Learning humanoid loco-manipulation from human demonstrations rests on observing how locomotion, posture, and object interaction evolve together as tasks unfold. Scaling collection across diverse environments, in turn, favors lightweight, portable capture systems. Yet, existing datasets provide only partial views of this coordination. Thus, we introduce EgoExplorer, a 100-hour vision-motion-touch observatory of human loco-manipulation built with a wearable system. With an emphasis on professional activities, its continuous recordings align egocentric video with reconstructed whole-body…

---

### [WorldRecon: Generative Multi-View Mesh Reconstruction for Large-Scale 3D World](https://arxiv.org/abs/2610.18846v1)

- **arXiv**: `2610.18846v1`  |  **提交日期**: 2026-10-13
- **作者**: Mengchen Zhang, Yang Li, Chunshi Wang, Tong Wu, Chunchao Guo

Reconstructing complete, high-quality meshes of large-scale scenes from unposed multi-view images requires faithful geometric grounding while plausibly completing surfaces that are unobserved or only sparsely captured. We present WorldRecon, a generative multi-view reconstruction framework for recovering complete, large-scale 3D scene meshes from unposed RGB images. WorldRecon uses a coarse, noisy global point cloud and camera poses estimated from the input images by a reconstruction model as a global scaffold for whole-scene generation and partitions it into overlapping spatial blocks. To…

---

### [TRACE: Efficient Transfer Learning for Neural Whole-Body Control Across Humanoid Embodiments](https://arxiv.org/abs/2610.17999v1)

- **arXiv**: `2610.17999v1`  |  **提交日期**: 2026-10-13
- **作者**: Qingyu Lan, Zhihao Tian, Zifan Wang, Junwei Liang

Humanoid behavior foundation models (BFMs) enable diverse whole-body control, but adapting a pretrained controller to a new embodiment remains challenging because of kinematic and dynamic mismatch. We present TRACE, a framework for efficient cross-embodiment adaptation that preserves pretrained motion representations while specializing feedback control to the target robot.TRACE first injects kinematic priors into input and output projection layers and aligns nominal joint dynamics to reduce embodiment mismatch and support stable fine-tuning. It then combines encoder distillation with low-rank…

---

### [Learning Robot Policies for Whole-Body Mobility Assistance via Dynamic Human Motion Generation](https://arxiv.org/abs/2610.17750v1)

- **arXiv**: `2610.17750v1`  |  **提交日期**: 2026-10-13
- **作者**: Shikun Ban, Shohei Nagai, Qingyang Song, Hanxi Wan, Eric Zhao, Thomas Wang et al.

Robotic assistance for human mobility could benefit care recipients and reduce caregiver burden during physically demanding tasks such as Sit-to-Stand (STS) and Lift-and-Transfer (L&T). Learning robot policies for these whole-body assistive tasks is challenging: real-world data collection for human-robot interaction is costly and safety-critical, making simulation an attractive alternative. Prior work, however, typically treats the human as static or minimally responsive and thus fails to capture the cooperative nature of mobility assistance. We present a simulation-based framework for…

---

### [DexNinja: Learning Robust Dexterous Cutting Policy with a Real-to-Sim-to-Real Data Engine](https://arxiv.org/abs/2610.17208v1)

- **arXiv**: `2610.17208v1`  |  **提交日期**: 2026-10-12
- **作者**: Haozhe Lou, Runyi Yang, Wanqi Zhong, Caiyun Liu, Yicheng Liu, Wenhao Liu et al.

Cutting a piece of food looks effortless in human hands. For a robot, however, every cut is a high-contact interaction with a deformable, elasto-plastic object whose behavior changes with pose, contact mode, and cutting stage. Collecting real-world data is expensive and wasteful: each trial typically contaminates or damages the food, so obtaining scalable real world data for dexterous cutting is expensive and difficult. Simulation is an appealing alternative, but a large sim-to-real gap exists in both physics and perception. This gap is especially severe for topology-changing interactions…

---

### [D-World: An Explicit World-Language-Action Model with Recursive Self-Improvement under Dual Control](https://arxiv.org/abs/2610.17114v1)

- **arXiv**: `2610.17114v1`  |  **提交日期**: 2026-10-12
- **作者**: Xuan Wen, Baichao Wang

Frontier large language models (LLMs) now reason about space well enough to program robots, yet the world models behind robot policies are implicit, held in network weights or predicted video, and cannot be inspected or corrected directly. We present D-World, an explicit world-language-action model built on the Sense, Plan and Act decomposition. A perception agent writes the scene as an executable digital twin using generated vision and geometry code. A planning agent searches for actions in simulation and, after each executed action chunk, revises the twin's object states and named physical…

---

### [FEM-Validated Real-Time Modelling of Soft Tactile Deformation](https://arxiv.org/abs/2610.16667v1)

- **arXiv**: `2610.16667v1`  |  **提交日期**: 2026-10-12
- **作者**: Silvia Terrile, Kaichen Shi, Taejun Kwon, Jiseok Lee, Nathan Lepora, Yeejin Lee et al.

Accurate modelling of soft tactile sensors remains difficult because finite element methods (FEM) are computa- tionally expensive, while real-time simulators often lack fidelity for hyperelastic deformation. Large physical datasets are also impractical to collect because repeated testing can damage fragile sensors. We present a data-efficient framework that combines limited real-world validation, high-fidelity FEM, and graph neural networks (GNNs) for accurate real-time prediction of two-dimensional tactile deformation in a planar soft tactile structure. The key idea is to decouple validation…

---

### [XAI-Guided Fourier Domain Generalisation for Pure-Simulation Sim-to-Real Deep Reinforcement Learning](https://arxiv.org/abs/2610.16478v1)

- **arXiv**: `2610.16478v1`  |  **提交日期**: 2026-10-12
- **作者**: Wei Yao, Chuyao Wang, Ziwei Wang, Nabil Aouf

Deep reinforcement learning has shown strong potential for vision-based autonomous driving, but policies trained in simulation often suffer severe performance degradation when deployed in the real world. Existing sim-to-real methods commonly address this gap through image-transfer-based domain adaptation or policy-agnostic domain randomisation. However, the former requires laborious acquisition of target-domain data and is often limited to the deployment domain, whereas the latter introduces unguided perturbations that may not reflect the underlying sim-to-real discrepancy, leading to…

---

### [MSC: Multi-Stage Caster-aware Control Framework with Uncertainty-Aware NMPC and RL-based Execution Layer](https://arxiv.org/abs/2610.16199v1)

- **arXiv**: `2610.16199v1`  |  **提交日期**: 2026-10-12
- **作者**: Jinho Park, Jeongtae Lee, Jeonghyeok Lim, Keun Ha Choi, Kyung-Soo Kim

Freely swiveling casters are widely adopted in industrial AMRs/SDVs for their mechanical simplicity and load capacity. However, caster misalignment during low-speed or high-curvature maneuvers induces strong contact nonlinearities, widening the planning-execution gap between commanded $(v, ω)$ and realized motion. Existing caster-aware strategies are highly sensitive to state-estimation reliability, causing unstable execution in uncertain transition regimes. To address this, we present Multi-Stage Caster-aware Control (MSC), a planning-execution integrated hierarchical framework featuring two…

---

### [Stereo-Planner: Learning Stereo-to-Trajectory Planning for Zero-Shot Sim-to-Real Quadrotor Navigation](https://arxiv.org/abs/2610.15560v1)

- **arXiv**: `2610.15560v1`  |  **提交日期**: 2026-10-11
- **作者**: Hongming Shen, Junjie Lu, Xun Chen, Wei Wang, Xinhang Xu, Bailing Tian et al.

Existing navigation systems commonly rely on dedicated depth sensors or explicit depth reconstruction, while learning to generate trajectories directly from RGB images remains challenging due to the sim-to-real domain gap. In this work, we propose Stereo-Planner, an end-to-end vision-to-trajectory framework that enables zero-shot sim-to-real planning from stereo RGB observations. The key idea is to formulate trajectory generation as state- and scale-conditioned querying of latent stereo geometry. A Scene Representor incorporates a pretrained vision grounding foundation model to extract…

---

## 📅 2026-10-12

### [Splat2Act: From Captured Scenes to Personalized VLA Manipulation](https://arxiv.org/abs/2610.13945v1)

- **arXiv**: `2610.13945v1`  |  **提交日期**: 2026-10-09
- **作者**: Xiaomeng Ye, Krishna Jaganathan, Gyubeum Lim, Gunjan Chhablani, Muhammad Zubair Irshad, Zsolt Kira

A user who brings a generalist manipulation policy into their home or office wants it to pick up their objects from their shelves, counters, and tables. Yet even a strong generalist like $π_{0.5}$ achieves 0% pickup success in our captured deployment scenes without adaptation, and collecting real demonstrations in every user's environment is prohibitively expensive. We present Splat2Act, an automated real-to-sim-to-real pipeline that personalizes a pretrained vision-language-action (VLA) policy to a specific scene and object set using only a handheld phone scan and images of the user's…

---

### [AutoBio+: Benchmarking Dexterous Manipulation with Dynamic Experimental Phenomena in Realistic Laboratories](https://arxiv.org/abs/2610.13643v1)

- **arXiv**: `2610.13643v1`  |  **提交日期**: 2026-10-09
- **作者**: Xuanye Wu, Yue Shi, Yongcan Yang, Yiqun Wang, Zhaoqi Wan, Dayu Xia et al.

Automating biological laboratories requires robots to perform dexterous tool interactions under realistic visual conditions while handling dynamic experimental phenomena, presenting significant challenges for robotic manipulation. To enable systematic evaluation under these conditions, we introduce AutoBio+, a simulation benchmark and framework for dexterous manipulation in realistic biological laboratory environments. AutoBio+ comprises 14 tasks across 4 robot embodiments, spanning functional tool use, precision manipulation, language-conditioned visual grounding, and instrument operation.…

---

### [Belief-Overlap Partial Inversion: Object-Centric Flow Replanning for Humanoid Loco-Manipulation](https://arxiv.org/abs/2610.13087v1)

- **arXiv**: `2610.13087v1`  |  **提交日期**: 2026-10-09
- **作者**: Chen Yu, Sudarshan S Harithas, Juan Borbon, Dingqi Zhang, Jiuguang Wang

People often learn how an unfamiliar object moves through a small exploratory push, using its response to guide their next motion. Inspired by this behavior, we study humanoids pushing carts whose mass and caster stiffness are initially unknown. Our object-centric framework closes online estimation, flow-based planning, and whole-body control into a loop, creating a tension: replacing the plan whenever the belief shifts disrupts the maneuver under way, while keeping it strands the robot on a path its evidence has ruled out. Belief-Overlap Partial Inversion (BOPI) scales revision to agreement,…

---

## 📅 2026-10-09

### [Dex-One2Many: Learning Dexterous Manipulation from a Single Human Demonstration](https://arxiv.org/abs/2610.12470v1)

- **arXiv**: `2610.12470v1`  |  **提交日期**: 2026-10-08
- **作者**: Jusuk Lee, Sungha Kim, Yeonsoo Park, Jonguk Cheon, Yoonkyo Jung, Yongjun You et al.

While learning dexterous manipulation from a single human video offers a promising alternative to costly robot demonstrations, many recent methods predominantly imitate demonstrated motions. Such strict motion matching often limits generalization to initial object poses, goal poses, and grasps not shown in the video. Alternatively, discovering a policy via reinforcement learning (RL) allows for broad generalization, but without prior guidance, it struggles with high-dimensional exploration in complex, multi-stage tasks. To address these coupled generalization and exploration challenges, we…

---

### [RiCo: Neural Simulation of Rigid-Body Interactions via Local Contact Reasoning](https://arxiv.org/abs/2610.12333v1)

- **arXiv**: `2610.12333v1`  |  **提交日期**: 2026-10-08
- **作者**: Ruixiang Ouyang, Guanren Qiao, Fansen Meng, Yueci Deng, Ruixing Jin, Kui Jia et al.

Accurate simulation of rigid-body interactions is essential for predictive physical world models. Despite recent progress in modeling object dynamics, capturing how local contacts between surfaces shape object motion remains challenging. While end-to-end world models predict interactions across entire scenes or objects, in practice, rigid-body contact is inherently local, and only nearby surfaces can directly exchange contact forces. Motivated by this observation, we introduce Rigid-body Contact Reasoning (RiCo), which represents interactions between objects through sparse neighborhoods of…

---

### [Sim-to-Real RL for ASVs using SysID](https://arxiv.org/abs/2610.12202v1)

- **arXiv**: `2610.12202v1`  |  **提交日期**: 2026-10-08
- **作者**: Cody Sheltraw, Tsimafei Lazouski, Maani Ghaffari, Alan Papalia

Autonomous Surface Vehicles (ASVs) operating in dynamic marine environments require robust control policies for tasks such as path following and station keeping, making reinforcement learning (RL) a promising alternative to classical controllers. However, existing ASV simulators rarely support parallel environments for RL training. Such existing simulators require accurate hydrodynamic modeling from computational fluid dynamics solvers or towing tank tests for setting hydrodynamic parameters to address the sim-to-real gap. To address these challenges, we present an ASV simulator and…

---

### [CRISP: Fixing Flying Pixels in Latent LiDAR Generation via Diffusion Decoding](https://arxiv.org/abs/2610.11376v1)

- **arXiv**: `2610.11376v1`  |  **提交日期**: 2026-10-08
- **作者**: Andrea Ceron, Michael Schmidt, Alvaro Marcos-Ramiro, Sebastian Schmidt, Benjamin Busam

Latent LiDAR pipelines suffer from flying pixels: convolutional VAEs blur sharp radial depth discontinuities, yielding edge depths that back-project to points floating between surfaces. We identify this as a major, directly correctable decoder bottleneck and introduce CRISP: a pixel-space diffusion decoder with a backbone-agnostic latent adapter, DiT-based denoiser, and support mask predictor. CRISP replaces video-VAE and LiDAR-native decoders alike while keeping the encoder and latent generator fixed. Across KITTI-360, SemanticKITTI, and nuScenes, replacing only the decoder reduces FSVD/FPVD…

---

### [USDCraft: Geometrically Grounded Programmatic Modeling of Articulated 3D Assets for Simulation](https://arxiv.org/abs/2610.11322v1)

- **arXiv**: `2610.11322v1`  |  **提交日期**: 2026-10-08
- **作者**: Chuanrui Zhang, Zaijia Yang, Duomin Wang, Lu Shi, Daquan Zhou, Ruihua Zhang et al.

Geometrically faithful and functional articulated 3D assets are essential for real-to-sim robot manipulation, where policies trained in simulation must transfer to physical objects. Recent mesh-based methods learn to infer articulation from annotated 3D assets, but deployment remains challenging when real-world objects fall outside the training distribution or their meshes are incomplete or corrupted. To address these limitations, we formulate articulated asset reconstruction as programmatic modeling grounded in partial geometric evidence and introduce USDCraft, a framework in which a…

---

### [SimVLA: Zero-Shot Sim-to-Real VLA Learning for Mobile Manipulation](https://arxiv.org/abs/2610.11248v1)

- **arXiv**: `2610.11248v1`  |  **提交日期**: 2026-10-08
- **作者**: Kyoungin Baik, Youngwoon Lee

Large-scale, diverse datasets have driven the success of LLMs and VLMs. But VLAs for robotics remain limited by the cost and complexity of real-world data collection. While simulation offers a scalable alternative, its potential for sim-to-real VLA learning in mobile manipulation remains largely underexplored. We introduce SimVLA, an end-to-end framework that trains VLAs entirely on synthetic simulation data without teleoperation for mobile manipulation. SimVLA is first pre-trained on two complementary simulation-derived datasets: SimAction, a large-scale robot action dataset spanning 35…

---

## 📅 2026-10-08

### [Factorized Tactile Representation and Control for Sim-to-Real Manipulation](https://arxiv.org/abs/2610.10510v1)

- **arXiv**: `2610.10510v1`  |  **提交日期**: 2026-10-07
- **作者**: Siqi Shang, Bianca Aumann, Tye Brady, Joshua Migdal, Taskin Padir

Tactile sim-to-real learning must bridge simulated contact and device-specific sensor responses while preserving information needed for control. We propose a factorized tactile representation and control framework that maps normal force and contact patch to an effective contact response recoverable from sensor readings. The response is separated into contact geometry, force distribution, and temporal contact change, with representation-specific encoding and randomization. A Tactile Gated Policy preserves these representations separately through control and operates over all mask…

---

### [Agentic RSR: Real-to-Sim-to-Real through Scene Reconstruction and Execution-Grounded Robot Policies](https://arxiv.org/abs/2610.10479v1)

- **arXiv**: `2610.10479v1`  |  **提交日期**: 2026-10-07
- **作者**: Yihan Li, Yating Feng, Shengjiu Sun, Jianing Chen, Hao Ren, Bowen Yang et al.

A simulation of a real robot workspace must preserve task-relevant interactions, while policies developed in it must operate on observations available to the real robot. Yet scene reconstruction and policy development are often treated separately. We present Agentic Real-to-Sim-to-Real (Agentic RSR), a framework that links scene reconstruction, policy development, and real-robot execution through the same manipulation task. Given a workspace video, a task description, and a known robot model, an agent recovers metric scale, iteratively refines the scene using visual feedback, and checks…

---

### [OpenViTac: Learning and Benchmarking Visuo-Tactile Policies in a Unified Sim-and-Real Framework](https://arxiv.org/abs/2610.10384v1)

- **arXiv**: `2610.10384v1`  |  **提交日期**: 2026-10-07
- **作者**: Yifan Wu, Qin Li, Nan Min, Guojin Zhong, Haoyu Zhao, Zhiyuan Li et al.

Tactile feedback provides embodied agents with physical information beyond visual observations, enabling more reliable interaction with the real world. However, despite the rapid progress of vision-tactile-language-action (VTLA) policies, there remains a lack of unified benchmarks for evaluating tactile-enabled robot manipulation across simulation and the real world. To address this gap, we introduce OpenViTac, a visuo-tactile manipulation benchmark for evaluating robot policies across simulation and the real world. OpenViTac organizes contact-rich manipulation into four tactile-relevant…

---

### [Point It, Strike It: Direction-Conditioned Dynamic Manipulation of Deformable Linear Objects](https://arxiv.org/abs/2610.09573v1)

- **arXiv**: `2610.09573v1`  |  **提交日期**: 2026-10-07
- **作者**: Yi Yang, Xiang Fei, Lehong Wang, Zilin Dai, Ruogu Li, Jiting Cai et al.

Goal-conditioned dynamic manipulation of deformable linear objects has mainly specified goals as positions for a rope tip to reach. Many tasks, however, depend on how the tip arrives. We therefore study single-swing rope striking with goals that specify the tip's 3D position and arrival direction, across the workspace and on different ropes. This is challenging because rope dynamics are hard to model, no demonstrations exist, distinct swings reach the same goal with different reliability, and the sim-to-real gap extends beyond the rope. To address these challenges, we extend the…

---

### [Co${}^{2}$Skill: Whole-Body Control via Skill Composition for Long-Horizon Human-Environment Interaction](https://arxiv.org/abs/2610.09291v1)

- **arXiv**: `2610.09291v1`  |  **提交日期**: 2026-10-07
- **作者**: Jeonghwan Kim, Hyeonwoo Kim, Hanbyul Joo

Achieving human-level dexterity in complex, unstructured environments requires the seamless integration of whole-body scene interaction and dexterous object manipulation skills. While existing physics-based controllers generate physically plausible behaviors in each domain, they largely address these two capabilities independently. In this paper, we present Co${}^{2}$Skill that integrates scene interaction and dexterous manipulation through a unified policy formulation. Built on a pretrained motion prior, the policy uses task and phase dependent observation masks to select information…

---

### [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](https://arxiv.org/abs/2610.09254v1)

- **arXiv**: `2610.09254v1`  |  **提交日期**: 2026-10-07
- **作者**: Huang Huang, Wensi Ai, Ziyu Chen, Youhui Wang, Zijian Du, Yang Liu et al.

Simulation enables large-scale, low-cost robot data generation, but policies trained in simulation often fail to transfer to the real world due to the sim-to-real visual discrepancies. Existing approaches often rely on intermediate representations, which can discard rich semantic information or require additional perception modules at deployment. We address this visual sim-to-real gap with RoboRender, a framework that converts simulated trajectories into photorealistic RGB videos for policy learning. RoboRender trains a robot-oriented video generation model conditioned on simulated depth…

---

### [FlashNeRD: Performance-First Contact-Rich Neural Robot Dynamics](https://arxiv.org/abs/2610.09130v1)

- **arXiv**: `2610.09130v1`  |  **提交日期**: 2026-10-06
- **作者**: Mohammadmehdi Ataei, Mohammad Amin Nabian, Jie Xu, Miles Macklin, Yashraj Narang, Eric Heiden et al.

Compared with analytical physics, learned dynamics models promise robot simulation that is faster, inherently differentiable, and easily adaptable to real data. Neural Robot Dynamics (NeRD) pursues this by keeping collision detection analytical and replacing a simulator's numerical dynamics for the robot with a learned model. Three limitations remain. NeRD offers little speedup over the simulator it learned from, accepts contact only at predefined points, and has no two-way coupling with objects it manipulates. FlashNeRD removes all three with a parallel streaming architecture that makes each…

---

### [HULK: Learning Whole-Body Forceful Loco-Manipulation for Humanoids](https://arxiv.org/abs/2610.08970v1)

- **arXiv**: `2610.08970v1`  |  **提交日期**: 2026-10-06
- **作者**: An Dang, Arturo Flores Alvarez, Yu-Ming Chen, Conor Mc Gartoll, Helen Sun, Aaron Ames et al.

Humanoid loco-manipulation of large, heavy objects demands forceful interaction across the entire body. However, such payloads shift a humanoid's center of mass and impose sustained loads across the upper body, challenging balance and command tracking. We present HULK, a whole-body control framework for forceful loco-manipulation. Using model predictive control (MPC) to guide reinforcement learning with predictions of the loaded dynamics, we train two teachers: one tracks arm motions under wrist forces, and the other locomotes while holding large objects against the body. A capture-point…

---

## 📅 2026-10-07

### [Micro Neural Policies for Safe Real-Time Robotic Control](https://arxiv.org/abs/2610.08541v1)

- **arXiv**: `2610.08541v1`  |  **提交日期**: 2026-10-06
- **作者**: Hongpeng Cao, Riccardo Curcio, Daniele Ottaviano, Marco Caccamo

In this paper, we investigate the synthesis of Micro Neural Policies (MNP) to enable safe and robust real-time robotic control on computationally constrained embedded devices. We demonstrate that integrating Evolution Strategy (ES) and Statistical Model Checking (SMC)-based verification for policy search can drastically reduce neural network size without compromising safety and robustness. We conduct a large-scale training and evaluation of MNP on Cartpole and Quadrotor control tasks, varying control frequencies and network architectures. After validating these policies in simulation, we…

---

### [EigenDEXplore: Structured Exploration for Dexterous Manipulation with Human Priors](https://arxiv.org/abs/2610.07681v1)

- **arXiv**: `2610.07681v1`  |  **提交日期**: 2026-10-06
- **作者**: Harsh Gupta, Tyler Ga Wei Lum, Changhao Wang, Chuer Pan, C. Karen Liu, Jeannette Bohg et al.

Dexterous manipulation poses a challenging high-dimensional optimization problem, as useful behaviors require coordinated motion across many hand joints. In reinforcement learning (RL) and sampling-based trajectory optimization, exploration commonly relies on independent robot joint perturbations, making coordinated behaviors difficult to discover. Prior work reduces this search space for grasp learning using low-dimensional spaces of coordinated joint motions learned from human hand data, but this restricts the expressivity required for general manipulation. Some combine learned and…

---

### [SMART: Zero-Shot Sim-to-Real Articulated Object Manipulation via Large-Scale Synthetic Pretraining](https://arxiv.org/abs/2610.07652v1)

- **arXiv**: `2610.07652v1`  |  **提交日期**: 2026-10-06
- **作者**: Jicong Ao, Shuhan Jiang, Yuling Zhong, Yanwen Liu, Yuhan Gao, Jiangyuan Zhao et al.

The ability to interact with articulated objects is essential for embodied intelligent systems, but collecting large-scale real-world demonstrations for these interactions remains challenging due to the precise contact and constraint-following motions involved. Although simulation provides a promising alternative, existing synthetic data efforts cover limited articulated-object categories, while general-purpose synthesis pipelines lack explicit designs for part-level semantics and articulation constraints, hindering agentic task generation and scalable synthesis of high-quality…

---

### [BiGym 2.0: Benchmarking Learned and Agent-Developed Policies for Humanoid Household Manipulation](https://arxiv.org/abs/2610.07594v1)

- **arXiv**: `2610.07594v1`  |  **提交日期**: 2026-10-06
- **作者**: Zexi Zhang, Zecheng Zhu, Zidong Chen, Zulkhuu Tuya, Stephen James

Humanoid household manipulation requires the arms to act while the body balances, steps and changes posture. We present BiGym 2.0, an adaptation of BiGym for the Unitree G1 across 20 household tasks using a unified whole-body controller for demonstration and evaluation. The suite provides 60 native human virtual-reality demonstrations per task with synchronised multi-camera views and full-body execution records. We benchmark vision-language-action fine-tuning, imitation learning, demo-driven reinforcement learning, and cold-start coding agents given the interaction budget of online…

---

### [ReDex: Repairing Sim-to-Real Dexterous Policies by Finger-Level Compliant Interaction](https://arxiv.org/abs/2610.07525v1)

- **arXiv**: `2610.07525v1`  |  **提交日期**: 2026-10-05
- **作者**: Jinzhou Li, Hadi Tabatabaee, Kelin Yu, Yuyin Sun, Cheng-Hao Kuo, Roberto Martín-Martín et al.

Dexterous manipulation policies trained in simulation often fail to transfer to the real world because of errors in contact timing and force regulation. Yet these policies can retain useful multi-finger coordination for task progression. We propose ReDex, a framework for adapting a simulation-trained base policy to the real world by correcting local contact failures and incorporating tactile feedback. Starting from a proprioception-only base policy, ReDex allows a human operator to physically correct contact failures at selected fingers under compliant control during real-world rollouts,…

---

### [Sim-to-Real Transfer of Vision-Language Navigation in Continuous Environments Using an Ackermann-Steered Mobile Robot](https://arxiv.org/abs/2610.07192v1)

- **arXiv**: `2610.07192v1`  |  **提交日期**: 2026-10-05
- **作者**: Chalindu Abeywansa, Sahan Gunasekara, Devindi De Silva, Seniru Dissanayake, Ranga Rodrigo, Peshala Jayasekara

Vision-Language Navigation (VLN) enables robots to navigate through environments using natural language instructions, making human-robot interaction intuitive. Traditional VLN models often rely on navigation graphs, 360-degree views, and perfect localization which pose significant challenges when adapting these models to real-world settings. This work addresses these limitations by performing a simulation-to-real domain shift of a VLN approach that operates in continuous environments without requiring navigation graphs or panoramic views. The proposed system integrates vision-language models…

---

### [Physics Residual Dynamics and Reduced Order Whole-Body Planning for Obstacle Aware Human Robot Cloth CoTransportation](https://arxiv.org/abs/2610.06641v1)

- **arXiv**: `2610.06641v1`  |  **提交日期**: 2026-10-05
- **作者**: Moein Forouhar, Kosar Behnia, Anirvan Dutta, Hamid Sadeghian, Ville Kyrki, Sami Haddadin et al.

Human--robot co-transportation of deformable objects requires predicting object deformation during motion, since obstacle clearance depends on both the grasp points and the unactuated interior. We present a hierarchical planning framework that combines a learned cloth model with a reduced-order whole-body model of a dual-arm mobile manipulator. A physics-residual conditional recurrent variational autoencoder (p-cRVAE) predicts the full cloth configuration from grasp-point observations by learning a residual correction to a computationally efficient linearized physics model, limiting error…

---

### [Dual Variational Autoencoders for Efficient Sim-to-Real Transfer in Low-Cost Robotic Navigation](https://arxiv.org/abs/2610.06327v1)

- **arXiv**: `2610.06327v1`  |  **提交日期**: 2026-10-05
- **作者**: Álvaro Díez, Fidel Aznar

Vision-based autonomous navigation for low-cost robots remains a fundamental challenge, primarily due to the significant gap between simulated training environments and real-world operational conditions. Direct policy transfer from simulation is often ineffective, while training exclusively on real data is impractical. We propose a hybrid transfer learning framework that effectively bridges the sim-to-real gap by combining domain randomization with feature-level domain adaptation. Our method employs a dual convolutional variational autoencoder architecture with a shared decoder, trained on an…

---

### [I-BFM: Reward-Conditioned Robust Humanoid Interaction via Unsupervised Reinforcement Learning](https://arxiv.org/abs/2610.06129v1)

- **arXiv**: `2610.06129v1`  |  **提交日期**: 2026-10-05
- **作者**: Ziqi Han, Yitang Li, Junhan Sun, Fanrong Dong, Yaojie Shen, Lei Ye et al.

Behavioral foundation models (BFMs) have recently shown that a single humanoid policy can support diverse whole-body control, but extending such generality to physical interaction remains challenging. We introduce I-BFM, to our knowledge the first BFM for humanoid-object interaction. Rather than relying on task-specific policies or reference tracking, I-BFM learns a shared representation of the coupled dynamics among the humanoid, objects, and their contacts using forward-backward representations and unsupervised reinforcement learning. Given a downstream task reward, the same policy can be…

---

### [Robust Surgical Robotic Instrument Tracking via Sequential Multi-Cue Fusion and Sim-to-Real Self-Training](https://arxiv.org/abs/2610.05491v1)

- **arXiv**: `2610.05491v1`  |  **提交日期**: 2026-10-04
- **作者**: Hanyang Hu, Zekai Liang, Florian Richter, Michael C. Yip

Efficient and robust tracking of surgical robotic instruments is important for robot-assisted minimally invasive surgery, yet remains challenging due to the complexity of surgical scenes and the unconventional geometry of surgical instruments. Keypoint-based approaches are efficient, but their performance depends on reliable feature detection. Improving these detectors with real-world supervision is difficult because accurate real-world annotations are costly to obtain at scale. To address this limitation, we introduce a tracker-guided self-training framework that adapts a model pretrained on…

---

### [TUCO: Curating Simulation Demonstrations for Sim-to-Real Robot Policy Co-Training](https://arxiv.org/abs/2610.05407v1)

- **arXiv**: `2610.05407v1`  |  **提交日期**: 2026-10-04
- **作者**: Ning Zhu, Mengfei Zhao, Yikai Tang, Zhangyujie Sun, Peihao Li, Dongyue Ni et al.

Simulation demonstrations can supplement scarce real-world data for robot policy co-training. However, the value of using data curation to actively select these demonstrations for sim-to-real co-training remains underexplored. Existing curation methods also lack a unified criterion for measuring trajectory-level utility and set-level coverage from closed-loop target behavior. To address these gaps, we present the first systematic study of data curation for sim-to-real robot policy co-training and propose Trajectory-level Utility and set-level Coverage Optimization (TUCO). TUCO uses influence…

---

### [VAMPS: Visual and Motor Policies from Sampling-Based Planning](https://arxiv.org/abs/2610.05331v1)

- **arXiv**: `2610.05331v1`  |  **提交日期**: 2026-10-04
- **作者**: Mohamed Yassine Kabouri, Pietro Noah Crestaz, Quang-Nam Nguyen, Qilong Cheng, Ludovic Righetti, Nicolas Mansard

Learning robot policies directly on physical systems remains difficult because data collection is costly and policy exploration can be unsafe. We introduce Visual and Motor Policies from Sampling-Based Planning (VAMPS), a framework that uses Model Predictive Path Integral (MPPI) control to train reusable policies without human demonstrations. VAMPS supports two training modes. For one-step proprioceptive policies, it operates iteratively in simulation: the policy warm-starts MPPI, and the refined trajectories provide new supervision as the policy changes. A learned terminal value improves…

---

### [VideoResearchAgent: Grounded Task Synthesis and Sim-to-Real RL for Open-Web Video Research](https://arxiv.org/abs/2610.04911v1)

- **arXiv**: `2610.04911v1`  |  **提交日期**: 2026-10-04
- **作者**: Yuhang Zhou, Fei Li, Yuxi Wu, Bin Zhu, Jingjing Chen

Existing deep research agents are designed primarily for text- and image-based web sources, while video reasoning systems typically assume that relevant videos are provided in advance. We study open-web video research, where an agent must autonomously discover relevant videos, navigate their temporal content, and ground answers in visual evidence. Training such agents at scale is challenging as live video interaction is slow and unreliable, whereas fixed local simulation can induce retrieval-specific shortcuts that fail to transfer to the open web. We introduce VideoResearchAgent, a scalable…

---

### [Tackling Sim-to-Real Mismatch Through Sampling-Based Disturbance Observers: From Analytical Models to Learned World Models](https://arxiv.org/abs/2610.04896v1)

- **arXiv**: `2610.04896v1`  |  **提交日期**: 2026-10-04
- **作者**: Tianqi Zhu, Jun Yang, Jianliang Mao, Cong Li, Shihua Li

Robotic controllers increasingly rely on analytical models, simulators, cost-query interfaces, and learned world models. However, physical deployment can deviate from nominal assumptions, and additional disturbances may arise even when the model itself is accurate. In control systems, disturbance observers (DOB) are widely used to estimate such unmeasured effects from nominal models and measured feedback. Classical DOB formulations are generally built around explicit plant models. This paper develops the sampling-based disturbance observer (SDOB), extending the DOB principle to a broader…

---

## 📅 2026-10-05

### [Autonomous Robotic Navigation for Endovascular Brain-Computer Interface Access](https://arxiv.org/abs/2610.03537v1)

- **arXiv**: `2610.03537v1`  |  **提交日期**: 2026-10-02
- **作者**: Harry Robertshaw, Weijie Qi, Nikola Fischer, Alejandro Granados, Thomas C. Booth, Sam E. John

Endovascular brain-computer interfaces (BCIs) avoid craniotomy but require precise device delivery through anatomically variable cerebral veins. This work presents the first demonstration of in vitro autonomous robotic navigation for endovascular BCI access in the cerebral venous system. Soft Actor-Critic controllers were trained in silico for two sequential tasks spanning the right internal jugular vein to the superior sagittal sinus, using geometric augmentation of one training anatomy. Navigation was evaluated in a training anatomy and an anatomically unseen hold-out model over 250 in…

---

### [SARI: Phase-Split Sim-Real Co-Training for Contact-Rich Manipulation](https://arxiv.org/abs/2610.02804v1)

- **arXiv**: `2610.02804v1`  |  **提交日期**: 2026-10-02
- **作者**: Xingxin He, Yuxuan Jiang, Haonan Zhang, Chuhan Cui, Kaile Li, Zhongxing Zheng et al.

Vision-language-action (VLA) models often require costly real-world demonstrations to adapt to contact-rich manipulation tasks, particularly when generalization across object placements is needed. We propose SARI (Simulated Approach, Real Interaction), a phase-split sim-and-real co-training framework built on a simple insight: spatial coverage and contact physics should be acquired from the domains best suited to them. Specifically, free-space approaches require spatial diversity but tolerate modest simulation gaps, making them ideal for synthetic generation; conversely, contact interactions…

---

### [Skill2Real: Agentic Skill Learning for Zero-Shot Sim-to-Real Robot Manipulation](https://arxiv.org/abs/2610.02788v1)

- **arXiv**: `2610.02788v1`  |  **提交日期**: 2026-10-02
- **作者**: Xincheng He, Siyu Ma, Chang Yu, Yunuo Chen, Yanjia Huang, Ying Nian Wu et al.

Transferring robotic skills from simulation to reality requires task knowledge that remains usable across differences in perception, dynamics, and embodiment. We introduce Skill2Real, an agentic policy framework that learns executable skills through a shared application programming interface (API). A Proposer-Verifier-Governor (PVG) loop uses privileged simulation evidence to diagnose outcomes and validate updates, while keeping learned skills grounded in public observations and API semantics. The Cerebellum first acquires local manipulation skills; the Brain then learns task-level…

---

### [RoboBridge: A Self-Evolving Embodied Agent Framework for Sim-to-Real Transfer](https://arxiv.org/abs/2610.02717v1)

- **arXiv**: `2610.02717v1`  |  **提交日期**: 2026-10-02
- **作者**: Chenxi Li, Zhangrui Zhao, Rui Li, Yuan Gao, Kehui Liu, Jiarui Li et al.

A key challenge in bringing embodied intelligence into the real world is transferring capabilities from simulation to reality and enabling agents to continually adapt after deployment. End-to-end vision-language-action policies provide strong manipulation capabilities, but their transfer to physical environments typically relies on calibrating simulated visual and dynamical conditions, collecting additional target-domain demonstrations, and optimizing the policy through further training. Tool-using embodied agents offer flexible task orchestration, yet existing systems primarily emphasize…

---

## 📅 2026-10-02

### [Continue, Abort, or Fall: Viability-Aware Policy Selection (VAPS) for Safe Humanoid Acrobatics](https://arxiv.org/abs/2610.01397v1)

- **arXiv**: `2610.01397v1`  |  **提交日期**: 2026-10-01
- **作者**: Siwei Ju, Lu Liu, Jan Peters, Oleg Arenz

Dynamic humanoid motions such as flips risk hardware damage due to suboptimal policies, disturbances or sim-to-real gaps. A motion tracking policy offers no way out once the maneuver leaves its reference, and a backup policy needs to take over to protect the hardware for a minimum-damage landing. Which backup to use matters as much as when to switch. We present Viability-Aware Policy Selection (VAPS), which treats safety as a policy-conditioned, receding-horizon decision. Besides a protective fall policy, we also train an abort policy which can abort the motion at any time, landing on its…

---

### [ColoACT: Multi-Cue Action Chunking for Smooth Autonomous Colon Navigation on a Self-Propelled Endoscopic Robot](https://arxiv.org/abs/2610.01258v1)

- **arXiv**: `2610.01258v1`  |  **提交日期**: 2026-10-01
- **作者**: Jian Hu, Shujing He, Leixin Chang, Zongze Li, Ding Huang, Chaoyang Shi et al.

Autonomous colonoscopic navigation can reduce operator burden and the risk of loop formation or tissue trauma, but remains challenging due to deformable anatomy, weak-texture and specular endoscopic visuals, and contact-rich viscoelastic interactions. Existing methods either rely on geometry-driven pipelines, which are efficient and interpretable yet brittle due to manually engineered features and switching logic, or adopt learning-based policies, whose inferred depth/geometry can become temporally inconsistent or overly smooth under weak texture and specular highlights while…

---

### [EIDA: Execution-Interface Dynamics Adaptation for Real-to-Sim-to-Real Robot Navigation](https://arxiv.org/abs/2610.01219v1)

- **arXiv**: `2610.01219v1`  |  **提交日期**: 2026-10-01
- **作者**: Yiwei Qian, Shanze Wang, Qingyuan Hu, Xinming Zhang, Wei Zhang

Simulation-to-robot transfer can fail when velocity commands produce motion and feedback that differ from those modeled during policy training. We present execution-interface dynamics adaptation (EIDA), which fits these responses from target-platform execution data without reconstructing actuator dynamics. A model of body-frame pose increments updates simulator geometry, while a separate model predicts the velocity feedback observed by the policy; a short history of velocity feedback is included in the policy input. The fitted models are used within a lightweight GPU-parallel simulator. On…

---

### [MASkillBlender: Decentralized Whole-Body Coordination for Multi-Humanoid Loco-Manipulation via Skill Blending](https://arxiv.org/abs/2610.01102v1)

- **arXiv**: `2610.01102v1`  |  **提交日期**: 2026-10-01
- **作者**: Yifan Hu, Luhang Hong, Mingkang Long, Danning Wang, Chengfeng Jia, Rong Su et al.

Coordinated multi-humanoid loco-manipulation is promising yet challenging due to high-dimensional whole-body control, decentralized decision making, and scalability. While recent reinforcement learning methods have improved single-humanoid whole-body control, extending them to the multi-humanoid setting remains nontrivial and often requires substantial reward engineering or task-specific design. We propose MASkillBlender, a general multi-agent reinforcement learning framework to achieve decentralized multi-humanoid whole-body coordination. By learning a shared decentralized high-level policy…

---

### [Crossing the Cyber Divide: Sim-to-Sim and Sim-to-Real Transfer for RL Agents](https://arxiv.org/abs/2610.00759v1)

- **arXiv**: `2610.00759v1`  |  **提交日期**: 2026-09-30
- **作者**: Sabrina Saika, Yinuo Du, Aritran Piplai

Cyber attack agents are typically trained and evaluated within a single simulator, making it unclear whether learned policies transfer beyond the environments in which they were developed. This limitation hinders both deployment and fair comparison, as cyber simulators differ substantially in their state representations, observation models, and action spaces. In this paper, we study policy transfer across cyber environments and argue that simulator-to-simulator and simulator-to-real transfer can be viewed as instances of the same underlying alignment problem. We propose a framework that…

---

### [Measuring Asset and Scene Reconstruction Effects in Real-to-Sim Robot Evaluation](https://arxiv.org/abs/2610.00731v1)

- **arXiv**: `2610.00731v1`  |  **提交日期**: 2026-09-30
- **作者**: Sanya Verma, Luca Cilio, Velissarios Christodoulou

Simulated evaluation is increasingly used alongside real-world evaluation of robot policies because it is cheaper and easier to repeat; however, its value depends on how closely its outcomes track the real robot's. We test whether our reconstruction pipeline, combining metrically scaled object geometry, authored physical parameters and scene reconstruction, reduces disagreement between simulated and real robot scores relative to a default open-source recipe. We constructed two simulated versions of one bimanual robot cell: an authored reconstruction, using object geometry at estimated metric…

---

### [AIMS: An Agentic AI Framework for Sim-to-Real Multi-Modal ISAC](https://arxiv.org/abs/2609.39964v2)

- **arXiv**: `2609.39964v2`  |  **提交日期**: 2026-09-30
- **作者**: Yijie Bian, Kai Zhang, Wei Guo, Zixin Wang, Shenghui Song, Jun Zhang et al.

Multi-modal integrated sensing and communication (ISAC) enables environmental perception and reliable connectivity for intelligent wireless networks. Data-driven multi-modal ISAC models depend heavily on annotated real-world data to learn relationships across sensing and wireless observations, thereby constraining scalable deployment. Although synthetic data generation reduces the burden, adapting existing simulation pipelines to a target deployment requires consistent scene, sensing, wireless, and learning configurations, while mismatches among these coupled components impair sim-to-real…

---

### [EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation](https://arxiv.org/abs/2609.38905v2)

- **arXiv**: `2609.38905v2`  |  **提交日期**: 2026-09-30
- **作者**: Haoran Lang, Haotao Lu, Shiyu Sang, Haoyang Luo, Guo Chen, Qun Li et al.

Adapting robot manipulation policies to new tasks and environments remains highly data-intensive, while the data needed for further improvement depends on the policy's current capabilities and failure modes. We introduce EmbodiRSI, an agentic system for recursive self-improvement (RSI) in a real-to-sim-to-real setting, where task-specific simulations are constructed from target deployment scenarios and used as low-cost environments for iterative policy improvement before transfer back to the physical world. EmbodiRSI uses policy execution feedback to guide subsequent experience acquisition…

---

## 📅 2026-10-01

### [AIMS: An Agentic AI Framework for Sim-to-Real Multi-Modal ISAC](https://arxiv.org/abs/2609.39964v1)

- **arXiv**: `2609.39964v1`  |  **提交日期**: 2026-09-30
- **作者**: Yijie Bian, Kai Zhang, Wei Guo, Zixin Wang, Shenghui Song, Jun Zhang et al.

Multi-modal integrated sensing and communication (ISAC) enables environmental perception and reliable connectivity for intelligent wireless networks. Data-driven multi-modal ISAC models depend heavily on annotated real-world data to learn relationships across sensing and wireless observations, thereby constraining scalable deployment. Although synthetic data generation reduces the burden, adapting existing simulation pipelines to a target deployment requires consistent scene, sensing, wireless, and learning configurations, while mismatches among these coupled components impair sim-to-real…

---

### [Beyond Policy Alignment: Closing the Planning-Learning Loop for Robot Control with Learned World Models](https://arxiv.org/abs/2609.39751v1)

- **arXiv**: `2609.39751v1`  |  **提交日期**: 2026-09-30
- **作者**: Kowndinya Boyalakuntla, Yuhan Liu, Abdeslam Boularias

Planning with learned world models combines online trajectory optimization with learned value and policy functions for high-dimensional control. Because the planner determines the experience used for learning, while the learned critic and actor in turn score and propose future plans, planning and learning form a closed feedback loop. TD-MPC is a prominent instance of this design. Recent policy-constrained variants strengthen one part of the loop by aligning the learned policy with planner behavior. We introduce PL-MPC (Planning-Learning MPC), which additionally modifies critic supervision and…

---

### [OccluDex: Hierarchical 3D Visuo-Tactile Representation Learning for Egocentric Dexterous Manipulation under Self-Occlusion](https://arxiv.org/abs/2609.39017v1)

- **arXiv**: `2609.39017v1`  |  **提交日期**: 2026-09-30
- **作者**: Ziheng Xu, Yueyuan Chen, Xinyuan He, Guoxing Liu, Yuanshuo Tan, Huiming Pan et al.

Reliable dexterous manipulation requires continuous estimation of object geometry and hand-object contact throughout interaction. With egocentric sensing, however, the manipulating hand frequently occludes task-relevant object surfaces and contact regions, reducing the visual evidence available for state estimation and thereby making robust closed-loop control and generalization to unseen object geometries particularly challenging. To address this, we present OccluDex, a hierarchical 3D visuo-tactile representation learning framework that integrates global geometric structure with local…

---

### [EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation](https://arxiv.org/abs/2609.38905v1)

- **arXiv**: `2609.38905v1`  |  **提交日期**: 2026-09-30
- **作者**: Haoran Lang, Haotao Lu, Shiyu Sang, Haoyang Luo, Guo Chen, Qun Li et al.

Adapting robot manipulation policies to new tasks and environments remains highly data-intensive, while the data needed for further improvement depends on the policy's current capabilities and failure modes. We introduce EmbodiRSI, an agentic system for recursive self-improvement (RSI) in a real-to-sim-to-real setting, where task-specific simulations are constructed from target deployment scenarios and used as low-cost environments for iterative policy improvement before transfer back to the physical world. EmbodiRSI uses policy execution feedback to guide subsequent experience acquisition…

---

### [Locomotion-Grounded Humanoid Soccer: Task-Gated Reinforcement Learning of a Multi-Directional Kicking Library](https://arxiv.org/abs/2609.38852v1)

- **arXiv**: `2609.38852v1`  |  **提交日期**: 2026-09-30
- **作者**: Abu Hanif Muhammad Syarubany, Jaehyun Jang, Hwanhee Kim, Kyuwon Kim, Seungyeon Ryu, Chang D. Yoo

Recent humanoid soccer systems make motion tracking the substrate and derive locomotion from it, typically by steering a motion-reference anchor toward the ball. This yields strong shooting results, but locomotion is trained only on the narrow, deterministic command distribution ball approach induces, never evaluated as a capability in its own right. We invert the stack: a general, command-conditioned locomotion policy is trained first as the substrate, and N motion-guided kicking skills are added on top as task-gated layers, so the reachable gait space is set by the locomotion curriculum…

---

### [Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies](https://arxiv.org/abs/2609.38537v1)

- **arXiv**: `2609.38537v1`  |  **提交日期**: 2026-09-29
- **作者**:  Galbot Team, Xuchuan Chen, Xiaoqian Cheng, Yu Deng, Lihe Ding, Shaocong Dong et al.

GPT-6 Astra exhibits a remarkable ability to generate numerical robot actions, extending its role beyond high-level planning. To assess Astra's capabilities as general-purpose embodied policies, we conduct comprehensive evaluations across six domains, examining direct control, cooperation with learned policies, and feedback-driven adaptation. In gripper manipulation, Astra can correct task targets and prepare contact conditions for subsequent policy execution; hybrid control with π0.5 achieves 48% success on the evaluated RoboDojo subset. In dexterous manipulation, hybrid control achieves 50%…

---

### [Curating Synthetic Data for Task-Specific Visual Perception](https://arxiv.org/abs/2609.38476v1)

- **arXiv**: `2609.38476v1`  |  **提交日期**: 2026-09-29
- **作者**: Saptarshi Neil Sinha, Paul Julius Kühn, Michael Weinmann

Synthetic data are most valuable where general-purpose datasets cannot provide the domain-specific priors a task requires, and where manual annotation is expensive, imprecise, or infeasible. In this article we argue that the central question for specialized vision systems is not how to generate more data, but which data to generate. We therefore discuss curated synthetic data, whose scene content, appearance variations, sensing characteristics, and annotations are deliberately designed around a given task. We examine three complementary curation paradigms. Procedural rendering offers explicit…

---

### [EgoAlign: Bridging the Human-Humanoid Gap for Long-Range Loco-Manipulation](https://arxiv.org/abs/2609.38046v2)

- **arXiv**: `2609.38046v2`  |  **提交日期**: 2026-09-29
- **作者**: Yiming Jiang, Jin Chen, Chongyang Xu, Yilun Chen, Aimin Hao, Yisheng He

Egocentric human demonstrations offer an accessible source of task experience, but differences in body scale and controller response, together with missing robot states, limit their value as humanoid training supervision. We present EgoAlign, a data-construction framework that converts these demonstrations into action and state supervision compatible with a general-purpose, continuous whole-body controller, without collecting physical-robot demonstrations. Using the target-robot model and simulator, EgoAlign guides demonstration collection through execution feedback. It preserves locomotion…

---

### [RoXDrive: Closed-Loop Reinforcement Learning for End-to-End Autonomous Driving via Action-Faithful Rollouts](https://arxiv.org/abs/2609.36851v2)

- **arXiv**: `2609.36851v2`  |  **提交日期**: 2026-09-29
- **作者**: Hongbin Lin, Chaoda Zheng, Yiming Yang, Xiangyu Li, Shijia Chen, Jinhao Deng et al.

End-to-end autonomous driving policies are commonly trained via imitation learning on logged demonstrations without observing the consequences of their own actions, leading to causal confusion in closed-loop real-world deployment. To address this issue, reinforcement learning (RL) post-training offers a promising alternative by leveraging world models as interactive training environments to enable future scene generation for policy improvement. Nevertheless, existing approaches either rely on reconstruction-based simulators, offering limited counterfactual interaction, or adopt synthetic…

---

## 📅 2026-09-30

### [Counterfactual Video Generation Enables Scalable Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.38172v1)

- **arXiv**: `2609.38172v1`  |  **提交日期**: 2026-09-29
- **作者**: Zihan Wang, Zhen Wu, Pieter Abbeel, Rocky Duan, Jitendra Malik, Carmelo Sferrazza et al.

Teaching humanoids loco-manipulation skills, such as carrying diverse objects, via visual imitation is a promising path toward generalist robots. However, collecting diverse, high-quality interaction videos, such as clips that clearly show a person's full body and unoccluded interactions with objects, poses a practical barrier to scaling this approach. We propose PRISM, a real-to-sim-to-real framework that overcomes this limitation by amplifying a handful of real videos into a large, diverse training set. PRISM first generates hundreds of diverse "counterfactual" human-object interaction…

---

### [CrossBFM: Distilling a Shared Latent Behavior Space Across Humanoid Embodiments](https://arxiv.org/abs/2609.38087v1)

- **arXiv**: `2609.38087v1`  |  **提交日期**: 2026-09-29
- **作者**: Tan-Dzung Do, Tuan Dat Phuong, Nico Bohlinger, Cuc T. Trinh, Siwei Ju, Vien Anh Ngo et al.

Behavior Foundation Models (BFMs) give humanoids a promptable policy over a latent behavior space, enabling one single vector to represent a motion to imitate, a pose to reach, or a reward to maximize. Forward-Backward representations successfully produce such spaces, but at the cost of hundreds of GPU-hours for a single robot. Moreover, when the training process is repeated for a second robot, it produces a second space unrelated to the first, resulting in embodiment-specific latents that do not unify or transfer. We address these problems with CrossBFM, treating the latent space as the…

---

### [EgoAlign: Bridging the Human-Humanoid Gap for Long-Range Loco-Manipulation](https://arxiv.org/abs/2609.38046v1)

- **arXiv**: `2609.38046v1`  |  **提交日期**: 2026-09-29
- **作者**: Yiming Jiang, Chen Jin, Chongyang Xu, Yilun Chen, Aimin Hao, Yisheng He

Egocentric human demonstrations offer an accessible source of task experience, but differences in body scale and controller response, together with missing robot states, limit their value as humanoid training supervision. We present EgoAlign, a data-construction framework that converts these demonstrations into action and state supervision compatible with a general-purpose, continuous whole-body controller, without collecting physical-robot demonstrations. Using the target-robot model and simulator, EgoAlign guides demonstration collection through execution feedback. It preserves locomotion…

---

### [Exemplar2VQA: A Scalable Exemplar-Driven Visual Question Answering Generation Framework via Multi-Agent Coding](https://arxiv.org/abs/2609.37655v1)

- **arXiv**: `2609.37655v1`  |  **提交日期**: 2026-09-29
- **作者**: Jiayu Ying, Qijian Tian, Ruijie Xu, Xinnan Zhu, Daoguo Dong, Jiachen Xu et al.

Advancing spatial intelligence in Multimodal Large Language Models (MLLMs) is bottlenecked by the scarcity of complex, scalable 3D question-answer (QA) data. While manual annotation is labor-intensive, directly utilizing LLMs to synthesize these QA pairs often fails due to their inherent deficiencies in spatial and geometric computation. We introduce Exemplar2VQA, a scalable exemplar-driven visual question answering generation framework that rapidly synthesizes large-scale spatial QA pairs in simulated environments via multi-agent coding. By equipping collaborative agents with a meticulously…

---

### [Credit-Guided Policy Improvement for Test-time Adaptive Vision-Language Navigation](https://arxiv.org/abs/2609.37591v1)

- **arXiv**: `2609.37591v1`  |  **提交日期**: 2026-09-29
- **作者**: Yang Li, Sijia Zhang, Yihan Li, Aming WU, Zihao Zhang, Ziju Han et al.

Test-time adaptation for vision-language navigation (TTA-VLN) enables pretrained policies to adapt online to unseen environments using only test-time observations and interaction history. However, distribution shifts can distort local action preferences and lead to off-course decisions. Existing methods rely on predictive uncertainty, trajectory-level feedback, or accumulated adaptation experience to correct such deviations. These signals, however, do not directly reveal whether an executed action supports instruction-guided progress toward the goal. Moreover, a plausible corrective signal…

---

### [RoboFin3D: A Sim-to-Real Platform for Robotic Surface Finishing](https://arxiv.org/abs/2609.37560v1)

- **arXiv**: `2609.37560v1`  |  **提交日期**: 2026-09-29
- **作者**: Haowei Wen, Shangtao Li, Vaibhav Sanjay, Philip Huang, Jiaoyang Li, Changliu Liu

Grinding and sanding are fundamental processes in industrial robotic surface finishing. However, physical trials are expensive and consume workpieces, making reproducible experiments difficult. We present RoboFin3D, a sim-to-real platform built on Isaac Sim and the Newton physics engine, that provides physics-based grinding and sanding simulation for cheap and repeatable robotic surface finishing experiments. RoboFin3D utilizes a signed distance field (SDF) to model the changing geometry of the workpiece, enabling contact computation, live updates and rendering without an intermediate mesh.…

---

### [The Domain Is a Residue: Adapting Self-Supervised Features, Not Generators](https://arxiv.org/abs/2609.37330v1)

- **arXiv**: `2609.37330v1`  |  **提交日期**: 2026-09-29
- **作者**: Thomas Deixelberger, Markus Steinberger

Clearing fog, rain or snow from footage, or turning renders into photographs, must remove the source domain and keep the scene. Unpaired translators carry it through because their generator sees the source appearance (pixels, a near-invertible latent or a control map) and keeps it. A DINO feature map fixes what is in the scene and carries weather, lighting and rendering style as a residue of 13 to 14% of the feature norm. We propose the Representation Feature Adapter (RFA), a 2.9M-parameter network that moves this residue. We train only the adapter and its discriminators; the encoder and a…

---

### [Differentiating Bisimulation Metrics: A Framework for Parametric Markov Chain Fitting via Bicausal Optimal Transport](https://arxiv.org/abs/2609.37239v1)

- **arXiv**: `2609.37239v1`  |  **提交日期**: 2026-09-29
- **作者**: Sergio Calo, Amy Zhang, Javier Segovia-Aguas, Anders Jonsson

Many problems in sequential decision-making, such as imitation learning from observations, state-space compression, world-model learning, and sim-to-real transfer, can be reduced to learning a model such that a notion of distance with respect to the target process is minimized. We consider this general framework and consider the bisimulation metric, equivalently Bicausal Optimal Transport (BOT), as the notion of distance to minimize. We show that BOT, since it can be formulated as a linear program (LP), is differentiable with respect to the model dynamics. We then derive an exact closed-form…

---

### [All You Need Is Low Fidelity: Zero-Shot Sim-to-Real of Learned Robotic Fish Control](https://arxiv.org/abs/2609.36993v1)

- **arXiv**: `2609.36993v1`  |  **提交日期**: 2026-09-29
- **作者**: Liam Maloney, Simon Ramchandani, Mike Y. Michelis, Ronan Hinchet, Robert K. Katzschmann

Complex tasks for underwater robots remain limited by the capabilities of their controllers. Learning a better one for a soft, underactuated robotic fish trades simulator cost against fidelity. We show that an intentionally low-fidelity simulator is enough: a stateless, quasi-steady fluid model with no wake and no added-mass history suffices to learn a \emph{general}, closed-loop controller that transfers to hardware without tuning. Our platform is a soft, single-motor, tendon-driven fish whose policy observes only what the hardware can measure. A staged pipeline grounds the simulator in two…

---

### [VidAct: Learning Manipulation from In-the-Wild Videos with Object-Centric 3D Awareness](https://arxiv.org/abs/2609.36870v1)

- **arXiv**: `2609.36870v1`  |  **提交日期**: 2026-09-29
- **作者**: Hang Li, Mingxin Zhang, Zihan Wu, Yang Tian, Dong Chen, Fengyi Shen et al.

Video demonstrations offer a scalable alternative to costly robot data for learning manipulation, yet existing reconstruction-based approaches often rely on constrained camera viewpoints or human-to-robot retargeting, while the reconstructed trajectories are difficult to adapt to new objects configurations without distorting the trajectory shape. Another key limitation is that the resulting policies often lack precise object-level 3D geometry awareness, limiting object grounding and object shape awareness critical for precise manipulation. To bridge these gaps, we propose VidAct, an efficient…

---

### [RoXDrive: Closed-Loop Reinforcement Learning for End-to-End Autonomous Driving via Action-Faithful Rollouts](https://arxiv.org/abs/2609.36851v1)

- **arXiv**: `2609.36851v1`  |  **提交日期**: 2026-09-29
- **作者**: Hongbin Lin, Chaoda Zheng, Yiming Yang, Xiangyu Li, Shijia Chen, Jinhao Deng et al.

End-to-end autonomous driving policies are commonly trained via imitation learning on logged demonstrations without observing the consequences of their own actions, leading to causal confusion in closed-loop real-world deployment. To address this issue, reinforcement learning (RL) post-training offers a promising alternative by leveraging world models as interactive training environments to enable future scene generation for policy improvement. Nevertheless, existing approaches either rely on reconstruction-based simulators, offering limited counterfactual interaction, or adopt synthetic…

---

### [EquivDP3: A SIM(3)-Invariant Point-Cloud Encoder for Data-Efficient Humanoid Loco-Manipulation](https://arxiv.org/abs/2609.36575v1)

- **arXiv**: `2609.36575v1`  |  **提交日期**: 2026-09-29
- **作者**: Abu Hanif Muhammad Syarubany, Chang D. Yoo

Visuomotor policies for humanoid loco-manipulation must generalize across object poses and lighting from only a handful of demonstrations. 3D Diffusion Policy (DP3) conditions a diffusion-based action generator on point-cloud features, but its PointNet-style encoder has no built-in equivariance to the rotations, translations, and scalings (SIM(3)) that manipulation tasks respect. EquiBot closed this gap for wheeled manipulators with a SIM(3)-equivariant Vector Neuron Network (VNN) encoder. We extend this to a substantially more complex embodiment, the 43-joint Unitree G1 humanoid, and propose…

---

### [DQ-MPCC: Dual-Quaternion MPCC for Quadrotor Racing](https://arxiv.org/abs/2609.36482v1)

- **arXiv**: `2609.36482v1`  |  **提交日期**: 2026-09-29
- **作者**: Bryan S. Guevara, Luis F. Recalde, Guanrui Li, Tiago Nascimento

Quadrotor racing demands aggressive attitude and progress control while passing through every gate, and conventional quadrotor MPCC formulations state the prediction model in inertial coordinates and the attitude error in the body frame. We present a Dual-Quaternion Model Predictive Contouring Control (DQ-MPCC) for quadrotor racing in which the pose is a unit dual quaternion and the contouring errors are projected onto the tangent space of the dual quaternion manifold, expressed in the desired body frame: the same rigid-body dynamics as the conventional model, in unified pose-twist…

---

### [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](https://arxiv.org/abs/2609.36171v1)

- **arXiv**: `2609.36171v1`  |  **提交日期**: 2026-09-28
- **作者**: He Zhu, Lusen Zhao, Kwan Man Cheng, Su Li, Katerina Fragkiadaki

Large-scale demonstrations have driven unprecedented progress in robot learning, yet collecting robot data through teleoperation is expensive and difficult to scale to diverse environments and long-horizon tasks. Simulation offers a scalable alternative, but existing data-generation pipelines often rely on open-loop controllers, scripted skill sequences, or task-specific programs. We introduce SkillWeaver, an agentic framework that autonomously generates robot experience by exploring over Neural Interaction Skills (NIS): reusable, parameterized, closed-loop policies that expose learned…

---

### [Scouting the Dynamics Gap: Test-Time Policy Adaptation via Action-Outcome Feedback](https://arxiv.org/abs/2609.36107v1)

- **arXiv**: `2609.36107v1`  |  **提交日期**: 2026-09-28
- **作者**: Yishu Li, Liyuan Geng, Xinyi Mao, Amber Li, David Held

While pretrained robotic policies exhibit impressive capabilities in controlled environments, unobserved physical properties and dynamics require these policies to rapidly adapt during deployment. Existing test-time adaptation methods typically rely on sparse scalar rewards, failing to exploit the rich geometric and dynamic feedback from the environment during physical interaction. To address this challenge, we propose SCOUT, a dynamics-aware meta-learning framework that enables manipulation policies to rapidly adapt by continuously revising their internal beliefs about environment dynamics.…

---

### [F4R: Failure-Driven Recognition, Reconstruction, Refinement, and Redeployment for Continual Robot Self-Improvement](https://arxiv.org/abs/2609.35575v2)

- **arXiv**: `2609.35575v2`  |  **提交日期**: 2026-09-28
- **作者**: Zhuoyuan Yu, Jiacheng Wang, Tianle Liu, Yihua Ren, Peng Yu, Chen Bai et al.

The real-world performance of current vision-language-action models is fundamentally constrained by the limited coverage of expert demonstrations and their insufficient understanding of physical interactions. A common remedy is to collect additional real-world demonstrations of newly encountered failures. However, this process is costly, inefficient, potentially unsafe, and difficult to scale. To address this challenge, we propose Failure for Rising (F4R), a failure-driven real-to-sim-to-real closed-loop learning framework that converts real-world failures into targeted policy improvement.…

---

## 📅 2026-09-29

### [X-Reset: Scaling Object-Centric Reinforcement Learning via Cross-Embodiment Resets](https://arxiv.org/abs/2609.35715v1)

- **arXiv**: `2609.35715v1`  |  **提交日期**: 2026-09-28
- **作者**: Prithwish Dan, Chenyang Ma, Wei Zhan

Reinforcement learning (RL) in simulation can train dexterous manipulation policies without robot demonstrations, but training a single generalist policy with task-agnostic rewards faces a severe exploration problem: approaching, grasping, and reorienting diverse objects with many degrees of freedom is difficult to discover from scratch. Prior works make exploration tractable with high-quality robot demonstrations, per-task reward shaping, or by restricting policies to narrow modes of behavior. We propose X-Reset, a framework that instead resolves exploration with human hand-object…

---

### [F4R: Failure-Driven Recognition, Reconstruction, Refinement, and Redeployment for Continual Robot Self-Improvement](https://arxiv.org/abs/2609.35575v1)

- **arXiv**: `2609.35575v1`  |  **提交日期**: 2026-09-28
- **作者**: Zhuoyuan Yu, Jiacheng Wang, Tianle Liu, Yihua Ren, Peng Yu, Chen Bai et al.

The real-world performance of current vision-language-action models is fundamentally constrained by the limited coverage of expert demonstrations and their insufficient understanding of physical interactions. A common remedy is to collect additional real-world demonstrations of newly encountered failures. However, this process is costly, inefficient, potentially unsafe, and difficult to scale. To address this challenge, we propose Failure for Rising (F4R), a failure-driven real-to-sim-to-real closed-loop learning framework that converts real-world failures into targeted policy improvement.…

---

### [DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library](https://arxiv.org/abs/2609.35318v1)

- **arXiv**: `2609.35318v1`  |  **提交日期**: 2026-09-28
- **作者**: Youhui Wang, Yunzhu Li, Li Fei-Fei, Jiajun Wu, Huang Huang

Human videos offer a scalable source of demonstrations for dexterous robot manipulation. However, existing human-to-simulation-to-robot (Human2Sim2Robot) pipelines rely on predefined procedures that struggle to accommodate diverse object properties and interactions, particularly those involving articulated and deformable objects. We introduce DexAgent, an agentic Human2Sim2Robot framework that converts a single egocentric human video and a task prompt into physically grounded robot trajectories for policy training. It operates through four stages: semantic understanding of human videos,…

---

### [Estimate, Don't Imitate: Reusing Differentiable State-Based Policies for Visuomotor Control](https://arxiv.org/abs/2609.34018v1)

- **arXiv**: `2609.34018v1`  |  **提交日期**: 2026-09-27
- **作者**: Denis Shcherba, Adrian Abel, Eckart Cobo-Briesewitz, Wojciech Samek, Marc Toussaint

Simulation-trained manipulation policies can exploit privileged state information to learn effective contact-rich behaviours, but deployment requires acting from partial observations such as noisy camera images. A common solution is teacher-student distillation, in which a visuomotor policy is trained to reproduce the actions of the privileged expert. This requires the student to jointly infer the task-relevant state and relearn the expert's action mapping that is already available. An alternative is to reuse the state-based expert and learn only a perceptual interface that reconstructs its…

---

### [Test-Time Spatial Reasoning for Robot Manipulation Using Generative Real-to-Sim](https://arxiv.org/abs/2609.33982v1)

- **arXiv**: `2609.33982v1`  |  **提交日期**: 2026-09-27
- **作者**: Ivan Kapelyukh, Yafei Hu, Ran Gong, Brandon May, Tushar Kusnur, Laura Herlant et al.

Spatial reasoning is fundamental to general robot intelligence, as it enables robots to complete long-horizon tasks involving multi-object interaction. We introduce Simify, a training-free, test-time framework that performs explicit spatial reasoning via massively parallel physics simulation. From a single RGB-D image of a scene, Simify reconstructs simulation-ready assets leveraging 3D generative models and vision-language models. Then given a task specified by a reward function (e.g., build the tallest tower), Simify launches thousands of parallel rollouts in simulation and performs an…

---

### [SV2V-RSim: A Comprehensive Benchmark for Self-Selective V2V Cooperative Perception with Near-Realistic Data](https://arxiv.org/abs/2609.32863v1)

- **arXiv**: `2609.32863v1`  |  **提交日期**: 2026-09-26
- **作者**: Yulu Wu, Chao Wei, Jujun Cheng, Zhangkai Ni, Haowen Wang, Dengyang Suo et al.

Vehicle-to-Vehicle (V2V) cooperative perception enhances autonomous driving by enabling vehicles to share information beyond their direct line of sight. However, existing V2V datasets are limited by a small number of participating agents, static collaborator selection strategies, and a significant domain gap between simulated and real-world environments. To overcome these challenges, we introduce SV2V-RSim, a large-scale, multi-modal, near-realistic simulation dataset engineered to elevate agent diversity and realism. Additionally, we present the Select Vehicles Adaptively (SVA) module, which…

---

### [Uncertainty-Aware Selection of Online Algorithms with Simulator Ensembles](https://arxiv.org/abs/2609.32170v1)

- **arXiv**: `2609.32170v1`  |  **提交日期**: 2026-09-26
- **作者**: Yongyi Guo, Zifan Xu, Ziping Xu, Kelly W. Zhang

The performance of online reinforcement learning depends critically on design choices, especially those that affect exploration. These choices are often selected by fitting a simulator to offline data, evaluating candidate algorithms in that simulator, and deploying the best-performing one. The simplest Plug-In selection rule simply selects the best performing algorithm on the fitted simulator, making evaluations unreliable when the offline data used to fit the simulator are limited. We investigate Uncertainty-Aware selection, which forms an ensemble of simulators---for example, obtained by…

---

## 📅 2026-09-16

### [LCAP: Population-Informed Latent Chip Adaptation from Few Output Probes for Photonic Neural Networks](https://arxiv.org/abs/2609.16823v1)

- **arXiv**: `2609.16823v1`  |  **提交日期**: 2026-09-15
- **作者**: Tianyu Gao, Guantian Zheng

Photonic neural networks (PNNs) offer efficient analog inference, but parameters optimized under ideal device models can degrade after fabrication, creating a persistent simulation-to-hardware (sim-to-real) gap. When many identically designed chips are deployed, calibrating each device from scratch compounds this cost. We propose Latent Chip Adaptation from Probes (LCAP), a population-informed framework that decomposes hardware adaptation into a transferable population correction and probe-inferred latent personalization. LCAP first learns a shared correction from 80 historical chips, then…

---

### [WholeBodyWAM: Generalizing Pre-trained World-Action Priors to Humanoid Loco-Manipulation via WBC-Grounded Coordination](https://arxiv.org/abs/2609.16644v1)

- **arXiv**: `2609.16644v1`  |  **提交日期**: 2026-09-15
- **作者**: Zhuo Li, Yiming Yao, Jim Tan, Mengjie Jing, Zhipeng Dong, Fei Chen

World Action Models (WAMs) offer a promising approach to general-purpose robot manipulation by jointly modeling visual dynamics and actions. However, most WAM studies focus on tabletop or arm-centric manipulation, while humanoid loco-manipulation remains less explored. To address this gap, we introduce WholeBodyWAM, which jointly predicts future visual dynamics, manipulation actions, and whole-body control intents for generalizable humanoid loco-manipulation. It preserves pre-trained world-action priors while grounding heterogeneous whole-body controller (WBC) semantics and coordinating…

---

### [Policy Gradient over History-Dependent Policy Classes for LQR with Domain Randomization](https://arxiv.org/abs/2609.16300v1)

- **arXiv**: `2609.16300v1`  |  **提交日期**: 2026-09-14
- **作者**: Tesshu Fujinami, Bruce D. Lee, Anastasios Tsiamis, Nikolai Matni, George J. Pappas

Domain Randomization (DR) has been widely used to overcome the sim-to-real gap by training a controller on a distribution of simulated environments via reinforcement learning. While DR can achieve robust performance simply using controllers synthesized via policy gradient (PG) methods, the optimization landscape is not well understood, even in the case of linear quadratic regulator (LQR) objectives. To this end, we first study PG of domain randomized LQR over history-dependent policy classes, such as finite impulse response controllers, as they can extend the possibilities of simultaneous…

---

### [X-WBC: A Cross-Embodiment Foundation Model for Humanoid Whole-Body Control](https://arxiv.org/abs/2609.15213v1)

- **arXiv**: `2609.15213v1`  |  **提交日期**: 2026-09-14
- **作者**: Juntong Zhang, Chun Gu, Li Zhang

Scaling humanoid whole-body control toward general-purpose deployment requires large human motion corpora and training experience shared across robot bodies. Existing methods usually train one policy per robot, leaving motion experience isolated across embodiments. We introduce X-WBC, a cross-embodiment foundation framework that separates relatively shared human motion semantics from embodiment-specific physical execution. Human-centered command tokens align full human motion, robot reference motion, and sparse VR observations. A causal Transformer learns reusable temporal structure from…

---

## 📅 2026-09-11

### [Quantifying the Reality Gap for RL-Based UAV Placement at mmWave and Sub-THz](https://arxiv.org/abs/2609.11121v1)

- **arXiv**: `2609.11121v1`  |  **提交日期**: 2026-09-10
- **作者**: Abdullateef Almohamad, Mostafa Ibrahim, Sabit Ekin, Khalid Qaraqe

Reinforcement learning (RL) policies for unmanned aerial vehicle (UAV) placement in mmWave and sub-terahertz networks are typically trained on simplified analytical channels. We quantify the resulting sim-to-real gap on a real urban map of Doha, Qatar, at carriers {28, 140, 183, 300} GHz and altitudes {50, 75, 100, 125} m, evaluating three channel pipelines: an analytical model (FSPL + atmospheric absorption + cuboid LoS), full Monte-Carlo ray tracing in Sionna RT with ITU-R P.676-13 absorption, and a deterministic-LoS hybrid that reuses Sionna's mesh under a closed-form path-gain expression.…

---

## 📅 2026-09-10

### [ViBe: Visual Behavior Adaptation for Perceptive Humanoid Whole-Body Control](https://arxiv.org/abs/2609.09918v1)

- **arXiv**: `2609.09918v1`  |  **提交日期**: 2026-09-09
- **作者**: Lokesh Krishna, Sarvesh Venkatesan, An Zhang, Quan Nguyen

Motion tracking provides a scalable recipe for humanoid whole-body control. By design, the resulting trackers lack exteroceptive feedback hence reacting to the environment remains the responsibility of a higher-level planner. Existing perceptive controllers train geometry-only encoders from scratch, trading semantics for sim-to-real ease, and typically rely on teacher-student distillation for a task of interest. We present ViBe, a post-training framework for adapting motion trackers to perceptive control tasks. We leverage pre-trained visual encoders with a multi-query extractor module to…

---

### [Dex-X: Learning Visual-Tactile Dexterous Manipulation From Human Videos with Simulated Interaction](https://arxiv.org/abs/2609.07747v2)

- **arXiv**: `2609.07747v2`  |  **提交日期**: 2026-09-07
- **作者**: Ruoqu Chen, Feixiang Ruan, Liu Cao, Zihao Wang, Botian Xu, Shiqin Tong et al.

Human videos are an abundant source of dexterous manipulation behaviors, but they lack tactile information that is crucial for contact-rich interaction. This raises a fundamental question: can robots learn deployable visual-tactile dexterous manipulation policies from human video demonstrations without robot-side data collection? We present DEX-X, a framework for learning visual-tactile dexterous manipulation from human videos through simulation. Our key insight is that simulation can serve as a tactile completion engine. Given monocular human demonstrations, DEX-X reconstructs hand-object…

---

## 📅 2026-09-09

### [Ostrich: Taking Large Strides Through Stiff Contact in Differentiable Dynamics](https://arxiv.org/abs/2609.08800v1)

- **arXiv**: `2609.08800v1`  |  **提交日期**: 2026-09-08
- **作者**: Aleš Kučera, Karel Zimmermann

Three properties determine whether a differentiable simulator can drive gradient-based optimization through contact: simulation accuracy, gradient reliability, and per-iteration cost. Tape-based engines such as MJX and Newton Semi-Implicit require timesteps small enough to keep contacts numerically tractable, and their backpropagation memory grows linearly with the number of timesteps T. Surrogate models bound memory by approximating contact away, but the resulting gradients lose the geometry the optimization depends on. We present Ostrich, a GPU-accelerated rigid-body simulator that resolves…

---

### [RoboCousin: Build Your Own Simulation Playground for Robust Bimanual Robotic Manipulation](https://arxiv.org/abs/2609.08339v1)

- **arXiv**: `2609.08339v1`  |  **提交日期**: 2026-09-08
- **作者**: Jingxuan Zhu, Jingyi Li, LiangLiang Chen, Zhiyuan Jing, Jidong Zhang, Hongming Li

Bimanual manipulation policies require large and diverse training datasets, yet collecting demonstrations on physical robots is expensive and difficult to scale. Simulation can generate data efficiently, but existing pipelines typically operate within closed asset libraries and predefined scenes: adding a newly observed object or environment still requires substantial effort to reconstruct geometry, specify physical and semantic properties, annotate interactions, and integrate the result into executable tasks. We present RoboCousin, an extensible simulation-based data-generation platform that…

---

### [FPicker: Topology-Guided Evolution for Filament Tracing in Low-SNR Microscopy](https://arxiv.org/abs/2609.08305v1)

- **arXiv**: `2609.08305v1`  |  **提交日期**: 2026-09-08
- **作者**: Tingyin Zhao, Mingtao Huang, Yuan Shen

Automating filament tracing in Cryo-Electron Microscopy (Cryo-EM) is essential for 3D helical reconstruction but challenged by intersecting topologies and extremely low Signal-to-Noise Ratios ($\text{SNR} = σ_s^2/σ_n^2$ < 0.1 or -10 dB). Existing paradigms fail: pixel-wise segmenters suffer from severe topological fracturing, box-based detectors face ghost center drift, sequential trackers derail due to error accumulation, and traditional active contours collapse under artificial closed-curve constraints. To resolve these bottlenecks, we present FPicker, the first topology-guided framework…

---

### [Dex-X: Learning Visual-Tactile Dexterous Manipulation From Human Videos with Simulated Interaction](https://arxiv.org/abs/2609.07747v1)

- **arXiv**: `2609.07747v1`  |  **提交日期**: 2026-09-07
- **作者**: Ruoqu Chen, Feixiang Ruan, Liu Cao, Zihao Wang, Botian Xu, Shiqin Tong et al.

Human videos are an abundant source of dexterous manipulation behaviors, but they lack tactile information that is crucial for contact-rich interaction. This raises a fundamental question: can robots learn deployable visual-tactile dexterous manipulation policies from human video demonstrations without robot-side data collection? We present DEX-X, a framework for learning visual-tactile dexterous manipulation from human videos through simulation. Our key insight is that simulation can serve as a tactile completion engine. Given monocular human demonstrations, DEX-X reconstructs hand-object…

---

### [Solution for UCF UrbanTwin V2X-Real Track: Sim-to-Real Urban LiDAR 3D Object Detection](https://arxiv.org/abs/2609.07608v1)

- **arXiv**: `2609.07608v1`  |  **提交日期**: 2026-09-07
- **作者**: Pu Luo, Cong Xu, Yumei Li, Kexin Zhang, Licheng Jiao, Wenping Ma et al.

Bridging the simulation-to-reality gap in roadside LiDAR requires addressing several coupled discrepancies, including scene geometry, sampling density, return patterns, and pedestrian scale. This report presents a multi-source collaborative training and class-aware fusion framework for Sim2Real 3D detection. The method organizes digital-twin scans, diffusion-redrawn scans, density-stabilized scans, and pedestrian morphology-aligned samples into a unified training pool with complementary roles. Within a common DSVT detection formulation, source-specialized expert branches preserve those roles…

---

### [Solution for UCF UrbanTwin LUMPI Track: Sim-to-Real Urban LiDAR 3D Object Detection](https://arxiv.org/abs/2609.07590v1)

- **arXiv**: `2609.07590v1`  |  **提交日期**: 2026-09-07
- **作者**: Pu Luo, Cong Xu, Yumei Li, Kexin Zhang, Licheng Jiao, Wenping Ma et al.

We present our solution to the LUMPI track of the UCF UrbanTwin Sim2Real LiDAR Challenge at the 6th DriveX Workshop, ECCV 2026. The detector must be trained only on synthetic data and is evaluated on 50 held-out real LiDAR frames; a separate 50-frame synthetic submission is evaluated for point-cloud realism. Our method addresses the Sim2Real gap at three levels. First, we align synthetic scans to the 50k-point test density and build a 30k-record training pool using UT-LUMPI geometry, RangeLDM-based sampling diversification, rare-class copy-paste, and pedestrian-oriented augmentation. Second,…

---

### [Zero-Shot Sim-to-Real Contact-Rich Assembly via Proprioception-Anchored Cross-Modal Pretraining](https://arxiv.org/abs/2609.07534v1)

- **arXiv**: `2609.07534v1`  |  **提交日期**: 2026-09-07
- **作者**: Yuhan Wang, Yurou Chen, Hongye Jiang, Wenzhao Lian

Contact-rich assembly remains challenging because it requires submillimeter spatial accuracy and reliable interpretation of forces during sustained contact. Although simulation-based reinforcement learning offers a scalable training paradigm, discrepancies in visual observations, contact dynamics, and force/torque (F/T) measurements often limit policy transfer. We observe that proprioception is comparatively consistent across domains because calibrated joint positions and consistently computed joint velocities align closely between simulation and hardware. Based on this observation, we…

---

### [WM-Craftnet: World Synesthesia Model for Generalizable and Robust Dexterous In-Hand Manipulation](https://arxiv.org/abs/2609.07002v1)

- **arXiv**: `2609.07002v1`  |  **提交日期**: 2026-09-07
- **作者**: Jie Yin, Zeyuan Zhao, Xiaojing Tan, Yang Liu, Chiyu Wang, Xinyang Gu

Generalizable and robust dexterous in-hand manipulation requires a policy to infer object pose, geometry, contact, and potential slip from partial and noisy observations. Although recent tactile and visuotactile RL methods achieve strong in-hand rotation in controlled settings, their robustness often degrades under pose shifts, force disturbances, and object variation. We propose WM-Craftnet, a world-model-conditioned framework that learns compact action-conditioned latent dynamics from proprioception, depth, tactile sensing, and actions, supervised by multimodal reconstruction and reward…

---

### [SkillX: Unified Multi-Skill Policy Learning for Humanoid Soccer](https://arxiv.org/abs/2609.06718v1)

- **arXiv**: `2609.06718v1`  |  **提交日期**: 2026-09-06
- **作者**: Zhangchen Ye, Enxuan Ruan, Yifei Bao, Runhan Huang, Jiankun Yang, Jiakang Jin et al.

Humanoid soccer is a challenging testbed for dynamic whole-body control, requiring robots to coordinate balance, locomotion, object interaction, and skill switching over long horizons. Existing humanoid sports methods often rely on task-specific multi-stage pipelines, making it difficult to jointly learn and compose multiple object-interactive skills within a single deployable policy. To address this, we present SkillX, a unified reinforcement learning framework that learns and composes multiple atomic soccer skills through a single command-conditioned policy. SkillX integrates three core…

---

## 📅 2026-09-04

### [A Low-Cost, Open Platform for End-to-End Autonomous Driving on a Miniature Ackermann Vehicle](https://arxiv.org/abs/2609.04147v1)

- **arXiv**: `2609.04147v1`  |  **提交日期**: 2026-09-03
- **作者**: Gustavo Claudio Karl Couto, Eric Aislan Antonelo, Gabriel George Zipperer

This paper presents a low-cost, open experimental platform for research in end-to-end autonomous driving with miniature Ackermann vehicles. The platform combines a physical vehicle, a printed urban track, data collection tools, trajectory registration, and a Webots digital twin, enabling controlled experiments that connect simulation-based autonomous-driving methods to real-world execution. As a first baseline, we implement command-conditioned behavior cloning, in which a neural policy receives an on-board camera image and a high-level navigation command and outputs steering and speed. The…

---

### [Long-Horizon Consistent and Interaction-Aware World Models for Multi-Style End-to-End Driving](https://arxiv.org/abs/2609.03225v1)

- **arXiv**: `2609.03225v1`  |  **提交日期**: 2026-09-03
- **作者**: Yuxuan Han, Kunyuan Wu, Liyunong Yang, Zilu Wang, Cansen Jiang, Yi Xiao et al.

End-to-end autonomous driving has increasingly adopted world model-based reinforcement learning frameworks to improve learning efficiency through \textit{imagined rollouts}. However, existing world models suffer from three key limitations: temporal inconsistency in long-horizon imagined rollouts, inadequate modeling of ego-environment interactions, and limited adaptability to diverse driving styles. To address these challenges, we propose \textit{StyleDrive}, a world-model-based learning framework that jointly enforces long-horizon consistency, explicitly disentangles interactive traffic…

---

### [One Demonstration, Many Objects: Generalizing Manipulation via Local Contact Geometry](https://arxiv.org/abs/2609.01938v2)

- **arXiv**: `2609.01938v2`  |  **提交日期**: 2026-09-01
- **作者**: Satvik Sharma, Samrat Sahoo, Huang Huang, Fei-Fei Li, Jiajun Wu, Dorsa Sadigh et al.

Dexterous manipulation with multi-fingered robot hands promises human-level dexterity, but collecting large-scale dexterous robot hand data remains difficult. Learning from human demonstrations has emerged as a scalable alternative to robot teleoperation, providing strong priors on object interaction and contact strategies. Recent sim-to-real RL methods incorporate such priors, but often (i) omit rewards that explicitly incentivize precise contact, yielding weak real-world performance, and/or (ii) generalize poorly to unseen object instances. We propose DemoMimic (Dexterous Motion Mimic), a…

---

## 📅 2026-09-03

### [One Demonstration, Many Objects: Generalizing Manipulation via Local Contact Geometry](https://arxiv.org/abs/2609.01938v1)

- **arXiv**: `2609.01938v1`  |  **提交日期**: 2026-09-01
- **作者**: Satvik Sharma, Samrat Sahoo, Huang Huang, Fei-Fei Li Jiajun Wu, Dorsa Sadigh, Jeannette Bohg

Dexterous manipulation with multi-fingered robot hands promises human-level dexterity, but collecting large-scale dexterous robot hand data remains difficult. Learning from human demonstrations has emerged as a scalable alternative to robot teleoperation, providing strong priors on object interaction and contact strategies. Recent sim-to-real RL methods incorporate such priors, but often (i) omit rewards that explicitly incentivize precise contact, yielding weak real-world performance, and/or (ii) generalize poorly to unseen object instances. We propose DemoMimic (Dexterous Motion Mimic), a…

---

### [Sim2Signal: Sim-to-Real Benchmarks for Traffic Signal Control](https://arxiv.org/abs/2609.01676v1)

- **arXiv**: `2609.01676v1`  |  **提交日期**: 2026-09-01
- **作者**: Ferdous Al Rafi, Susrik Mukherjee, Latika Liladhar Dekate, Jennifer Yawa Lavoe, Huaiyuan Yao, Shlok Mohanty et al.

Reinforcement learning achieves strong traffic signal control performance in simulation, yet policies trained in simulators often fail once deployed in the real world, a failure known as the Sim-to-Real gap. When RL is applied to traffic signal control, this gap arises from several sources: sensing, action execution, traffic dynamics, and the control objective. Their relative impact and the reliability of existing Sim-to-Real mitigation methods remain insufficiently understood, and the field lacks a standard benchmark for systematically measuring the gap and evaluating mitigation methods. We…

---

## 📅 2026-09-02

### [Provably Safe Sim-to-Real Transfer](https://arxiv.org/abs/2609.01418v1)

- **arXiv**: `2609.01418v1`  |  **提交日期**: 2026-09-01
- **作者**: Tingting Ni, Maryam Kamgarpour

To mitigate the sample complexity of real-world reinforcement learning (RL), a common practice is to first train a policy in a simulator, where samples are cheap, and then deploy the learned policy in the real world with the hope that it generalizes effectively. Such direct sim-to-real transfer is not guaranteed to succeed: simulator-trained policies can be suboptimal in the real world due to sim-to-real mismatch. Correcting this mismatch requires collecting data from the real system, but in many applications, such as robotics and healthcare, this data-collection process is itself subject to…

---

### [Non-Prehensile Throwing: A Reinforcement Learning Perspective](https://arxiv.org/abs/2609.00771v1)

- **arXiv**: `2609.00771v1`  |  **提交日期**: 2026-09-01
- **作者**: Abdullah Mustafa, Ryo Hanai, Ixchel G. Ramirez-Alpizar, Floris Erich, Ryoichi Nakajo, Yukiyasu Domae et al.

Robotic throwing enables fast object transport and extends a robot's reachable workspace beyond traditional pick-and-place. While prehensile (grasp-based) throwing works well for graspable items, non-prehensile (grasp-free) throwing is better suited for large, heavy, and/or deformable objects. Existing approaches rely on model-based optimization with simplified contact models (e.g., dynamic grasping) and low-dimensional trajectory parameterizations, which limit solution quality and reachable workspace. We propose a reinforcement learning approach that additionally leverages sliding and…

---

### [ADAPT: Agile Diffusion Action Priors for Robust and Steerable Online Text-Driven Humanoid Control](https://arxiv.org/abs/2609.00677v1)

- **arXiv**: `2609.00677v1`  |  **提交日期**: 2026-09-01
- **作者**: Yan Wu, Chenhao Li, Kaifeng Zhao, Gen Li, Marco Hutter, Siyu Tang

We present ADAPT, an end-to-end framework for interactive, text-conditioned humanoid whole-body control. Unlike dominant text-to-motion pipelines that generate kinematic motions for a separate tracker, ADAPT solves language control with an end-to-end closed-loop control framework, where the robot must continuously respond to changing commands while maintaining balance, natural motion, and smooth transitions. ADAPT learns a diffusion-based action prior from text-labeled humanoid state-action trajectories, enabling diverse motion skills to be directly executed from language commands. To improve…

---

## 📅 2026-09-01

### [Learning to infer and manipulate through distributed whole-arm interaction in a soft robot](https://arxiv.org/abs/2608.30773v1)

- **arXiv**: `2608.30773v1`  |  **提交日期**: 2026-08-31
- **作者**: Chuhan Zhang, Ebrahim Shahabi, Kseniia Khomenko, Wei Pan, Cosimo Della Santina

In animals such as elephants and octopuses, acquiring non-visual information about an object and physically engaging with it are inseparable processes mediated by rich, large-area interactions between compliant appendages and the environment. Soft robots provide a natural platform for translating this principle into engineered systems. Yet current robotic intelligence makes limited use of physical interaction, treating it primarily as a disturbance to be rejected or, at best, as a means of compensating for object misalignment. Here, we introduce a physical intelligence framework in which…

---

### [Module Number Adaptive Visual Shape Control for Serial Modular Soft Robots](https://arxiv.org/abs/2608.29547v1)

- **arXiv**: `2608.29547v1`  |  **提交日期**: 2026-08-30
- **作者**: Kyohei Akamine, Takato Horii, Yusuke Sakaue, Hiroki Ishizuka

Image based shape control provides a simple means of controlling the whole body configuration of soft robots. However, existing data driven approaches are typically developed for fixed robot structures and require new control data when the number of modules changes. This paper presents a module number adaptive visual shape control method for serial modular soft pneumatic robots. A controller trained only on single module actuation shape data is reused for robots with one to five modules by decomposing whole body camera images into local module patches. A single common module segmenter…

---

### [Task-Relevant Feature-Dynamics Fidelity Enables Zero-Shot Sim-to-Real Transfer for Robotic Ultrasound Scanning](https://arxiv.org/abs/2608.29516v1)

- **arXiv**: `2608.29516v1`  |  **提交日期**: 2026-08-30
- **作者**: Yizhao Qian, Jiayuan Luo, Wanyi Zhu, Yameng Zhang, Max Q. -H. Meng, Yixuan Yuan et al.

Robotic ultrasound policies operating directly on B-mode images require extensive interaction data, whereas real-robot data collection is costly and safety-constrained. Simulation provides a scalable alternative, but zero-shot transfer depends not only on single-frame realism but also on whether simulated observations reproduce task-relevant feature changes induced by probe motion. We term this cross-domain consistency task-relevant feature-dynamics fidelity (TR-FDF). Under local regularity assumptions, our contraction analysis shows that greater sensitivity of TR-FDF mismatch to probe motion…

---

### [Agri-Sim: Agricultural Simulation Platform for Embodied Intelligence Evaluation in Greenhouse Robotics](https://arxiv.org/abs/2608.29100v1)

- **arXiv**: `2608.29100v1`  |  **提交日期**: 2026-08-29
- **作者**: Shuhan Shi, Zhenfeng Xue, Minghao Mei, Chao Zheng, Nan Li, Zhonghua Miao

Agricultural-robot development requires simulation environments that can jointly support realistic scene construction, virtual sensing, autonomous navigation, motion planning, and manipulation-task execution. This paper presents Agri-Sim, a Unity and ROS2-based simulation platform for the closed-loop development and functional evaluation of agricultural robots. The platform contains a configurable tomato-greenhouse environment, a mobile dual-arm harvesting robot, virtual RGB-D, LiDAR, IMU, and joint sensors, and a bidirectional communication interface between Unity and ROS2. Unity is…

---

## 📅 2026-08-31

### [Should I Use This Synthetic Dataset for Training? How to Test with Minimal Real Data](https://arxiv.org/abs/2608.27996v1)

- **arXiv**: `2608.27996v1`  |  **提交日期**: 2026-08-28
- **作者**: Zhenyu Tao, Wei Xu, Xiaohu You, Petar Popovski, Osvaldo Simeone

Digital twins (DTs) and learned world models are increasingly used to generate synthetic data that augment the scarce real datasets available for training artificial intelligence (AI) models in engineering systems. Owing to the inevitable simulation-to-reality (sim-to-real) gap, however, augmentation may fail to improve the performance of the trained model on the real data distribution. This paper addresses the resulting decision problem: Given a real dataset, a candidate synthetic dataset, and a fixed learning algorithm, decide whether training on the augmented dataset improves the true,…

---

### [Low-Altitude Fluid Antenna Network with Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2608.27909v1)

- **arXiv**: `2608.27909v1`  |  **提交日期**: 2026-08-28
- **作者**: Tong Zhang, Yanfei Su, Shuai Wang, Wanli Ni, Chengzhong Xu, Huseyin Arslan

Low-altitude wireless networks (LAWNs) integrate terrestrial and aerial platforms to provide ubiquitous communication, sensing, and localization services for unmanned aerial vehicles (UAVs) and electric vertical takeoff and landing (eVTOL) aircraft. However, dynamic air-ground and air-air channels, abrupt blockages, and heterogeneous interference hinder the realization of this goal. Nevertheless, fluid antenna (FA), a cutting-edge multiple-input multiple-output (MIMO) technique, overcomes these challenges by reconfiguring antenna positions to unlock additional spatial degrees-of-freedom. In…

---

## 📅 2026-08-27

### [PRISM: Projection-Integrated Sampling-Based MPC with Bayesian Cost Tuning for Bimanual Manipulation](https://arxiv.org/abs/2608.25666v1)

- **arXiv**: `2608.25666v1`  |  **提交日期**: 2026-08-26
- **作者**: Alinjar Dan, Iryna Hurova, Karl Kruusamäe, Arun Kumar Singh

Bimanual manipulation in cluttered, contact-rich environments remains challenging because it requires coordinated motion generation, interaction-aware planning, and reliable execution under tight kinematic constraints. We present PRISM, a projection-integrated sampling-based Model Predictive Control (MPC) framework that uses a GPU-accelerated physics simulator as an online world model for complex dual-arm manipulation. The main algorithmic contribution is a QP-guided control sampling strategy that decouples trajectory exploration from kinematic feasibility. At each MPC step, sampled…

---

### [Advantage-Driven Explicit Memory for Social Navigation](https://arxiv.org/abs/2608.25610v1)

- **arXiv**: `2608.25610v1`  |  **提交日期**: 2026-08-26
- **作者**: Yeonsoo Park, Mattia Racca, Guillaume Bono, Steeven Janny, Gianluca Monaci, Tomi Silander et al.

Robot policies are predominantly learned with classical parametric variants of imitation learning or RL, where training stores the agent's behavior exclusively in the policy's network parameters, putting a heavy burden on the representation learning algorithm. We propose a new navigation agent equipped with non-parametric memory which explicitly indexes prior steps leading to critical events. The advantages are twofold: first, it allows the policy to outsource some of its behavior into an explicit memory; second, it encourages a form of continual learning by allowing an agent to collect data…

---

### [LAC: Linear and Angular Compliance for Humanoid Whole-body Control](https://arxiv.org/abs/2608.25405v1)

- **arXiv**: `2608.25405v1`  |  **提交日期**: 2026-08-26
- **作者**: Yang Liu, Zhongkai Gu, Wei Zhu, Mitsuhiro Hayashibe

Real-world humanoid tasks involve physical interaction with objects and humans, yet current controllers either reject external forces as disturbances or restrict compliance to limited body links while ignoring angular effects. We present LAC, a general whole-body controller that simultaneously realizes commanded Linear and Angular Compliance for wrenches applied to the upper body. First, we synthesize whole-body compliant responses into a large-scale augmented dataset. Sampled force and couple events are imposed on contact frames extracted from human interaction data. At each contact link,…

---

## 📅 2026-08-26

### [WarpSAC: Towards the Pinnacle of Scalable Off-policy RL by Rethinking Exploration and Exploitation](https://arxiv.org/abs/2608.24479v1)

- **arXiv**: `2608.24479v1`  |  **提交日期**: 2026-08-25
- **作者**: Zihao Wu, Hongyao Tang, Yi Ma, Huizhong Song, Pengyi Li, Yifu Yuan et al.

Massively parallel simulation changes the data regime in which off-policy reinforcement learning (RL) is trained, challenging stabilizers designed for data-limited replay. Through controlled experiments across eight benchmark families, we show that these stabilizers are data-regime-dependent: parameter normalization helps with narrow replay coverage but restricts value fitting when data are abundant, while clipped double-Q can be relaxed in high-throughput manipulation. Age-biased replay weighting improves learning efficiency across regimes, especially with limited network capacity. Based on…

---

## 📅 2026-08-25

### [Bridge Damage Detection from Low-Light UAV Imagery via Degradation-Aware Mixture-of-Experts Enhancement](https://arxiv.org/abs/2608.23136v1)

- **arXiv**: `2608.23136v1`  |  **提交日期**: 2026-08-24
- **作者**: Hu Wang, Hongxu Pu, Zhiqi Hu, Fangzhou Lin, Wang Wang

Poor illumination obscures small, low-contrast defects in UAV bridge imagery, reducing the reliability and operational flexibility of automated inspection. This paper investigates whether degradation-aware image restoration can improve bridge damage detection under low-light conditions and transfer from synthetic degradations to real inspection scenes. We propose DaL- MoE, a detector-agnostic restoration front end trained with an ISP-aware low-light synthesis pipeline and equipped with degradation-aware guidance estimation and complementary experts for noise suppression, color adjustment, and…

---

### [Learning Implicit Constitutive Laws for Dynamic 3D Gaussian Splatting from Monocular Videos](https://arxiv.org/abs/2608.22102v1)

- **arXiv**: `2608.22102v1`  |  **提交日期**: 2026-08-22
- **作者**: Xiaoyang Liu, Kai Han

We present GCA (Gaussian Constitutive Alignment), a framework for learning implicit constitutive laws from monocular dynamic video of deformable objects represented by 3D Gaussians. Given a static multi-view scan for geometric initialization, our method learns intrinsic physical dynamics solely from a single fixed-viewpoint video of the moving object. Existing implicit methods often suffer from local minima under noisy supervision and lack physical interpretability, while explicit approaches rely on predefined constitutive equations, limiting generalizability and becoming unstable in…

---

### [Contact-Rich Robotic Manipulation in Construction via Zero-Shot Learning: A Diffusion Policy-Guided Adaptive Control](https://arxiv.org/abs/2608.22100v1)

- **arXiv**: `2608.22100v1`  |  **提交日期**: 2026-08-22
- **作者**: Roman Ibrahimov, Salma Mozaffari, Arash Adel

Construction robotics and automation offer promising means of improving productivity, alleviating workforce shortages, and reducing workers' exposure to physically demanding tasks. However, reliable contact-rich robotic assembly remains challenging under tight tolerances, fabrication inaccuracies, and uncertain contact dynamics. To address this challenge, we present a framework coupling diffusion policies trained on simulation-generated pose and force/torque data with an L1-inspired adaptive controller that corrects policy-predicted actions online to compensate for unmodeled contact dynamics.…

---

## 📅 2026-08-24

### [Neural-Primitive: An Efficient End-to-end Local Planner with Primitive-based Imitation Learning for Autonomous Flight](https://arxiv.org/abs/2608.20948v1)

- **arXiv**: `2608.20948v1`  |  **提交日期**: 2026-08-21
- **作者**: Zhitao Liu, Guangtong Xu, Zihan Wang, Jialiang Hou, Chao Xu, Fei Gao

Autonomous flight in unknown cluttered environments is hindered by the computation-quality-memory trilemma of onboard trajectory generation. In this paper, we propose an efficient end-to-end local planner via imitation learning. A lightweight offline-primitive-based dataset collection framework is designed to produce safe and high-quality trajectory primitives in non-convex environments. A compact neural network directly maps sensory inputs to polynomial coefficients that inherently encode higher-order dynamical information. The learned policy generates smooth, empirically collision-free and…

---

## 📅 2026-08-21

### [Video2DoorTraversal: Push Door Traversal via Simulated Door Twins](https://arxiv.org/abs/2608.20251v1)

- **arXiv**: `2608.20251v1`  |  **提交日期**: 2026-08-20
- **作者**: Xincheng Tang, Yiji Chen, Youhan Xie, Wanyu Li, Zhengjie Shu, Lai Jiang et al.

Door opening and traversal is a long-horizon loco-manipulation task that requires precise handle interaction and coordinated base-arm control. We present Video2DoorTraversal, a single-video real-to-sim-to-real framework for wheel-legged mobile manipulators. Given one RGB video of a real door, DoorTwin reconstructs an instance-aligned, articulated, and simulation-ready door twin with realistic geometry and appearance. A simulation-in-the-loop agent converts the recovered articulation into a parameterized skill program and iteratively refines failed rollouts to generate physically executable…

---

### [DECOWAM: Decoupled Whole-Body World-Action Model for Legged Mobile Manipulation](https://arxiv.org/abs/2608.20114v1)

- **arXiv**: `2608.20114v1`  |  **提交日期**: 2026-08-20
- **作者**: Siyuan Ma, Boshi Zhang, Yutian Zhang, Qinglian Wu, Jiaqi Zhai, Dong Wei et al.

Mobile manipulation requires a robot to predict how locomotion and arm motion jointly alter future observations and control. Existing world-action models, developed largely for fixed-base platforms, do not explicitly distinguish camera ego-motion from base and arm actions. Here we introduce DECOWAM, a whole-body world-action model that separates these factors through dedicated conditional interfaces. DECOWAM freezes an adapted FastWAM backbone and trains residual adapters, an action-equivalent future bottleneck distilled from privileged observations, adversarially separated base and arm…

---

## 📅 2026-08-20

### [ADEPT: Accelerating Dexterity via Pre-Training and Post-Training using Reinforcement Learning](https://arxiv.org/abs/2608.19182v1)

- **arXiv**: `2608.19182v1`  |  **提交日期**: 2026-08-19
- **作者**: Jayjun Lee, Jessica Yin, Asif Rana, Nicholas Blauch, Sam Mady, Mohak Bhardwaj et al.

We introduce Accelerating Dexterity via Pre-Training (ADEPT), a large-scale reinforcement learning (RL) framework for learning sim-to-real transferable dexterity across high degree-of-freedom (DoF) robot embodiments that can solve long-horizon tasks directly from raw visuo-tactile perception. ADEPT pretrains a dexterous policy on a generic object reposing task, then post-trains downstream policies with this pretrained behavior as a prior. ADEPT enables learning new behaviors that are otherwise difficult to discover from scratch on multi-fingered robots and avoids learning the same set of…

---

### [GigaBrain-WBC-0.5: A Behavior World Model for Robust Whole-Body Control with Environment Interaction](https://arxiv.org/abs/2608.18234v1)

- **arXiv**: `2608.18234v1`  |  **提交日期**: 2026-08-18
- **作者**: Ziyang Cheng, Tianshu Tang, Jinxin Lan, Xinze Chen, Yuhan Gong, Zhichao Liu et al.

Whole-body motion tracking policies turn a humanoid into a robust control interface: the teleoperator---or an upstream model---only supplies a coarse movement intent, while the low-level policy keeps the robot balanced and physically feasible. Existing trackers deliver this interface only on flat ground: trained in empty scenes, they never learn how contact with terrain and objects reshapes their dynamics, and they attempt to teach the policy to balance under any command by continually enlarging the reference-motion corpus, which stops working once feasible behaviors become…

---

## 📅 2026-08-19

### [Iterative Grasp Pose Refinement: A Deep Reinforcement Learning Approach for 2D Vision](https://arxiv.org/abs/2608.17628v1)

- **arXiv**: `2608.17628v1`  |  **提交日期**: 2026-08-18
- **作者**: Amir Arsalan Nematollahi, Shayan Ahmadi, Mehdi Tale Masouleh, Ahmad Kalhor

Developing robots capable of understanding and manipulating objects requires compact, interpretable, and generalizable representations. This work proposes a reinforcement learning-based framework for robotic grasp refinement, integrating keypoint-based object representations with a Deep Q-Network (DQN). Using 2D overhead images captured in a simulated environment, a geometric-based algorithm generates initial grasp candidates, which are iteratively refined by the proposed framework, transforming failed grasps into successful ones. Experiments conducted on 300 objects from the Dex-Net dataset…

---

### [Robust Brachiation on a Life-Sized Dual-Arm Robot Using Waypoint-Guided Reinforcement Learning](https://arxiv.org/abs/2608.17320v1)

- **arXiv**: `2608.17320v1`  |  **提交日期**: 2026-08-18
- **作者**: Ayumu Iwata, Kento Kawaharazuka, Keita Yoneda, Takahiro Hattori, Kei Okada

Brachiation is a form of locomotion in which primates move primarily using their arms, enabling traversal in environments without footholds. However, this motion requires highly coordinated whole-body movement and precise timing control for bar grasping and release. As a result, achieving robust behavior on life-sized robotic platforms remains challenging. In this study, we present a reinforcement learning-based method to realize brachiation on a life-sized dual-arm robot. The core of the proposed approach is Waypoint-Guided Reinforcement Learning (WGRL), a learning framework for inducing…

---

### [PROBE: Manipulation-Grounded Visual Question Answering with VLM Agents](https://arxiv.org/abs/2608.17129v1)

- **arXiv**: `2608.17129v1`  |  **提交日期**: 2026-08-17
- **作者**: Vineet Bhat, Siyi Chen, Alex Zook, Xuning Yang, Stan Birchfield, Valts Blukis et al.

Vision-language Models (VLMs) excel at 2D grounding, spatial reasoning and agentic tool-based planning in static scenes. However, consider asking a home robot "Is my medication still in the cabinet?" The answer may be physically hidden behind a row of containers that must first be moved aside. Answering such questions in real-world cluttered environments requires reasoning in dynamic scenes: distractors must be manipulated to reveal occluded objects, and each action changes the scene the model must reason over. We formalize this setting as Manipulation-Grounded Visual Question Answering…

---

### [FetchMan: Learning Visual Humanoid Loco-Manipulation Policies from Simulated Experiences](https://arxiv.org/abs/2608.17027v1)

- **arXiv**: `2608.17027v1`  |  **提交日期**: 2026-08-17
- **作者**: Omar Rayyan, Zhi Li, Max Argus, Yuxin Jiang, Chang Yu, Chenfanfu Jiang et al.

Visual loco-manipulation policies that can generalize to novel scenes and objects have long been a goal of robotics research. However, today's data-hungry algorithms make collecting sufficient demonstrations a struggle for tabletop manipulation, and even more so for humanoids that must also walk and balance. Learning from simulated data and transferring that behavior to the real world, as is commonly done in locomotion, sidesteps this struggle, so we replicate that recipe for loco-manipulation. In doing so, we find that cloning synthetic demonstrations results in a low performance ceiling no…

---

## 📅 2026-08-18

### [DeepInsight II: One Trace from Benchmark to Robot](https://arxiv.org/abs/2608.16556v1)

- **arXiv**: `2608.16556v1`  |  **提交日期**: 2026-08-17
- **作者**: Siyi Li, Yuchen Kang, Wuliang Wang, Zhengjie Zhang, Jiangpin Liu, Jianhao Yao et al.

Across a Physical AI stack, evaluation maturity is inversely aligned with deployment risk: foundation models enjoy mature, standardized harnesses, while the embodied layers on which deployment actually turns remain fragmented across benchmark-specific simulators, embodiments, and interfaces. The first DeepInsight report (v1) unified evaluation across this stack behind three abstractions---task, resource, and result---but its quantitative evidence centered on the foundation-model layer; navigation and manipulation (System 1) and whole-body control (System 0) remained simulation case studies,…

---

### [Scaling Manual-Grounded Appliance Manipulation with Data Synthesis and Unified Planning](https://arxiv.org/abs/2608.15863v1)

- **arXiv**: `2608.15863v1`  |  **提交日期**: 2026-08-16
- **作者**: Yuxing Long, Lei Kang, Ziyan Yu, Yuzheng Gao, Bin Cheng, Jiyao Zhang et al.

Operating household appliances requires long-horizon planning that is state-dependent and robust to disturbances, yet existing large models fall short, as no sufficiently diverse, task-oriented dataset exists to support such planning. To bridge this gap, we propose MAGE, a scalable data synthesis pipeline that introduces a novel Hierarchical Appliance Graph (HAG) to automatically generate part grounding, long-horizon planning, and closed-loop recovery data from appliance manuals. With MAGE, we build UseAppliance, the first large-scale dataset for manual-grounded appliance manipulation…

---

### [Vision-Based Tactile Intelligence for Robotics: Sensing, Learning, and Embodied Manipulation](https://arxiv.org/abs/2608.15490v1)

- **arXiv**: `2608.15490v1`  |  **提交日期**: 2026-08-16
- **作者**: Peng Zhou, Jun Hu, Sihan Chen, Zeqing Zhang, Haofei Ma, Zhenyu Lu et al.

Tactile sensing is essential for robots in contact-rich tasks, yet many tactile sensors still provide sparse, low-dimensional signals that do not capture sufficient information for complex robotic perception and interaction. Vision-based tactile sensors (VBTSs) offer a powerful alternative by con-verting contact-induced deformation of a soft interface into im-ages. The image-based formulation gives VBTSs high-resolution, information-rich tactile observations that enable complex robotic tasks. This review surveys the full VBTS pipeline and treats sensing hardware, learning methods, simulation,…

---

## 📅 2026-08-17

### [OccPlanner: Goal-Aware Occupancy-Conditioned Diffusion Planner for Pixel-Goal Navigation](https://arxiv.org/abs/2608.14160v1)

- **arXiv**: `2608.14160v1`  |  **提交日期**: 2026-08-14
- **作者**: Binling Huang, Nianjin Ye, Xi Yang, Liang Hu, Zhou Huang, Shuang Wei et al.

Pixel-goal navigation specifies targets directly in the agent's camera view, but a target pixel provides neither metric depth nor traversability, making 3D goal grounding and collision-free continuous planning challenging. We present OccPlanner, a goal-aware occupancy-conditioned diffusion planner that grounds pixel goals in egocentric metric space and sequentially conditions the goal representation on temporal visual context and learned local 3D occupancy features. To provide occupancy supervision at scale, we introduce L3ROcc, which converts monocular RGB navigation videos into…

---

### [AgilePE: Autonomous UAV Pursuit-Evasion via Self-Play Reinforcement Learning](https://arxiv.org/abs/2608.14135v1)

- **arXiv**: `2608.14135v1`  |  **提交日期**: 2026-08-14
- **作者**: Wenhao Tang, Tianyang Chen, Zhejun Cui, Boyuan An, Jiayu Chen, Ruize Zhang et al.

Autonomous pursuit-evasion is a fundamental challenge for Unmanned Aerial Vehicles (UAVs), requiring rapid decision-making under tightly coupled dynamics and continuously changing opponent behaviors. Traditional rule-based or differential-game approaches often struggle with high-dimensional aerial interactions and agile maneuvering. We present AgilePE, a complete system for autonomous UAV pursuit-evasion via self-play reinforcement learning. AgilePE integrates agile low-level control, competitive policy optimization, and sim-to-real deployment in a unified framework. The policy directly maps…

---

## 📅 2026-08-14

### [RGB-D Video Generation for Improving Human-to-Robot Object Handover Prediction](https://arxiv.org/abs/2608.13028v1)

- **arXiv**: `2608.13028v1`  |  **提交日期**: 2026-08-13
- **作者**: Tianyu Sun, Zhoujie Fu, Zihui Gao, Bang Zhang, Guosheng Lin

Human-to-robot (H2R) object handover is a fundamental capability for human-robot collaboration, yet progress is hindered by the scarcity of large-scale, human-centric datasets and the significant sim-to-real gap. To address these challenges, we introduce Hand2Bot, an RGB-D video dataset that provides rich contextual information such as body posture and facial expressions, specifically collected for handover scenarios with real-world noise patterns. We further propose PassGen, a generative pipeline that leverages stable video diffusion and an Intention-Aware Temporal Face Encoder to synthesize…

---

### [EgoPHI: Estimating Contact and Force from Egocentric Vision](https://arxiv.org/abs/2608.13014v1)

- **arXiv**: `2608.13014v1`  |  **提交日期**: 2026-08-13
- **作者**: Andela Ilic, Rachel Schuchert, Yijing Jiang, Christian Holz

Understanding hand-object interaction from egocentric vision is essential for modeling how people physically engage with the surrounding world. Yet reasoning about physically grounded interaction requires estimating the forces acting on hands and objects, beyond localizing contact. We present EgoPHI, the first method that jointly estimates dense contact maps and 3D force distributions on hand and object meshes from a single monocular RGB image and object geometry. To address the lack of scalable ground-truth force annotations, we introduce a physics-based simulation pipeline that augments…

---

## 📅 2026-08-13

### [DaViNCi: A Dataset Towards Outdoor Vision-and-Language Navigation with Continuous Actions and Dynamic Elements](https://arxiv.org/abs/2608.11901v1)

- **arXiv**: `2608.11901v1`  |  **提交日期**: 2026-08-12
- **作者**: Zihao Xie, Pingrui Lai, Yitong Wu, Hua Yang

Vision-and-Language Navigation (VLN) has progressively expanded from indoor to outdoor environments. However, existing outdoor VLN datasets still rely on fixed discrete topological graphs for construction. It fails to align with the rapidly changing real-world outdoor environments and impedes the sim-to-real transfer of VLN agents. To address this limitation, we propose DaViNCi (\textbf{D}yn\textbf{a}mic \textbf{Vi}sion-and-Language \textbf{N}avigation in \textbf{C}ont\textbf{i}nuous Environment), the first outdoor VLN dataset that simultaneously introduces both continuous and dynamic…

---

## 📅 2026-08-12

### [Overcoming Data Scarcity and Confidentiality in Hardware Assurance via Synthetic Generation](https://arxiv.org/abs/2608.09914v1)

- **arXiv**: `2608.09914v1`  |  **提交日期**: 2026-08-10
- **作者**: Gijung Lee, Ronald Wilson, Damon L. Woodard, Domenic Forte

Hardware assurance relies on scanning electron microscopy (SEM) to verify nanoscale structures, but assembling the large, high-quality datasets required for automated analysis is impeded by time-intensive acquisition and strict intellectual property (IP) constraints on proprietary designs. We propose a privacy-preserving pipeline that secures IP by heavily distorting the functional design while generating a visually realistic synthetic dataset from a small set of initial examples. A StyleGAN first learns the distribution of hardware layout masks to generate novel, macroscopically varied…

---

## 📅 2026-08-11

### [SAFE-CHEM: Uncertainty-Aware Policy Switching for Robust Robotic Chemistry](https://arxiv.org/abs/2608.09303v1)

- **arXiv**: `2608.09303v1`  |  **提交日期**: 2026-08-10
- **作者**: Laura Jones, Shazil Shahzad, Ayesha Sana, Gabriella Pizzuto

The deployment of autonomous robotic systems in chemistry laboratories is accelerating experimental workflows and providing the foundational data for AI-driven scientific discovery. However, despite the success of data-driven methods in acquiring dexterous skills, safety remains a primary barrier to their deployment in high-risk domains, such as early-stage materials chemistry experiments. Specifically, learning-based policies frequently struggle to distinguish between safe and unsafe actions, leading to overconfident extrapolation and potentially catastrophic failures. To mitigate these…

---

## 📅 2026-08-07

### [From Economic Agents to Agentic Economies: A Systems Blueprint for Economic World Models](https://arxiv.org/abs/2608.06020v1)

- **arXiv**: `2608.06020v1`  |  **提交日期**: 2026-08-06
- **作者**: Jiale Han, Xiang Li, Jing Qian, Wenyuan Gu, Pin Gao, Ye Luo et al.

Economic World Models (EWMs) are generative economic models that simulate how economies evolve from within by modeling heterogeneous agents, their beliefs and actions, and the market and institutional mechanisms through which their interactions produce aggregate outcomes. This paper develops an implementation roadmap for building economic world models as generative engines in which heterogeneous agents act, interact, adapt, and co-evolve with markets and institutions, thereby producing economic dynamics from the inside. We organize EWM systems into a six-level capability ladder, from fixed…

---

### [Dual-Attention and Adversarial Transfer Networks for Sim-to-Real Cross-Orientation Wireless Sensing](https://arxiv.org/abs/2608.05664v1)

- **arXiv**: `2608.05664v1`  |  **提交日期**: 2026-08-06
- **作者**: Linfeng Du, Kehan Wu, Tong Zhang, Rui Wang

Millimeter-wave human activity recognition suffers significant performance degradation when the user's orientation changes relative to the sensing system, yet collecting labeled multi-orientation data is labor-intensive and costly. To eliminate the need for exhaustive multi-orientation measured data, we develop a physics-guided simulator that synthesizes orientation-diverse wireless training data from single-orientation motion. Specifically, to suppress orientation-induced feature variations, we propose a dual-attention network that extracts activity-discriminative and orientation-robust…

---

### [MobileWAM: Bridging World Action Models to Mobile Manipulation with Chain-of-Foresight](https://arxiv.org/abs/2608.04657v2)

- **arXiv**: `2608.04657v2`  |  **提交日期**: 2026-08-05
- **作者**: Zehua Fan, Junjie He, Wenxuan Song, Xi Wang, Wenqi Lyu, Linge Zhao et al.

World action models (WAMs) built on video generation backbones are a rising recipe for robot learning, yet remain confined to tabletop manipulation. Mobile manipulation demands simultaneous locomotion and whole-body manipulation amid scene-scale dynamics, yet is still dominated by dynamics-blind visual encoders with hand-crafted coordination. We bridge this gap with MobileWAM, a mixture-of-transformers architecture that fuses a pretrained video diffusion transformer with a lightweight action expert through layerwise joint attention, translating internet-scale motion priors into whole-body…

---

## 📅 2026-08-06

### [RORA: Realistic Object Reconstruction with Articulation](https://arxiv.org/abs/2608.04842v1)

- **arXiv**: `2608.04842v1`  |  **提交日期**: 2026-08-05
- **作者**: Hyesung Lee, Youngseon Lee, Kyutae Lee, Dongjun Lee, Yongseok Lee

Replicating real-world environments into simulation by realistic visual representation like NeRF and 3D Gaussian Splatting (3DGS) has emerged as an effective strategy to reduce the sim-to-real gap in robot learning. However, implementing object articulation during the real-to-sim process is still a challenging task. Existing motion tracking or learning based articulation methods shows low success rates on complex kinematic structures having multiple joints. Furthermore, those methods require scan of dynamic motion of objects, which makes reconstruction process much complicated. In this work,…

---

### [Explicit Language Memory for Long-Horizon Planning in Vision-Language-Action Models](https://arxiv.org/abs/2608.04765v1)

- **arXiv**: `2608.04765v1`  |  **提交日期**: 2026-08-05
- **作者**: Houze Xu, Jizhong Li, Ziyi Ye

Vision-language-action (VLA) models provide a unified paradigm for connecting visual perception, language understanding, and robotic control. However, existing VLA models still face major challenges in long-horizon tasks: sparse expert demonstrations constrain cross-task compositional generalization; the non-Markovian nature of long-horizon tasks makes it difficult for policies conditioned only on current observations to maintain temporal consistency; limited closed-loop error correction allows execution errors to accumulate; and end-to-end action fine-tuning may weaken the high-level…

---

### [MobileWAM: Bridging World Action Models to Mobile Manipulation with Chain-of-Foresight](https://arxiv.org/abs/2608.04657v1)

- **arXiv**: `2608.04657v1`  |  **提交日期**: 2026-08-05
- **作者**: Zehua Fan, Junjie He, Wenxuan Song, Xi Wang, Wenqi Lyu, Linge Zhao et al.

World action models (WAMs) built on video generation backbones are a rising recipe for robot learning, yet remain confined to tabletop manipulation. Mobile manipulation demands simultaneous locomotion and whole-body manipulation amid scene-scale dynamics, yet is still dominated by dynamics-blind visual encoders with hand-crafted coordination. We bridge this gap with MobileWAM, a mixture-of-transformers architecture that fuses a pretrained video diffusion transformer with a lightweight action expert through layerwise joint attention, translating internet-scale motion priors into whole-body…

---

### [SAFECAST: Robust Failure Detection for VLA Policies with Contrast-Set Training and Calibration](https://arxiv.org/abs/2608.04246v1)

- **arXiv**: `2608.04246v1`  |  **提交日期**: 2026-08-04
- **作者**: Harshitha Rajaprakash, Aditeya Prajapati, Rong Xue, Abrar Anwar, Jesse Thomason

Vision-language-action policies often fail under deployment-time distribution shifts such as clutter, distractor objects, lighting changes, novel objects, altered initial states, and reworded instructions. Hidden-state-based risk probes combined with functional conformal prediction can detect rollout failures, but their reliability depends on calibration data matching deployment conditions. We introduce SAFECAST, which leverages contrast set perturbations to improve hidden-state probe training and calibration for deployment time shift. SAFECAST statistically significantly improves failure…

---

## 📅 2026-08-05

### [Shooting for Contact: Contact-Implicit Multiple Shooting for Dynamic Motion Retargeting](https://arxiv.org/abs/2608.03116v1)

- **arXiv**: `2608.03116v1`  |  **提交日期**: 2026-08-04
- **作者**: Sergio A. Esteban, Jason H. K. Siu, Derrick Mach, Junheng Li, Vince Kurtz, Joel W. Burdick et al.

Motion retargeting approaches often prioritize kinematic similarity over whole-body dynamics, contact consistency, and actuation limits, yielding references that are difficult for reinforcement learning (RL) policies to reproduce, particularly for contact-rich behaviors. We present a contact-implicit, direct simulation-based multiple shooting (DSMS) framework that transforms kinematically feasible references into dynamically feasible whole-body trajectories. By embedding a differentiable simulator within a nonlinear program, DSMS resolves contact, friction, impacts, self-collision, and joint…

---

## 📅 2026-08-04

### [Certifying Plans under Model Mismatch: A Trilemma for Reachability from Scarce Data](https://arxiv.org/abs/2608.02453v1)

- **arXiv**: `2608.02453v1`  |  **提交日期**: 2026-08-03
- **作者**: Yanliang Huang, Zhen Zhang, Ahmad Hafez, Wenyuan Wu, Peng Xie, Zhuoqi Zeng et al.

Sim-to-real policies are designed under nominal dynamics, but target-system trials may yield only a few isolated one-step transitions. We study pre-execution certification of a fixed control sequence, such as an action chunk produced by a learned policy. If the sequence reaches an unobserved state-input region, the observations remain consistent with target systems whose trajectories separate along it by an arbitrarily large amount. Any deterministic certifier sound for all of them must then decline to certify or return a reachable tube with arbitrarily large projected width. For bounded…

---

### [Bridging the Sim-to-Real Gap in Parallel-Link Leg Mechanisms via Simulator-Side Dynamics Normalization](https://arxiv.org/abs/2608.01697v1)

- **arXiv**: `2608.01697v1`  |  **提交日期**: 2026-08-03
- **作者**: Jinsong Hong, Jangho Kim, Jihwan Lee, Donghyun Kim, Sehoon Oh

This paper addresses the sim-to-real gap in dynamics arising when a parallel-link mechanism is represented by a serial-tree surrogate in simulation. Conventional Jacobian-based state and torque mappings preserve consistency with the kinematic and virtual-work relations but do not account for the coordinate-induced redistribution of actuator inertia and damping and the linkage inertia omitted during serial-tree reduction. To address this gap, Simulator-Side System Normalization (S3N) is proposed to normalize the serial-tree simulator's effective dynamics while preserving its tree topology.…

---

### [STAR-VLM: Spatiotemporal Grounding Vision-Language Models for Motion and Velocity Estimation via Automotive Radar Supervision](https://arxiv.org/abs/2608.01535v1)

- **arXiv**: `2608.01535v1`  |  **提交日期**: 2026-08-02
- **作者**: Pou-Chun Kung, Aryaman Rao, Utkrisht Sahai, Hemanth Murali, Yi Liu, Rui-Yu Lin et al.

Vision-language models (VLMs) are emerging as a key component of embodied intelligence, with growing applications in auto-labeling and end-to-end autonomous driving. However, existing approaches for improving spatiotemporal reasoning in VLMs often rely on complex preprocessing pipelines, expensive human annotations, or synthetic data, which limit scalability and introduce potential sim-to-real gaps. Moreover, although these methods have improved spatiotemporal understanding, they still lack strong metric reasoning capabilities for dynamic scenes, such as estimating object motion in real-world…

---

### [Learning-Based Motion Planning for Dynamic Environments: From Foundational Algorithms to Emerging Paradigms](https://arxiv.org/abs/2608.00625v1)

- **arXiv**: `2608.00625v1`  |  **提交日期**: 2026-08-01
- **作者**: Zongyuan Shen, Shalabh Gupta, Shancheng Zhao, Dehua Zhou, Gao Wang, Rui Cheng et al.

Motion planning in dynamic environments is a fundamental problem in robotics, aiming to generate safe and efficient paths, trajectories, or control actions in the presence of moving obstacles, uncertain predictions, and multi-agent interactions. It has broad applications in autonomous driving, service robotics, warehouse logistics, human-robot collaboration, crowd navigation, and multi-robot systems. This survey reviews representative works published primarily between 2015 and 2025, with a particular focus on how recent learning-based advances extend, complement, or interact with classical…

---

## 📅 2026-08-03

### [RayViT: Ray-Conditioned Visual Representations for Viewpoint-Robust Imitation Learning](https://arxiv.org/abs/2607.29622v1)

- **arXiv**: `2607.29622v1`  |  **提交日期**: 2026-07-31
- **作者**: Qian Wang, Longrui Chen, Peiran Sun, Aleksandar Taranovic, Niklas Freymuth, Ge Li et al.

Visual imitation learning enables robots to acquire visuomotor skills directly from images, yet RGB observations lack explicit geometric cues, making learned policies brittle to camera perturbations. To address this, we propose \textbf{Ray-conditioned Vision Transformer Encoder (RayViT)}, a lightweight architecture that injects camera geometry into pretrained ViT backbones. RayViT represents camera geometry as a Plücker ray map, patchifies it into ray features, and uses gated cross-attention to produce a ray-conditioned class token. These ray features are added as dense positional embeddings,…

---

### [BWM: A Low-Cost High-Fidelity World Simulator for Robot Learning](https://arxiv.org/abs/2607.29302v1)

- **arXiv**: `2607.29302v1`  |  **提交日期**: 2026-07-31
- **作者**:  BWM Team

Reliable robot learning requires a world simulator that can predict action consequences before execution on physical hardware, including risky and failure-prone outcomes. Existing physics simulators require substantial asset construction and calibration and still face a sim-to-real gap, while video generators often lack precise control over their responses to fine-grained robot actions. In this paper, we present the Boundless World Model (BWM), an open-source, low-cost, high-fidelity world simulator for robot manipulation. BWM is an action-conditioned world model that combines…

---

### [TacPrint: A Wearable Fingertip Tactile Sensor for Human-to-Robot Contact Reproduction](https://arxiv.org/abs/2607.29231v1)

- **arXiv**: `2607.29231v1`  |  **提交日期**: 2026-07-31
- **作者**: Yongxi Liu, Chaofan Zhang, Xingyu Zhang, Xiangyin Bao, Boyue Zhang, Shaowei Cui et al.

Human-centric data collection is emerging as a significant paradigm for robot skill acquisition, but seamlessly integrating low-cost, scalable tactile sensing systems that capture fine-grained fingertip interactions without compromising natural operation remains a key challenge. This reduces the reliability of human-to-robot transfer in contact-rich tasks. In this work, we present TacPrint, a wearable fingertip tactile sensor, where protrusions on the inner surface of the silicone skin are aligned one-to-one with 24 capacitive taxels to enable localized capacitive responses. A…

---

## 📅 2026-07-31

### [Cross-Embodiment Transfer via Behavior-Aligned Representations](https://arxiv.org/abs/2607.27549v1)

- **arXiv**: `2607.27549v1`  |  **提交日期**: 2026-07-30
- **作者**: Ajay Sridhar, Jensen Gao, Jonathan Yang, Jean Mercat, Suneel Belkhale, Dorsa Sadigh

Recent progress in large-scale imitation learning for robot manipulation has been driven by leveraging datasets across a wide range of robot embodiments. However, achieving significant cross-embodiment transfer is often still challenging. In this work, we study the role of using behavior-aligned representations (e.g., object bounding boxes, language motions, end-effector traces of robot motion) in vision-language-action (VLA) models to promote cross-embodiment transfer. We hypothesize that by possessing invariances across embodiments while being predictive of robot actions, these…

---

## 📅 2026-07-29

### [Shared Voxel-Map-Based Cooperative Indoor UAV Guidance with a Multi-Agent Soft Actor-Critic Controller](https://arxiv.org/abs/2607.25728v1)

- **arXiv**: `2607.25728v1`  |  **提交日期**: 2026-07-28
- **作者**: Thomas Hickling, Dylan Wynne, Yu Su, Nabil Aouf

This paper presents a cooperative indoor UAV guidance framework that combines a shared voxel-map world model with a multi-agent Soft Actor-Critic (MASAC) controller. Multiple drones fuse 360 LiDAR observations into a common world-frame occupancy map, which is converted into a compact bird's-eye-view (BEV) representation and provided to each agent as an ego-aligned local crop. This integrate-in-world, act-in- ego design enables consistent multi-UAV spatial fusion whilst retaining decentralised continuous control. The policy combines BEV map features, near-field obstacle observations, and…

---

### [Egocentric Station Holding of Robotic Fish in Unknown Turbulent Background Flow](https://arxiv.org/abs/2607.24860v1)

- **arXiv**: `2607.24860v1`  |  **提交日期**: 2026-07-26
- **作者**: Xiaozhu Lin, Xu Huang, Hongru Dai, Xiaopei Liu, Junzhi Yu, Yang Wang

Approaching a target position and holding station in flowing water is a fundamental and critical capability for robotic fish operating in natural aquatic environments. Despite decades of advances in enhancing swimming efficiency and maneuverability, this capability remains underdeveloped, largely owing to the insufficiently characterized, highly nonlinear fluid-structure interactions inherent to freely swimming robotic fish in flows. To bridge this gap, we propose the SWiFT framework, a Swimming With Flow Toolbox that enables the efficient exploration of an egocentric station-holding policy…

---

## 📅 2026-07-28

### [Effective Parameters, Real Behavior: Renormalization for Robotics -- From Infinite Electron Mass to Sim-to-Real Gap](https://arxiv.org/abs/2607.24079v1)

- **arXiv**: `2607.24079v1`  |  **提交日期**: 2026-07-27
- **作者**: Youran Sun, Jiaxuan Guo, Xingyu Ren, Chugang Yi, Haizhao Yang

Bridging the sim-to-real gap is a central problem in robotics, and the prevailing approach is to build increasingly accurate simulators. Here, we propose another approach based on renormalization: using effective, resolution-dependent parameters to absorb details omitted by the simulator and reproduce real behavior. These parameters may differ from measured physical values because they compensate for what the simulator leaves out. We demonstrate this mechanism analytically for proportional--derivative (PD) control at finite simulation frequency, where proportional feedback changes the…

---

### [Anticipatory Risk-Guided Reinforcement Learning for Safe Flight Through Dynamic Clutter](https://arxiv.org/abs/2607.23565v1)

- **arXiv**: `2607.23565v1`  |  **提交日期**: 2026-07-26
- **作者**: Yuchao Mei, Guohao Zhang, Luxia Ai, Haopeng Chen, Wenbing Tao

Safe quadrotor navigation in cluttered and dynamic environments depends not only on instantaneous geometric perception, but more critically on anticipating collision risks induced by relative motion. Conventional modular pipelines frequently suffer from perception latency, while end-to-end learning methods relying on implicit scalar rewards often struggle to extract reliable spatio-temporal features without physics-grounded supervision. To address this, we propose an anticipatory risk-guided reinforcement learning framework. Leveraging privileged simulator states, we construct a directionally…

---

## 📅 2026-07-24

### [Grasp, Handover, Rotate: Bimanual Object Reorientation via Compositional Diffusion and Energy-Based Optimization](https://arxiv.org/abs/2607.21341v1)

- **arXiv**: `2607.21341v1`  |  **提交日期**: 2026-07-23
- **作者**: Wun Lam Yeung, Wenjun Liu, Yui Cheung Yu, Zhengyan Lambo Qin, Qijin She, Heng Li et al.

Bimanual object reorientation - picking an object, handing it over between two arms, and placing it in a desired target pose - is valuable when direct placement from the initial grasp is infeasible due to collisions, kinematic constraints, or poor final orientation. However, achieving this under multiple competing objectives remains challenging. We introduce BiCompoDiff, a compositional diffusion and energy-based framework that jointly optimizes grasp selection, handover, regrasp, and motion planning under multiple constraints. By combining a pretrained grasp diffusion model with bimanual…

---

### [FORGE-plus: Force-Budgeted Recovery for Contact-Rich Assembly with a Frozen LLM Supervisor](https://arxiv.org/abs/2607.21227v1)

- **arXiv**: `2607.21227v1`  |  **提交日期**: 2026-07-23
- **作者**: Kyupaeck Jeff Rah, Midum Oh

Force-conditioned reinforcement learning (RL) enables tight-clearance assembly under a commanded force ceiling, but practical deployment requires determining an appropriate force limit for each object and recovering from insertion failures without exceeding it. We present a two-layer framework in which a frozen, text-only large language model (LLM) assigns a per-object force ceiling before execution and selects recovery maneuvers from a fixed action menu using compact textual force signatures. The LLM never controls force directly: a low-level controller enforces the force ceiling, the…

---

### [Safe and Scalable Multi-Drone Payload Transport via CBF-based Reinforcement Learning with Zero-Shot Sim-to-Real Transfer](https://arxiv.org/abs/2607.20665v1)

- **arXiv**: `2607.20665v1`  |  **提交日期**: 2026-07-22
- **作者**: Jaeyoun Choi, Oswin So, Songyuan Zhang, Cooper Taylor, Chuchu Fan

Multi-drone payload transportation has emerged as a promising research paradigm with potential applications in construction, logistics, and disaster response. However, the complex coupled dynamics among drones, cables, and payloads pose significant challenges, and existing approaches remain limited in safety and scalability, particularly in dynamic and unstructured environments. In this work, we propose a learning-based framework for safe and scalable multi-drone cooperative payload transport. We introduce a minimal 2D abstraction that preserves the task-relevant drone-payload coupling…

---

## 📅 2026-07-23

### [SafeGen: Goal-Conditioned Video Diffusion of Safety-Critical Scenarios for VLM-Based Autonomous Driving](https://arxiv.org/abs/2607.19701v1)

- **arXiv**: `2607.19701v1`  |  **提交日期**: 2026-07-22
- **作者**: Jiangfan Liu, Zexuan Cui, Tianyuan Zhang, Zonglei Jing, Zonghao Ying, Yaoyuan Zhang et al.

VLMs are increasingly deployed in AD systems, creating an urgent need for rigorous safety evaluation under rare yet safety-critical scenarios. Among these, interactions with vulnerable road users represent a major source of real-world failures. However, existing safety-critical scenario generation methods predominantly rely on simulator-based pipelines, which suffer from a substantial sim-to-real gap and often fail to capture realistic, diverse, and unforeseen human-vehicle interaction dynamics. We present SafeGen, a goal-conditioned diffusion framework for safety-critical scenario generation…

---

## 📅 2026-07-22

### [Beyond Transformers: Linear Attention Policy for Open-Vocabulary Object Goal Navigation](https://arxiv.org/abs/2607.18794v1)

- **arXiv**: `2607.18794v1`  |  **提交日期**: 2026-07-21
- **作者**: Jiahong Zhang, Yifan Lin, Yandong Zhang, Sijun Shen, Kexin Wang, Yuqi Pan et al.

Open-Vocabulary Object Goal Navigation (OVON) requires agents to operate under partial observability, making effective internal state updates critical for navigation performance. This update is implemented by the policy network, where recent approaches adopt Transformer-based backbones with self-attention over a context window to integrate temporal information. However, our controlled experiments show that performance does not scale with context length under Transformer-based policies, questioning the suitability of self-attention for state integration in navigation. To this end, we propose…

---

### [Bridging the Sim-to-Real Gap under Real-Time Constraints in Autonomous Racing](https://arxiv.org/abs/2607.18586v1)

- **arXiv**: `2607.18586v1`  |  **提交日期**: 2026-07-20
- **作者**: Hossein Maghsoumi, Yaser P. Fallah

Autonomous racing exposes the sim-to-real gap under extreme operating conditions characterized by high speed, tight stability margins, and stringent real-time constraints. Although simulation is indispensable for development, controllers that perform well in simulation often degrade abruptly on physical platforms due to interacting effects of dynamics mismatch, estimation delay, and execution-layer latency. This paper frames sim-to-real transfer in autonomous racing as a full-stack, real-time systems problem. We introduce a structured three-layer perspective (Physical/Cyber/Execution) to…

---

### [Text-conditioned Segmentation for Tomato Phenotyping via Procedural Synthetic Data](https://arxiv.org/abs/2607.18576v1)

- **arXiv**: `2607.18576v1`  |  **提交日期**: 2026-07-20
- **作者**: Samy Mounir, Mikolaj Cieslak, Najmeddine Dhieb, Hakim Ghazzai, Jonathan Klein, Katja Froehlich et al.

Vision-based automation is an excellent candidate for reducing manual labor in greenhouse crop production and phenotyping. However, progress is constrained by the lack of annotated training data. Recent advances in vision-based foundational models have shown promising results in zero-shot generalization to novel domains, but their performance drops in complex agricultural environments. In this work, we present a sim-to-real framework for tomato plant segmentation that combines synthetic data generation with fine-tuning of a foundation model. We model a commercial cherry tomato greenhouse and…

---

## 📅 2026-07-21

### [Multi-scale closed-loop melt pool control for LPBF via policy optimization](https://arxiv.org/abs/2607.17438v1)

- **arXiv**: `2607.17438v1`  |  **提交日期**: 2026-07-19
- **作者**: Junan Lin, Riccardo Zuliani, Baris Kavas, Markus Bambach, John Lygeros, Efe C. Balta

Laser powder bed fusion (LPBF) is a metal additive manufacturing process where temperature stabilization is of vital importance to avoid defects such as distortion and cracking. Existing control methods require manual tuning, increasing the risk of part failure when printing complex geometries. This paper introduces a dual-loop, data-driven control strategy to stabilize the surface temperature, ensuring robustness and near-optimal performance in the presence of disturbances. The proposed method integrates (i) an in-layer linear output feedback control with gains optimized through policy…

---

## 📅 2026-07-20

### [A Task-Space Receding Horizon Controller for Fast Collision Avoidance](https://arxiv.org/abs/2607.15733v1)

- **arXiv**: `2607.15733v1`  |  **提交日期**: 2026-07-17
- **作者**: Mattia Penzotti, Marco Controzzi

Real-time collision avoidance for robotic manipulators requires fast reactions to unexpected obstacle motion and lookahead to avoid becoming trapped by near-future constraints. Full model predictive control can provide this foresight, but its online cost may grow quickly with horizon length, model fidelity, and the number of active geometric constraints. Conversely, horizon-free reactive methods are computationally efficient but can be short-sighted in dynamic clutter. We present a task-space receding-horizon controller that uses a short contact-consistent rollout to generate a terminal…

---

### [Difference-Based Relational Learning for Zero-Shot Object-Goal Visual Navigation With Direct Sim-to-Real Transfer](https://arxiv.org/abs/2607.15642v1)

- **arXiv**: `2607.15642v1`  |  **提交日期**: 2026-07-17
- **作者**: Guolei Qi, Feitian Zhang

End-to-end deep reinforcement learning (DRL) for zero-shot object-goal visual navigation remains challenged by the sim-to-real gap, particularly variations in object appearance and restricted camera field-of-view (FoV). This letter proposes a Temporal Difference-Relational Network (T-DRN) for robust zero-shot sim-to-real transfer. T-DRN combines a Siamese difference-based feature extractor, which computes relational difference between the target and observed objects to produce domain-independent representations, with a dual-frame temporal buffer that preserves short-term object continuity…

---

## 📅 2026-07-17

### [SUFLECA: Scaling Up Feature Learning for CAD-to-image Alignment](https://arxiv.org/abs/2607.15058v1)

- **arXiv**: `2607.15058v1`  |  **提交日期**: 2026-07-16
- **作者**: Saad Ejaz, Miguel Fernandez-Cortizas, Javier Civera, Holger Voos, Jose Luis Sanchez-Lopez

CAD-to-image alignment aims to estimate an object's 9D pose (rotation, translation, and anisotropic scale) from a single RGB image, enabling applications in robotics and augmented reality. Recent zero-shot methods use visual foundation models to match image regions to CAD models, yet typically their correspondences are appearance-driven and degrade under occlusion or sim-to-real domain shift. To address these limitations, we introduce SUFLECA (Scaling Up Feature LEarning for CAD Alignment), a weakly-supervised framework for zero-shot CAD alignment with two key contributions. First, SUFLECA…

---

### [Reinforcement Learning for the Full Strawberry Harvesting Process: Obstacle Separation, Detachment, and Placement](https://arxiv.org/abs/2607.14708v1)

- **arXiv**: `2607.14708v1`  |  **提交日期**: 2026-07-16
- **作者**: Changyou Miao, Teng Li, Ya Xiong

Severe occlusions and deformable plant structures introduce complex contact dynamics that challenge robotic strawberry harvesting. A policy-driven reinforcement learning (RL) framework with heuristic phase coordination was developed, in which obstacle separation, fruit detachment, and placement were formulated as a sequential decision-making task. A shared interaction-aware policy generated Cartesian motions across all task phases, while lightweight heuristic logic coordinated task progression and gripper events. A shared structured observation space was used to represent target, obstacle,…

---

### [NavCMPO: Critic-Guided MeanFlow Policy Optimization for Adaptive Navigation](https://arxiv.org/abs/2607.14643v1)

- **arXiv**: `2607.14643v1`  |  **提交日期**: 2026-07-16
- **作者**: Junjie An, Yi Wu, Xiao Liu, Yiqun Zhou, Yuechen Wu, Xiaoqing Guan et al.

End-to-end diffusion-based policies have demonstrated strong performance in mapless visual navigation, but their iterative denoising process introduces substantial inference latency, while behavior cloning limits performance to the quality of expert demonstrations. We present NavCMPO, a two-stage adaptive navigation framework that combines few-step MeanFlow trajectory generation, critic-guided refinement, and reinforcement learning fine-tuning. During pre-training, an obstacle proximity prediction task encourages the visual representation to capture obstacle-aware spatial information. To…

---

### [Action QFormer: Structured Representation Shaping under Action Supervision in Vision-Language-Action Models](https://arxiv.org/abs/2607.14635v1)

- **arXiv**: `2607.14635v1`  |  **提交日期**: 2026-07-16
- **作者**: Yufeng Ji, Wenhao Tang, Haoyi Niu, Koushil Sreenath, Yi Wu, Zhongyu Li

Action supervision in vision-language-action (VLA) models is often treated as a downstream objective for learning action prediction. In this paper, we study it instead as a force that shapes inherited multimodal representations. We show that this shaping has a dual effect: it is necessary for forming action-compatible representations, but when action supervision is applied too directly to the inherited multimodal pathway, it can also destabilize representations that support language-side processing and object grounding. To address this tension, we introduce Action QFormer, a query-based…

---

## 📅 2026-07-16

### [Vision-Based Obstacle Separation for Strawberry Harvesting in Clusters Using Hierarchical Reinforcement Learning](https://arxiv.org/abs/2607.13799v1)

- **arXiv**: `2607.13799v1`  |  **提交日期**: 2026-07-15
- **作者**: Teng Li, Hanfei Shi, Chunjiang Zhao, Ya Xiong

Selective harvesting in clustered strawberry environments is challenging because ripe fruits are often occluded by surrounding unripe fruits, making direct grasping unreliable. To address this problem, this paper proposes a hierarchical reinforcement learning framework, termed VGPA, which integrates a vision-guided decision mechanism and a Progressive Adaptive Exploration Strategy (PAES) for vision-based obstacle separation and harvesting. The task was decomposed into two sequential stages: obstacle separation and target grasping. At the high level, the vision-guided mechanism improved option…

---

### [Exploratory, Communicative, and Deployable: Vision-Driven Embodied Agents for Open-World Mobile Manipulation](https://arxiv.org/abs/2607.13653v1)

- **arXiv**: `2607.13653v1`  |  **提交日期**: 2026-07-15
- **作者**: Boyu Mi, Mengchen Ma, Yifei Yao, Xing Gao, Junting Chen, Yangzi Li et al.

Real-world deployment of embodied agents requires active exploration, visual grounding, and interactive intent disambiguation. However, existing frameworks often rely on privileged simulator states or assume complete instructions, bypassing realistic deployment challenges. To bridge this gap, we present REAL, an agentic framework for open-world mobile manipulation. REAL establishes sim-to-real-consistent environment APIs without oracle perception and integrates a simulated user to enable human-in-the-loop interaction. Within this environment, we design diverse task compositions to drive data…

---

## 📅 2026-07-15

### [Robust In-Hand Manipulation via Priors in Reinforcement Learning and Mechanical Design](https://arxiv.org/abs/2607.12105v1)

- **arXiv**: `2607.12105v1`  |  **提交日期**: 2026-07-13
- **作者**: Yifei Chen, Shihan Lu, Ed Colgate, Kevin Lynch

In-hand manipulation without external sensing is challenging due to uncertainties from finger-object contacts and disturbances by gravity. While reinforcement learning has shown promise in learning complex finger gaiting, existing approaches do not prioritize maintaining well-conditioned grasps for sustained manipulation. We introduce two complementary physics priors for robust in-hand rolling: a global grasp-quality prior derived from classical grasp analysis and a local contact-geometry prior based on fingertip curvature. The grasp-quality prior is used as a dense reward-shaping term that…

---

## 📅 2026-07-14

### [A Minimalist Retargeting-Guided Reinforcement Learning Recipe for Dexterous Manipulation](https://arxiv.org/abs/2607.11874v1)

- **arXiv**: `2607.11874v1`  |  **提交日期**: 2026-07-13
- **作者**: Yunhai Feng, Natalie Leung, Jiaxuan Wang, Lujie Yang, Haozhi Qi, Preston Culbertson

Recent work in humanoid whole-body control has found success with a simple recipe: retarget human motion to robot kinematic references, then train policies via reinforcement learning (RL) to track them. But how does this recipe transfer to dexterous manipulation? The answer is not obvious, as manipulation involves complex, contact-rich dynamics and requires delicate regulation of contact modes and forces. We present REGRIND, a minimalist retargeting-guided RL pipeline that learns dexterous manipulation policies from a single human demonstration. REGRIND retargets human hand-object motion to a…

---

### [NeuralActuator: Neural Actuation Modeling for Robot Dynamics and External Force Perception](https://arxiv.org/abs/2607.11734v1)

- **arXiv**: `2607.11734v1`  |  **提交日期**: 2026-07-13
- **作者**: Zhiyang Dou, John U. Onyemelukwe, Hangxing Zhang, Heng Zhang, Minghao Guo, Yunsheng Tian et al.

Differentiable simulators have advanced policy learning and model-based control, yet actuator dynamics remain an important source of sim-to-real error. This is particularly acute on low-cost platforms, where the linear current-to-torque relation $τ= K_tI$ becomes unreliable during commanded-target tracking because of friction, hysteresis, backlash, and thermal effects. We present NeuralActuator, a neural actuator model that jointly predicts (i) a simulator-equivalent generalized-effort surrogate for trajectory propagation on low-cost servo platforms, (ii) external force with a…

---

### [Affordance-Based Manipulation Planning with Text Goals and Sim-to-Real Generalisation via Real-to-Sim Image Conversion](https://arxiv.org/abs/2607.11004v1)

- **arXiv**: `2607.11004v1`  |  **提交日期**: 2026-07-13
- **作者**: Solvi Arnold, Rin Karashima, Tadashi Adachi, Takafumi Mochizuki, Kimitoshi Yamazaki

We present a manipulation planning system based on affordance recognition and action effect prediction. The system reasons through possible futures in visual form, and evaluates candidate plans by agreement of predicted outcomes with text-based goals set at run-time, using a multi-modal goal-matching module. Positions of objects named in the goal text are tracked through predictions even when occluded, making it possible to generate action plans even when objects become occluded, or when their initial descriptors cease to identify them in future states. We further expand the system with an…

---

### [A Single Diffusion-Policy Controller for Multi-Task Block Pushing with Zero-Shot Sim-to-Real Transfer](https://arxiv.org/abs/2607.10892v1)

- **arXiv**: `2607.10892v1`  |  **提交日期**: 2026-07-12
- **作者**: Haitong Ma, Haldun Balim, Yang Hu, Bo Dai, Na Li

Diffusion policies have shown promising empirical performance in representing and learning complex maneuvers for robots using behavior cloning (BC). In this paper, we explore training diffusion policies from scratch using reinforcement learning (RL) for multi-task robotic manipulation. Specifically, we aim to train a single diffusion policy for block-pushing tasks with multiple shapes. The proposed framework features a simple policy loss function, which is a reweighted evidence lower bound used in BC-based diffusion policy training and can seamlessly serve as the policy learning module in RL…

---

### [D-SafeMPC: Diffusion-Driven Safe Model Predictive Control with Discrete-Time Control Barrier Functions](https://arxiv.org/abs/2607.10842v1)

- **arXiv**: `2607.10842v1`  |  **提交日期**: 2026-07-12
- **作者**: Erdi Sayar, Ersin Daş, Joel W. Burdick, Alois Knoll, Erdal Kayacan

A key limitation on the use of diffusion models in robotic planning is their inability to inherently enforce safety or dynamical constraints, which often results in physically infeasible or unsafe outputs. Hybrid approaches that employ model predictive control (MPC) to address this problem can be unstable, as poor trajectory initializations from the diffusion model prevent the MPC from converging to a safe and feasible solution. To overcome these challenges, we propose D-SafeMPC, which enhances the interaction between diffusion and control. Our method guides the reverse diffusion process with…

---

### [Measure the Sim-to-Real Gap: Designing an Affordable Real-World Benchmark Platform for Reinforcement Learning in AIoT Systems](https://arxiv.org/abs/2607.10309v1)

- **arXiv**: `2607.10309v1`  |  **提交日期**: 2026-07-11
- **作者**: Rongping Zhou, Omid Tavallaie, Shuaijun Chen, Albert Y. Zomaya

Reinforcement learning (RL) is commonly employed to enhance the performance of autonomous systems, including the Autonomous Internet of Things (AIoT). However, the trial-and-error nature of RL, when conducted in real-world environments, is costly and hazardous in some scenarios. Consequently, the majority of RL research is conducted in simulation. This reliance introduces challenges related to the Sim-to-Real transferability. Evaluating the Sim-to-Real algorithmic robustness and the Sim-to-Real gap is a critical prerequisite for research aimed at improving RL performance in the real world.…

---

### [PIER-Flow: Physics-Informed Efficient Rectified Flow for Real-Time Mobile Robot Navigation](https://arxiv.org/abs/2607.10288v1)

- **arXiv**: `2607.10288v1`  |  **提交日期**: 2026-07-11
- **作者**: Shibo Li, Zhongcheng Wang, Jiahe Cao, Jianhua Yang, Ke Wu

Autonomous navigation in dense and highly dynamic environments requires both physically feasible control and low-latency replanning. Optimization-based methods such as Model Predictive Control (MPC) explicitly handle robot kinematics and safety constraints, but repeated nonlinear optimization can limit real-time responsiveness. Deterministic behavior-cloning policies enable efficient inference but may fail to represent multimodal avoidance behaviors, whereas diffusion policies capture multimodality at the cost of time-consuming iterative denoising. We propose PIER-Flow (Physics-Informed…

---

## 📅 2026-07-13

### [CORAL-AUV: CFD Oriented Reinforcement Learning for Autonomous Underwater Vehicles](https://arxiv.org/abs/2607.09557v1)

- **arXiv**: `2607.09557v1`  |  **提交日期**: 2026-07-10
- **作者**: Steven Roche, Milo Van Mooy, Nathan McGuire, Levi Cai, Jonathan P. How, Yogesh Girdhar

Fine grain control and positioning of autonomous underwater vehicles (AUVs) is critical for sampling, maintenance, and survey applications. Traditional control methods for AUVs are labor intensive and are not robust to changes in the vehicle configuration or environmental conditions. Reinforcement learning (RL) promises rapid controller development while handling a range of deployment parameters via domain randomization (DR). However, DR is still limited by the capacity of the underlying simulation to model real physics. In particular, drag physics are difficult to model and are a large…

---

### [Dec-MARVEL: Decentralized Multi-Agent Exploration without Communication under Budget Constraints](https://arxiv.org/abs/2607.09060v1)

- **arXiv**: `2607.09060v1`  |  **提交日期**: 2026-07-10
- **作者**: Janghyun Cho, Jimmy Chiun, Guillaume Sartoretti, Changjoo Nam

Multi-UAV exploration is often constrained by unreliable communication, limited field-of-view sensing (e.g., lightweight onboard camera), and finite travel budgets that require each robot to reserve enough budget to return to its base. We present Dec-MARVEL, a decentralized budget-aware exploration framework for communication-free teams with directional sensing. Rather than exchanging maps, goals, or messages, each robot coordinates through its incidental observations: any teammate trajectory within its field of view serves as a coordination signal. A graph-attention actor fuses local…

---

## 📅 2026-07-10

### [Time-to-Collision Based Dynamic Obstacle Avoidance Using Pretrained Vision Models for Robots in Unstructured Environments](https://arxiv.org/abs/2607.07885v1)

- **arXiv**: `2607.07885v1`  |  **提交日期**: 2026-07-08
- **作者**: Erik Jagnandan, Mulugeta Haile, Gregory Barber, Pratik Chaudhari

Dynamic obstacle avoidance in unstructured outdoor environments remains a critical challenge for autonomous mobile robots, particularly when large-scale robot-specific training data and simulation-based policies are impractical. We present a data-efficient, interpretable method for vision-based dynamic obstacle avoidance that operates entirely on real-world data, avoiding the sim-to-real transfer problem inherent in simulation-trained policies. Our approach leverages UniDepth, a large pretrained monocular depth estimation model, to produce dense depth maps from RGB video without requiring…

---

### [Unlocking Temporal Generalization in Hamiltonian Video Dynamics Models](https://arxiv.org/abs/2607.07763v1)

- **arXiv**: `2607.07763v1`  |  **提交日期**: 2026-07-08
- **作者**: Eli Laird, Corey Clark

World models are typically trained to predict discrete-time physical dynamics with a fixed step size baked into the model weights, preventing prediction at variable temporal resolutions. This matters for hierarchical planning, sim-to-real transfer, and scientific or game-engine applications that must query the same dynamics at multiple timescales. Hamiltonian Generative Networks (HGN) offer a principled path forward, grounding predictions in a continuous-time energy function that is, in principle, independent of the observation frame rate. In practice, however, their temporal generalization…

---

## 📅 2026-07-09

### [RoboSnap: One-Shot Real-to-Sim Scene Generation for Generalizable Robot Learning and Evaluation](https://arxiv.org/abs/2607.06699v1)

- **arXiv**: `2607.06699v1`  |  **提交日期**: 2026-07-07
- **作者**: Shujie Zhang, Jingkun Yi, Weipeng Zhong, Zirui Zhou, Yangkun Zhu, Hanqing Wang et al.

Recovering real-world scenes as interactive simulation environments can enable generalizable robot learning and reproducible policy evaluation. However, constructing scenes that are both physically stable and visually faithful remains slow and expensive. In this work, we present RoboSnap, a real-to-sim framework that turns a single RGB image into a simulation-ready scene. The key idea is a layered design that separates the physics-critical interaction area from the surrounding visual context: collision-aware foreground assets are refined for stable robot interaction, while a 3D Gaussian…

---

## 📅 2026-07-08

### [WristMimic: Full-Body Humanoid Control with Wrist-Guided Manipulation](https://arxiv.org/abs/2607.06438v1)

- **arXiv**: `2607.06438v1`  |  **提交日期**: 2026-07-07
- **作者**: Wongyun Yu, Youngwoon Kim, Minsu Cho

Retargeting human object interaction demonstrations to physics based simulation requires reproducing not only body motion but also the object motion and contacts that make manipulation succeed. However, position only hand trajectories do not specify the contact forces needed to manipulate objects, and directly tracking them can overconstrain contact rich finger behavior. We introduce WristMimic, a wrist guided whole body control framework that explicitly separates contact free body motion from contact rich hand manipulation. The contact free body and wrist are guided by kinematic pose…

---

### [Learning to Throw Objects Safely in Multi-Obstacle Environments](https://arxiv.org/abs/2607.06388v1)

- **arXiv**: `2607.06388v1`  |  **提交日期**: 2026-07-07
- **作者**: Mohammadreza Kasaei, Klemen Voncina, Hamidreza Kasaei

Robotic throwing enables fast and efficient object placement beyond the robot's immediate workspace, but reliable throwing in cluttered environments remains underexplored. Existing approaches, such as TossingBot, learn throwing strategies from visual input but assume obstacle-free settings. In this paper, we address the problem of throwing objects into a target basket while avoiding obstacles placed randomly in the scene. We introduce a potential field state representation that compactly encodes both basket attraction and obstacle repulsion on a fixed-size grid, enabling reinforcement…

---

### [GraspIT: A Dataset Bridging the Sim-to-Real gap and back for Validated Grasping SE(3) Pose Generation](https://arxiv.org/abs/2607.05869v1)

- **arXiv**: `2607.05869v1`  |  **提交日期**: 2026-07-07
- **作者**: Paul Koch. Adem Karakurt, André Sers

Robust robotic grasping of novel objects requires datasets that simultaneously provide photorealistic RGB-D observations, physically validated grasp quality annotations, and a principled bridge between simulation and the real world, which existing datasets lack to provide jointly. \textbf{GraspIT} addresses this gap: tabletop scenes in NVIDIA Isaac Sim are annotated via a four-stage physical slip-test on parallel Franka Panda instances, producing trajectory-reachability checks and continuous quality scores beyond force-closure.Of ${\sim}$2.3M candidates, 83% pass as \emph{good}…

---

### [Onnes: A Physics-Grounded Multi-Agent LLM Simulator for Cryogenic Fault Diagnosis in Quantum Computing Infrastructure](https://arxiv.org/abs/2607.05805v1)

- **arXiv**: `2607.05805v1`  |  **提交日期**: 2026-07-07
- **作者**: Praneeth Narisetty, Uday Kumar Reddy Kattamanchi, Shiva Nagendra Babu Kore

Dilution refrigerators are the enabling infrastructure of superconducting quantum computers, yet their fault diagnosis is still dominated by threshold alarms that report that something is wrong, not what. We present Onnes, a physics-grounded digital-twin simulator of a dilution refrigerator (a forward physics model with a learned real-fridge noise fingerprint) that drives a live multi-agent LLM operations layer, and use it for a controlled head-to-head between a zero-shot LLM agent panel and a supervised ML classifier on cryogenic fault diagnosis. The twin couples a real dilution-cooling…

---

### [Image2Sim: Scaling Embodied Navigation via Generative Neural Simulator](https://arxiv.org/abs/2607.05765v1)

- **arXiv**: `2607.05765v1`  |  **提交日期**: 2026-07-07
- **作者**: Zihan Wang, Seungjun Lee, Yinghao Xu, Gim Hee Lee

Embodied navigation aims to build agents that interpret multimodal goals, reason in 3D space, and reach target destinations reliably in the real world. However, progress remains constrained by the lack of scalable, high-fidelity, and physically grounded interactive environments. Although real-world scanned datasets offer visual realism, they are limited by scale. In contrast, synthetic simulators scale more easily but often exhibit large sim-to-real gaps. We introduce Image2Sim, a real-time neural simulation framework that constructs high-quality interactive environments from posed RGB-D…

---

### [Athena-WBC: Capability-Aligned Policy Experts for Long-Tail Humanoid Whole-Body Control](https://arxiv.org/abs/2607.04837v2)

- **arXiv**: `2607.04837v2`  |  **提交日期**: 2026-07-06
- **作者**: Yuan Jiang, Ningyuan Zhang, Xicun Yang, Yuzhi Jiang, Jie Chen

Large-scale humanoid motion-tracking controllers are commonly improved by reallocating training effort: difficult motions are sampled more often, isolated into smaller subsets, or assigned to specialized experts. We show that this view is incomplete. In strong whole-body-control baselines, a residual set of feasible training clips remains unsolved even under targeted training, especially for high-dynamic transitions and balance-critical motions. These failures arise not only from insufficient exposure, but from a mismatch between the motion demands and the effective capability induced by the…

---

### [RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies](https://arxiv.org/abs/2607.04434v2)

- **arXiv**: `2607.04434v2`  |  **提交日期**: 2026-07-05
- **作者**: Tianxing Chen, Yue Chen, Zixuan Li, Junyuan Tang, Kailun Su, Haoran Lu et al.

Generalist robot manipulation policies have advanced rapidly, yet existing benchmarks remain limited in systematically evaluating their capabilities. Many rely on simple, short-horizon, or skill-narrow tasks with limited capability coverage, and are often conducted only in simulation or only in the real world. Simulation enables scalable feedback but misses physical deployment challenges, while real-world evaluation is costly, time-consuming, and difficult to reproduce. We introduce RoboDojo, a unified sim-and-real benchmark for comprehensive evaluation of generalist robot manipulation…

---

## 📅 2026-07-07

### [Closing the Reality Gap: Zero-Shot Sim-to-Real Deployment for Dexterous Force-Based Grasping and Manipulation](https://arxiv.org/abs/2607.04940v1)

- **arXiv**: `2607.04940v1`  |  **提交日期**: 2026-07-06
- **作者**: Zhe Zhao, Zhibin Li, Yilin Ou, Mengshi Qi

Human-like dexterous hands with multiple fingers offer human-level manipulation capabilities but remain difficult to train the control policies that can deploy on real hardware due to contact-rich physics and imperfect actuation. We present a sim-to-real reinforcement learning method that leverages dense tactile feedback combined with joint torque sensing to explicitly regulate physical interactions. To enable effective sim-to-real transfer, we introduce (i) a computationally fast tactile simulation that computes distances between dense virtual tactile units and the object via parallel…

---

### [Athena-WBC: Capability-Aligned Policy Experts for Long-Tail Humanoid Whole-Body Control](https://arxiv.org/abs/2607.04837v1)

- **arXiv**: `2607.04837v1`  |  **提交日期**: 2026-07-06
- **作者**: Yuan Jiang, Ningyuan Zhang, Xicun Yang, Shidi Li, Yuzhi Jiang, Zhiyi Rong et al.

Large-scale humanoid motion-tracking controllers are commonly improved by reallocating training effort: difficult motions are sampled more often, isolated into smaller subsets, or assigned to specialized experts. We show that this view is incomplete. In strong whole-body-control baselines, a residual set of feasible training clips remains unsolved even under targeted training, especially for high-dynamic transitions and balance-critical motions. These failures arise not only from insufficient exposure, but from a mismatch between the motion demands and the effective capability induced by the…

---

### [SILO: Simulation-in-the-Loop Sim-to-Real Transfer for Multi-Stage Cable Routing](https://arxiv.org/abs/2607.04616v1)

- **arXiv**: `2607.04616v1`  |  **提交日期**: 2026-07-06
- **作者**: Stone Tao, Jie Xu, Hesam Rabeti, Yashraj Narang, Yijie Guo, Iretiayo Akinola

Linear-deformable manipulation remains challenging due to the complex deformations of objects such as cables and ropes. Prior data-driven approaches, particularly imitation learning, have shown some promise in narrowly defined settings but typically require thousands of demonstrations for specific tasks and cable types, limiting scalability and generalization. We introduce a sim-to-real reinforcement learning (RL) framework for multi-stage cable routing that leverages GPU-parallelized simulation to approximate linear deformable behaviors. Training across thousands of parallel simulations…

---

### [Mask2Real-WM: Segmentation Masks as a Sim-to-Real Bridge for Controllable Dexterous World Models](https://arxiv.org/abs/2607.04546v1)

- **arXiv**: `2607.04546v1`  |  **提交日期**: 2026-07-05
- **作者**: Riccardo O. Feingold, Davide Liconti, Chenyu Yang, Robert K. Katzschmann

Action-conditioned world models allow robots to predict the future consequences of candidate actions without additional physical interaction, supporting policy evaluation, planning, and data augmentation. We present Mask2Real-WM, a two-stage action-conditioned world model for dexterous manipulation that decouples pixel prediction into a dynamics model and a rendering model. The dynamics model predicts future segmentation masks from past masks and 23-DoF action sequences. The rendering model maps the predicted masks to photorealistic RGB using a ControlNet-augmented Stable Video Diffusion…

---

### [CCFM: Collision-Constrained Flow Matching for Safety-Critical Scenario Generation](https://arxiv.org/abs/2607.04451v1)

- **arXiv**: `2607.04451v1`  |  **提交日期**: 2026-07-05
- **作者**: Ke Li, Kaidi Liang, Yuxin Ding, Debojyoti Biswas, Xianbiao Hu, Ruwen Qin

Evaluation of autonomous vehicle (AV) planners in safety-critical closed-loop simulation is essential for real-world deployment. However, generating controllable safety-critical scenarios remains challenging. Existing approaches use soft guidance that provides only probabilistic preferences and cannot guarantee the satisfaction of geometric and severity constraints associated with specific collision types. We introduce Collision-Constrained Flow Matching (CCFM), a novel framework that guarantees precise collision control through hard physical constraints. CCFM consists of three key…

---

### [RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies](https://arxiv.org/abs/2607.04434v1)

- **arXiv**: `2607.04434v1`  |  **提交日期**: 2026-07-05
- **作者**: Tianxing Chen, Yue Chen, Zixuan Li, Junyuan Tang, Kailun Su, Weijie Wan et al.

Generalist robot manipulation policies have advanced rapidly, yet existing benchmarks remain limited in systematically evaluating their capabilities. Many rely on simple, short-horizon, or skill-narrow tasks with limited capability coverage, and are often conducted only in simulation or only in the real world. Simulation enables scalable feedback but misses physical deployment challenges, while real-world evaluation is costly, time-consuming, and difficult to reproduce. We introduce RoboDojo, a unified sim-and-real benchmark for comprehensive evaluation of generalist robot manipulation…

---

## 📅 2026-07-03

### [Actuator Reality Shaping for Zero-Shot Sim-to-Real Robot Learning](https://arxiv.org/abs/2607.02205v1)

- **arXiv**: `2607.02205v1`  |  **提交日期**: 2026-07-02
- **作者**: Satoshi Yamamori, Koji Ishihara, Kentaro Minamikawa, Kiyoharu Ohomori, Taiyo Yazaki, Norikazu Sugimoto et al.

Sim-to-real transfer in robot learning is often limited by discrepancies between the ideal actuator dynamics assumed during policy training and the nonlinear, hardware-dependent behavior of physical motors. While conventional approaches attempt to bridge this gap by increasing simulator fidelity through system identification, domain randomization, or learned actuator models, we introduce an alternative paradigm: actuator reality shaping. Instead of modifying the simulator to match the real world, our method shapes the closed-loop behavior of physical actuators to match the idealized…

---

### [Multi-Rate Nonlinear Model Predictive Control for Wall-Supported Bipedal Locomotion of Quadrupedal Robots](https://arxiv.org/abs/2607.01574v1)

- **arXiv**: `2607.01574v1`  |  **提交日期**: 2026-07-02
- **作者**: Taizoon Chunawala, Jeeseop Kim, Kaveh Akbari Hamed

This paper presents a novel layered planning and control framework based on multi-rate nonlinear model predictive control (MR-NMPC) that enables quadrupedal robots to perform hybrid bipedal locomotion with wall-assisted support in constrained environments. Real-time trajectory optimization for this locomotion presents significant challenges, as the controller must simultaneously plan for both the contact points and the continuous trajectories of the robot's center of mass (CoM) and orientation within the robot's nonlinear dynamics while accounting for unilateral contact constraints,…

---

## 📅 2026-07-02

### [A Data-Enabled Primal-Dual Approach for Policy Learning with SDP Formulations](https://arxiv.org/abs/2607.00644v1)

- **arXiv**: `2607.00644v1`  |  **提交日期**: 2026-07-01
- **作者**: Han Wang, Feiran Zhao, Florian Dorfler

This paper develops a data-enabled primal-dual framework for learning optimal control policies for unknown linear discrete-time systems from online data. The proposed approach views the data-dependent control synthesis problem as a time-varying semidefinite program (SDP) whose coefficients are recursively updated from online closed-loop measurements. Instead of repeatedly solving a full SDP as new data arrive, the policy is updated online through lightweight primal-dual iterations, each consisting of a linear equation solve and a projection onto the positive semidefinite cone. The framework…

---

### [[Preprint] Dynamic Modeling, Gait Synthesis, and Control of a Novel Subsurface Bore Propagator](https://arxiv.org/abs/2607.00569v1)

- **arXiv**: `2607.00569v1`  |  **提交日期**: 2026-07-01
- **作者**: Lina van Brügge, Shruti Kotpalliwar, Anton Koval, Akshit Saradagi, George Nikolakopoulos

In this article, we present dynamic modeling, gait synthesis, and feedback control design for a modular novel subsurface robot, designed for human-free subsurface exploration and excavation. The subsurface propagator design is based on two major aspects: 1) anchor and propel movement like an earthworm and 2) excavation similar to tunnel boring machines. This design is decoupled into five separate modules: one drill head to excavate and create cavity for propagation, two modules to anchor the robot, and two modules to enable propagation of the body. In order to design a controller for each of…

---

### [ASPIRE: Agentic /Skills Discovery for Robotics](https://arxiv.org/abs/2607.00272v1)

- **arXiv**: `2607.00272v1`  |  **提交日期**: 2026-06-30
- **作者**: Runyu Lu, Yubo Wu, Ethan Kou, Letian Fu, Wenli Xiao, Ajay Mandlekar et al.

Traditional robot programming is challenging: it requires orchestrating multimodal perception, managing physical contact dynamics, and handling diverse configurations and execution failures. We introduce ASPIRE (Agentic Skill Programming through Iterative Robot Exploration), a continual learning system that autonomously writes and refines robot control programs in a code-as-policy paradigm while compounding experience into a reusable skill library. ASPIRE discovers skills that persist across tasks, simulation and real-world settings, and embodiments. It operates in an open-ended loop with…

---

### [3D Point World Models: Point Completion Enables More Accurate Dynamics Learning](https://arxiv.org/abs/2607.00148v1)

- **arXiv**: `2607.00148v1`  |  **提交日期**: 2026-06-30
- **作者**: Skand Peri, Hung Nguyen, Chanho Kim, Li Fuxin, Stefan Lee

Learning predictive models of the world enables robotic control through planning, potentially allowing robots to improvise solutions on new tasks. However, large video-based dynamics models lack explicit 3D spatial structure and suffer from geometrically inconsistent long-term rollouts with compounding errors. Emerging 3D dynamics models based on partial point clouds improve geometric consistency but remain sensitive to occlusions and accumulated prediction drift. To address these challenges, we present 3D Point World Models (3DPWM) - a task-agnostic world model that operates entirely in 3D…

---

### [A Synthetic-Driven Vision System for Assembly Step Recognition](https://arxiv.org/abs/2607.00129v1)

- **arXiv**: `2607.00129v1`  |  **提交日期**: 2026-06-30
- **作者**: Hui Zhang, Xuanang Lei, Rui Wang, Julian Ferchow, Mirko Meboldt

Quality control in industrial assembly is essential, and real-time monitoring of the assembly process is crucial for preventing costly defects and ensuring production reliability. Vision-based automated inspection offers a powerful solution for such real-time monitoring. However, due to the specialized industrial components and processes, training these models typically relies on task-specific real-world data, which is costly and labor-intensive to collect and annotate. In this paper, we propose a system that automatically generates realistic assembly sequences and further trains real-time…

---

### [Warp RL: Reshaping Base Policy Distributions for Dynamics Adaptation](https://arxiv.org/abs/2606.31043v2)

- **arXiv**: `2606.31043v2`  |  **提交日期**: 2026-06-30
- **作者**: Ethan Hirschowitz, Fabio Ramos

Residual reinforcement learning adapts a pretrained robot policy by learning an additive correction to its actions. While effective when adaptation amounts to shifting the base policy's action distribution, additive corrections cannot change the distribution's shape, scale, or state-dependent geometry -- limitations we formalize as wrong variance, miscalibrated confidence, and non-uniform correction. We show that these matter under dynamics shift: when the base distribution is geometrically mismatched to the shifted system, residual correction can underperform even the unadapted policy. We…

---

## 📅 2026-07-01

### [OopsieVerse: A Safety Benchmark with Damage-Aware Simulation for Robot Manipulation](https://arxiv.org/abs/2606.31993v1)

- **arXiv**: `2606.31993v1`  |  **提交日期**: 2026-06-30
- **作者**: Arnav Balaji, Arpit Bahety, Sriniket Ambatipudi, Daniel Lam, Junhong Xu, Roberto Martín-Martín

While robotic manipulation capabilities have advanced rapidly, physical safety remains a major barrier to deploying household robots: task success is insufficient if the robot damages itself or its surroundings. Simulation offers a harm-free alternative to costly and dangerous real-world training and evaluation, yet existing simulators lack general mechanisms to detect, quantify, and represent damage. To address this gap, we introduce OOPSIEVERSE, a unified simulation framework and benchmark for damage-aware household manipulation. OOPSIEVERSE provides damage as an explicit,…

---

### [SENSE-VAD: Sentient and Semantic Video Anomaly Detection for Autonomous Driving](https://arxiv.org/abs/2606.31875v1)

- **arXiv**: `2606.31875v1`  |  **提交日期**: 2026-06-30
- **作者**: Nghia T. Nguyen, Lokman Bekit, Yasin Yilmaz

Autonomous vehicles (AVs) must navigate not only motion-based hazards but also socially complex situations whose danger is constituted by inter-agent relationships rather than movement statistics alone. A child running away from a guardian, a person being carried by another, or a pursuer chasing a pedestrian across a sidewalk are all anomalous in social context, yet none produces an obvious motion signal that current anomaly detectors are equipped to flag. We introduce SENSE-VAD, the first synthetic video anomaly detection benchmark for autonomous driving explicitly designed around socially…

---

### [Efficient Sim-to-Real Transfer of World-Action Models from Synthetic Priors](https://arxiv.org/abs/2606.31101v1)

- **arXiv**: `2606.31101v1`  |  **提交日期**: 2026-06-30
- **作者**: Zixing Wang, Kausik Sivakumar, Jinghuan Shang, Yafei Hu, Zhaoming Xie, Ran Gong et al.

Bridging the sim-to-real gap is a core challenge in deploying learned manipulation policies. Sim-to-real learning is attractive because it can replace expensive real robot demonstrations with scalable synthetic data, yet world-action models have not previously been shown to transfer from simulation to real robotic manipulation. We study whether a world-action model can be trained from synthetic priors and deployed zero-shot in the real world. To this end, we build upon Cosmos Policy, a video diffusion model adapted for visuomotor control. We construct simulation environments with extensive…

---

### [Warp RL: Reshaping Base Policy Distributions for Dynamics Adaptation](https://arxiv.org/abs/2606.31043v1)

- **arXiv**: `2606.31043v1`  |  **提交日期**: 2026-06-30
- **作者**: Ethan Hirschowitz, Fabio Ramos

Residual reinforcement learning adapts a pretrained robot policy by learning an additive correction to its actions. While effective when adaptation amounts to shifting the base policy's action distribution, additive corrections cannot change the distribution's shape, scale, or state-dependent geometry -- limitations we formalize as wrong variance, miscalibrated confidence, and non-uniform correction. We show that these matter under dynamics shift: when the base distribution is geometrically mismatched to the shifted system, residual correction can underperform even the unadapted policy. We…

---

## 📅 2026-06-30

### [VLK: Learning Humanoid Loco-Manipulation from Synthetic Interactions in Reconstructed Scenes](https://arxiv.org/abs/2606.30645v1)

- **arXiv**: `2606.30645v1`  |  **提交日期**: 2026-06-29
- **作者**: Yen-Jen Wang, Jiaman Li, Sirui Chen, Takara E. Truong, Pei Xu, Pieter Abbeel et al.

Perception-based humanoid loco-manipulation requires connecting egocentric observations and task instructions to whole-body motion. Learning this mapping requires synchronized egocentric images, language commands, and robot-compatible kinematic trajectories, yet no existing data source provides this complete tuple at scale. We address this bottleneck by generating vision-language-kinematics (VLK) supervision synthetically in reconstructed scenes. Our pipeline leverages 3D Gaussian Splatting to reconstruct metric-scale indoor environments, synthesizes navigation and object-interaction…

---

### [OmniCoT: A Benchmark for Global and Multi-Step Panoramic Reasoning](https://arxiv.org/abs/2606.30378v1)

- **arXiv**: `2606.30378v1`  |  **提交日期**: 2026-06-29
- **作者**: Haocong He, Chenfei Liao, Zichen Wen, Zihao Dongfang, Xu Zheng, Bin Ren et al.

Multimodal Large Language Models (MLLMs) have demonstrated promising spatial reasoning capabilities, while these abilities remain underexplored in the emerging visual modality of panoramic imagery. The full 360°$\times$180° field of view of panoramas essentially supports complex global multi-step reasoning, which is also the fundamental advantage of panoramas in applications such as embodied intelligence. However, existing panoramic benchmarks largely focus on simplistic queries that rely on local cues or single-/few-step reasoning, thereby ignoring the fundamental advantage of panoramas and…

---

### [ReactiveBFM: Reactive Closed-Loop Motion Planning Towards Universal Humanoid Whole-Body Control](https://arxiv.org/abs/2606.30362v1)

- **arXiv**: `2606.30362v1`  |  **提交日期**: 2026-06-29
- **作者**: Xiao Chen, Weishuai Zeng, Xiaojie Niu, Zirui Wang, Jianan Li, Huayi Wang et al.

While current Behavior Foundation Models (BFMs) provide robust control priors for humanoids, they only execute pre-defined reference motions. As a result, they are vulnerable to environmental shifts and incapable of reactive whole-body coordination. Naively cascading them with generative motion planners fails to achieve true reactivity, as inevitable tracking discrepancies induce fatal cumulative exposure bias. To bridge this gap, we propose ReactiveBFM, a real-time closed-loop planning-control framework. At its core, we effectively mitigate exposure bias via a scheduled prefix sampling…

---

### [ConCent: Contact-Centric Real-to-Sim-to-Real Learning from One Demonstration](https://arxiv.org/abs/2606.30268v1)

- **arXiv**: `2606.30268v1`  |  **提交日期**: 2026-06-29
- **作者**: Heecheol Kim, Namiko Saito, Katsushi Ikeuchi, Yasuyuki Matsushita

Sim-to-real policy transfer -- deploying policies trained in simulation in the real world -- is a promising paradigm for scaling robot manipulation without large-scale real-world data. However, transferring simulation-trained policies remains challenging due to discrepancies in contact dynamics -- particularly in contact-rich tasks where subtle differences can alter task outcomes entirely. Because interaction between the manipulated object and the environment is mediated through contact, task success depends on accurately reproducing task-relevant contacts. Accordingly, in manipulation,…

---

### [Domain Adaptation with Adaptive Imagination for Visual Reinforcement Learning under Limited Target Data](https://arxiv.org/abs/2606.30192v1)

- **arXiv**: `2606.30192v1`  |  **提交日期**: 2026-06-29
- **作者**: Hyunwoo Park, Sang-Hyun Lee

Sim-to-real transfer remains a major obstacle for reinforcement learning (RL), especially for vision-based control where image observations exacerbate the state-distribution shift between simulation and the real world. Domain adaptation (DA) is a promising remedy for this challenge. Prior sim-to-real DA works have demonstrated encouraging results, yet these approaches typically assume substantially more target data, which is not available in practice. Indeed, their performance degrades significantly when the target data budget is reduced. To address this challenge, we propose AIDA (Adaptive…

---

### [SA-VLA: State-aware tokenizer for improving Vision-Language-Action Models' performance](https://arxiv.org/abs/2606.30113v1)

- **arXiv**: `2606.30113v1`  |  **提交日期**: 2026-06-29
- **作者**: Tengyue Jiang, Chunpu Xu, Jiayue Kang, Yao Mu

Discrete action tokenization provides a compact interface for autoregressive VLA policies, but accurately recovering continuous robot actions from discrete codes remains challenging. Existing tokenizers typically map each discrete code to a fixed continuous action prototype, ignoring the robot's current proprioceptive state. This limitation is particularly pronounced in manipulation, where the same action token may require different continuous controls under different joint configurations, object poses, and contact conditions. We therefore propose SA-VLA, a state-aware action tokenizer that…

---

### [FalconTrack: Photorealistic Auto-Labeled Perception and Physics-Aware Vision-Based Aerial Tracking](https://arxiv.org/abs/2606.29783v1)

- **arXiv**: `2606.29783v1`  |  **提交日期**: 2026-06-29
- **作者**: Yan Miao, Karteek Gandiboyina, Noah Giles, Hideki Okamoto, Bardh Hoxha, Georgios Fainekos et al.

Vision-based aerial tracking is critical in GPS-denied environments. Reliable perception for tracking depends on large-scale labeled data, yet most photorealistic datasets rely on heavy manual annotation and are time-consuming to produce. We present FalconTrack, a unified perception-and-tracking framework that (i) leverages a photorealistic editable simulator for automated label generation and (ii) combines multi-head perception with physics-aware tracking for zero-shot sim-to-real transfer. FalconTrack provides an automated labeling pipeline in a Gaussian Splatting simulator that isolates…

---

### [CORE Planner: Contextual-memory Oriented Reinforcement-learning in Unknown Environments for Robot Navigation](https://arxiv.org/abs/2606.29222v1)

- **arXiv**: `2606.29222v1`  |  **提交日期**: 2026-06-28
- **作者**: Jintao Kong, Zhihao Zhang, Weihuang Chen, Liming Chen, Zhongyu Guo, Shuaiyu Liu et al.

Autonomous navigation in unknown environments requires a robot to efficiently reach a predefined goal while exploring without prior maps. Although progress has been made in this area, most existing works still rely on traditional planning methods with hand-crafted rules, while learning-based methods often suffer from limited environmental memory and challenges in simulation-to-real (sim-to-real) transfer. To overcome these limitations, we propose a Contextual-memory Oriented Reinforcement-learning (CORE) planner for robot navigation in unknown environments. The proposed CORE planner…

---

### [Physics Models for Sim-to-Real Transfer in Professional-Level Robot Table Tennis](https://arxiv.org/abs/2606.28805v1)

- **arXiv**: `2606.28805v1`  |  **提交日期**: 2026-06-27
- **作者**: Christian Conti, Bilan Yang, Alexander Sigrist, Lorenzo Miele, Yamen Saraiji, Peter Dürr et al.

At competitive speeds and spins, a table tennis ball follows complex, counterintuitive trajectories that a robot must track and precisely counter within fractions of a second. Training a reinforcement learning policy capable of these skills is prohibitively expensive and dangerous in the real world, making high-fidelity simulation essential. Transferability of such policies, however, critically depends on how faithfully the simulation captures real-world dynamics--a requirement made even more stringent by the adversarial nature of the game, where any regime in which a model fails to…

---

## 📅 2026-06-27

### [VibeAct: Vibration to Actions for Contact-Rich Reactive Robot Dexterity](https://arxiv.org/abs/2606.27344v1)

- **arXiv**: `2606.27344v1`  |  **提交日期**: 2026-06-25
- **作者**: Yuemin Mao, Uksang Yoo, Jean Oh, Jonathan Francis, Jeffrey Ichnowski

Dexterous manipulation depends on contact events that are fast, local, and often visually occluded. Piezoelectric microphones offer a compact and high-bandwidth way to sense these interactions, but the resulting vibro-acoustic signals are difficult to simulate faithfully enough for end-to-end sim-to-real policy learning on dexterous robot hands. We propose VibeAct, a framework that bridges real vibrotactile sensing and simulation-based reinforcement learning through a shared physical representation of contact and slip. In the real world, we embed piezoelectric microphones into a dexterous…

---

### [Learning to Fold: prizewinning solution at LeHome Challenge 2026 (1st place online, 2nd offline)](https://arxiv.org/abs/2606.27163v1)

- **arXiv**: `2606.27163v1`  |  **提交日期**: 2026-06-25
- **作者**: Ilia Larchenko

I describe my solution to the LeHome Challenge 2026, an ICRA 2026 competition on bimanual garment folding. The system placed 1st of 62 teams in the online (simulation) round and 2nd in the real-world final. It improves a vision-language-action (VLA) policy with a reinforcement-learning loop. The policy is its own value function: the same network that predicts actions also predicts success, progress, and a few task-relevant future quantities, and those predictions drive advantage estimation, live failure detection, and candidate selection. The work mostly recombines existing RL ideas with…

---

### [RobOralScan: Learning Active Intraoral Scanning for Robotic Dental Reconstruction](https://arxiv.org/abs/2606.26955v1)

- **arXiv**: `2606.26955v1`  |  **提交日期**: 2026-06-25
- **作者**: Jinhyung Lee, Haeun Yun, Siwon Kim, Gihyun Baek, Sungho Moon, Sehyun Hwang et al.

Intraoral scanning is widely used for digital optical impressions in prosthodontic, implant, and orthodontic treatment, but full-arch and long-span scanning remain labor-intensive tasks with limited automation. In the confined oral cavity, operators must continuously adjust scanner motion while accumulating narrow field-of-view observations, making reconstruction quality sensitive to missing tooth surfaces and operator workload. We propose RobOralScan, which, to the best of our knowledge, is the first reinforcement learning (RL)-based pipeline for robotic automatic intraoral scanning.…

---

### [IDEA: Insensitive to Dynamics Mismatch via Effect Alignment for Sim-to-Real Transfer in Multi-Agent Control](https://arxiv.org/abs/2606.26575v1)

- **arXiv**: `2606.26575v1`  |  **提交日期**: 2026-06-25
- **作者**: Chenlong Liu, Zhuohui Zhang, Xinyan Chen, Zhipeng Wang, Bin Cheng, Bin He

Complex multi-agent control tasks remain challenging for traditional rule-based and model-based approaches, motivating the adoption of learning-based methods. However, learning-based methods often struggle with sim-to-real transfer because they rely on accurate dynamics modeling or system identification and learn policies in low-level control spaces that are highly sensitive to dynamics mismatch, making them costly and fragile in complex environments. To address this issue, we propose a sim-to-real method for multi-agent control, which is insensitive to dynamics mismatch via effect alignment.…

---

### [Play2Perfect: What Matters in Dexterous Play Pretraining for Precise Assembly?](https://arxiv.org/abs/2606.26428v1)

- **arXiv**: `2606.26428v1`  |  **提交日期**: 2026-06-24
- **作者**: Tyler Ga Wei Lum, Kushal Kedia, C. Karen Liu, Jeannette Bohg

Multi-fingered robots promise the speed and dexterity of human hands, yet challenging problems such as precise assembly have remained out of reach. These tasks are contact-rich, making data collection for imitation learning difficult, and sparse-reward, making direct exploration with reinforcement learning (RL) intractable. Consequently, prior work has made progress by structuring the problem with specialized grippers, tool attachments, and environment fixtures. In this work, we argue that before a robot can perfect precise assembly, it must first learn to play. We further ask the question:…

---

### [Cross-View Variance Correlation in Path-Traced Stereo:A Hidden Shortcut in Synthetic Training Data](https://arxiv.org/abs/2606.25483v1)

- **arXiv**: `2606.25483v1`  |  **提交日期**: 2026-06-24
- **作者**: Po-Ting Lin

Path-traced synthetic stereo data underlie a large fraction of modern disparity-estimation training pipelines. We report a previously unrecognised property of such data: while the Monte Carlo (MC) noise streams of the two cameras are statistically independent, the underlying \emph{variance fields} -- deterministic per-pixel functions of the rendering integrand -- are highly correlated once aligned by the ground-truth disparity warp. Across 20 scenes rendered with Mitsuba~3, the warped Pearson correlation reaches $ρ{=}0.754{\pm}0.016$ across 20 scenes at $\mathrm{SPP}{=}512$, and on a…

---

### [DynaMOMA: Instantaneous Prediction of Grasp Poses for Mobile Manipulation of Dynamic Objects](https://arxiv.org/abs/2606.25295v1)

- **arXiv**: `2606.25295v1`  |  **提交日期**: 2026-06-24
- **作者**: Zhinan Yu, Junyan Xu, Jiazhao Zhang, Zheng Qin, Yijie Tang, Yuhang Huang et al.

Mobile manipulation is a fundamental robotics task and has advanced rapidly in recent years, enabling robots to navigate, reach, and interact with objects in complex environments. However, mobile manipulation of dynamic objects remains highly challenging, as robots must coordinate the mobile base and arm while adapting to continuously evolving target poses. A key challenge lies in predicting temporally consistent short-horizon grasp trajectories from dynamic observations. In this work, we propose \ours{}, a dynamic mobile manipulation framework that couples instantaneous grasp trajectory…

---

