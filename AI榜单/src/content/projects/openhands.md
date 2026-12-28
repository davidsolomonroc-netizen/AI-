---
title: "Openhands终端编程代理"
description: "开源AI编程代理，支持沙箱执行与多步任务规划"
publishDate: 2026-12-28
featured: false
githubUrl: "https://github.com/adelcetin/openhands"
githubStars: 451
githubOwner: "adelcetin"
githubRepo: "openhands"
category: "agent-framework"
tags: ["AI coding agent", "Rust", "sandbox", "CLI"]
editorialScore: 3
deploymentRating: 2
vibeCodingRating: 4
commercialSummary: "Openhands 是一个开源的 AI 编程代理，能自动完成依赖升级、修复 CI、重构代码等重复性开发任务。适合需要自动化软件变更的开发者和小型技术团队使用。"
vibeCodingPrompt: "1. 克隆仓库并按照 README 安装 Rust 工具链和项目依赖。2. 配置 LLM API 密钥（如 OpenAI 或 Anthropic）。3. 在项目根目录运行构建命令，确认 CLI 可执行。4. 用 Claude Code 打开项目，阅读 agent 核心模块和任务规划逻辑。5. 创建一个测试仓库，让 Openhands 执行一个简单任务（如修复 lint 错误），观察沙箱执行和 diff 输出。6. 根据输出调整提示词或配置，集成到日常工作流中。"
pitfallGuide: "项目 README 偏向营销页面，实际安装步骤可能不完整，需仔细查看源码和 release 说明。
Rust 项目编译时间较长，首次构建可能需要 10 分钟以上，且需要稳定的网络下载依赖。
作为开源替代品，功能成熟度可能不及原版 Openhands，建议先在测试仓库验证。
Windows 平台支持是重点，但跨平台兼容性需自行确认。
沙箱执行依赖本地环境配置，非技术用户可能遇到权限或依赖问题。"
targetAudience: ["独立开发者", "技术负责人", "企业团队"]
useCases: ["自动化依赖升级和 CI 修复", "批量重构旧代码或端点处理器", "在本地沙箱中安全执行多步编程任务", "作为 CLI 工具集成到开发工作流中"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Openhands; open-source AI coding agent for terminal and desktop workflows; sandboxed execution, repo-aware edits and multi-step task planning. Developers automating software changes.

> GitHub: [adelcetin/openhands](https://github.com/adelcetin/openhands) | ⭐ 451 | Rust
