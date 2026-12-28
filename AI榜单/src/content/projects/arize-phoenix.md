---
title: "Arize Phoenix 可观测平台"
description: "LLM 追踪与评估的开源可观测平台"
publishDate: 2026-12-28
featured: false
githubUrl: "https://github.com/orlovbeatriz211/arize-phoenix"
githubStars: 452
githubOwner: "orlovbeatriz211"
githubRepo: "arize-phoenix"
category: "dev-tools"
tags: ["llm-observability", "tracing", "evaluation", "debugging"]
editorialScore: 3
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Arize Phoenix 帮助 AI 团队追踪大模型调用链路、排查智能体失败原因，并在发布前做离线评估。适合使用 RAG 或 Agent 的工程团队，也适合需要透明度与可审计性的企业。"
vibeCodingPrompt: "使用 Claude Code 集成 Arize Phoenix：1) 在项目根目录创建虚拟环境并安装 phoenix 与 openinference 相关包；2) 启动本地 Phoenix 服务（如 phoenix serve 或 docker run arizephoenix/phoenix），确认 UI 可访问；3) 在 Python 应用入口用 phoenix.otel.register 初始化追踪，并配置 OpenTelemetry 导出到本地 Phoenix；4) 用 openinference-instrumentation-openai 等自动埋点包装 LLM 客户端，发起一次测试调用；5) 打开 Phoenix 界面验证 trace 与 span 已出现；6) 编写脚本从 Phoenix 拉取 trace 构建评估数据集，运行离线评估并输出指标报告。"
pitfallGuide: "1. 该项目 README 以 Windows 安装引导为主，实际部署需参考官方 Arize Phoenix 文档，避免使用非官方链接。
2. 追踪数据默认可能包含敏感 prompt，生产环境需配置脱敏与访问控制。
3. 本地 Phoenix 服务需确保端口与 OTLP 导出地址一致，否则 trace 不会出现。
4. 自动埋点依赖对应框架的 instrumentation 包，版本不匹配会导致 span 缺失。
5. 离线评估需提前准备数据集与评估器，避免直接在生产流量上跑全量评估。"
targetAudience: ["AI 研究者", "企业团队", "技术负责人", "数据分析师"]
useCases: ["调试 RAG/Agent 失败链路", "发布前离线评估与回归测试", "收集与整理评估数据集", "监控 LLM 调用延迟与成本"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Arize Phoenix; open-source LLM observability and evaluation platform; trace collection, span-level debugging, dataset curation and offline evals. ML and AI engineering teams.

> GitHub: [orlovbeatriz211/arize-phoenix](https://github.com/orlovbeatriz211/arize-phoenix) | ⭐ 452 | Rust
