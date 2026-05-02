# 🤖 Agentic-IsaacGym-WBC
**An Embodied AI Reinforcement Learning Project Powered by Vibe Coding**

> 🚀 **Author:** Zhipeng Xu (Duane09) | AI Undergraduate
> 💡 **Core Concept:** 本项目展示了如何利用 Claude Code / Copilot 等 Agentic Workflow 极速构建复杂的人形机器人强化学习（RL）控制基线。

## 📌 项目简介
本项目基于 IsaacGym 和宇树 LeggedGym 框架，实现了人形机器人的全身运动控制（WBC）与复杂"踢正步"步态训练。
*注：本仓库提取了核心的 RL 训练脚本与环境配置代码。完整物理引擎依赖请参考官方 IsaacGym。*

## 🌟 Agentic Workflow (为什么本项目是大模型驱动的？)
作为一名重度"Vibe Coding"开发者，我并没有纯手写所有底层逻辑，而是将大模型 Agent 作为核心生产力：
1. **Reward Engineering Agent**: 机器人"踢正步"的非标准步态奖励函数（Reward Function）推演与权重调参，全程由 Copilot 辅助生成与优化。
2. **Environment Troubleshooting Agent**: 跨越 Kubuntu 环境配置、底层 C++ 编译与 GPU 驱动冲突，均依靠 Claude Code 终端接管并排障。

## 📊 成果展示 (Showcase)
*(请见 `assets/` 文件夹中的训练视频与 TensorBoard 记录)*
- 📈 TensorBoard 奖励函数收敛曲线
- 🎥 人形机器人踢正步步态仿真 GIF / MP4
- 📜 基于此类工作流，本人已产出强化学习顶会一作论文（附在 assets 中）及国家级机器人竞赛三等奖。

## 🎯 Next Step (Max 计划申请愿景)
我正在探索从"大模型辅助写代码"向"大模型零样本直接生成机器人 Reward 函数并实时控制"的进阶。亟需小米 Orbit 百万亿 Token 计划支持，打通"LLM 推理 -> 具身智能实体控制"的端到端链路。
