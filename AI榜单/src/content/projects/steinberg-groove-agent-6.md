---
title: "Groove Agent 6 鼓机工作站"
description: "Windows 鼓组工作站与节拍制作插件参考项目"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/shell-media478/steinberg-groove-agent-6"
githubStars: 189
githubOwner: "shell-media478"
githubRepo: "steinberg-groove-agent-6"
category: "other"
tags: ["audio-plugin", "drum-workstation", "vst", "music-production"]
editorialScore: 3
deploymentRating: 2
vibeCodingRating: 2
commercialSummary: "该项目是 Steinberg Groove Agent 6 鼓机插件的参考页面，帮助音乐制作人在 Windows 上了解鼓组加载、节奏编排和多输出混音流程。适合使用 DAW 的编曲者、节拍制作人和音频工程师参考。"
vibeCodingPrompt: "1. 克隆仓库并阅读 README 与 assets 目录，确认项目为参考文档而非可编译插件。2. 检查是否存在 Rust 源码、Cargo.toml 或 VST 构建脚本；若无，则将其定位为界面参考。3. 用 Claude Code 生成一个本地 HTML 页面，复刻 README 中的三步骤引导：加载鼓组、选择节奏型、分配多输出通道。4. 添加模拟的 pad 网格和输出路由面板，用 JavaScript 实现点击播放与通道切换的交互演示。5. 在页面中注明该项目为参考实现，不包含 Steinberg 官方音频引擎。"
pitfallGuide: "该项目主要是参考页面和文档，并非可编译的 Rust 音频插件，不要期待直接运行 VST。
README 中的下载链接指向 GitHub Pages，需警惕非官方分发渠道和潜在安全风险。
Topics 中混杂大量无关的 Steinberg 产品教程标签，检索时需过滤噪音。
项目名称与商业软件 Steinberg Groove Agent 6 高度相似，存在商标和版权合规风险。
若需真实音频功能，应使用官方插件或合法 SDK，而非依赖此仓库。"
targetAudience: ["内容创作者", "独立开发者", "技术负责人"]
useCases: ["音乐制作人快速了解鼓机插件工作流", "开发者参考音频插件 UI 交互设计", "教学演示中展示节奏编排与多输出混音概念"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Steinberg Groove Agent 6 is a drum workstation and beat production plugin for Windows. Supports acoustic and electronic kits, pattern sequencing and multi-output mixing.

> GitHub: [shell-media478/steinberg-groove-agent-6](https://github.com/shell-media478/steinberg-groove-agent-6) | ⭐ 189 | Rust
