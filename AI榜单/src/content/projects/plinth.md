---
title: "Plinth 本地大模型一键推理"
description: "Windows 一键运行本地大模型并暴露 OpenAI 兼容 API"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/Scorp1o117/plinth"
githubStars: 131
githubOwner: "Scorp1o117"
githubRepo: "plinth"
category: "dev-tools"
tags: ["local-llm", "openai-api", "windows", "rust"]
editorialScore: 4
deploymentRating: 4
vibeCodingRating: 4
commercialSummary: "Plinth 让非技术用户在 Windows 上点选 Hugging Face 模型即可本地运行，并自动选择最优推理引擎、提供 OpenAI 兼容接口。适合希望数据不出本机、又不想折腾命令行和依赖的团队与个人。"
vibeCodingPrompt: "1. 从 GitHub Releases 下载并安装 Plinth Windows x64 版本。2. 启动应用，在模型列表中选择一个 GGUF 模型（如 Qwen2.5-7B-Instruct）并点击运行，等待自动下载与加载。3. 在界面中确认本地 API 地址（通常为 http://127.0.0.1:端口/v1）和模型名称。4. 用 Claude Code 或 Cursor 新建项目，安装 openai Python SDK，将 base_url 指向该本地地址、api_key 设为任意字符串。5. 编写一个简单的聊天脚本，调用 /v1/chat/completions 接口，验证本地模型可正常回复。6. 基于该接口搭建一个本地知识库问答或代码助手小应用，并测试断网环境下仍可运行。"
pitfallGuide: "1. 需要 Windows 10/11 x64 或 Ubuntu 24.04+/Debian 13+，旧版 Linux 可能无法运行。
2. 模型下载体积大，确保磁盘空间充足且网络稳定，首次加载可能较慢。
3. 显存不足时自动回退到 CPU 会显著变慢，建议根据显卡选择合适量化等级的 GGUF 模型。
4. 本地 API 默认仅监听本机，如需局域网访问需自行调整配置并注意安全。
5. 不同模型对上下文长度和提示词格式敏感，切换模型后需重新测试参数。"
targetAudience: ["独立开发者", "创业者", "产品经理", "企业团队", "内容创作者"]
useCases: ["本地隐私敏感的文档问答与摘要", "离线环境下的代码辅助与原型开发", "为现有应用快速接入 OpenAI 兼容本地模型", "个人知识库与写作助手"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。One-click local LLM inference for Windows: pick a Hugging Face model, Plinth picks the engine (llama.cpp, Strata, PolyStrata, Basalt) and serves an OpenAI-compatible API

> GitHub: [Scorp1o117/plinth](https://github.com/Scorp1o117/plinth) | ⭐ 131 | Rust
