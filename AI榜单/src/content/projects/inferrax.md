---
title: "Inferrax：Mac 本地大模型引擎"
description: "用 Rust 和 Metal 在苹果芯片上本地运行 95B 大模型"
publishDate: 2026-12-28
featured: false
githubUrl: "https://github.com/erfanzar/inferrax"
githubStars: 1006
githubOwner: "erfanzar"
githubRepo: "inferrax"
category: "dev-tools"
tags: ["Rust", "Apple Silicon", "LLM Inference", "OpenAI API"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Inferrax 让苹果电脑用户无需云端、无需 Python，就能在本地运行百亿级参数的大模型，并兼容 OpenAI/Anthropic 接口。它适合注重数据隐私、希望降低 API 成本的个人开发者和中小团队。"
vibeCodingPrompt: "请使用 Inferrax 在 macOS 上搭建一个本地 LLM 服务：1. 先确认系统为 Apple Silicon 且安装 Rust 工具链；2. 克隆仓库并执行 cargo build --release --locked；3. 运行 ./target/release/inferrax --model lmstudio-community/Qwen4-35B-A3B-MLX-4bit --max-model-len 131k 启动服务；4. 用 curl 调用 OpenAI 兼容接口 /v1/chat/completions 验证；5. 再执行 inferrax launch claude 或 launch codex 接入 Claude Code/Cursor，实现本地模型编程助手。"
pitfallGuide: "仅支持 Apple Silicon macOS，Intel Mac 和 Windows/Linux 无法使用
M1-M4 硬件覆盖仍在加固，建议先在 M5 或 M2 Pro 上测试
首次运行需下载模型权重，注意预留磁盘空间和网络时间
需要 Rust 工具链，非技术用户建议先用预编译版本或按 README 逐步操作
Metal 4.1 特性依赖较新 macOS，旧系统可能回退到较慢路径"
targetAudience: ["独立开发者", "AI 研究者", "技术负责人", "创业者"]
useCases: ["本地隐私敏感的 LLM 推理与聊天服务", "为 Claude Code/Cursor 提供本地模型后端", "低成本替代云端 OpenAI/Anthropic API", "在 Apple Silicon 上实验 MoE 大模型推理"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Independent Rust + Metal 4.1 LLM inference and serving engine for Apple Silicon — runs 95B MoE models in ~23 GiB RAM

> GitHub: [erfanzar/inferrax](https://github.com/erfanzar/inferrax) | ⭐ 1006 | Rust
