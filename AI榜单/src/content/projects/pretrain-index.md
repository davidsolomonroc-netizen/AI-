---
title: "预训练知识图谱索引"
description: "面向 AI 智能体的预训练技术知识库与轻量图谱"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/Sudhendra/pretrain-index"
githubStars: 1325
githubOwner: "Sudhendra"
githubRepo: "pretrain-index"
category: "other"
tags: ["knowledge-base", "mcp-server", "llm-pretraining", "knowledge-graph"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 5
commercialSummary: "它把基础模型预训练的 354 份技术规范、1450 条关联边和 24 家前沿实验室的算力情报整理成可被 AI 直接调用的知识库，帮团队快速定位某项预训练技术的原理、坑点与关联方法。适合 AI 研究者、模型训练工程师和需要做技术选型的团队使用。"
vibeCodingPrompt: "1. 在 Claude Code 中连接远程 MCP 服务：https://pretrain-index.pages.dev/mcp，或克隆仓库后运行本地 MCP Server。2. 让 Claude 调用 MCP 工具检索「MoE 路由」相关规范，读取返回的 spec 正文、cited observations 和 synergizes_with/requires 边。3. 基于检索结果，让 Claude 生成一份技术选型报告：列出候选技术、依赖关系、已知代码与论文不一致的坑点，以及 100 步 smoke test 建议。4. 若需自建应用，用 REST/Scalar API（/docs/）拉取图谱数据，用 TypeScript 写一个前端页面，展示节点与边的可视化关系图。5. 最后让 Claude 把报告导出为 Markdown，并附上来源链接与验证日期。"
pitfallGuide: "远程 MCP 端点依赖 Cloudflare Pages 托管，网络受限环境需改用本地克隆或 REST API\n知识库内容更新频繁，引用数据时务必核对 live-verified 来源与日期，避免使用过期结论\n图谱边为类型化关系（synergizes_with/conflicts_with 等），解析时需按类型过滤，不要当作普通邻接表\n本地运行需要 Node/TypeScript 环境，非技术用户建议直接用在线站点和 MCP 端点\n部分实验室信息标注截至 2026 年 12 月，属于前瞻性内容，商业决策前需二次验证"
targetAudience: ["AI 研究者", "技术负责人", "独立开发者", "企业团队"]
useCases: ["预训练技术选型与方案调研", "为 AI 编程助手接入领域知识库（MCP）", "构建预训练方法关系图谱可视化应用", "跟踪前沿实验室算力与训练基础设施情报"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Markdown-first pre-training knowledge base & lite-graph: 354 specs, 1,450 edges, 24 frontier lab fleets, 1,104 live-verified sources, REST/Scalar API & MCP

> GitHub: [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | ⭐ 1325 | TypeScript
