---
title: "Meshmuse：Blender AI 助手"
description: "用自然语言在 Blender 中生成物体、材质和灯光"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/liebridunin1973/meshmuse"
githubStars: 1456
githubOwner: "liebridunin1973"
githubRepo: "meshmuse"
category: "workflow-automation"
tags: ["Blender", "MCP", "AI-3D", "LLM"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "Meshmuse 将 AI 助手直接嵌入 Blender，让用户通过聊天描述就能自动创建 3D 物体、材质和灯光，并支持外部 AI 客户端通过 MCP 协议连接。它适合 3D 艺术家、设计师和内容创作者，能显著降低 Blender 的学习门槛，加速场景搭建和创意原型制作。"
vibeCodingPrompt: "1. 从 GitHub Releases 下载 meshmuse.zip，在 Blender 4.2+ 中通过 Edit → Preferences → Get Extensions → Install from Disk 安装并启用。2. 在 3D 视图中打开 N 面板的 Muse 标签页，配置模型连接（本地 Ollama 或云端 API），测试连接。3. 在 Muse 面板输入自然语言指令（如“创建一张木桌和台灯”），观察 AI 逐步生成物体、材质和灯光。4. 通过内置 MCP 服务器，让 Claude Code 或 Cursor 等外部 AI 客户端连接 Blender，实现跨工具的场景自动化。5. 利用检查点功能在每次修改前保存状态，便于回滚和迭代。"
pitfallGuide: "仅支持 Windows x64 和 Blender 4.2+，其他平台需自行适配。
本地模型需要足够的显存和配置，首次连接可能较慢。
AI 生成的场景可能需要手动微调，建议先用简单指令测试。
MCP 连接外部客户端时需确保端口和权限设置正确。
检查点功能会占用磁盘空间，定期清理旧版本。"
targetAudience: ["内容创作者", "独立开发者", "设计师"]
useCases: ["快速搭建 3D 场景原型", "自动化材质和灯光设置", "通过 MCP 与外部 AI 工具联动进行场景生成", "辅助 3D 建模教学和创意探索"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。AI assistant and MCP bridge for Blender: chat with a local or cloud model that builds objects, materials and lights in your scene, and let external AI clients connect.

> GitHub: [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | ⭐ 1456 | 多种语言
