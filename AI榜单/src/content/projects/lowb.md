---
title: "Lowb AI 订阅比价雷达"
description: "聚合卡网与中转站行情，比价 AI 订阅与 API"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/xuliang2024/lowb"
githubStars: 876
githubOwner: "xuliang2024"
githubRepo: "lowb"
category: "other"
tags: ["price-comparison", "ai-agent", "cli", "monitoring"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Lowb 聚合 1400+ 卡网和 170+ API 中转站，实时对比 ChatGPT、Claude、Cursor 等 AI 订阅的最低价格、库存与可用率，并提供 90 天价格历史。适合需要批量采购 AI 账号或 API 额度的个人、团队和代理商，帮助避免被高价渠道坑骗。"
vibeCodingPrompt: "1. 克隆项目并安装依赖：git clone https://github.com/xuliang2024/lowb && cd lowb && npm install。2. 运行 npm run dev 启动本地开发服务器，访问 http://localhost:5173 查看比价页面。3. 在 Claude Code 中打开项目，阅读 README 的 CLI 章节，安装 lowb CLI（npm i -g lowb 或 npx lowb）。4. 使用 CLI 命令查询指定商品（如 lowb search \"ChatGPT Plus\" --sort price）获取最低价列表。5. 将 CLI 封装成定时任务脚本，每天抓取目标商品价格并写入本地 JSON，用于价格监控。6. 如需集成到自有应用，调用 lowb.cc 提供的 API 或解析 llms.txt 获取结构化数据，构建自定义比价面板。"
pitfallGuide: "1. 项目采用 Source-Available 许可，商用前需确认授权条款，避免直接二次分发。
2. 数据依赖外部卡网抓取，部分站点可能反爬或失效，价格与库存存在延迟，关键采购前需人工复核。
3. 比价结果涉及第三方账号交易，存在账号封禁、售后无保障等风险，建议优先选择有质保标记的渠道。
4. 本地部署需配置数据源与抓取频率，高频抓取可能触发目标站点封禁 IP。
5. CLI 与 Agent 集成时注意 API 限流和密钥管理，避免将敏感凭证写入公开仓库。"
targetAudience: ["独立开发者", "创业者", "企业团队", "技术负责人"]
useCases: ["AI 订阅批量采购前的跨渠道比价", "API 中转站可用率与价格监控", "AI Agent 自动查询最低价并下单", "团队内部 AI 工具成本分析与预算管理"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。AI 订阅卡网比价、自助小店行情与 API 中转站监控雷达（lowb.cc）：聚合 1,400+ 卡网/发卡站 39,500+ 商品报价，对比 ChatGPT Plus/Pro、Claude、Gemini、Grok、Cursor 有货最低价、90 天价格历史与 170+ API 中转站可用率，内置 AI Agent 采购 CLI。AI subscription & API relay price comparison tracker.

> GitHub: [xuliang2024/lowb](https://github.com/xuliang2024/lowb) | ⭐ 876 | TypeScript
