---
title: "SleepyToken"
description: "睡眠中自动消耗闲置AI额度，把笔记里的点子变成项目"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/erkamyaman/sleepytoken"
githubStars: 1497
githubOwner: "erkamyaman"
githubRepo: "sleepytoken"
category: "workflow-automation"
tags: ["ai-agents", "automation", "cli", "rust"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "SleepyToken 能自动利用你夜间未用完的 AI 额度，读取你的笔记和会话记录，挑选你一直没空做的点子，让编码智能体在后台帮你把项目做出来。适合经常有大量 AI 额度闲置、又有很多想法没时间落地的独立开发者和内容创作者。"
vibeCodingPrompt: "1. 安装：用 `cargo install sleepytoken` 或 `npm install -g sleepytoken` 安装 CLI，运行 `sleepytoken --help` 确认可用。2. 配置：运行 `sleepytoken init`，按提示填入你的 AI 服务 API Key（如 Claude、Codex、Gemini 等），并指定笔记目录（如 Obsidian 或 Markdown 文件夹）和项目输出目录。3. 准备素材：在笔记目录里写 2-3 条具体的项目想法，每条包含目标、技术栈和验收标准。4. 试运行：执行 `sleepytoken run --dry-run` 查看它会挑选哪些想法、计划如何执行，确认无误后去掉 `--dry-run` 正式运行。5. 设置定时：用 cron 或系统计划任务在凌晨 2-3 点自动触发 `sleepytoken run`，让它在额度重置前消耗剩余 token。6. 检查产出：第二天早上查看输出目录中的代码和日志，对生成的项目做人工审查和合并。"
pitfallGuide: "1. 先跑 --dry-run 确认它挑选的想法和计划，避免夜间自动执行产生意外代码或费用。
2. 笔记中的想法要写清验收标准，否则智能体可能生成大量无用代码。
3. 注意 API 额度和计费方式，确认夜间运行不会超出预算或触发额外费用。
4. 生成的项目务必人工审查后再合并，不要直接部署到生产环境。
5. 定时任务需确保机器保持唤醒和网络畅通，否则任务会静默失败。"
targetAudience: ["独立开发者", "内容创作者", "创业者", "技术负责人"]
useCases: ["夜间自动把笔记中的产品点子生成可运行原型", "利用闲置 AI 额度批量生成代码草稿和文档", "为个人知识库中的待办想法自动创建项目脚手架", "在额度重置前自动消耗剩余 token 做探索性开发"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

> GitHub: [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | ⭐ 1497 | Rust
