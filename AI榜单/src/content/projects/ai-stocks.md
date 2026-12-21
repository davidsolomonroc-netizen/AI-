---
title: "AI股票因子评分器"
description: "基于成长、动量、估值因子对AI股票进行可解释排名"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/vunokfertoas/ai-stocks"
githubStars: 394
githubOwner: "vunokfertoas"
githubRepo: "ai-stocks"
category: "data-analysis"
tags: ["stock-ranking", "factor-analysis", "cli", "fintech"]
editorialScore: 3
deploymentRating: 4
vibeCodingRating: 4
commercialSummary: "这是一个开源的AI股票评分工具，通过成长性、动量和估值三个维度对英伟达、AMD、微软等AI相关股票进行量化排名，并给出可解释的因子得分。适合个人投资者、金融科技开发者或数据分析师用于快速了解AI板块股票的相对强弱，但仅作教育参考，不构成投资建议。"
vibeCodingPrompt: "使用 Claude Code 搭建一个基于 ai-stocks 的股票评分看板应用。步骤：1) 克隆仓库并安装依赖：git clone https://github.com/vunokfertoas/ai-stocks && cd ai-stocks && pip install -r requirements.txt；2) 运行 python -m ai_stocks rank 查看默认排名输出，并阅读源码了解评分逻辑与CSV快照格式；3) 编写一个 Python 脚本调用项目模块，读取 bundled snapshot CSV，计算并输出 JSON 格式的股票评分结果；4) 用 Streamlit 或 Flask 搭建一个简单网页，展示排名表格、因子得分柱状图，并支持按 ticker 搜索；5) 增加一个自定义 CSV 上传功能，允许用户替换快照数据重新评分；6) 添加免责声明，并确保所有输出标注为教育用途。"
pitfallGuide: "数据来自内置快照CSV，非实时行情，评分可能过时，需定期更新数据源
评分基于简单百分位加权，未考虑行业差异和宏观因素，结果仅供教育参考
项目声明不构成投资建议，切勿直接用于实盘交易决策
依赖 Python 环境，非技术用户需先安装 Python 和 pip
仓库较新且星数有限，代码质量和维护持续性需自行评估"
targetAudience: ["独立开发者", "数据分析师", "产品经理", "金融科技创业者"]
useCases: ["快速对比AI板块股票相对强弱", "搭建个人股票评分看板", "学习因子评分与可解释量化分析", "作为金融数据应用的原型基础"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。ai stocks ranker: open-source Python CLI scoring NVIDIA, AMD, Broadcom, Microsoft, Meta and other AI names on growth, momentum and valuation with explainable factor scores from a bundled snapshot CSV.

> GitHub: [vunokfertoas/ai-stocks](https://github.com/vunokfertoas/ai-stocks) | ⭐ 394 | Python
