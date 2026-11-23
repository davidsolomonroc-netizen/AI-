---
title: "PiBot 桌面智能体团队"
description: "本地优先的多智能体桌面协作平台"
publishDate: 2026-11-23
featured: false
githubUrl: "https://github.com/w01fb0ss/PiBot"
githubStars: 461
githubOwner: "w01fb0ss"
githubRepo: "PiBot"
category: "agent-framework"
tags: ["multi-agent", "local-first", "computer-use", "desktop"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "PiBot 让你在自己的电脑上组建一支 AI 智能体团队，它们能聊天、执行命令、编辑文件、浏览网页并操作电脑，所有敏感操作都需你批准。适合注重隐私、希望本地运行 AI 助手的个人用户和小团队。"
vibeCodingPrompt: "1. 从 GitHub Releases 下载并安装 PiBot 桌面应用（macOS/Windows/Linux），或从源码构建。
2. 启动应用，在设置中配置本地 Ollama 或 OpenAI API 密钥（数据保留在本地）。
3. 创建一个工作文件夹，并新建两个智能体：一个负责“代码审查”，一个负责“文档生成”。
4. 在群聊中同时邀请两个智能体，给出任务：“审查 src/ 下的 TypeScript 代码并生成 API 文档”。
5. 观察智能体协作过程，在需要执行命令或修改文件时批准操作。
6. 使用内置的例程（routines）功能，设置每日自动运行代码质量检查。"
pitfallGuide: "首次运行需配置模型后端（Ollama 或 OpenAI），否则无法对话。
电脑使用（computer use）功能需要授予辅助功能权限，macOS 需在系统设置中手动开启。
多智能体群聊可能产生循环对话，建议为每个智能体设定明确的职责边界。
本地模型性能有限，复杂任务建议使用 OpenAI 等云端模型（需权衡隐私）。
Android 版功能可能少于桌面版，跨平台协作需测试兼容性。"
targetAudience: ["独立开发者", "创业者", "技术负责人", "AI 研究者"]
useCases: ["本地自动化代码审查与文档生成", "多智能体协作完成日常办公任务", "隐私敏感的本地 AI 助手部署", "跨平台（桌面+移动）智能体工作流"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Open-source, local-first AI agent team for your desktop: multi-agent group chats, computer use, browser, MCP, routines and approvals. macOS, Windows, Linux + Android. Built on pi.

> GitHub: [w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) | ⭐ 461 | TypeScript
