---
title: "Mirabase"
description: "面向 AI Agent 的版本化文件与长期记忆共享引擎"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/mirabase/mirabase"
githubStars: 213
githubOwner: "mirabase"
githubRepo: "mirabase"
category: "agent-framework"
tags: ["agent-memory", "mcp", "knowledge-base", "self-hosted"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Mirabase 让多个 AI Agent 和人类团队在同一个空间里共享文件、知识库和长期记忆，并通过 Context Compiler 为每个 Agent 提供精准上下文。它适合需要让 Claude Code、Codex 等工具协同工作、并希望统一管理项目知识资产的开发团队和 AI 产品团队。"
vibeCodingPrompt: "请在本地用 Docker 启动 Mirabase（参考 README 的 one-container 方式），然后通过 MCP 将 Claude Code 连接到 Mirabase Space。接着创建一个新 Space，导入项目文档和代码注释作为知识源，配置一个 Agent 权限，让 Claude Code 在回答问题时自动检索该 Space 的长期记忆和文件版本。最后用 `mirabase web` 打开控制台，验证记忆图谱和来源文件是否正确关联，并测试一次跨 Agent 的上下文共享。"
pitfallGuide: "1. 首次部署需配置 PostgreSQL 和容器环境，非技术用户建议直接使用官方一键容器脚本。\n2. MCP 连接需要正确配置 API Key 和 Space 权限，权限过宽会导致 Agent 读取无关敏感文件。\n3. Context Compiler 的 token 优化效果依赖知识源质量，导入前应清理重复和过时文档。\n4. 本地开发时注意版本化文件存储路径和数据库迁移，升级前备份数据。\n5. 多 Agent 共享 Space 时需为每个客户端设置独立权限，避免记忆污染。"
targetAudience: ["独立开发者", "AI 研究者", "技术负责人", "企业团队"]
useCases: ["多 Agent 协同开发时共享项目上下文和长期记忆", "为 Claude Code/Codex 构建可检索的团队知识库", "自托管 AI 记忆服务并管理文件版本", "通过 MCP 让不同 AI 客户端访问同一份精准上下文"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Agentic Dropbox. Files in, memory out: people and AI agents share files, knowledge and memory in one place, and each agent gets precise context.

> GitHub: [mirabase/mirabase](https://github.com/mirabase/mirabase) | ⭐ 213 | TypeScript
