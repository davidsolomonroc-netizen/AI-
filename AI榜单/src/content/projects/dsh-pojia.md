---
title: "DSH破甲提示词管理工具"
description: "DeepSeek Harness 破甲提示词管理与多模式适配插件"
publishDate: 2026-12-28
featured: false
githubUrl: "https://github.com/joranemla/dsh-pojia"
githubStars: 458
githubOwner: "joranemla"
githubRepo: "dsh-pojia"
category: "dev-tools"
tags: ["jailbreak", "prompt-management", "deepseek", "plugin"]
editorialScore: 3
deploymentRating: 3
vibeCodingRating: 3
commercialSummary: "该工具帮助用户在 DeepSeek Harness 环境中集中管理破甲提示词模板，支持多模式切换、状态诊断和一键回滚，适合需要频繁调整模型行为策略的 AI 应用开发者或研究者使用。"
vibeCodingPrompt: "1. 克隆仓库并阅读教程文档，确认 Python 3.10+ 环境；2. 安装项目依赖并运行自测脚本验证环境；3. 在 Claude Code 中引用项目提供的提示词模板注册表，为你的 DeepSeek Harness 应用配置一个任务场景（如代码生成或对话）；4. 使用插件的中间件钩子在模型调用前注入预设配置；5. 通过状态诊断命令检查配置是否生效，并用一键回滚功能测试多模式切换；6. 将配置集成到你的 agent 工具链中，运行端到端测试。"
pitfallGuide: "确保 Python 版本为 3.10 及以上，否则依赖安装可能失败
破甲提示词可能违反模型服务条款，使用前需确认合规性
多模式切换后需运行状态诊断，避免配置未生效
内测版功能可能不稳定，生产环境建议使用稳定版
一键回滚前建议备份当前配置，防止误操作丢失设置"
targetAudience: ["AI 研究者", "独立开发者", "技术负责人"]
useCases: ["DeepSeek Harness 多场景提示词模板管理", "多 agent 管线的行为规则热切换", "提示词配置的版本回滚与诊断"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。DSH破甲：DSH 破甲提示词管理、多模式适配 / 状态诊断、一键回滚，v4.2.0，自测 100% 通过，实时最新版 + 内测版（免费）。 相关：DSH破甲, DSH jailbreak, DeepSeek Harness 破甲。

> GitHub: [joranemla/dsh-pojia](https://github.com/joranemla/dsh-pojia) | ⭐ 458 | Python
