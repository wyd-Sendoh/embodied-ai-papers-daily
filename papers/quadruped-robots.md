# 四足机器人 (Quadruped Robots)

_自动追踪 arXiv 最新论文，最新更新在最上方。_

## 📅 2027-01-01

### [Real-Time Stereo Visual Odometry with Learned Stereo Edges on Sparse Patches](https://arxiv.org/abs/2612.50580v1)

- **arXiv**: `2612.50580v1`  |  **提交日期**: 2026-12-31
- **作者**: Tolga Demirdal, Bora Güneş, Arda Alnıak, Afşar Saranlı, M. Mert Ankaralı, Sinan Kalkan et al.

Deep Patch Visual Odometry (DPVO) has shown that tracking a sparse set of image patches with a recurrent network yields accurate camera motion at a fraction of the cost of dense optical flow. As a monocular method, however, it cannot recover metric scale. In this paper, we present OGAM-VO, a learned stereo visual odometry system that extends sparse patch tracking to a calibrated stereo pair. For each patch, we introduce a single additional correspondence in the right image of the same stereo pair, which makes metric scale and patch depth observable without camera motion. Previous systems…

---

### [KalmanAgent: Prediction and Update for Autonomous Dynamic Robotic Manipulation](https://arxiv.org/abs/2612.50234v1)

- **arXiv**: `2612.50234v1`  |  **提交日期**: 2026-12-31
- **作者**: Qijin Song, Weibang Bai

General-purpose robotic agents face significant end-to-end latency when performing dynamic manipulation, spanning from target observation capture to gripper closure. Targets move continuously throughout perception, reasoning, and execution, so grasps planned from stale observations frequently fail. This creates a core decision challenge for the agent, which needs to judge both when to acquire additional observations and when to commit to interception. We introduce KalmanAgent, a training-free framework that adapts the prediction and update principle of Kalman filtering to a frozen…

---

### [QR-DOV: A DeepONet-Aided Unscented Kalman Filter for Quadrupedal Robot Navigation](https://arxiv.org/abs/2612.50035v1)

- **arXiv**: `2612.50035v1`  |  **提交日期**: 2026-12-31
- **作者**: Gal Versano, Itzik Klein

Legged robots often operate in environments where GNSS is unavailable (such as indoors or underground) and where other sensors, such as cameras and LiDAR, suffer from degraded performance due to challenging operational conditions (e.g., darkness, dust, or high dynamics). Under these conditions, navigation relies solely on inertial sensors and leg odometry. In the latter, velocity measurements are corrupted by contact detection errors, foot deformation, and kinematic model inaccuracies, causing position error to accumulate with traveled distance. To enhance leg odometry performance, we propose…

---

## 📅 2026-12-31

### [More is different: Asymmetric kinematics unlocks scaling law of agile multi-legged locomotion](https://arxiv.org/abs/2612.48841v1)

- **arXiv**: `2612.48841v1`  |  **提交日期**: 2026-12-30
- **作者**: Jackson Habala, Chen Mo, Guijing Duan, Andrei Zamfiroiu, Xiyuan Wang, Sihan Wang et al.

Animals with six or more legs constitute much of terrestrial animal diversity, yet the pursuit of agility in robotics has largely focused on machines with two or four legs. The benefits of additional legs are commonly attributed to stability and robustness, leaving fundamental questions unresolved: Can additional legs make robots faster and more adaptable, and how do these benefits depend on environmental conditions? Here, we develop a physics-designed control framework integrating geometric and statistical mechanics to uncover controllers that emerge with increasing morphological complexity.…

---

### [Many-Legged Morphology Enables Dynamic Robotic Climbing](https://arxiv.org/abs/2612.48389v1)

- **arXiv**: `2612.48389v1`  |  **提交日期**: 2026-12-30
- **作者**: Massimiliano Iaschi, Jianfeng Lin, Tianyu Wang, Juntao He, Aleksandar Boskovic, Lorenzo Dolfi et al.

A wide variety of climbing robots have been developed for locomotion across different surfaces. Despite substantial progress, at the kilogram scale, combining terrestrial versatility with simplicity in mechanics and control remains challenging. Moreover, most existing platforms rely on relatively few supporting limbs, making local attachment loss potentially destabilizing and often motivating conservative quasi-static locomotion. Inspired by the performance of elongate many-legged robots on complex terrestrial terrains, we hypothesize that their elongated, low-profile geometry and spatially…

---

### [RigSDF: Real-Time Signed Distance Fields for Skinned Articulated Rigs](https://arxiv.org/abs/2612.48117v1)

- **arXiv**: `2612.48117v1`  |  **提交日期**: 2026-12-30
- **作者**: Hunor Laczkó, Meysam Madadi, Sergio Escalera, Hugo Bertiche Argila, Thabo Beeler

Articulated characters continually change pose as they interact with one another and their surroundings. To keep these interactions plausible, a system must tell when surfaces meet and how they should move apart. Collision and contact queries need that information quickly. A signed distance field reports both distance to a surface and which side a point lies on, but a skinned rig defines a deforming surface rather than providing these quantities directly. Mesh queries must re-skin it and update a bounding volume hierarchy (BVH) every frame, while learned body fields require motion-capture…

---

### [OpenMotion: Open Infrastructure for Building and Benchmarking Legged Controllers](https://arxiv.org/abs/2612.47947v1)

- **arXiv**: `2612.47947v1`  |  **提交日期**: 2026-12-30
- **作者**: Philip Niu, Xiaofeng Han, Sylvie Pan, Yang Wang

Choosing a controller for a legged robot requires knowing how it performs on the intended task. Comparing controllers is difficult when each study uses a different robot model, command interface or definition of success. We present OpenMotion, an open framework for building, reusing and evaluating legged controllers under common test conditions. For analytical feedback, model-based optimization, reinforcement learning and motion imitation, OpenMotion specifies what each controller observes and how its outputs drive the robot. These specifications let researchers exchange compatible…

---

### [EgoHID: Video-based Human Identification from an Egocentric Perspective](https://arxiv.org/abs/2612.47925v1)

- **arXiv**: `2612.47925v1`  |  **提交日期**: 2026-12-30
- **作者**: Shiwen Cao, Chuanfu Shen, Zirui Zhou, Lingfei Li, Manuel J. Marín-Jiménez, Shiqi Yu

Embodied robots extend human identification from fixed cameras to locating and identifying a target user online in crowds. Perceiving crowds from a moving egocentric view brings three challenges: invisible faces, clothing changes, and frequent occlusions. Image-based person search locates and identifies targets in scenes, but relies on single-frame appearance and fails under these challenges. Video-based methods accumulate clothes-invariant shape and motion cues across frames, yet existing video ReID and gait methods only match pre-cropped clips without multi-person localization, as prior…

---

### [Beyond Redundancy: A Learned Rigid-Body Motion Prior as a Safety Net for Odometry](https://arxiv.org/abs/2612.47924v1)

- **arXiv**: `2612.47924v1`  |  **提交日期**: 2026-12-30
- **作者**: Wei Chen, Sheng Liu, Erwei Yin

Robust trajectory estimation is crucial for autonomous robot localization under aggressive motion and unreliable sensing. Existing odometry systems often drift in dynamic environments, such as under illumination variations, in low-texture settings, or during aggressive maneuvers. Classical redundancy-based methods struggle with unmodeled dynamic disturbances and transient total outages. In contrast, learning-based remedies often incur prohibitive latency and negative transfer that corrupts otherwise healthy front-ends. To address these challenges, we present MotionShield, a plug-and-play…

---

### [StreamDNA: Zero-Retrain Scaling, Activity-Normalized Plasticity, and Event-Driven Metabolic Digital Phylogeny from a 1-KB Two-Cell Genome](https://arxiv.org/abs/2612.47639v1)

- **arXiv**: `2612.47639v1`  |  **提交日期**: 2026-12-30
- **作者**: Yaonan Qu

Can an evolved local learning rule transfer to larger networks and unfamiliar bodies without retraining? We study five generations of StreamDNA using three evolutionary seeds per arm. Widening a frozen 2,560-byte rule from 64 to 2,048 units per hidden layer raises vision accuracy from 74.5% to 100.0% and distractor memory from 58.3% to 93.1%. Dual eligibility traces support 15-step one-shot attribution even after removing a motor gate and a consolidation multiplier (62.5 +/- 23.3%, mean +/- sample SD). We then evolve a vertex and an edge rule across six simulated 2D environments. With…

---

### [Where There's a Preference, There's a Way: Embodiment-Aware, Language-Guided Off-Road Planning](https://arxiv.org/abs/2612.47557v1)

- **arXiv**: `2612.47557v1`  |  **提交日期**: 2026-12-30
- **作者**: Pranay Meshram, Jillian Manjarrez Guerrero, Chengxi Luo, Souma Chowdhury, Chen Wang, Ehsan Esfahani et al.

After a storm, an operator asks a robot to avoid a waterlogged meadow on its way to a damaged culvert. The same detour can be slower or riskier for a wheeled robot than for a quadruped. To choose between crossing the meadow and taking the detour, our language-guided planner PREFER (Preference-conditioned Reasoning over Embodiment Features for Efficient Routing) weighs the operator's local terrain preference against whole-route objectives, such as minimizing travel time for the intended robot. It learns how to score routes from alternatives for each request, without optimal demonstrations. How…

---

### [When the Ground Gives Way: Closed-Loop Foothold Planning with Predicted Foot Placement and Contact-Guided Recovery](https://arxiv.org/abs/2612.47421v1)

- **arXiv**: `2612.47421v1`  |  **提交日期**: 2026-12-29
- **作者**: Hao Zhang, Yuping Yan, Yitian Hong, Luying Feng, Tianhong Wang, Fengqi Dai et al.

A foothold that appears stable may sink or slide only when a legged robot transfers weight onto it. The robot may remain upright yet be unable to take another step. How can it withdraw the affected foot, restore support, and continue toward its original goal? We present a closed-loop foothold planner that uses the same fixed foothold-tracking controller for forward steps and recovery. The planner combines terrain geometry from depth images with recent motion and contact history. For each candidate step, it predicts foot placement, body motion, and the likelihood of landing near the target and…

---

### [Pain as a Common Interface Between Failure Models and Robot Policies](https://arxiv.org/abs/2612.47391v1)

- **arXiv**: `2612.47391v1`  |  **提交日期**: 2026-12-29
- **作者**: Andrey Morozov

The joints of robots fail in many ways: motors overheat, gears wear, cracks grow. Today a robot is prepared for each of these failures separately. For example, a thermal model predicts how hot a motor gets, and a walking controller is trained to keep this motor cool. The same controller cannot help when a gear is worn. Nature has one signal for all such problems. Pain tells a human or an animal that a part of the body is in trouble, and helps to protect this part. Inspired by this, we propose pain as a common interface between failure models and robot policies. Every failure model is…

---

## 📅 2026-12-30

### [Obstacle-Aware Quadruped Dribbling with Timed-Path Planning Among Moving Obstacles](https://arxiv.org/abs/2612.47032v1)

- **arXiv**: `2612.47032v1`  |  **提交日期**: 2026-12-29
- **作者**: Trishit Mondal, Ameya D. Jagtap

Legged robots that share space with people must cross difficult terrain, keep clear of moving objects and, in some tasks, carry an object along as they walk. Here we show that a single learned planner can serve two such skills on a quadruped: navigating obstacle courses and dribbling a soccer ball through them. The planner is a transformer that reads a short memory of onboard observations (terrain, surrounding moving objects, and the robot's own state) and outputs a timed path that specifies where to go and how fast. For navigation, a follower policy executes the path by acting in the latent…

---

### [Interpretable and Efficient Equivariant State Representations for Locomotion Policies](https://arxiv.org/abs/2612.46728v1)

- **arXiv**: `2612.46728v1`  |  **提交日期**: 2026-12-29
- **作者**: Evelyn D'Elia, Luc Brogat-Motte, Edoardo Caldarelli, Giulio Turrisi, Claudio Semini, Lorenzo Rosasco

Reinforcement learning (RL) is a powerful tool for legged robot control, but suffers from a limited ability to generalize to task variations and a need for large amounts of data to achieve acceptable performance. Contemporary attempts to address these concerns often add extra complexity to the RL algorithm, which increases training time. In this work, we propose eRFFKooP, which employs fixed equivariant random Fourier features and closed-form Koopman approximation to reduce the number of samples and time required to train a successful policy. We accompany this framework with theoretical…

---

### [One Action Protocol for All Robots](https://arxiv.org/abs/2612.45982v1)

- **arXiv**: `2612.45982v1`  |  **提交日期**: 2026-12-29
- **作者**: Fengxiaoxiao Li, Chao Liang, Xu Huang, Yufeng Sun, Ke Chen, Jianhuan Lai et al.

Scaling embodied intelligence requires not only stronger foundation-model agents (System2) and policies (System1), but also a shared physical execution layer (System0) that generalizes across robots and evolves independently. Today, demonstrations and policies remain coupled to robot-specific action spaces and controllers, forcing costly per-robot adaptation and preventing control advances from benefiting existing upstream models. We present Unified-System0 (US0), a runtime framework that decouples upstream action intent from hardware actuation via an extensible 111D Action Interface. This…

---

### [SchemaRUA: Bootstrapping and Re-Bootstrapping Motor Skills for Robot-Use Agents](https://arxiv.org/abs/2612.45878v1)

- **arXiv**: `2612.45878v1`  |  **提交日期**: 2026-12-29
- **作者**: Dongze He, Qianqian Xu, Zitai Wang, Cong Hua, Qingming Huang

Embodied agents in changing environments need to learn motor skills from scratch, reuse earlier skills when conditions return, and redesign broken gaits without losing prior ones. Existing robot-use agents (RUAs) often rely on pre-built actions or edit one script in place, overwriting earlier skills and struggling with structural faults. Inspired by cognitive schemas, we introduce SchemaRUA, a two-timescale RUA framework that builds a library of local joint-control programs with a frozen foundation model and no between-stage resets. Local programs drive joints at hundreds of steps per second…

---

## 📅 2026-12-29

### [Autonomous Guiding of Crane-Suspended Loads Using a General-Purpose Mobile Robot during Transport and Placement](https://arxiv.org/abs/2612.44533v1)

- **arXiv**: `2612.44533v1`  |  **提交日期**: 2026-12-28
- **作者**: Seongju Jang, Jinsik Park, SangHyun Lee

Although crane automation has been widely studied, load guiding, which is essential for collision-free transportation and accurate placement of suspended loads, still largely relies on manual labor. This increases safety risks and ties up workers in crane operations, limiting productivity gains from automation. To address these challenges, we propose a planning and control framework for autonomous load guiding using a general-purpose mobile robot. It covers the entire load guiding process, including path planning, guiding during transportation, and final placement. We tested the framework in…

---

### [A Quadrupedal Guide Robot for Multi-Floor Indoor Navigation with Blind and Low-Vision Users](https://arxiv.org/abs/2612.44241v1)

- **arXiv**: `2612.44241v1`  |  **提交日期**: 2026-12-28
- **作者**: Davide Plozza, Pietro Bonazzi, Leonard Lochte-Holtgreven, Alireza Darvishy, Michele Magno

Guide robots for blind and low-vision (BLV) travelers must do more than follow collision-free routes. When traversing a building requires actions the robot cannot perform, such as operating elevator controls, travel depends on handoffs between robot and user. We present a quadrupedal guide robot that accepts and confirms spoken destinations, plans routes through a mapped multi-floor building, physically guides users through a rigid handle, manages elevator entry, exit, and floor detection while the user operates the controls, and answers spoken questions about the scene. Speech, language, and…

---

### [Slope-Aware Resistive Force Theory for Learning Quadruped Locomotion on Loose Granular Slopes](https://arxiv.org/abs/2612.43811v1)

- **arXiv**: `2612.43811v1`  |  **提交日期**: 2026-12-27
- **作者**: Ashutosh Mishra, Giulio Turrisi, Victor Barasuol, Claudio Semini

Legged robots exploring planetary and volcanic terrain must climb loose granular slopes, where their feet sink and slip. Reinforcement learning (RL) policies trained on rigid terrain do not account for this, and granular simulators such as the material point method (MPM) are too slow to run inside RL training. Resistive force theory (RFT) models granular forces fast enough for training, but its 3D form for level beds, 3D-RFT, overstates the support of a tilted sand bed. We propose slope-aware 3D-RFT, which adds to 3D-RFT an analytical directional slope model that weakens the support of the…

---

### [Sizing Humanoid Actuators from Constraint Activity in Torque-Conditioned Whole-Body Policies](https://arxiv.org/abs/2612.43538v1)

- **arXiv**: `2612.43538v1`  |  **提交日期**: 2026-12-27
- **作者**: Filippo Luca Ferretti, Fabio Bergonti, Melissa Taliani, Lorenzo Moretti, Davide Gorbani, Ines Sorrentino et al.

Actuator requirements depend on motions produced by controllers that are often developed after hardware selection. We present a simulation-based sizing workflow using whole-body motion-tracking policies conditioned on per-joint peak-torque ratings. With network weights fixed during evaluation, we measure constraint activity: the fraction of control steps at or near an actuator's torque limit. On a 22-actuator humanoid performing six loaded tasks, similar nominal returns coexist with differences of up to 3.5-fold in ankle constraint activity among the evaluated designs. Marginal sweeps convert…

---

## 📅 2026-12-25

### [Adapting Strong Receding-Horizon Quadruped Stair Policies: Action Selection, Dynamics Identification, Tracking Compensation, and Capability Retention](https://arxiv.org/abs/2612.40820v1)

- **arXiv**: `2612.40820v1`  |  **提交日期**: 2026-12-24
- **作者**: Yumu Wang

Adapting a strong receding-horizon quadruped stair-climbing policy to out-of-distribution physical perturbations without eroding prior capability remains unresolved under strict survival contracts. Across more than 1.8 million simulated rollouts on a twelve-degree-of-freedom quadruped over two disjoint cohorts (an eight-source unconditioned fixed-source cohort and a sixteen-source dynamics-conditioned cohort), we isolate four adaptation mechanisms on one 50 Hz execution-constrained control stack: pre-contact action selection, recursive online dynamics identification via a learned local affine…

---

### [A Differentiable Stabilization Layer for Blind Quadruped Stair Locomotion](https://arxiv.org/abs/2612.40524v1)

- **arXiv**: `2612.40524v1`  |  **提交日期**: 2026-12-24
- **作者**: Yuanzhuo Zhang, Tan Kai Noel Quah, Yuanshuo Zhang, Han Boon Siew, Li King Ho Holden

Blind quadruped locomotion has achieved strong robustness through reinforcement learning, but many existing policies rely on implicit latent representations whose physical meaning is difficult to inspect. During stair ascent, this makes it difficult to distinguish how the controller uses current foot contacts and anticipated changes in support. We present a differentiable structured stabilization framework that decomposes proprioceptive adaptation into temporal history encoding, interpretable contact-state abstraction, short-horizon stability prediction, and a latent-conditioned optimization…

---

### [DiffTau: Gradients Through Hard-Contact Events via Saltation Matrices for Both Actor and Critic](https://arxiv.org/abs/2612.40433v1)

- **arXiv**: `2612.40433v1`  |  **提交日期**: 2026-12-24
- **作者**: Xiaoyong Zhang, Xiyan Liu, Guoyong Mao

A key challenge for first-order reinforcement learning on legged robots is computing accurate gradients through hard contact. Each update of the policy, or actor, relies on two gradients, one through a short window of differentiable simulation and one from a critic that estimates the return beyond it. Neither is reliable. At touchdown, both velocity and contact force jump, and when sliding starts or stops, friction can jump although velocity is continuous. Small changes in state or action shift these jumps in time and thus alter all later motion. Time-stepping simulators hide this shift, so…

---

### [PhysFauna: World-Grounded 3D Quadruped Motion Across Species](https://arxiv.org/abs/2612.39975v1)

- **arXiv**: `2612.39975v1`  |  **提交日期**: 2026-12-23
- **作者**: Yuhan Wu, Jenmy Zhang

Wildlife footage offers diverse examples of natural quadruped movement that can serve as reference for character animation. However, recovering 3D quadruped motion in a gravity-aligned world frame from monocular video remains challenging and underconstrained. Unlike human motion capture, limited public 3D quadruped mocap exists mostly for dogs and horses. In our experiments, a model trained on these datasets alone struggles to reconstruct some poses in the wild. We introduce PhysFauna, a two-phase framework for recovering world-space 3D quadruped motion from monocular video. In the first…

---

## 📅 2026-12-24

### [Differentiable evolution of agile agents](https://arxiv.org/abs/2612.39717v1)

- **arXiv**: `2612.39717v1`  |  **提交日期**: 2026-12-23
- **作者**: Yuchen Cao, Sam Kriegman

It is usually much easier to compute meaningful policy gradients than meaningful design gradients, especially in jointed rigid bodies that move quickly and gracefully on land. Whereas soft bodies without bones and joints naturally lend themselves to continuous modeling, they are generally slower, weaker, and less interesting in terrestrial environments. Here we demonstrate end-to-end differentiable evolution of articulated agents capable of agile legged locomotion. Starting from a primordial capsule, jointed links emerge and grow and move along the body as others shrink and disappear, across…

---

### [From Robot Data to a Lightweight Structure: Dimensioning and Optimizing a Quadruped Robot](https://arxiv.org/abs/2612.39072v1)

- **arXiv**: `2612.39072v1`  |  **提交日期**: 2026-12-23
- **作者**: Akash Kumar, Arman Suman, Jagadeesh Kadiyam

The principal dimensions of a quadruped robot are usually chosen by intuition or copied from an existing platform, and its structure is then sized by trial and error. This paper presents a design method that begins with data from existing robots and ends with an optimized structure. We compiled the dimensions of 22 quadrupeds: 12 from robot-description files and 10 from published sources. The robot-description data give design equations with prediction intervals. From a single known quantity (torso length, a leg segment, or mass), these equations reproduce existing robots with a mean…

---

### [Fine-Tuning World Models Without Losing Their Sense of External Forces](https://arxiv.org/abs/2612.38820v1)

- **arXiv**: `2612.38820v1`  |  **提交日期**: 2026-12-23
- **作者**: Niraj Pudasaini, Nikolaus Correll

World models give gradients for training controllers and learn from a robot's logs what is hard to model by hand, such as wear. Unlike the equations of an analytical model, a world model has no input for an outside force, yet a robot that is led by the hand or carries a load must sense such forces. When such forces act but are not recorded, fine-tuning teaches the model that the pulled motion is the robot's own, a bias that system identification avoids by measuring the force. We measure what this costs a world model by replaying each simulated step without the force. After fine-tuning on…

---

### [Terrain-Aware Whole-Body MPC for Agile Quadrupedal Locomotion](https://arxiv.org/abs/2612.38079v1)

- **arXiv**: `2612.38079v1`  |  **提交日期**: 2026-12-23
- **作者**: Nick Karydakis, Konstantinos Chatzilygeroudis

We present a terrain-aware whole-body model predictive controller (MPC) for agile quadrupedal locomotion that jointly optimizes whole-body motion, contact forces, and continuous foothold placement under explicit physical bounds. To run full rigid-body dynamics in real time, we introduce a reduced inverse-dynamics formulation that eliminates unactuated base accelerations while preserving exact base-joint inertial coupling and imposing explicit nonlinear bounds on recovered actuator torques. From an online local elevation map, we extract soft foothold references, fitted contact planes, oriented…

---

### [Anytime Spatio-Semantic 3D Grounding for Online Navigation](https://arxiv.org/abs/2612.38041v1)

- **arXiv**: `2612.38041v1`  |  **提交日期**: 2026-12-22
- **作者**: Andrew Jong, Omar Alama, Junyang Zhang, Lihong Jin, Muhammad Fadhil Ginting, Andrzej Reinke et al.

Safe robot navigation often requires satisfying semantic and spatial constraints disclosed via natural language, beyond the capabilities of existing works that focus on collision avoidance and goal reaching. A quadrotor told not to fly under a bridge or a quadruped instructed to avoid coned-off regions must be able to reason about spatially referenced regions. In this work, we present Quarry; an embodiment-agnostic online perception and grounding system that models semantic and spatial constraints explicitly as continuously-scored 3D volumes in an evolving map, abstracting away complex…

---

## 📅 2026-12-23

### [A Big BARK for a TinyDog: Kinematic Instinct for Locomotion and Recovery](https://arxiv.org/abs/2612.37229v1)

- **arXiv**: `2612.37229v1`  |  **提交日期**: 2026-12-22
- **作者**: Jordan Dowdy, Nicolas Kosanovic, Jean Chagas Vaz

We present BARK (Barlow Alignment and Rank Regularization for Joint Kinematics), a recurrent locomotion policy for TinyDog, a 12-degree-of-freedom quadruped that uses joint position feedback from encoders as its only source of measured robot state. We call the capability it targets kinematic instinct: inferring foot contact, body attitude, and ground height from joint-motion history without inertial, force, or exteroceptive sensing. During training, two privileged teachers distill kinematic instinct into representations of interaction history and local terrain. A Gated Recovery Residual (GRR)…

---

### [Grounding Visual Evidence for Long-Range Language-Conditioned Navigation](https://arxiv.org/abs/2612.36646v1)

- **arXiv**: `2612.36646v1`  |  **提交日期**: 2026-12-22
- **作者**: Yufei Zhang, Zeyu Jiang, Kunpeng Tu, Changhao Chen

Long-range language-conditioned visual navigation (LCVN) requires embodied agents to follow natural-language instructions across environments spanning hundreds of meters. Topology-based LCVN relies on visual appearance for target retrieval, map construction, and navigation, but appearance becomes an unreliable proxy for task relevance at long range: similar landmarks confuse retrieval, visually redundant observations can be instruction-critical, and appearance variation causes waypoint errors to accumulate. We present GRONav, a unified grounded topology-based navigation framework that makes…

---

### [TerraPlan: An Agentic Terrain Adaptation Framework for Robot Navigation Across Platforms](https://arxiv.org/abs/2612.34900v1)

- **arXiv**: `2612.34900v1`  |  **提交日期**: 2026-12-21
- **作者**: Zhenfeng Gan, ZhongYang Wu, Zilong Chen, Yanbo Chen, Xueqian Wang, Houde Liu

Planners often use LiDAR elevation maps to assess terrain. A shrub can look as tall as a rock, yet pushing through flexible branches may cost less energy than a detour. TerraPlan learns crossing costs from experience, preserves local slopes and can replan after probing uncertain ground. We test this framework on a wheeled vehicle, a quadruped and an Articulate Tracked Robot (ATR). For the ATR, our Path-Flipper Policy (PF-Policy) learns paths from linked quasi-static poses and flipper motions from recorded commands aligned by distance. One selected expert predicts both angles along the path.…

---

### [PILOT: Parallel Domain Critics for Efficient Online Multitask Reinforcement Learning across Robots](https://arxiv.org/abs/2612.34892v1)

- **arXiv**: `2612.34892v1`  |  **提交日期**: 2026-12-21
- **作者**: Yuchen Wang, Jiangtao Kong, Yandong Luo, Fujie Zhang, Xiaochang Li, Junzhou Chen et al.

Online multitask reinforcement learning (RL) offers a promising way to generalist robot control. Recent methods have scaled online multitask RL to hundreds of tasks, but they still suffer from interference across heterogeneous tasks and rely on computationally expensive designs to stabilize value estimates. To address these limitations, we introduce PILOT, an efficient and stable off-policy actor-critic framework for online multitask RL across diverse robots. To tackle task interference, we propose novel Parallel Domain Critics (PDC), which group tasks by embodiment and task similarity and…

---

### [PRIME: Predictive Real-Time Inertial Motion Estimation](https://arxiv.org/abs/2612.34875v1)

- **arXiv**: `2612.34875v1`  |  **提交日期**: 2026-12-21
- **作者**: I-Hao Lu, Dongsoo Han

Recent learning-based Inertial Measurement Unit (IMU) estimators reconstruct motion over already-observed intervals, whereas dense forecasting of future platform ego-motion remains less explored. We introduce PRIME, a single-pass dense inertial forecaster that maps a 1 s observed IMU window to the subsequent 1 s linear-velocity sequence (100 samples), together with auxiliary angular-rate predictions. PRIME combines a Mamba-2 sequence model with diffusion-schedule noisy-input training and adversarial temporal regularization. Under one timestamp-aligned subsequent-window protocol, PRIME…

---

## 📅 2026-12-22

### [GWO-SVPIO: STL-Guided Grey Wolf Noise Adaptation for Quadruped Locomotion](https://arxiv.org/abs/2612.34551v1)

- **arXiv**: `2612.34551v1`  |  **提交日期**: 2026-12-21
- **作者**: Mohsen Omidi, Bryan Duggan, Maria Chiara Leva, Brian Vaughan

Safe quadruped locomotion on uncertain terrain requires online adaptation of stochastic exploration without driving the robot toward unsafe states. We present GWO-SVPIO, an STL-guided adaptive exploration framework that tunes the action-noise variance $σ^2$ applied around a fixed locomotion policy, using Signal Temporal Logic (STL) robustness as the fitness signal. A Grey Wolf Optimizer (GWO) provides a lightweight, gradient-free instantiation; the framework is optimizer-agnostic and drops onto existing sampling-based controllers without redesign. In simulation on the ANYmal-C quadruped…

---

### [Tell Me What You See: AR-enhanced Quadruped Load-Aware Transportation System](https://arxiv.org/abs/2612.33957v1)

- **arXiv**: `2612.33957v1`  |  **提交日期**: 2026-12-21
- **作者**: Qi Yin, Yuhai Wang, Xiaoli Zhang, Yang Ye, Yangming Shi

Quadruped robots are promising solutions for payload transportation tasks. However, varying oversized payloads could dynamically change the robot's geometric boundary and challenge existing payload navigation methods that assume a fixed robot footprint. To address this challenge, we propose an AR-enhanced load-aware quadruped transportation system in which a novel load-aware navigation policy is trained through reinforcement learning that uses the estimated geometry to autonomously navigate with payloads of varying shapes and sizes. In addition, we integrate human input into the robot's…

---

### [ConRobo-Nav: A Quadruped Robot Navigation System for Construction Sites via End-to-End Reinforcement Learning](https://arxiv.org/abs/2612.33888v1)

- **arXiv**: `2612.33888v1`  |  **提交日期**: 2026-12-21
- **作者**: Qi Yin, Meida Chen, Yangming Shi

The construction industry is facing a severe labor shortage, and robotic automation systems are increasingly being deployed to support construction tasks. However, most existing robotic navigation systems in construction environments rely on manually designed modular pipelines, where each component is developed independently. Errors introduced by earlier modules are difficult to compensate for in subsequent modules, which ultimately degrades overall navigation performance. In this paper, we propose a perception-to-command end-to-end navigation framework for quadruped robots on complex…

---

### [SmartPNT-WLR: A Diverse-Scenario Multisensor Dataset for Wheel-Legged Robots and a Robust LIVO Framework Incorporating Leg-Kinematic and Wheel-Speed Constraints](https://arxiv.org/abs/2612.33859v1)

- **arXiv**: `2612.33859v1`  |  **提交日期**: 2026-12-21
- **作者**: Yanlai Yan, Feng Zhu, Jiarui Lv, Haitao Yu, Zhichao Tian, Kaihong Chen et al.

Wheel-legged survey robots can roll along paved roads and step across obstacles or between floors. Mapping these environments requires a continuous sensor trajectory through changes in wheel contact and shocks at touchdown. We introduce SmartPNT-WLR, a multisensor dataset comprising 17 mixedterrain surveys with 12.54 km of reference trajectories. A MID-360 LiDAR, two fisheye cameras, two onboard 96-channel LiDARs and IMUs record the scene and platform motion alongside measurements from all 12 leg joints and four driven wheels. Raw rover and base-station GNSS observations and separate handheld…

---

## 📅 2026-12-21

### [Learning-Based Cost Functions for Improved Autonomous Navigation in Confined Terrains](https://arxiv.org/abs/2612.31010v1)

- **arXiv**: `2612.31010v1`  |  **提交日期**: 2026-12-18
- **作者**: Anton Pollak, Fabio Hübel, Pascal Roth, Jonas Frey, Cesar Cadena, Marco Hutter

Navigation through confined terrains, such as narrow corridors or cluttered environments, poses a significant challenge for trajectory planners. Both gradient- and sampling-based planners depend on carefully tuned, terrain-aware cost functions to avoid local minima. However, designing such terms manually is brittle, environment-specific, and hard to scale. In this work, we present a gradient-based planner that backpropagates through a learned, differentiable Forward Dynamics Model (FDM) to optimize finite-horizon action sequences for a legged robot. To reduce sensitivity to local minima…

---

### [AnchorPoint: Approach, Verify, and Commit for Zero-Shot Goal Navigation](https://arxiv.org/abs/2612.30018v1)

- **arXiv**: `2612.30018v1`  |  **提交日期**: 2026-12-18
- **作者**: Jimmy Chiun, Taowen Liu, Yujie Xie, Xiaoxu Zheng, Derek Ming Siang Tan, Yifeng Zhang et al.

In zero-shot goal navigation, incomplete observations can leave an agent uncertain whether it has found the intended target, risking premature stopping or missed goals. Resolving this uncertainty requires active information gathering through approach and re-observation to obtain sufficient evidence for goal verification. To address this ambiguity, we present AnchorPoint, a training-free framework for multimodal goal navigation that separates approach, verification, and stopping across object, image, and text goals. Our agent actively gathers evidence for verification by approaching potential…

---

## 📅 2026-12-18

### [PhysPony: Physics-Aware Global Horse Motion Reconstruction from In-the-Wild Videos](https://arxiv.org/abs/2612.29285v1)

- **arXiv**: `2612.29285v1`  |  **提交日期**: 2026-12-17
- **作者**: Yiming Huang, Siyu Li, Qiao Feng, Lingjie Liu

Reconstructing quadruped motion from in-the-wild videos is vital for understanding animal behavior and advancing legged robot learning. However, this task remains highly challenging due to the inherent ambiguity of monocular visual cues. Existing methods primarily focus on per-frame pose recovery in camera space while neglecting global trajectory modeling, often resulting in limb ambiguity, inconsistent gait patterns, and physically implausible foot contacts. To this end, we present PhysPony, a framework that unifies global trajectory estimation, local articulation reasoning, and…

---

### [DAS-Sim2Real: A Decoupled Actuator--Spring Sim2Real Framework for Reinforcement Learning with High-Reduction-Ratio, Low-Stiffness Series Elastic Actuators](https://arxiv.org/abs/2612.28140v1)

- **arXiv**: `2612.28140v1`  |  **提交日期**: 2026-12-17
- **作者**: Manabu Endo, Yuta Koda, Norio Nagatsuka

Reinforcement learning has significantly improved the locomotion capability of legged robots, but Sim2Real transfer remains challenging for robots equipped with low-stiffness series elastic actuators (SEAs), where large spring deformation causes substantial discrepancies between actuator- and joint-side motions. In this paper, we propose DAS-Sim2Real, a decoupled actuator--spring Sim2Real framework for low-stiffness SEAs that integrates high-gain actuator-space control, decoupled actuator--spring modeling, and corresponding policy action and observation design. In the decoupled…

---

## 📅 2026-12-17

### [TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments](https://arxiv.org/abs/2612.26670v1)

- **arXiv**: `2612.26670v1`  |  **提交日期**: 2026-12-16
- **作者**: Xin Li, Xinlian Deng, Xingxing Li, Xiao Sun, Yuxuan Zhou

Ground robots often perform tasks in multi-level buildings and on rough terrain. Sparse scans of stairs or turning landings can fragment traversable paths in the map. Moreover, simple height thresholds struggle to distinguish mapped steps from low obstacles and to detect unexpected gaps in the ground. We present TGS-Planner, a lightweight, trajectory-guided surface mapping and navigation framework for multi-level environments. Given a pre-built 3D point cloud map and its collection trajectory, TGS-Planner tracks traversable surfaces along the trajectory to separate overlapping floors, link…

---

### [LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation](https://arxiv.org/abs/2612.26008v1)

- **arXiv**: `2612.26008v1`  |  **提交日期**: 2026-12-16
- **作者**: Zonghui Hua, Hao Su, Yuehao Huang, Jingke Wang, Xiaoman Wang, Yong Liu et al.

Image-goal visual navigation requires balancing fast reactive control with forward planning: end-to-end policies lack action verification, whereas generative world models incur high diffusion latency. We propose LARO (Look-Ahead and Roll-Out), a dual-mode world-action model that uses one latent world model to guide trajectory generation and evaluate candidates in real time. Look-Ahead predicts goal-conditioned future states and decodes a draft via inverse dynamics to guide diffusion sampling and fusion. Roll-Out masks the goal to predict all candidates' visual outcomes in one pass, then ranks…

---

### [World-Model-Based System Identification and Adaptive Humanoid Control](https://arxiv.org/abs/2612.25700v1)

- **arXiv**: `2612.25700v1`  |  **提交日期**: 2026-12-16
- **作者**: Wenxi Chen, Vittorio Pastore, Alessandro Roncone, Mac Schwager

Efficient and reliable system identification is essential for bridging the sim-to-real gap and adapting robot policies to changing physical conditions. We present WMsysID, which leverages differentiable world models for system identification in both model-based and model-free reinforcement learning. By optimizing dynamics parameter inputs to minimize multi-step prediction errors on hardware rollouts, WMsysID enables gradient-based identification without requiring simulator evaluations. WMsysID generalizes across diverse robot morphologies, including humanoids, quadrupeds, and robotic…

---

## 📅 2026-12-16

### [Distillation-Based CTDE for Collaborative Transportation of Unknown Objects Across Team Sizes with Local Collision Avoidance](https://arxiv.org/abs/2612.24553v1)

- **arXiv**: `2612.24553v1`  |  **提交日期**: 2026-12-15
- **作者**: Francesca Bray, Cesar Cadena, Marco Hutter

Collaborative carrying is a fundamental activity in everyday life and across a wide range of professional settings. Automating this task with coordinated robot teams can reduce human physical effort and exposure to hazardous working conditions. A key challenge is transporting payloads of diverse shapes and sizes with a varying number of agents while avoiding collisions with the surrounding environment. To address generalisation to unseen payloads, scalability in the team size, and collision avoidance, we propose a Centralised Training with Decentralised Execution (CTDE) algorithm based on…

---

### [NavDATA: Dynamic-Aware Trajectory Augmentation from Action-Free RGB Videos for Navigation Learning](https://arxiv.org/abs/2612.24029v1)

- **arXiv**: `2612.24029v1`  |  **提交日期**: 2026-12-15
- **作者**: Jiayi Zeng, Hao Su, Bingran Chen, Yuehao Huang, Kai Tang, Zonghui Hua et al.

Learning to navigate in dynamic environments requires diverse scenes and interactions, which are captured at scale in the vast collections of RGB videos available on the Internet. However, the recorded camera trajectories reflect human motion that may not satisfy the target robot's kinematics, while providing only a single demonstrated path through each scene and leaving alternative navigation behaviors unexplored. We introduce NavDATA, a framework that learns a dynamic-aware navigation policy from large-scale RGB videos using diverse, kinematically feasible trajectories generated by a…

---

### [CROSS 2: Multi-Session Mapping with Change-Robust Relocalization](https://arxiv.org/abs/2612.23926v1)

- **arXiv**: `2612.23926v1`  |  **提交日期**: 2026-12-15
- **作者**: Jiaming Wang, Jizhuo Chen, Zhiwei Xue, Volodymyr Shcherbyna, Linh Kästner, Harold Soh

Relocalization that is robust to changes in illumination, season and scene layout enables map reuse across sessions and rapid recovery from tracking failures, such as those caused by sensor outages or textureless environments. We present CROSS 2, a multi-session mapping system that builds on CROSS, a topological memory that maintains multiple pose hypotheses in $\mathrm{SE}(3)$ and filters them over time. CROSS 2 estimates relative poses with VGGT-X, a geometric foundation model that we fine-tune for cross-session registration and covisibility prediction, recovers the metric scale of each…

---

### [TrustLoco: Robust Quadrupedal Parkour via Trust-Aware Vision-Proprioception Fusion](https://arxiv.org/abs/2612.23745v1)

- **arXiv**: `2612.23745v1`  |  **提交日期**: 2026-12-15
- **作者**: Shengqian Chen, Zijie Zhao, Jifan Liu, Xiaoxu Wang, En Wang, Zhonghong Ye et al.

Robust locomotion in challenging terrain requires proprioceptive feedback to track body motion and contact states during execution, together with visual perception, such as depth, to anticipate upcoming geometry before contact. However, sensor noise, physical occlusion, and illumination-induced artifacts in real-world deployment can locally corrupt depth observations, thereby degrading locomotion performance and even causing unrecoverable failure states. To address this challenge, we propose TrustLoco, a unified locomotion policy that uses trust-aware vision--proprioception fusion to remain…

---

### [See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation](https://arxiv.org/abs/2612.23528v1)

- **arXiv**: `2612.23528v1`  |  **提交日期**: 2026-12-15
- **作者**: Minghao Zou, Xun Tu, Karthik Desingh

Goal-directed object rearrangement through non-prehensile loco-manipulation requires learning effective contact interactions across objects with diverse geometries. While existing state-based policies have demonstrated promising performance in this task, they require reliable object state estimation during deployment. To address these challenges, we present See2Push, a framework for learning point cloud-based non-prehensile loco-manipulation policies for a quadrupedal mobile manipulator using onboard sensing. We first train a privileged teacher policy through reinforcement learning using a…

---

## 📅 2026-12-15

### [Runtime Monitoring of Robot Behavior with Model-Checked Differentiable Ternary Logic Networks](https://arxiv.org/abs/2612.22822v1)

- **arXiv**: `2612.22822v1`  |  **提交日期**: 2026-12-14
- **作者**: Sai Sandeep Damera, Ryan Matheu, John S. Baras, Calin Belta

Rewards for learned robot policies are generally designed for trainability and against reward hacking, not to state the semantic intent of the task. Signal Temporal Logic (STL) states the intent of complex behaviors directly, as requirements over bounded time windows, so a runtime monitor of an STL specification checks what the robot does against what the task demands. An exact online STL monitor decides a bounded specification once the observed prefix settles it, while learned monitors commit earlier with statistical guarantees that are not checked exactly against it. We build learned STL…

---

### [Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains](https://arxiv.org/abs/2612.21441v1)

- **arXiv**: `2612.21441v1`  |  **提交日期**: 2026-12-14
- **作者**: Yunpeng Wang, Zhuorui Yao, Zhongze Wu, Hongyan Xu, Yichao Cao, Keke Huang et al.

Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion. Traversable terrain can restrict the arm workspace, while arm motion changes support demands. Terrain must therefore inform joint task-action generation as well as locomotion command tracking. We present Cross-Terrain VLA for language-conditioned retrieval, transport, and object interaction, using terrain geometry as shared context for locomotion and manipulation. Adaptive terrain-clue extraction uses depth and proprioception to select height-map regions and aggregate their features.…

---

### [WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them](https://arxiv.org/abs/2612.21440v1)

- **arXiv**: `2612.21440v1`  |  **提交日期**: 2026-12-14
- **作者**: Jia Luo, Jiaqi Bai

A control policy trained on one robot usually fails on a changed one. Two recent ideas repair such a policy from opposite ends: language-model agents that edit its weights, and gradient-based optimisation through a learned, differentiable world model. WorldEdit combines them. Agents write short edit programs for the source policy. A world model, relabelled from the source robot and fine-tuned on twenty seconds of target data, checks their hypotheses about the target's interface without a simulator step, ranks every program in imagination, and supplies gradients. We move a Unitree Go2 walking…

---

### [Contact-Aware Neural Reduced Dynamics for Robot Policy Learning](https://arxiv.org/abs/2612.21354v1)

- **arXiv**: `2612.21354v1`  |  **提交日期**: 2026-12-14
- **作者**: Harry Zhang, Hongyu Wang, Kyle Arron Sha, Hanwen Wang, Yourong Zang, Dan Negrut

Robot policies can exploit errors in how learned simulators predict contact. We present a contact-aware neural reduced dynamics (NRD) model that follows the structure of a numerical contact solver. One network predicts each body's free motion, a second identifies pairs in contact, and a third predicts a velocity correction for each active pair. We distill a source simulator into this reduced-state model, freeze it for parallel policy training on one GPU, and evaluate policies in the source simulator or on real robots. Across six systems, we compare one- and three-network models with similar…

---

### [Quad-Explorer: A Voxel-Centric Autonomous 3D Exploration System for Quadrupedal Search and Rescue in Complex Environments](https://arxiv.org/abs/2612.20830v1)

- **arXiv**: `2612.20830v1`  |  **提交日期**: 2026-12-13
- **作者**: Zhe Chen, Han Zheng, Yifan Zhang, Yudong Huang, Ming Yang, Tong Qin

Autonomous 3D exploration is a fundamental capability for robots performing search-and-rescue operations in unknown and complex environments. The superior terrain adaptability of quadruped robots makes them particularly promising for such applications. However, exploiting their locomotion capabilities for autonomous exploration requires identifying traversable and reachable terrain from incomplete observations and coordinating exploration across different elevations. In this work, we present Quad-Explorer, a voxel-centric autonomous 3Dexploration system for quadruped robots. We introduce a…

---

### [PolicyKF: Learning to Control a Kalman Filter](https://arxiv.org/abs/2612.20605v1)

- **arXiv**: `2612.20605v1`  |  **提交日期**: 2026-12-13
- **作者**: Taihong Yang, Junmiao Hu, Long Zhuang, Shede Liu, Bonan Jin, Liang Zhang et al.

Kalman noted estimation-control duality; learned policies have since reshaped control by mapping sensory evidence to actions. Filtering has not followed: model-driven filters still infer noise under an assumed model family before updating, so reliability hinges on that family and mismatch often forces reselection or retuning. Inspired by legged locomotion, PolicyKF is an interpretable filter-control framework: a small recurrent policy uses dimensionless innovation statistics as sensors, bounded actions on an analytic Kalman filter as actuators, and filter error dynamics as the plant.…

---

### [TrickDog: Learning Quadrupedal Skateboarding Tricks via Interaction-Gated Reference Progress](https://arxiv.org/abs/2612.20170v1)

- **arXiv**: `2612.20170v1`  |  **提交日期**: 2026-12-12
- **作者**: Kyungeon Byeon, Jinhwan Huhr, Yoonsang Lee

We aim to enable a quadrupedal robot to perform skateboarding tricks such as manuals, beyond basic maneuvers such as glide and push. Since tricks require poses and contacts in a prescribed order that is hard to specify through rewards alone, we imitate the pose and contact patterns of reference motions. In standard motion imitation, however, brief contact transitions can be diluted in a weighted sum of rewards, and the reference can advance even when contacts are wrong. We hypothesize that using whether each foot's contact target and the board state match the reference as an additional…

---

### [BENI Parkour: Depth-Based Obstacle Crossing for a Wheel-Legged Robot](https://arxiv.org/abs/2612.19655v1)

- **arXiv**: `2612.19655v1`  |  **提交日期**: 2026-12-12
- **作者**: Xuerui Wang, Bingyixuan Dong

Parkour requires a robot to perceive each obstacle ahead and to select the right skill at the right time. We study this problem on BENI, a small wheel-legged robot that crosses simulated lanes of four to six mixed obstacles from an 80x60 depth image and its body state. Two low-level skills stay frozen, the OpenBeni jump policy and a crawl policy that we fine-tune from it, and a high-level controller decides how fast to drive, how low to carry the body, and when to jump. We build this controller in two ways. A recurrent RL policy, trained with PPO through a single-obstacle curriculum and then…

---

### [Multi-agent Quadruped Cooperation: How Contact Choice and Team Size Affect Delivery](https://arxiv.org/abs/2612.19599v1)

- **arXiv**: `2612.19599v1`  |  **提交日期**: 2026-12-12
- **作者**: Shrish Choudhary

When a single robot struggles to push an object, an additional robot can help complete the task. While an additional robot can help, the way it is trained and the size of the team heavily influence the task performance. We explore this coordination through a quadruped manipulation task using ANYmal in simulation across twelve object shapes with position and heading targets. We test multi-agent learning methods and planning to evaluate the benefit of various coordination attempts. We find that at 20 kg, one quadruped delivered 89% of objects and a jointly trained pair delivered 90%, while when…

---

## 📅 2026-12-11

### [Model-Based Reinforcement Learning Through Hybrid Transitions](https://arxiv.org/abs/2612.17195v1)

- **arXiv**: `2612.17195v1`  |  **提交日期**: 2026-12-10
- **作者**: Noam Smilovich, Daniel Polani, Stas Tiomkin

First-order model-based reinforcement learning (MBRL) trains robot policies efficiently by propagating gradients through a differentiable simulator. Contact-rich dynamics, however, are hybrid, and even a soft-contact simulator such as MuJoCo switches on contact forces abruptly when a contact engages. For a given policy, a small change in the parameters leads to a small change in the actions that, however, triggers a corresponding shift in contact times. Standard automatic differentiation ignores this effect and holds every contact time fixed. This drops a first-order term at every transition.…

---

### [Learning When to Stiffen: Online Spine Impedance Scheduling for Quadrupedal Bounding](https://arxiv.org/abs/2612.16946v1)

- **arXiv**: `2612.16946v1`  |  **提交日期**: 2026-12-10
- **作者**: Yue Wang, Yanran Xu, Wenbo Wu, Zhaoxing Li, Klaus-Peter Zauner

A galloping cheetah arches its back as its legs gather under its body, then straightens it as they stretch out. The back acts as a spring and adds length to every stride. Some legged robots mimic this motion with a flexible spine, but its stiffness is not adjusted in real time. Here we show that adjusting spinal stiffness and damping within the stride makes a bounding quadruped robot faster. A learned policy sets the gains of a three-degree-of-freedom spine and leaves the gait generator and leg controller unchanged. The robot is about 10% faster in simulation than with the best fixed gains,…

---

### [Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation](https://arxiv.org/abs/2612.16279v1)

- **arXiv**: `2612.16279v1`  |  **提交日期**: 2026-12-10
- **作者**: Siyuan Li, Qinqin Xiao, Zhiyong Lu, Xingyu Dai, Peng Liu

Loco-manipulation policy learning for quadrupedal manipulators is an important yet challenging problem that requires whole-body coordination. A common learning-based paradigm is hierarchical: a base policy is trained for locomotion and paired with an arm controller, on top of which a higher-level policy generates base and manipulator commands. Such a base policy tracks only its own motion command and has limited awareness of the manipulator state, which limits whole-body coordination. We propose to inform the base policy with the manipulator state from two complementary perspectives: (i) a…

---

### [Equations, Not Networks: LLM-Written Robot Models for Data-Efficient Control from One Video](https://arxiv.org/abs/2612.16265v1)

- **arXiv**: `2612.16265v1`  |  **提交日期**: 2026-12-10
- **作者**: Maxim Mednikov, Oren Gal

Robot controllers are typically trained either in a high-fidelity physics simulator or through extensive online interaction with the physical system. We investigate a third approach in which a large language model (LLM) observes a short demonstration video and writes a compact, differentiable physical model of the robot as equations in code. The model's physical constants are identified from a few short trajectories on the target robot, after which standard controllers (reinforcement learning or sampling-based planning) are trained or run inside the resulting surrogate. Reusing initial…

---

### [Adaptive Arbitration in Command Space for Target Following Under Passability Mismatch](https://arxiv.org/abs/2612.16210v1)

- **arXiv**: `2612.16210v1`  |  **提交日期**: 2026-12-10
- **作者**: Xiaoyi Hu, Guoan Liu, Wenbo Ma, Yufei Li, Li Fan

A legged robot following a person through clutter may encounter passages that the person can traverse but the robot cannot safely negotiate. This passability mismatch creates conflicts between target recovery and obstacle clearance. We propose an adaptive arbitration framework in command space that coordinates analytic forward-yaw following and pretrained lateral avoidance proposals. A learned arbitration gate adjusts their relative authority based on risk while keeping both experts and the locomotion policy fixed, concentrating learning on behavioral coordination. On the held-out evaluation,…

---

### [SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation](https://arxiv.org/abs/2612.14607v2)

- **arXiv**: `2612.14607v2`  |  **提交日期**: 2026-12-09
- **作者**: Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You, Junli Liu et al.

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples physics from visual rendering, paired with SpatialWorld, a city-scale interactive world connecting…

---

### [Operator-Algebraic Equivalence of Hybrid Hamilton--Jacobi--Isaacs Reachability and Pontryagin Attainable Spaces via Connes Spectral Triples](https://arxiv.org/abs/2612.13435v2)

- **arXiv**: `2612.13435v2`  |  **提交日期**: 2026-12-08
- **作者**: Richard H. Sherman

We prove that for nonlinear hybrid dynamical games---including systems with bang--bang control switches realized as discrete automata---the backward reachable set governed by the Hamilton--Jacobi--Isaacs (HJI) viscosity equation is identically the Pontryagin Maximum Principle (PMP) attainable space. Classical control theory separates Pontryagin's ODE characteristic flow on the cotangent bundle $T^*S$ from Bellman--Isaacs PDE dynamic programming on the state space $S$: PMP yields smooth local bicharacteristics but suffers from shooting sensitivity and caustic breakdown, whereas HJI dynamic…

---

## 📅 2026-12-10

### [Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling](https://arxiv.org/abs/2612.15202v1)

- **arXiv**: `2612.15202v1`  |  **提交日期**: 2026-12-09
- **作者**: Anup Teejo Mathew, Anees Peringal, Daniele Caradonna, Fathinah Asma Izzati, Vincent Lebastard, Frederic Boyer et al.

Safe and adaptive physical interaction is one of the defining principles of soft robotics. These interactions often involve fast, highly dynamic motions with large deformations. While contact mechanics has matured for rigid-body dynamics, simulating such interactions accurately and efficiently for highly deformable and dynamic robots remains an open problem. We present a modular contact mechanics framework for hybrid soft-rigid robots based on the Geometric Variable Strain (GVS) approach, a geometrically exact, strain-based reduced-order model. Combined with GVS, a Lagrangian convex…

---

### [MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies](https://arxiv.org/abs/2612.14899v1)

- **arXiv**: `2612.14899v1`  |  **提交日期**: 2026-12-09
- **作者**: Yifan Liu, Fangyi Dai, Shiyuan Wang, Jiacai Wang, Changxin Huang, Yang Cong

Robotic world models can reduce the physics-simulator interactions and time required to train quadrupedal locomotion policies. However, learning accurate world models across diverse terrains remains challenging because of diverse contact dynamics. Terrain geometry also changes foot contact timing, making abrupt joint-velocity changes at touchdown difficult to predict. To address these challenges, this paper presents the Multi-Terrain Robotic World Model (MT-RWM) and an associated policy training framework. MT-RWM comprises a variational autoencoder-based terrain geometry encoder, the…

---

### [SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation](https://arxiv.org/abs/2612.14607v1)

- **arXiv**: `2612.14607v1`  |  **提交日期**: 2026-12-09
- **作者**: Xukun Qin, Pingrui Zhang, Haotian Wang, Xianqiang Gao, Zhongrui You, Junli Liu et al.

Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples physics from visual rendering, paired with SpatialWorld, a city-scale interactive world connecting…

---

## 📅 2026-12-09

### [Operator-Algebraic Equivalence of Hybrid Hamilton--Jacobi--Isaacs Reachability and Pontryagin Attainable Spaces via Connes Spectral Triples](https://arxiv.org/abs/2612.13435v1)

- **arXiv**: `2612.13435v1`  |  **提交日期**: 2026-12-08
- **作者**: Richard H. Sherman

We prove that for nonlinear hybrid dynamical games---including systems with bang--bang control switches realized as discrete automata---the backward reachable set governed by the Hamilton--Jacobi--Isaacs (HJI) viscosity equation is identically the Pontryagin Maximum Principle (PMP) attainable space. Classical control theory separates Pontryagin's ODE characteristic flow on the cotangent bundle $T^*S$ from Bellman--Isaacs PDE dynamic programming on the state space $S$: PMP yields smooth local bicharacteristics but suffers from shooting sensitivity and caustic breakdown, whereas HJI dynamic…

---

### [Execution-Constrained Action-Chunk Learning for Few-Episode Quadruped Locomotion Adaptation](https://arxiv.org/abs/2612.13137v1)

- **arXiv**: `2612.13137v1`  |  **提交日期**: 2026-12-08
- **作者**: Yumu Wang

Frozen quadruped locomotion stacks fail at localized contact phases under unmodeled terrain or payload mismatch. Adapting them on-site within 4-12 episodes via flat residual reinforcement learning (RL) perturbs Generation-0 behavior, triggers actuator slew limits, and breaks execution-attribution consistency and auditability under runtime safety filtering. We separate this problem into two layers. The shared EC-Chunk interface provides controller-specific event-aligned action topologies, semi-Markov elapsed-time discounting, zero-residual Generation-0 equivalence, physical-box and causal…

---

### [FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments](https://arxiv.org/abs/2612.12106v1)

- **arXiv**: `2612.12106v1`  |  **提交日期**: 2026-12-07
- **作者**: Shengding Liu, Bangguo Yu, Jie Ma, Ming Cao, Yi Zhu, Qiben Yan

Multi-agent robotic systems offer a promising approach to search and rescue in indoor fires, yet their systematic design and evaluation remain challenging. Real-fire experiments are dangerous, expensive, and difficult to reproduce, while existing embodied navigation benchmarks primarily target single-agent tasks in static, hazard-free environments. To address this gap, we present FireNav, the first physics-grounded benchmark for cooperative multi-agent navigation in dynamic indoor fire environments. Its underlying infrastructure, FireWorld, automatically transforms static 3D scenes into…

---

### [Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots](https://arxiv.org/abs/2612.11864v1)

- **arXiv**: `2612.11864v1`  |  **提交日期**: 2026-12-07
- **作者**: Shichao Zhou, Yulin Wang

Agile motion control for wheeled-quadruped robots remains challenging in both trajectory generation and closed-loop tracking. Existing trajectory optimization (TO) methods often rely on simplified single rigid-body dynamics (SRBD) or require per-skill weight retuning, while imitation learning policies mostly replay fixed trajectories or incur high storage or runtime costs for continuous command coverage. We present a framework linking SE(3) whole-body TO with online differentiable world-model imitation learning. For motion generation, SE(3) Lie-group and tangent-space parameterizations are…

---

## 📅 2026-12-08

### [Spinning Sidewinding: Gravity-Assisted Rolling for Rapid Snake Robot Locomotion](https://arxiv.org/abs/2612.11540v1)

- **arXiv**: `2612.11540v1`  |  **提交日期**: 2026-12-07
- **作者**: Hangjun Liu, Xiyuan Wang, Grigoriy Blekherman, Baxi Chong

Snake robots can access confined, cluttered environments, but typically at the cost of reduced locomotion performance. To date, sidewinding remains one of the most reliable gaits for snake robot self-propulsion. However, sidewinding faces two challenges. First, sidewinding robots are still slow compared with other mobile robots (e.g., wheeled or legged robots). Second, sidewinding is energetically inefficient and cannot be scaled up for longer or heavier robots. These limitations largely restrict snake robots to inspection and make tasks such as load carrying difficult. We address these…

---

### [FootAnchor: Gait-Grounded Metric Scale Refinement for Online 3D Mesh Recovery](https://arxiv.org/abs/2612.11369v1)

- **arXiv**: `2612.11369v1`  |  **提交日期**: 2026-12-07
- **作者**: Ti Wang, Xiaohang Yu, Mackenzie Weygandt Mathis

Online, world-grounded human mesh recovery (HMR) from monocular video needs a metric camera trajectory, yet the online state of the art, OnlineHMR, fixes the SLAM scale at initialization, so early errors persist. We observe that gait provides a scale reference such that during stance, the heel and forefoot are briefly stationary, so the foot's predicted metric motion relative to the camera must cancel the camera's displacement. We introduce FootAnchor, a training-free module that turns this constraint into closed-form scale estimates over short causal windows and fuses them online, without…

---

### [Input-Output Identification of Rhythmic Hybrid Dynamical Systems via Discrete-Time Harmonic Transfer Functions and Lifting](https://arxiv.org/abs/2612.11291v1)

- **arXiv**: `2612.11291v1`  |  **提交日期**: 2026-12-07
- **作者**: M. Mert Ankarali

Legged locomotion and other rhythmic behaviours are well described as hybrid dynamical systems with stable limit cycles. Near such a cycle, the response to small inputs is governed by a linear time-periodic system whose state dimension may change along the cycle, for example between flight and stance. This report shows how to identify that system from input-output data in the frequency domain. Sampling the motion on a set of Poincaré sections gives a discrete-time periodic system, which is described in two equivalent ways: by its harmonic transfer functions, which can be measured directly…

---

### [C3-LoRM: Unified Multi-Skill Locomotion Control for Wheel-Legged Robots via Contrastive Command-Conditioned Low-Rank Modulation](https://arxiv.org/abs/2612.11178v1)

- **arXiv**: `2612.11178v1`  |  **提交日期**: 2026-12-07
- **作者**: Xing He, Jiatao Ding, Liang Hu

Achieving unified multi-skill locomotion for a wheellegged robot via a single policy is challenging because wheel rolling, bipedal walking, jumping, base-height regulation, and terrain traversal involve distinct contact patterns and conflicting objectives. We propose Contrastive Command-Conditioned LowRank Modulation (C3-LoRM), a parameter-efficient architecture that represents skill-specific behaviors as command-conditioned low-rank residuals of a shared locomotion backbone. Unlike Mixture-of-Experts policies, C3-LoRM jointly learns the shared backbone and command-modulated low-rank…

---

### [Empowerment in Hybrid Dynamical Systems](https://arxiv.org/abs/2612.09137v1)

- **arXiv**: `2612.09137v1`  |  **提交日期**: 2026-12-05
- **作者**: Noam Smilovich, Daniel Polani, Stas Tiomkin

Empowerment is an information-theoretic, reward-free objective for intrinsically motivated behavior. It measures how much an agent's actions can change its future state. In continuous systems, estimating it reduces to a sensitivity analysis of the future state with respect to the control actions, which is straightforward when the dynamics are smooth. In contact-rich settings such as legged locomotion, however, the sensitivity must be propagated through hybrid events, where a control perturbation also shifts the time of each contact. Even soft-contact simulators suffer from this timing effect.…

---

### [ReLimb: Recovering Locomotion After Limb Loss with One Policy on a Wheel-Legged Robot](https://arxiv.org/abs/2612.08960v1)

- **arXiv**: `2612.08960v1`  |  **提交日期**: 2026-12-05
- **作者**: Zong Chen, Fei Pan, Xuebin Li, Xiang Zou, Yifei Jiang, Zhifei Teng et al.

When a wheel-legged robot loses a wheel, a calf, or an entire leg, its dynamics, ground contacts, and motor feedback change abruptly. We test the hypothesis that when the motor bus flags the motors that have gone silent, recovery needs no long-context adaptation: a single policy observing only the last 0.1 s of proprioception keeps the robot moving on command through such damage, switching from rolling to stepping when necessary. To build this policy, ReLimb, we enforce exact left-right equivariance by averaging the policy output with its reflection under mirrored inputs, which transfers…

---

### [SpatialNav: Revisit-Aware Spatial Exploration with Active Viewpoint Generation for Zero-Shot Object Navigation](https://arxiv.org/abs/2612.08660v1)

- **arXiv**: `2612.08660v1`  |  **提交日期**: 2026-12-05
- **作者**: Jingzhi Huang, Junkai Huang, Yuhang Peng, Keyu Mu, Hailong Huang, Haoyang Yang et al.

Zero-shot Object Navigation (ZSON) requires an agent to locate target objects in unseen environments without task-specific training. Recent advances in vision-language model (VLM) and large language model (LLM) have enabled open-vocabulary perception and semantic reasoning, motivating a growing body of work on hierarchical semantic memory maps and semantics-driven exploration. Despite their progress, existing approaches exhibit two common limitations: First, their exploration decisions depend heavily on semantic scores that can be misleading. Second, waypoint-centric navigation often treats…

---

### [LuBan: Learned-Dynamics Unrolled Backpropagation with Adversarial Natural-Gait Priors for Quadruped Locomotion](https://arxiv.org/abs/2612.08572v1)

- **arXiv**: `2612.08572v1`  |  **提交日期**: 2026-12-05
- **作者**: Leihong Xu, Kun Zhang, Zhaoyang Cai, Lei Zhang

Quadruped robots adjust stride, frequency, and posture across speeds, heights, and terrains while preserving natural gaits, yet sparse demonstrations cover only fixed speeds and nominal heights on flat ground. Model-free reinforcement learning discovers initial multi-gait behaviors, but high-variance returns limit foot-impact, symmetry, and crouch refinement. Reference-tracking backpropagation through time (BPTT) follows time-aligned trajectories that penalize stride and height extrapolation. We present LuBan, a world-model BPTT framework that refines a multi-gait policy initialized from…

---

## 📅 2026-12-07

### [Annealed Particle Consensus for Multimodal Motion Planning](https://arxiv.org/abs/2612.07001v1)

- **arXiv**: `2612.07001v1`  |  **提交日期**: 2026-12-04
- **作者**: Mizuho Aoki, Taku Okawara, Aoki Takanose, Kenji Koide, Shuji Oishi, Masashi Yokozuka

Sampling-based model predictive control (MPC) requires efficient exploration of high-dimensional control-sequence spaces under a limited sampling budget. A key challenge is to refine multiple promising solution candidates while preserving sufficient diversity among them. We propose Annealed Particle Consensus (APC), a unified framework that promotes consensus within promising solution regions while preserving diversity across them. By varying its parameters, APC continuously interpolates between single-mode exploitation and multimodal exploration. We evaluate APC on navigation tasks with…

---

### [AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments](https://arxiv.org/abs/2612.06980v1)

- **arXiv**: `2612.06980v1`  |  **提交日期**: 2026-12-04
- **作者**: Andrew Ting Yan Li, Zhelin Yang, Quentin Rouxel, Fei Chen

Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it, and must redo all of it for every new robot. We present AutoStageRL, which turns one human video and a robot description into a trained policy for any type of embodiment. A vision-language model (VLM) decomposes a long-horizon task into…

---

## 📅 2026-12-05

### [Language to Co-Design (L2D): Towards Self Evolving Robots](https://arxiv.org/abs/2612.06259v1)

- **arXiv**: `2612.06259v1`  |  **提交日期**: 2026-12-03
- **作者**: Kehlani Fay, Michael Tolley, Sha Yi, Xiaolong Wang

Designing a robot requires expertise in both complex mechanics and control, and relies on slow cycles of guessing, prototyping, and testing to find where design and behavior align. This raises a fundamental question: can robot design be made as simple as describing what we want a robot to do? We present Language to Co-Design (L2D), a training-free co-design framework that turns a prompt and a starting robot into an optimized design and controller, along with manufacturable parts. L2D introduces 1) prompt-to-design proposals grounded in measured physics, where language decides what to change…

---

### [A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots](https://arxiv.org/abs/2612.05736v1)

- **arXiv**: `2612.05736v1`  |  **提交日期**: 2026-12-03
- **作者**: Panna Zsoldos, Zsombor Zrubka, Péter Galambos

Quadruped robots are rapidly transitioning from research prototypes to deployable autonomous platforms in complex industrial environments. However, their technological maturity and operational bottlenecks remain fragmented across the literature. This paper presents a systematic scoping review, following the PRISMA-ScR guidelines, to evaluate 88 recent publications, screened and charted through an LLM-assisted pipeline under human verification. The final search was conducted on 4 June 2026. Our synthesis maps the primary deployment domains (predominantly Energy & Power, General Industrial, and…

---

### [Delay-Robust Tracking Control of Quadruped Robots via Adaptive Error Bounds](https://arxiv.org/abs/2612.04944v1)

- **arXiv**: `2612.04944v1`  |  **提交日期**: 2026-12-03
- **作者**: Gerardo Flores

Commercial quadruped robots such as the Unitree Go2 provide a body-velocity interface that simplifies trajectory tracking but leaves the underlying locomotion dynamics largely unknown. To address gait-induced delays, input limitations, and disturbances, we develop a barrier Lyapunov function (BLF) controller combined with an extended high-gain observer for disturbance estimation. The key idea is to adapt the tracking error bound rather than allow the barrier gain to grow excessively. We establish prescribed-bound tracking in the delay-free case and show that adapting the bound keeps the…

---

### [QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains](https://arxiv.org/abs/2612.04860v1)

- **arXiv**: `2612.04860v1`  |  **提交日期**: 2026-12-03
- **作者**: Quancheng Qian, Peng Zhai, Zonghao Zhang, Long Yang, Yujie Xiong, Yuqi Li et al.

Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and manipulation dexterity: traversing terrains introduces continuous base perturbations that constantly disturb state observations, significantly disrupting precise manipulation learning, whereas training exclusively on flat ground fails to…

---

### [CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots](https://arxiv.org/abs/2612.04854v1)

- **arXiv**: `2612.04854v1`  |  **提交日期**: 2026-12-03
- **作者**: Yang Ren, Nianjin Ye, Haipeng Li, Bo Yang, Hai Jiang, Menglong Yang et al.

Reliable odometry for quadruped robots remains challenging under unreliable contact and degraded visual observations. Motion commands provide useful priors, while the actual motion of the robot would differ from its intended motion. The key challenge is to exploit these priors while accounting for execution-dependent deviations through proprioceptive feedback. We propose CoKIO, a command-conditioned kinematic-inertial odometry (KIO) framework that explicitly combines nominal motion with learned residual corrections. Command integration supplies a metric translation prior, while gyroscope…

---

### [Learning Visual Navigation Policies through Differentiable Motion Prediction](https://arxiv.org/abs/2612.04842v1)

- **arXiv**: `2612.04842v1`  |  **提交日期**: 2026-12-03
- **作者**: Longrui Yang, Nianjin Ye, Zhenyu Hou, Bo Yang, Bingling Huang, Yang Ren et al.

Quadruped navigation requires velocity commands that account for the execution response of the robot and its locomotion controller. We learn compact visual navigation policies through a differentiable motion predictor trained on recorded execution. The predictor maps measured states and candidate commands to future planar poses and body velocities. During offline imitation learning, it remains frozen while trajectory, footprint-aware safety, and reference endpoint losses update the policy through predicted motion. The policy combines depth, a local goal, recent commands, and causal motion…

---

### [UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains](https://arxiv.org/abs/2612.04822v1)

- **arXiv**: `2612.04822v1`  |  **提交日期**: 2026-12-03
- **作者**: Jimin Song, Yongsik Jin, Sang Jun Lee

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations into compact latent representations. However, these latent representations are incorporated into the policy input without an explicit estimate of perceptual reliability, which may degrade locomotion performance under ambiguous or temporally inconsistent depth observations. In this work, we propose Uncertainty-Aware World Model-based…

---

## 📅 2026-12-04

### [Compressing a Learned Quadruped Simulator: Accuracy over Long Rollouts and Cost on a CPU](https://arxiv.org/abs/2612.04208v1)

- **arXiv**: `2612.04208v1`  |  **提交日期**: 2026-12-02
- **作者**: Joyjeet Singh

Robots can learn controllers inside a learned simulator, a network run forward on its own predictions (a rollout). Compressing it for a robot is usually judged one step ahead, yet a rollout feeds every error back. We compress a recurrent quadruped dynamics model and score each variant, at horizons up to 368 steps, by the share it keeps of the model's advantage over predicting no change. Pre-registered tests show that 8-bit dynamic quantization keeps at least 90% of that advantage; whether its damage grows with the horizon is not settled. Removing recurrent units and fine-tuning keeps most of…

---

### [Robot Only Looks Once: Advancing ERP-Native Open-Vocabulary Panoramic Referring Segmentation for Embodied Target Acquisition and Inspection](https://arxiv.org/abs/2612.04024v1)

- **arXiv**: `2612.04024v1`  |  **提交日期**: 2026-12-02
- **作者**: Yunxiao Yang, Kai Luo, Haoran Lin, Di Wen, Ruiping Liu, Kunyu Peng et al.

Language-guided robotic inspection requires identifying a specific physical target before navigation, yet limited-field-of-view sensing may require exploratory robot motion. A single equirectangular projection (ERP) panorama provides omnidirectional coverage, but pixel-level grounding remains challenging due to instance ambiguity, panoramic geometry, and open-vocabulary generalization. We introduce Robot Only Looks Once (ROLO), a setting for grounding language-referred targets visible in one initial panorama. To enable this setting, we propose OV-PRS, an ERP-native open-vocabulary panoramic…

---

### [C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer](https://arxiv.org/abs/2612.03677v1)

- **arXiv**: `2612.03677v1`  |  **提交日期**: 2026-12-02
- **作者**: Shubham Bhardwaj, Chandrajit Bajaj

Predicting how a physical system behaves after a structural change, such as wiring a new generator into a power grid or reusing a leg model on another robot, is hard because the proposed configuration has no training data and testing it directly risks failure. We introduce C-PHAST, a compositional port-Hamiltonian world model that separates how components store and dissipate energy from how they interact. Repeated components share one learned local law, while power-preserving interconnections assemble them into new configurations without retraining and infer hidden starting states from…

---

### [T2S-MPC: Real-Time Online Adaptive Model Predictive Control for Continuously Changing Dynamics](https://arxiv.org/abs/2612.03242v1)

- **arXiv**: `2612.03242v1`  |  **提交日期**: 2026-12-02
- **作者**: Zeyu Shen, Shiji Peng, Enrique Mallada, Zhuoyuan Wang, Laixi Shi

Robots deployed in the physical world often operate under time-varying dynamics, where evolving disturbances, contact conditions, and system properties can cause persistent model mismatch and degrade closed-loop performance. Learning-based model predictive control (MPC) provides a natural framework for addressing this mismatch, but existing online approaches face challenges in continuously adapting ex- pressive dynamics models while meeting tight computational requirements. We propose two-timescale model predictive control (T2S-MPC), a fully online learning-based MPC framework for real-time…

---

## 📅 2026-12-02

### [Diagnosing and Characterizing Actuator Latency and Estimation Mismatch in Low-Cost Servo-Actuated Quadruped Locomotion](https://arxiv.org/abs/2612.01882v1)

- **arXiv**: `2612.01882v1`  |  **提交日期**: 2026-12-01
- **作者**: Chaitanya Parate, Akash Kumar, Jagadeesh Kadiyam

Moving a simulation-trained quadruped policy onto a low-cost robot exposes timing and estimation mismatches all along the command-to-foot chain. On the Hiwonder ROSpug, an STM32 co-processor serves only one servo read per request (about 20~ms each, 240~ms for 12 joints), so our 20~Hz (50~ms) controller has to walk open-loop on a software observer. Swapping the nominal 40~ms first-order filter for an unshifted second-order observer halves benchtop prediction error, yet 36 runway trials ($N=4$ seeds) show no statistically detectable gain. We audit the full pipeline to find out why. Direct SDK…

---

### [ReKAP: Residual Koopman Adaptation of Pretrained World Models](https://arxiv.org/abs/2612.00711v1)

- **arXiv**: `2612.00711v1`  |  **提交日期**: 2026-12-01
- **作者**: Yinhong Qin, Sriram S. K. S. Narayanan, Umesh Vaidya, Luyang Zhao

A pretrained world model can become inaccurate when a robot changes policy, encounters new terrain, or carries an unknown load. Retraining the world model can be costly, raising two research questions: when is lightweight online correction sufficient to adapt a pretrained world model, and when does improved prediction translate into better robot performance? To explore these questions, we introduce a compact error-feedback predictor that is fitted by ridge regression and adapted using recursive least squares, with corrected states fed back into the model's recurrent history. Our experiments…

---

## 📅 2026-12-01

### [Land-Water Co-Simulation of an Amphibious Quadruped Leg: Joint Loads, Speed Effects and Hydrodynamic Sensitivity](https://arxiv.org/abs/2611.41707v1)

- **arXiv**: `2611.41707v1`  |  **提交日期**: 2026-11-30
- **作者**: Akash Kumar, Jagadeesh Kadiyam

Legged robots that walk on the seabed and cross the shoreline must work with joint actuators sized for both media, yet the loads a leg meets in water and on land are rarely compared under identical conditions. This paper presents a simulation framework in which the same three-joint quadruped leg, with the same leg trajectory and joint controller, is run on land in Gazebo and in still water in Stonefish, with buoyancy, pressure drag, skin friction and added mass applied to every link. Because the leg is almost neutrally buoyant, water removes the gravity load that dominates on land: at 0.20…

---

### [QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation](https://arxiv.org/abs/2611.40244v1)

- **arXiv**: `2611.40244v1`  |  **提交日期**: 2026-11-30
- **作者**: Zhiming Xu, Xu Li, Yi Zou, Lei Zhao, Jiawei He

Autonomous quadrupedal loco-manipulation systems remain underexplored. Extending humanoid vision-language-action (VLA) pipelines is not straightforward, as this composite embodiment has no direct kinematic counterpart from which motion references can be retargeted. This raises two open questions: how an arm-body-coordinated whole-body controller should be derived, and how it should be bridged with a VLA policy using an appropriate action representation. Our key insight is that coordination discovery and execution can be separated. We first train a whole-body controller that discovers arm-body…

---

### [A Reach-to-Push Curriculum for Learning Non-Prehensile Loco-Manipulation Across Object Families](https://arxiv.org/abs/2611.39775v1)

- **arXiv**: `2611.39775v1`  |  **提交日期**: 2026-11-29
- **作者**: Ebasa Temesgen, Minghao Zou, Maria Gini, Karthik Desingh

Arm-mediated pushing lets a mobile manipulator reposition large or geometrically complex objects without first acquiring a grasp. Learning this behavior is difficult because rewards based on object motion provide little guidance for establishing a useful robot-object contact. We present a hierarchical reinforcement-learning system for goal-conditioned non-prehensile pushing with a quadrupedal mobile manipulator. A high-level policy jointly commands planar base velocity and six arm-joint targets, while a frozen low-level locomotion policy stabilizes the legged base. During training, we reward…

---

### [Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer](https://arxiv.org/abs/2611.39423v1)

- **arXiv**: `2611.39423v1`  |  **提交日期**: 2026-11-29
- **作者**: Hanzhong Zhong, Dongjie Zhu, Yu Chen, Xiang Li

Learning coordinated behaviors in multi-agent systems remains challenging due to delayed scoring events, strong inter-agent coupling, and large joint action spaces, which make model-free exploration highly sample-inefficient. We study this problem in multi-quadruped robot soccer, which is a representative and commonly-used benchmark. Specifically, each robot selects among pretrained repositioning, dribbling, and kicking skills together with continuous command parameters while competing against mobile opponents through self-play. We propose an online model-based multi-agent reinforcement…

---

### [ViSiR-Parkour: Visual Sim-to-Real Locomotion for Scalable and Generalizable Legged Robot In-the-Wild Parkour](https://arxiv.org/abs/2611.39105v1)

- **arXiv**: `2611.39105v1`  |  **提交日期**: 2026-11-28
- **作者**: Haitong Wang, Souren Pashangpour, Matthew Lisondra, Yaseen Rehman, Goldie Nejat

Visual locomotion methods for legged robot parkour face challenges in transferring policies from simulations to real-world environments as well as generalizing to unseen terrain geometries and layouts. In this paper, we introduce Visual Sim-to-Real Parkour (ViSiR-Parkour), a novel architecture for generalizable legged robot parkour in the wild. ViSiR-Parkour trains a single teacher policy with privileged observations on a scaled-up distribution of diverse primitive and combination terrains. A unique progress-aware terrain reallocation (PATR) curriculum learning approach uses traversal success…

---

### [Subterra: An Open-Source Validated Benchmark for GNSS-Denied Tunnel Navigation](https://arxiv.org/abs/2611.38817v1)

- **arXiv**: `2611.38817v1`  |  **提交日期**: 2026-11-28
- **作者**: Abhishek Seetharamu, Badrikanath Praharaj, Sreeram M.

Underground and subway tunnels are among the hardest settings for autonomous navigation: they are Global Navigation Satellite System (GNSS) denied because no satellite signal penetrates the surrounding rock, and geometrically degenerate - long, featureless, near-uniform cross-sections offer almost no landmarks, so onboard state estimation drifts along the tunnel axis. We present Subterra, an open-source benchmark for GNSS-denied tunnel navigation whose difficulty is inherited rather than designed: its geometry is reconstructed directly from real LiDAR in the GEODE dataset and released as a…

---

### [Contact-Consistent Learning of Persistent Route Memory for Blind Legged Navigation](https://arxiv.org/abs/2611.38548v1)

- **arXiv**: `2611.38548v1`  |  **提交日期**: 2026-11-28
- **作者**: Zichen Feng, Hansheng Liang, Weifeng Huang, Bin Xu

Legged robots can recover from collisions using proprioceptive feedback, but recovery does not imply route memory: that a later decision remembers what the contact revealed. We find that widening the privileged teacher that supervises such memory from contacted wall segments to the full map makes it a stronger controller and the distilled student worse, so the supervision boundary rather than teacher strength governs what transfers. Acting on this, we present Contact-to-Latent Navigation (CTLN), whose teacher sees only wall segments revealed by physical contact. CTLN distills a 32-dimensional…

---

## 📅 2026-11-30

### [PDM: Improved Adversarial Imitation Learning for Legged Robots via Parallel-Policy Distribution Matching](https://arxiv.org/abs/2611.37622v1)

- **arXiv**: `2611.37622v1`  |  **提交日期**: 2026-11-27
- **作者**: Jiahui Zhang, Zeren Luo, Yimin Han, Yeke Chen, Shihao Dong, Liu Zhao et al.

Adversarial imitation learning enables agents to acquire skills from expert demonstrations, but early discriminator saturation can leave policies with uninformative rewards. We introduce Parallel-Policy Distribution Matching (PDM), a multi-task reinforcement learning framework with separate tracking and downstream policies. Both policies are trained concurrently from scratch with distinct tracking and task objectives. The tracking policy follows reference motions and generates physically feasible trajectories online. Stochastic rollouts from both policies provide samples for discriminator…

---

### [What Transfers in Navigation? Scaling Across Embodiments with Shared and Corrective Experience](https://arxiv.org/abs/2611.37301v1)

- **arXiv**: `2611.37301v1`  |  **提交日期**: 2026-11-27
- **作者**: Jintao Kong, Yingnan Guo, Zedong Chu, Mu Xu, Weihuang Chen, Hongbin Sun

To guide data collection across embodiments, we study which navigation behaviors transfer through shared experience and which failures require corrections at states reached after policy deviations. We propose NaviBridge, a unified world-action model that jointly predicts future observations and actions for indoor and outdoor point-goal navigation, aerial instruction following, and driving. At fixed source proportions, more data improve outdoor navigation, driving, and aerial instruction following, while indoor performance plateaus earlier. With the full corpus, NaviBridge achieves 40.74 EPDMS…

---

### [FIDO the Robot Dog: Learning Dynamics Models via In-the-Wild Fetch](https://arxiv.org/abs/2611.37297v1)

- **arXiv**: `2611.37297v1`  |  **提交日期**: 2026-11-27
- **作者**: Michelle Pan, Maximilian Du, Sriram Yenamandra, Ajay Sridhar, Mark Zolotas, Dorsa Sadigh et al.

Learning generalizable dynamics models requires diverse, grounded training data. Existing approaches trained on internet-sourced data are constrained by the availability of high-quality samples, while the diversity of real-world data collection efforts is limited by infrastructure and operator demands. In our work, we propose collecting dynamics data through natural, embodied robot interactions. We present Fetch Interaction for Dynamics Observation (FIDO), a robot quadruped that collects in-the-wild dynamics data by playing fetch. FIDO first observes a ball trajectory thrown by a user. Then,…

---

### [Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion](https://arxiv.org/abs/2611.36777v1)

- **arXiv**: `2611.36777v1`  |  **提交日期**: 2026-11-27
- **作者**: Fatemeh Alvankarian, Samarth Chopra, Juan Esteban Carlier Blanco, Owen M. Hoffman, Jianyu An, Jing Liang et al.

We present VisPro-Phys, a vision-supervised learning-based framework for estimating terrain physical properties from proprioceptive data to support outdoor navigation. This is motivated by the limitations of exteroceptive sensors to identify occluded terrain. We consider three terrain properties: static friction, stiffness, and geometric roughness. Rather than estimating precise physical property values, which would require costly ground-truth measurements across large-scale outdoor environments, we employ a vision-language model (VLM) to generate pseudo-ground-truth labels for physical…

---

## 📅 2026-11-26

### [$μ$MPC: Microsecond-Scale Nonlinear and World Model Control from Edge to GPU via Koopman-Linearized Precompilation](https://arxiv.org/abs/2611.34597v1)

- **arXiv**: `2611.34597v1`  |  **提交日期**: 2026-11-25
- **作者**: Devesh Nath, Glen Chou

We present $μ$MPC, a fast model predictive control (MPC) framework that reduces online computation using learned Koopman-linearized dynamics. By precomputing finite-horizon control-to-output maps, $μ$MPC eliminates lifted-state trajectories, yielding an action-only Koopman-Compiled QP (KC-QP) with $Hn_u$ decision variables, independent of lifted dimension. A fixed, precomputed primal operator enables efficient primal-dual iterations using only matrix-vector products and projections, accommodating changing goals and constraints without refactorization. This efficiency also enables…

---

### [Autonomous Vineyard Exploration using LiDAR Sensing: A Field Evaluation on Legged-Wheeled Quadruped Robot](https://arxiv.org/abs/2611.34246v1)

- **arXiv**: `2611.34246v1`  |  **提交日期**: 2026-11-25
- **作者**: Spencer Sweeney, Hongbo Li, Michael Ziegltrum, Dimitra Koumoutsou, Andromachi Maria Delfaki, Taskin Padir et al.

Autonomous navigation in vineyards presents significant challenges due to uneven terrain, sparse vegetation, and the repetitive geometric nature of vineyard rows. This paper evaluates a LiDAR-based autonomous exploration system deployed on a Unitree Go2 Wheeled quadruped robot. Our approach utilizes an iterative RANSAC-based line detection pipeline to identify vineyard rows and a finite-state navigation strategy to govern row selection and traversal. Field evaluations conducted at Denbies Vineyard (UK) demonstrate the system's ability to perform sustained autonomous row following, completing…

---

### [CoTAMP: Cooperative Task and Motion Planning for Quadruped Robots with Large Language Models](https://arxiv.org/abs/2611.33911v1)

- **arXiv**: `2611.33911v1`  |  **提交日期**: 2026-11-25
- **作者**: Woojin Kim, Jemin Hwangbo

Some environments cannot be traversed by a single quadruped robot, for example a ledge that one robot can climb only from its partner's back or a gap that must be bridged with boxes. Solving them requires cooperative task and motion planning (TAMP). Previous works are limited to the motions of a single robot or only select actions from a predefined set of skills. We propose a framework with two parts: task planning that invents motions not defined in advance, and motion generation that realizes the invented motions. Both parts consist of large language model (LLM)-based modules and code-based…

---

### [FOCI: Trajectory Optimization on Gaussian Splats for Gaussian Robots](https://arxiv.org/abs/2611.33380v1)

- **arXiv**: `2611.33380v1`  |  **提交日期**: 2026-11-24
- **作者**: Mario Gomez Andreu, Carlos Martinez Cuenca, Maximum Wilder-Smith, Victor Klemm, Vaishakh Patil, Marco Hutter et al.

3D Gaussian Splatting (3DGS) has recently gained popularity as a faster alternative to Neural Radiance Fields (NeRFs) in 3D reconstruction and view synthesis methods. Leveraging the spatial information encoded in 3DGS, this work proposes FOCI (Field Overlap Collision Integral), an algorithm that is able to optimize trajectories directly on the Gaussians themselves. FOCI leverages a novel and interpretable collision formulation for 3DGS using the notion of the overlap integral between Gaussians. The formulation presented applies to different robot morphologies (e.g., fixed and mobile base…

---

## 📅 2026-11-25

### [AirLeg: A Robust and Accurate Self-Supervised Visual-Inertial-Leg SLAM System](https://arxiv.org/abs/2611.32523v1)

- **arXiv**: `2611.32523v1`  |  **提交日期**: 2026-11-24
- **作者**: Kuan Xu, Tianxin Hu, Ruofei Bai, Ruimeng Liu, Yuefan Hao, Zeyu Jiang et al.

Visual-inertial-leg (VIL) state estimation offers cost-effective localization for legged robots, adding only a camera to the onboard IMU and joint encoders. However, learning-based leg odometry is limited by its supervision: networks trained in simulation suffer from the sim-to-real gap, while real-world labels require costly sensors or inherit the errors of visual estimates. To address this, we present AirLeg, a self-supervised VIL SLAM system in which vision and leg proprioception improve each other from training to deployment. We pre-train the leg odometry network in simulation and adapt…

---

### [Does Research-Paper Context Improve LLM-Generated Quadruped Navigation? An Exploratory Simulation Study](https://arxiv.org/abs/2611.32381v1)

- **arXiv**: `2611.32381v1`  |  **提交日期**: 2026-11-24
- **作者**: Barnabas Juhasz, Rolf Pfister

Large language models can write competent robot navigation code, but not only does the research on the topic advance, a model may also, due to the volume of findings, fail to recall relevant findings and apply them to the task at hand. In this work, we test whether providing particular research papers as context improves the LLM-written navigation code for the Go2 quadruped, with the LLM (Claude Opus 5) and locomotion policy frozen. Specifically, we compare the navigation controllers the LLM writes when provided with and without particular papers across three settings: behavior trees,…

---

### [SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems](https://arxiv.org/abs/2611.29912v2)

- **arXiv**: `2611.29912v2`  |  **提交日期**: 2026-11-23
- **作者**: Jiarui Guo, Jinkai Zhang, Yuanhong Yu, Yongchen Zai, Futang Zhu, Ruizhen Hu et al.

This paper addresses the challenge of scene-level memory design for efficient navigation across sessions and successive object goals. Recent methods commonly represent a scene using scene graphs or image--text records. However, dense scene-graph representations impose substantial reasoning and context overhead on multimodal large language models, while image--text records cannot be directly converted into executable geometric routes. To address these limitations, we propose SuperNav-1.5, an agentic navigation system equipped with a structured spatial memory constructed by the agent. The…

---

## 📅 2026-11-24

### [Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation](https://arxiv.org/abs/2611.30173v1)

- **arXiv**: `2611.30173v1`  |  **提交日期**: 2026-11-23
- **作者**: Shrikrishna Bhagirath Rajule, Srinath Neelamagam, Aniket Bera

Dense visual SLAM built on learned two-view geometry is evaluated in good light; in low light it fails silently. Two frames of 9-level quantized noise, no scene at all, give MASt3R-SLAM's network a cross-view geometric self-consistency of 0.936; a real dark frame pair gives 0.935. Starved of structure, the network invents the same geometry for both views and the system trusts the agreement: on a dark sequence it consumes 1,605 frames, emits 7 keyframes, rejects no factor-graph edges and reports full frame rate, while over 95% of the correspondences it accepts violate the ground-truth epipolar…

---

### [Value function based Reward shaping for safety in quadrupeds](https://arxiv.org/abs/2611.30133v1)

- **arXiv**: `2611.30133v1`  |  **提交日期**: 2026-11-23
- **作者**: Janani S K, Manan Tayal, Shishir N. Y Kolathaya

Reinforcement Learning (RL) has progressed from simple control tasks to complex real-world challenges with large state spaces. While RL excels in these tasks, training time remains a limitation. Reward shaping is a popular solution, but existing methods often rely on value functions, which face scalability issues. This paper presents a novel safety-oriented reward-shaping framework inspired by barrier functions, offering simplicity and ease of implementation across various environments and tasks. To evaluate the effectiveness of the proposed reward formulations, we conduct simulation…

---

### [Design of a Compact Cable-driven 4-DoF Salamander Robotic Limb with Large Range of Motion and High Load Capacity](https://arxiv.org/abs/2611.30026v1)

- **arXiv**: `2611.30026v1`  |  **提交日期**: 2026-11-23
- **作者**: Zhuowen Li, Qiyuan Fu, Auke Ijspeert

A compact yet agile and powerful limb is essential for amphibious legged robots that transition between spine-based swimming and leg-based terrestrial walking, as salamanders do. Salamander limbs combine large ranges of motion (ROM), multiple degrees of freedom (DoFs), and high load capacity. These features enable swinging and body-weight support during walking, as well as folding alongside the body during swimming. Their proximal kinematics can be represented by three rotational DoFs at the hip and one at the knee. Replicating these capabilities within a compact robotic limb is challenging…

---

### [SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems](https://arxiv.org/abs/2611.29912v1)

- **arXiv**: `2611.29912v1`  |  **提交日期**: 2026-11-23
- **作者**: Jiarui Guo, Jinkai Zhang, Yuanhong Yu, Yongchen Zai, Futang Zhu, Ruizhen Hu et al.

This paper addresses the challenge of scene-level memory design for efficient navigation across sessions and successive object goals. Recent methods commonly represent a scene using scene graphs or image--text records. However, dense scene-graph representations impose substantial reasoning and context overhead on multimodal large language models, while image--text records cannot be directly converted into executable geometric routes. To address these limitations, we propose SuperNav-1.5, an agentic navigation system equipped with a structured spatial memory constructed by the agent. The…

---

## 📅 2026-11-23

### [What Must a Model Tell a Planner? Outcome Interfaces for Risk-Aware Planning After Robot Damage](https://arxiv.org/abs/2611.27939v1)

- **arXiv**: `2611.27939v1`  |  **提交日期**: 2026-11-20
- **作者**: Hassan Iqbal, Krishna Kumar

When a robot is damaged, it must decide which routes it can still afford, and the amount of risk it may accept can change from one mission to the next. We argue that whether a learned model helps such a robot depends on its decision interface, that is, on what the model hands to the planner. A decision policy tells the planner what to do, whereas an outcome model, a kind of world model, predicts the consequences of each route. We study simulated Unitree Go2 quadrupeds and H1 humanoids with weakened motors, added payloads, or reduced foot friction. We compare four interfaces. The first is a…

---

### [LiDAR Signals for Robot Locomotion: Spherical Range Images Enable Robust Sim-to-Real Transfer](https://arxiv.org/abs/2611.27223v1)

- **arXiv**: `2611.27223v1`  |  **提交日期**: 2026-11-20
- **作者**: Nian Liu, Xinyi Tong, Ming Ren, Long Ye, Zhaofeng He

Existing legged-locomotion systems commonly rely on depth images or online elevation maps. However, depth-based policies suffer from perceptual sim-to-real discrepancies due to imperfect depth sensor modeling, while map-based approaches are vulnerable to drift and misalignment. LiDAR offers direct measurements of the surrounding geometry, but raw LiDAR scans lack a compact, structured representation for high-frequency control. We propose a LiDAR perception pipeline that maintains perceptual consistency across simulation and reality through sensing- and representation-level alignment. At the…

---

### [PACE: Policy Augmentation and Compensation With Explicit Disturbance Estimation for Robust Locomotion](https://arxiv.org/abs/2611.27061v1)

- **arXiv**: `2611.27061v1`  |  **提交日期**: 2026-11-20
- **作者**: Shixuan Han, Yuyang Wang, Jingting Jia, Zeshuai Chen, Jindou Jia, Kexin Guo et al.

Reinforcement learning has made quadrupedal locomotion remarkably robust. To handle unmodeled dynamics and external disturbances, domain randomization is usually employed to make a policy hedge against every condition it might meet. However, maintaining accurate tracking across varying dynamics and generalizing beyond the sampled range remain challenging. Here we show that explicitly estimating the disturbance and feeding the resulting estimation back into both the policy and the controller can relax this compromise. We introduce Policy Augmentation and Compensation with Explicit disturbance…

---

## 📅 2026-11-20

### [LocoMuJoCo: A Comprehensive Imitation Learning Benchmark for Whole-Body Control](https://arxiv.org/abs/2611.26293v1)

- **arXiv**: `2611.26293v1`  |  **提交日期**: 2026-11-19
- **作者**: Firas Al-Hafez, Davide Tateo, Oleg Kaidanov, Aditya Bhatt, Artur Zelik, Zhengyi Luo et al.

LocoMuJoCo is an open-source benchmark for imitation learning (IL) and reinforcement learning (RL) on whole-body control. The library couples MuJoCo (CPU) with MJX and the MjWarp backend (GPU) under a single API, exposes 9 humanoid, 3 (musculo-)skeletal, and 4 quadruped embodiments, and ships a curated native motion-capture dataset for every humanoid, to which it can also retarget AMASS and LAFAN1. A modular plug-in architecture makes observations, rewards, control modes, terrains, and domain randomization fully interchangeable, while compact JAX implementations of many RL and IL algorithms…

---

### [A Practical Proprioceptive Data Collection Utility for the Unitree GO1](https://arxiv.org/abs/2611.26146v1)

- **arXiv**: `2611.26146v1`  |  **提交日期**: 2026-11-19
- **作者**: Jack Anders Smitterberg, Tan Chen

The Unitree Go1 is a widely used platform for legged robotics research, yet collecting proprioceptive data from it is unnecessarily difficult: the Unitree SDK is sparsely documented, and ROS1 (Robot Operating System), the Go1's native middleware, is fully deprecated. We present an open-source graphical utility that enables researchers to reliably record proprioceptive data from the Go1, including joint states, IMU (Inertial Measurement Unit) readings, foot force sensor data, and gyroscope measurements, without requiring ROS expertise. The tool provides a simple GUI (Graphical User Interface)…

---

### [Learning optimal gaits and styles for terrain-adaptive quadruped locomotion](https://arxiv.org/abs/2611.25958v1)

- **arXiv**: `2611.25958v1`  |  **提交日期**: 2026-11-19
- **作者**: Guillaume Bellegarda, Auke Ijspeert

Animals use many different gaits to locomote at different speeds across varying terrains. A longstanding question in biology and robotics is: which gait is best? This question is most often addressed from an energy-efficiency perspective on flat terrain, leaving open how the answer depends on terrain and on the criterion optimized. Here we show that gait optimality is determined jointly by terrain, performance metric, and velocity. We use deep reinforcement learning and networks of abstract oscillators, modeling spinal central pattern generators, to learn 11 quadrupedal gaits across diverse…

---

### [Collision-Free Is Not Enough: Passage-Conditioned Navigation for Wheeled-Legged Robots](https://arxiv.org/abs/2611.25788v1)

- **arXiv**: `2611.25788v1`  |  **提交日期**: 2026-11-19
- **作者**: Wai Ka Sun, Waiyiu Pong, Bowen Wang

A collision-free detour can still bring a legged robot to the next stair or ledge a few centimetres or degrees off, and a fixed locomotion skill, factory or learned, can stall or fall. Existing methods prevent this with a robot model or extensive trial and error, but on a new site with unknown skills neither is available, so they cannot be used. We find that a single 27-minute teaching session already supplies what these methods have to derive or learn: for every stair and ledge, one crossing the skill has completed. Our method, passage-conditioned navigation, makes the route remember how…

---

### [Bridging vision-language reasoning and learned control for legged navigation in the wild](https://arxiv.org/abs/2611.25215v1)

- **arXiv**: `2611.25215v1`  |  **提交日期**: 2026-11-18
- **作者**: Takahiro Miki, Robin Schmid, Manthan Patel, Turcan Tuna, Julia Richter, Julian Nubert et al.

Autonomous navigation in diverse real-world environments remains one of the greatest challenges in robotics. It demands both robust low-level motion control to handle diverse terrain and high-level reasoning to interpret environmental cues. We present ROAM (Robust Open-world Autonomous Mobility), a system that enables legged robots to perform kilometer-scale navigation in complex alpine and urban settings. ROAM combines the world knowledge of a Vision-Language Model (VLM), pre-trained on internet-scale data, with robust locomotion and local planning policies learned in simulation via…

---

## 📅 2026-11-19

### [SearchDiffusion: Information-Guided Diffusion Planning for Object Search](https://arxiv.org/abs/2611.24375v1)

- **arXiv**: `2611.24375v1`  |  **提交日期**: 2026-11-18
- **作者**: Sausar Karaf, Dmitrii Plotnikov, Alexey Kotcov, Dzmitry Tsetserukou

Object search in unknown environments requires robots to gather useful observations while avoiding obstacles and accounting for limited sensor visibility. We present SearchDiffusion, a diffusion-based planner that generates position and heading trajectories using a learned dense utility map. The map represents geometric accessibility, useful visibility, and semantic progress. It conditions trajectory generation and provides an objective for sampling guidance. Sampled map hypotheses provide additional geometric context, while geometric and heading guidance, validity checks, and analytical…

---

### [Proprioceptive Simultaneous Base and Terrain Elevation Estimation for Legged Robot Locomotion](https://arxiv.org/abs/2611.24310v1)

- **arXiv**: `2611.24310v1`  |  **提交日期**: 2026-11-18
- **作者**: Michael Maravgakis, Stylianos Piperakis, Panos Trahanias

Legged robots in visually degraded environments must rely exclusively on proprioceptive sensing, under which global position and yaw are unobservable. Vertical drift is particularly detrimental, as it corrupts the height reference required by swing-leg trajectories and can destabilize the robot. We treat the terrain itself as a persistent proprioceptive landmark: every footstep provides a height measurement that anchors the vertical axis. We propose Simultaneous Base and Elevation Estimation (SBEE), a real-time open-source framework in which a Left-Invariant Extended Kalman Filter (LI-EKF)…

---

### [BEV-Diffusion: Camera-Only Traversability Navigation with BEV Memory and Efficient Cross-Robot Adaptation](https://arxiv.org/abs/2611.24155v1)

- **arXiv**: `2611.24155v1`  |  **提交日期**: 2026-11-18
- **作者**: Iana Zhura, Timofei Kozlov, Dmitrii Plotnikov, Ivan Valuev, Miguel Altamirano Cabrera, Dzmitry Tsetserukou

Robot navigation requires both an understanding of the scene and an efficient adaptation to new robots, yet current methods rely on expensive LiDAR sensors, long mapping and modular pipelines. We present BEV-Diffusion, a camera-only model that learns a bird's-eye view (BEV) traversability map, its uncertainty and the path in a single network. A frozen DINOv2 backbone encodes consecutive RGB frames, which inverse perspective mapping and Bayesian fusion lift into the BEV, and a ranking loss keeps outdoor traversability graded rather than binary, separating asphalt from grass (median 0.94 vs.…

---

### [BiPathCPG: A Novel Load-Sharing Design Architecture for Compound Planetary Gearboxes](https://arxiv.org/abs/2611.24142v1)

- **arXiv**: `2611.24142v1`  |  **提交日期**: 2026-11-18
- **作者**: Deepak Kapa, Aman Singh, Saketh Vegesna, Suryank Joshi, Mayank Goswami, Shishir Kolathaya

Quasi-Direct Drive (QDD) actuators are widely used in legged robots due to their low reflected inertia, high backdrivability, and high torque density, commonly employing planetary or cycloidal gearboxes. Single-stage planetary gearboxes offer high efficiency but limited torque density; multi-stage designs improve torque density at the cost of efficiency; and cycloidal gearboxes provide high stiffness but suffer from torque ripple. Compound Planetary Gearboxes (CPG) offer a compromise, but conventional designs result in increased actuator width, mass, and reduced torsional stiffness in…

---

### [WAM-Policy: World Action Models with On-Policy Distillation for Quadrupedal Loco-Manipulation](https://arxiv.org/abs/2611.24011v1)

- **arXiv**: `2611.24011v1`  |  **提交日期**: 2026-11-18
- **作者**: Junlin Long, Xu Deng, Yiran Wang, Yue Yang, Yang Zhao, Zeyu Zhang

Arm-free quadrupeds can perform loco-manipulation, walking on three legs while manipulating with a front leg, yet no existing policy for it follows language instructions. World action models (WAMs) have emerged as effective language-conditioned manipulation policies, but are pretrained for robot arms and sample slowly. WAM-Policy turns one WAM into a quadrupedal loco-manipulation policy via two stages. The first, Cross-Morphology Policy Adaptation and Acceleration, adapts the arm-centric WAM to quadrupeds and distills the transferred policy into a student with one video and two action steps…

---

### [Effects of Locomotion and Viewpoint Control on Immersive Robot Telepresence for Navigation and Inspection](https://arxiv.org/abs/2611.23939v1)

- **arXiv**: `2611.23939v1`  |  **提交日期**: 2026-11-18
- **作者**: Ammaar Zaman, Neven ElSayed, Oliver Prentner, Mohamed Ellethy, Mostafa M. Lotfy, Maram Selsabila Mahmoudi et al.

In many robot telepresence interfaces, movement and viewing are managed through handheld inputs. This can divide attention between steering, looking, and inspection. We compared joystick versus omnidirectional treadmill locomotion and joystick-based versus head-guided camera control in a within-subject 2x2 study in which 17 participants used a virtual reality headset to guide a quadruped robot through a physical maze while locating marked wall symbols and capturing them as visual evidence. Mixed-effects analyses showed that head-guided camera control was associated with faster completion,…

---

### [Sample-Efficient Model Predictive Control via Proximal Policy Optimization](https://arxiv.org/abs/2611.23544v1)

- **arXiv**: `2611.23544v1`  |  **提交日期**: 2026-11-17
- **作者**: Jiarui Wang, Sina Sharifi, Mahyar Fazlyab

Sampling-based model predictive control (MPC) enables real-time control of complex nonlinear systems but often incurs substantial computational costs due to repeated trajectory simulations. In this paper, we bridge policy optimization in reinforcement learning and sampling-based MPC to improve computational efficiency through sample reuse. Starting from a KL-regularized distributional formulation of trajectory optimization, we derive an exact performance-difference identity based on a signed exponential advantage function. This identity motivates two algorithms, PPO-MPPI and SPO-MPPI, which…

---

## 📅 2026-11-18

### [Auditing a Learned Simulator for Legged Robots: The Robotic World Model on ANYmal D](https://arxiv.org/abs/2611.23118v1)

- **arXiv**: `2611.23118v1`  |  **提交日期**: 2026-11-17
- **作者**: Joyjeet Singh

A legged robot can learn to walk inside a learned simulator: a neural network that predicts the robot's next state and is run forward on its own predictions. They are usually trained and checked one step ahead, although a policy uses them for a hundred steps or more. We audit one published system end to end, without a GPU: the dynamics model of the Robotic World Model (RWM) for the ANYmal D quadruped, and the uncertainty estimate of its follow-up, RWM-U. We rebuilt the model to match the released code's outputs, losses and gradients exactly, measured 101 trained simulators, 200 compressed…

---

### [CADENCE: Learning Acyclic Gaits for Model-Based Quadruped Locomotion](https://arxiv.org/abs/2611.23102v1)

- **arXiv**: `2611.23102v1`  |  **提交日期**: 2026-11-17
- **作者**: Owen Sullivan, Sourav Selvaraj, Mahdi Agheli

Model-based quadruped controllers usually step on a cyclic gait, which lifts the legs in a fixed order on a fixed period, wherever the safe footholds are. We present CADENCE, a learned step planner with a small action space. Every 40 ms, it picks one of at most 65 discrete choices: no step, or one leg's step to a safe foothold. It also predicts a swing time. We train CADENCE by reinforcement learning on top of a convex model predictive controller (MPC). Nothing prescribes a gait: there is no gait schedule, and the reward has no gait term, only a cost per step. The one structural constraint is…

---

### [Learning Accurate End-Effector Trajectory Tracking with Inertial Feedback for a Quadruped Manipulator](https://arxiv.org/abs/2611.22695v1)

- **arXiv**: `2611.22695v1`  |  **提交日期**: 2026-11-17
- **作者**: Dohyeon Kim, Seungyong Han, Yeongtae Jung

Accurate end-effector trajectory tracking on quadruped manipulators is challenging because uncertainties in actuators, foot-ground contact, and geometric errors are propagated through the leg-arm kinematic chain. Detecting such errors requires sensing beyond joint encoders that can capture the effects of these uncertainties on the robot's motion, since joint encoders only provide measurements at the actuated joints and cannot fully observe mechanical errors such as backlash, dimensional inaccuracies, or structural deformation. This work addresses these challenges using a reinforcement…

---

### [From Temperature-Limited to Battery-Limited Legged Locomotion](https://arxiv.org/abs/2611.22231v1)

- **arXiv**: `2611.22231v1`  |  **提交日期**: 2026-11-17
- **作者**: Raphaël Ségas, Balázs Opra, Léo Ghafari, Thomas Stewart

On legged robots, sustained locomotion often ends in thermal shutdown rather than battery depletion: the heat of walking concentrates in a few joint motors, which overheat long before the battery is empty. We train thermally aware locomotion policies by reinforcement learning without ever observing temperature, and demonstrate this on a Unitree Go2 quadruped. We first identify a coupled 13-node lumped RC thermal network, fitted on two runs of a single robot and calibrated against the measured electrical power, that predicts all twelve motor temperatures with a mean RMSE below 1 $^\circ$C…

---

### [SE(3)-LIVOM: Adaptive Multi-LiDAR-Inertial-Visual Odometry and Mapping](https://arxiv.org/abs/2611.22047v1)

- **arXiv**: `2611.22047v1`  |  **提交日期**: 2026-11-17
- **作者**: Gunhee Shin, Seungjae Lee, Daebeom Kim, Seoyeon Jang, Hyun Myung

This paper presents SE(3)-LIVOM, the overall winner of the COMFORT Challenge at IROS 2026. The challenge asks for the trajectory of a legged robot in the GrandTour dataset, whose scenes include collapsed buildings, construction sites and snowfields. SE(3)-LIVOM runs in real time on two LiDARs, one camera and an IMU. Its frontend extends SE(3)-LIO to multiple LiDARs and a camera. Adaptive downsampling keeps the time per scan near 35 ms within and across scenes. An online backend corrects drift with a plane bundle adjustment over submaps and an incremental pose graph. With a single…

---

## 📅 2026-11-17

### [From Companion to Guardian: Designing an Emergency Support System Using a Quadruped Robot for Older Adults](https://arxiv.org/abs/2611.19932v1)

- **arXiv**: `2611.19932v1`  |  **提交日期**: 2026-11-15
- **作者**: Chunyang Meng, Eduardo B. Sandoval, Josh Andres, Francisco Cruz, Mari Velonaki

As older adults increasingly live alone, emergency support becomes an important function for home companion robots. In Australia, demand for the care and support workforce is projected to nearly double between 2020-21 and 2049-50. Service robots such as robot dogs may support older adults by combining everyday companionship with assistance when human support is not immediately available. We present the design and implementation of a domestic companion-robot system on a Unitree Go1 quadruped platform that combines companionship with emergency awareness and response. The system uses a…

---

### [AgenticJevNav: Agentic Object Search and Navigation via Event-Driven Verification](https://arxiv.org/abs/2611.19912v1)

- **arXiv**: `2611.19912v1`  |  **提交日期**: 2026-11-15
- **作者**: Shuning Zhang, Shuli Zhang, Yunheng Wang, Wei Lu, Jiaxi Zhang, Yihang Kang et al.

Agentic navigation must maintain goals and adapt actions from incomplete evidence despite execution failures and delayed inference. We present AgenticJevNav, which links goal-directed planning, evidence memory, event-triggered verification, and bounded execution. The Agent plans from RGB, odometry, memory, and feedback, retaining goal ownership while authorizing a bounded action set. Jev reviews structured evidence after blocked/failed execution or two consecutive low-progress segments. Version, freshness, and once-only checks govern decision application. A single executor and independent RGB…

---

### [Recovery-Guided Model-Based Diffusion for Safety-Critical Legged Locomotion](https://arxiv.org/abs/2611.19775v1)

- **arXiv**: `2611.19775v1`  |  **提交日期**: 2026-11-15
- **作者**: Lei Zheng, Shivam Sood, Mithun Vanniasinghe, Guillaume Sartoretti, Armin Lederer

Safety-critical high-speed legged locomotion requires motion planners to balance safety foresight with online computational efficiency. Although short prediction horizons reduce rollout costs, they provide limited safety foresight, and strict safety constraints severely restrict the feasible trajectory space. We propose a recovery-guided model-based diffusion (MBD) framework for safety-critical legged locomotion. It incorporates a learned terminal recovery critic into short-horizon trajectory optimization. Specifically, the critic approximates the worst-case future clearance margin along…

---

### [Exploration as Feedback in Model Predictive Path Integral Control](https://arxiv.org/abs/2611.19252v1)

- **arXiv**: `2611.19252v1`  |  **提交日期**: 2026-11-14
- **作者**: Junsei Ito, Kohei Honda, Yasuaki Wasa

This paper investigates how exploration affects closed-loop stability in model predictive path integral (MPPI) control. With a warm start, MPPI optimizes a control sequence by sampling candidates around the previous solution, and their covariance, the exploration covariance, is typically tuned to balance solution quality and computational cost. Small exploration is attractive because most samples then contribute to the solution, and existing stability analyses treat reduced exploration only as a bias toward the previous solution. Whether insufficient exploration can destabilize the closed…

---

## 📅 2026-11-16

### [VLAN: Vision-Language Accessible Navigation](https://arxiv.org/abs/2611.18346v1)

- **arXiv**: `2611.18346v1`  |  **提交日期**: 2026-11-13
- **作者**: Jie Hu, Yu Zheng, Wenzhi Wu, Weixing Feng, Cunlei Cheng, Jiaming Zhang

Accessible mobility is user-conditioned rather than scene-intrinsic, as walkable paths for one embodiment are inaccessible to another. Yet, existing benchmarks evaluate traversability under a fixed and limited embodiment. We present Vision-Language Accessible Navigation (VLAN), containing 1,000 scenes, 20K navigation trajectories, and 160K keyframes across diverse lighting, environmental conditions, scene semantics, and path geometries. For each trajectory, VLAN provides embodiment-specific actions and accessibility features for legged and wheeled agents, including humanoid and quadruped…

---

### [PROOF: Perceptive Robustness via Out-of-Distribution Fallback for Legged Locomotion](https://arxiv.org/abs/2611.18305v1)

- **arXiv**: `2611.18305v1`  |  **提交日期**: 2026-11-13
- **作者**: Siyuan Wang, Dongjie Zhu, Jinxuan Lu, Wenjun Xu, Jiankun Wang

Vision-based perceptive locomotion has enabled legged robots to achieve agile and terrain-aware locomotion across complex environments. However, the reliability of such systems heavily depends on visual observations, which are inherently susceptible to occlusion, reflective surfaces, and illumination variations, often resulting in catastrophic locomotion failures under degraded perception conditions. In this paper, we present PROOF (Perceptive Robustness via Out-of-Distribution Fallback for Legged Locomotion), a perceptive locomotion framework that enables robust locomotion under severe…

---

### [PoliMop: Policy-in-the-Loop Motion Planning in 3D Spaces for Mobile Robots](https://arxiv.org/abs/2611.18110v1)

- **arXiv**: `2611.18110v1`  |  **提交日期**: 2026-11-13
- **作者**: Yael Fassbind, Valentin N. Hartmann, Huang Su, Yijiang Huang, Stelian Coros

Reaching a goal state in a complex environment often requires a robot to overcome challenging terrain and obstacles. Which routes are accessible depends on the robot's physical design, the control policy it uses, and how it modifies its surroundings. We present a kinodynamic rapidly-exploring random tree (RRT) planner that uses physics simulation to exploit skills encoded in the control policy, which allows it to find a path in the scene with respect to the robot's capabilities. The planner samples states from a reduced state space in 3D around the scene and expands the RRT toward each sample…

---

## 📅 2026-11-13

### [FanCyqlone: A Parallelized Solver for Multi-Horizon Optimal Control](https://arxiv.org/abs/2611.17221v1)

- **arXiv**: `2611.17221v1`  |  **提交日期**: 2026-11-12
- **作者**: Matisse Teuwen, Pieter Pas, Mathijs Schuurmans, Panagiotis Patrinos

Multi-horizon optimal control aims to select optimal control sequences simultaneously for several possible future scenarios, ensuring consistency at the first stage. While this enables advanced model predictive control schemes that explicitly handle prediction uncertainty, solving these problems tends to be costly. We introduce FanCyqlone, a linear solver that exploits parallelism across both time steps and scenario branches. The method builds on Cyqlone to compute the contribution of each branch and combines these results through a shared root problem. We integrate FanCyqlone into QPALM to…

---

### [AgriSense: Vision-Language Decision Support and Robotic Intervention in a Virtual Greenhouse Copy title](https://arxiv.org/abs/2611.16752v1)

- **arXiv**: `2611.16752v1`  |  **提交日期**: 2026-11-12
- **作者**: Lyes Saad Saoud, Oualid Doukhi, Reza Ghorbani, Moussa Ayyash

Autonomous greenhouse management increasingly requires robotic systems that integrate perception, navigation, environmental regulation, and plant-level intervention. This paper presents AgriSense, a framework combining an Isaac Sim virtual greenhouse, a quadruped mobile manipulator, RGB and LiDAR-inertial sensing, environmental control, and supervised vision-language decision support. Frozen DINOv2 and BERT encoders, together with structured environmental inputs, support joint prediction of twelve environmental references, a target zone, and an intervention flag. Checkpoint replay reproduces…

---

### [SPARC: RoboCup Standard Platform for Autonomous Rescue Competition with Initial Datasets, Software, and Simulation Environments](https://arxiv.org/abs/2611.15443v1)

- **arXiv**: `2611.15443v1`  |  **提交日期**: 2026-11-11
- **作者**: Yuezhong Wang, Bichi Zhang, Zhongli Yin, Pingcong Li, Raimund Edlinger, Sören Schwertfeger

The RoboCup Standard Platform for Autonomous Rescue Competition (SPARC) is a new competition under development of the RoboCup Rescue Robot League that uses the Unitree A2-W as a common robot platform. SPARC aims to make research on artificial intelligence for autonomous rescue robots accessible to a broader research community, including groups without expertise in developing and maintaining custom robot hardware. By providing a capable standard platform and established benchmark environments, researchers can focus on autonomous navigation, perception, manipulation, and embodied AI for…

---

### [PolyMorphWBC: Whole-Body Control from End-Effector Trajectories for Quadrupedal Mobile Manipulation across Arm Morphologies with Extended Reach](https://arxiv.org/abs/2611.15117v1)

- **arXiv**: `2611.15117v1`  |  **提交日期**: 2026-11-11
- **作者**: Heng Li, Yang Li, Yifan Duan, Ren Fang, Matao Duan, Wenhao Yu et al.

Quadrupedal mobile manipulators can extend their manipulation workspace by coordinating the mounted arm with the mobile base. At the task level, short-horizon end-effector (EE) trajectories provide an interface for specifying the desired manipulation motion without prescribing how it should be realized by the arm and base. However, executing such trajectories remains challenging because the controller must determine when and how the base should move, and this decision depends on the mounted-arm morphology. We therefore present PolyMorphWBC, a hierarchical controller that takes an EE…

---

## 📅 2026-11-11

### [Koopman Model-Based Reinforcement Learning](https://arxiv.org/abs/2611.14186v1)

- **arXiv**: `2611.14186v1`  |  **提交日期**: 2026-11-10
- **作者**: Wenjian Hao, Paulo C. Heredia, Shaoshuai Mou

We propose a Koopman model-based reinforcement learning (K-MBRL) algorithm for controlling nonlinear robotic systems with unknown dynamics. The K-MBRL learns a control policy by minimizing an approximate policy objective that combines the analytical immediate cost with an estimate of the future cost evaluated at the one-step predicted state. To this end, we develop a stochastic Koopman operator-based learning method to approximate the unknown nonlinear dynamics in a linear representation, while a critic function estimates the remaining future cost. This formulation offers two key advantages.…

---

## 📅 2026-11-10

### [Compass 1: Towards Open-World and Persistent Embodied Navigation from Monocular RGB Videos](https://arxiv.org/abs/2611.12087v1)

- **arXiv**: `2611.12087v1`  |  **提交日期**: 2026-11-09
- **作者**: Hai Zhang, Siqi Liang, Yanjun Guo, Shoufeng Zhang, Yunhao Wang, Hangyu Du et al.

Embodied navigation requires agents to achieve persistent spatial awareness and long-horizon execution stability in open-world environments. However, existing navigation architectures struggle to sustain both capabilities, remaining effective only over a handful of recent frames. We present Compass 1, the first embodied navigation foundation model to unify language understanding and video generation while enabling memory backtracking through nearly 2mins of visual history. Without altering the underlying architecture, we introduce History Representation, which integrates sparse visual…

---

## 📅 2026-11-09

### [DobotTrack: Target-Grounded Vision-Language-Action Learning for Embodied Person Tracking](https://arxiv.org/abs/2611.09041v1)

- **arXiv**: `2611.09041v1`  |  **提交日期**: 2026-11-06
- **作者**: Shengjun Deng, Yinghan Zhang, Chengrui Wei, Liu Liang, Songyuan Liu, Pengkun Zheng et al.

Language-guided embodied person tracking requires a mobile agent to identify a target from a referring description and consistently follow the target under egocentric observations. We present DobotTrack, a target-grounded vision-language-action (VLA) framework that integrates auxiliary grounding supervision with efficient temporal modeling. We systematically investigate five auxiliary tasks---person segmentation, bounding-box grounding, visual-spatial classification (VSC), future DINO feature prediction, and future-frame prediction---and adopt complementary mask and bounding-box supervision…

---

### [Polarization calibration of fisheye cameras using skylight in the wild](https://arxiv.org/abs/2611.08911v1)

- **arXiv**: `2611.08911v1`  |  **提交日期**: 2026-11-06
- **作者**: Shuo Wang, Shiqi Che, Dianze Dong, Wenxin Liu

Skylight polarization provides directional cues for robotic navigation, but fisheye lens effects and analyzer imperfections can degrade polarization measurements across the field of view. We present a joint lens-analyzer calibration method that explicitly models incidence-dependent lens transmission together with analyzer gains and angular offsets in a unified eight-parameter formulation. Given known geometric calibration, rotations between camera frames can be estimated using visual features and cross-frame directional polarized light consistency can be used for polarization calibration.…

---

## 📅 2026-11-06

### [LMGN: A Unified Policy Learning Model for Last-Mile Grasp-Navigation](https://arxiv.org/abs/2611.07515v1)

- **arXiv**: `2611.07515v1`  |  **提交日期**: 2026-11-05
- **作者**: Xuenmin Hu, Qingxue Qian, Wei Luo, Benyi Ma, Bo Tang, Long Chen

Legged robots equipped with manipulators have shown significant potential in the fields of daily life and industry in complex environments. However, existing methods mainly focus on global navigation or manipulation independently, while overlooking the last-mile navigation problem, where the robot must jointly determine the base placement, approach direction, and grasp execution to achieve reliable object grasping, and different manipulation stages require distinct control behaviors. To address these challenges, we propose Last-Mile Grasp-Navigation (LMGN), a unified policy learning model for…

---

### [Kinematic analysis of a double-closed-loop four-bar chain-based leg for a multimodal quadruped-pentarotor robot](https://arxiv.org/abs/2611.07470v1)

- **arXiv**: `2611.07470v1`  |  **提交日期**: 2026-11-05
- **作者**: Prashant Raturi, Santhakumar Mohan

This paper presents the kinematic modeling and singularity analysis of a three-degree-of-freedom, double four-bar closed-loop quadruped leg mechanism. This leg is essential for transitioning between the two operational modes; therefore, it is examined in both joint and task spaces, leading to the development of its Jacobian matrix, which is vital for designing the gaits required for terrestrial mode and mid-air aerial reconfiguration (for aerial mode). Various gaits are devised for the system's motion in the MATLAB simulation, and their practical implementation on the single-leg test rig is…

---

## 📅 2026-11-05

### [SCRUB: Contact-Based Surface-Frame Estimation for Force-Motion Control with an Armless Quadruped](https://arxiv.org/abs/2611.06649v1)

- **arXiv**: `2611.06649v1`  |  **提交日期**: 2026-11-04
- **作者**: Sourav Selvaraj, Juan Pablo Espinosa Chessal, Mahdi Agheli

Wiping, sanding, and inspection robots press a sliding tool on a surface with controlled force. Controlling that force needs the surface normal, which is unknown on real-world, unmapped surfaces. Surface-normal estimators can help estimate the surface normal, but they either need a friction model or assume that the instantaneous tool velocity lies along the surface; however, walking violates this assumption. We propose SCRUB, a contact-based surface-frame estimator, which lets an armless quadruped slide a body-mounted tool along near-vertical surfaces in the absence of known, axis-aligned, or…

---

## 📅 2026-11-04

### [WayTrace: A Map-to-Language-to-Trace Hierarchy for Embodied Urban Navigation](https://arxiv.org/abs/2611.05129v1)

- **arXiv**: `2611.05129v1`  |  **提交日期**: 2026-11-03
- **作者**: Manthan Patel, Jonas Frey, Pascal Roth, Marco Hutter, Cesar Cadena

Web services provide walking directions for nearly every city, but following them reliably over long routes remains challenging for autonomous robots. Point-goal navigation policies rely heavily on accurate GNSS, while most vision-language navigation models struggle to execute even short instructions outdoors. We present WayTrace, a hierarchical system that connects web-map directions to robot motion through language. An off-the-shelf orchestrator vision-language model reads the turn-by-turn directions, a satellite map and recent camera images, and issues one atomic language command at a…

---

### [Caging Vision-Language Navigation for Legged Robots via Barrier-Certified Safety Architecture](https://arxiv.org/abs/2611.04972v1)

- **arXiv**: `2611.04972v1`  |  **提交日期**: 2026-11-03
- **作者**: Abhijeet M. Kulkarni, Saimouli Katragadda, Yuze Du, Zijun Sha, Guoquan Huang

By harnessing the inherent commonsense capabilities of pretrained Large Language Models (LLMs) and Vision-Language Models (VLMs), current Vision-Language Action(VLA) models for legged robots excel at interpreting language-based navigation commands but lack the physical grounding and explicit safety assurance required for real-world operation. Therefore, this paper aims to cage Legged-Vision-Language Navigation (VLN) through a safety architecture that provides physical grounding and ensures navigation safety. The key idea is not to abandon the powerful capabilities of end-to-end VLA planning,…

---

### [Moving Horizon Estimation and Constrained Model Predictive Control for Balancing a Wheel-Legged Robot Under Unknown Disturbances](https://arxiv.org/abs/2611.04357v1)

- **arXiv**: `2611.04357v1`  |  **提交日期**: 2026-11-03
- **作者**: Haitham El-Hussieny

Wheel-legged robots balance on two wheels while using articulated legs to change height, absorb impacts, and cross uneven terrain. On hardware, the balance controller must rely on noisy inertial and encoder measurements, and it must reject disturbances that are not known in advance, such as payloads and wind, without exceeding motor torque limits. This paper presents a moving horizon estimator (MHE) combined with an offset-free, constrained model predictive controller (MPC) for the sagittal balance of a 9.95 kg wheel-legged robot. The estimator uses a virtual-leg model augmented with a…

---

### [SNAP: Semantic Navigation Among Pedestrians](https://arxiv.org/abs/2611.03498v2)

- **arXiv**: `2611.03498v2`  |  **提交日期**: 2026-11-02
- **作者**: Jakob Wolfram, Pascal Roth, Fan Yang, Cesar Cadena, Marco Hutter

Navigating crowded urban environments requires robots to avoid pedestrians while adhering to social norms such as remaining on sidewalks. Existing approaches typically address either crowd avoidance or semantic path planning in isolation. We propose a reinforcement learning (RL) navigation policy that jointly reasons about semantic terrain and dynamic obstacles from a single semantically annotated bird's-eye-view (BEV) map, without relying on explicit human-state estimation. Our policy outperforms established crowd-navigation and semantic-aware baselines and transfers zero-shot to a legged…

---

## 📅 2026-11-03

### [SNAP: Semantic Navigation Among Pedestrians](https://arxiv.org/abs/2611.03498v1)

- **arXiv**: `2611.03498v1`  |  **提交日期**: 2026-11-02
- **作者**: Jakob Wolfram, Pascal Roth, Fan Yang, Cesar Cadena, Marco Hutter

Navigating crowded urban environments requires robots to avoid pedestrians while adhering to social norms such as remaining on sidewalks. Existing approaches typically address either crowd avoidance or semantic path planning in isolation. We propose a reinforcement learning (RL) navigation policy that jointly reasons about semantic terrain and dynamic obstacles from a single semantically annotated bird's-eye-view (BEV) map, without relying on explicit human-state estimation. Our policy outperforms established crowd-navigation and semantic-aware baselines and transfers zero-shot to a legged…

---

### [Learning Purposeful Co-designs of Bio-inspired Quadrupedal Robots](https://arxiv.org/abs/2611.02462v1)

- **arXiv**: `2611.02462v1`  |  **提交日期**: 2026-11-02
- **作者**: Fabio Boekel, Jiatao Ding, Cosimo Della Santina

Treating morphology and control as separate design problems has constrained the efficiency and adaptability of quadrupedal robots, while current co-design approaches are often constrained by restricted design spaces. We overcome this limit by introducing Dogger, a bio-inspired quadruped with modular three-segment legs, four-bar linkages and adjustable passive knee compliance. A two-stage framework combining reinforcement learning and Bayesian optimization is developed: the morphology-conditioned control policy is trained across designs and then held fixed during task-specific design…

---

### [HALO-LP: A Homogeneous All-Shifted Non-Interior-Point Method for Linear Programming](https://arxiv.org/abs/2611.01038v1)

- **arXiv**: `2611.01038v1`  |  **提交日期**: 2026-10-31
- **作者**: Jose Rojas, Ana Aguilar, Eusebio Bugarin

This letter introduces HALO-LP, a novel homogeneous all-shifted non-interior-point method for linear programming (LP). The proposed method combines a homogeneous self-dual (HSD) embedding with all-shifted nonlinear complementarity (NCP) functions and proximal primal-dual regularization, enabling arbitrary primal-dual warm starts without requiring strictly interior iterates. The resulting Newton equations admit a condensation based on a positive-definite matrix that can be efficiently factorized using Cholesky decomposition, while the HSD embedding enables primal and dual infeasibility…

---

## 📅 2026-11-02

### [SAFARI: Semantic- And Frontier-driven Autonomous Risk Inspection](https://arxiv.org/abs/2610.41456v1)

- **arXiv**: `2610.41456v1`  |  **提交日期**: 2026-10-30
- **作者**: Ugur Kafkasyali, Mihnea Toader, Julia Richter, Turcan Tuna, Cesar Cadena, Marco Hutter

Robotic exploration can reduce human exposure to hazardous environments by autonomously searching unknown areas for objects of interest while constructing a complete, risk-aware map. However, existing autonomous exploration approaches typically prioritize geometric coverage or information gain, without explicitly coupling semantic object detection and the risk associated with operating near potentially hazardous objects. Moreover, many systems have been demonstrated primarily in simulation or controlled environments, leaving limited validation of risk-aware semantic exploration in complex,…

---

## 📅 2026-10-30

### [Is It the Curriculum or Just the Easy Start? Benchmarking Unsupervised Environment Design on Quadrupeds](https://arxiv.org/abs/2610.40364v1)

- **arXiv**: `2610.40364v1`  |  **提交日期**: 2026-10-29
- **作者**: Jakub Gilewicz, Dominik Galus, Piotr Wojdas

Unsupervised environment design (UED) methods such as PLR, ACCEL, SFL and PAIRED are compared mostly on 2D mazes, grid worlds and BipedalWalker, while terrain curricula for legged robots are hand-designed and evaluated against a few baselines. We present a benchmark that runs fourteen UED, domain-randomisation and robotics curricula under one protocol on five 3D quadrupeds in MuJoCo MJX: the closed-chain W01-TEK and the open-chain Unitree Go1 and Go2, Google Barkour vB and Boston Dynamics Spot. Levels are vectors of eight interpretable terrain parameters, and all curricula drive the same PPO…

---

### [MUSBRIC: LEGO-Compatible Pneumatic Muscle Bricks for Reconfigurable Musculoskeletal Robots](https://arxiv.org/abs/2610.40285v1)

- **arXiv**: `2610.40285v1`  |  **提交日期**: 2026-10-29
- **作者**: Qiyao Wang, Yinglei Zhu, Liang Zhou, Wenzhe Gong, Xin-Jun Liu, Huichan Zhao

Musculoskeletal robots combine compliant actuators with articulated skeletons, but exploring alternative configurations often requires repeated fabrication. We present MUSBRIC, a modular hardware platform and accompanying MuJoCo-based simulator for reconfigurable musculoskeletal robots. LEGO-compatible endcaps turn fiber-reinforced extensile pneumatic artificial muscles into reusable, plug-and-play muscle bricks that connect directly to standard LEGO components. Experimentally identified actuator behavior supports corresponding musculoskeletal simulations. An elbow-joint prototype validates…

---

### [LLM-guided Planar Loco-Manipulation for Quadruped Robots](https://arxiv.org/abs/2610.40248v1)

- **arXiv**: `2610.40248v1`  |  **提交日期**: 2026-10-29
- **作者**: Georges Jetti, Michael Khayyat, Jean-Pierre Sleiman, Stefano Arrigoni, Francesco Braghin

Robotic navigation typically assumes a collision-free route to the goal exists; in cluttered environments with movable obstacles, however, reaching the goal may require physical interaction. Classical solutions encode these behaviors through geometric rules and task-specific logic, while learning-based approaches often constrain the decision space to low-dimensional motion commands or predefined action sets. We instead consider a broader decision space, jointly selecting the skill, relevant object, and geometric target. Our language-conditioned task planner, fine-tuned with LoRA on synthetic…

---

### [RAIBO-Wagon: Real-Time Navigation System for a Legged Robot Towing a Wagon](https://arxiv.org/abs/2610.39267v1)

- **arXiv**: `2610.39267v1`  |  **提交日期**: 2026-10-29
- **作者**: Insung Yang, Eunchae Kim, Jungwoo Hur, Seunghun Jeon, Donghyuk Choi, Jemin Hwangbo

Legged robots have demonstrated advanced capabilities across a wide range of real-world tasks, yet much of this progress concerns the robot controlling only itself. Once the robot is coupled to an external object -- particularly an underactuated one -- the dynamics of the combined assembly become more complex. Towing a wagon is a common practical scenario, where coupled dynamics make reliable navigation challenging. This difficulty is amplified in confined spaces, where collision-free navigation requires finding a narrow set of feasible paths under strict real-time constraints. To address…

---

### [OmniQuad: a Wheeled-Legged Hybrid Robot with Omnidirectional Wheels](https://arxiv.org/abs/2610.38502v1)

- **arXiv**: `2610.38502v1`  |  **提交日期**: 2026-10-28
- **作者**: Francesco Iotti, Alok Ranjan, Franco Angelini, Manolo Garabini

Combining wheeled and legged locomotion within a single robotic platform offers the potential to harness the advantages of both systems. The development of such hybrid systems remains an active area of research. While legged robots exhibit remarkable adaptability for traversing uneven and rugged terrains, their relatively low speed limits their practicality in indoor environments. Conversely, wheeled robots demonstrate higher efficiency on flat surfaces but often encounter difficulties when navigating obstacles such as steps. This paper introduces OmniQuad, a novel hybrid robot that…

---

### [ELEVATE: Agentic Controller Acquisition from Task Failure for Quadrupedal Manipulation](https://arxiv.org/abs/2610.38388v1)

- **arXiv**: `2610.38388v1`  |  **提交日期**: 2026-10-28
- **作者**: Shiqi Liu, Radu Corcodel, Ding Zhao

Quadrupedal manipulators can extend their workspace through whole-body interaction, but task-planning agents' capabilities remain limited by their available controllers. We present ELEVATE, a framework that uses persistent failures during task-program refinement to identify and acquire missing whole-body control capabilities. When these failures suggest a missing physical capability, a coding agent formulates and iteratively refines a reinforcement-learning problem, specifying behavior-specific rewards, curricula, and termination conditions. Validated controllers are added to the capability…

---

### [SKiD-SLAM: Resource-Aware Distributed Multi-Robot LiDAR SLAM for Planetary Missions with Field Deployments at Analog Sites](https://arxiv.org/abs/2610.38141v1)

- **arXiv**: `2610.38141v1`  |  **提交日期**: 2026-10-28
- **作者**: Hogyun Kim, Juwon Kim, Dongjin Cho, Jiwon Choi, Geonmo Yang, Seokhwan Jeong et al.

Future planetary exploration missions require teams of robots to collaboratively map unknown environments under severe communication limits, constrained onboard computation, and no central infrastructure. In this field report, we present SKiD-SLAM, a distributed multi-robot LiDAR simultaneous localization and mapping (SLAM) system for such environments, and report its deployment across two mission concepts: cave exploration and scientific surface exploration. We survey the communication and computation budgets of actual planetary missions and select modules that fit these budgets for…

---

### [TACOS: Terrain-Aware COntact Supervision for Visual Footstep Planning](https://arxiv.org/abs/2610.37806v1)

- **arXiv**: `2610.37806v1`  |  **提交日期**: 2026-10-27
- **作者**: Jean-Michel Fortin, William Larrivée-Hardy, Gabriel Jeanson, Olivier Gamache, Daniele De Martini, François Pomerleau et al.

Humans navigate their environment based on their vision system, anticipating how the ground will respond before committing to a step. Self-supervised learning could provide legged robots the same ability, but the supervisory signal is typically chosen on intuition, and its effect on what the model learns is rarely examined. We present Terrain-Aware COntact Supervision (TACOS), which proposes a meaningful and consistent footstep instability score, based on the residual of a factor graph in legged state estimation. It projects the continuous score into preceding images to supervise a dense…

---

## 📅 2026-10-28

### [Remember Where You Walk: Learning Spatial Memory for End-to-End Legged Robot Exploration](https://arxiv.org/abs/2610.37203v1)

- **arXiv**: `2610.37203v1`  |  **提交日期**: 2026-10-27
- **作者**: Leon Magnus, Nico Bohlinger, Jan Peters, Oleg Arenz

Humanoids and other legged robots operating in complex environments must remember information that leaves their field of view and only becomes relevant much later. Reinforcement learning policies address this using memory networks such as LSTMs that are trained end-to-end with the policy to memorize such task-relevant aspects. Yet, such architectures often fail to preserve sufficient information over long horizons. In this work, we propose a network architecture based on Hadamard memory that specifically targets robot navigation. Our Local Spatial Matrix Memory (LSMM) enables RL agents to…

---

### [A Bi-level Co-design Framework for Lunar Monoped with 2D Jump and Landing Control](https://arxiv.org/abs/2610.37199v1)

- **arXiv**: `2610.37199v1`  |  **提交日期**: 2026-10-27
- **作者**: Sanjay Ramkumar, Suraj Kumar

Legged robots for lunar exploration must be designed for low gravity, where reduced contact forces and long flight phases make leg morphology and controller choice interdependent. We study this for a planar monoped in lunar gravity ($1.625$ m/s$^2$) using a bi-level co-design framework: a differential evolution outer loop searches over link lengths, and each candidate is evaluated on a vertical jump by either a quadratic program based task-space controller (QP-TSC) or a direct-collocation based trajectory optimization. The two controllers yield different optimal link lengths, and trajectory…

---

### [Camera-to-Quadruped Robot Pose Estimation from Sequential Images](https://arxiv.org/abs/2610.36599v1)

- **arXiv**: `2610.36599v1`  |  **提交日期**: 2026-10-27
- **作者**: Seobin Hwang, Ji-Seong Beom, Yeong-Jun Cho

Quadruped robots are increasingly deployed in hazardous environments such as disaster response and facility inspection, where external-camera monitoring is essential for safe operation. This setting is challenging because quadrupeds are articulated systems with time-varying leg joints, leg symmetry, and frequent self-occlusions, which make keypoint correspondence ambiguous. Moreover, no public benchmark exists, making quantitative comparison difficult. To address these challenges, we propose QuadPose, which estimates the full-body 18-DoF pose (6-DoF base pose + 12-DoF joint angles) from…

---

### [A Trainable CPG Framework for Quadruped Locomotion](https://arxiv.org/abs/2610.36537v1)

- **arXiv**: `2610.36537v1`  |  **提交日期**: 2026-10-27
- **作者**: Xiyan Liu, Yide Liu, Guoyong Mao, Shaoxing Qu

We present CPG-ENN, a trainable quadruped locomotion framework that combines explicit neural coordination with learned motion realization. A symmetry-based eight-neuron central pattern generator (CPG) supplies gait rhythms, while a pretrained, leg-shared execution neural network (ENN) maps rhythmic signals and trajectory parameters to joint-angle references without online inverse kinematics. A single feedback policy modulates six physically interpretable trajectory variables. The controller tracks planar velocity and yaw-rate commands across walk, trot, pace, bound, and pronk without…

---

### [Whole-Body Humanoid Control via Stochastic Motion Tokenization](https://arxiv.org/abs/2610.36452v1)

- **arXiv**: `2610.36452v1`  |  **提交日期**: 2026-10-27
- **作者**: Michael Drolet, Oleg Arenz, Jan Peters

While velocity-commanded RL policies are effective for controlling quadrupeds, they are a limited interface for humanoids that need to perform complex whole-body motions. Furthermore, RL tracking policies for whole-body motions typically have limited information about the desired future motion, preventing them from performing controlled deviations to achieve long-term task success; such information is particularly relevant when a controller must prepare for transitions between behaviors. We address these challenges using concise motion representations that can be generated by a high-level…

---

## 📅 2026-10-27

### [Differentiable Contact Dynamics for Legged Locomotion: Policy Learning and Contact-Implicit Trajectory Optimization](https://arxiv.org/abs/2610.35852v1)

- **arXiv**: `2610.35852v1`  |  **提交日期**: 2026-10-26
- **作者**: Gijeong Kim, Seungbin Oh, Dongyun Kang, Hae-Won Park

This paper proposes a smooth analytic gradient for frictional contact and applies it to policy learning and contact-implicit trajectory optimization for legged locomotion. The exact contact sensitivity is available in closed form but describes changes within the current contact mode, providing no first-order information toward neighboring contact modes. The proposed gradient replaces this sensitivity only in the backward pass, leaving the hard-contact forward solve unchanged and the realized rollout feasible. A central-path relaxation of the de Saxcé-corrected second-order-cone…

---

### [Continuous-Time Safe Planning and Control for Agile Quadrupeds](https://arxiv.org/abs/2610.35670v1)

- **arXiv**: `2610.35670v1`  |  **提交日期**: 2026-10-26
- **作者**: Gage MacLin, Mason Peterson, Camilla Tabasso, Venanzio Cichella, Joshua Migdal, Tye Brady et al.

Agile quadruped navigation in dynamic environments demands trajectories that are both dynamically feasible and provably collision-free. Most real-time planners achieve tractability through a convex reduction that requires simplified kinematic models, discarding motion that the robot can readily execute, and certify safety only at discretization points, leaving open possible inter-sample collisions with moving obstacles. We present a real-time motion planning framework that retains the fully-actuated $SE(2)$ model of a quadruped, with its anisotropic, heading-coupled velocity bounds, and…

---

### [HA-DiPO: Diffusion Policy Optimization for Heterogeneous Cooperative Transport](https://arxiv.org/abs/2610.33584v1)

- **arXiv**: `2610.33584v1`  |  **提交日期**: 2026-10-24
- **作者**: Xuebin Li, Jinpeng Xiao, Zong Chen, Pierluigi Arpenti, Bruno Siciliano, Jiebao Sun et al.

Cooperative transport with heterogeneous legged robots requires coordinating different motion capabilities while supporting an unfixed shared payload. We present HA-DiPO (Heterogeneous-Agent Diffusion Policy Optimization), a hierarchical multi-agent reinforcement learning framework under centralized training with decentralized execution (CTDE). The framework decouples team-level coordination from embodiment-specific motion control: at the high level, a centralized critic uses team-value estimates to jointly train independent coordination policies, aligning robot-specific action responses with…

---

## 📅 2026-10-26

### [From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot](https://arxiv.org/abs/2610.32271v1)

- **arXiv**: `2610.32271v1`  |  **提交日期**: 2026-10-23
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy, Lorenzo Amatucci, Giulio Turrisi, Victor Barasuol et al.

Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Mounting the same arm on a quadruped extends the workspace to the entire floor, but fundamentally changes the embodiment: rather than controlling the arm in isolation, the policy must jointly coordinate base navigation, body posture, and…

---

## 📅 2026-10-23

### [RangeNav: Task-Aligned LiDAR Range-Image Pretraining for Robot Navigation](https://arxiv.org/abs/2610.29845v2)

- **arXiv**: `2610.29845v2`  |  **提交日期**: 2026-10-21
- **作者**: Samuel Foo Enze, Manthan Patel, Fan Yang, Linus Kramer, Pascal Roth, Marco Hutter et al.

Autonomous mobile robots operating in dense crowds and cluttered sites require $360^\circ$ perception to react to surrounding hazards. While panoramic LiDAR offers full-surround coverage, learning representations within reinforcement learning (RL) is sample-inefficient under sparse rewards, and existing 3D pretrained point-cloud encoders are too memory-heavy for massively parallel RL simulation. We present RangeNav, a compact (183k parameters) LiDAR range-image encoder pretrained entirely on synthetic data. RangeNav uses anisotropic convolutions and circular padding to handle the extreme…

---

## 📅 2026-10-22

### [RangeNav: Task-Aligned LiDAR Range-Image Pretraining for Robot Navigation](https://arxiv.org/abs/2610.29845v1)

- **arXiv**: `2610.29845v1`  |  **提交日期**: 2026-10-21
- **作者**: Samuel Foo Enze, Manthan Patel, Fan Yang, Linus Kramer, Pascal Roth, Marco Hutter et al.

Autonomous mobile robots operating in dense crowds and cluttered sites require $360^\circ$ perception to react to surrounding hazards. While panoramic LiDAR offers full-surround coverage, learning representations within reinforcement learning (RL) is sample-inefficient under sparse rewards, and existing 3D pretrained point-cloud encoders are too memory-heavy for massively parallel RL simulation. We present RangeNav, a compact (183k parameters) LiDAR range-image encoder pretrained entirely on synthetic data. RangeNav uses anisotropic convolutions and circular padding to handle the extreme…

---

### [From Association to Decision Value: Testing Paired Instruction Dependence for VLA Corpus Selection](https://arxiv.org/abs/2610.29646v1)

- **arXiv**: `2610.29646v1`  |  **提交日期**: 2026-10-21
- **作者**: Nurmukhambet Serikbayev, Abdul Basit, Muhammad Shafique

Choosing among robot demonstration corpora is a ranking problem: an upstream diagnostic must preserve which candidates produce better downstream policies, not merely correlate with average performance. We study paired instruction dependence, the rate at which a demonstrator changes its first decision when only the goal changes. Across 136 independently seeded quadruped-navigation corpora, predictions developed on 56 corpora are evaluated prospectively on 80 held-out corpora. The audit is reliable and associated with downstream paired correctness, and lowers mean absolute prediction error when…

---

### [End-to-End Reinforcement Learning for Quadrupedal Jumping in Lunar Gravity](https://arxiv.org/abs/2610.29586v1)

- **arXiv**: `2610.29586v1`  |  **提交日期**: 2026-10-21
- **作者**: Levin Müller, Oliver Fischer, Marco Trentini, Yusuke Tanaka, Marco Hutter

Legged robots can extend planetary exploration to rugged and discontinuous terrain that is inaccessible to conventional rovers. In lunar gravity, jumping further expands this mobility by enabling robots to cross obstacles and gaps that cannot be traversed by walking alone. We present a multistage reinforcement-learning approach that produces a single end-to-end control policy for commanded point-to-point jumping under lunar gravity. The resulting policy has a simple architecture and relies exclusively on mission-compatible onboard sensing, making its deployment on a real lunar mission…

---

### [A2I-Calib++: A Kinematics-Driven Anti-noise Active Calibration Framework for Whole-Body Multi-IMU Systems on Legged Robots](https://arxiv.org/abs/2610.29438v1)

- **arXiv**: `2610.29438v1`  |  **提交日期**: 2026-10-21
- **作者**: Fangyu Jiang, Chaoran Xiong, Kehui Ma, Zhen Sun, Zeyu Zhang, Ling Pei

Recently, multi-node inertial measurement unit (multi-IMU) systems have shown promise for robust odometry in legged robots. Multi-IMU fusion can improve legged robot odometry but requires accurate spatiotemporal calibration among the sensors. Existing multi-IMU calibration methods, designed for aerial or handheld platforms, face challenges on legged robots because routine locomotion may provide insufficient excitation, while foot slips, impacts, and vibrations introduce measurement disturbances. To address these challenges, we propose A2I-Calib++, a kinematics-driven anti-noise active…

---

### [SAFTER: Safety-Aware Filtering Through Explicit Recoverability for Robust Reinforcement Learning under Distribution Shift](https://arxiv.org/abs/2610.29149v1)

- **arXiv**: `2610.29149v1`  |  **提交日期**: 2026-10-21
- **作者**: Benedictus C. G. Cinun, Bin Hu

Learning safe policies that generalize to unseen environments is difficult under bounded actuation, where an unsafe decision may become unrecoverable. Conventional control barrier function (CBF) filters enforce only instantaneous safety and ignore future recoverability. We propose SAFTER (Safety-Aware Filtering Through Explicit Recoverability), which embeds a differentiable, closed-form backup-CBF filter into Soft Actor-Critic training. SAFTER unifies current safety, finite-horizon backup safety, terminal recoverability, and input admissibility into a single differentiable certificate. Its…

---

### [SSIO: Self-Supervised Inertial Odometry](https://arxiv.org/abs/2610.25988v2)

- **arXiv**: `2610.25988v2`  |  **提交日期**: 2026-10-19
- **作者**: Yuheng Qiu, Yutian Chen, Carlton Cort, Weison Huang, Shibo Zhao, Pieter Abbeel et al.

Learning inertial odometry for a new platform usually requires ground-truth trajectories. We show that an inertial odometry model can instead be trained from scratch by a myopic teacher that integrates the IMU over each short window independently, a scheme we call integration self-supervision. Interestingly, although supervised only by short-window velocity changes, the student learns to directly predict velocity, and does so more accurately than its integration teacher. Pose graph distillation then refines the model with sequence-consistent targets from a pose graph over many windows.…

---

## 📅 2026-10-21

### [LocoPilot: Single-Operator Bilateral Teleoperation for Loco-Manipulation Policy Learning](https://arxiv.org/abs/2610.27998v1)

- **arXiv**: `2610.27998v1`  |  **提交日期**: 2026-10-20
- **作者**: Antonio Langella, Giovanni Minelli, Giovanni B. Dessy, Lorenzo Amatucci, Giulio Turrisi, Victor Barasuol et al.

Learning loco-manipulation policies requires demonstrations that capture coordinated base and arm motion on the target embodiment. Robot-free interfaces allow demonstrations to be collected independently of the target robot, increasing flexibility but without directly capturing platform-specific commands, proprioception, and body-mounted observations. On-robot teleoperation allows to capture these signals directly, but requires an interface capable of commanding the complete system concurrently. This paper presents LocoPilot, a single-operator bilateral teleoperation and data-collection…

---

### [Towards Autonomous Bricklaying Using Boston Dynamics Spot](https://arxiv.org/abs/2610.27472v1)

- **arXiv**: `2610.27472v1`  |  **提交日期**: 2026-10-20
- **作者**: Karl-Johan Sorensen, Nico vom Hofe, Frank H. P. Fitzek

Mobile legged robots offer unique advantages for on-site construction, including the ability to traverse unstructured terrain, climb stairs, and operate independently between spatially separated work zones. This paper presents a proof-of-concept system for autonomous brick stacking using a Boston Dynamics Spot quadrupedal robot equipped with a manipulator arm. The system operates between a supply area and an assembly area, using AprilTag fiducials for localization and autowalk missions for navigation. Target brick positions and orientations are specified in CAD software and exported directly…

---

### [Design and Control of a Multimodal Legged-Aerial Robot Through Separate Control Contraction Metrics](https://arxiv.org/abs/2610.27315v1)

- **arXiv**: `2610.27315v1`  |  **提交日期**: 2026-10-19
- **作者**: Kaushik Venkatesh Krishnamurthy, Eric Sihite, Alireza Ramezani, Morteza Gharib

The integration of dynamic legged locomotion and aerial mobility offers versatility that is deterred by challenges in payload distribution, actuation, and the contrasting requirements of both domains. In this paper, we present the design and operation of a multimodal quadrupedal aerial-legged robot. The presence of legged aerial systems also allows for thruster-assisted legged locomotion, which we make possible with a unified control framework using Control Contraction Metrics (CCM). We search for separate domain-specific contraction metrics for walking and flight independently offline and…

---

## 📅 2026-10-20

### [PVBench: Quantifying Physical Plausibility in Video Generation with Object-Level Physical Measurements](https://arxiv.org/abs/2610.26711v1)

- **arXiv**: `2610.26711v1`  |  **提交日期**: 2026-10-19
- **作者**: Kaiwei Chen, Moran Li, Zhenye Gan, Yabiao Wang, Chengjie Wang, Kexin Zhang et al.

Recent video generation models produce visually compelling outputs, yet their physical plausibility remains poorly measured. Physical plausibility asks whether generated objects obey geometry, kinematics, dynamics, and conservation laws. Existing benchmarks rely on coarse visual-language model judgments or target embodied world models rather than video generation itself. We introduce PVBench, a physical video benchmark that quantitatively measures the plausibility of generated videos across 46 dimensions organized into seven domains, spanning: i) instruction and semantic fidelity, ii)…

---

### [Learning Wheel Motion Uncertainty for Degeneracy-Aware LiDAR-Inertial Odometry on Quadrupedal Wheel-Legged Robots](https://arxiv.org/abs/2610.26550v1)

- **arXiv**: `2610.26550v1`  |  **提交日期**: 2026-10-19
- **作者**: Hairuo Wei, Yunfan Ren, Renda Yang, Qiangsheng Huang, Zhongyu Li

Wheel kinematics can support odometry for quadrupedal wheel-legged robots when LiDAR geometry provides weak motion constraints. However, slip and contact loss make rolling predictions unreliable, and contact state alone cannot determine their reliability across motion directions. We propose a tightly coupled LiDAR-inertial-kinematic odometry framework that retains analytical rolling predictions and learns per-wheel, direction-dependent process covariances from proprioceptive history. The estimator maintains moving wheel-center states, allowing the learned uncertainty to regulate the influence…

---

### [ReInsVLN: Revisiting Historical Evidence for Training-Free Vision-and-Language Navigation](https://arxiv.org/abs/2610.26545v1)

- **arXiv**: `2610.26545v1`  |  **提交日期**: 2026-10-19
- **作者**: Siwei Cheng, Hao Wu, Zitong Qi, Xinming Zhang, Haoyu Xi, Peiran Yin et al.

Vision-and-language navigation (VLN) relies on retaining and using relevant observations. Yet growing histories introduce redundancy, and retained information may remain underused. We introduce ReInsBench, a diagnostic benchmark that examines history utilization through controlled continuation trials. Its results show that history-review reinstruction can recover navigation failures using the existing task context. Motivated by this finding, we propose ReInsVLN, a training-free framework supporting memory construction and utilization in frozen navigators. Coverage- and Instruction-Aware…

---

### [Self-Supervised Inertial Odometry](https://arxiv.org/abs/2610.25988v1)

- **arXiv**: `2610.25988v1`  |  **提交日期**: 2026-10-19
- **作者**: Yuheng Qiu, Yutian Chen, Carlton Cort, Weison Huang, Shibo Zhao, Pieter Abbeel et al.

Learning inertial odometry for a new platform usually requires ground-truth trajectories. We show that an inertial odometry model can instead be trained from scratch by a myopic teacher that integrates the IMU over each short window independently, a scheme we call integration self-supervision.Interestingly, although supervised only by short-window velocity changes, the student learns to directly predict velocity, and does so more accurately than its integration teacher. Pose graph distillation then refines the model with sequence-consistent targets from a pose graph over many windows.…

---

### [SkateNav: Learning Energy-Efficient Navigation through Adaptive Skating on Passive-Wheel Quadrupedal Robots](https://arxiv.org/abs/2610.25962v1)

- **arXiv**: `2610.25962v1`  |  **提交日期**: 2026-10-19
- **作者**: Jeil Jeong, Taeyun Kim, Sangjin Kim, Jinyoung Choi, Sung-Eui Yoon

Passive-wheel quadrupedal robots offer energy-efficient locomotion through leg-driven propulsion and momentum-driven gliding. However, navigation requires coordinating steering with intermittent propulsion and adapting push-glide timing to task demands. Velocity-tracking objectives may suppress the speed variations inherent in skating, discouraging efficient gliding. To address these challenges, we propose SkateNav, a unified skating-navigation framework based on reinforcement learning. A time-budgeted goal-reaching objective allows the policy to jointly learn steering, propulsion, and their…

---

### [ScaleNav: Scalable Internet Video Pretraining for Language-Conditioned Local Navigation](https://arxiv.org/abs/2610.25690v1)

- **arXiv**: `2610.25690v1`  |  **提交日期**: 2026-10-19
- **作者**: Yihui Yang, Yuanhong Yu, Jiawei Wang, Zhongrui Yu, Jia Shi, Kun Zhan et al.

We study language-conditioned local navigation, where a robot must navigate to a text-specified target visible in its initial observation and stop at the described location. End-to-end navigation policies require diverse training data to generalize across scenes, yet real-robot data is costly to collect and simulated data leaves a sim-to-real gap. Internet egocentric videos offer a scalable source of real-world navigation experience. Our key insight is to learn goal-directed visual dynamics from Internet egocentric videos, and use these dynamics to support robot action generation. To this…

---

### [CusADi2: Latency-Optimized Batch Computation of Robot Kinematics, Jacobians, and Hessians on the GPU](https://arxiv.org/abs/2610.25476v1)

- **arXiv**: `2610.25476v1`  |  **提交日期**: 2026-10-18
- **作者**: John Viljoen, Lasse Peters, Masayoshi Tomizuka, Negar Mehr

Trajectory optimization methods, from sampling-based zero-order to gradient-based first- and second-order approaches, require many evaluations of dynamical system functions, i.e., functions derived from a robot's dynamical model, such as forward kinematics and their Jacobians and Hessians. These evaluations are largely independent, e.g., across sampled trajectories or time steps, and can thus be evaluated in parallel as a batch. When used to make decisions online, these methods require low latency, i.e., each batch must complete in as little wall-clock time as possible. Existing frameworks…

---

### [Structure over Reasoning: Unified Zero-Shot Navigation with a Small Vision-Language Model](https://arxiv.org/abs/2610.25130v1)

- **arXiv**: `2610.25130v1`  |  **提交日期**: 2026-10-18
- **作者**: Zeqi Li, Xunyi Zhao, Zerui Li, Sihao Lin, Qi Wu, ShiJie Li

Vision-language navigation is moving into photorealistic, physically simulated scenes, where the leading zero-shot agents put a vision-language model in the control loop to choose every move and stop. Robots favour small models, whose abilities are uneven: Qwen3-VL-4B can judge whether a single view looks like the goal, but its route reasoning is at chance, its distance estimates nearly constant, its stop votes unreliable. Our agent therefore asks it two perceptual questions per step, which direction looks like the goal and whether the view justifies stopping, plus one gated frontier query on…

---

### [Anticipatory Gait Switching for Quadrupeds via Look-Ahead MDP Planning](https://arxiv.org/abs/2610.24895v1)

- **arXiv**: `2610.24895v1`  |  **提交日期**: 2026-10-17
- **作者**: Kelvin Aladum, Justin Peel, Nisar Ahmed

Quadruped robots often switch gaits to traverse mixed terrain safely. Many practical supervisors enforce hardware constraints (e.g., dwell or guard intervals) using a transition handler. However, the switch decision itself is often driven by near-field thresholds, which can delay commitment when rough terrain is only detected shortly before contact in the local height map. We propose a lightweight height-map-only gait supervisor that unifies look-ahead and locomotion constraints in a single decision policy. A robot-centered height map is partitioned into near-, mid-, and far-field bands, each…

---

### [Learning Structured Locomotion References for Optimization-Based Whole-Body Control](https://arxiv.org/abs/2610.24779v1)

- **arXiv**: `2610.24779v1`  |  **提交日期**: 2026-10-17
- **作者**: Ömer Tarık Banuş, Uluç Saranlı, M. Mert Ankaralı

Quadruped locomotion requires coordinating body motion,contact forces, foothold placement, and gait timing. We present a hierarchical controller in which reinforcement learning adapts these structured locomotion references while a gait scheduler, reactive footstep planner, and whole-body impulse controller retain responsibility for high-frequency execution. The model-based backbone can sustain a nominal trot independently, allowing the policy to focus on when and how to modify an already functional locomotion controller. We train the complete hierarchy in a vectorized controller-in-the-loop…

---

### [Solving a Giant Rubik's Cube with a Quadruped Robot](https://arxiv.org/abs/2610.24610v1)

- **arXiv**: `2610.24610v1`  |  **提交日期**: 2026-10-17
- **作者**: Lukas Amiet, Gabriel Sánchez-Blanco Repgen, Mayank Mittal, Victor Klemm, Andrei Cramariuc, Marco Hutter et al.

Pedipulating a freestanding articulated object requires controlling its pose and internal configuration while maintaining balance. We demonstrate this capability by autonomously solving a giant Rubik's Cube with a quadruped using only its feet. The task demands repeated precise interactions, since unintended layer motion can invalidate subsequent operations. We develop an onboard RGB-D perception pipeline that estimates the cube's metric pose and its full color state from partial views acquired through locomotion and flipping. A planner converts the computed solve into robot-executable skill…

---

## 📅 2026-10-19

### [Blind Precise Assembly: Proprioceptive Sim-to-Real Peg-in-Hole for Diverse Parts](https://arxiv.org/abs/2610.23849v1)

- **arXiv**: `2610.23849v1`  |  **提交日期**: 2026-10-16
- **作者**: Antonia Bronars, Younghyo Park, Kushal Kedia, Pulkit Agrawal

Every robot already carries high-resolution contact sensors: its own joints. Legged robots and humanoids exploit them to walk, run, and track whole-body motions without vision, but there the contacts are large and forceful. Is joint sensing also enough for precise, contact-rich assembly, where the robot must find a millimeter-scale opening, mesh gear teeth, or catch a thread through light contact? We study this question by training blind assembly policies that observe only a short history of joint positions, velocities, and their own actions, without visual, force, torque, or tactile sensing.…

---

### [Reinforcement Learning Based Multi-Terrain Adaptive Whole-Body Control for a Quadruped Manipulator](https://arxiv.org/abs/2610.23548v1)

- **arXiv**: `2610.23548v1`  |  **提交日期**: 2026-10-16
- **作者**: Yanzhou Jin, Fei Suo, Chang Liu, Yasuhisa Hasegawa, Liming Chen, Yusuke Iwasawa et al.

Legged robots equipped with manipulators offer promising capabilities for loco-manipulation tasks in unstructured environments. However, achieving task-consistent end-effector behavior during locomotion remains challenging due to terrain-induced disturbances and the strong coupling between locomotion and manipulation, particularly for small-scale quadruped platforms. A reinforcement-learning based whole-body control framework is proposed for quadruped loco-manipulation on complex terrain. The proposed framework combines a hybrid task representation with task-prioritized whole-body learning to…

---

## 📅 2026-10-16

### [Training-Free Target-Aware Refinement of 3D Gaussian Language Map](https://arxiv.org/abs/2610.21619v1)

- **arXiv**: `2610.21619v1`  |  **提交日期**: 2026-10-15
- **作者**: Sibaek Lee, Kyeongsu Kang, Seongbo Ha, Yewon Jeon, Joonyeol Choi, Daegeol Ko et al.

Distilling vision-language features into 3D Gaussian Splatting yields a language map that can be queried with arbitrary text. In deployment, however, a small set of user-specified targets must be reliably located, which current distilled maps often miss, while open-vocabulary queryability for other words must remain intact. We propose a training-free, target-aware refinement of an already-distilled language map. Guided by a text-promptable segmenter, the visual embedding inside each detected target region is blended with the target text embedding, a convex combination whose coefficient sets…

---

### [When a robot can trust reversing wind to find an odour source](https://arxiv.org/abs/2610.20970v1)

- **arXiv**: `2610.20970v1`  |  **提交日期**: 2026-10-14
- **作者**: Junlong Shen, Shunsuke Shigaki

A wind-derived heading can guide a robot towards an odour source even after the wind reverses, but its reliability depends on the plume's transport history. On a quadruped initially facing the source, holding the initial heading reached it in every reversing-wind trial, whereas comparison controllers never settled there. An exact geometric condition links heading correctness to net odour transport, and simulations separate sensing error from departures from nominal flow. Where the alternating wind directions are too close for reversal alone to produce wrong-side headings, the wrong-side rate…

---

### [SOMA: Stack-of-Objects Manipulation using a Quadruped Robot](https://arxiv.org/abs/2610.20968v1)

- **arXiv**: `2610.20968v1`  |  **提交日期**: 2026-10-14
- **作者**: Stergios E. Bachoumas, Panagiotis Artemiadis

Executing heavy-duty physical manipulation in unpredictable environments remains a major challenge for quadrupedal robots lacking dedicated manipulators. This paper presents SOMA, a hierarchical reinforcement learning framework for whole-body non-prehensile manipulation of multi-object stacks using a quadruped robot. Unlike traditional methods restricted to two-dimensional planar pushing, SOMA integrates explicit robot base-height control, unlocking full three-dimensional pushing strategies. This capability enables the quadruped to manipulate complex payload stacks as a unified system while…

---

### [Planning to Learn: Real-Time Robust Adaptive Control on the GPU with Guaranteed Future Learning](https://arxiv.org/abs/2610.20925v1)

- **arXiv**: `2610.20925v1`  |  **提交日期**: 2026-10-14
- **作者**: Anutam Srinivasan, Siddhant Panse, Glen Chou

Robust adaptive control is vital for keeping robots safe while actively reducing uncertainty in unfamiliar settings. However, traditional methods are often conservative since they fail to account for guaranteed future parameter learning during planning and struggle to scale to high-dimensional systems. In this work, we present A-SLS, a learning-aware robust adaptive model predictive control (RAMPC) framework based on system-level synthesis. A-SLS forecasts future parameter uncertainty and preserves correlations between process disturbances, parameter error, and estimate updates to construct…

---

## 📅 2026-10-15

### [Safe Reinforcement Learning with Receding-Horizon Safety Critic and Differentiable Action Shields](https://arxiv.org/abs/2610.20255v1)

- **arXiv**: `2610.20255v1`  |  **提交日期**: 2026-10-14
- **作者**: Siwei Ju, Jan Peters, Oleg Arenz

Despite the Markov assumption, safety failures in robot reinforcement learning rarely occur instantaneously; they typically emerge over several steps as the policy enters unfamiliar states under disturbances and domain shift. We address this limitation by learning a receding-horizon safety critic that predicts whether a state will remain non-terminating over the next receding horizon, enabling anticipatory detection of impending locomotion failures. The critic is trained from rollout-derived horizon labels with a composite objective that combines horizon classification,…

---

### [E2DRL: End-to-End Differentiable Reinforcement Learning for 3D Obstacle Avoidance in Quadruped Robots](https://arxiv.org/abs/2610.19627v1)

- **arXiv**: `2610.19627v1`  |  **提交日期**: 2026-10-14
- **作者**: Cheng Fan, Bingyang Zhou, Gang Yang, Zixuan Zhuang, Aoqian Zhang, Pengzhi Yang et al.

Differentiable reinforcement learning shows strong promise for robot policy learning, but its application to legged locomotion has remained limited to blind walking or simulated 2D tasks. Extending it to end-to-end visual obstacle avoidance is challenging because hard collision constraints and early termination upon contact corrupt first-order gradients, trapping optimizers in local minima. We present E2DRL, which addresses this with a soft differentiable obstacle-interaction formulation: penetration penalties across multiple body keypoints with velocity-conditioned stop-gradient shaping to…

---

### [PolyMorph: Learning Locomotion Policy for Cross-Embodiment Adaptation](https://arxiv.org/abs/2610.19615v1)

- **arXiv**: `2610.19615v1`  |  **提交日期**: 2026-10-14
- **作者**: Hyunsik Oh, Seunghun Jeon, Donghoon Youm, Jungwoo Hur, Hyeongjun Kim, Jeong Hyun Lee et al.

Reinforcement learning has enabled robust locomotion for legged robots, but learned policies are typically tied to a specific robot morphology and require additional engineering when the number of legs, actuators, or mechanical properties change. We present PolyMorph, a morphology-conditioned framework that learns a single locomotion policy for heterogeneous legged robots. PolyMorph converts each robot's URDF into joint-link modules and combines a recurrent encoder, graph-based Transformer, and per-joint decoder to generate actions across variable leg counts and joint configurations. To…

---

## 📅 2026-10-14

### [DR-VLA: Learning Human-Like Quadruped Navigation from Egocentric Web Videos via Domain-Invariant Scene Representations](https://arxiv.org/abs/2610.18373v1)

- **arXiv**: `2610.18373v1`  |  **提交日期**: 2026-10-13
- **作者**: Jun Tian, Yingjie Niu, Ruo Chen, Hongyi Lin, Chao Li

Quadruped robots performing outdoor deliveries must interpret complex scenes, anticipate changes, and navigate in socially compliant ways. Robot demonstrations are costly to collect at the scale needed for generalization. Egocentric web videos offer abundant human navigation experience, but differences in viewpoint and motion make this experience difficult to transfer to robots. We introduce DR-VLA, a Mixture-of-Transformers framework that transfers human navigation experience through a domain-invariant scene representation (DISR). The framework combines vision-language understanding and…

---

### [CoSMO: Conformal Semantic Mapping for Open-World Safe Robot Navigation](https://arxiv.org/abs/2610.18321v1)

- **arXiv**: `2610.18321v1`  |  **提交日期**: 2026-10-13
- **作者**: Shuqi Wang, Yiwei Zheng, Pingrui Zhang, Yue Gao, Xiang Yin

Safe autonomous navigation requires not only geometric obstacle avoidance but also semantic awareness. Different object categories demand different safety clearances, and the set of relevant categories may expand as the robot explores novel environments. Vision-language models (VLMs) offer rich semantic representations for building maps of unknown scenes, yet their confidence scores are poorly calibrated, making raw predictions unreliable for safety-critical planning. Conformal prediction (CP) can provide coverage guarantees, but existing methods assume a fixed label set and stationary data,…

---

### [Walk Like This: Stylized Locomotion for Physics-Based Characters through Example-Driven Diffusion](https://arxiv.org/abs/2610.18147v1)

- **arXiv**: `2610.18147v1`  |  **提交日期**: 2026-10-13
- **作者**: Joshua Aurand, Agon Serifi, Sammy Christen, Ruben Grandia, Espen Knoop, Marco Hutter et al.

We present a real-time framework for expressive legged locomotion that enables independent control over velocity and style. Unlike existing data-driven controllers, which typically require explicit style labels for training, our method efficiently leverages large-scale unstructured motion data and generalizes to unseen styles. We disentangle style from functional locomotion through a tailored sampling strategy used to train a style encoder whose output conditions an autoregressive diffusion model. During inference, the user provides a style reference clip and a joystick velocity command. The…

---

### [LynxScenes: A Large-Scale Real-World Benchmark for Outdoor Wheel-Legged Robot Perception, Navigation, Imagination and Reconstruction](https://arxiv.org/abs/2610.18093v1)

- **arXiv**: `2610.18093v1`  |  **提交日期**: 2026-10-13
- **作者**: Jun Tian, Hao Wu, Ruo Chen, Yili Liao, Hongyi Lin, Jincheng Yu et al.

Wheel-legged robots operating in outdoor spaces shared with humans require accurate perception, socially compliant navigation, future-scene reasoning, and scene reconstruction. However, existing datasets typically support these capabilities in isolation and rarely provide dense spatial and behavior-level supervision on real wheel-legged platforms. We introduce LynxScenes, a large-scale real-world dataset and benchmark collected with a LYNX M20 wheel-legged robot. It contains approximately 100K 30-s navigation clips spanning 833.6 h and 3,294.7 km, with 3.0M annotated frames. The synchronized…

---

### [GLST: Global-Local Spatio-Temporal Memory Decomposition Framework for Online Chained-Goal Navigation](https://arxiv.org/abs/2610.17927v1)

- **arXiv**: `2610.17927v1`  |  **提交日期**: 2026-10-13
- **作者**: Yousef Liang, Ryan Ardalan, Yarden Goraly, Chenhao Zhu, Yue Yin, Jonas Frey et al.

Autonomous navigation in real-world environments often requires long-horizon operation under partial observability and evolving goals. Existing mapless navigation approaches predominantly assume fixed goals throughout an episode, limiting applicability to practical scenarios where goals change online during execution. We study online chained-goal navigation, where goals evolve through existing-goal redirection or new-goal emergence without explicit transition signals. Under this setting, we find navigation may require either continued exploration or strategic revisitation, creating…

---

### [LAG-IO: Multi-IMU State Estimation for Legged Robots Using Factor Graphs](https://arxiv.org/abs/2610.17870v1)

- **arXiv**: `2610.17870v1`  |  **提交日期**: 2026-10-13
- **作者**: Yicheng Zhou, Longwen Chen, Qinghua Yu, Junhao Xiao, Huimin Lu, Xieyuanli Chen

Robust proprioceptive state estimation is crucial for legged robots, particularly in challenging environments where exteroceptive sensors are unreliable. While traditional leg odometry typically relies on a single body-mounted inertial measurement unit (IMU) fused with leg kinematics via an extended Kalman filter (EKF), such methods are vulnerable to linearization errors and hard-contact assumptions, leading to severe drift during slippage or dynamic locomotion.In this paper, we propose LAG-IO, a factor graph-based multi-IMU state estimation framework that tightly couples measurements from a…

---

### [From Pixels to Executable Physics: Behavior-Grounded World Models for Embodied Action Consequence Prediction](https://arxiv.org/abs/2610.17630v1)

- **arXiv**: `2610.17630v1`  |  **提交日期**: 2026-10-13
- **作者**: Ruo Chen, Jiahua Pang, Yingjie Niu, Hongyi Lin, Jun Tian, Yang Zhu et al.

In outdoor environments, varying terrain and contact conditions can cause identical action commands to produce different motion outcomes for quadruped robots. Predicting these outcomes is essential for reliable navigation and informed path selection. Existing video world models can generate visually plausible futures, yet often struggle to capture robot dynamics and terrain interactions, leading to overly optimistic predictions of action outcomes. We present DR-WM, a physically consistent world model that incorporates robot-terrain contact dynamics to predict the consequences of quadruped…

---

### [Task-Space Motion-Force Nonlinear Model Predictive Control for Precise and Compliant Control under Uncertainties](https://arxiv.org/abs/2610.17069v1)

- **arXiv**: `2610.17069v1`  |  **提交日期**: 2026-10-12
- **作者**: Quang-Nam Nguyen, Ludovic Righetti

In Nonlinear Model Predictive Control (NMPC), the control law is implicitly determined by the solution of an Optimal Control Problem (OCP). Consequently, OCP design is often tailored to specific platforms and tasks, demanding extensive expert knowledge and tuning effort. To address this, we propose a unified NMPC framework that directly plans and controls the robot joints subject to task-space motion and force requirements and is capable of seamlessly generalizing across multiple robotic platforms and diverse tasks. Furthermore, optimization-based methods often treat interactions as rigid…

---

### [CopyQuad: Quadrupedal Skill Transfer from a Single Side-View Video Without a Depth Model](https://arxiv.org/abs/2610.16737v1)

- **arXiv**: `2610.16737v1`  |  **提交日期**: 2026-10-12
- **作者**: Mohamad H. Danesh, Raina Hu, Mengxue Xu, Hsiu-Chin Lin

Video-to-robot pipelines for quadrupedal imitation insert a learned lifting stage, either a monocular depth model or a per-clip 3D reconstruction, to recover the one axis a side-view camera cannot see. We present CopyQuad, which omits that stage and pins the missing axis to the robot's own stance width instead. The setting is side-view footage of sagittally dominated motion, where limb motion is almost entirely in the image plane. A frozen 2D keypoint detector and a fixed analytic retargeting then turn a single uncalibrated clip into a robot reference whose foot targets are reachable by…

---

### [SHOES: Sim-to-real Hardware-adaptation via On-policy Expansion of Skills for Legged Robots](https://arxiv.org/abs/2610.16457v1)

- **arXiv**: `2610.16457v1`  |  **提交日期**: 2026-10-12
- **作者**: Kota Tsuruhara, Tsung-Yuan Chen, Kento Kawaharazuka

Humans expand their locomotion capability by wearing appropriate footwear, such as hiking boots for mountains or skates for ice. Footwear changes the ground-contact interface and enables traversal of otherwise difficult terrain. In contrast, locomotion controllers are typically trained for a fixed morphology, and their performance can degrade when shoes alter foot geometry, mass, and friction. We propose SHOES, a sample-efficient framework for adapting locomotion policies to footwear-induced morphology changes. SHOES freezes a simulation-trained nominal policy and fine-tunes only lightweight,…

---

### [Analytic Robot Self-Model: Learning Screw-Axis Kinematics for Rendering and Model-Based Control](https://arxiv.org/abs/2610.15558v1)

- **arXiv**: `2610.15558v1`  |  **提交日期**: 2026-10-11
- **作者**: Chen Xu, Ning Tan

Visual self-modelling lets robots learn body models from observations, but such models usually encode kinematics implicitly rather than exposing metric joint parameters for computation and control. Moreover, a good fit to images does not by itself establish accurate kinematics. Here we present an explicit analytic robot self-model that requires neither deformation networks nor URDF/CAD templates. Multi-view images and joint readings establish Gaussian appearance and provide motion evidence for rigid link assignments, whereas sparse end-effector poses independently identify metric screw axes.…

---

### [PointWalker: Mapless Quadruped Locomotion Directly From Raw LiDAR Point Clouds](https://arxiv.org/abs/2610.15548v1)

- **arXiv**: `2610.15548v1`  |  **提交日期**: 2026-10-11
- **作者**: Sicen Li, Zhen Chu, Chao Li, Jun Zheng, Qiuguo Zhu, Jun Wu

Quadruped robots deployed for inspection and field missions must cross heterogeneous terrain, from stairs, slopes, and gaps to high platforms, stepping stones, and balance beams, where safe support is sparse or see-through. Existing methods interpose a terrain map or a depth image between sensing and control. Maps are costly to maintain, corrupted by odometry drift and outliers, and misled by see-through gratings, while depth cameras degrade with lighting and surface material. In this paper, we present PointWalker, a mapless framework whose single reinforcement learning policy directly…

---

### [Learning Safety-Constrained Whole-Body Loco-Manipulation for Lunar Surface Operations](https://arxiv.org/abs/2610.15486v1)

- **arXiv**: `2610.15486v1`  |  **提交日期**: 2026-10-11
- **作者**: Alvaro Belmonte-Baeza, Miguel Cazorla, Gabriel J. García, Carlos J. Pérez-Del-Pulgar, Jorge Pomares

Robotic systems for lunar surface operations must act autonomously and preserve their own integrity in an environment where failures are unrecoverable and continuous supervision is impossible. This paper presents a Constrained Reinforcement Learning framework for quadrupedal mobile manipulators that learns a single whole-body policy for tracking a 6D end-effector pose specified in task space, with operational limits enforced during learning through a constrained learning mechanism. We introduce a reward formulation in which the transition between locomotion and manipulation emerges from the…

---

### [Have You Seen It Clearly? Uncertainty-Guided Belief Refinement for Zero-Shot Object Navigation](https://arxiv.org/abs/2610.15375v1)

- **arXiv**: `2610.15375v1`  |  **提交日期**: 2026-10-11
- **作者**: Jingzhi Huang, Junkai Huang, Yuhang Peng, Keyu Mu, Jiaru Zhong, Yi Wang et al.

Zero-Shot Object Navigation (ZSON) requires an agent to locate target objects in unfamiliar environments without additional training for the test categories or environments. Recent approaches leverage large language models and vision-language models to construct spatial representations and guide exploration. However, whether the available evidence sufficiently supports a navigation choice, and how new evidence changes the search value of previously visited locations, remain insufficiently addressed. We propose RefBeliefMap, an uncertainty-guided mapping framework that distinguishes…

---

## 📅 2026-10-12

### [BT-Agent: Deploying Onboard Robot Agents with Behavior Trees and Multi-Fidelity Evaluation](https://arxiv.org/abs/2610.13862v1)

- **arXiv**: `2610.13862v1`  |  **提交日期**: 2026-10-09
- **作者**: Fabio Hübel, Adam Lilja, Yue Yin, Siming He, Claire Tomlin, Shankar Sastry et al.

Deploying language-model agents onboard mobile robots requires task reasoning and responsive execution within limited compute and memory. We propose BT-Agent, an onboard architecture combining LLM-driven task decisions with predefined behavior-tree (BT) skills. These skills enforce execution conditions and return structured failure feedback. We demonstrate fully onboard operation with a 9B model on a quadruped across five task categories. Intervention tests show that local checks stop ongoing navigation without waiting for another model decision, while the agent remains active to retry or…

---

### [JoyInside-VLM-Agent: Product-Conditioned Multimodal Policy Learning for Embodied Agents](https://arxiv.org/abs/2610.12957v1)

- **arXiv**: `2610.12957v1`  |  **提交日期**: 2026-10-09
- **作者**: Gangyi Li, LuYao Wang, Jingfu Sun, Jingyi Yuan, Hang Liu, Hao Zong et al.

Embodied agents must translate multimodal observations and user requests into executable actions while adapting to product constraints, changing goals, and execution feedback. We present JoyInside-VLM-Agent, a ReAct-style multimodal agent developed through product-conditioned trajectory construction and staged policy learning for robotic platforms and smart hardware. A closed-loop sandbox generates multimodal interaction trajectories covering goal revisions and failure recovery, which are checked against execution outcomes and semantic criteria. Supervised fine-tuning and multi-teacher…

---

### [TAME-Nav: Temporal Asymmetric Mixture-of-Experts Distillation for Agile and Versatile Robot Navigation](https://arxiv.org/abs/2610.12877v1)

- **arXiv**: `2610.12877v1`  |  **提交日期**: 2026-10-09
- **作者**: Lingjie Zhang, Jun Xue, Shanze Wang, Haoyu Xi, Xinming Zhang, Xiaoyu Shen et al.

Agile and reliable navigation is a core capability for embodied robots navigating complex spatial constraints and dynamic interactions. However, a single policy often struggles to accommodate the distinct decision-making demands of diverse scenarios. We present TAME-Nav, an asymmetric Teacher-Student navigation framework built around a temporal soft mixture of experts (Soft-MoE). The Teacher combines clean observations with causally maintained dynamic-obstacle tracks to construct privileged representations, while the Student learns complementary navigation features from corrupted observation…

---

## 📅 2026-10-09

### [A Balanced Data Diet: Addressing the Exploration Bottleneck in Mega-Scale RL for Robot Control](https://arxiv.org/abs/2610.12465v1)

- **arXiv**: `2610.12465v1`  |  **提交日期**: 2026-10-08
- **作者**: Octi Zhang, Mateo Guaman Castro, Patrick Yin, Ignacio Dagnino, Abhishek Gupta, Rosario Scalise et al.

General-purpose robots must perform a wide range of tasks from agile locomotion to dexterous manipulation. While sim-to-real reinforcement learning (RL) has proven to be a useful tool for this goal, current RL pipelines depend on engineering-heavy, per-task structural priors such as shaped rewards and demonstrations. Recent work has shown that diverse simulator resets, combined with massively parallel simulation, can alleviate much of this engineering burden on several manipulation problems. However, we find that naively scaling this paradigm to more precise or dynamic problems remains…

---

### [Toward Lunar Legged Robots: Field Deployment Lessons at LUNA](https://arxiv.org/abs/2610.12276v1)

- **arXiv**: `2610.12276v1`  |  **提交日期**: 2026-10-08
- **作者**: Adrian Fuhrer, Joseph Church, Oliver Fischer, William Talbot, Nicolas Faesch, Yannic Hofmann et al.

Legged robots are promising candidates for future lunar surface missions because they can traverse steep, loose, and obstacle-rich terrain that challenges conventional wheeled rovers. However, readiness for lunar deployment is limited by uncertainties in foot-regolith interaction, dust generation, illumination-driven perception degradation, and operational constraints. This paper reports lessons from the 2025 LUNA analogue campaign, where ANYmal-D and Magnecko traversed loose regolith simulant and crater-like terrain and collected long-horizon navigation and visual-inertial data under…

---

### [Walking on Roofs: Exploring the Potential of Walking Robots for Construction Work on Roofs](https://arxiv.org/abs/2610.12272v1)

- **arXiv**: `2610.12272v1`  |  **提交日期**: 2026-10-08
- **作者**: Bjoern-Felix Dettmar, Arne Roennau

This paper investigates the feasibility of deploying quadruped walking robots for the automation of work in roof environments. While quadrupeds have demonstrated versatility across various domains, their large-scale deployment remains limited, partly due to lack of application-specific designs. Roof environments represent a novel and unexplored use case, combining high safety risks for human workers with repetitive, strenuous tasks that could benefit from robotic assistance. A dedicated test rig of a roof's surface was designed to evaluate the baseline performance of a commercial quadruped,…

---

### [SuperNav: An Agentic Navigation System for Any Task in Any Scene](https://arxiv.org/abs/2610.12126v1)

- **arXiv**: `2610.12126v1`  |  **提交日期**: 2026-10-08
- **作者**: Jinkai Zhang, Jingyi Xu, Yuanhong Yu, Jiarui Guo, Ruizhen Hu, Hujun Bao et al.

General-purpose service robots need navigation systems that can handle diverse human requests in unfamiliar environments, combining task generality with scene generality. Some existing methods fine-tune multimodal large language models (MLLMs) to predict navigation actions, making their behavior dependent on the coverage of navigation training data and potentially limiting generalization to new requests and environments. Our key insight is to let the MLLM focus on interpreting requests, understanding scenes, and making decisions while preserving its general-purpose capabilities and delegating…

---

### [RAGNAROK: Radar-Aided Gravity-Normalized Alignment for Robust Open Keyframe-based Radar-Visual-Kinematic-Inertial SLAM](https://arxiv.org/abs/2610.11531v1)

- **arXiv**: `2610.11531v1`  |  **提交日期**: 2026-10-08
- **作者**: Hanjun Kim, Chiyun Noh, Sangwoo Jung, Jaehyung Jung, Simon Boche, Cedric Le Gentil et al.

Legged robots offer superior mobility in unstructured environments, but reliable operation in such conditions requires robust state estimation. To address the vulnerability of proprioceptive estimators in rough terrain, recent methods have incorporated radar to provide velocity measurements. However, their limited yaw observability still leads to drift, and failure-aware fusion for adverse environments remains underexplored. In this letter, we present RAGNAROK, the first radar-visual-kinematic-inertial SLAM designed for robust operation in challenging environments. It integrates slip- and…

---

### [Higher-Order Morphology Priors for Quadruped Reinforcement Learning Under Actuator Degradation](https://arxiv.org/abs/2610.10934v1)

- **arXiv**: `2610.10934v1`  |  **提交日期**: 2026-10-07
- **作者**: Derek You, Zafir Shamsi, Keqin Wang, Christine Allen-Blanchette

Actuator degradation turns quadruped locomotion into a coordination problem requiring joints to compensate for lost actuation. Prior work suggests that morphology-aware graph policies improve learning and generalization under body perturbations. We ask whether these benefits can be strengthened by explicitly modeling higher-order mechanical structure. We represent the Unitree Go1 as a cell complex with limb- and body-level rank-2 cells and apply Hodge-based message passing. Under degradation training, the node-edge-face Hodge actor achieves the highest return on unseen actuator degradations,…

---

### [Informationally Decoupled Trajectory Design for Sim-to-Real System Identification](https://arxiv.org/abs/2610.10905v1)

- **arXiv**: `2610.10905v1`  |  **提交日期**: 2026-10-07
- **作者**: Sangwoo Shin, Ashvin Anilkumar, Ryan Gao, Josiah P. Hanna

Sampling-based system identification estimates physically meaningful parameters by tuning a simulator to reproduce the target system dynamics, providing an interpretable approach to improving sim-to-real transfer. Yet when the collected trajectories do not distinguish the effects of different parameters, multiple parameter combinations can reproduce those trajectories, leading to unreliable parameter estimates. To address this challenge, we introduce an Informationally Decoupled Trajectory Design framework (IDTD), which formulates the objective for the exploration policy built on the Schur…

---

### [Teaching a Robot Dog New Tricks: Diverse Quadruped Skills via Combined Reinforcement and Imitation Learning with Adversarial Task Selection](https://arxiv.org/abs/2610.10601v1)

- **arXiv**: `2610.10601v1`  |  **提交日期**: 2026-10-06
- **作者**: Lemon Foxmere, Anthony Furman, Yizheng Du, Oliver Chang, Leilani Gilpin, Steve McGuire

Reinforcement Learning (RL) has enabled legged robots to perform a range of skills in single-task settings. However, applications such as farm robotics or space exploration require diverse skills such as locomotion, digging, or close-range surveying. Training an end-to-end policy to address this problem remains difficult due to challenges such as sample inefficiency and gradient conflict between tasks in multi-task learning. We propose a three-stage method that trains a single policy to perform distinct tasks such as walking, digging, and hopping, and compose them into novel behaviors such as…

---

## 📅 2026-10-08

### [CMP-IRRT*: A Perception-Assisted Height-Adaptive Planner for Quadruped Robots](https://arxiv.org/abs/2610.10470v1)

- **arXiv**: `2610.10470v1`  |  **提交日期**: 2026-10-07
- **作者**: Mingfan Zhao, Wendong Mao, Zhongfeng Wang

Quadruped robots can traverse low obstacles, but many 2D planning pipelines still model obstacles as binary occupied regions and rely on sampling-based search that can be inefficient under a limited budget. We propose a perception-assisted height-adaptive planning framework based on CMP-IRRT*, a Channel Mamba PointNet-guided Informed RRT* planner. Given a calibrated top-view RGB observation, the perception module estimates obstacle regions and converts depth predictions into a ground-relative height map. The planner then performs height-conditioned collision checking, treating high obstacles…

---

### [LLA-MPPI: Rapidly Adaptive Whole-body Control of Legged Robots with GPU-Accelerated Parallel Simulations](https://arxiv.org/abs/2610.10465v1)

- **arXiv**: `2610.10465v1`  |  **提交日期**: 2026-10-07
- **作者**: Sebin Jung, Maitham F. AL-Sunni, Juan Alvarez-Padilla, Zachary Manchester, Changliu Liu, John M. Dolan

Real-time whole-body controllers for legged robots typically plan through a fixed nominal model and degrade when the deployed dynamics change. Adaptive methods typically require a model structure that contact dynamics do not provide, or they need offline training for each anticipated condition. We present Look-back and Look-ahead Adaptive Model Predictive Path Integral control (LLA-MPPI). The method converts whole-body adaptation into selection over a bank of GPU-batched contact simulators with different physical or structural parameters. Windowed prediction errors select the simulator that…

---

### [Energy-Efficient Gait Adaptation via Hierarchical Reinforcement Learning for Quadrupedal Locomotion Across Diverse Terrains](https://arxiv.org/abs/2610.10297v1)

- **arXiv**: `2610.10297v1`  |  **提交日期**: 2026-10-07
- **作者**: Ammar Issa, Anubhav Singh, Anton Tsaritsin, Sergey Kolyubin

While energy efficiency is a critical objective for legged-robot locomotion control, achieving low energy consumption while maintaining robust performance across different velocity ranges and terrain conditions remains a key challenge. This is particularly true for end-to-end RL policies, where gait generation, motion execution, and energy optimization are tightly coupled, leading to high sensitivity to reward design. In this work, we propose a hierarchical reinforcement learning (HRL) framework that separates a high-frequency policy for stable and robust joint-level motion execution from…

---

### [Borrowed Eyes: Markerless Nano-UAV Flight with an Active Quadruped Observer](https://arxiv.org/abs/2610.09967v1)

- **arXiv**: `2610.09967v1`  |  **提交日期**: 2026-10-07
- **作者**: Alejandro Lorite Mora, Dimitrios Arapis, Andrés Faíña

Nano unmanned aerial vehicles (nano-UAVs) can navigate confined spaces that larger robots cannot, but their payload capacity severely limits the sensors and compute available for self-localization in global navigation satellite system (GNSS)-denied environments. We present a vision-based system that localizes a nano-UAV from a quadruped robot with an arm-mounted camera. The quadruped tracks the drone, estimates its position in its own coordinate system using segmentation masks and depth, and transmits that position over a real-time radio link. To ensure continuous tracking, we developed a…

---

### [ClimbLab: MATLAB Simulation Platform for Legged Climbing Robotics](https://arxiv.org/abs/2610.09315v1)

- **arXiv**: `2610.09315v1`  |  **提交日期**: 2026-10-07
- **作者**: Kentaro Uno, Warley F. R. Ribeiro, Yusuke Koizumi, Keigo Haji, Koki Kurihara, William Jones et al.

This paper presents an open-sourced MATLAB simulation and analysis platform dedicated to legged climbing robots. This simulator enables the design of any limbed robotic system as an articulated multi-body with a floating base and simulates it walking and climbing in an arbitrary environment. The main variable environmental parameters are inclination, gravity, and ground stiffness, and any point cloud can be installed as the terrain map. Furthermore, the simulator employs a rigid body dynamics engine. This paper first describes the simulator structure, and the computational flow and next…

---

## 📅 2026-10-07

### [Magnet-Aware Control of Legged Robots](https://arxiv.org/abs/2610.08653v1)

- **arXiv**: `2610.08653v1`  |  **提交日期**: 2026-10-06
- **作者**: J. Playan Garai, S. B. Djuve, C. McGreavy, M. Khadiv

Autonomous robots can increase uptime and reduce human exposure in Big Science facilities, but strong magnetic fields needed for their operation corrupt sensors and induce pose-dependent mechanical wrenches that destabilize robots and challenge conventional reactive controllers. This paper presents a control framework for modeling, estimating, and dynamically compensating for spatially varying magnetic wrenches acting on legged robots to improve robustness in these fields. We introduce a custom physics plugin for the MuJoCo simulator to model magnetic forces on rigid-body elements, alongside…

---

### [Feeling Through the Load: Compliant Quadruped Locomotion under Payload Interactions](https://arxiv.org/abs/2610.08637v1)

- **arXiv**: `2610.08637v1`  |  **提交日期**: 2026-10-06
- **作者**: Shaunak A. Mehta, Mayank Mishra, Prajit KrisshnaKumar, Sebastian Scherer, Koichiro Niinuma

Quadruped robots are increasingly expected to carry objects while moving through human environments. But what happens when a person interacts directly with the payload rather than with the robot? If the payload is unrestrained, the robot must distinguish intentional external interactions from ordinary payload motion, while still keeping the load balanced and maintaining stable locomotion. How can a quadruped infer and compliantly respond to such interactions using only onboard measurements? In this work, we develop a force-aware locomotion framework that treats payload interactions as…

---

### [Safe Multi-Robot Collaborative Transport Using Density Functions](https://arxiv.org/abs/2610.08441v1)

- **arXiv**: `2610.08441v1`  |  **提交日期**: 2026-10-06
- **作者**: Jagannath Prasad Sahoo, Sriram S. K. S. Narayanan, Umesh Vaidya

This paper presents a hierarchical density-based model predictive control framework for safe collaborative manipulation by multiple quadrupedal robots. The framework enables a team of robots to push a shared object to a desired pose using only the initial and goal poses, without requiring a precomputed reference trajectory. A centralized box-level MPC optimizes contact forces while enforcing a control-density constraint for goal convergence and obstacle avoidance. Each robot then solves its own distributed robot-level whole-body MPC, under a stated shared-information assumption, to track its…

---

### [From Legs to Wheels: Embodiment-Aware Human Motion Retargeting for Mobile-Base Humanoids](https://arxiv.org/abs/2610.08381v1)

- **arXiv**: `2610.08381v1`  |  **提交日期**: 2026-10-06
- **作者**: Jiyeon Koo, Eunseom Pyo, Jeonghee Seo, Taehwa Kim, Andrew Jaeyong Choi

Human video offers a scalable source of robot demonstrations, yet most human-to-humanoid retargeting methods assume a legged robot with human-like kinematics. This assumption does not hold for mobile-base humanoids equipped with a wheeled base, vertical lift, and two arms. Human walking must be expressed through base motion, while torso bending may require coordinated lift and arm motion. We address this mismatch with a task-conditioned framework that assigns reconstructed human motion to base, lift, and arm responsibilities before robot-specific realization. The allocator preserves the…

---

### [RACER: Residual-Adaptive Closed-Loop Estimation for Sampling-Based Planning in Wheeled-Quadruped Racing](https://arxiv.org/abs/2610.07409v1)

- **arXiv**: `2610.07409v1`  |  **提交日期**: 2026-10-05
- **作者**: Yuxiang Liu, Marla Eisman, Lizhi Yang, Aaron Ames, Francesco Borrelli

We present RACER, a hierarchical control framework for wheel-based quadruped racing that combines an MPPI planner with a learned residual dynamics model and a low-level RL velocity tracker. The planner augments a nominal unicycle kinematic model with a neural residual term to capture the closed-loop tracking behavior of the RL policy. To train this residual model under limited real-world data, we propose Low-Rank Residual Adaptation (LoRRA), a two-stage approach that pre-trains on large-scale simulation data for broad coverage and then fine-tunes on a small real-world dataset with a low-rank…

---

### [Robust Nonprehensile Object Transport with Quadruped Robots](https://arxiv.org/abs/2610.07245v1)

- **arXiv**: `2610.07245v1`  |  **提交日期**: 2026-10-05
- **作者**: Ainoor Teimoorzadeh, Riccardo Pretto, Mario Selvaggio, Gokhan Alcan, Sami Haddadin

In this paper, we present a robust nonprehensile object transportation framework for quadruped robots. An uncertainty-aware trajectory optimization method generates object motions with minimal closed-loop sensitivity to uncertain parameters. The resulting reference trajectory is tracked using a coupled convex model predictive controller that jointly predicts the CoM dynamics of the quadruped and the payload followed by a whole-body QP that enforces ground reaction constraints. The approach is evaluated through extensive simulations and real-world experiments under variations in the object's…

---

## 📅 2026-10-06

### [Towards Quadruped-Provided Localization and Active Tracking for Micro-UAVs](https://arxiv.org/abs/2610.06215v1)

- **arXiv**: `2610.06215v1`  |  **提交日期**: 2026-10-05
- **作者**: Alejandro Lorite Mora, Andrés Faíña

Micro unmanned aerial vehicles (micro-UAVs) are small enough to reach confined spaces that larger robots cannot access, but too small to carry the sensing and computing power required for autonomous flight. We move the localization stack entirely off the aerial platform onto a quadruped robot with a 7-degree-of-freedom (DOF) arm, which supplies the micro-UAV (27 g bare, 42 g with fiducial markers) its full 6-DOF pose. A camera at the arm's end-effector detects AprilTag fiducial markers on the drone and composes that observation with the quadruped's own self-localization to place the drone in…

---

### [Transporting Unsecured Stacked Payloads with a Quadrupedal Robot via Multi-Objective Reinforcement Learning](https://arxiv.org/abs/2610.05819v1)

- **arXiv**: `2610.05819v1`  |  **提交日期**: 2026-10-05
- **作者**: Nobuo Namura, Masayuki Hiromoto, Kento Uemura, Hironobu Sasaki, Kanata Suzuki

Transporting unsecured payloads with legged robots over uneven terrain requires balancing locomotion performance and payload stability, since aggressive motion can destabilize the payload even when the robot remains stable. We study quadrupedal transportation of unsecured stacked boxes on an edgeless torso-mounted board without dedicated payload sensors or active carrier mechanisms. To address this trade-off, we propose Payload-Adaptive Multi-Objective Reinforcement learning for Transportation (PAMORT). PAMORT trains a multi-objective base policy conditioned on a preference vector that…

---

### [Nudge Before You Push: Physics-Aware Navigation via Tactile Probing](https://arxiv.org/abs/2610.04924v1)

- **arXiv**: `2610.04924v1`  |  **提交日期**: 2026-10-04
- **作者**: Xianyao Li, Fang Xu, Ruitong Tian, Bowen Sun, Xiao Hu, Yang Ye et al.

Visually identical containers can conceal loads that require different handling decisions. We present TANav, which uses a brief nudge to measure push resistance for navigation under a site-defined handling boundary. TacPhys reads the force sequence, with optional RGB-D and kinematics, into a mass estimate for push authorization. A repeated-patrol planner weighs probe and route costs, requests a second contact when useful, and reuses observations across visits. In simulation, TacPhys approaches a resistance-only Bayes reference and reduces missed pushes from 28.7% to 5.5% relative to…

---

## 📅 2026-10-05

### [Bidirectional Voronoi-biased Exploration Curriculum for Reinforcement Learning](https://arxiv.org/abs/2610.03395v1)

- **arXiv**: `2610.03395v1`  |  **提交日期**: 2026-10-02
- **作者**: Juri Pfammatter, Kaixian Qu, Clemens Schwarke, Victor Klemm, Marco Hutter

Long-horizon tasks with sparse rewards pose an exploration bottleneck for goal-conditioned reinforcement learning: a policy started from the initial state rarely reaches the goal and receives no learning signal. Reference motions, hand-designed curricula, and shaped rewards supply this signal but require demonstrations or task-specific engineering; automatic start-state and goal curricula avoid this but typically expand from one side only, so the full distance to the target must be covered from that side. We propose the Bidirectional Voronoi-biased Exploration curriculum for Reinforcement…

---

### [EmbPASS: Towards Cross-Embodiment Open Panoramic Segmentation](https://arxiv.org/abs/2610.03248v1)

- **arXiv**: `2610.03248v1`  |  **提交日期**: 2026-10-02
- **作者**: Pujun Guo, Yuanfan Zheng, Fei Teng, Mengfei Duan, Guoqiang Zhao, Yuheng Zhang et al.

Panoramic images provide a complete 360-degree field of view, enabling comprehensive scene understanding for embodied perception. However, heterogeneous embodied platforms exhibit substantial differences in observation viewpoints and spatial layouts, giving rise to cross-embodiment observation shifts that pose additional challenges to consistent and reliable panoramic perception, while systematic studies of this problem remain limited. To bridge this gap, we introduce a new task, termed Cross-Embodiment Open Panoramic Segmentation. Meanwhile, we establish EmbPASS, a multi-platform panoramic…

---

### [Beyond Reward Hacking: Proxy Divergence Across Four Layers of a Staged Humanoid Learning Pipeline](https://arxiv.org/abs/2610.03196v1)

- **arXiv**: `2610.03196v1`  |  **提交日期**: 2026-10-02
- **作者**: Arunabh Bora

A reinforcement-learning (RL) pipeline for a legged robot is assembled from proxies. A reward stands in for intended behaviour, a curriculum gate stands in for competence, an evaluation statistic stands in for robustness, and a reference motion stands in for an achievable skill. The traditional view treats only the first of these as optimised against, and so locates specification failure (reward hacking) in the reward alone. I argue that all four are proxies in the same formal sense, that each has a characteristic divergence mechanism, and that each admits a reformulation that closes it. For…

---

### [CrowdOcc: Monocular Semantic Scene Completion for Quadruped Robots in Crowded Indoor Environments](https://arxiv.org/abs/2610.03031v1)

- **arXiv**: `2610.03031v1`  |  **提交日期**: 2026-10-02
- **作者**: Feiyang Chen, Jincheng Hu, Yiduo Chen, Jihao Li, Yue Liang, Bingzhao Gao et al.

Monocular semantic scene completion (SSC) for quadruped robots remains underexplored in real crowded indoor environments, where human-scene occlusion disrupts static geometry and human occupancy predictions are often incomplete or spatially misplaced. We present CrowdOcc, an RGB-D dataset and monocular SSC framework for this setting. CrowdOcc contains 25.1K frames from 11 indoor scenes, with semantic occupancy annotations constructed through static dynamic decoupling. Our framework combines: (i) Normal Guided Scene Geometry Fusion (NGSGF) to complement depth-aware lifting with surface-normal…

---

### [Around the World: Unified Learned Locomotion on a 270 g Continuous-Rotation Quadruped](https://arxiv.org/abs/2610.02728v1)

- **arXiv**: `2610.02728v1`  |  **提交日期**: 2026-10-02
- **作者**: Arturo Flores Alvarez, Nathan Lintu, Dennis Hong

Closed-loop learned locomotion is established on commercial quadrupeds but remains uncommon at the sub-kilogram scale. Continuous-rotation legs give MiNI-Q, a 270 g quadruped, access to supporting configurations on either side of the body. We exploit this range with a single posture-conditioned reinforcement-learning policy that runs entirely onboard. A continuous joint-space reference on the torus $T^8$ and its gravity-conditioned transformation connect upright walking, inverted walking, and landing recovery without state machines or phase switching. Coordinated posture and release curricula…

---

## 📅 2026-10-02

### [PROMO: Preference-conditioned Multi-Objective Reinforcement Learning for Quadrupedal Robots](https://arxiv.org/abs/2610.01260v1)

- **arXiv**: `2610.01260v1`  |  **提交日期**: 2026-10-01
- **作者**: Amr Mousa, Rifny Rachman, Neil Karavis, Michele Caprio, Richard Allmendinger

Quadrupedal locomotion requires balancing conflicting objectives such as command tracking, stability, and energy efficiency, yet conventional reinforcement learning (RL) hardcodes these priorities into a fixed scalar reward at training time. We present PROMO (Preference-Conditioned Multi-Objective Reinforcement Learning), a semantic multi-objective approach that makes this trade-off an explicit runtime input to a single locomotion policy. PROMO conditions the policy on deployment facing preferences while keeping embodiment-specific locomotion priors fixed, thereby separating operator intent…

---

### [Experience-Based Feasibility-Aware Generative Adversarial Imitation from Observation under Embodiment Mismatch](https://arxiv.org/abs/2610.01171v1)

- **arXiv**: `2610.01171v1`  |  **提交日期**: 2026-10-01
- **作者**: Yoshiki Takebayashi, Giovanni Perantoni, Hikaru Sasaki, Matteo Saveriano, Takamitsu Matsubara

With the increasing use of robot-free demonstration interfaces that provide state trajectories without action labels, imitation from observation has become a promising approach for learning robot behaviors from human demonstrations. However, due to differences in embodiment and dynamics between humans and robots, demonstrated human motions may not be feasible for the robot, potentially degrading policy performance. In this study, we propose Experience-Based Feasibility-Aware Generative Adversarial Imitation from Observation (EF-GAIfO), which estimates the feasibility of state-only…

---

## 📅 2026-10-01

### [Experience-Driven Continual Learning of Terrain Traversability for Quadruped Robots](https://arxiv.org/abs/2609.39755v1)

- **arXiv**: `2609.39755v1`  |  **提交日期**: 2026-09-30
- **作者**: Luca Bricarello, João Carlos Virgolino Soares, Alberto Sanchez-Delgado, Fulvio Mastrogiovanni, Claudio Semini

Safe and efficient quadruped navigation over unfamiliar terrain requires predicting terrain-robot interaction before contact: geometry and visual appearance alone cannot reveal how the robot will slip, load its feet, or expend energy. This paper presents a continual learning pipeline that uses locomotion experience to learn these interaction outcomes from pre-contact images and continually updates the predictions as new contacts are observed. Pre-contact descriptors, produced by a DINOv3 backbone model frozen during training, are mapped to five proprioceptive indicators weighted according to…

---

### [Local-Minimum Escaper: Programmatic Subgoal Generation for Robust Navigation in Unknown Environments](https://arxiv.org/abs/2609.38928v1)

- **arXiv**: `2609.38928v1`  |  **提交日期**: 2026-09-30
- **作者**: Yin Gu, Xinming Zhang, Shanze Wang, Siwei Cheng, Wei Zhang

Mapless navigation in unknown and partially observable environments remains challenging for mobile robots, particularly when local minima prevent the robot from making progress toward its goal. Existing local navigation methods often lack an explicit mechanism for escaping such situations, while deep reinforcement learning (DRL) approaches typically learn recovery behaviors implicitly through reward design and policy optimization. In this work, we propose \textbf{LME} (Local-Minimum Escaper), a programmatic hierarchical framework that explicitly generates and reasons subgoals to guide robots…

---

### [Draft: A Parametric Tool for Robot Design Exploration](https://arxiv.org/abs/2609.38405v1)

- **arXiv**: `2609.38405v1`  |  **提交日期**: 2026-09-29
- **作者**: David Nguyen, Marcelo Coelho, Sangbae Kim

Robot performance is often limited by the cost of iterating on morphology and control together, since every computer-aided design (CAD) change has to be carried into a simulation-ready model before control work begins. Co-design methods attempt to close this gap, but each uses a model generator written for a single platform or lack the use of real-world data to suggest that designs are plausible. We present Draft, a parametric generation tool whose generalized engine compiles any parametric tree of serial chains into a simulation-ready MJCF model, without CAD. It allows engineers to explore…

---

## 📅 2026-09-30

### [ORMA: Optimization-based Monocular 4D Reconstruction of Articulated Animals](https://arxiv.org/abs/2609.37986v1)

- **arXiv**: `2609.37986v1`  |  **提交日期**: 2026-09-29
- **作者**: Xuyi Hu, Francesco Palandra, Shangzhe Wu, Daniel Cremers, Riccardo Marin, Silvia Zuffi

Recovering articulated 4D representations of animals from monocular videos remains challenging due to the large diversity of quadruped morphologies and lack of animal 4D supervision data. Existing learning-based reconstruction methods operate on individual images and rely on synthetic or model-fitted 3D supervision, which inherits the constraints of strong parametric priors and limits generalization to out-of-distribution species. When applied to out-of-distribution animals, they often recover a plausible pose while producing inaccurate geometry because the underlying shape model cannot…

---

### [Video2STL: Grounding VLM-Generated Temporal Specifications for Robot Learning](https://arxiv.org/abs/2609.37519v1)

- **arXiv**: `2609.37519v1`  |  **提交日期**: 2026-09-29
- **作者**: Merve Atasever, Keyan Azbijari, Cagan Bakirci, Bo-Ruei Huang, Tolga Izdas, Zahra Shahrooei et al.

Video-based policy learning is particularly promising, as it illustrates target behaviors without requiring action annotations or embodiment-matched demonstrations. A central challenge is deciding what information should be transferred from the video to the robot. Existing approaches commonly convert visual observations into scalar similarity or value signals, or ask foundation models to directly generate reward code. These approaches can make the temporal structure of a task difficult to inspect, ground, and reuse. We present Video2STL, a framework that converts observation-only videos into…

---

### [Predictive Safety Curricula for Robust Legged Locomotion](https://arxiv.org/abs/2609.37070v1)

- **arXiv**: `2609.37070v1`  |  **提交日期**: 2026-09-29
- **作者**: Ivan Ovinnikov, Pascal Sutter, Christian Gehring, Jordis Herrmann

Rare but consequential failures can persist in learned locomotion policies for legged robots even when average task performance is high, in part because standard curricula primarily adapt task difficulty rather than the distribution of safety-critical experience. We introduce Predictive Safety Curricula (PSC), a framework for allocating locomotion training experience using learned predictions of future safety cost. PSC trains a distributional safety critic from policy rollouts and uses its predictions to prioritize both terrain contexts and previously encountered randomized events. The…

---

### [Inferring Soil Friction Angle from Robot Foot-Ground Force Histories: A Bayesian Inverse Approach to Proprioceptive Soil Sensing](https://arxiv.org/abs/2609.36582v1)

- **arXiv**: `2609.36582v1`  |  **提交日期**: 2026-09-29
- **作者**: Dawei Xu, Zhijie Wang

Foot-ground interaction signals recorded by quadruped robots may enable spatially distributed, in situ characterization of soil strength. As a first step, we test whether the internal friction angle $φ$ of cohesionless soil can be identified from the force history of a simplified rotating leg. A two-dimensional continuum model implemented with the material point method, benchmarked against measured rotating-leg force histories, generates the training data, and two Gaussian-process surrogates support Bayesian inversion of the full histories. In matched-model experiments, the framework recovers…

---

### [ChronoSRL: Temporal Geometry for Self-Supervised Reinforcement Learning](https://arxiv.org/abs/2609.36238v1)

- **arXiv**: `2609.36238v1`  |  **提交日期**: 2026-09-28
- **作者**: Nico Bohlinger, Jan Peters

A goal that is close in space can be far away in time. Obstacles, terrain, and the agent's own capabilities determine how long it takes to get there. Yet, critics in contrastive and survival reinforcement learning do not measure the distances in their representation space in units of time. We therefore introduce ChronoSRL, which gives the critic's embeddings an explicit temporal geometry. The distance between state-action and goal embeddings is trained to match the time that the agent takes to reach the goal (goal-reaching time), while goals that were not reached, and goals from other…

---

## 📅 2026-09-29

### [Terrain-Aware Autonomous Planetary Exploration for Exteroceptive-Proprioceptive Mapping with Quadruped Scouts](https://arxiv.org/abs/2609.35493v1)

- **arXiv**: `2609.35493v1`  |  **提交日期**: 2026-09-28
- **作者**: Alberto Sanchez-Delgado, João Carlos Virgolino Soares, Victor Barasuol, Claudio Semini

Autonomous planetary exploration requires robots to navigate unknown, uneven terrain while assessing risk, traversability, and energetic cost. Quadruped scouts are well suited for this task because they can traverse irregular surfaces and gather mobility-relevant information during locomotion. This paper presents a terrain-aware exploration framework that combines exteroceptive and proprioceptive mapping for a quadruped robot in lunar-like environments. An onboard RGB-D camera builds robot-centered elevation maps, estimates geometric traversability, and derives navigation costs for autonomous…

---

### [PanoVLN: Towards Effective Panoramic Vision-and-Language Navigation](https://arxiv.org/abs/2609.34759v1)

- **arXiv**: `2609.34759v1`  |  **提交日期**: 2026-09-28
- **作者**: Zhen Wang, Changpeng Wang, Zhe Liu, Zhangyang Qi, Yuxiang Lu, Zimo Zeng et al.

Recent vision-language models (VLMs) have advanced vision-and-language navigation (VLN), enabling models to predict navigation actions from visual observations and language instructions. In this work, we explore VLN with panoramic observations and introduce PanoVLN. The motivation is straightforward: more complete visual context should enable better-informed navigation decisions. For example, a panorama can reveal a passage outside a perspective camera's field of view, allowing the model to identify the intended route without additional exploration. However, we find that simply replacing…

---

### [Proprioceptive Force Estimation for Quadruped Locomotion and Human-Robot Interaction](https://arxiv.org/abs/2609.34222v1)

- **arXiv**: `2609.34222v1`  |  **提交日期**: 2026-09-28
- **作者**: Run Wang, Xu Yang, Alapati Tuerxun, Yilin Mo

Payload forces must be accommodated during locomotion, while leash forces can specify desired motion. We investigate whether a shared three-dimensional force estimate in newtons, inferred from proprioceptive history under sustained loading, can support both tasks. An estimator and locomotion policy are jointly trained with supervised force and velocity outputs and learned latent context. The estimated force conditions locomotion and additionally generates planar-velocity and yaw-rate commands for leash guidance through an analytical map. In sustained-force simulation sweeps, temporal means of…

---

### [InfraVLA: Extending Vision-Language-Action Navigation with Infrastructure Cameras](https://arxiv.org/abs/2609.33647v1)

- **arXiv**: `2609.33647v1`  |  **提交日期**: 2026-09-27
- **作者**: Lukas Vierling, Benjamin Ramtoula, Luke Robinson, Ronald Clark, Daniele De Martini

Many indoor environments in which robots operate, such as warehouses, offices, and hospitals, already have cameras installed. They observe parts of the building that the robot cannot see from where it stands, yet navigation policies, including recent vision-language-action (VLA) models, do not use them. We propose InfraVLA, an end-to-end method that adapts a pretrained navigation VLA to such static infrastructure views: a closed-circuit television (CCTV) encoder turns each external view into tokens of the input sequence. Because the views matter only at rare decision points, fine-tuning alone…

---

### [RECAST: Recasting Vision-Language Semantics into an Actionable Cost Map for Robot Navigation](https://arxiv.org/abs/2609.32595v1)

- **arXiv**: `2609.32595v1`  |  **提交日期**: 2026-09-26
- **作者**: Incheol Cho, Jintae Park, Jinkyu Kim, Jungbeom Lee, Jaegul Choo, Seokha Moon

Safe and robust robot navigation across diverse environments requires a high-level understanding of complex scenes and the ability to carry it into stable motion. Recent works tackle this with learning-based models trained at scale and with approaches built on vision-language models (VLMs). However, learning-based models break down outside their training distribution, while VLM-based approaches bring that understanding but rarely ground it in the scene or align the action with it. To address these limitations, we present RECAST, a robot navigation framework that combines the reasoning of a…

---

### [FutureRay: Control-Aligned Future Range for Agile Quadruped Navigation](https://arxiv.org/abs/2609.32158v1)

- **arXiv**: `2609.32158v1`  |  **提交日期**: 2026-09-26
- **作者**: Tianhao Zang, Shanze Wang, Ziqian Wang, Liyou Luo, Zihan Liu, Xingjian Xie et al.

Moving obstacles can block a previously clear route while a quadruped robot executes a motion command. We investigate whether predicting changing clearance improves navigation when motion selection accounts for the robot footprint and the time needed to react and brake. We present FutureRay, which predicts ranges across viewing directions and future times, together with encounter risk, from depth-derived range history and observable robot motion. Training emphasizes near-term clearance and penalizes errors that overstate available space. A local planner queries the same forecast for candidate…

---

### [GAUGE: Planner-Conditioned Active Calibration of Opaque Quadruped Velocity Interfaces](https://arxiv.org/abs/2609.32154v1)

- **arXiv**: `2609.32154v1`  |  **提交日期**: 2026-09-26
- **作者**: Tianhao Zang, Zihan Liu, Shanze Wang, Liyou Luo, Xingjian Xie, Chengtai Li et al.

In this paper, we present a Goal-Aware Uncertainty-Guided Exploration (GAUGE) framework for planner-conditioned active calibration of opaque quadruped velocity interfaces. Commercial quadrupeds commonly expose planar-velocity commands, but the underlying locomotion controller remains inaccessible and can produce systematic discrepancies between commanded and realized motion. A navigation planner typically uses a structured subset of the command envelope. GAUGE maintains a Bayesian command-to-motion model and selects authorized trials according to their expected reduction of posterior…

---

## 📅 2026-09-16

### [Hamilton-Jacobi Reachability for Hybrid Systems: Unified Goal-Driven Control with Safety Guarantees](https://arxiv.org/abs/2609.17430v1)

- **arXiv**: `2609.17430v1`  |  **提交日期**: 2026-09-15
- **作者**: Javier Borquez, Shuang Peng, Somil Bansal

Hybrid dynamical systems provide a powerful modeling framework for robotic systems, particularly in contact-rich environments. However, ensuring safety and performance in such systems remains challenging due to the intricate coupling between continuous dynamics and discrete mode transitions. In this work, we extend classical Hamilton-Jacobi (HJ) reachability analysis, a formal verification method for continuous-time nonlinear systems, to hybrid dynamical systems. Our framework characterizes safe sets for hybrid systems through a generalized value function defined over both discrete and…

---

### [Optimized Wrench Polytope Analysis for Real-Time Stability Control of Legged Robots in Complex Multi-Contact Configurations](https://arxiv.org/abs/2609.17405v1)

- **arXiv**: `2609.17405v1`  |  **提交日期**: 2026-09-15
- **作者**: Friedrich Graaf, Elias Birkefeld, Christian Eichmann, Elias Hofele, Tristan Schnell, Georg Heppner et al.

Legged robots offer a variety of automation applications in real-world scenarios. But areas that are difficult to traverse, like slopes, caves, or scaffolding, still pose a great challenge for traversal. To tackle this problem, we propose an optimized algorithm for evaluating the full actuatable wrench polytope for arbitrary contact scenarios. With our improved analysis algorithm, the torques for each joint of the robot can be calculated within a control frequency of 49 Hz. The achieved speedup allows for deployment within a regular control loop for actuating robot poses for different contact…

---

### [Fingers as Legs: Learning Self-Supported Locomotion and Manipulation with an Anthropomorphic Hand](https://arxiv.org/abs/2609.17172v1)

- **arXiv**: `2609.17172v1`  |  **提交日期**: 2026-09-15
- **作者**: Amirhossein Kazemipour, Hehui Zheng, Robert Katzschmann

A walking robotic hand must use the same fingers to move its body, support its weight, and interact with the environment. We show how an anthropomorphic hand can learn these skills while retaining its finger design and position controller. Onboard power and computation make the platform self-contained. Our reinforcement learning approach accounts for the hand's unequal fingers, with training in a simulator calibrated from hardware measurements. In simulation, the hand moves faster with our reward formulation than with tuned rewards originally designed for quadrupeds. On hardware,…

---

### [JEPLO: Joint-Embedding Predictive Learning for LiDAR-Based Legged Locomotion](https://arxiv.org/abs/2609.15770v1)

- **arXiv**: `2609.15770v1`  |  **提交日期**: 2026-09-14
- **作者**: Qihao Yuan, Yixuan Qiu, Ziyu Cao, Ming Cao, Kailai Li

Light detection and ranging (LiDAR) remains less explored than RGB-D sensing for perceptive legged locomotion, and existing LiDAR-based approaches often rely on explicit mapping. We present JEPLO (Joint-Embedding Predictive learning for legged LOcomotion), a single-stage learning framework for mapping-free, LiDAR-based perceptive locomotion for legged robots. We introduce a proprio-exteroceptive JEPA (PE-JEPA) world model to learn predictive egocentric terrain representations from onboard observations, including raw LiDAR scans. A concurrent JEPA-teacher-student (CJTS) pipeline is further…

---

### [Dynamics-Informed Reinforcement Learning for Agile and Energy-Efficient Locomotion of a Monopedal Hopping Quadcopter](https://arxiv.org/abs/2609.15399v1)

- **arXiv**: `2609.15399v1`  |  **提交日期**: 2026-09-14
- **作者**: Ruigang Chen, Qi Zhang, Zhicheng Zhong, Zhuorui Yun, Yizhar Or, Mingyi Liu

Although aerial-legged robots offer combined agility and efficiency, controlling high-speed hopping under complex hybrid dynamics is challenging. Reinforcement Learning (RL) is promising but prone to energy-inefficient "reward hacking". We propose a Dynamics-Informed RL framework for a monopedal hopping quadcopter. By embedding a target Specific Energy into the reward, we constrain the optimization to a physically viable energy manifold, ensuring stable hopping behaviour. By rewarding the phase-consistent behavior, it can encourage bio-inspired stance-phase impulse. Furthermore, penalizing…

---

### [Understanding User Preferences of a Slope-Aware Variable-Admittance Filter for a Robot Guide Dog](https://arxiv.org/abs/2609.15362v1)

- **arXiv**: `2609.15362v1`  |  **提交日期**: 2026-09-14
- **作者**: Federico Esposito, Mario Selvaggio, Aaron Link, Fabio Ruggiero

This letter investigates how the parameters of a slope-aware variable-admittance filter influence user preferences in force-based interaction with a robotic guide dog for visually impaired individuals. The proposed system consists of a quadruped robot equipped with a sensor-free rigid handle for physical guidance. The framework combines path following, momentum-based interaction-wrench estimation, and a variable-admittance filter whose stiffness and damping are adapted online from slope information extracted by the robot's depth camera. The adaptation policies are evaluated through…

---

## 📅 2026-09-11

### [Harness Robotic OS: A Unified Embodied-Agent Runtime for Closed-Loop Quadruped Inspection](https://arxiv.org/abs/2609.11225v1)

- **arXiv**: `2609.11225v1`  |  **提交日期**: 2026-09-10
- **作者**: Yaoyuan Yan, Zhiyou Heng, Haoxiang Jie, Gang Liu, Hongjie Yan, Wei Zhou

Autonomous property inspection requires more than robust robot navigation: a deployable system must connect heterogeneous sensing, reusable autonomy capabilities, multimodal scene understanding, human interaction, and enterprise response within a traceable operational loop. Existing quadruped inspection systems commonly integrate these functions through task-specific interfaces, making contextual coordination, knowledge reuse, and controlled adaptation difficult. This paper presents \textit{Harness Robotic OS} (HROS), a unified embodied-agent runtime, and Argos, its realization for…

---

### [Gait-Dependent Effects on Quadruped Locomotion for Load-Carrying using Passive Mechanism](https://arxiv.org/abs/2609.11059v1)

- **arXiv**: `2609.11059v1`  |  **提交日期**: 2026-09-10
- **作者**: Giovanni B. Dessy, Claudio Semini, Victor Barasuol

Passive mechanical interfaces offer a lightweight alternative to actuated manipulators for quadruped payload carrying, but their impedance directly couples the payload dynamics with the locomotion pattern. This paper analyzes how passive-arm stiffness-damping selection affects payload-carrying locomotion under different gait and payload conditions. We compare damped and underdamped passive-arm impedance configurations in simulation during flat-ground locomotion. For crawl gaits, where the support polygon remains well defined, the results show that underdamped impedance increases passive-joint…

---

## 📅 2026-09-10

### [Frame-Coded Legged Locomotion over Noisy Terrain](https://arxiv.org/abs/2609.10273v1)

- **arXiv**: `2609.10273v1`  |  **提交日期**: 2026-09-09
- **作者**: Lav R. Varshney

Open-loop multilegged locomotion over rough terrain has been interpreted as matter transport over a noisy channel: leg-ground interactions are discrete basic active contacts, terrain deletes or perturbs those contacts, and spatial redundancy concentrates the resulting thrust and arrival time. That construction is repetition-like because every module carries the same scalar locomotion task. It consequently provides neither a positive task rate nor a decoder that changes with the surviving contact set. Here we formulate locomotion instead as a quantized finite-frame expansion with erasures. A…

---

### [Actuator Dynamics Curricula for Narrow-Viability Tasks in Legged Robot Learning](https://arxiv.org/abs/2609.09492v1)

- **arXiv**: `2609.09492v1`  |  **提交日期**: 2026-09-08
- **作者**: Kousheek Chakraborty, Chandan K. Rajendra, Ayham Alharbat, Abeje Y. Mersha

Reinforcement learning has produced capable controllers across a broad range of legged-robot tasks, but a subset of these tasks fail to converge under standard training: those for which most exploration trajectories terminate before producing useful gradient signal. To address such tasks we introduce the \emph{Actuator Dynamics Curriculum}, a procedure that initializes joint stiffness at a high value and anneals it toward the system-identified value as completed episode lengths grow. Using a cart-pole system as a representative example, we show that higher closed-loop joint natural frequency…

---

## 📅 2026-09-09

### [CAST: Alternating State-Value Targets and Expanded Policy Gradients for Model-Based Reinforcement Learning](https://arxiv.org/abs/2609.08853v1)

- **arXiv**: `2609.08853v1`  |  **提交日期**: 2026-09-08
- **作者**: Pietro Noah Crestaz, Mohamed Yassine Kabouri, Nicolas Mansard, Andrea Del Prete

Model-based reinforcement learning (MBRL) is a family of RL methods that learn a model of the environment and use it for action selection, making it well suited to robotics due to its sample efficiency. Combining learned models with online planning can further improve action selection, as the planner can exploit the model to find better actions than the learned policy alone. Recent methods combining learned policies with online planning typically learn the value of the policy rather than the stronger planner-guided behavior. We present CAST (Critic with Alternating State-value Target), which…

---

### [Open-Set Ego-Noise Separation for Legged-Robot Audition via Annotation-Free Adaptation and Pretrained-Model Transfer](https://arxiv.org/abs/2609.07440v1)

- **arXiv**: `2609.07440v1`  |  **提交日期**: 2026-09-07
- **作者**: Koki Shoda, Jun Younes Louhi Kasahara, Aoba Koyanagi, Qi An, Atsushi Yamashita

This paper proposes an open-set ego-noise separation framework for legged-robot audition via annotation-free adaptation and pretrained-model transfer. The framework removes robot-specific ego-noise while preserving environmental sounds whose classes are not specified in advance. Acoustic sensing provides cues about a robot's surroundings beyond the visual field, but walking-induced ego-noise from footstep impacts, joint-backlash rattling, and motor noise severely contaminates the recordings. The framework first uses RecurGraph to select ego-noise-dominant clips from the unlabeled recordings…

---

### [From LLM-Generated Specifications to Learned Quadruped Locomotion](https://arxiv.org/abs/2609.07111v1)

- **arXiv**: `2609.07111v1`  |  **提交日期**: 2026-09-07
- **作者**: Merve Atasever, Keyan Azbijari, Cagan Bakirci, Alfredo Reina Corona, Tolga Izdas, Richard Yang et al.

Quadruped robot locomotion policies are often trained using reinforcement learning, which in turn relies heavily on hand-crafted reward functions. Designing reward functions requires substantial manual engineering, and it is often unclear which local rewards will induce the desired global behavior. Shaped rewards from formal specifications in languages like Signal Temporal Logic (STL) can make rewards more interpretable, but writing STL specifications itself still requires domain expertise. We study whether large language models (LLMs) can fill this gap by generating Parametric Signal…

---

### [Mind the Phase: Effective Rank and Representation Health in Legged Locomotion](https://arxiv.org/abs/2609.06958v1)

- **arXiv**: `2609.06958v1`  |  **提交日期**: 2026-09-07
- **作者**: Felipe Tommaselli, Thiago H. Segreto, Juliano D. Negri, Ricardo V. Godoy, Marcelo Becker

Reinforcement learning has become the leading paradigm in legged locomotion, enabling complex behaviors from backflips to parkour through massively parallel simulation. Under PPO's non-stationarity, shallow networks remain the de facto architecture, supported by carefully staged curricula and environments, yet the representations these policies learn stay poorly understood, leaving no training-time signal of how they will behave on hardware. In this work, we empirically study locomotion policies through the effective rank of the policy Jacobian and show that conditioning rank on the gait…

---

## 📅 2026-09-07

### [UniMate: One Unified Model to Animate Diverse Skeletons](https://arxiv.org/abs/2609.05415v1)

- **arXiv**: `2609.05415v1`  |  **提交日期**: 2026-09-04
- **作者**: Linzhan Mou, Jiahui Lei, Zhiyang Dou, Chenyue Cai, Chaoyue Song, Adam Finkelstein et al.

Recent advances in automatic rigging now deliver animation-ready 3D assets at scale, yet generating the motion to drive them remains a bottleneck. Existing learned animators are topology-constrained: they rely on category-specific templates or require per-skeleton fine-tuning and reference motions at inference. We present UniMate, a unified foundation model that synthesizes articulated motion for arbitrary skeletons from a rigged 3D asset and a text prompt, with no test-time optimization or per-skeleton retraining. UniMate introduces a topology-aware diffusion transformer, which integrates…

---

## 📅 2026-09-04

### [MulDP: Multimodal Diffusion Policy for Autonomous Quadruped Parkour Navigation across Complex Terrains](https://arxiv.org/abs/2609.03984v1)

- **arXiv**: `2609.03984v1`  |  **提交日期**: 2026-09-03
- **作者**: Kangmai Hu, Yueqi Zhang, Peng Zhai, Xiaoyi Wei, Jiabin Hu, Zhixiang Liu et al.

Quadruped robots have demonstrated impressive agility in parkour locomotion across complex terrains. However, most systems still rely on human intervention for high-level planning, and autonomous parkour navigation remains underexplored. The key challenges include fine-grained velocity regulation, long-horizon anticipatory behaviors, and tight coupling between perception and embodied execution. To address these challenges, we propose a Multimodal Diffusion Policy (MulDP) that integrates visual perception with robot proprioception and goal information to generate temporally coherent and…

---

### [FWBC-VLA: Force-Aware Whole-Body Compensation for Contact-Rich Loco-Manipulation](https://arxiv.org/abs/2609.03889v1)

- **arXiv**: `2609.03889v1`  |  **提交日期**: 2026-09-03
- **作者**: Yutian Zhang, Siyuan Ma, Liwen Yang, Yang Li, Ce Hao, Haozhen Chi et al.

Contact-rich loco-manipulation requires a bridge between semantic action generation and physical interaction control. Existing Vision-language-action (VLA) models generate task-level actions from visual and linguistic observations, but cannot interpret the physical interactions induced by those actions. While the whole-body control (WBC) policy can stabilize the robot, it cannot distinguish task-relevant interaction forces from forces induced by external disturbances during manipulation. Although force/torque sensors provide direct measurements of physical interactions, retrofitting them…

---

### [QLAUN: A Research-Oriented, Robust, Agile, Modular, and Affordable Torque-Controlled Quadruped Robot](https://arxiv.org/abs/2609.03623v1)

- **arXiv**: `2609.03623v1`  |  **提交日期**: 2026-09-03
- **作者**: Mohamad S. Moudallal, Noel J. Maalouf

QLAUN Bot (Quad-Legged Adaptive Unmanned Navigator Robot) is a torque-controlled quadruped robot that is research-oriented, cost-effective, and aimed at achieving simultaneous robustness and agility while being completely 3D-printed. It is a quadruped robot that is aimed at empowering robotics research at universities and research institutes in Lebanon and the MENA region. Using a novel electronics-free leg design strategy, we present a modular robot with interchangeable and easily replaceable legs. The 15 kg robot possesses 12 DoF (Degrees-of-Freedom) with three per leg, each paired with a…

---

### [Exploring Nonlinear Body Oscillations for Natural Quadruped Gaits](https://arxiv.org/abs/2609.00539v2)

- **arXiv**: `2609.00539v2`  |  **提交日期**: 2026-09-01
- **作者**: Annika Schmidt, Davide Calzolari, Arne Sachtler, Florian Loeffl, Daniel Seidel, Milan Hermann et al.

Animals' body morphology shapes the gait patterns they can perform, where mechanical resonance reduces the need for active control. By tuning posture and muscle stiffness, they leverage their embodied intelligence to achieve effective gaits for different speeds. In contrast, most quadruped robots are not specifically designed to exploit mechanical resonance due to the complexity of nonlinear dynamics and require dedicated locomotion controllers. To provide an alternative, we present a proof of concept framework making the nonlinear dynamics of a robot predictable in the design process and…

---

## 📅 2026-09-03

### [Kirin: Animal Motion Generation from In-the-Wild Video](https://arxiv.org/abs/2609.01823v1)

- **arXiv**: `2609.01823v1`  |  **提交日期**: 2026-09-01
- **作者**: Brian Nlong Zhao, Zhuoyang Pan, James M. Rehg, Jiajun Wu, Shangzhe Wu

Understanding animal motion is fundamental to modeling animal behavior and biomechanics, yet progress in this area lags far behind human motion research due to the scarcity of high-quality motion data. While human motion can be captured in controlled environments, it is impractical for most animal species, resulting in small, domain-limited datasets that restrict downstream applications such as animation. To address this challenge, we introduce Kirin, a framework that reconstructs motion from video, learns motion priors at scale, and generates realistic motion that can be directly applied to…

---

## 📅 2026-09-02

### [Exploring Nonlinear Body Oscillations for Natural Quadruped Gaits](https://arxiv.org/abs/2609.00539v1)

- **arXiv**: `2609.00539v1`  |  **提交日期**: 2026-09-01
- **作者**: Annika Schmidt, Davide Calzolari, Florian Loeffl, Arne Sachtler, Daniel Seidel, Milan Herrmann et al.

Animals' body morphology shapes the gait patterns they can perform, where mechanical resonance reduces the need for active control. By tuning posture and muscle stiffness, they leverage their embodied intelligence to achieve effective gaits for different speeds. In contrast, most quadruped robots are not specifically designed to exploit mechanical resonance due to the complexity of nonlinear dynamics and require dedicated locomotion controllers. To provide an alternative, we present a proof of concept framework making the nonlinear dynamics of a robot predictable in the design process and…

---

## 📅 2026-09-01

### [SleepWalking: Privileged Representation Shaping for End-to-End Blind Locomotion in Legged Robots](https://arxiv.org/abs/2608.30883v1)

- **arXiv**: `2608.30883v1`  |  **提交日期**: 2026-08-31
- **作者**: Zheng Pan, Tenghui Wang, Peilin Li, Shiyu Zhou, Hao Sun, Yan Ma et al.

Partially observable locomotion requires a policy to act when task-relevant properties of the robot--environment state are not fully specified by instantaneous observations. Existing approaches often address this challenge by explicitly estimating missing physical variables or processing extended observation histories through structured architectures. We take a different view: partial observability is fundamentally an information-retention problem. The decisive question is not how task-relevant information enters the network, but whether the policy's internal state retains it. Guided by this…

---

## 📅 2026-08-31

### [Contact-Guided Exploration for Non-Prehensile Locomanipulation with Multi-Critic RL](https://arxiv.org/abs/2608.28140v1)

- **arXiv**: `2608.28140v1`  |  **提交日期**: 2026-08-28
- **作者**: Simone Tolomei, Mayank Mittal, Franco Angelini, Manolo Garabini, Paolo Salaris, Marco Hutter

Non-prehensile manipulation offers versatile skills for moving and rearranging heavy or bulky objects, particularly when combined with a mobile manipulation platform. However, both model-based and model-free approaches struggle with the complex hybrid dynamics and the sparsity of the contact in these tasks. To address these challenges, we propose a contact-guided exploration strategy implemented within a Multi-Critic Reinforcement Learning (RL) framework. A dedicated exploration critic is trained with a dense contact-seeking reward that guides the end-effector toward meaningful contact…

---

## 📅 2026-08-27

### [SUPER ODOMETRY 2.0: Resilient Odometry via Hierarchical Adaptation](https://arxiv.org/abs/2608.25427v1)

- **arXiv**: `2608.25427v1`  |  **提交日期**: 2026-08-26
- **作者**: Shibo Zhao, Sifan Zhou, Yuchen Zhang, Ji Zhang, Chen Wang, Wenshan Wang et al.

Resilient and robust odometry is crucial for autonomous systems operating in complex and dynamic environments. Existing odometry systems often struggle with severe sensory degradations and extreme conditions such as smoke, sandstorms, snow, or low-light conditions, threatening both the safety and functionality of robots. To address these challenges, we present Super Odometry, a sensor fusion framework that dynamically adapts to varying levels of environmental degradation. Super Odometry employs a hierarchical structure to integrate four core modules from lower-level to higher-level…

---

### [RAEM: Robust Autonomous Exploration for Multi-Floor Environments with a Quadruped Robot](https://arxiv.org/abs/2608.25366v1)

- **arXiv**: `2608.25366v1`  |  **提交日期**: 2026-08-26
- **作者**: Zikang Yuan, Yuan Ren, Yian Wang, Yixue Wang, Enze Fang, Xuewei Zhang et al.

In this paper, we propose RAEM, a robust autonomous exploration framework for quadruped robots operating in multi-floor environments. Most existing ground-robot exploration approaches rely on planar traversability representations, which cannot adequately represent the overlapping structures and cross-floor connectivity of multi-floor buildings. Although tomography-based representations provide effective traversability modeling for multi-floor navigation, maintaining a global tomography map incurs substantial computational overhead for online exploration with frequent replanning. Moreover,…

---

## 📅 2026-08-26

### [CARO: Contact-Agnostic Residual Observation for Zero-Shot Robust Quadruped Locomotion](https://arxiv.org/abs/2608.24217v1)

- **arXiv**: `2608.24217v1`  |  **提交日期**: 2026-08-25
- **作者**: Zihan Yang, Shixuan Han, Kexin Guo, Xiang Yu

We propose CARO, a contact-agnostic residual observation framework for policy adaptation. CARO embeds a fixed-base Euler--Lagrange model into the reinforcement learning control loop and constructs a torque-level residual observation without requiring torque sensors, explicit contact estimation, or vision-based measurements of the floating-base position and linear velocity. A disturbance observer extracts a structured signal representing dynamics mismatch, while the policy learns to exploit this feedback for online adaptation. CARO is trained under the same terrain, command, and…

---

### [Guided Riemannian Optimization (GuRO): Bridging Model Predictive Control and Decision Transformers](https://arxiv.org/abs/2608.23204v2)

- **arXiv**: `2608.23204v2`  |  **提交日期**: 2026-08-24
- **作者**: Hossein Abdi, Satya Prakash Dash, Mingfei Sun

Decision-making in high-dimensional, nonlinear systems remains a central challenge in robotics. While model-based methods like Model Predictive Control (MPC) offer sample efficiency and interpretability, their performance degrades when the dynamics model is inaccurate or long-horizon predictions are required. Conversely, model-free reinforcement learning (RL) learns policies directly from interaction but suffers from high sample complexity and unstable optimization. Recent advances in sequence modeling have inspired transformer-based decision-making frameworks that can unify MPC and RL, but…

---

## 📅 2026-08-25

### [Guided Riemannian Optimization (GuRO): Bridging Model Predictive Control and Decision Transformers](https://arxiv.org/abs/2608.23204v1)

- **arXiv**: `2608.23204v1`  |  **提交日期**: 2026-08-24
- **作者**: Hossein Abdi, Satya Prakash Dash, Mingfei Sun

Decision-making in high-dimensional, nonlinear systems remains a central challenge in robotics. While model-based methods like Model Predictive Control (MPC) offer sample efficiency and interpretability, their performance degrades when the dynamics model is inaccurate or long-horizon predictions are required. Conversely, model-free reinforcement learning (RL) learns policies directly from interaction but suffers from high sample complexity and unstable optimization. Recent advances in sequence modeling have inspired transformer-based decision-making frameworks that can unify MPC and RL, but…

---

### [Physics Filtering Favors the Generalization of Robot Learning](https://arxiv.org/abs/2608.22701v1)

- **arXiv**: `2608.22701v1`  |  **提交日期**: 2026-08-24
- **作者**: Jindou Jia, Shixuan Han, Meng Wang, Gen Li, Zihan Yang, Sicheng Zhou et al.

Living organisms exhibit extraordinary adaptability to unseen environments through their intrinsic physical structures and lifelong feedback-driven learning. Endowing robots with comparable generalization is critical for reliable operation in the real world. While recent approaches attempt to improve generalization by scaling training data, such strategies remain impractical for robotics, where collecting real-world demonstrations at the scale of large language models is prohibitively costly and slow. Contrary to this reliance on massive datasets, we show that robots can generalize…

---

### [Physical Agentic AI: An Architecture for Orchestrating a Robot Crew with LLMs](https://arxiv.org/abs/2608.22657v1)

- **arXiv**: `2608.22657v1`  |  **提交日期**: 2026-08-23
- **作者**: Xinyuan Liu, Eren Sadikoglu, Riana Chatterjee, Ransalu Senanayake

Agentic AI frameworks interpret open-ended task goals and decompose them into multi-step plans. Richer information about embodiment-specific capabilities, physical preconditions, and cross-robot coordination improves grounding, but does not eliminate infeasible, mistimed, or unsafe physical actions. Physical robot crews therefore require an explicit architectural interface between semantic planning and execution, where every planned action is verified against robot capabilities, system state, and workflow constraints before actuation. This paper introduces Physical Agentic AI, a framework for…

---

### [TONAV: Task-Oriented Navigation and Action-Velocity Chunk Learning for Articulated Object Quadrupedal Mobile Manipulation](https://arxiv.org/abs/2608.22296v1)

- **arXiv**: `2608.22296v1`  |  **提交日期**: 2026-08-23
- **作者**: Haoran Lin, Mingyu Yang, Pengfei Qi, Kehan Chen, Qiang Diao, Liangji Zeng et al.

Quadruped mobile manipulation requires two tightly coupled capabilities: reaching manipulation-ready configurations and maintaining stable contact throughout articulated-object interaction. However, existing methods often terminate navigation near the target, leaving a gap between reachability and manipulation readiness, while tracking lag, motion jitter, and contact instability limit continuous interaction. To address these challenges, we present TONAV, a unified framework integrating task-oriented navigation with action-velocity chunk learning. First, we introduce a…

---

### [DELTA: Deformable Elevation-Based Local Terrain Attention Encoder for Sparse-Terrain Quadrupedal Locomotion](https://arxiv.org/abs/2608.22033v1)

- **arXiv**: `2608.22033v1`  |  **提交日期**: 2026-08-22
- **作者**: Sanghyun Park, Moonkyu Jung, Jemin Hwangbo

Stable quadrupedal locomotion on sparse terrain requires selecting state-relevant terrain evidence for precise foot placement. Model-based foothold planners provide precise foothold selection but rely heavily on explicit model assumptions. Recent attention-based map encoding (AME) studies show that end-to-end reinforcement learning (RL) can learn implicit foothold guidance. However, the computational cost of dense AME encoding grows with map resolution, limiting its scalability to fine-grained sparse terrain. We propose DELTA, a Deformable Elevation-Based Local Terrain Attention encoder.…

---

## 📅 2026-08-21

### [Learning Highly Dynamic Skills Transition for Quadruped Jumping Through Constrained Space](https://arxiv.org/abs/2608.19977v1)

- **arXiv**: `2608.19977v1`  |  **提交日期**: 2026-08-20
- **作者**: Zeren Luo, Jiahui Zhang, Yimin Han, Ji Ma, Minghao Lu, Ioannis Havoutis et al.

Although legged animals are capable of performing explosive motions while traversing confined spaces, replicating this behavior in quadrupedal robots has been a longstanding challenge. Here, we propose a hierarchical reinforcement learning pipeline that empowers the robots to perform aggressive locomotion through constrained obstacles--a narrow gate. The imitation learning technique is used to train the low-level policy, which mimics the behaviors of real animals and forms a set of diverse skills. The high-level controller, having an awareness of the capability of low-level skills and…

---

### [SCAPE: Scenario-Conditioned Simulation-Augmented Policy Evaluation](https://arxiv.org/abs/2608.19425v1)

- **arXiv**: `2608.19425v1`  |  **提交日期**: 2026-08-19
- **作者**: Dijie Zhu, Seunghun Oh, Ruopeng Huang, Zhiyu Huang, Jiaqi Ma, Chen Tang

Reliable performance evaluation is a central bottleneck for deploying robot-learning policies in real-world conditions. Real-world testing is faithful but costly and difficult to scale, whereas simulation-based testing scales easily but is inevitably biased by the sim-to-real gap. Existing simulation-augmented methods combine limited real-world rollouts with abundant simulation proxies, but focus on performance averaged over initial conditions and deployment settings. Such population-level averages obscure scenario-specific variation and provide limited guidance about when and where a policy…

---

## 📅 2026-08-20

### [Real-Time Control-Constrained DDP for Underactuated Balancing of Legged Robots](https://arxiv.org/abs/2608.18552v1)

- **arXiv**: `2608.18552v1`  |  **提交日期**: 2026-08-19
- **作者**: SeongWon Nam, Hyunyong Lee, Hansol Kang, Jiman Park, Yeongwoo Son, Bumsu Yi et al.

This paper presents a real-time control-constrained Differential Dynamic Programming (DDP) framework for underactuated legged robots. To address the limitation of classical DDP in handling control constraints, we propose an Accelerated Projected Gradient (APG)-based control-constrained DDP (ABC-DDP), which efficiently computes constrained solutions and identifies active sets without repeated Karush-Kuhn-Tucker (KKT) inversions. A virtual constraint is introduced to integrate control constraints within a feasibility-driven multiple-shooting framework, enabling stable optimization even from…

---

## 📅 2026-08-19

### [CompCPZ: Preserving Multi-Modal Intent in Language-Guided Robot Manipulation](https://arxiv.org/abs/2608.17717v1)

- **arXiv**: `2608.17717v1`  |  **提交日期**: 2026-08-18
- **作者**: Zhen Zhang, Ahmad Hafez, Peng Xie, Yanliang Huang, Wenyuan Wu, Amr Alanwar

A robot asked to "place the cup near the red plate or the blue plate" may reach the centroid between them and appear geometrically successful, while satisfying neither disjunct of the instruction. This silent semantic failure exposes a structural limitation of language-conditioned robot policies: representations that collapse a disjunctive instruction into a single connected set cannot preserve all feasible modes, and planners that commit to one action degrade under run-time mode uncertainty. We address this limitation with CompCPZ, a sound algebraic layer that language-conditioned learning…

---

## 📅 2026-08-18

### [Robot-Body-Aware Traversal Risk Graph Planning for Wheeled-Legged Robots in Complex Terrain](https://arxiv.org/abs/2608.16433v1)

- **arXiv**: `2608.16433v1`  |  **提交日期**: 2026-08-17
- **作者**: Zhiqiao Guo, Bichi Zhang, Sören Schwertfeger

Traversal Risk Graphs (TRGs) provide a compact, terrain-aware representation for global navigation, but native TRG costs are computed over circular node neighborhoods and edge-aligned terrain regions rather than the robot's oriented body footprint. For wheeled-legged robots, this abstraction can miss partial support loss and body-terrain interference, especially during turns. We present Robot-Body-Aware TRG planning (RB-TRG), which builds on the sparse TRG representation and lifts edge-wise terrain-risk search to heading- and turn-aware body-risk transitions. An oriented rectangular footprint…

---

### [Trajectory-Level Automatic Curriculum Learning for Legged Locomotion on Unstructured Terrain](https://arxiv.org/abs/2608.16164v1)

- **arXiv**: `2608.16164v1`  |  **提交日期**: 2026-08-17
- **作者**: Rocky Liu, Tengyu Liu, Baoxiong Jia, Fangwei Zhong, Xinyi Tong, Hongzhao Xie et al.

Training locomotion policies for complex unstructured terrain requires a curriculum to avoid early exploration failures. However, since unstructured terrain lacks explicit difficulty ordering for curriculum design, existing methods resort to heuristic curricula over parameterized terrains. This abstraction limits generalization, as policies can overadapt to near-fixed perceptual patterns. To address this, we propose \textbf{\ourname{}}, an \textbf{T}rajectory-level \textbf{A}utomatic \textbf{C}urriculum \textbf{L}earning framework that generates training tasks directly from unstructured…

---

## 📅 2026-08-13

### [Learning Loco-Manipulation From SMPC Demonstrations With Sparse Offline-to-Online RL](https://arxiv.org/abs/2608.12063v1)

- **arXiv**: `2608.12063v1`  |  **提交日期**: 2026-08-12
- **作者**: Martin Schuck, Maks Sorokin, Simone Manni, Duy Ta, Angela P. Schoellig, Marco Hutter et al.

Integrating locomotion and manipulation is essential for robot autonomy, but scaling standard Reinforcement Learning (RL) to complex tasks is severely bottlenecked by the slow, manual process of dense reward shaping. To bypass this limitation, we leverage Sample-based Model Predictive Control (SMPC) entirely in simulation as an automated, rapidly tunable expert to generate massive offline datasets. Because this data solves the fundamental exploration problem, we can train an off-policy RL agent using purely sparse task rewards, drastically reducing the time required to learn new skills and…

---

## 📅 2026-08-12

### [AECNav: Active Evidence Consolidation for Efficient Zero-Shot Open-Vocabulary Object Navigation](https://arxiv.org/abs/2608.10817v1)

- **arXiv**: `2608.10817v1`  |  **提交日期**: 2026-08-11
- **作者**: Guanlin Liu, Shaobin Ling, Renyuan Liu, Zeying Gong, Junjie Hu

Zero-shot object-goal navigation (ZSON) in open-vocabulary scenarios is challenging, as it requires a robot to locate an arbitrarily specified object in an unseen environment without task-specific training. Currently, the task still suffers from high latency and limited accuracy due to redundant perception pipelines and insufficient evidence for reliable target confirmation. In this letter, we reframe ZSON as an evidence-driven perception-to-decision problem and present AECNav, a training-free pipeline built on three components: i) Evidence-gated perception, which utilizes a shared encoding…

---

## 📅 2026-08-10

### [Learning Fault-Tolerant Locomotion with Adaptive Gait Timing](https://arxiv.org/abs/2608.07328v1)

- **arXiv**: `2608.07328v1`  |  **提交日期**: 2026-08-07
- **作者**: Giovanbattista Gravina, Luca Rossini, Carlo Rizzardo, Arturo Laurenzi, Nikos Tsagarakis

Hardware failures require legged robots to rapidly reorganize coordination and gait timing to maintain stability and mobility. This is particularly challenging for larger quadrupeds, where increased mass and tighter actuation limits reduce the feasibility of aggressive, high-frequency compensation strategies often observed on smaller platforms. In this work, we propose a deep reinforcement learning approach for fault-tolerant locomotion under actuator power loss. The method employs an asymmetric actor-critic architecture in which the critic has access to privileged information during…

---

### [Spatiotemporal Agility: Time-Constrained Reinforcement Learning for Vision-Guided Dynamic Quadrupedal Interception](https://arxiv.org/abs/2608.06907v1)

- **arXiv**: `2608.06907v1`  |  **提交日期**: 2026-08-07
- **作者**: Yidong Zhu, Zibo Dai, Tongning Zhang, Leixin Chang, Hua Chen

Legged robots require robust agility to perceive and interact with complex and dynamic environments within a constrained time. However, most existing quadruped locomotion works rely on velocity-tracking policy, which struggle to reach precise targets within strict temporal constraints. Moreover, integrating real-time perception with agile locomotion for highly dynamic targets remains challenging due to sensor latency and processing delays. To concretely study and benchmark such agility in dynamic settings, we introduce a challenging ball-catching task for legged robots. This paper proposes an…

---

### [CrossTracer: Cross-Embodiment Navigation via VLA Model Reasoning and Trace Residuals Adapting](https://arxiv.org/abs/2608.06688v1)

- **arXiv**: `2608.06688v1`  |  **提交日期**: 2026-08-07
- **作者**: Yao Wang, Siyuan Wang, Zhirui Sun, Wenzheng Chi, Liang Lin, Jiankun Wang et al.

Vision-language-action (VLA) models provide strong semantic priors for robot navigation, but they often ignore embodiment-specific mobility constraints. A path that is semantically plausible for one robot may be physically infeasible for another. We propose CrossTracer, a hierarchical framework for cross-embodiment navigation through adaptive trace residuals. CrossTracer represents navigation plans as normalized image-plane waypoints, forming a unified pixel-space interface between semantic reasoning and physical grounding. First, Vision-Language Trace Proposer (VL-Tracer) adapts a pretrained…

---

## 📅 2026-08-07

### [TRACE: Learned Proprioceptive Odometry for Legged Robots under Unreliable Contact Conditions](https://arxiv.org/abs/2608.05975v1)

- **arXiv**: `2608.05975v1`  |  **提交日期**: 2026-08-06
- **作者**: Taehyeon Kong, Woojin Kim, Jemin Hwangbo

In this paper, we present TRACE (Tokenized Robust Attention for Contact-Aware Estimation), an end-to-end learned proprioceptive odometry estimator for legged robots under unreliable contact conditions. The proposed estimator directly predicts relative displacement, relative rotation, and body-frame velocity from a recent history of onboard inertial and joint measurements. To improve robustness under unreliable contact conditions, we introduce a foot-aware cross-attention module that adaptively weights IMU and leg-wise kinematic tokens without relying on manually defined contact or slip…

---

### [Nonvisual Classification of Ground-Condition by Artificial Proprioception in an Amoeba-Inspired Autonomous Walking Robot](https://arxiv.org/abs/2608.05684v1)

- **arXiv**: `2608.05684v1`  |  **提交日期**: 2026-08-06
- **作者**: Hyoto Yamaguchi, Zenji Yatabe, Seiya Kasai

Nonvisual classification of ground condition based on a multimodal sensing approach was investigated for an amoeba-inspired autonomous walking robot. To classify ground condition without image sensing and processing, we implemented artificial proprioception by integrating a three-axis accelerometer, eight foot pressure sensors, and reservoir computing (RC). Even when large fluctuations in the sensor outputs are caused by dynamic motions of a four-legged robot in walking, our system can classify the ground condition, flat or rough, with high accuracy. We demonstrate on-site switching of…

---

### [PathCover: A Fast Convex Decomposition along a Path via Randomized Iterative Space Partitioning (RISP) on Point Clouds](https://arxiv.org/abs/2608.05586v1)

- **arXiv**: `2608.05586v1`  |  **提交日期**: 2026-08-06
- **作者**: Kunal S. Narkhede, Abhijeet M. Kulkarni, Guoquan Huang, Ioannis Poulakakis

Autonomous robot navigation requires the rapid generation of obstacle-free regions for trajectory planning. However, existing corridor generators struggle to meet real-time, sensor-rate computational constraints. To resolve this bottleneck, we introduce PathCover, a framework driven by RISP; a novel randomized algorithm that constructs convex polytopes directly from raw point cloud data in expected linear time under a mild probabilistic elimination condition. PathCover generates sequences of overlapping, obstacle-free polytopes that safely constrain downstream MPC and trajectory optimization.…

---

## 📅 2026-08-04

### [Situation Aware Frontier Prioritization for Quadruped Search and Rescue](https://arxiv.org/abs/2608.02571v1)

- **arXiv**: `2608.02571v1`  |  **提交日期**: 2026-08-03
- **作者**: Kevin Farias, Santiago Martin, Barbara Flores, Vinicio Melgar, Igor Nunes, Hiago Sodre et al.

Quadruped robots are a promising platform for search and rescue missions because they can navigate cluttered indoor environments that may be restrictive for wheeled systems. However, in unknown rescue scenarios, autonomous exploration must balance map expansion with the likelihood of finding victims, which is not explicitly addressed by clas- sical frontier selection strategies. This paper presents a situation aware frontier prioritization method for single robot quadruped search and rescue. The proposed approach preserves the frontier exploration framework, but extends frontier ranking with…

---

### [Residual-Based Adaptive Kalman Filtering for Legged Robot State Estimation](https://arxiv.org/abs/2608.02316v1)

- **arXiv**: `2608.02316v1`  |  **提交日期**: 2026-08-03
- **作者**: Mihaela Popescu, Dennis Mronga, Shivesh Kumar, Frank Kirchner

State estimation is a key component in model-based control of walking robots and, more broadly, applicable wherever hidden variables must be inferred. The Kalman filter is widely used to estimate floating-base position and velocity by fusing multiple sensing modalities. However, tuning noise parameters is challenging and typically requires expert knowledge. Moreover, fixed noise parameters are unsuitable for varying gaits and environments. We propose an online adaptation strategy for the process noise covariance matrix Q and the measurement noise covariance matrix R. Specifically, we…

---

### [Open-DiffLoco: Open-Source Differentiable Learning for Deployable Blind Quadruped Locomotion](https://arxiv.org/abs/2608.02069v1)

- **arXiv**: `2608.02069v1`  |  **提交日期**: 2026-08-03
- **作者**: Martin Opat

Developing deployable locomotion policies through conventional reinforcement learning often requires complex reward engineering and expensive training times. While differentiable simulation offers a highly efficient alternative, open-source tools capable of end-to-end transfer of these policies to physical hardware remain limited. This paper introduces Open-DiffLoco, an open-source framework for training deployable blind quadruped locomotion policies with differentiable simulation. The framework implements the Short-Horizon Actor-Critic (SHAC) algorithm in MuJoCo XLA (MJX) and trains a…

---

### [Rapid Embodiment Adaptation for Quadrupedal Locomotion](https://arxiv.org/abs/2608.01506v1)

- **arXiv**: `2608.01506v1`  |  **提交日期**: 2026-08-02
- **作者**: Dichen Li, Bo Ai, Nico Bohlinger, Jan Peters, Hao Su, Henrik I. Christensen

Humans readily adapt their movements as their bodies change through aging, injury, or load carrying, but learning-based robot policies often break when hardware properties shift. We introduce an online embodiment adaptation framework for quadrupedal locomotion that infers embodiment parameters from short interaction histories and conditions control on the inferred hardware state. Our method pairs a generalist policy trained under embodiment randomization with a lightweight adaptation module that identifies physical changes within half a second. We evaluate two representative forms of…

---

### [KING: Embodiment-Aware Kinematic Graph Neural Network for Unified Motion Representation of Legged and Wheeled Robots](https://arxiv.org/abs/2608.01015v1)

- **arXiv**: `2608.01015v1`  |  **提交日期**: 2026-08-02
- **作者**: Taku Okawara, Aoki Takanose, Kenji Koide, Shuji Oishi, Masashi Yokozuka

Kinematic models provide reliable motion constraints for odometry estimation in featureless environments, where exteroceptive sensing degrades and IMU integration drifts. Learning-based kinematic models can achieve more accurate odometry estimation than model-based methods by capturing nonlinear effects; however, most existing learning-based models are trained on a single embodiment and generalize poorly to new embodiments. This generalization is difficult because the meanings and structures of proprioceptive measurements vary across embodiments, including the number of joints and…

---

## 📅 2026-08-03

### [Advances, challenges, and opportunities for legged robots](https://arxiv.org/abs/2607.28952v1)

- **arXiv**: `2607.28952v1`  |  **提交日期**: 2026-07-31
- **作者**: Jonas Frey, Matías Mattamala, Hae-Won Park, Mayank Mittal, Georg Martius, Maike Osborne et al.

Humanoid and quadrupedal robots have the potential to revolutionize the way we work, interact, and coexist with intelligent machines. To understand their effects on society and how they can enable scientific discovery, we assess the current capabilities of these systems along hardware, locomotion, autonomy, data, and applications. We identify recent advances and key open challenges that must be overcome to enable widespread adoption and new use cases for legged robots. Last, we provide an outlook on the future of legged robots, exploring their ethical considerations, economic potential,…

---

## 📅 2026-07-31

### [Self-Evolving Learning for Embodied AI with Criticality Model](https://arxiv.org/abs/2607.28251v1)

- **arXiv**: `2607.28251v1`  |  **提交日期**: 2026-07-30
- **作者**: Linxuan He, Yuying Tian, Lingxiang Fan, Jiaqi Pi, Yinqiao Lu, Shang Su et al.

Despite rapid advances in policy pretraining, embodied AI systems routinely plateau during task-specific finetuning. The root cause lies in how finetuning data are collected: the default pipeline gathers data randomly, treating every sample as informative. Datasets become dominated by nominal scenarios, while rare failure cases--the most valuable for improvement--are missed. We propose a self-evolving method that breaks this plateau. Our core insight is that a state-wise criticality model, learned from the policy's own execution outcomes to predict the probability of future failure, can guide…

---

### [Reinforcement Learning on Cost-Constrained Quadrupedal Hardware](https://arxiv.org/abs/2607.26434v2)

- **arXiv**: `2607.26434v2`  |  **提交日期**: 2026-07-29
- **作者**: Javier C. Weddington, Bence P. Ölveczky, Stephen A. Baccus

Deploying learned control policies on low-cost robotic platforms introduces transport latencies and noisy motor feedback that systematically widens the sim-to-real gap. The chasm of simulation to deployment in hardware lies in the delay of the actuator reaching the commanded position. On platforms such as the Mini Pupper 2, a measured >50 ms transport delay transforms the locomotion task from a standard Markov decision process into a partially observable one. In this paper, we take a biologically inspired approach of handling noisy and delayed feedback to close the sim-to-real gap, thereby…

---

## 📅 2026-07-30

### [Reinforcement Learning on Cost-Constrained Quadrupedal Hardware](https://arxiv.org/abs/2607.26434v1)

- **arXiv**: `2607.26434v1`  |  **提交日期**: 2026-07-29
- **作者**: Javier C. Weddington, Bence P. Ölveczky, Stephen A. Baccus

Deploying learned control policies on low-cost robotic platforms introduces transport latencies and noisy motor feedback that systematically widens the sim-to-real gap. The chasm of simulation to deployment in hardware lies in the delay of the actuator reaching the commanded position. On platforms such as the Mini Pupper 2, a measured > $50 ms transport delay transforms the locomotion task from a standard Markov decision process into a partially observable one. In this paper, we take a biologically inspired approach of handling noisy and delayed feedback to close the sim-to-real gap, thereby…

---

### [Two2Four: Generative Quadruped Puppeteering from Human Motion](https://arxiv.org/abs/2607.26108v1)

- **arXiv**: `2607.26108v1`  |  **提交日期**: 2026-07-28
- **作者**: Fatemeh Zargarbashi, Zehong Qiu, Dhruv Agrawal, Stelian Coros, Robert W. Sumner, Martin Guay et al.

Realistic animal motion for virtual production is typically obtained either through motion capture of highly trained performers who accurately mimic animal behavior, or by retargeting ordinary human motion using complex control setups. Both approaches are challenging and often fail to fully reproduce the nuances of natural animal motion, motivating data-driven alternatives. We present an automatic human-to-quadruped puppeteering framework that produces plausible and controllable quadruped motions from ordinary human motion data. Our approach employs a two-stage generative diffusion model…

---

## 📅 2026-07-29

### [Transformer Transformer: A Unified Model for Motion-Conditioned Robot Co-design](https://arxiv.org/abs/2607.25798v1)

- **arXiv**: `2607.25798v1`  |  **提交日期**: 2026-07-28
- **作者**: Huy Ha, C. Karen Liu, Shuran Song

An often overlooked factor of robot manipulation performance is the embodiment of the robot itself. Motivated by this problem, we study motion-conditioned robot co-design, where the goal is to generate complete robot designs that track target end-effector trajectories (from human demonstrations) while optimizing user-defined rewards. We introduce Transformer Transformer, a diffusion transformer trained on RoboTokens, a unified tokenization of robot embodiments, states, and actions. The same architecture can be used across embodiment spaces (e.g., wheeled bimanual, quadrupeds, humanoids) and…

---

## 📅 2026-07-28

### [WARL: Wrench-Augmented Reinforcement Learning for Task-Agnostic Learning in Legged Robots](https://arxiv.org/abs/2607.24036v1)

- **arXiv**: `2607.24036v1`  |  **提交日期**: 2026-07-27
- **作者**: Keita Yoneda, Kento Kawaharazuka, Kei Okada

While reinforcement learning for legged robots has achieved high motor performance, it has been constrained by the limited exploration capability of actions confined to the joint space. To address this issue, this study proposes a new method, Wrench-Augmented Reinforcement Learning (WARL), which introduces a wrenche (force and torque) into the action space. The proposed method combines wrench-guided exploration with a success rate-based curriculum mechanism to expand exploration capabilities in the early stages of learning, with the ultimate goal of acquiring behaviors based solely on joint…

---

## 📅 2026-07-24

### [Towards Capability-Aware Traversability Navigation for Unstructured Environments](https://arxiv.org/abs/2607.20679v1)

- **arXiv**: `2607.20679v1`  |  **提交日期**: 2026-07-22
- **作者**: Gianluca Capezzuto, Felipe Tommaselli, Matheus P. Angarola, Ricardo V. Godoy, Marcelo Becker

Estimating traversability in unstructured environments requires conditioning on robot embodiment, as the same terrain can be traversable for one platform and unsafe for another. Existing methods often transfer predictions across morphologies through late-stage trajectory filtering rather than encoding platform constraints in the learned representation. We propose Capability-Aware Traversability (CAT), a framework that embeds physical limits directly into the spatial feature space. CAT grounds dense supervision masks in physical trajectories through an interactive annotation pipeline and…

---

## 📅 2026-07-22

### [Koopman DCM: Unstable Eigenfunctions as Data-driven Representations for Legged Balancing](https://arxiv.org/abs/2607.18760v1)

- **arXiv**: `2607.18760v1`  |  **提交日期**: 2026-07-21
- **作者**: Stéphane Caron

In legged locomotion, divergent components of motion (DCMs) have emerged as characteristic states for balance control. They isolate the unstable mode of the dynamics but, in existing formulations, apply only to reduced models such as the linear inverted pendulum. In this study, we show how DCMs can be more generally formulated as Koopman eigenfunctions. Whereas Koopman analysis typically targets eigenvalues near zero, which capture conserved or slowly varying quantities, our investigation leads us to deliberately search for unstable eigenpairs with large eigenvalues. The resulting Koopman…

---

### [Towards Torque-Driven Reinforcement Learning for Quadruped Locomotion](https://arxiv.org/abs/2607.18365v1)

- **arXiv**: `2607.18365v1`  |  **提交日期**: 2026-07-20
- **作者**: Jordan Dowdy, Jean Chagas Vaz

Reinforcement learning (RL) for legged robots is advancing locomotion, demonstrating its ability to adapt to new and challenging terrain. Traditionally, these RL locomotion frameworks are position-based, making the policy less adaptable to terrain types and requiring state estimation techniques in the observation space, i.e., linear velocity. Moreover, these RL frameworks often use small, lightweight quadrupeds that are limited in their viability for high-complexity tasks due to hardware constraints. This work explores an RL torque control framework for heavyweight high-torque quadrupeds. The…

---

## 📅 2026-07-21

### [World Translation: Minimizing Sim-to-Real Gap with Backward Dynamics Extraction and Unpaired Domain Translation](https://arxiv.org/abs/2607.18154v1)

- **arXiv**: `2607.18154v1`  |  **提交日期**: 2026-07-20
- **作者**: Xinchen Yao, Leixin Chang, Hua Chen

The gap between simulation and reality remains a fundamental challenge in deploying simulation-trained robotic policies in the real world. Real-to-sim methods narrow this gap from the real side, learning transition dynamics from real data to build a more realistic digital world. Learned dynamics models are their dominant instance. Such methods, however, face a partial observability problem: the same observation may branch to different transitions due to unobservable factors. Existing methods assume these factors can be recovered from observation history. However, this may fail whenever…

---

### [Isaac Sim-to-Real: Reinforcement Learning based Locomotion for Quadrupeds](https://arxiv.org/abs/2607.18135v1)

- **arXiv**: `2607.18135v1`  |  **提交日期**: 2026-07-20
- **作者**: Jordan Dowdy, Jean Chagas Vaz

Learning-based approaches to locomotion have risen in popularity in recent years, showing the capability for complex legged locomotion and whole-body control. Reinforcement learning (RL), the primary learning-based approach for locomotion, often utilizes a high-performance simulation tool, providing a controlled and efficient training and development environment. However, policies that perform well in simulation frequently encounter unexpected challenges when deployed on a physical system, known as the sim-to-real gap. This work presents a robust RL locomotion framework capable of whole-body…

---

### [MEVION: Low-Cost Open-Source Data Collection System for Powerful and High-Speed Dual-Arm Manipulation](https://arxiv.org/abs/2607.17970v1)

- **arXiv**: `2607.17970v1`  |  **提交日期**: 2026-07-20
- **作者**: Kento Kawaharazuka, Yoshiki Obinata, Hirokazu Ishida, Jihoon Oh, Temma Suzuki, Shintaro Inoue et al.

The global competition for developing robotic foundation models is intensifying. Among the data collection systems used for dual-arm robots, ALOHA is representative of being low-cost and open-source, and is widely adopted by researchers as a de facto standard. However, due to its limited ability to generate high forces and speeds, it is difficult to handle heavy objects or perform fast manipulations. To address this, we developed MEVION, a low-cost and open-source dual-arm robot data collection system capable of generating greater force and speed. All parts of this robot can be sourced…

---

### [Predictive Training with Latent Imagination for Visual Quadruped Navigation](https://arxiv.org/abs/2607.17574v1)

- **arXiv**: `2607.17574v1`  |  **提交日期**: 2026-07-20
- **作者**: Yancheng Zhu, Wanli Ma, Chen Han, Irvin Haozhe Zhan, Bingfeng Qin, Yixin Xu

Reinforcement-learning navigation policies for legged robots select actions reactively from current observations and short-term memory, with limited capacity to anticipate how moving obstacles will evolve in the near future. In dynamic environments, this reactivity causes the robot to respond too late because collision risk depends on short-horizon scene structure rather than on current obstacle positions alone. Lightweight predictive supervision applied to the policy's recurrent state during training can encode anticipatory obstacle dynamics without modifying the inference-time controller.…

---

### [From Perception to Assistance: Open-Vocabulary Shared Autonomy for Robotic Manipulation](https://arxiv.org/abs/2607.17323v1)

- **arXiv**: `2607.17323v1`  |  **提交日期**: 2026-07-19
- **作者**: Murilo Vinicius da Silva, Ricardo V. Godoy, Juliano Negri, Gustavo J. G. Lahr, Ranulfo Bezerra, Marcelo Becker

Teleoperating a robotic manipulator in industrial environments demands precision that camera-based interfaces alone struggle to deliver. The operator must align the end-effector with a target in clutter, under limited depth perception, and without colliding with the surrounding structures. This paper presents a shared-autonomy framework that assists the operator throughout this process. A single RGB-D camera captures the operator's arm motion and hand gestures without wearables, fiducials, or a calibration stage. The intended target is specified by a free-form text prompt, grounded by a…

---

### [ADMM-Based Safety-Critical Distributed NMPC for Cooperative Transportation by Quadrupedal Robots](https://arxiv.org/abs/2607.17007v1)

- **arXiv**: `2607.17007v1`  |  **提交日期**: 2026-07-18
- **作者**: Ruturaj S. Sambhus, Kapi Ketan Mehta, Yicheng Zeng, Kaveh Akbari Hamed

This paper presents a safety-critical distributed nonlinear model predictive control (DNMPC) framework for cooperative payload transportation by teams of quadrupedal robots. The proposed approach models the robotic team and the shared payload as a dynamically coupled networked system with rigid holonomic coupling constraints arising from cooperative transportation. To enable distributed real-time optimization, the centralized finite-horizon optimal control problem is decomposed into parallel local NMPC subproblems coordinated through the alternating direction method of multipliers (ADMM). The…

---

## 📅 2026-07-17

### [Learning Agile Navigation in Crowded Environments for Quadruped Robots](https://arxiv.org/abs/2607.15036v1)

- **arXiv**: `2607.15036v1`  |  **提交日期**: 2026-07-16
- **作者**: Shuyu Wu, Zeyu Liu, Tianbao Zhang, Fanxing Li, Fangyu Sun, Mingkang Xiong et al.

Navigating dynamic and crowded environments presents significant challenges for quadruped robots due to severe sensor occlusion and unpredictable human motion. Existing approaches face a trade-off: model-based methods, such as Velocity Obstacles (VO), theoretically guarantee safety but rely on accurate obstacle motion estimates that often fail in dense crowds, while end-to-end learning methods offer robustness but lack motion prediction capability of obstacles, leading to collisions or conservative behaviors. To solve this, we propose VOP-Nav, a novel navigation system that combines the…

---

### [Safe Execution of RL Policies Via Acceleration-Based CBF-QP Constraint Enforcement for Real-World Robotic Deployments](https://arxiv.org/abs/2607.14488v1)

- **arXiv**: `2607.14488v1`  |  **提交日期**: 2026-07-16
- **作者**: Bastien Muraccioli, Alice Cariou, Pierre-Alexandre Leziart, Mathieu Celerier, Arnaud Demont, Gentiane Venture et al.

Reinforcement Learning (RL) has demonstrated remarkable capabilities for solving complex robotic control problems, but its lack of safety guarantees severely limits deployment on hardware. In particular, as legged robots and manipulators often operate near safety-critical boundaries, out-of-distribution states can lead to failure upon deployment. To address this, we introduce Acc-CBF-QP, an acceleration-based Quadratic Program (QP) safety filter using Control Barrier Functions (CBFs) that constrains any RL policy onto a safe set at runtime without modifying training. The method applies to…

---

## 📅 2026-07-16

### [Design and Control of the "QuadBoat": A Quadruped Surface Vehicle for Drowning Rescue](https://arxiv.org/abs/2607.13633v1)

- **arXiv**: `2607.13633v1`  |  **提交日期**: 2026-07-15
- **作者**: Lianxin Zhang, Yihan Huang, Huihuan Qian

Prompt extraction of victims from water is crucial in water surface rescue missions. However, previous research on rescue robots has seldom addressed this issue. This paper presents QuadBoat, a bio-inspired unmanned surface vehicle (USV) designed to track and retrieve victims from water. QuadBoat features a quadrupedal robot configuration, enabling it with highly adaptable and agile maneuverability through its actively adjustable posture. Employing an inverse kinematics-based controller and cascaded model predictive control (MPC)-PID controller for overall movement, QuadBoat can accurately…

---

### [Agile perceptive multi-skill locomotion for quadrupedal robots in the wild](https://arxiv.org/abs/2607.13579v1)

- **arXiv**: `2607.13579v1`  |  **提交日期**: 2026-07-15
- **作者**: Jun-Gill Kang, Jaehyun Park, Tae-Gyu Song, Joon-Ha Kim, Seungwoo Hong, Hae-Won Park

Enabling quadrupedal robots to traverse complex terrains-from rugged outdoor environments to urban landscapes-requires seamless integration of multiple motor skills, smooth transitions between gaits, and high-speed perceptive locomotion using only onboard sensors. We present APT-RL (Action Pretrained Transformer-based Reinforcement Learning), a unified framework that enables multi-skill locomotion to achieve high-speed traversal in complex environments through autonomous skill transitions utilizing only onboard perception and computation. Our approach generates large-scale, feature-rich 2D…

---

## 📅 2026-07-15

### [StratMamba: Strategic and Reactive Stream Partitioning for Path-Efficient LiDAR-Based Obstacle Avoidance](https://arxiv.org/abs/2607.12370v1)

- **arXiv**: `2607.12370v1`  |  **提交日期**: 2026-07-14
- **作者**: Hung-Chieh Wu, Xiaopan Zhang, Kasra Sinaei, Ryan Abnavi, Kasun Weerakoon, Christopher Bradley et al.

This paper proposes StratMamba, a dual-stream Mamba-based temporal modeling architecture, to more efficiently capture long-horizon temporal dependencies required for robot navigation in complex and obstacle-rich environments. StratMamba leverages a combination of fast-decay and slow-decay memory architectures, where the fast-decay component processes high-frequency LiDAR data for reactive obstacle avoidance, while the slow-decay component maintains longer-horizon goal information for strategic planning. We perform extensive evaluations of different obstacle avoidance scenarios in IsaacLab and…

---

## 📅 2026-07-14

### [AutoPath: Learning Transferable Goal-Conditioned Stochastic Path Prior for Safe Navigation Without Human Demonstrations](https://arxiv.org/abs/2607.11739v1)

- **arXiv**: `2607.11739v1`  |  **提交日期**: 2026-07-13
- **作者**: Ziyang Zhang, Boyang Zhou, Zesong Yang, Haocheng Peng, Zeming Gai, Xiao Liang et al.

Real-time navigation in cluttered and dynamic environments requires collision-free and dynamically feasible motion under limited perception. However, feasible navigation behaviors are inherently multimodal because multiple paths may exist around obstacles. In this paper, we formulate navigation as learning a transferable goal-conditioned stochastic path prior that models a reusable distribution over goal-aligned geometry-consistent local paths conditioned on local observations. This formulation enables structured sampling of navigation candidates, allowing multiple feasible paths to be…

---

### [Stop to Decide: Latency-Aware Proprioceptive Navigation Primitives for Mapping-Free Quadruped Inspection](https://arxiv.org/abs/2607.11204v1)

- **arXiv**: `2607.11204v1`  |  **提交日期**: 2026-07-13
- **作者**: Hanting Suo, Haonan Yan, Liang Wang, Aiguo Song

Compute-constrained quadrupeds often run their navigation loop far below the controller's design rate: sharing the onboard Jetson Orin with the vision pipeline slows our stair loop to about 15 Hz. This latency breaks a standard proprioceptive pattern: declaring stair-summit arrival from the body-pitch signal while still climbing. On a stepped platform whose 50 cm top is shorter than the robot (Unitree Go2, about 75 cm), in-motion detection overshoots the top edge with probability rising with the per-period advance v/f (the slowest about 15 Hz cell partly diluted by a separate non-arrival…

---

### [PAKE: Learning Whole-Body Loco-Manipulation with Partial Kinematic Embeddings](https://arxiv.org/abs/2607.11041v1)

- **arXiv**: `2607.11041v1`  |  **提交日期**: 2026-07-13
- **作者**: Zhengmao He, Moonkyu Jung, Hyeongjun Kim, Jiseong Lee, Hui Zhang, Jemin Hwangbo et al.

Loco-manipulation has recently shown promising capabilities; however, achieving high-precision control, managing the high-dimensional action space induced by many degrees of freedom (DoFs), and fully exploiting the inherent redundancy of whole-body systems remain challenging. In this paper, we propose a novel whole-body control framework that effectively addresses these challenges by decomposing the complex loco-manipulation problem into partial reference motion generation and low-level imitation control. We introduce a new Kinematic Normalizing Flow (KNF) model, trained on a large-scale…

---

### [TAC-LOCO: Unified Whole-Body Control for Quadrupedal TACtile-Informed LOCO-Manipulation](https://arxiv.org/abs/2607.10132v1)

- **arXiv**: `2607.10132v1`  |  **提交日期**: 2026-07-11
- **作者**: Muqun Hu, Yuhao Zhou, Kabir Ray Malik, Chi Lin, Won Suk Lee, Yu She et al.

Dynamic loco-manipulation requires legged robots to coordinate whole-body motion while maintaining stable physical interaction with grasped objects under uncertain external forces. While tactile sensing has been widely studied for robotic manipulation, its role in dynamic whole-body control remains largely unexplored. Existing works without tactile feedback commonly grasp firmly rather than regulate the grasp according to the interaction. We propose TAC-LOCO, a tactile-augmented unified reinforcement learning framework that encodes tactile array observations from compliant grippers into a…

---

## 📅 2026-07-10

### [Behavior Foundations for Quadruped Robots: ABot-C0 Technical Report](https://arxiv.org/abs/2607.07370v2)

- **arXiv**: `2607.07370v2`  |  **提交日期**: 2026-07-08
- **作者**: Xufeng Zhao, Fuzhi Yang, Jianhui Chen, Li Gao, Zhang Meng, Jie Gao et al.

The motion controller is one of the most fundamental modules in embodied intelligence systems. Driven by large-scale human motion-capture data and the motion-tracking paradigm, humanoid control has achieved remarkable progress in recent years. However, migrating this recipe to the quadrupedal setting is far less straightforward: animal motion data is scarcer and harder to capture at scale than human data, and cross-embodiment retargeting remains fragile. We present ABot-C0, a generalist motion-control system for quadruped robots that establishes three complementary behavior foundations: a…

---

## 📅 2026-07-09

### [Behavior Foundations for Quadruped Robots: ABot-C0 Technical Report](https://arxiv.org/abs/2607.07370v1)

- **arXiv**: `2607.07370v1`  |  **提交日期**: 2026-07-08
- **作者**: Xufeng Zhao, Fuzhi Yang, Jianhui Chen, Li Gao, Zhang Meng, Jie Gao et al.

In embodied intelligence systems, the motion controller serves as the critical bridge between semantic reasoning and physical execution. Humanoid control has progressed rapidly through large-scale human motion-capture data and motion-tracking paradigm. However, producing quadruped robots motion corpora with scalability and physical feasibility faces more fundamental obstacles: animal motion data is scarce, and cross-embodiment retargeting remains fragile. We present ABot-C0, a generalist motion-control system for quadruped robots that establishes three complementary behavior foundations: a…

---

### [Dynamic Object Detection and Tracking in Construction: A Fisheye Camera and LiDAR Sensor Fusion Model](https://arxiv.org/abs/2607.06896v1)

- **arXiv**: `2607.06896v1`  |  **提交日期**: 2026-07-08
- **作者**: Yilong Chen, Huili Huang, Yong K. Cho

Robust dynamic object detection and tracking are essential for enabling robots to operate safely and effectively alongside humans in complex environments such as construction sites. While LiDAR-based SLAM and occupancy grid methods offer viable solutions for detecting and tracking motion, many state-of-the-art 3D vision approaches rely heavily on pre-trained neural networks and require additional post-processing to identify moving objects. Sensor fusion techniques, combining the precision of LiDAR with the semantic richness of RGB imagery, offer a promising alternative. In this work, we…

---

### [CaLiSym: Learning Symplectic Dynamics of Real-World Systems through Structured Canonical Lifts](https://arxiv.org/abs/2607.06824v1)

- **arXiv**: `2607.06824v1`  |  **提交日期**: 2026-07-07
- **作者**: Aristotelis Papatheodorou, Pranav Vaidhyanathan, Natalia Ares, Ioannis Havoutis, Gerard J. Milburn

Physics-informed learning promises data-efficient and stable dynamics prediction, yet its strongest geometric guarantees have largely remained confined to closed conservative systems. This excludes many robotic systems of practical interest, where actuation, dissipation, and constraints continuously exchange energy and momentum with the environment. We introduce CaLiSym, a lightweight framework that extends exact symplectic learning to such systems by changing where the geometric prior is imposed. Rather than enforcing symplecticity on the measured physical state, CaLiSym embeds the state and…

---

## 📅 2026-07-08

### [UniLM-Nav: A Unified Framework for Zero-Shot Last-Mile Navigation](https://arxiv.org/abs/2607.06537v1)

- **arXiv**: `2607.06537v1`  |  **提交日期**: 2026-07-07
- **作者**: Zhuofan Zhang, Tianxu Wang, Guoxi Zhang, Yixiong Lin, Xilin Wang, Hongming Xu et al.

Mobile manipulation requires a robot to navigate to a target object or receptacle and then perform intended manipulation. However, reaching the vicinity of the target does not guarantee a manipulation-ready base pose, a problem known as last-mile navigation. Prior methods for last-mile navigation either rely on manual pose annotation or task-specific training, limiting their scalability to open-vocabulary settings with fine-grained spatial constraints. We propose UniLM-Nav, a unified framework for zero-shot open-vocabulary last-mile navigation. UniLM-Nav decomposes last-mile navigation into…

---

### [Calf-Integrated Arms for Bimanual Quadruped Loco-Manipulation](https://arxiv.org/abs/2607.06186v1)

- **arXiv**: `2607.06186v1`  |  **提交日期**: 2026-07-07
- **作者**: Yan Pan, Yuanchuan Ren, Chipui Chan, Jingcheng Sun, Chengxu Zhou

Most quadruped loco-manipulation designs trade manipulation capability against stance. A trunk-mounted arm sits high and usually carries a single arm; using the legs as manipulators lifts the manipulating leg off the ground; and even leg-mounted grippers reach two-handed tasks only by rearing onto the hind legs. This paper integrates a manipulator with a prismatic slider, two revolute joints, and a gripper into each front calf of a Unitree Go2. The two arms grasp objects at ground level and manipulate with both hands while all four feet stay planted, without rearing. With one arm carrying,…

---

### [EAGOR: Embodied Reasoning in Omni-direction](https://arxiv.org/abs/2607.06165v1)

- **arXiv**: `2607.06165v1`  |  **提交日期**: 2026-07-07
- **作者**: Shriram Damodaran, Soumyaratna Debnath, Yan Wu, Wei-Yun Yau, Addison Lin Wang

Omni-directional (360°) cameras provide embodied agents with a holistic view of their surroundings, making them suited for directional reasoning in tasks such as navigation and object search. Existing Vision Language Models (VLMs) project 360° observations to 2D equirectangular projection (ERP) images and process them using architectures designed for perspective images. However, they ignore the spherical nature of 360° observations, where each pixel represents a viewing direction relative to the agent. Consequently, their direction estimates often become inconsistent under camera view…

---

### [TypeGo: An OS Runtime for Embodied Agents](https://arxiv.org/abs/2607.05482v1)

- **arXiv**: `2607.05482v1`  |  **提交日期**: 2026-07-06
- **作者**: Guojun Chen, Alex Schott, Lin Zhong

Large language models (LLMs) can plan behavior for embodied agents from natural language, but treating the LLM as a request/response oracle on the critical path is fundamentally at odds with real-time control and concurrent goals. We argue for an operating-system-style runtime for embodied agents, and instantiate this idea in an early prototype, TypeGo. TypeGo structures LLM-based planning as asynchronous loops at multiple timescales that overlap with execution, and manages the agent's physical body like an OS manages hardware: the Skill Kernel arbitrates typed physical subsystems among…

---

## 📅 2026-07-07

### [Unsupervised Pixel-Level Semantic Left-Right Understanding of In-the-Wild Images](https://arxiv.org/abs/2607.05006v1)

- **arXiv**: `2607.05006v1`  |  **提交日期**: 2026-07-06
- **作者**: Weikang Wang, Tobias Weißberg, Florian Bernard

While various works address reflective symmetry understanding in 3D data and images, pixel-level semantic left-right prediction of in-the-wild images remains challenging, due to certain difficulties including the lack of 3D information, occlusion, object pose variation, partiality, etc. In this work, we propose an unsupervised learning framework to tackle this challenge. Leveraging recent advances in vertex-wise semantic left-right understanding of 3D data, our unsupervised learning method jointly utilises 3D shape and image datasets to infer pixel-wise semantic left-right predictions in…

---

### [Multi-Robot Open Adaptive Teaming Across Unseen Environments, Partners, and Scales](https://arxiv.org/abs/2607.04972v1)

- **arXiv**: `2607.04972v1`  |  **提交日期**: 2026-07-06
- **作者**: Yang Li, Feng Xue, Fan Mo, Yunhao Liu, Jianhong Wang, Ying Wen et al.

Deploying robot teams in the real world requires simultaneous adaptation to unseen environments, unknown partners, and varying team sizes, yet existing approaches often address these challenges in isolation under the closed-world assumption of fixed teammates. We formalize this as open adaptive multi-robot teaming and propose a hypergraphic-form game formulation that captures team-level cooperative relationships beyond pairwise interactions, providing a principled foundation for coordination structure inference when team composition changes dynamically within episodes. Unlike graph neural…

---

## 📅 2026-07-02

### [Learning Gait-Aware Quadruped Locomotion with Temporal Logic Specifications](https://arxiv.org/abs/2607.00442v1)

- **arXiv**: `2607.00442v1`  |  **提交日期**: 2026-07-01
- **作者**: Merve Atasever, Cagan Bakirci, Alfredo Reina Corona, Keyan Azbijari, Jyotirmoy V. Deshmukh

Reinforcement learning (RL) for quadruped locomotion commonly depends on fixed, hand-crafted, and Markovian reward functions that limit both interpretability of learned policies and lack explicit control over gait behaviors. We introduce a framework where distinct gaits are specified using parameterized constraints expressed in Signal Temporal Logic (STL). These include safety bounds, gait synchronization constraints, command tracking, and actuation bounds. From these specifications, we develop a reward shaping mechanism that provides learning agents a dense, continuous reward landscape that…

---

### [The Quadruped Soft Tail: Compliant Grasping and Swabbing for Contamination Surveys in Harsh Environments](https://arxiv.org/abs/2606.30900v2)

- **arXiv**: `2606.30900v2`  |  **提交日期**: 2026-06-29
- **作者**: Harald Minde Hansen, Nandita Gallacher, Kristin Y. Pettersen, Jan Tommy Gravdahl, Mario di Castro

Beryllium contamination surveys in radioactive areas are challenging for robots in environments cluttered with cables and electronics. To address this problem, we have developed a novel quadruped system augmentation: A lightweight, soft, and compliant tendon-actuated robotic tail mounted on a quadruped robot. The tail features a hollow, flexible backbone and a tendon-actuated soft gripper that enables the robot to pick up sampling tissues, swab contaminated surfaces, and release the tissues at designated collection locations for subsequent beryllium analysis. To enable intuitive…

---

## 📅 2026-07-01

### [Learning Locomotion on Discrete Terrain via Minimal Proximity Sensing](https://arxiv.org/abs/2606.31912v1)

- **arXiv**: `2606.31912v1`  |  **提交日期**: 2026-06-30
- **作者**: Jiale Fan, Connor Flynn, Tianao Xu, Junzhe He, Andrei Cramariuc, Marco Hutter et al.

Learning-based control has revolutionized dynamic locomotion, yet navigating unstructured terrain remains limited by a robot's incomplete awareness of imminent ground contact. While global perception systems such as LiDARs and depth cameras provide environmental context, they are frequently plagued by latencies, occlusions, and the high computational cost of dense geometric reconstruction. On the other hand, proprioceptive feedback is purely reactive, initiating corrections only after impact has occurred. This work explores embedding a minimal suite of low-cost, high-frequency infrared…

---

### [LLM-Powered Interactive Robotic Action Synthesis from Multimodal Speech, Gestures, and Music](https://arxiv.org/abs/2606.31158v1)

- **arXiv**: `2606.31158v1`  |  **提交日期**: 2026-06-30
- **作者**: Snehasis Banerjee, Ranjan Dasgupta

The quest for intuitive and natural human-robot interaction (HRI) remains a significant challenge in robotics. Traditional methods often rely on rigid, pre-programmed commands that limit the robot's expressiveness and adaptability. This paper introduces a novel framework that leverages the reasoning capabilities of Large Language Models (LLMs) to synthesize complex robotic actions from a rich tapestry of multimodal human inputs: natural speech, hand gestures, and music/sound beats. Our system architecture integrates a speech transcription model, a gesture recognition module, and a signal…

---

### [The Quadruped Soft Tail: Compliant Grasping and Swabbing for Contamination Surveys in Harsh Environments](https://arxiv.org/abs/2606.30900v1)

- **arXiv**: `2606.30900v1`  |  **提交日期**: 2026-06-29
- **作者**: Harald Minde Hansen, Nandita Gallacher, Kristin Y. Pettersen, Jan Tommy Gravdahl, Mario di Castro

Beryllium contamination surveys in radioactive areas are challenging for robots in environments cluttered with cables and electronics. To address this problem, we have developed a novel quadruped system augmentation: A lightweight, soft, and compliant tendon-actuated robotic tail mounted on a quadruped robot. The tail features a hollow, flexible backbone and a tendon-actuated soft gripper that enables the robot to pick up sampling tissues, swab contaminated surfaces, and release the tissues at designated collection locations for subsequent beryllium analysis. To enable intuitive…

---

## 📅 2026-06-30

### [KYON: Semi-Modular Wheel-Legged Quadruped With Agile Bimanual Capability](https://arxiv.org/abs/2606.30243v1)

- **arXiv**: `2606.30243v1`  |  **提交日期**: 2026-06-29
- **作者**: Luca Rossini, Arturo Laurenzi, Francesco Ruscelli, Yifang Zhang, Giovanbattista Gravina, Lorenzo Baccelliere et al.

This paper presents KYON, a hybrid wheel-legged quadruped robot equipped with a bimanual upper body for loco-manipulation tasks. The platform features a semi-modular design with a reconfigurable lower legs, enabling both wheeled and legged locomotion depending on the environment. A design approach that places actuators in the base and uses transmission mechanisms reduces distal inertia, improving agility and dynamic performance. The robot integrates a whole-body control framework together with a reinforcement learning based policy to handle nonlinear dynamics and enhance robustness to…

---

## 📅 2026-06-29

### [CacheMPC: Certified Cached Model Predictive Control for Quadruped Locomotion](https://arxiv.org/abs/2606.28300v1)

- **arXiv**: `2606.28300v1`  |  **提交日期**: 2026-06-26
- **作者**: Nimesh Khandelwal, Mehul Anand, Shakti S. Gupta, Mangal Kothari

Model Predictive Control (MPC) is the standard predictive layer in hierarchical quadruped controllers, but the per-cycle QP solve limits the update rate achievable on embedded processors. Because legged gaits revisit a bounded region of state space, MPC solutions admit caching and reuse. This paper proposes \emph{Certified CacheMPC}: a Locality-Sensitive-Hashed cache of horizon contact-force trajectories, partitioned by contact mode, retrieved at query time and accepted only when an a-posteriori per-query certificate confirms primal feasibility and a Lagrangian dual-gap upper bound on cost…

---

### [Unleashing Infinite Motion: Scaling Expressive Quadrupedal Motion via Generative Video Priors](https://arxiv.org/abs/2606.28237v1)

- **arXiv**: `2606.28237v1`  |  **提交日期**: 2026-06-26
- **作者**: Youzhi Liu, Li Gao, Yifei Qian, Liu Liu, Yang Cai, Ziqiao Li

Quadruped robots have achieved remarkable locomotion, yet their behavioral repertoire remains confined to a few gaits--far from the expressive, companion-like presence long envisioned for them. Attempts to import the humanoid recipe of large-scale motion data have inherited one tacit assumption: that robot motion must first pass through an animal body, making data collection dependent on cooperative animals, reconstruction fragile across species, and retargeting ill-posed across incompatible morphologies. We propose Uni-Mo, a fully automated pipeline that removes the animal from the loop by…

---

### [PPO-EAL: Exact Augmented Lagrangian Proximal Policy Optimization for Safe Robotic Control](https://arxiv.org/abs/2606.27861v1)

- **arXiv**: `2606.27861v1`  |  **提交日期**: 2026-06-26
- **作者**: Jiatao Ding, Songqun Gao, Andrea Del Prete, Matteo Saveriano

Reinforcement learning (RL) has emerged as a promising solution to accomplish complex robotic control tasks; however, most of the current work ignores the safety requirements. Safe RL seeks to maximize task performance while satisfying explicit physical constraints, but current algorithms struggle to learn the policy efficiently with precise constraint satisfaction. This work proposes PPO-EAL, a novel first-order constrained policy optimization framework that integrates exact augmented Lagrangian optimization into proximal policy optimization for safe robotic control. By combining clipped…

---

## 📅 2026-06-27

### [OctoSense: Self-Supervised Learning for Multimodal Robot Perception](https://arxiv.org/abs/2606.27317v1)

- **arXiv**: `2606.27317v1`  |  **提交日期**: 2026-06-25
- **作者**: Anthony Bisulco, Jeremy Wang, Kostas Daniilidis, Randall Balestriero, Pratik Chaudhari

We present OctoSense, an open-source sensor platform with stereo RGB and event cameras, LiDAR, a thermal camera, an inertial measurement unit, RTK-corrected global positioning system, and proprioception (CAN bus data from a car, and joint angles for a quadruped robot). The eponymous OctoSense dataset contains 59 hours of time-synchronized driving data across different types of environments at different times of the day, including situations with highly degraded sensors. We demonstrate multi-modal self-supervised learning using such real-world robotics data, where sensors have different…

---

### [MPC-Injection: Biasing Off-Policy Locomotion RL Toward Controller-Induced Behavior Basins](https://arxiv.org/abs/2606.26392v1)

- **arXiv**: `2606.26392v1`  |  **提交日期**: 2026-06-24
- **作者**: Roy Xing, Seyoung Ree, Brian Plancher

Reinforcement learning (RL) for locomotion frequently converges to locally optimal but undeployable behaviors, such as vibrating limbs or scooting on the torso, that maximize return without producing a usable gait. We present MPC-Injection, a low-overhead method that steers RL toward a designer-preferred gait by inserting transitions into the replay buffer from a model predictive controller solving the same Markov decision process. Unlike reward shaping, MPC-Injection does not require redesigning the task reward, and unlike adversarial imitation learning, it adds no discriminator, no…

---

### [Racing a Wheeled Quadruped: Active Load Transfer Mitigation via Model Predictive Control](https://arxiv.org/abs/2606.26313v1)

- **arXiv**: `2606.26313v1`  |  **提交日期**: 2026-06-24
- **作者**: Marla Eisman, Brian Lam, Samuel Sonnino, Francesco Borrelli

This paper presents a hierarchical control framework using model predictive control (MPC) and reinforcement learning (RL) for active roll control to manage lateral load transfer during autonomous racing of a wheeled quadruped. The framework integrates offline time-optimal raceline generation, an online MPC planner that actively minimizes the lateral Load Transfer Ratio (LTR), and a low-level, whole-body RL policy deployed directly onto the robot's 16 actuators. The MPC is based on a vehicle dynamics bicycle model of the Unitree Go2-W platform. The robot's leg actuators act as active…

---

### [Mixture-of-Experts RL for Fault-Tolerant Legged Locomotion](https://arxiv.org/abs/2606.25965v1)

- **arXiv**: `2606.25965v1`  |  **提交日期**: 2026-06-24
- **作者**: Giulio Turrisi, Ozan Pali, Luca Oneto, Claudio Semini

Legged robots deployed in planetary exploration and other remote environments must maintain reliable locomotion despite actuator failures and challenging terrain conditions. Although reinforcement learning has achieved strong results in legged locomotion, monolithic policies can struggle to efficiently represent the diverse control strategies required to compensate for different fault conditions. In this work, we propose a fault-aware modular control architecture that explicitly leverages fault-diagnosis information to activate specialized control experts associated with distinct actuator…

---

### [StairMaster: Learning to Conquer Risky Hollow Stairs for Agile Quadrupedal Robots](https://arxiv.org/abs/2606.25765v1)

- **arXiv**: `2606.25765v1`  |  **提交日期**: 2026-06-24
- **作者**: Xincheng Tang, Youhan Xie, Zhengjie Shu, Wanyu Li, Lai Jiang, Wenkang Hu et al.

Climbing hollow stairs remains a challenging problem for quadruped robots due to the high risk of leg trapping, severe depth sparsity, and high-frequency depth-sensing noise. In this paper, we propose StairMaster, a novel three-stage reinforcement learning framework for stable locomotion on such extreme discontinuous terrains. Our architecture integrates a Cross-Attention mechanism to extract structural features from noisy depth data, alongside a Spatial-aware Recurrent Unit (SRU) that maintains robust spatio-temporal memory to mitigate perception blind spots. To bridge the sim-to-real gap in…

---

### [MAPL: Multi-Objective Preference Learning for Robot Locomotion](https://arxiv.org/abs/2606.25398v1)

- **arXiv**: `2606.25398v1`  |  **提交日期**: 2026-06-24
- **作者**: Xiyue Chen, Muhan Lin, Shuyang Shi, Joseph Campbell

Reward design remains a major bottleneck in reinforcement learning for robot locomotion, where successful policies often depend on carefully tuned, task-specific reward functions. Preference-based reinforcement learning offers an alternative, but existing LLM-based methods typically ask for a single overall judgment between behaviors, making it difficult to capture the multiple competing objectives that underlie high-quality locomotion. We present Multi-Objective AI-Informed Preference Learning (MAPL), a framework that learns locomotion rewards from high-level natural language objectives…

---

### [WaveForward: An Omnidirectional Passive Wheeled Quadruped Robot with Casters](https://arxiv.org/abs/2606.25299v1)

- **arXiv**: `2606.25299v1`  |  **提交日期**: 2026-06-24
- **作者**: Chuanlin Zhao, Qifeng Zheng, Shuhan Wang, Tiancheng Ma, Weixian Lin, Xin Luo

Wheeled-legged robots possess both agile mobility for traversing complex terrains and high efficiency, making them suitable for long-distance transportation applications. Conventional actuated wheeled robots require specialized hardware and electrical design due to the incorporation of wheel components. We propose a novel and low-cost passive wheeled legged robot equipped with standard casters on each leg to obtain omnidirectional mobility. The control method employs an asymmetric actor-critic structure, enabling the utilization of the privileged information of the passive caster's angles and…

---

