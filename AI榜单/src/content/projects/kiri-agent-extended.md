---
title: "Kiri 扩展版 AI 代理"
description: "基于 Rust 的社区扩展 AI 代理，支持多模型与记忆插件。"
publishDate: 2026-12-07
featured: false
githubUrl: "https://github.com/scarletdonorhovel/kiri-agent-extended"
githubStars: 208
githubOwner: "scarletdonorhovel"
githubRepo: "kiri-agent-extended"
category: "agent-framework"
tags: ["Rust", "AI Agent", "CLI", "MCP"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Kiri 扩展版是一个开源的 AI 代理工具，能帮助开发者在终端中快速调用多种大模型（如 GLM、DeepSeek）并管理长期记忆。适合需要高效编码辅助的独立开发者或技术团队，尤其对 Windows 用户友好。"
vibeCodingPrompt: "1. 从 GitHub Releases 下载 Windows 便携版 zip 并解压。
2. 运行 kiri.exe，使用 `kiri config provider set glm` 配置 GLM 模型并登录。
3. 在项目目录下启动 `kiri` 进入 TUI，输入自然语言指令如“创建一个 Python 脚本读取 CSV 并绘图”。
4. 利用 MCP 插件连接本地文件系统或数据库，让代理自动执行任务。
5. 通过 token 账本监控消耗，设置预算上限避免超支。"
pitfallGuide: "确保 Windows 10/11 x64 系统，便携版无需安装但需手动配置 PATH。
首次使用需登录模型提供商，GLM 等可能需要 API Key。
记忆插件需额外配置 SQLite 或端点，默认可能不启用。
MCP 客户端需自行搭建或连接现有服务器，非开箱即用。
社区 fork 更新可能滞后于上游，关注 Releases 获取最新功能。"
targetAudience: ["独立开发者", "技术负责人", "AI 研究者"]
useCases: ["终端内快速调用多模型进行代码生成与调试", "为 AI 代理添加长期记忆以保持上下文", "在 Windows 上搭建便携式 AI 编码助手", "通过 MCP 集成外部工具实现自动化工作流"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Extended community fork of kiri — the fast-growing open-source agent built in Rust, with extra provider support, memory plugins and a portable Windows build.

> GitHub: [scarletdonorhovel/kiri-agent-extended](https://github.com/scarletdonorhovel/kiri-agent-extended) | ⭐ 208 | 多种语言
