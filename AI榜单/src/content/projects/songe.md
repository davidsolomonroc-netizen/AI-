---
title: "Songe 本地模型自训练引擎"
description: "利用闲置算力，让你的本地模型从日常使用中自动学习进化"
publishDate: 2026-11-23
featured: false
githubUrl: "https://github.com/sous-labs/songe"
githubStars: 234
githubOwner: "sous-labs"
githubRepo: "songe"
category: "dev-tools"
tags: ["local-llm", "fine-tuning", "lora", "coding-agents"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Songe 让你的本地 AI 模型在你日常使用中悄悄学习：它会观察你的纠正、偏好和工具报错，在你不用电脑时自动训练模型。适合注重隐私、不想把数据传到云端、又希望 AI 越用越懂你的个人开发者和技术团队。"
vibeCodingPrompt: "1. 运行 `pip install songe` 或 `pipx install songe` 安装；2. 在 opencode 或任意 OpenAI 兼容工具中把本地模型接入 Songe；3. 正常使用编码 Agent 完成日常工作，Songe 会在后台记录工具结果、报错和你的纠正；4. Agent 空闲时运行 `songe dream --quick` 生成偏好指令版本，或 `songe dream --deep` 进行 LoRA 微调；5. 用 `songe versions` 查看历史版本，`songe rollback` 一键回退；6. 配合 MLX（Apple Silicon）或 CUDA 环境运行效果最佳。"
pitfallGuide: "需要本地已部署可运行的 LLM 及推理环境，纯新手需先解决模型部署
Deep Dream 训练依赖空闲算力和足够内存，低配机器建议只用 Quick Dream
目前主要适配 Apple Silicon/MLX，其他平台需确认 CUDA 支持情况
训练数据来自本地交互记录，首次使用需积累一定对话量才有明显效果
版本回退机制虽安全，但建议定期备份原始模型权重"
targetAudience: ["独立开发者", "AI 研究者", "技术负责人"]
useCases: ["让本地编码 Agent 学习个人代码风格和常用工具链", "在隐私敏感场景下持续优化本地模型而不上传数据", "利用夜间闲置算力对本地模型做 LoRA 微调蒸馏"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。A training engine for your local model, using your idle compute

> GitHub: [sous-labs/songe](https://github.com/sous-labs/songe) | ⭐ 234 | Python
