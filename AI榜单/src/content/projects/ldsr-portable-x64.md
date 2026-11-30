---
title: "LDSR 便携工作台"
description: "Windows 上开箱即用的便携式 LDSR 配置与工作区"
publishDate: 2026-11-30
featured: false
githubUrl: "https://github.com/samlheath/ldsr-portable-x64"
githubStars: 330
githubOwner: "samlheath"
githubRepo: "ldsr-portable-x64"
category: "dev-tools"
tags: ["portable", "windows", "comfyui", "ollama"]
editorialScore: 2
deploymentRating: 3
vibeCodingRating: 2
commercialSummary: "这是一个面向 Windows 用户的便携式 LDSR 工作区安装包，帮助用户快速部署本地 AI 工具链（如 ComfyUI、Ollama），无需复杂配置。适合想在 Windows 上快速体验本地 AI 绘图或大模型的个人用户。"
vibeCodingPrompt: "1. 在 Windows 10/11 机器上，从项目 Release 页面下载 LDSR 便携包或使用一键安装命令。
2. 解压后，根据 README 检查 data/module.json 配置文件，确认版本和参数。
3. 启动 LDSR 主程序，验证界面能否正常打开。
4. 在 Claude Code 中创建一个脚本，调用 LDSR 的本地 API（如有）或直接操作其工作区文件，实现自动化任务，例如批量生成图像或调用 Ollama 模型。
5. 根据实际需求调整配置文件，并测试功能是否正常。"
pitfallGuide: "项目文档较简略，需自行探索具体功能。
注意仅支持 Windows 10/11 x64，其他系统无法运行。
安装包来源需谨慎，确保从官方 Release 下载。
配置文件修改前备份，避免破坏默认设置。
若需集成开发，需确认是否有开放 API 或命令行接口。"
targetAudience: ["独立开发者", "内容创作者", "AI 研究者"]
useCases: ["本地 AI 绘图环境快速搭建", "便携式大模型推理工作区", "Windows 下 ComfyUI 快速部署"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。LDSR — Standalone Windows 10/11 (x64) portable workspace, configuration profile, and setup package (v3.8.2).

> GitHub: [samlheath/ldsr-portable-x64](https://github.com/samlheath/ldsr-portable-x64) | ⭐ 330 | Python
