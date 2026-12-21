---
title: "最佳AI股票排名器"
description: "零API密钥的AI股量化评分筛选CLI工具"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/bharinosha/best-ai-stocks"
githubStars: 199
githubOwner: "bharinosha"
githubRepo: "best-ai-stocks"
category: "data-analysis"
tags: ["stock-screener", "quantitative-finance", "cli", "python"]
editorialScore: 3
deploymentRating: 5
vibeCodingRating: 4
commercialSummary: "这是一个开源命令行工具，用成长、盈利、动量、估值四个维度给美股AI相关公司打分排序，无需任何API密钥即可离线运行。适合对AI产业链感兴趣的个人投资者、量化初学者和金融内容创作者，用来快速获得机械化的候选名单，但不构成投资建议。"
vibeCodingPrompt: "1. 克隆仓库并运行 python -m best_ai_stocks rank --top 10 确认可运行；2. 阅读 core.py 理解四维百分位打分逻辑；3. 在 data/ai_stocks.csv 中追加或替换你关注的股票代码及财务字段；4. 用 Claude Code 新增一个子命令，把 rank 结果导出为带排名的 HTML 报告（含每个标的的 top driver 说明）；5. 增加 --watchlist 参数支持自定义股票池，并写单元测试验证打分边界；6. 可选：接入定时任务每日重跑并输出变化对比。"
pitfallGuide: "捆绑的16只股票快照是静态数据，时效性有限，需自行更新CSV才能反映最新行情
打分是相对百分位，股票池变化会改变所有标的分数，不可跨池直接比较
项目明确声明不构成投资建议，勿将排名当作买卖依据
仅支持Python 3.10+，依赖虽为标准库但需注意版本
添加ticker时字段必须与现有CSV列完全一致，否则解析会失败"
targetAudience: ["独立开发者", "数据分析师", "内容创作者", "AI 研究者"]
useCases: ["快速生成AI概念股候选名单", "金融科普文章或视频的数据素材", "学习量化打分与百分位排名方法", "作为自建选股工具的基础模板"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Best AI stocks — open-source ranker that scores US AI stocks on growth, profitability, momentum and valuation. No API key.

> GitHub: [bharinosha/best-ai-stocks](https://github.com/bharinosha/best-ai-stocks) | ⭐ 199 | Python
