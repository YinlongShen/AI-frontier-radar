# AI 前沿雷达 · 2026-12-30

> 扫描 **1793** 条 → 入选 **27** 条 ｜ 关注名单命中 **11** 位研究者 ｜ 生成于 2026-12-30 03:19 UTC

**今日分布**：🧠 大模型 / LLM (5) ｜ 🤖 智能体 / Agent (2) ｜ 🧰 Harness / 基建与评测 (3) ｜ 👁️ 计算机视觉 / CV (5) ｜ 🎨 多模态 / VLM (4) ｜ 🦾 VLA / 视觉-语言-动作 (2) ｜ 🌍 世界模型 / World Models (1) ｜ 🎯 强化学习 / 持续学习 (5)


## ⭐ 今日必读

1. **[Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation](https://arxiv.org/abs/2612.46308)**
   Robot-use agents place a vision-language model (VLM) inside the control loop, where long chains of thought slow each step and reinforcement learning (RL) is expensive. We introduc…
   <sub>👤 **Yuke Zhu · UT Austin / NVIDIA / Linxi Fan · NVIDIA GEAR / Song Han · MIT / NVIDIA** | arXiv · 今天</sub>

2. **[ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models](https://arxiv.org/abs/2612.44397)**
   Looped Transformers give each token more computation by applying the same layers repeatedly. Existing approaches typically train looped models from scratch or adapt pretrained bas…
   <sub>👤 **Song Han · MIT / NVIDIA** | 🔥 10 | arXiv · 昨天</sub>

3. **[SLA-UCB: Retargetable LLM Routing Under Request-Level Outcome Constraints](https://arxiv.org/abs/2612.43348)**
   Production LLM routers must satisfy service-level objectives that shift across tenants and incidents, including floors on quality, safety, or reliability and ceilings on cost or l…
   <sub>👤 **Shunyu Yao · Anthropic** | arXiv · 2 天前</sub>

4. **[Easier to Read, Easier to Draw: Selectively Shaping Generative Latent Space with Vision-Language Supervision](https://arxiv.org/abs/2612.44530)**
   The latent space of a VAE is crucial for diffusion model convergence. Existing methods seek to facilitate downstream diffusion training by enhancing latent semantics, but fail to…
   <sub>👤 **Jie Tang · Tsinghua / Zhipu** | arXiv · 昨天</sub>

5. **[Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation](https://arxiv.org/abs/2612.45446)**
   Diffusion Transformers are the foundation of video generation, yet their inference efficiency is bottlenecked by quadratic attention over long sequences. Attention sparsification…
   <sub>👤 **Song Han · MIT / NVIDIA** | arXiv · 昨天</sub>

6. **[Extra Dimensions, Simpler Flows: Accelerating Flow Matching Training with Pretrained Visual Representations](https://arxiv.org/abs/2612.46178)**
   It is an effective strategy to accelerate the training of diffusion and flow-based generative models by jointly modeling image latent features and semantic representations extract…
   <sub>👤 **Ping Luo · HKU** | arXiv · 今天</sub>

7. **[Lightning Vision: A Roadmap to the Accuracy-Efficiency Frontier of Reasoning Vision-Language Models through On-Policy Distillation](https://arxiv.org/abs/2612.46155)**
   Reasoning vision-language models (VLMs) can generate long reasoning traces while still misinterpreting image content. We build a roadmap for improving their accuracy and efficienc…
   <sub>👤 **Song Han · MIT / NVIDIA** | arXiv · 今天</sub>

8. **[From In-Distribution to Out-of-Distribution: Rethinking Inference and RoPE in World-Action Models](https://arxiv.org/abs/2612.45950)**
   World-action models couple visual prediction and action generation through mixed video-action attention. We study two design choices governing this interaction: visual-token visib…
   <sub>👤 **He Wang · Peking University** | arXiv · 今天</sub>

9. **[From Pixels to Sounds -- Towards Native Omni-Modal Understanding](https://arxiv.org/abs/2612.46057)**
   Omni-modal understanding requires jointly modeling modality-specific information and cross-modal relationships. While existing models typically rely on separate modality encoders,…
   <sub>👤 **Ziwei Liu · NTU** | arXiv · 今天</sub>

10. **[GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](https://arxiv.org/abs/2612.45408)**
   Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across i…
   <sub>👤 **Yu Qiao · Shanghai AI Lab** | 🔥 1 | arXiv · 昨天</sub>


---


## 🧠 大模型 / LLM

- **[ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models](https://arxiv.org/abs/2612.44397)**
  Looped Transformers give each token more computation by applying the same layers repeatedly. Existing approaches typically train looped models from scratch or adapt pretrained bas…
  <sub>👤 **Song Han · MIT / NVIDIA** | 🔥 10 | arXiv · 昨天</sub>

- **[CreaThink: Teaching LLMs How to Think Creatively for Scientific Ideation](https://arxiv.org/abs/2612.45905)**
  Scientific ideation sets the direction of a research project and is the starting point of automated research systems. Existing methods either wrap the model in workflows that imit…
  <sub>👤 **Jie Tang · Tsinghua / Zhipu** | arXiv · 今天</sub>

- **[Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation](https://arxiv.org/abs/2612.46268)**
  Large Reasoning Models trained with reinforcement learning and long Chain-of-Thought supervision perform well on mathematics, formal logic, programming, and scientific tasks, but…
  <sub>💡 想法型 | arXiv · 今天</sub>

- **[Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices](https://arxiv.org/abs/2612.40754)**
  Reasoning models answer better when they spend more compute at inference: a larger model, a longer chain of thought, or several samples combined by voting. Advice on how to split…
  <sub>🔥 4 | HF Papers · 6 天前</sub>

- **[Learning Transferable Interaction Capabilities in Omni-modal LLMs](https://arxiv.org/abs/2612.31986)**
  Omni-modal large language models (Omni-LLMs) integrate vision, audio, and text for a joint understanding of multimodal content. However, multimodal understanding capabilities do n…
  <sub>🔥 14 | HF Papers · 11 天前</sub>


## 🤖 智能体 / Agent

- **[Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance](https://arxiv.org/abs/2612.42483)**
  Large language model (LLM) agents fall short in group workflows because single-user designs overlook distributed knowledge, diverging goals, and asymmetric decision authority. Tea…
  <sub>🔥 8 | 💡 想法型 | HF Papers · 4 天前</sub>

- **[Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents](https://arxiv.org/abs/2612.41890)**
  We introduce Chronicle and WavAgentBench, a unified data synthesis, post-training, and evaluation framework for voice agents that coordinate a real-time full-duplex front-brain wi…
  <sub>🔥 11 | HF Papers · 5 天前</sub>


## 🧰 Harness / 基建与评测

- **[SLA-UCB: Retargetable LLM Routing Under Request-Level Outcome Constraints](https://arxiv.org/abs/2612.43348)**
  Production LLM routers must satisfy service-level objectives that shift across tenants and incidents, including floors on quality, safety, or reliability and ceilings on cost or l…
  <sub>👤 **Shunyu Yao · Anthropic** | arXiv · 2 天前</sub>

- **[LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](https://arxiv.org/abs/2612.44721)**
  We introduce LLaDA3.0-Live, an open-source full-duplex speech-to-speech model integrating a streaming audio encoder, a 7.9B mixture-of-experts language backbone Thinker (1.3B acti…
  <sub>🔥 66 | HF Papers · 2 天前</sub>

- **[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)**
  Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-act…
  <sub>🔥 1 | arXiv · 昨天</sub>


## 👁️ 计算机视觉 / CV

- **[Sol-Attn2: Unifying Attention Sparsification and Quantization for Efficient Video Generation](https://arxiv.org/abs/2612.45446)**
  Diffusion Transformers are the foundation of video generation, yet their inference efficiency is bottlenecked by quadratic attention over long sequences. Attention sparsification…
  <sub>👤 **Song Han · MIT / NVIDIA** | arXiv · 昨天</sub>

- **[Extra Dimensions, Simpler Flows: Accelerating Flow Matching Training with Pretrained Visual Representations](https://arxiv.org/abs/2612.46178)**
  It is an effective strategy to accelerate the training of diffusion and flow-based generative models by jointly modeling image latent features and semantic representations extract…
  <sub>👤 **Ping Luo · HKU** | arXiv · 今天</sub>

- **[Lightning Vision: A Roadmap to the Accuracy-Efficiency Frontier of Reasoning Vision-Language Models through On-Policy Distillation](https://arxiv.org/abs/2612.46155)**
  Reasoning vision-language models (VLMs) can generate long reasoning traces while still misinterpreting image content. We build a roadmap for improving their accuracy and efficienc…
  <sub>👤 **Song Han · MIT / NVIDIA** | arXiv · 今天</sub>

- **[Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference](https://arxiv.org/abs/2612.45136)**
  Reward models are essential for evaluating and aligning visual generative models, and their reliability is largely determined by the preference data used to train them. Human pref…
  <sub>🔥 18 | HF Papers · 2 天前</sub>

- **[TerraWeld: Persistent 3D Worlds from Imperfect Generated Views](https://arxiv.org/abs/2612.42213)**
  World generation requires high-quality novel views as well as persistent 3D reconstructions that preserve scene structure and texture detail at novel viewpoints. We present TerraW…
  <sub>🔥 27 | HF Papers · 5 天前</sub>


## 🎨 多模态 / VLM

- **[Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation](https://arxiv.org/abs/2612.46308)**
  Robot-use agents place a vision-language model (VLM) inside the control loop, where long chains of thought slow each step and reinforcement learning (RL) is expensive. We introduc…
  <sub>👤 **Yuke Zhu · UT Austin / NVIDIA / Linxi Fan · NVIDIA GEAR / Song Han · MIT / NVIDIA** | arXiv · 今天</sub>

- **[Easier to Read, Easier to Draw: Selectively Shaping Generative Latent Space with Vision-Language Supervision](https://arxiv.org/abs/2612.44530)**
  The latent space of a VAE is crucial for diffusion model convergence. Existing methods seek to facilitate downstream diffusion training by enhancing latent semantics, but fail to…
  <sub>👤 **Jie Tang · Tsinghua / Zhipu** | arXiv · 昨天</sub>

- **[From In-Distribution to Out-of-Distribution: Rethinking Inference and RoPE in World-Action Models](https://arxiv.org/abs/2612.45950)**
  World-action models couple visual prediction and action generation through mixed video-action attention. We study two design choices governing this interaction: visual-token visib…
  <sub>👤 **He Wang · Peking University** | arXiv · 今天</sub>

- **[From Pixels to Sounds -- Towards Native Omni-Modal Understanding](https://arxiv.org/abs/2612.46057)**
  Omni-modal understanding requires jointly modeling modality-specific information and cross-modal relationships. While existing models typically rely on separate modality encoders,…
  <sub>👤 **Ziwei Liu · NTU** | arXiv · 今天</sub>


## 🦾 VLA / 视觉-语言-动作

- **[Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games](https://arxiv.org/abs/2612.43281)**
  Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments. V…
  <sub>👤 **Karthik Narasimhan · Princeton / Sierra** | arXiv · 2 天前</sub>

- **[BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](https://arxiv.org/abs/2612.46224)**
  High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment. Practical applications also demand high-quality task execution, effici…
  <sub>arXiv · 今天</sub>


## 🌍 世界模型 / World Models

- **[GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](https://arxiv.org/abs/2612.45408)**
  Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across i…
  <sub>👤 **Yu Qiao · Shanghai AI Lab** | 🔥 1 | arXiv · 昨天</sub>


## 🎯 强化学习 / 持续学习

- **[DAP-R2: Autoregressive Driving Policies via Reinforcement Learning and Test-Time Reflection](https://arxiv.org/abs/2612.43249)**
  Autoregressive modeling has emerged as a scalable paradigm for autonomous driving planning; however, supervised token prediction alone induces a misalignment between open-loop imi…
  <sub>👤 **Hang Zhao · Tsinghua** | arXiv · 2 天前</sub>

- **[Real-Time Computer Use Agents with Asymmetric Self-Play](https://arxiv.org/abs/2612.41976)**
  Computer-use agents (CUAs) increasingly solve complex tasks, but inference latency limits their use in interactive and real-time environments, which keeps changing while the agent…
  <sub>🔥 23 | HF Papers · 5 天前</sub>

- **[Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment](https://arxiv.org/abs/2612.45238)**
  Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling.…
  <sub>arXiv · 昨天</sub>

- **[What Survives Preemption? Validating LLM Post-Training Recovery Across Accelerators](https://arxiv.org/abs/2612.45686)**
  A preempted LLM post-training job can wait minutes for GPUs while another pool has capacity. A checkpoint may load on available hardware even if the learner cannot tell which save…
  <sub>💡 想法型 | arXiv · 昨天</sub>

- **[Reflection-Conditioned Teacher-Student Test-Time Reinforcement Learning](https://arxiv.org/abs/2612.46050)**
  Test-time reinforcement learning aims to adapt large language models on unlabeled queries using only self-generated reasoning trajectories. This setting is attractive when ground-…
  <sub>arXiv · 今天</sub>


---

<details>
<summary>📡 源状态与运行信息</summary>


**入选来源分布**：arXiv 19, HF Papers 8


**本轮出问题的源**（不影响其他源）：

- RSS Import AI: 抓取失败 (https://importai.substack.com/feed)
- 页面监控 Physical Intelligence Blog: 抓取失败 (https://www.physicalintelligence.company/blog)


**模式**：daily　**LLM 摘要**：off（未检测到 ANTHROPIC_API_KEY，已降级为纯摘要截断）

</details>
