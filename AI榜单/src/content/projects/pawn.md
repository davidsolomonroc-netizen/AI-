---
title: "Pawn 微型国际象棋 Transformer"
description: "0.94M 参数无搜索象棋模型，解谜率达 74.6%"
publishDate: 2026-12-07
featured: false
githubUrl: "https://github.com/d3xvn/pawn"
githubStars: 191
githubOwner: "d3xvn"
githubRepo: "pawn"
category: "other"
tags: ["chess", "transformer", "llm", "game-ai"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Pawn 是一个极小的国际象棋 AI 模型，无需复杂搜索就能达到约 2000 分的棋力，适合教育、游戏开发或 AI 研究场景，让非技术用户也能快速体验和集成轻量级棋类智能。"
vibeCodingPrompt: "1. 克隆项目仓库并安装 Python 依赖（参考 README 的安装步骤）。
2. 下载预训练模型权重和 Lichess 评估数据集（如有提供）。
3. 运行示例脚本，用模型对给定棋盘局面进行预测，输出最佳走法。
4. 使用 Flask 或 FastAPI 搭建一个简单的 Web 接口，接收 FEN 字符串并返回模型建议的走法。
5. 构建一个前端页面，展示棋盘和模型走法，实现人机对弈演示。"
pitfallGuide: "模型需要特定格式的棋盘输入，注意 FEN 字符串的合法性。
推理时需确保环境已安装正确版本的 PyTorch 和依赖库。
模型棋力有限，不适合高强度对弈，建议用于演示或教学。
若需训练自定义模型，需准备大量计算资源和 Stockfish 评估数据。"
targetAudience: ["AI 研究者", "独立开发者", "教育工作者"]
useCases: ["国际象棋教学工具", "轻量级棋类游戏 AI", "Transformer 模型研究案例"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。A 0.94M-parameter chess transformer that plays without search: 74.6% on DeepMind's puzzle benchmark

> GitHub: [d3xvn/pawn](https://github.com/d3xvn/pawn) | ⭐ 191 | Python
