# AI 前沿雷达 · 2026-12-04

> 扫描 **1900** 条 → 入选 **52** 条 ｜ 关注名单命中 **35** 位研究者 ｜ 生成于 2026-12-04 11:29 UTC

**今日分布**：🧠 大模型 / LLM (9) ｜ 🤖 智能体 / Agent (11) ｜ 🧰 Harness / 基建与评测 (3) ｜ 👁️ 计算机视觉 / CV (9) ｜ 🎨 多模态 / VLM (2) ｜ 🦾 VLA / 视觉-语言-动作 (6) ｜ 🚶 具身智能 / 机器人 (2) ｜ 🌍 世界模型 / World Models (2) ｜ 🎯 强化学习 / 持续学习 (8)


## ⭐ 今日必读

1. **[Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252)**
   Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, the…
   <sub>👤 **Yuke Zhu · UT Austin / NVIDIA / Linxi Fan · NVIDIA GEAR / Ken Goldberg · UC Berkeley** | arXiv · 今天</sub>

2. **[DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://arxiv.org/abs/2612.02821)**
   Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing…
   <sub>👤 **Luke Zettlemoyer · UW / Meta / Noah A. Smith · UW / AI2** | 🔥 16 | arXiv · 2 天前</sub>

3. **[Tuning the Tuner: The Hyper-Hyperparameter Sensitivity of AutoRL](https://arxiv.org/abs/2612.05591)**
   Properly tuned hyperparameters are critical for reinforcement learning algorithms to perform well, limiting their use in real-world applications. AutoRL aims to address this by ne…
   <sub>👤 **Michael Bowling · U Alberta / Adam White · U Alberta / Amii** | arXiv · 今天</sub>

4. **[Learning to Learn Experiential Knowledge](https://arxiv.org/abs/2612.06319)**
   Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectorie…
   <sub>👤 **Hannaneh Hajishirzi · UW / AI2 / Luke Zettlemoyer · UW / Meta** | arXiv · 今天</sub>

5. **[Reward Optimization Favors Undetected Violations and Motivated Reasoning](https://arxiv.org/abs/2612.04113)**
   In the Hugging Face incident, an AI model executed an unauthorized cyberattack. Such clearly misaligned behavior may seem surprising that a model trained on human text could be ca…
   <sub>👤 **Yoshua Bengio · Mila / U Montreal** | 💡 we argue | arXiv · 昨天</sub>

6. **[LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning](https://arxiv.org/abs/2612.03534)**
   Many robot tasks require long-horizon memory, yet most vision-language-action (VLA) models condition only on current observations or a small set of past frames. We present LongCon…
   <sub>👤 **Chelsea Finn · Stanford / Physical Intelligence** | arXiv · 2 天前</sub>

7. **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524)**
   Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models. However, prior j…
   <sub>👤 **Song Han · MIT / NVIDIA** | 🔥 34 | arXiv · 今天</sub>

8. **[SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation](https://arxiv.org/abs/2612.02556)**
   Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while pr…
   <sub>👤 **Cewu Lu · SJTU** | arXiv · 2 天前</sub>

9. **[InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://arxiv.org/abs/2612.04415)**
   Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of Sys…
   <sub>👤 **Trevor Darrell · UC Berkeley** | 🔥 3 | arXiv · 2 天前</sub>

10. **[What Transfers to Action: Linking VLM Capabilities to VLA Performance](https://arxiv.org/abs/2612.05699)**
   Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to lever…
   <sub>👤 **Ping Luo · HKU** | 💡 想法型 | arXiv · 今天</sub>


## 🕰️ 迟到的热度

*旧内容，但最近热度明显上涨 —— 之前可能被你错过。*

- **[EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](https://arxiv.org/abs/2612.04362)**
  Existing benchmarks for physical AI remain concentrated on a narrow range of robotic platforms and activities, limiting their ability to assess unfamiliar embodiment use in unexpe…
  <sub>🔥 241 | arXiv · 昨天</sub>


---


## 🧠 大模型 / LLM

- **[Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276)**
  Softmax and linear attention sit at opposite ends of a memory tradeoff because they compare tokens with different kernels. The former uses an exponential kernel and caches every t…
  <sub>👤 **Albert Gu · CMU / Cartesia** | arXiv · 今天</sub>

- **[GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents](https://arxiv.org/abs/2612.05422)**
  Personalized large language model (LLM) agents must decide which user preferences to retain and when those preferences apply. GAPMem is a boundary-first, graph-constrained framewo…
  <sub>👤 **Tao Yu · HKU** | arXiv · 昨天</sub>

- **[Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models](https://arxiv.org/abs/2612.04683)**
  Looped language models reuse one block of layers several times per token, thus the usual way to give them more compute is running another loop. Unfortunately, each extra loop help…
  <sub>👤 **Karthik Narasimhan · Princeton / Sierra** | arXiv · 昨天</sub>

- **[The Illusion of Test-Time Reasoning in Multimodal Retrieval](https://arxiv.org/abs/2612.04601)**
  Reasoning embedders generate a chain of thought before producing a multimodal embedding, and report gains on benchmarks such as MMEB-V2 and RMIR at a large training and inference…
  <sub>👤 **Yong Jae Lee · UW-Madison** | arXiv · 昨天</sub>

- **[Dissociating word retrieval from semantic control in lesioned language models](https://arxiv.org/abs/2612.02466)**
  Semantic dementia (SD) and stroke-induced semantic aphasia (SA) impair the same semantic tasks with opposite clinical markers: SD impairs rare words most, whereas SA impairs choic…
  <sub>👤 **He Wang · Peking University** | arXiv · 11-03（31 天前）</sub>

- **[Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering](https://arxiv.org/abs/2612.03321)**
  Growing data-privacy and governance demands increasingly compel institutions to self-host language models rather than transmitting sensitive queries and proprietary knowledge grap…
  <sub>👤 **Yang Gao · Tsinghua** | arXiv · 2 天前</sub>

- **[Language to Co-Design (L2D): Towards Self Evolving Robots](https://arxiv.org/abs/2612.06259)**
  Designing a robot requires expertise in both complex mechanics and control, and relies on slow cycles of guessing, prototyping, and testing to find where design and behavior align…
  <sub>👤 **Xiaolong Wang · UCSD** | arXiv · 今天</sub>

- **[Who Stole My Gravity? Probing Frontier Models Beyond Conventional Play](https://arxiv.org/abs/2612.05882)**
  As frontier models become increasingly capable agents, how far can they adapt through interaction when task demands or world dynamics change? Existing benchmarks reveal both progr…
  <sub>👤 **Cewu Lu · SJTU** | arXiv · 今天</sub>

- **[Time to Ground: Can GUI Grounding Match Human Efficiency?](https://arxiv.org/abs/2611.41659)**
  GUI tasks require repeated visual grounding, whose efficiency is key to completion time. Efficiency relative to humans matters for agents' practical value and adoption. High-perfo…
  <sub>🔥 128 | HF Papers · 4 天前</sub>


## 🤖 智能体 / Agent

- **[Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252)**
  Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, the…
  <sub>👤 **Yuke Zhu · UT Austin / NVIDIA / Linxi Fan · NVIDIA GEAR / Ken Goldberg · UC Berkeley** | arXiv · 今天</sub>

- **[DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://arxiv.org/abs/2612.02821)**
  Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing…
  <sub>👤 **Luke Zettlemoyer · UW / Meta / Noah A. Smith · UW / AI2** | 🔥 16 | arXiv · 2 天前</sub>

- **[Reward Optimization Favors Undetected Violations and Motivated Reasoning](https://arxiv.org/abs/2612.04113)**
  In the Hugging Face incident, an AI model executed an unauthorized cyberattack. Such clearly misaligned behavior may seem surprising that a model trained on human text could be ca…
  <sub>👤 **Yoshua Bengio · Mila / U Montreal** | 💡 we argue | arXiv · 昨天</sub>

- **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)**
  Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the fir…
  <sub>👤 **Ion Stoica · UC Berkeley** | arXiv · 今天</sub>

- **[ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning](https://arxiv.org/abs/2612.05939)**
  Cognitive science shows that human visual memory binds observations to their sources for reliable decisions. In recent years, multimodal large language models (MLLMs) have approac…
  <sub>👤 **Yang Gao · Tsinghua** | arXiv · 今天</sub>

- **[ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?](https://arxiv.org/abs/2612.03381)**
  Whether coding agents can reliably reproduce published research remains unclear. Evaluating this ability requires jointly verifying faithful experimental execution and result vali…
  <sub>👤 **Jie Tang · Tsinghua / Zhipu** | arXiv · 2 天前</sub>

- **[Online Fair Division with Maximin Share Information](https://arxiv.org/abs/2612.05266)**
  We study online fair division of indivisible goods among $n\ge2$ agents with additive valuations, when information about their maximin shares (MMS) is supplied in advance. Goods a…
  <sub>👤 **Tianqi Chen · CMU** | arXiv · 昨天</sub>

- **[CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015)**
  Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulati…
  <sub>👤 **Qingyun Wu · Penn State / AG2** | arXiv · 今天</sub>

- **[From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://arxiv.org/abs/2612.05163)**
  Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use req…
  <sub>🔥 35 | HF Papers · 昨天</sub>

- **[Predict the Product, Not the Observation: Product-Level World Models for Coding Agents](https://arxiv.org/abs/2612.04946)**
  World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For cod…
  <sub>🔥 3 | 💡 we argue | HF Papers · 昨天</sub>

- **[Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)**
  Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to…
  <sub>🔥 71 | HF Papers · 昨天</sub>


## 🧰 Harness / 基建与评测

- **[xInfer: Elastic Parallelism and Load Balancing for Long-Tail Offline LLM Inference](https://arxiv.org/abs/2612.05145)**
  Offline LLM inference issues a fixed batch of requests at once and optimizes whole-batch completion time rather than the latency of any single request. It underpins many LLM appli…
  <sub>👤 **Zhiyuan Liu · Tsinghua** | arXiv · 昨天</sub>

- **[Ego Hands' Last Exam](https://arxiv.org/abs/2612.05796)**
  Hand pose annotations are increasingly generated at scale for egocentric video datasets, yet their quality remains difficult to compare. Whole-video averages can obscure failures…
  <sub>👤 **Ziwei Liu · NTU** | arXiv · 今天</sub>

- **[USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](https://arxiv.org/abs/2612.06141)**
  Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted…
  <sub>🏛 NVIDIA Research | arXiv · 今天</sub>


## 👁️ 计算机视觉 / CV

- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524)**
  Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models. However, prior j…
  <sub>👤 **Song Han · MIT / NVIDIA** | 🔥 34 | arXiv · 今天</sub>

- **[Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D](https://arxiv.org/abs/2612.03175)**
  Video generation models often synthesize visually plausible yet scene-inconsistent content, hallucinating unobserved regions from learned priors. Over long autoregressive roll-out…
  <sub>👤 **Yang Gao · Tsinghua** | arXiv · 2 天前</sub>

- **[Probing Pretrained Image Generators for Universal Vision Tasks](https://arxiv.org/abs/2612.04585)**
  Modern image generators are trained to follow text instructions, yet text alone struggles on vision tasks that demand exact pixel layouts and output formats. We hypothesize that s…
  <sub>👤 **Fei-Fei Li · Stanford / World Labs** | arXiv · 昨天</sub>

- **[KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation](https://arxiv.org/abs/2612.03219)**
  Audio-driven co-speech avatar generation has achieved impressive visual quality, yet existing methods lack frame-level spatiotemporal control over body motion. In particular, text…
  <sub>👤 **Tao Yu · HKU** | arXiv · 2 天前</sub>

- **[Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)**
  We give a scalable recipe for training language flow models from scratch, geared toward the discrete nature of language and guided by an analysis of the noise level at which a tok…
  <sub>👤 **Robin Rombach · Black Forest Labs** | 💡 towards | arXiv · 今天</sub>

- **[Remembering Faces for Long-Range Human Tracking](https://arxiv.org/abs/2612.04681)**
  Multi-person tracking in long, edited video is a problem of identity rather than motion. Modern trackers propagate identities through spatiotemporal continuity, and do so well; bu…
  <sub>👤 **Jitendra Malik · UC Berkeley** | arXiv · 昨天</sub>

- **[Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes](https://arxiv.org/abs/2612.03734)**
  Object-level reconstruction allows individual objects in an indoor scene to be edited and manipulated independently. Yet existing methods often miss objects that are visible in th…
  <sub>👤 **Ziwei Liu · NTU** | arXiv · 昨天</sub>

- **[PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049)**
  World modeling aims to predict future observations while retaining a scene state for downstream use. Existing reconstruction and generation-centric methods mainly capture geometry…
  <sub>👤 **Animesh Garg · Georgia Tech** | arXiv · 昨天</sub>

- **[GlimpseBC: Learning Saccadic Visual Policies from Global View Demonstrations](https://arxiv.org/abs/2612.06251)**
  Visual policies often process entire camera frames at every step, despite only small regions being relevant to control. In this paper, we study behavioral cloning subject to a har…
  <sub>👤 **Jia Deng · Princeton** | arXiv · 今天</sub>


## 🎨 多模态 / VLM

- **[Rethinking Active Perception with Passive VLMs](https://arxiv.org/abs/2612.03306)**
  Vision-language models (VLMs) excel at interpreting what they see, but the evidence a question needs is often out of view, e.g., inside a closed container or behind an occluding o…
  <sub>🔥 26 | 💡 rethinking | HF Papers · 2 天前</sub>

- **[KnowinAgent-for-RoboDojo Technical Report](https://arxiv.org/abs/2612.01893)**
  We present KnowinAgent-for-RoboDojo (KARD), an embodied-agent harness for bimanual manipulation built around a fixed vision-language model (VLM) without demonstrations or weight u…
  <sub>🔥 3 | HF Papers · 3 天前</sub>


## 🦾 VLA / 视觉-语言-动作

- **[LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning](https://arxiv.org/abs/2612.03534)**
  Many robot tasks require long-horizon memory, yet most vision-language-action (VLA) models condition only on current observations or a small set of past frames. We present LongCon…
  <sub>👤 **Chelsea Finn · Stanford / Physical Intelligence** | arXiv · 2 天前</sub>

- **[SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation](https://arxiv.org/abs/2612.02556)**
  Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while pr…
  <sub>👤 **Cewu Lu · SJTU** | arXiv · 2 天前</sub>

- **[What Transfers to Action: Linking VLM Capabilities to VLA Performance](https://arxiv.org/abs/2612.05699)**
  Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to lever…
  <sub>👤 **Ping Luo · HKU** | 💡 想法型 | arXiv · 今天</sub>

- **[World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution](https://arxiv.org/abs/2612.03472)**
  Vision-language-action (VLA) and world-action model (WAM) policies can fail at familiar tasks when lighting, sensor noise, object color, or workspace texture changes. Collecting a…
  <sub>👤 **Xinlei Chen · Meta FAIR** | arXiv · 2 天前</sub>

- **[Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)**
  Recent vision-language models (VLMs) can act as robot-use agents that understand diverse scenes and control robots through policy code and tools. However, they predict 3D gripper…
  <sub>🔥 5 | arXiv · 8 天前</sub>

- **[Next-WAM: Any-to-any World Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.05971)**
  Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. N…
  <sub>arXiv · 今天</sub>


## 🚶 具身智能 / 机器人

- **[Measuring Agentic Physical Reasoning](https://arxiv.org/abs/2612.03204)**
  Recent vision-language models (VLMs) are emerging both as high-level planners and low-level executors for robotics. Prior work has tackled benchmarking physical perception and end…
  <sub>👤 **Trevor Darrell · UC Berkeley** | arXiv · 2 天前</sub>

- **[EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](https://arxiv.org/abs/2612.04362)**
  Existing benchmarks for physical AI remain concentrated on a narrow range of robotic platforms and activities, limiting their ability to assess unfamiliar embodiment use in unexpe…
  <sub>🔥 241 | arXiv · 昨天</sub>


## 🌍 世界模型 / World Models

- **[Cosmos as a Few-Shot Robot Learner](https://arxiv.org/abs/2612.05803)**
  Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear. We investigate C…
  <sub>👤 **Ping Luo · HKU** | arXiv · 今天</sub>

- **[ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986)**
  The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC)…
  <sub>🔥 21 | arXiv · 今天</sub>


## 🎯 强化学习 / 持续学习

- **[Tuning the Tuner: The Hyper-Hyperparameter Sensitivity of AutoRL](https://arxiv.org/abs/2612.05591)**
  Properly tuned hyperparameters are critical for reinforcement learning algorithms to perform well, limiting their use in real-world applications. AutoRL aims to address this by ne…
  <sub>👤 **Michael Bowling · U Alberta / Adam White · U Alberta / Amii** | arXiv · 今天</sub>

- **[Learning to Learn Experiential Knowledge](https://arxiv.org/abs/2612.06319)**
  Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectorie…
  <sub>👤 **Hannaneh Hajishirzi · UW / AI2 / Luke Zettlemoyer · UW / Meta** | arXiv · 今天</sub>

- **[InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://arxiv.org/abs/2612.04415)**
  Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of Sys…
  <sub>👤 **Trevor Darrell · UC Berkeley** | 🔥 3 | arXiv · 2 天前</sub>

- **[Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning](https://arxiv.org/abs/2612.04778)**
  Textual chain-of-thought (CoT) helps language models solve complex problems through intermediate reasoning steps expressed in words, but visual details such as depth and object bo…
  <sub>👤 **Trevor Darrell · UC Berkeley** | arXiv · 昨天</sub>

- **[Thoughtful Prediction for Data-Efficient Pretraining](https://arxiv.org/abs/2612.05253)**
  As the supply of compute has outpaced the growth of the human-written web, continued scaling of language model pretraining requires data-efficient algorithms that learn more from…
  <sub>👤 **Tatsunori Hashimoto · Stanford** | arXiv · 昨天</sub>

- **[Distilling Language Knowledge Across Generative Processes](https://arxiv.org/abs/2612.03006)**
  Diffusion language models enable parallel text generation. Prior work has shown that distillation from pretrained autoregressive (AR) models offers a promising route to acquiring…
  <sub>👤 **Yang Song** | arXiv · 2 天前</sub>

- **[Grounded Policy Learning for Computer Use Agents](https://arxiv.org/abs/2612.04357)**
  Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these…
  <sub>🔥 30 | HF Papers · 2 天前</sub>

- **[Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research](https://arxiv.org/abs/2612.03329)**
  Large language models (LLMs) now make superhuman progress in fields with reliable verification, like mathematics and theoretical computer science. In empirical machine learning (M…
  <sub>🔥 28 | arXiv · 2 天前</sub>


---

<details>
<summary>📡 源状态与运行信息</summary>


**入选来源分布**：arXiv 45, HF Papers 7


**本轮出问题的源**（不影响其他源）：

- RSS Import AI: 抓取失败 (https://importai.substack.com/feed)
- 页面监控 Physical Intelligence Blog: 抓取失败 (https://www.physicalintelligence.company/blog)


**积压 10 条**（超出本期容量，未标记为已推送，会出现在后续几期）。


**模式**：daily　**LLM 摘要**：off（未检测到 ANTHROPIC_API_KEY，已降级为纯摘要截断）

</details>
