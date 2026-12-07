---
title: "FreeLLMAPI Hub 免费大模型聚合网关"
description: "一个端点聚合87家免费LLM，Windows一键部署"
publishDate: 2026-12-07
featured: false
githubUrl: "https://github.com/ForceCarpenterHearth/freellmapi-hub"
githubStars: 213
githubOwner: "ForceCarpenterHearth"
githubRepo: "freellmapi-hub"
category: "dev-tools"
tags: ["llm-proxy", "openai-compatible", "self-hosted", "ai-gateway"]
editorialScore: 4
deploymentRating: 4
vibeCodingRating: 5
commercialSummary: "它把87个免费大模型服务的额度汇总到一个标准接口后面，让任何AI应用都能直接调用，无需逐个注册和管理密钥。适合想低成本试验AI功能的独立开发者、小团队和产品经理，在Windows上安装即用，还能自动切换故障服务商。"
vibeCodingPrompt: "1. 从 Releases 下载并安装 FreeLLMAPI-Hub-Setup-x64.exe，启动托盘应用，在仪表盘复制生成的本地 API Key。2. 在 Claude Code 中新建一个 Node.js 项目，安装 openai 包，将 baseURL 设为 http://localhost:4000/v1，apiKey 填入上一步的 Key。3. 编写一个命令行聊天脚本，调用 chat.completions.create，模型名可先用列表接口获取可用免费模型。4. 增加一个简单的 Web 前端（如 Express + 静态页），让用户输入问题并展示流式回复。5. 利用仪表盘的 token 消耗面板监控额度，并在代码中加入错误重试逻辑，依赖网关的自动故障转移。6. 最后用 Cursor 或 Continue 插件把该端点配置为自定义 OpenAI 兼容服务，直接在编辑器内使用。"
pitfallGuide: "免费服务商配额和政策可能随时变化，需定期查看仪表盘剩余额度\n首次启动需要联网拉取供应商列表，若失败请检查防火墙或代理设置\n本地 API Key 仅限本机使用，不要暴露到公网\n便携版配置和日志在程序目录，移动U盘时注意路径变化\n自动故障转移依赖30秒健康检查，极端情况下可能有短暂延迟"
targetAudience: ["独立开发者", "创业者", "产品经理", "技术负责人"]
useCases: ["快速为个人项目接入多模型AI能力", "在IDE中配置免费模型辅助编程", "搭建内部AI工具原型验证", "低成本运行聊天机器人或内容生成应用"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Community fork of FreeLLMAPI — 10 billion tokens per month across 87 free LLM providers behind one OpenAI-compatible /v1 endpoint, packaged as a portable Windows server and installer.

> GitHub: [ForceCarpenterHearth/freellmapi-hub](https://github.com/ForceCarpenterHearth/freellmapi-hub) | ⭐ 213 | 多种语言
