---
title: "AI中转站测评榜"
description: "实测对比AI API中转站价格与稳定性"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/getcheap-dev/get-cheap-ai"
githubStars: 634
githubOwner: "getcheap-dev"
githubRepo: "get-cheap-ai"
category: "data-analysis"
tags: ["ai-gateway", "api-pricing", "benchmark", "astro"]
editorialScore: 4
deploymentRating: 4
vibeCodingRating: 3
commercialSummary: "该项目聚合了多家AI API中转站的实测数据，帮助用户按模型型号比较可用率、稳定性和价格，避免踩坑。适合需要调用Claude、GPT等模型但不想直接对接官方、希望降低成本的独立开发者和小型团队。"
vibeCodingPrompt: "1. 克隆仓库并安装依赖：git clone https://github.com/getcheap-dev/get-cheap-ai && cd get-cheap-ai && npm install。2. 运行 npm run dev 启动 Astro 本地开发服务器，查看排行榜页面结构。3. 在 src 目录下找到数据源文件（JSON/Markdown），参考现有字段结构，添加你自己的中转站实测数据（模型名、可用率、稳定性、探针一致率、价格）。4. 修改页面组件，增加一个按价格排序的筛选器，让用户可按预算过滤线路。5. 运行 npm run build 生成静态站点，部署到 Vercel 或 Cloudflare Pages，并将官网链接替换为你自己的域名。"
pitfallGuide: "实测数据来自第三方 Folkbench，需自行核实数据时效性，避免依赖过期排名
中转站质量波动大，建议同时参考官方订阅价做对比，不要只看单一指标
项目本身是静态展示站，不提供 API 代理功能，不要误以为可以直接调用
模型名称和价格随官方更新频繁变动，使用前需检查数据归档日期
部署到生产环境前确认数据源文件的更新流程，避免手动维护成本过高"
targetAudience: ["独立开发者", "创业者", "技术负责人"]
useCases: ["选择性价比最高的AI API中转线路", "估算团队月度API调用成本", "对比不同模型在不同中转站的稳定性表现", "搭建自己的AI服务选型参考站点"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。AI中转站推荐｜API中转站测评排行榜

> GitHub: [getcheap-dev/get-cheap-ai](https://github.com/getcheap-dev/get-cheap-ai) | ⭐ 634 | Astro
