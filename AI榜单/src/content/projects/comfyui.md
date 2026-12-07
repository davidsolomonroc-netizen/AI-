---
title: "ComfyUI 本地生成引擎"
description: "节点式本地AI图像视频音频生成工作流引擎"
publishDate: 2026-12-07
featured: false
githubUrl: "https://github.com/PrivateInverter/ComfyUI"
githubStars: 208
githubOwner: "PrivateInverter"
githubRepo: "ComfyUI"
category: "multimodal"
tags: ["node-editor", "diffusion", "local-ai", "workflow"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "ComfyUI 是一个本地运行的节点式 AI 绘图与视频生成工具，无需云端付费，数据不出本机。适合内容创作者、设计师和需要批量生成图像的团队，通过可视化连线搭建可复用的生成流程。"
vibeCodingPrompt: "1. 从 GitHub Releases 下载 Windows 安装包并完成安装，启动 ComfyUI 桌面应用。2. 在画布中加载默认 SDXL 工作流，确认能生成一张测试图。3. 让 Claude Code 编写一个 Python 脚本，通过 POST /prompt 接口提交工作流 JSON，并轮询 /history 获取结果。4. 将脚本封装为命令行工具，支持传入提示词和种子参数，批量生成图片到指定目录。5. 用 WebSocket 监听进度事件，在终端显示生成进度条。"
pitfallGuide: "需要具备独立显卡（NVIDIA/AMD）才能获得可用速度，纯 CPU 生成极慢
首次运行需下载数 GB 模型文件，请预留磁盘空间和稳定网络
社区节点包质量参差不齐，安装前确认兼容版本
Windows 便携版路径含中文或空格可能导致启动失败
API 工作流 JSON 格式随版本变化，升级后需重新导出"
targetAudience: ["内容创作者", "独立开发者", "产品经理", "企业团队"]
useCases: ["批量生成营销配图与社交媒体素材", "为游戏或电商制作概念图与产品图", "搭建本地文生图/图生图自动化流水线", "视频与音频生成的原型实验"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Node-based GUI, API and backend for diffusion models. Build image, video and audio pipelines on a graph and run them 100% locally on Windows. Fast, modular, reproducible.

> GitHub: [PrivateInverter/ComfyUI](https://github.com/PrivateInverter/ComfyUI) | ⭐ 208 | 多种语言
