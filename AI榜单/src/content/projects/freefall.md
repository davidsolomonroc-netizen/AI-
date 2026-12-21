---
title: "Freefall"
description: "开源语音+屏幕桌面智能体，支持任意大模型"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/walidboulanouar/freefall"
githubStars: 37113
githubOwner: "walidboulanouar"
githubRepo: "freefall"
category: "multimodal"
tags: ["desktop-agent", "voice-control", "computer-use", "multimodal"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Freefall 是一款开源的桌面语音与屏幕智能体，用户说话即可让 AI 理解屏幕内容并自动点击、操作应用，支持接入 OpenAI、Anthropic、Gemini 或本地模型。适合需要免手操作电脑的个人用户、客服与运营人员，以及希望低成本替代闭源桌面自动化方案的企业团队。"
vibeCodingPrompt: "1) 在 macOS 14+ Apple Silicon 上从 GitHub Releases 下载 Freefall 安装包并启动，授予屏幕录制、麦克风和辅助功能权限；2) 在设置中配置模型提供商（OpenAI/Anthropic/Gemini/OpenRouter 或本地 Ollama），填入 API Key；3) 用 Claude Code 打开项目仓库，阅读 src/ 下的 agent 与 MCP 相关模块，理解屏幕流与语音流的处理链路；4) 新建一个自定义 MCP 工具（如“打开指定网页并填写表单”），在工具注册处暴露给 Freefall；5) 用语音指令“打开浏览器搜索 XX 并截图”测试端到端流程，根据日志调整提示词与决策模型；6) 如需扩展，可参考现有工具实现编写新的屏幕操作插件并提交 PR。"
pitfallGuide: "仅支持 macOS 14+ Apple Silicon，Intel Mac 无法运行；Windows/Linux 仍为预览版且 MSI 未签名，需手动放行。
首次使用必须授予屏幕录制、麦克风和辅助功能权限，否则语音与点击功能会静默失败。
需要自备模型 API Key 或本地模型服务，未配置时无法启动核心功能。
屏幕流与语音流会持续上传到所选模型提供商，处理敏感信息前应确认数据合规与隐私策略。
语音指令模糊时智能体可能误操作，建议先在测试环境验证并限制其可操作的应用范围。"
targetAudience: ["独立开发者", "产品经理", "企业团队", "内容创作者"]
useCases: ["语音操控桌面应用完成重复点击与表单填写", "会议或演示时免手操作电脑", "为客服/运营人员提供屏幕辅助自动化", "接入本地模型构建隐私友好的桌面智能体"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.

> GitHub: [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | ⭐ 37113 | Python
