---
title: "Claude 中转站测评对比"
description: "实测对比各家 Claude API 中转站的价格与质量"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/getcheap-dev/get-cheap-claude"
githubStars: 637
githubOwner: "getcheap-dev"
githubRepo: "get-cheap-claude"
category: "other"
tags: ["api-pricing", "llm-evaluation", "claude-api", "ai-relay"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 3
commercialSummary: "这个项目汇总了多家 Claude API 中转站的实测数据，包括可用率、稳定性、回答一致率和价格，帮助用户避免花冤枉钱买到质量差的中转服务。适合需要调用 Claude API 但不想直接购买官方订阅的开发者、创业团队和 AI 应用搭建者。"
vibeCodingPrompt: "请帮我用这个项目的数据搭建一个 Claude API 中转站比价工具：1. 克隆 getcheap-dev/get-cheap-claude 仓库并阅读 README 中的实测数据表格；2. 用 Astro 创建页面，抓取或手动录入各中转站的可用率、稳定性、探针一致率和价格数据；3. 实现一个筛选器，允许按型号、价格区间、数据安全等级过滤；4. 添加一个对比视图，并排展示两家中转站的各项指标；5. 部署到 Vercel 或 Netlify 并生成可分享链接。"
pitfallGuide: "实测数据来自第三方探针，样本量有限，排名可能波动，不要只看单日结果
中转站价格和可用率随时变化，使用前需到官网核对最新数据
探针一致率低不等于不能用，但可能意味着模型被降智或混用，需谨慎
部分中转站数据安全等级为 0/4，涉及敏感数据时务必避开
项目本身是静态测评站，不提供 API 中转服务，不要误以为可以直接接入
"
targetAudience: ["独立开发者", "创业者", "技术负责人", "AI 研究者"]
useCases: ["选择性价比高的 Claude API 中转服务", "监控中转站可用率与模型质量变化", "为团队采购 API 服务时做对比决策", "评估不同中转站的响应一致性"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Claude API 中转测评｜AI中转站分组对比

> GitHub: [getcheap-dev/get-cheap-claude](https://github.com/getcheap-dev/get-cheap-claude) | ⭐ 637 | Astro
