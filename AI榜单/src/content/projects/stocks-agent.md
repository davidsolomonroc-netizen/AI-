---
title: "风险感知美股交易智能体"
description: "LLM 交易智能体基准测试与实盘框架"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/yyexee/stocks-agent"
githubStars: 200
githubOwner: "yyexee"
githubRepo: "stocks-agent"
category: "agent-framework"
tags: ["trading-agents", "llm-benchmark", "finance", "mcp"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "该项目提供了一套面向美股的风险感知 AI 交易智能体，能结合宏观日历、VIX 恐慌指数和新闻验证来辅助买卖决策，并附带 LLM 交易能力排行榜和防未来函数的新闻回测。适合量化研究者、独立开发者以及希望用 AI 辅助投资分析的团队使用，但需自备新闻数据源或 API 密钥。"
vibeCodingPrompt: "1. 克隆项目并安装依赖：git clone https://github.com/yyexee/stocks-agent && cd stocks-agent && pip install -e .
2. 阅读 README 的 Quick start 部分，配置环境变量（如新闻 API key、券商 paper trading 凭证）。
3. 用 Claude Code 打开项目，让它解释 agents/ 目录下的风险控制逻辑（30% 现金底线、VIX 分区、财报检查）。
4. 基于现有 agent 模板，创建一个自定义策略：例如“仅在 VIX>25 且 FOMC 前 3 天不买入，新闻交叉验证通过后逢低买入 SPY”。
5. 通过 MCP 将 agent 接入 Claude Desktop，让它能查询宏观日历和新闻验证结果。
6. 先用 paper trading 模式回测 2020/2022 冻结市场，确认无未来函数后，再接入券商模拟盘运行。"
pitfallGuide: "新闻数据需自备：项目不附带受版权保护的新闻，需用 SEC 8-K 免费数据或自购 API key，否则回测无法运行。
回测结果不等于实盘收益：冻结市场仅覆盖 2020、2022、2026 三个区间，过拟合风险高，务必用样本外数据验证。
券商接入需谨慎：支持 10 家券商但 live trading 涉及真实资金，先用 paper trading 跑通全流程。
LLM 调用成本：多模型多 seed 回测会产生大量 API 费用，建议先用小样本和低成本模型调试。
依赖环境较多：涉及 MCP、券商 SDK 和金融数据源，Python 版本和依赖冲突需提前检查。"
targetAudience: ["AI 研究者", "独立开发者", "数据分析师", "技术负责人"]
useCases: ["评估不同 LLM 在美股交易决策中的表现与风险控制能力", "搭建带宏观日历和新闻验证的 AI 辅助投资分析工具", "通过 MCP 将交易智能体接入 Claude 等助手进行交互式研究", "用防未来函数的新闻回测框架验证交易策略"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。stocks agent — a benchmark and leaderboard for LLM trading agents on US stocks, with news replayed by the minute it was published.

> GitHub: [yyexee/stocks-agent](https://github.com/yyexee/stocks-agent) | ⭐ 200 | Python
