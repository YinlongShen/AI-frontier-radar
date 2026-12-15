# AI 前沿雷达 · 2026-12-15

> 扫描 **1838** 条 → 入选 **39** 条 ｜ 关注名单命中 **15** 位研究者 ｜ 生成于 2026-12-15 16:31 UTC

**今日分布**：🧠 大模型 / LLM (6) ｜ 🤖 智能体 / Agent (8) ｜ 🧰 Harness / 基建与评测 (4) ｜ 👁️ 计算机视觉 / CV (2) ｜ 🎨 多模态 / VLM (5) ｜ 🦾 VLA / 视觉-语言-动作 (6) ｜ 🚶 具身智能 / 机器人 (2) ｜ 🎯 强化学习 / 持续学习 (4) ｜ 🛡️ 安全 / 对齐 / 可解释 (1) ｜ 📌 其他值得一看 (1)


## ⭐ 今日必读

1. **[ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](https://arxiv.org/abs/2612.21970)**
   Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of…
   <sub>👤 **Tri Dao · Princeton / Together AI / Ion Stoica · UC Berkeley** | 🔥 7 | 💡 a new paradigm | arXiv · 昨天</sub>

2. **[Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data](https://arxiv.org/abs/2612.19892)**
   Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymme…
   <sub>👤 **Cewu Lu · SJTU** | 🔥 1 | arXiv · 3 天前</sub>

3. **[Thanks for Failing: Better Test-Time Search from Wrong Attempts](https://arxiv.org/abs/2612.21487)**
   Test-time scaling (TTS) methods are central to both LLM evaluation and post-training pipelines. They not only improve inference-time accuracy but also support rejection sampling a…
   <sub>👤 **Trevor Darrell · UC Berkeley** | 🔥 7 | arXiv · 昨天</sub>

4. **[What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination](https://arxiv.org/abs/2612.21786)**
   LLM agents coordinating for users hold private constraints and costs, yet avoiding literal private disclosures can hide that one feasible choice is far costlier than another. We t…
   <sub>👤 **Yang Gao · Tsinghua** | 💡 想法型 | arXiv · 昨天</sub>

5. **[Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training](https://arxiv.org/abs/2612.22083)**
   Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target se…
   <sub>👤 **Ziwei Liu · NTU** | arXiv · 昨天</sub>

6. **[Eidolon: Accelerating OS Agent Serving with Speculative Action Execution](https://arxiv.org/abs/2612.21689)**
   OS agents, also known as computer-use agents, drive desktop applications through a sequential loop that waits for desktop execution at each step. Existing optimizations accelerate…
   <sub>👤 **Dahua Lin · CUHK / Shanghai AI Lab** | arXiv · 昨天</sub>

7. **[4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling](https://arxiv.org/abs/2612.22564)**
   Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a…
   <sub>👤 **He Wang · Peking University** | arXiv · 昨天</sub>

8. **[Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model](https://arxiv.org/abs/2612.20732)**
   General-purpose household robots are expected to follow language instructions across rooms, integrating long-horizon navigation with precise object interaction. However, the separ…
   <sub>👤 **He Wang · Peking University** | arXiv · 2 天前</sub>

9. **[Intent-Driven Shared Autonomy Enables In-Hand Manipulation in Dexterous Teleoperation](https://arxiv.org/abs/2612.20185)**
   In-hand manipulation, such as rotating or sliding a grasped object, is central to dexterous hands but is hard to demonstrate through teleoperation for real-world data. Without for…
   <sub>👤 **Tao Yu · HKU** | arXiv · 2 天前</sub>

10. **[ConstructionBench: How Does Collaborative Visual Construction Scale?](https://arxiv.org/abs/2612.22831)**
   Collaborating in the physical world requires agents to plan their work, keep track of progress, and coordinate their actions. How well do these abilities scale as AI agent teams g…
   <sub>👤 **Karthik Narasimhan · Princeton / Sierra** | arXiv · 今天</sub>


---


## 🧠 大模型 / LLM

- **[Thanks for Failing: Better Test-Time Search from Wrong Attempts](https://arxiv.org/abs/2612.21487)**
  Test-time scaling (TTS) methods are central to both LLM evaluation and post-training pipelines. They not only improve inference-time accuracy but also support rejection sampling a…
  <sub>👤 **Trevor Darrell · UC Berkeley** | 🔥 7 | arXiv · 昨天</sub>

- **[TutorStress: Stress-Testing LLM Teachers' Instructional Competence, Emotional Support, and Professional Boundaries with Dynamic At-Risk Students](https://arxiv.org/abs/2612.19753)**
  Large language models (LLMs) are increasingly used as interactive teachers that provide feedback, explanations, and personalized tutoring. Evaluating such systems requires more th…
  <sub>👤 **Xiaolong Wang · UCSD** | arXiv · 3 天前</sub>

- **[Notes to self: Dissecting self-written memory in language model planning](https://arxiv.org/abs/2612.21278)**
  Deployed language models keep their weights fixed, and practical efforts to improve them across sequential tasks usually rely on hand-crafted memory harnesses or user-edited notes…
  <sub>👤 **Csaba Szepesvari · U Alberta / DeepMind** | arXiv · 昨天</sub>

- **[ScaleMore: Scaling Object Motion Representations for Robotic Manipulation](https://arxiv.org/abs/2612.22658)**
  World action models often struggle with synthesizing redundant pixels rather than modeling object physical dynamics. To address this, we introduce ScaleMore, a new framework that…
  <sub>🔥 6 | 💡 a new framework | arXiv · 今天</sub>

- **[DecisionScore: Exploring Decision Models for Summarization Evaluation](https://arxiv.org/abs/2612.15773)**
  Two widely used approaches to automatic summarization evaluation are pre-trained language model (PLM)-based evaluators and prompted large language model (LLM) judges. The former a…
  <sub>🔥 4 | 💡 a new paradigm | HF Papers · 6 天前</sub>

- **[CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information](https://arxiv.org/abs/2612.18226)**
  World models help large language model agents anticipate action outcomes, but are mostly trained to reproduce the real next observation. When guiding agent decisions, however, suc…
  <sub>🔥 22 | HF Papers · 4 天前</sub>


## 🤖 智能体 / Agent

- **[ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](https://arxiv.org/abs/2612.21970)**
  Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of…
  <sub>👤 **Tri Dao · Princeton / Together AI / Ion Stoica · UC Berkeley** | 🔥 7 | 💡 a new paradigm | arXiv · 昨天</sub>

- **[What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination](https://arxiv.org/abs/2612.21786)**
  LLM agents coordinating for users hold private constraints and costs, yet avoiding literal private disclosures can hide that one feasible choice is far costlier than another. We t…
  <sub>👤 **Yang Gao · Tsinghua** | 💡 想法型 | arXiv · 昨天</sub>

- **[4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling](https://arxiv.org/abs/2612.22564)**
  Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a…
  <sub>👤 **He Wang · Peking University** | arXiv · 昨天</sub>

- **[ConstructionBench: How Does Collaborative Visual Construction Scale?](https://arxiv.org/abs/2612.22831)**
  Collaborating in the physical world requires agents to plan their work, keep track of progress, and coordinate their actions. How well do these abilities scale as AI agent teams g…
  <sub>👤 **Karthik Narasimhan · Princeton / Sierra** | arXiv · 今天</sub>

- **[HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://arxiv.org/abs/2612.22396)**
  Video-generation intelligence depends not only on visual fidelity, but on faithful physical dynamics and causal consequences. This report introduces a series of HiDream Video mode…
  <sub>🔥 22 | arXiv · 昨天</sub>

- **[CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications](https://arxiv.org/abs/2612.18082)**
  While research on multi-agent systems has shown their potential to handle increasingly complex tasks, we aim to provide a research infrastructure for finding the scaling laws of a…
  <sub>🔥 32 | arXiv · 4 天前</sub>

- **[OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics](https://arxiv.org/abs/2612.18501)**
  Can autonomous AI agents make verifiable advances on open problems in physics? Answering this question requires measuring scientific progress when the optimal solution is unknown.…
  <sub>🔥 89 | arXiv · 4 天前</sub>

- **[CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks](https://arxiv.org/abs/2612.18192)**
  To solve long-horizon tasks, agentic approaches often leverage a high-level planner powered by a large pretrained model. The planner decomposes a task into skills and invokes low-…
  <sub>🔥 22 | HF Papers · 4 天前</sub>


## 🧰 Harness / 基建与评测

- **[Eidolon: Accelerating OS Agent Serving with Speculative Action Execution](https://arxiv.org/abs/2612.21689)**
  OS agents, also known as computer-use agents, drive desktop applications through a sequential loop that waits for desktop execution at each step. Existing optimizations accelerate…
  <sub>👤 **Dahua Lin · CUHK / Shanghai AI Lab** | arXiv · 昨天</sub>

- **[EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation](https://arxiv.org/abs/2612.22462)**
  Scientific investigations in Earth observation (EO) rely heavily on rigorous spatiotemporal reasoning and physical modeling, combining multi-source heterogeneous sensor data, geos…
  <sub>👤 **Maosong Sun · Tsinghua** | arXiv · 昨天</sub>

- **[White-Box Model Serving at Scale](https://arxiv.org/abs/2612.21589)**
  Language models are powerful yet opaque. White-box methods for interpretability, safety monitoring, and activation steering open this black box by inspecting and modifying interna…
  <sub>👤 **David Bau · Northeastern** | arXiv · 昨天</sub>

- **[Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading](https://arxiv.org/abs/2612.22688)**
  Long-context LLM inference rapidly exhausts GPU memory capacity as the KV cache grows with sequence length. While KV cache offloading can expand GPU memory capacity using host mem…
  <sub>arXiv · 今天</sub>


## 👁️ 计算机视觉 / CV

- **[Part-Conditioned Point Cloud Completion: From Whole-Shape Recovery to Controllable Part Reconstruction](https://arxiv.org/abs/2612.20387)**
  Existing point cloud completion methods reconstruct whole objects and cannot control which semantic parts are generated. We introduce part-conditioned point cloud completion, whic…
  <sub>👤 **Yang Gao · Tsinghua** | arXiv · 2 天前</sub>

- **[Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy](https://arxiv.org/abs/2612.22942)**
  We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction,…
  <sub>🔥 23 | arXiv · 今天</sub>


## 🎨 多模态 / VLM

- **[Flux Learns to Write](https://arxiv.org/abs/2612.06439)**
  Multimodal Diffusion Transformers (MM-DiTs) jointly attend to image and text tokens, introducing image-to-text feedback and implicit visually grounded semantics, making them promi…
  <sub>🔥 9 | HF Papers · 12 天前</sub>

- **[ArcheOne-3D: Grounding Any 3D Object in the Wild](https://arxiv.org/abs/2612.19038)**
  Multimodal large language models (MLLMs) have established a general-purpose interface for visual-language understanding, enabling strong performance across various vision tasks. H…
  <sub>🔥 66 | HF Papers · 4 天前</sub>

- **[Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding](https://arxiv.org/abs/2612.17323)**
  Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can ex…
  <sub>🔥 4 | HF Papers · 5 天前</sub>

- **[VideoLedger: Index-and-Revisit Memory for Long-Horizon Video Stream Understanding](https://arxiv.org/abs/2612.22519)**
  Large multimodal models (LMMs) remain limited when reasoning over continuously growing visual histories spanning hours, weeks, or months. Reprocessing the accumulated video for ev…
  <sub>arXiv · 昨天</sub>

- **[Borrowing Another Model's Eyes: Zero-Shot Cross-Modal Transfer to Text-Only LLMs](https://arxiv.org/abs/2612.22508)**
  Even when two language models are trained separately, their internal states can still line up. This can be achieved by using a simple linear map: letting one model use another mod…
  <sub>arXiv · 昨天</sub>


## 🦾 VLA / 视觉-语言-动作

- **[Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data](https://arxiv.org/abs/2612.19892)**
  Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymme…
  <sub>👤 **Cewu Lu · SJTU** | 🔥 1 | arXiv · 3 天前</sub>

- **[Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training](https://arxiv.org/abs/2612.22083)**
  Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target se…
  <sub>👤 **Ziwei Liu · NTU** | arXiv · 昨天</sub>

- **[Intent-Driven Shared Autonomy Enables In-Hand Manipulation in Dexterous Teleoperation](https://arxiv.org/abs/2612.20185)**
  In-hand manipulation, such as rotating or sliding a grasped object, is central to dexterous hands but is hard to demonstrate through teleoperation for real-world data. Without for…
  <sub>👤 **Tao Yu · HKU** | arXiv · 2 天前</sub>

- **[VLAlign: Bridging Navigation and Manipulation through a Learned Alignment Model](https://arxiv.org/abs/2612.20474)**
  Manipulation policies learned through imitation learning excel at dexterous tasks. However, in a mobile manipulation system, navigation rarely guarantees suitable initialization s…
  <sub>👤 **Cewu Lu · SJTU** | arXiv · 2 天前</sub>

- **[WindowWorld0: The Interface Between Video Prediction and Robot Control](https://arxiv.org/abs/2612.22650)**
  WindowWorld0 is a robot foundation model that denoises, with one transformer, two future video latents per camera and a 32-step action chunk under a shared flow time, and its desi…
  <sub>👤 **Hao Dong · Peking University** | arXiv · 今天</sub>

- **[Beyond Force History: Coupled Force-Displacement Encoding and Active Probing for Contact-Rich VLAs](https://arxiv.org/abs/2612.21396)**
  Robots rely on force feedback for manipulation when contact is hard to observe. Yet policies interpreting force history in isolation overlook end-effector motion under load. Initi…
  <sub>💡 想法型 | arXiv · 昨天</sub>


## 🚶 具身智能 / 机器人

- **[Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model](https://arxiv.org/abs/2612.20732)**
  General-purpose household robots are expected to follow language instructions across rooms, integrating long-horizon navigation with precise object interaction. However, the separ…
  <sub>👤 **He Wang · Peking University** | arXiv · 2 天前</sub>

- **[How teams across MIXI build software with Codex](https://openai.com/business/customer-stories/mixi-codex)**
  MIXI uses Codex to test mobile games and build tools across teams. One employee who had never coded connected a robot to a sensor for a trial in about a week.
  <sub>🏛 OpenAI | 💡 想法型 | Blog · 昨天</sub>


## 🎯 强化学习 / 持续学习

- **[NexTron: Next-Generation Training Engine for Frontier Models](https://arxiv.org/abs/2612.20313)**
  The cost of advancing frontier intelligence depends as much on software as on hardware. We present NexTron, Physion Labs' GPU-agnostic training engine, which introduces a new para…
  <sub>🔥 32 | 💡 a new paradigm | HF Papers · 3 天前</sub>

- **[SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis](https://arxiv.org/abs/2612.20551)**
  Sustained LLM self-evolution depends on continually generating training data suited to the model's current state rather than relying on static corpora or manually escalating surfa…
  <sub>🔥 26 | HF Papers · 2 天前</sub>

- **[Why Use Rollouts Only Once? Encore: Efficient On-Policy Distillation with Anchored Rollout Reuse](https://arxiv.org/abs/2612.20324)**
  On-policy distillation (OPD) is an effective way to transfer the capabilities of a large language model to a smaller one: the student model is trained on its own rollouts, with th…
  <sub>💡 想法型 | arXiv · 2 天前</sub>

- **[SSGraph: Learning Visually Grounded Scene Graphs for Surgical Understanding](https://arxiv.org/abs/2612.20754)**
  Surgical scene understanding requires identifying interactions and spatial relations among instruments and anatomical structures. Scene graphs encode these relationships, but inst…
  <sub>arXiv · 2 天前</sub>


## 🛡️ 安全 / 对齐 / 可解释

- **[Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507)**
  Typed decision models are cheap to build: developers quickly adapt a few public backbone checkpoints and deploy them for sensitive decisions such as financial risk assessment. We…
  <sub>🔥 22 | HF Papers · 5 天前</sub>


## 📌 其他值得一看

- **[Beyond Least Squares: Uniform Approximation and the Hidden Cost of Misspecification](https://arxiv.org/abs/2612.22499)**
  We study uniform prediction error in misspecified linear regression with random design. The Lebesgue constant of the population projection quantifies the worst-case amplification…
  <sub>👤 **Csaba Szepesvari · U Alberta / DeepMind** | 💡 想法型 | arXiv · 昨天</sub>


---

<details>
<summary>📡 源状态与运行信息</summary>


**入选来源分布**：arXiv 29, HF Papers 9, Blog 1


**本轮出问题的源**（不影响其他源）：

- RSS Import AI: 抓取失败 (https://importai.substack.com/feed)
- 页面监控 Physical Intelligence Blog: 抓取失败 (https://www.physicalintelligence.company/blog)


**积压 1 条**（超出本期容量，未标记为已推送，会出现在后续几期）。


**模式**：daily　**LLM 摘要**：off（未检测到 ANTHROPIC_API_KEY，已降级为纯摘要截断）

</details>
