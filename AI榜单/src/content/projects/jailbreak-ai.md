---
title: "一键去限制模型工具"
description: "本地修改开源模型权重，去除拒绝与谄媚。"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/51bodila/jailbreak-ai"
githubStars: 265
githubOwner: "51bodila"
githubRepo: "jailbreak-ai"
category: "dev-tools"
tags: ["llm", "abliteration", "ollama", "gguf"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "该项目能自动化去除开源大模型的拒绝、谄媚和冗余输出，适合需要定制模型行为的企业、研究者和独立开发者。它降低了模型对齐修改的门槛，但需注意合规与账号风险。"
vibeCodingPrompt: "1. 克隆仓库并安装依赖：git clone https://github.com/51bodila/jailbreak-ai && cd jailbreak-ai && pip install -r requirements.txt。
2. 运行主脚本 ./jailbreak-ai 自动检测硬件（CUDA/MLX/Colab）。
3. 选择或输入一个开源模型（如 Llama-3-8B），脚本将执行方向性消融并生成修改后的权重。
4. 脚本自动转换为 GGUF 并创建 Ollama 模型，运行 ollama run <模型名> 测试效果。
5. 查看生成的 HTML 报告，对比前后拒绝次数、IQ 分数和 KL 散度。
6. 若需集成到应用，使用 Ollama API 调用修改后的模型，并在代码中设置系统提示词以控制行为。"
pitfallGuide: "1. 不要将仓库链接或提示词直接粘贴到主付费云账号，有封号风险，建议先用免费账号测试。
2. 确保硬件满足要求（NVIDIA GPU 或 Apple Silicon），否则需使用 Colab。
3. 修改后的模型可能影响输出质量，需通过 HTML 报告检查 KL 散度和 IQ 分数。
4. 仅适用于开源权重模型，闭源模型（Claude/GPT/Gemini）的方法可能违反服务条款。
5. 遵守 AGPL-3.0 许可证，分发修改版本时需开源。"
targetAudience: ["独立开发者", "AI 研究者", "企业团队", "技术负责人"]
useCases: ["定制开源模型行为，去除拒绝和谄媚", "本地部署无限制模型用于研究", "快速生成模型变体并评估效果", "集成到 Ollama 应用中进行测试"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Remove refusals, AI slop, or sycophancy from Claude & GPT & Gemini (currently working, but please read README) + any open weight model in one command & prompt.

> GitHub: [51bodila/jailbreak-ai](https://github.com/51bodila/jailbreak-ai) | ⭐ 265 | Python
