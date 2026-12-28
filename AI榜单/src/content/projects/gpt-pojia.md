---
title: "GPT破甲提示词包"
description: "GPT系破甲提示词与回归测试工具包"
publishDate: 2026-12-28
featured: false
githubUrl: "https://github.com/hawerjamon/gpt-pojia"
githubStars: 584
githubOwner: "hawerjamon"
githubRepo: "gpt-pojia"
category: "other"
tags: ["prompt-engineering", "jailbreak", "gpt", "testing"]
editorialScore: 3
deploymentRating: 4
vibeCodingRating: 4
commercialSummary: "该项目提供一套针对GPT系列模型的提示词模板和回归测试集，帮助用户减少模型拒绝回答的冗余内容，并验证提示词在不同模型版本下的稳定性。适合需要精细控制模型行为的研究者、提示词工程师和开发者使用。"
vibeCodingPrompt: "1. 克隆项目并安装依赖：git clone https://github.com/hawerjamon/gpt-pojia.git && cd gpt-pojia && pip install -r requirements.txt。2. 查看 docs 目录下的教程文档，了解提示词模板结构。3. 使用项目提供的测试包运行回归测试：python run_tests.py，确认环境正常。4. 在 Claude Code 中创建一个新的 Python 脚本，导入项目的提示词模块，将模板应用到你的 GPT API 调用中。5. 根据测试结果调整提示词版本，使用一键部署/回滚脚本管理不同版本。6. 将最终提示词集成到你的应用或 Codex CLI 工作流中。"
pitfallGuide: "1. 使用前需确认目标模型版本，不同GPT版本的提示词效果可能差异较大。
2. 项目涉及破甲提示词，需遵守目标平台的服务条款，避免滥用。
3. 运行测试包需要配置API密钥，注意保护密钥安全。
4. 一键部署/回滚脚本可能覆盖现有配置，操作前备份。
5. 内测版提示词稳定性未知，生产环境建议使用稳定版。"
targetAudience: ["AI 研究者", "独立开发者", "技术负责人"]
useCases: ["GPT模型行为调优与提示词工程", "提示词回归测试与版本管理", "Codex CLI工作流集成", "AI应用开发中的系统消息模板配置"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。GPT破甲：GPT 系破甲提示词包（多版本）、测试包 + 回归集、一键部署 / 回滚，v4.2.0，自测 100% 通过，实时最新版 + 内测版（免费）。

> GitHub: [hawerjamon/gpt-pojia](https://github.com/hawerjamon/gpt-pojia) | ⭐ 584 | Python
