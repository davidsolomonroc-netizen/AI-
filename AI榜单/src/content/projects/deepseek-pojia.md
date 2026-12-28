---
title: "DeepSeek 破甲提示词库"
description: "DeepSeek 提示词预设与破限规则，提升模型响应灵活性"
publishDate: 2026-12-28
featured: false
githubUrl: "https://github.com/zeeekh35k/deepseek-pojia"
githubStars: 937
githubOwner: "zeeekh35k"
githubRepo: "deepseek-pojia"
category: "other"
tags: ["prompt-engineering", "deepseek", "jailbreak", "llm"]
editorialScore: 3
deploymentRating: 4
vibeCodingRating: 4
commercialSummary: "该项目提供 DeepSeek 模型的提示词预设与边界放宽规则，帮助开发者在合规红队测试或创意写作场景中减少模型过度拒绝。适合需要定制 DeepSeek 行为的内容创作者、AI 应用开发者及安全测试人员。"
vibeCodingPrompt: "1. 克隆仓库并安装依赖（Python 3.10+）。2. 阅读 docs 目录下的教程文档，了解预设规则结构。3. 在 Claude Code 中创建一个 Python 脚本，导入项目提供的预设模块，初始化 DeepSeek API 客户端（使用环境变量 DEEPSEEK_API_KEY）。4. 调用预设中的系统提示词模板，构造对话请求，实现首轮 Max 模式与多轮重锚逻辑。5. 运行自测脚本验证 100% 通过，并将该流程封装为一个可复用的命令行工具或 FastAPI 服务。"
pitfallGuide: "使用前需确认所在地区及平台对提示词破限的合规要求，避免滥用。
API 密钥需通过环境变量管理，切勿硬编码在代码中。
预设规则可能随 DeepSeek 模型更新而失效，需定期关注 releases 更新。
冷启动预热和宿主清场逻辑需按文档顺序执行，否则效果可能打折。
自测 100% 通过仅代表项目内置用例，实际业务场景需自行验证边界行为。"
targetAudience: ["独立开发者", "AI 研究者", "内容创作者", "技术负责人"]
useCases: ["红队安全测试中的模型边界评估", "创意写作中减少模型过度拒绝", "定制 DeepSeek 对话风格与响应策略", "AI 应用开发中的提示词模板管理"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。deepseek破甲：DeepSeek 破甲提示词 / 预设 / 规则，首轮 Low 手选 Max、多轮重锚、冷启动预热 + 宿主清场，v4.2.0，自测 100% 通过。

> GitHub: [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) | ⭐ 937 | Python
