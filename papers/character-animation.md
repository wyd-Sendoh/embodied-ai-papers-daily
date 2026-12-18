# 角色动画 (Character Animation)

_自动追踪 arXiv 最新论文，最新更新在最上方。_

## 📅 2026-12-18

### [CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination](https://arxiv.org/abs/2612.29413v1)

- **arXiv**: `2612.29413v1`  |  **提交日期**: 2026-12-17
- **作者**: Yiming Huang, Wojciech Zielonka, Siwei Zhang, Alexander Richard, Michael Zollhöfer, Lingjie Liu

Generating multi-person motion requires modeling both individual behavior and group-level social coordination. Existing methods either compose pairwise interactions, limiting global coordination, or jointly generate full-body motion, increasing complexity with group size. Our key insight is that social coordination can be modeled jointly in a compact, socially expressive motion space without jointly synthesizing every person's full-body motion. We introduce CrowdDirector, a hierarchical generative framework that separates global social coordination from local body motion. In the first stage,…

---

## 📅 2026-12-17

### [From Motion Space to Perception Space: Rendering-Domain Reinforcement Learning for Text-to-Motion Generation](https://arxiv.org/abs/2612.26893v1)

- **arXiv**: `2612.26893v1`  |  **提交日期**: 2026-12-16
- **作者**: Xinhao Cai, Minghang Zheng, Xuanlin Ren, Qianqian Tang, Yang Liu

Human motion generation aims to synthesize motions that are both physically natural and consistent with textual conditions. Although recent diffusion-based approaches achieve promising results, their objectives are mainly defined in the 3D motion space through reconstruction or distribution matching, providing only indirect supervision that may be misaligned with the perceptual quality of rendered motions. In this work, we propose a perception-guided post-training framework that optimizes motion generation through perceptual feedback from rendered videos. Given a generated motion sequence, we…

---

### [How Much Do Human Body Priors Inform 3D Gaze?](https://arxiv.org/abs/2612.26668v1)

- **arXiv**: `2612.26668v1`  |  **提交日期**: 2026-12-16
- **作者**: Chuhan Jiao, Xiaofu Jin, Yao Wang, Andreas Bulling

Reconstructing both how a person moves and where they look from everyday monocular video is essential for virtual reality, character animation, and embodied robotics. While 3D human mesh recovery (HMR) models now predict accurate 3D pose and shape from a single image, 3D gaze estimation still relies on visible frontal faces, large-scale head-crop weak supervision, or complex multi-modal pipelines. We revisit 3D gaze estimation from a body-centric perspective: can a pretrained 3D HMR model also serve as a foundation for gaze estimation? Our key insight is that its reconstructed body geometry…

---

## 📅 2026-12-16

### [Controllable Fluid Motion Synthesis with Video Diffusion Model](https://arxiv.org/abs/2612.24213v1)

- **arXiv**: `2612.24213v1`  |  **提交日期**: 2026-12-15
- **作者**: Hao Jin, Hengyuan Chang, Zhengyang Wang, Shaojun Hu, Haoran Xie

Animating fluid elements in landscape images can break the boundaries of static art, bringing scenes to life and immersing viewers in a dynamically evolving natural environment. However, fluid motions are complex and exhibit diverse flow patterns, which present significant challenges for fluid video generation and editing. To address these challenges, we propose SketchFluid, a novel framework that generates naturally flowing fluid motions from motion sketches and text prompts that explicitly control fluid motions through intuitive sketch control. The proposed framework begins with a…

---

### [Beyond Plausible Motion: Interaction-Feedback Optimization for Scene-Aware Human Motion Generation](https://arxiv.org/abs/2612.23561v1)

- **arXiv**: `2612.23561v1`  |  **提交日期**: 2026-12-15
- **作者**: Haohan Zhang, Xingyu Dai, Chenghao Xu, Yukuan Min, Xu Yang, Cheng Deng

Human-scene interaction (HSI) synthesis aims to generate natural human motion that accomplishes intended actions while respecting scene geometry. However, motions that resemble reference trajectories may still miss target surfaces, intersect surrounding objects, or accumulate errors during long-term generation. We propose SceneIFO, a scene-aware continuous motion generation framework that learns from the interaction outcomes of its own trajectories. SceneIFO combines a masked autoregressive motion prior with conditional diffusion and residual scene control to relate general motion dynamics to…

---

## 📅 2026-12-15

### [Target-Sensitive Interpersonal Animation Generation](https://arxiv.org/abs/2612.22384v1)

- **arXiv**: `2612.22384v1`  |  **提交日期**: 2026-12-14
- **作者**: Sinan Sonlu, Uğur Güdükbay

Expressing personality is crucial in human animation to achieve realism and enhance communication. We focus on interpersonal animations depicting target-sensitive actions, such as handshakes, to build a data-driven model for personality-based dyadic motion synthesis. However, since datasets with personality annotations are rare, we first introduce personality labels to a subset of animations from well-known datasets with high style variance. To this end, we conduct a user study in which participants rate the animation samples based on their perceived personality. We define a set of motion…

---

### [Neural Motion Path: A Path-Based Authoring System for Pre-Rendered Character Animation](https://arxiv.org/abs/2612.19929v1)

- **arXiv**: `2612.19929v1`  |  **提交日期**: 2026-12-12
- **作者**: Jiwon Yi, Yoonsang Lee

Authoring high-quality character animation is essential in multimedia production, especially for pre-rendered formats such as films and TV series. These workflows are often iterative, requiring frequent adjustments and immediate visual feedback, and typically involve editing existing motion, such as mocap data. We present Neural Motion Path (NMP), a deep learning-based system designed to support this authoring process by enabling full-body motion editing through joint-level motion path manipulation. While joint rotations are essential for expressive human motion, explicitly specifying them…

---

## 📅 2026-12-11

### [HandsInMotion: Anatomy-Guided Diffusion for Text- and Body-Conditioned 3D Hand Motion Synthesis](https://arxiv.org/abs/2612.16585v1)

- **arXiv**: `2612.16585v1`  |  **提交日期**: 2026-12-10
- **作者**: Omar Ikne, Hazem Wannous, Benjamin Allaert

Synthesizing expressive and anatomically plausible hand motion from natural language remains challenging due to limited hand-centric motion data and the lack of anatomical priors in generative models. We present HandsInMotion, a motion capture dataset for text- and body-conditioned bimanual gesture synthesis, comprising 6,610 sequences from 30 subjects captured at 120 Hz across 84 everyday gestures. It provides whole-body context, sequence-level descriptions, and fine-grained frame-level annotations of finger articulation and hand configuration. Building on this resource, we introduce an…

---

## 📅 2026-12-10

### [Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast](https://arxiv.org/abs/2612.15464v1)

- **arXiv**: `2612.15464v1`  |  **提交日期**: 2026-12-09
- **作者**: Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar et al.

Character image animation aims to animate a character in a still image using the motion from a reference video, and existing methods are designed to reproduce this motion faithfully. However, creators often need to modify specific motion attributes in real-world videos, such as the direction of movement or the pose of a limb, while preserving the rest of the motion. We present EditAnimate, a method that follows the reference video while making edits specified by a text instruction. We find that naively fine-tuning video generative models on pairs of videos with and without the requested edits…

---

## 📅 2026-12-08

### [Pair2Scene: Training-Free Composition of Diffusion Priors for Multi-Person Motion Synthesis](https://arxiv.org/abs/2612.08901v1)

- **arXiv**: `2612.08901v1`  |  **提交日期**: 2026-12-05
- **作者**: Hyunsoo Lee, Jonghyun Choi

Generating coordinated multi-person motion is challenging since data are scarce and each person may interact with several partners. A pretrained two-person motion diffusion model provides a strong coupled prior, but applying it independently across interaction pairs yields incompatible motions for shared people. We introduce Pair2Scene, a training-free framework for multi-person motion synthesis from pairwise interaction descriptions. Our method combines each person's motion predictions across interacting pairs and then re-evaluates each pair with the same model using the combined motions and…

---

## 📅 2026-12-07

### [MotionEVA: Real-Time Streaming Text-to-Motion Synthesis with Empirical Variational Autoencoders](https://arxiv.org/abs/2612.07664v1)

- **arXiv**: `2612.07664v1`  |  **提交日期**: 2026-12-04
- **作者**: Riku Takahashi, Ryugo Morita, Stanislav Frolov, Brian Bernhard Moser, Ko Watanabe, Andreas Dengel et al.

Text-driven streaming motion synthesis aims to generate motion sequentially in response to text prompts that arrive over time. Recent autoregressive diffusion models have shown their impressive capability of producing high-quality motion sequences; however, the iterative denoising process incurs substantial latency, limiting their use in real-time applications. In this paper, we propose MotionEVA, a streaming-native text-to-motion synthesis approach. We introduce a specialized architecture for interactive streaming generation, built on the Empirical Variational Autoencoder. Moreover, to…

---

## 📅 2026-12-04

### [ENACT: Single-Image Human-Scene Interaction Motion from Language via Foundation-Model Orchestration](https://arxiv.org/abs/2612.02234v2)

- **arXiv**: `2612.02234v2`  |  **提交日期**: 2026-12-01
- **作者**: Sreehari Rajan, Kunal Bhosikar, Charu Sharma, Nikos Athanasiou

Given a single image of a room and a text prompt, producing a 3D motion sequence of a virtual person performing the described action is out of reach for existing methods. Scene-conditioned methods need hours of paired (scene, motion, language) capture. Zero-shot methods need a pre-scanned 3D scene. Image-based methods produce only static poses. We propose a training-free pipeline that synthesizes scene-aware human-scene interaction (HSI) motion from a single RGB image and a free-form text prompt, with no HSI-specific training and no pre-scanned 3D scene. The key observation is that every…

---

## 📅 2026-12-02

### [ENACT: Single-Image Human-Scene Interaction Motion from Language via Foundation-Model Orchestration](https://arxiv.org/abs/2612.02234v1)

- **arXiv**: `2612.02234v1`  |  **提交日期**: 2026-12-01
- **作者**: Sreehari Rajan, Kunal Bhosikar, Charu Sharma, Nikos Athanasiou

Given a single image of a room and a text prompt, producing a 3D motion sequence of a virtual person performing the described action is out of reach for existing methods. Scene-conditioned methods need hours of paired (scene, motion, language) capture. Zero-shot methods need a pre-scanned 3D scene. Image-based methods produce only static poses. We propose a training-free pipeline that synthesizes scene-aware human-scene interaction (HSI) motion from a single RGB image and a free-form text prompt, with no HSI-specific training and no pre-scanned 3D scene. The key observation is that every…

---

### [Reinforcement Learning for Diverse Motion Tracking in Musculoskeletal Simulation with Biased Sampling](https://arxiv.org/abs/2612.01350v1)

- **arXiv**: `2612.01350v1`  |  **提交日期**: 2026-12-01
- **作者**: Kelvin Toonen, Jiaen Wu, Zhaoming Xie, Shengling Shi

Musculoskeletal simulation is an important tool that gives insights into the kinematics, kinetics and most importantly joint loads for human motion. Recent approaches have focused on training controllers using reinforcement learning to track a given reference trajectory under the guidance of a physics model. However, many methods struggle to track diverse motions with a single controller. To overcome this issue, other works utilize complex architectures and an abundant observation space, resulting in extensive training and a high amount of design complexity. This work investigates whether a…

---

### [3D Manipulation Sketches Make Robot Data Generation Controllable](https://arxiv.org/abs/2612.01057v1)

- **arXiv**: `2612.01057v1`  |  **提交日期**: 2026-12-01
- **作者**: Yangtao Chen, Chuan Mao, Zijun Pan, Hongyu Duan, Ziheng Xi, Sipeng Zheng et al.

Robot learning relies on demonstrations that are costly to collect through teleoperation and difficult to synthesize for dexterous manipulation. Generated human videos offer an alternative, but controlling interactions and recovering executable robot actions remain challenging. We introduce Sketch, a robot demonstration synthesis framework built around lightweight, editable 3D manipulation sketches. Each sketch combines coarse object proxies made of a few planar faces with a moving sphere representing intended hand motion. Its rendering guides video generation, while the retained object…

---

## 📅 2026-12-01

### [HumanBridge: Bridging Dissimilar Human Motions with Contact Planning](https://arxiv.org/abs/2611.39566v1)

- **arXiv**: `2611.39566v1`  |  **提交日期**: 2026-11-29
- **作者**: Fa-Ting Hong, Xiangjun Tang, Peter Wonka

Connecting two existing motions is a fundamental operation in character animation. Both clips must be played back unchanged, yet they usually come from different motions and disagree in pose, velocity, and gait phase, so no ground-truth transition exists. Inertialization keeps the boundaries smooth, but it only blends the offset between the clips, so the feet slide and sink into the floor. In-betweening and motion diffusion methods instead synthesize new motion, but they produce visible jumps at the boundaries. To address both problems, we introduce HumanBridge, a diffusion-based framework…

---

## 📅 2026-11-26

### [ContextHands: Completing Hand Motion with Learned Context and Joint-Specific Body Kinematics](https://arxiv.org/abs/2611.34027v1)

- **arXiv**: `2611.34027v1`  |  **提交日期**: 2026-11-25
- **作者**: Taewoo Kim, Seunghun Koh, Hyosup Shin, Sungho Jo

Detailed hand motion contributes to the realism and expressiveness of generated human motion. Completing these details from body motion and language requires connecting the context of an action to the articulation of the hands. We introduce ContextHands, which completes hand motion from an observed body sequence and text descriptions assigned to hands and time intervals. Our approach learns probabilistic hand features from the descriptions and body motion, using auxiliary hand prediction to connect these features to hand articulation. A body encoder preserves joint and body-part features…

---

## 📅 2026-11-25

### [MESSI: Multi-Expert Soccer Skill Integration for Physics-Based Character Control](https://arxiv.org/abs/2611.33011v1)

- **arXiv**: `2611.33011v1`  |  **提交日期**: 2026-11-24
- **作者**: Xiaogang Peng, Jiaqi Zou, Lei Zhong, Sirui Xu, Huaizu Jiang

Physics-based soccer characters must perform diverse motor skills and transition smoothly between them, such as dribbling into a shot. However, skills that perform well in isolation may fail when executed sequentially, as preceding behaviors can leave the character and ball in unfamiliar states. We present MESSI (Multi-Expert Soccer Skill Integration), a framework that enables multiple soccer skill transitions through shared adaptation while preserving the original skill policy outside transitions. MESSI first trains eight task-competent experts using motion priors and task rewards, then…

---

### [RoMo Hands: A Large Scale Richly Organized Text to Hand Motion Dataset](https://arxiv.org/abs/2611.31766v1)

- **arXiv**: `2611.31766v1`  |  **提交日期**: 2026-11-24
- **作者**: Yizhak Ben-Shabat, Jiahao Zhang, Joseph Liu, Seonghyeon Moon, Young-Yoon Lee, Haomiao Jiang et al.

While text-driven body motion generation has matured, pure-hand synthesis remains bottlenecked by data. Existing datasets often treat hands as rigid end-effectors, lack fine-grained captions, or are too limited in scale to support robust generalization. We introduce RoMo Hands, an in-the-wild, text-paired dataset of ~542K sequences (884 hours, 95.5M frames at 30 fps) which is an order of magnitude larger than prior work. To ensure high-quality supervision, a stringent dexterity filter discards low-articulation sequences, focusing the distribution on complex bimanual movement. Each clip is…

---

## 📅 2026-11-24

### [Tri-DNO: Trilateral Diffusion Noise Optimization for 3D Human Object Interaction](https://arxiv.org/abs/2611.30607v1)

- **arXiv**: `2611.30607v1`  |  **提交日期**: 2026-11-23
- **作者**: Paul Hinzer, Niklas Gard, Anna Hilsmann, Peter Eisert

Generating realistic 3D human object interactions (HOI) is essential for applications, such as augmented or virtual reality (AR/VR) or character animation of interactive entertainment. A particular challenge lies in the faithful generation of hand grasps in human object interaction scenes, where even minor geometric inconsistencies, such as insufficient contact or interpenetration, can significantly compromise realism. While diffusion-based generative models have shown promising results in HOI synthesis, ensuring physically plausible hand-object interactions remains challenging. We present…

---

## 📅 2026-11-23

### [Synthesizing Expressive Human-Object Interactions via Test-time Latent Adaptation](https://arxiv.org/abs/2611.27603v1)

- **arXiv**: `2611.27603v1`  |  **提交日期**: 2026-11-20
- **作者**: Zijing Wu, Yiping Li, ZhiPeng Yu, Yuzhou Zheng, Ziyazhuo Wang, Binghui Zuo et al.

When interacting with objects of unknown physical properties, humans sometimes probe, over-exert, stagger, and adjust through iterative adaptation instead of succeeding immediately. We argue that this process is an expressive but largely overlooked aspect of human-object interaction in motion synthesis. Both kinematic data-driven methods and physics-based controllers tend to produce flawlessly executed motions: the former lack sufficient data for learning fine-grained adaptation, while the latter use reinforcement learning (RL) and privileged object dynamics to learn robust, deterministic…

---

## 📅 2026-11-20

### [A Tutorial on Complementarity-Based Contact Models for Robotics](https://arxiv.org/abs/2611.26600v1)

- **arXiv**: `2611.26600v1`  |  **提交日期**: 2026-11-19
- **作者**: Onur Beker, A. René Geist, Michael Posa, Marc Toussaint, Justin Carpentier, Georg Martius

Simulating rigid-body dynamics with contact is fundamental to robotics, from motion synthesis and control to mechanism design. Many widely used simulators rely on cone complementarity formulations, whose physical assumptions and numerical solution require substantial background. While excellent surveys, monographs, and course notes exist, they mostly address computational mechanics or computer graphics or document a single simulator. To the best of our knowledge, a self-contained pedagogical treatment for robotics, bringing these formulations and their solvers together with complete…

---

### [CoRelate: Coordinated Human-Object Motion Synthesis through Interaction Relations](https://arxiv.org/abs/2611.25166v1)

- **arXiv**: `2611.25166v1`  |  **提交日期**: 2026-11-18
- **作者**: Zhiwen Qiu, Daisy Lin, Diyu Zhou, Jialin Wu, Rosita Ji, Saleh Kalantari

Human-object motion synthesis requires coordinated human participation as objects move toward specified goals. However, reaching object targets does not ensure that contact is established and maintained, while adjustments that improve contact may interfere with task completion. We introduce CoRelate, a diffusion framework that coordinates full-body human-object motion through explicit interaction relations and task feedback for rigid and articulated objects. We represent intended participation through hand-part relations that specify the participating hand, its part-relative reference…

---

## 📅 2026-11-19

### [Learning Martial Arts Motion Skills for Animating Opponents in VR Sparring Games](https://arxiv.org/abs/2611.23825v1)

- **arXiv**: `2611.23825v1`  |  **提交日期**: 2026-11-18
- **作者**: Jiqing Wen, Qixuan Shi, Robert LiKamWa, Pavan Turaga

Animating virtual opponents is an important yet challenging task in game development. In martial arts games, opponent motions must not only be physically plausible but also exhibit appropriate technique, timing, transitions, and target-directed intent. Traditional game animations often rely on handcrafted clips, state machine transitions, and procedural adjustments, which can be labor-intensive and may limit the behavioral diversity of non-player characters. This paper presents a martial arts motion skills learning framework for character animation in virtual sparring games. Inspired by Tang…

---

## 📅 2026-11-13

### [FlashMotion: Ultra-Fast Long-Term 3D Motion Generation](https://arxiv.org/abs/2611.13626v2)

- **arXiv**: `2611.13626v2`  |  **提交日期**: 2026-11-10
- **作者**: Kaixing Yang, Xulong Tang, Ronghui Li, Xiangyue Zhang, Ziqiao Peng, Mingshuang Luo et al.

3D human motion generation plays a crucial role in game development, extended reality (XR), digital humans, and embodied simulation. Beyond motion generation, practical pipelines include rigging, retargeting, and rendering, making ultra-fast long-term 3D motion generation without compromising quality valuable for real-time interactive applications. Despite promising progress, high-quality long-horizon motion generation under tight inference budgets remains challenging, owing to 2 coupled bottlenecks: (1) generative strategies that require many sampling steps for high-quality 3D motion…

---

## 📅 2026-11-11

### [FlashMotion: Ultra-Fast Long-Term 3D Motion Generation](https://arxiv.org/abs/2611.13626v1)

- **arXiv**: `2611.13626v1`  |  **提交日期**: 2026-11-10
- **作者**: Kaixing Yang, Xulong Tang, Ronghui Li, Xiangyue Zhang, Ziqiao Peng, Mingshuang Luo et al.

3D human motion generation plays a crucial role in game development, extended reality (XR), digital humans, and embodied simulation. Beyond motion generation, practical pipelines include rigging, retargeting, and rendering, making ultra-fast long-term 3D motion generation without compromising quality valuable for real-time interactive applications. Despite promising progress, high-quality long-horizon motion generation under tight inference budgets remains challenging, owing to 2 coupled bottlenecks: (1) generative strategies that require many sampling steps for high-quality 3D motion…

---

## 📅 2026-11-10

### [InfCoiL: Coordinated Planner-Controller Learning for Closed-Loop Physics-Based Human-Object Interaction](https://arxiv.org/abs/2611.11517v1)

- **arXiv**: `2611.11517v1`  |  **提交日期**: 2026-11-08
- **作者**: Yude Zou, Yifei Yao, Yiwei Hao, Hanqing Wang, Xing Gao

Text- and goal-conditioned human-object interaction (HOI) provides an intuitive interface for specifying high-level intents in physics-based character animation. Mapping such intents to physically plausible, contact-rich behaviors naturally calls for a generative planner and a physics-based controller, yet existing planner-controller systems either execute plans open-loop or close the loop while keeping the planner fixed, so execution feedback never reshapes what is planned. We present InfCoiL, a closed-loop framework for physics-based HOI from coordinated planner-controller learning. InfCoiL…

---

## 📅 2026-11-05

### [Semantic Residual Vector Quantization for Sign Language Generation](https://arxiv.org/abs/2611.06781v1)

- **arXiv**: `2611.06781v1`  |  **提交日期**: 2026-11-04
- **作者**: Chang Liu, Ke Han, Niccolò Biondi, Gloria Isotton, Elisa Ricci, Davide Talon et al.

Sign language generation (SLG) maps written sentences into signing motion while preserving both lexical content and fine-grained articulation. This requires a model to decide what signs should be expressed and to realize them through precise handshape, trajectory, facial expression and body coordination. Existing pose-based systems and reconstruction-only motion tokenizers often entangle these two decisions, leaving the generator without an explicit text-aligned intermediate target for what to sign before refining how to sign it. To address this issue, we introduce Semantic Residual Vector…

---

## 📅 2026-10-30

### [StepControl: Long-Horizon Human Motion Generation from Foot-Contact Schedules](https://arxiv.org/abs/2610.38153v1)

- **arXiv**: `2610.38153v1`  |  **提交日期**: 2026-10-28
- **作者**: Hojun Jang, Jinseok Bae, Donggeun Lim, Taesun Kim, Seungbin Jeong, Younghwan Lee et al.

Controllable human motion generation has largely focused on specifying what action should occur or where the body should move. We study a complementary question: can full-body motion be controlled by specifying only when each foot contacts the ground? We introduce StepControl, an autoregressive diffusion model conditioned on a future binary left/right foot-contact schedule, without requiring target root and body poses, or semantic prompts. StepControl represents contact as explicit temporal events and injects them through dedicated cross-attention with classifier-free guidance. We further…

---

## 📅 2026-10-23

### [PiHand: Latent Hand-Object Interaction Priors for Physics-Based Policy Learning](https://arxiv.org/abs/2610.31299v1)

- **arXiv**: `2610.31299v1`  |  **提交日期**: 2026-10-22
- **作者**: Niklas Berndt, Xianghui Xie, Enes Duran, Yixiao Wang, Gerard Pons-Moll

Synthesizing physically grounded dexterous hand-object interactions is important for VR/AR, gaming, and robotics, yet remains challenging because subtle contact dynamics, diverse object geometries, and target trajectories must be jointly respected while maintaining natural grasps. Existing methods either track mocap trajectories with limited transfer to novel objects, or rely on hand-only generative priors that fail to capture coupled hand-object motion, sacrificing contact fidelity and sample efficiency. To tackle these challenges, we introduce PiHand, a Physically grounded Interaction-aware…

---

## 📅 2026-10-22

### [RLMuscle: Muscle-Driven Character Animation via Reinforcement Learning](https://arxiv.org/abs/2610.30033v1)

- **arXiv**: `2610.30033v1`  |  **提交日期**: 2026-10-21
- **作者**: Chunlei Li, Siyuan Yu, Yang Gao, Shuai Li, Peng Yu, Aimin Hao et al.

Body deformation caused by muscle contraction plays a vital role in the visual realism of character animation, yet in most 3D animation pipelines artists have to manually specify muscle activations, which is time-consuming and gives no guarantee of physical realism. To address this, we propose a new method in which a reinforcement learning (RL) controller discovers per-muscle activations that track reference motions without manual tuning. Existing RL muscle controllers stop at 1D muscles; we go one step further, keeping the 1D model inside the RL control loop as a fast surrogate, and using a…

---

## 📅 2026-10-20

### [MOMO: Human Motion from Moving Sounds](https://arxiv.org/abs/2610.24522v1)

- **arXiv**: `2610.24522v1`  |  **提交日期**: 2026-10-17
- **作者**: Deli Cai, Shuyang Xu, Zhiyang Dou, Zitong Lan, Mingmin Zhao, Changxing Ding et al.

Human responses to sound depend not only on its semantic content, but also on the evolving spatial relationship between source and listener, conveyed through spatial audio and its temporal dynamics. Modeling human reactions to such dynamic spatial audio is important for character animation, human behavior analysis, and robotics. As of yet, existing audio-driven motion generation methods primarily focus on non-spatial or static acoustic conditions, leaving this important problem largely underexplored. To bridge this gap, we formulate the novel task of dynamic spatial-audio-driven human motion…

---

## 📅 2026-10-12

### [ELMA: Benchmarking Anaphoric Compositions for Long-Term Text-to-Motion Generation](https://arxiv.org/abs/2610.13549v1)

- **arXiv**: `2610.13549v1`  |  **提交日期**: 2026-10-09
- **作者**: Shun Kato, Dixin Yang, Kotaro Amaya, Yuiga Wada, Kazumi Fukuda, Takashi Shibuya et al.

Text-guided long-term human motion generation is essential for applications such as continuously operating digital avatars. Despite recent progress on short clips, existing models struggle with multi-segment instructions that involve anaphora, where constraints established in earlier segments must be preserved over time. In this paper, we introduce a novel task of long-term motion generation from such anaphoric compositions. To mitigate this, we present ELMA, an episodic long-term motion dataset with dense segment-level annotations that preserve cross-segment dependencies. Built via a fully…

---

### [Sonic-AMG: Streaming Human Motion Generation from Spatial Audio](https://arxiv.org/abs/2610.13300v1)

- **arXiv**: `2610.13300v1`  |  **提交日期**: 2026-10-09
- **作者**: Jingcheng Ni, Zekun Li, Zhiyang Dou, Xiaoyan Cong, Ziyao Zeng, Hongyang Du et al.

Modeling human reactions to spatial audio requires understanding both what is heard and where it comes from. Prior work generates motion offline from complete acoustic and spatial input sequences. Humans, however, react to sounds without knowing what they will hear next. We present Sonic-AMG, to our knowledge the first framework for streaming human motion generation from spatial audio. The model encodes acoustic content and body-relative source geometry as separate tokens. Conditioned on these tokens, a causal transformer with a flow head generates continuous motion latents, from which a…

---

## 📅 2026-10-09

### [MAMHOI: Factorizing Scene-Aware Human-Object Interaction through Affordances](https://arxiv.org/abs/2610.12416v1)

- **arXiv**: `2610.12416v1`  |  **提交日期**: 2026-10-08
- **作者**: Mingyuan Lei, Yoonchang Sung, Tat-Jen Cham

Generating realistic human-object interactions (HOI) in complex 3D scenes requires two complementary capabilities: reasoning about interaction feasibility in the environment and synthesizing realistic human-object motion. However, supervision for these capabilities is rarely available jointly at scale. Human-scene datasets provide rich information about environment-aware motion, while human-object datasets capture detailed interaction dynamics, yet paired human-object-scene data remain scarce. We present MAMHOI, an affordance-mediated factorization for scene-aware human-object interaction…

---

### [Controllable Exaggeration for Generative Motion Models via Training-Time Adaptation and Inference-Time Guidance](https://arxiv.org/abs/2610.12316v1)

- **arXiv**: `2610.12316v1`  |  **提交日期**: 2026-10-08
- **作者**: Amirhossein Zamani, Arianna Rampini, Bruno Roy

Recent motion generative models have demonstrated strong capabilities in synthesizing physically plausible character motion, but often overlook established animation principles used by professional animators to ground and design their animation work. Understanding and incorporating these principles into motion generative pipelines is essential for producing motions that serve not only physically grounded applications but also the needs of the character animation community. This enables the creation of characters that not only move in physically plausible ways but also feel alive, expressive,…

---

### [Stop My Dancing! Understanding, Detecting and Attributing Motion-Aware Deepfake Videos](https://arxiv.org/abs/2610.11496v1)

- **arXiv**: `2610.11496v1`  |  **提交日期**: 2026-10-08
- **作者**: Fazhong Liu, Yan Meng, Tian Dong, Guoxing Chen, Haojin Zhu

Pose-guided diffusion models can now synthesize entire human figures in motion, spawning a new class of deepfakes: Motion Aware Deepfake (MAD) that have already reached hundreds of millions of viewers. To better understand this emerging threat, we construct the first MAD-specific benchmark and measurement framework, containing over 1.5 million frames that mix 1,363 real and 30,122 synthetic videos from six controllable generators, with realistic perturbations and open-world evaluation splits. Then, we dissect MAD and discover that, despite their global coherence, these videos betray faint yet…

---

### [TKCAM: Text and Keyframe to Camera Trajectory Generation](https://arxiv.org/abs/2610.11105v1)

- **arXiv**: `2610.11105v1`  |  **提交日期**: 2026-10-08
- **作者**: Haozhe Yang, Zhiyang Dou, Zekai Gu, Cheng Lin, Wenping Wang, Yuan Liu et al.

Generating high-quality and controllable camera motion is essential for AI-assisted cinematography, video synthesis, and 3D scene understanding. We introduce TKCAM, a Text- and Keyframe-conditioned CAMera-motion synthesis framework based on generative masked modeling. We represent camera dynamics using a 12-dimensional kinematic feature comprising position, velocity, and a continuous rotation representation and discretize them into hierarchical motion tokens via a Residual Vector Quantizer (RVQ). A two-stage masked transformer architecture then learns to reconstruct and refine these tokens,…

---

## 📅 2026-10-07

### [How Does Geometry Enter Generated Motion?](https://arxiv.org/abs/2610.05135v1)

- **arXiv**: `2610.05135v1`  |  **提交日期**: 2026-10-04
- **作者**: Weihan Li, Junhao Wu, Yuhan Song, Xiaofeng Lin, Xinlei Chen

Under a fixed physical law, the visible geometry of a scene determines how motion must change. We ask how video generators realize this relationship. We fix the law and the initial state and change only the geometry drawn in the first frame, within matched families of tracks and deflectors, and compare each generated trajectory with the simulator prediction for that geometry. Paired interventions change one thing at a time: a local bump, the height of a barrier, the words of the prompt, the length of the clip. Across nine image-to-video models, geometry is preserved and shapes the motion: the…

---

## 📅 2026-10-05

### [Parasitic Co-Denoising: Unlocking 3D Human Motion Generation in a Frozen Video Diffusion Model](https://arxiv.org/abs/2610.03047v1)

- **arXiv**: `2610.03047v1`  |  **提交日期**: 2026-10-02
- **作者**: Yunjiao Zhou, Junlang Qian, Lihua Xie, Jianfei Yang

Despite never being supervised on explicit 3D motion, large-scale text-to-video diffusion models synthesize realistic human motion in their generated videos. We ask whether this implicit knowledge can be turned into explicit 3D motion generation, without training a separate motion model. Probing a frozen Wan2.1 reveals that a recoverable motion signal is present in its intermediate states across the entire denoising schedule, not confined to the clean output. Motivated by this, we introduce parasitic co-denoising, a paradigm in which motion is decoded from the host model along its denoising…

---

### [Rethinking Fixed Temporal Grids: Frequency-Disentangled Motion Generation](https://arxiv.org/abs/2610.03012v1)

- **arXiv**: `2610.03012v1`  |  **提交日期**: 2026-10-02
- **作者**: Yunjiao Zhou, Junlang Qian, Gen Li, Xinying Guo, Lihua Xie, Jianfei Yang

Most human motion generation methods encode motion as tokens on a uniform temporal grid, where every token spans the same fixed time window. Human motion, however, is temporally heterogeneous: slowly evolving global trajectories coexist with rapid transient events such as foot contacts and joint impulses. Forcing such multi-scale dynamics onto tokens of identical temporal resolution entangles motion frequencies, leaving slow regions redundant while smoothing out the rapid details that distinguish realistic motion. We propose \textbf{FreqMo}, a scale-adaptive motion representation that…

---

## 📅 2026-09-30

### [Length-varying Neural Motion Stitching via Cluster Transition Graph](https://arxiv.org/abs/2609.37167v1)

- **arXiv**: `2609.37167v1`  |  **提交日期**: 2026-09-29
- **作者**: Haemin Kim, Junghyun Nam, Seokhyeon Hong, Vanessa Tan, Junyong Noh

Motion stitching aims to create new character animations by seamlessly combining existing motion sequences. Existing approaches often require manual selection of transition range or assume fixed transition length, restricting the types of motions that can be connected. To broaden the diversity of motions that can be synthesized, it is essential to generate transitions of varying lengths, allowing the character sufficient time to adapt its pose when the input motions differ significantly. To this end, we propose a length-varying neural motion stitching method based on a cluster transition…

---

## 📅 2026-09-29

### [MotionSpaceFlow: Representation-Aware Flow Matching in Direct Motion Space](https://arxiv.org/abs/2609.34190v1)

- **arXiv**: `2609.34190v1`  |  **提交日期**: 2026-09-28
- **作者**: Qing Yu, Kent Fujiwara

Recent advances in diffusion and flow models have substantially improved text-driven human motion generation. Yet most methods generate in low-dimensional, temporally downsampled latent spaces learned primarily for reconstruction, a bottleneck that can limit generation quality and preclude direct manipulation of individual frames and joints. We introduce MotionSpaceFlow (MSFlow), a representation-aware flow-matching framework that predicts clean motion directly in continuous motion space without a learned encoder or decoder. To account for the anisotropic structure of direct motion…

---

## 📅 2026-09-16

### [ConGraspXL: Controllable Constraint-Conditioned Dexterous Grasping Motion Synthesis](https://arxiv.org/abs/2609.16319v1)

- **arXiv**: `2609.16319v1`  |  **提交日期**: 2026-09-14
- **作者**: Hui Zhang, Mirko Meboldt, Jie Song

Dexterous grasping is usually conducted for specific tasks, leading to heterogeneous constraints such as specific approach directions, desired contact regions, specified wrist trajectories, and functional hand poses. Our previous work, GraspXL, achieves scalable grasping motion synthesis for diverse objects and hand morphologies, while lacking controllability for synthesis under such various task-driven constraints. In this paper, we propose ConGraspXL, which extends GraspXL with controllable constraint-conditioned grasp motion synthesis that accommodates diverse task-driven constraints and…

---

### [Assistance Torque Estimation via Dynamics-Aware Optimization for Lower-Limb Exoskeleton in Complex Environments](https://arxiv.org/abs/2609.15352v1)

- **arXiv**: `2609.15352v1`  |  **提交日期**: 2026-09-14
- **作者**: Xiao-Yin Liu, Guotao Li, Weiqun Wang, Zeng-Guang Hou

Ground-truth human joint torque estimation relies on motion capture systems, which suffer from limited outdoor usability and significant deployment expenses. Furthermore, direct scaling of ground-truth joint torques to obtain motor torque commands is not necessarily the optimal strategy. To address the aforementioned limitations, inspired by the human motion generation process, this paper proposes a novel assistance torque estimation method based on the dynamic model. From an optimization perspective, the proposed method directly generates motor-assist torque and lowers the cost of data…

---

### [MoVT: Video-Augmented Motion Tokenizer for Text-to-Motion Generation](https://arxiv.org/abs/2609.14965v1)

- **arXiv**: `2609.14965v1`  |  **提交日期**: 2026-09-14
- **作者**: Beibei Jing, Tianle Guo, Youjia Zhang, Zikai Song, Yawei Luo, Junqing Yu et al.

Text-driven 3D human motion generation models face significant challenges in responding to diverse and unconstrained textual prompts, primarily due to the limited availability of 3D motion training data. To address this, we introduce MoVT, a novel framework that effectively leverages the extensive range of human action videos to enhance text-to-motion generation. At the core of our approach is the cross-modal augmented motion tokenizer, which projects discrete 3D motion tokens into the 2D domain. This projection allows us to enrich the motion codebook with complex, real-world motion patterns…

---

## 📅 2026-09-10

### [InstantMimic: A High Performance System for Learning Physics-based Skills in Seconds](https://arxiv.org/abs/2609.09821v1)

- **arXiv**: `2609.09821v1`  |  **提交日期**: 2026-09-09
- **作者**: Ikjun Choi, Geonho Leem, Jungdam Won

Physics-based character control is a long-standing challenge in computer graphics and robotics, requiring policies that satisfy complex dynamics while producing realistic motion. Recent Deep RL approaches, particularly imitation learning methods such as DeepMimic, have had broad impact beyond animation, influencing robotics by enabling agile and expressive behaviors. While these approaches achieve impressive results, they remain computationally inefficient to train in practice. Despite GPU-accelerated simulation, we find that end-to-end pipelines often underutilize hardware due to overheads…

---

## 📅 2026-09-09

### [Flexible Motion Generation from Language and Style References](https://arxiv.org/abs/2609.08032v1)

- **arXiv**: `2609.08032v1`  |  **提交日期**: 2026-09-07
- **作者**: Kai Weixian Lan, Bodie Criswell, Briana Fedkiw, Zhan Zhang, Joseph Teran, Daniel Holden

We introduce FlexMoGen, a novel framework for flexible human motion synthesis conditioned on both natural language descriptions and motion style references. Text prompts are effective at defining semantic content, but they are often limited in capturing fine-grained style details such as timing, limb articulation, and expressive dynamics. A style example clip supplements the text by conveying these nuanced motion characteristics directly, enabling the model to preserve high-level intent while reproducing the desired stylistic traits. Given a text prompt and a style example clip, FlexMoGen…

---

## 📅 2026-09-02

### [Inverse Rig Optimization from Line Drawings](https://arxiv.org/abs/2609.00732v1)

- **arXiv**: `2609.00732v1`  |  **提交日期**: 2026-09-01
- **作者**: Zihao Zhu, Yuki Koyama

Stylized 3D character animation is largely hand-authored, with animators authoring rig parameters one keyframe at a time to find the best pose. Because stylized work reads chiefly through contour lines, drawing contours in the camera view is the most direct and precise way to express artistic intent. This mismatch between the rig controls and the artist's goal forces a laborious trial-and-error workflow, with animators repeatedly manipulating rig controls against the rendered view to match the desired contour. To address this, we propose a method that recovers rig parameters from screen-space…

---

## 📅 2026-08-31

### [RASA: Disentangled Spatial-Motional Priors for Cross-Identity Character Animation](https://arxiv.org/abs/2608.28219v1)

- **arXiv**: `2608.28219v1`  |  **提交日期**: 2026-08-28
- **作者**: Zhen Xiao, Zhen Shen, Zhaofan Qiu, Ting Yao, Xueliang Liu, Tao Mei

Cross-identity character animation aims to drive a target identity from a reference image to follow the motion of a source character from a driving video. The core challenge lies in the inherent entanglement of two capabilities: cross-identity spatial mapping (aligning position, scale, and skeletal proportions) and motion control (refining joint articulation, volumetric consistency, and view coherence). We introduce Reference-Aware Structural Alignment (RASA), a framework that disentangles spatial mapping from motion control by injecting structured priors into a Diffusion Transformer (DiT).…

---

## 📅 2026-08-25

### [Spatiotemporally Decoupled Autoregressive Diffusion Model for Human Motion Generation](https://arxiv.org/abs/2608.23279v1)

- **arXiv**: `2608.23279v1`  |  **提交日期**: 2026-08-24
- **作者**: Chengqun Yang, Liang Xu, Yanping Li, Fulong Liu, Jingnan Gao, Weili Zeng et al.

Text-driven human motion synthesis has made substantial development with two core modules of motion representation and generative architecture. For representation, Vector Quantization (VQ)-based methods compress motion data into discrete tokens while latent-based models operate directly in continuous space. However, both of these representations exhibit significant limitations. VQ-based methods suffer from inherent information loss, which compromises the quality, diversity, and generalization of generated motions, while continuous representation on holistic whole-body motion hinders…

---

### [Progressively Learning Heterogeneous Skills in a Unified Latent Space](https://arxiv.org/abs/2608.23258v1)

- **arXiv**: `2608.23258v1`  |  **提交日期**: 2026-08-24
- **作者**: Yue-Yi Zhang, Ming Gong, Linpu He, Wei-Shi Zheng, Zhilin Zhao

We propose HetSkills, a novel framework designed to progressively learn heterogeneous skills within a unified latent space for physics-based character control. The core idea is to treat this latent space as a shared executable interface, enabling seamless integration of skills learned from diverse data sources, supervision forms, and tasks. HetSkills begins by learning a tracking skill that establishes a strong foundation in motion control and creates a shared motion decoder, which can be reused across tasks without the need for retraining or separate controllers. To prevent the…

---

### [What is the effect of running-specific prostheses on long jumps? Optimization-based prediction and analysis using biomechanical models](https://arxiv.org/abs/2608.22507v1)

- **arXiv**: `2608.22507v1`  |  **提交日期**: 2026-08-23
- **作者**: Anna Lena Emonds, Johannes Funken, Wolfgang Potthast, Katja Mombaur

Long jumpers with below the knee amputation (BKA) that take off from their running-specific prosthesis (RSP) improved performances significantly over the last years. The long jump biomechanics differs compared to athletes without BKA and the question arises whether the spring-like properties of the RSP facilitate achieving long jumping distances. The aim of this work is to propose a long jump model for athletes with and without BKA, to evaluate it and to apply it for comparing long jump motions with and without RSP. We establish rigid multi-body system models of one athlete with and one…

---

### [EMPIRE: Explicit Manipulation Planning as a Learnable Intermediate Representation for Egocentric Hand-Motion Forecasting](https://arxiv.org/abs/2608.22449v1)

- **arXiv**: `2608.22449v1`  |  **提交日期**: 2026-08-23
- **作者**: Wen Wang, Ruibing Hou, Hong Chang, Shiguang Shan, Xilin Chen

Forecasting dexterous hand motions from egocentric observations is fundamental to intelligent interactive systems. Existing VLM-based methods typically map observations directly to future motions, overlooking the underlying manipulation process that governs hand-object interactions. Moreover, end-to-end optimization couples manipulation learning with motion synthesis, causing motion-generation gradients to interfere with the pre-learned manipulation-aware representations. To overcome these limitations, we propose EMPIRE, a two-stage framework that introduces Explicit Manipulation Planning as…

---

### [Emotion Intensity Matters: Generating Realistic Expressions in Virtual Humans with CVAEs](https://arxiv.org/abs/2608.21697v1)

- **arXiv**: `2608.21697v1`  |  **提交日期**: 2026-08-22
- **作者**: Vitor Miguel Xavier Peres, Lara Volpato, Gabriel Ferri Scnheider, Soraia Raupp Musse

Generating expressive facial behavior in virtual humans (VHs) remains a central challenge in affective computing and character animation. This paper presents a novel approach based on Conditional Variational Autoencoders (CVAEs), trained on real human facial expression data, to synthesize controllable emotional expressions at varying intensities. Using a dataset comprising six basic emotions represented at two intensity levels (low and high), we train a CVAE model to generate synthetic facial expression data while preserving semantic consistency with real human expressions. Despite the…

---

## 📅 2026-08-24

### [Natural Sit-to-Stand Motion Synthesis For Humanoids via Guided Assistance Curricula and Staged Rewards](https://arxiv.org/abs/2608.20823v1)

- **arXiv**: `2608.20823v1`  |  **提交日期**: 2026-08-21
- **作者**: Meet Pal Singh, Vyankatesh Ashtekar, Ashish Dutta

A humanoid has infinitely many ways to stand up from sitting while maintaining balance, making sit-to-stand (STS) a challenging control problem. We synthesise natural humanoid STS motion from scratch using reinforcement learning, without demonstrations or reference trajectories. A single Proximal Policy Optimisation policy learns smooth, human-like rising driven by three complementary components. (i) A coupled force/chair-height curriculum is used. A vertical pelvis-assist force aids early trajectory exploration and decays over training. Taller chairs are unlocked with decaying assisting…

---

## 📅 2026-08-21

### [Learning to Beat: Phenotype-Guided Latent Flow with Regional Motion Priors for Biventricular Motion Synthesis](https://arxiv.org/abs/2608.19738v1)

- **arXiv**: `2608.19738v1`  |  **提交日期**: 2026-08-20
- **作者**: Xuan Yang, Xiaohan Yuan, Hao Li, Lingyu Chen, Yanan Liu, Qingya Li et al.

Full-cycle biventricular geometry is essential for characterizing cardiac function. However, dense and temporally consistent 3D+t biventricular meshes are not routinely available, whereas end-diastolic (ED) anatomy can often be obtained reliably. We therefore investigate full-cycle biventricular motion synthesis from a single ED mesh. This task is challenging because cardiac deformation is spatially heterogeneous and phenotype dependent, while conventional global generative models often obscure localized motion patterns. In this study, we propose a region-specific and phenotype-adaptive…

---

## 📅 2026-08-20

### [Generalized Audio-Driven Synthesis of Precise Drummer Motion](https://arxiv.org/abs/2608.19055v1)

- **arXiv**: `2608.19055v1`  |  **提交日期**: 2026-08-19
- **作者**: Álvaro G. Iñesta, Mattia Ryffel, Amit H. Bermano, Robert W. Sumner, Martin Guay

Music-driven character animation enables and enhances transformative applications in entertainment and interactive education. However, synthesizing realistic drumming motion from audio remains challenging due to the inherent tension between high-acceleration dynamics and the need for extreme spatial-temporal precision. Existing approaches, often reliant on motion matching or MIDI input, struggle with generalizing to diverse real-world audio. Moreover, the field lacks standardized evaluation metrics capable of distinguishing precise drumming from noisy motion. In this paper, we introduce a…

---

## 📅 2026-08-07

### [Wan-Animate-2: Pushing the Application Boundaries of Character Animation](https://arxiv.org/abs/2608.06009v1)

- **arXiv**: `2608.06009v1`  |  **提交日期**: 2026-08-06
- **作者**: Guangyuan Wang, Li Hu, Dechao Meng, Zhongyi Zhang, Peng Zhang, Mingyang Huang et al.

Character image animation remains a foundational yet challenging task in computer vision. Existing approaches can be broadly categorized into three paradigms: methods based on explicit motion representations suffer from extraction errors and identity drift; methods based on implicit motion features lose fine-grained dynamics through compression; and in-context learning approaches avoid intermediate representations but incur prohibitive computational costs. Furthermore, all current systems are designed for offline synthesis, unable to meet the real-time requirements of interactive applications…

---

## 📅 2026-08-05

### [Tired Actor: Fatigue-Informed Character Control](https://arxiv.org/abs/2608.03528v1)

- **arXiv**: `2608.03528v1`  |  **提交日期**: 2026-08-04
- **作者**: Shengyuan Zhang, Xinpeng Liu, Muchun Niu, Yulong Chen, Lizhuang Ma, Yue Gao et al.

Replicating human behavior with physics simulation has been a long-expected goal in character animation. Existing efforts have achieved impressive performance in imitating a wide span of general motions. However, most existing efforts could still suffer from unnatural movements due to the lack of biomechanical and physiological priors. Given this, we project our sights to advances in behavioral energetics, which demonstrate how energy use shapes human movements. In contrast, current character controllers typically assume the character is equipped with infinite energy over time. Inspired by…

---

## 📅 2026-08-04

### [FineMoLA: Towards Fine-Grained Motion-Language Alignment from Clip-Level Supervision](https://arxiv.org/abs/2608.01392v1)

- **arXiv**: `2608.01392v1`  |  **提交日期**: 2026-08-02
- **作者**: Tongyan Wang, Zhengyuan Li, Muhan Lin, Shengyang Luo, Yifan Shen, Aniket Bera et al.

Text-conditioned human motion generation has made rapid progress with the emergence of large-scale motion--language datasets. However, even datasets with rich long-form descriptions typically provide supervision only at the clip level, without explicit temporal correspondence between motion frames and language. This limits fine-grained motion--text grounding and temporally precise generation. We propose FineMoLA, a weakly supervised framework that learns fine-grained frame--phrase correspondence directly from clip-level annotations. Our method first segments long-form descriptions into…

---

## 📅 2026-08-03

### [Interactive Generative Motion Editing via Scheduled Inpainting](https://arxiv.org/abs/2607.29133v1)

- **arXiv**: `2607.29133v1`  |  **提交日期**: 2026-07-31
- **作者**: Dhruv Agrawal, Dominik Borer, Luca Vögeli, Robert Sumner, Martin Guay, Jakob Buhmann

Motion editing is central to VFX and game development, where it is used extensively to modify and augment existing movements to conform to new environments or changes in artistic direction. While traditional motion editing can do small modifications, it cannot accommodate larger structural edits, resulting in visual warping artifacts that require authoring new motion. Conversely, recent advances in large-scale generative modeling have unlocked newfound capabilities for authoring entire movements by directly manipulating sparse spatial constraints. While impressive at creating new movements,…

---

## 📅 2026-07-31

### [Bunraku: Turning a Single Illustration into an Editable Live2D Character](https://arxiv.org/abs/2607.27348v1)

- **arXiv**: `2607.27348v1`  |  **提交日期**: 2026-07-29
- **作者**: Junhao Chen, Jingjia Mao, Dayong Li, Chenghai Li, Saining Zhang, Zhihao Li et al.

Live2D is the dominant 2D character-animation format for anime characters and virtual avatars, representing each character as a stack of RGBA layers driven by per-layer mesh deformation. Despite its wide use in virtual streaming, mobile games, and interactive characters, authoring a Live2D model still demands weeks of manual layer separation, occlusion completion, mesh placement, and keyframing, and no prior generative method produces such a structured asset end-to-end. We present the first system that, from a single illustration, generates all the structured information a Live2D runtime…

---

## 📅 2026-07-16

### [MultiAnimate: A Unified Framework for Controllable Multi-Character Animation](https://arxiv.org/abs/2607.13415v1)

- **arXiv**: `2607.13415v1`  |  **提交日期**: 2026-07-15
- **作者**: Zhongyi Zhang, Guangyuan Wang, Li Hu, Wenbo Zhou, Peng Zhang, Tianyi Wei et al.

Recent advances in generative models and technological innovations have significantly addressed the fundamental challenges of character image animation. However, existing approaches predominantly focus on character animation from a single reference image, substantially limiting their applicability in scenarios such as multiple character interaction animation. To fill this gap, this paper introduces MultiAnimate, a comprehensive framework that enables concurrent animation of multiple characters within a shared environment while preserving both identity consistency and spatial relationships.…

---

## 📅 2026-07-14

### [Automated Synthesis of Facial Mechanisms for Conversational Animatronic Robots](https://arxiv.org/abs/2607.11688v1)

- **arXiv**: `2607.11688v1`  |  **提交日期**: 2026-07-13
- **作者**: Zongzheng Zhang, Zi Lin, Jiawen Yang, Ziqiao Peng, Junyan Lao, Lin Cheng et al.

Animatronic faces are a central component of socially interactive robots, enabling rich nonverbal communication through facial articulation. However, state-of-the-art animatronic faces are typically tailored systems: each new facial geometry requires extensive manual mechanical redesign, making large-scale personalization prohibitively slow and costly. In this work, we pursue automated and scalable mechanical face synthesis, aiming to rapidly generate a physically realizable facial mechanism for a wide range of facial geometries. We introduce a parametric, linkage-driven mechanical face…

---

### [Neural Motion Blending Across Arbitrary Character Topologies](https://arxiv.org/abs/2607.10370v1)

- **arXiv**: `2607.10370v1`  |  **提交日期**: 2026-07-11
- **作者**: Luca Cazzola, Giulia Martinelli, Nicola Conci

Motion blending in character animation enables the synthesis of new motions by interpolating between existing examples. Current methods are typically restricted to fixed skeleton topologies, requiring identical or near-identical skeletal structures across characters. We present a novel framework for motion blending across heterogeneous skeletons. The proposed architecture combines a semantic encoder, which extracts per-frame latent representations of the motion state, with a diffusion-based decoder, which reconstructs character-specific motion conditioned on this latent code. At inference,…

---

## 📅 2026-07-08

### [SparseCtrl-HOI: Sparse Temporal Control for Human-Object Interaction Video Generation](https://arxiv.org/abs/2607.05994v1)

- **arXiv**: `2607.05994v1`  |  **提交日期**: 2026-07-07
- **作者**: Shenbo Xie, Mingrui Cai, Xu Yang, Yifei Liu, Changxing Ding

Human-Object Interaction (HOI) video generation aims to synthesize realistic videos of humans manipulating diverse objects, serving as a promising avenue for AI-driven live streaming e-commerce. A primary obstacle in this domain lies in the complexity of modeling fine-grained physical dynamics and the intricate spatial-temporal coordination between human hands and objects. Existing approaches to this problem typically rely on dense temporal guidance, e.g., frame-wise hand-object pose sequences, to strictly control the interaction process. However, such dense guidance incurs high annotation…

---

### [DeSeG: Decoupling Semantic Intent and Geometric Constraints for Physically Plausible Human-Scene Interaction](https://arxiv.org/abs/2607.05787v1)

- **arXiv**: `2607.05787v1`  |  **提交日期**: 2026-07-07
- **作者**: Jiakun Li, Zhe Li, Wenqiang Wu, Zheng Chang, Mingqi Gao, Jinyu Yang et al.

Synthesizing physically plausible human-scene interactions (HSI) remains a critical challenge in computer vision and the development of human avatars. Although recent generative models enable diverse motion synthesis, they suffer from an inductive bias referred to as semantic-geometric entanglement. Because spatial constraints often strongly correlate with specific actions in training data, monolithic models will learn the shortcut bias, aggressively overriding the semantic intent when faced with strict geometric cues. Furthermore, this entanglement exacerbates physical hallucinations, such…

---

## 📅 2026-07-03

### [Training-free Controllable Human Motion Generation under Heterogeneous Constraints](https://arxiv.org/abs/2607.01990v1)

- **arXiv**: `2607.01990v1`  |  **提交日期**: 2026-07-02
- **作者**: Xiaofei Hui, Bo Yan, Haoxuan Qu, Hossein Rahmani, Jun Liu

Training-free controllable motion generation has attracted growing interest for enabling flexible constraint enforcement without constraint-specific training. However, existing training-free methods require constraints to be continuous objective-based with differentiable losses, while many real-world requirements are criterion-based and provide only discontinuous, sparse, or even black-box feedback. In this paper, we propose Motion-Inference-as-Control (MIC), the first training-free motion generation framework that handles both continuous objective-based and criterion-based motion constraints…

---

## 📅 2026-07-02

### [PoseShield: Neural Collision Fields for Human Self-Collision Resolution](https://arxiv.org/abs/2606.29686v2)

- **arXiv**: `2606.29686v2`  |  **提交日期**: 2026-06-29
- **作者**: Zhengyuan Li, Zeyun Deng, Yifan Shen, Liangyan Gui, Miaolan Xie, Joseph Campbell et al.

Self-collision remains a persistent challenge in SMPL-based human pose estimation and motion generation. Under extreme articulations or stochastic motion synthesis, generated meshes frequently exhibit self-penetrations, leading to physically implausible results. We propose PoseShield, a neural collision constraint defined directly in SMPL pose space. We formulate collision correction as a constrained optimization problem and connect the learned constraint with the Eikonal equation. Enforcing Eikonal regularization ensures non-vanishing gradients near the collision boundary, improving…

---

## 📅 2026-07-01

### [World Narrative Model for Highly Controllable Video Generation: A Paradigm Shift from Pixel Sampling to Physical World Orchestration](https://arxiv.org/abs/2606.31946v1)

- **arXiv**: `2606.31946v1`  |  **提交日期**: 2026-06-30
- **作者**: Ye Chen, Xuanhong Chen, Yupeng Zhu, Liming Tan, Zhewen Wan, Yuxuan Xiong et al.

The fundamental obstacle to industrial grade video generation is the lack of controllability: existing models treat video as a pixel distribution sampling problem, bypassing the explicit, instance level $4D$ $(3D + T)$ physical world. Consequently, content creators cannot specify geometry, motion, camera parameters, or lighting in a deterministic, quantitative way, leading to the infamous ''gacha'' loop that makes professional content creation prohibitively inefficient and expensive. To address this, we introduce the World Narrative Model (WNM), a paradigm that decouples what to render -- the…

---

## 📅 2026-06-30

### [SICAGE: Speaker-Independent Culture-Aware Gesture Generation using TED4C-L Dataset](https://arxiv.org/abs/2606.30001v1)

- **arXiv**: `2606.30001v1`  |  **提交日期**: 2026-06-29
- **作者**: Ariel Gjaci, Antonio Sgorbissa, Vittorio Murino

Recent co-speech gesture generation methods often overlook cultural differences, limiting their effectiveness in human-agent interaction. Moreover, culture-conditioned models are rarely evaluated under speaker-disjoint splits, so apparent "cultural" behavior may be confounded with speaker-specific gesturing style. We introduce SICAGE, a modular framework for culture-aware co-speech gesture generation that conditions motion synthesis models on speaker-independent cultural representations. SICAGE learns these representations from audio and text by treating each speaker as a separate domain…

---

### [PoseShield: Neural Collision Fields for Human Self-Collision Resolution](https://arxiv.org/abs/2606.29686v1)

- **arXiv**: `2606.29686v1`  |  **提交日期**: 2026-06-29
- **作者**: Zhengyuan Li, Zeyun Deng, Yifan Shen, Liangyan Gui, Miaolan Xie, Joseph Campbell et al.

Self-collision remains a persistent challenge in SMPL-based human pose estimation and motion generation. Under extreme articulations or stochastic motion synthesis, generated meshes frequently exhibit self-penetrations, leading to physically implausible results. We propose PoseShield, a neural collision constraint defined directly in SMPL pose space. We formulate collision correction as a constrained optimization problem and connect the learned constraint with the Eikonal equation. Enforcing Eikonal regularization ensures non-vanishing gradients near the collision boundary, improving…

---

### [GPC: Large-Scale Generative Pretraining for Transferable Motor Control](https://arxiv.org/abs/2606.29148v1)

- **arXiv**: `2606.29148v1`  |  **提交日期**: 2026-06-28
- **作者**: Yi Shi, Yifeng Jiang, Chen Tessler, Xue Bin Peng

Developing controllers capable of completing a wide range of tasks in a natural and life-like manner is a key challenge in enabling practical applications of physics-based character animation. In this work, we introduce Generative Pretrained Controllers (GPC), which leverage tokenization and next-token modeling to create general-purpose, reusable generative controllers from large-scale motion datasets. Our framework utilizes end-to-end reinforcement learning to jointly optimize a "motion vocabulary", modeled via Finite Scalar Quantization (FSQ), along with a corresponding control policy that…

---

## 📅 2026-06-27

### [In-Context Model Predictive Generation: Open-Vocabulary Motion Synthesis from Language Models to Physics](https://arxiv.org/abs/2606.26981v1)

- **arXiv**: `2606.26981v1`  |  **提交日期**: 2026-06-25
- **作者**: Xiaomeng Fu, Junfan Lin, Yang Liu, Yaowei Wang, Guanbin Li, Liang Lin et al.

Synthesizing human motion from textual descriptions is essential for immersive digital applications, yet existing methods face a persistent trade-off between semantic fidelity and physical realism. Large language model (LLM)-based approaches can interpret diverse open-vocabulary instructions and compose high-level action plans, but they often generate motions that violate physical constraints. Physics-aware models improve realism through simulation or control, but they struggle with semantic complexity, fine-grained instructions, and novel concepts. To address this gap, we propose In-Context…

---

### [Follow Your Track: Precise Skeleton Animation Controlled by 3D Trajectories](https://arxiv.org/abs/2606.25344v1)

- **arXiv**: `2606.25344v1`  |  **提交日期**: 2026-06-24
- **作者**: Yueting Liu, Yanqin Jiang, Nian Liu, Jingmen Zhou, Zhengjun Zha, Weiming Hu et al.

4D generation aims to animate 3D objects with realistic motion, holding great promise for applications. Existing methods typically decouple 3D asset generation from motion synthesis: acquire a 3D asset, prepare a structural representation like mesh and Gaussians, and synthesize motion from text or video control signals. However, dense mesh and Gaussian representations incur high computational costs and are prone to temporal artifacts, limiting animation quality and duration to only short clips. Meanwhile, text lacks fine-grained spatial and temporal details such as timing and coordination,…

---

