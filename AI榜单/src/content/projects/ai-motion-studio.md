---
title: "AI 动态图形工作室"
description: "为编码代理提供 38 款开源视频、3D 与音频工具的统一控制台"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/gmidave/ai-motion-studio"
githubStars: 289
githubOwner: "gmidave"
githubRepo: "ai-motion-studio"
category: "workflow-automation"
tags: ["motion-graphics", "coding-agents", "3d", "video-editing"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 5
commercialSummary: "该项目将 38 款开源视频、3D、音频工具整合成一套面向 AI 编码代理的配置与脚本，让用户通过自然语言指令即可完成动态图形、3D 建模、视频剪辑和配音等制作流程。适合内容创作者、独立开发者和营销团队快速产出高质量视觉素材，无需手动配置复杂工具链。"
vibeCodingPrompt: "1. 克隆仓库并运行 ./setup/install.sh --check 检查环境。2. 运行 ./setup/install.sh core 安装核心工具（HyperFrames、Remotion、FFmpeg）。3. 将 AGENTS.md 和 CLAUDE.md 复制到你的项目根目录，让 Claude Code 自动读取路由规则。4. 在 templates/ 下选择一个模板（如 Remotion 或 Three.js）作为起点。5. 向 Claude Code 描述你要制作的视频或 3D 场景，例如“用 Remotion 制作一个 15 秒的产品介绍动画，包含标题、转场和背景音乐”。6. 运行 pipelines/ 中的脚本完成字幕、母带处理和导出。7. 如需 3D 建模，配置 mcp/mcp-config.example.json 启用 Blender MCP。"
pitfallGuide: "不要一次性安装全部 38 个工具，先从 core 配置开始，按需扩展。
部分工具依赖 CUDA 或特定系统环境，安装前务必运行 --check 确认兼容性。
注意混合许可证（GPL/非商业），商用前需逐一核查各工具授权。
模板和技能文件需与代理配置同步更新，避免路由规则失效。
首次运行 pipelines 脚本前，确认 FFmpeg 等基础依赖已正确安装。"
targetAudience: ["内容创作者", "独立开发者", "产品经理", "企业团队"]
useCases: ["快速制作产品宣传视频和动态图形", "自动化生成带字幕和配音的营销素材", "通过自然语言驱动 3D 建模与渲染", "为视频项目搭建可复用的 AI 辅助制作管线"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。All-in-one AI motion graphics & 3D studio toolkit — 38 open-source video, 3D, CAD, voice & audio tools wired for coding agents. By @GMIDave.

> GitHub: [gmidave/ai-motion-studio](https://github.com/gmidave/ai-motion-studio) | ⭐ 289 | Shell
