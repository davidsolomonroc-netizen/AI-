---
title: "本地LLM推理加速技能"
description: "指导AI代理逐步优化本地LLM服务速度，覆盖解码、预填充、KV缓存等关键环节。"
publishDate: 2026-11-23
featured: false
githubUrl: "https://github.com/sybil-solutions/inference-optimisation-skill"
githubStars: 2021
githubOwner: "sybil-solutions"
githubRepo: "inference-optimisation-skill"
category: "dev-tools"
tags: ["inference-optimization", "llm-serving", "agent-skill", "benchmarking"]
editorialScore: 5
deploymentRating: 3
vibeCodingRating: 5
commercialSummary: "该项目提供一套系统化的方法，帮助AI代理自动优化本地大语言模型的推理速度，适用于任何硬件和量化方式。它适合需要部署私有LLM服务的企业团队和开发者，能在不更换硬件的情况下显著提升吞吐量和响应速度。"
vibeCodingPrompt: "1. 在Claude Code中加载该项目的SKILL.md文件作为技能。
2. 提供你的本地LLM服务配置（如模型、量化方式、硬件信息）。
3. 让Claude Code按照技能中的工作流：先计算理论性能上限，然后每次只改变一个参数，与交错控制组对比测量，记录所有结果。
4. 使用项目提供的基准测试脚本（如benchmark.py）运行测试，重点关注解码速度、预填充速度和KV缓存大小。
5. 根据测试结果，让Claude Code建议下一步优化方向（如启用推测解码、调整KV缓存、优化启动时间）。
6. 重复步骤3-5，直到达到满意的性能提升，并确保通过长上下文稳定性检查。"
pitfallGuide: "确保硬件和驱动支持所选推理引擎（如SGLang、vLLM）的特定后端（如XPU）。
每次只改变一个变量，避免同时调整多个参数导致无法归因性能变化。
注意内存上限，优化过程中需监控内存使用，避免OOM。
长上下文稳定性检查必不可少，优化后需验证模型在长上下文下的检索能力未下降。
基准测试需使用交错控制组，以消除系统波动的影响。"
targetAudience: ["独立开发者", "企业团队", "AI研究者", "技术负责人"]
useCases: ["本地LLM服务性能调优", "边缘设备上的模型部署优化", "多用户并发场景下的吞吐量提升", "长上下文应用（如文档问答）的延迟优化"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Agent skill for hill-climbing local LLM serving speed (decode, speculative decoding, prefill, KV, startup, TTFT) on any hardware and quantization

> GitHub: [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | ⭐ 2021 | Python
