---
title: "Fooocus 便携版"
description: "Windows 一键本地 AI 绘图工作台"
publishDate: 2026-11-30
featured: false
githubUrl: "https://github.com/protobufrafters13/fooocus-fp8"
githubStars: 299
githubOwner: "protobufrafters13"
githubRepo: "fooocus-fp8"
category: "multimodal"
tags: ["Stable Diffusion", "Windows", "CUDA", "WebUI"]
editorialScore: 3
deploymentRating: 4
vibeCodingRating: 3
commercialSummary: "这是一个面向 Windows 用户的本地 AI 绘图工具打包版，内置 CUDA、FP8/GGUF 量化等运行时，无需配置 Python 环境即可在本地显卡上生成图片。适合需要数据隐私、不想依赖云端 API 的创作者和小型团队，开箱即用但需要 NVIDIA 显卡。"
vibeCodingPrompt: "1. 在 Windows 10/11 x64 且配备 NVIDIA RTX 显卡的机器上，从项目 README 的 Setup Portal 链接下载 v3.4.9 便携包。
2. 解压到非中文路径的目录，双击启动脚本（如 run.bat），等待本地 WebUI 在 127.0.0.1:7860 启动。
3. 在浏览器打开 WebUI，先加载一个 FP8 或 GGUF 量化模型（8GB 显存选低量化版本），测试生成一张 512x512 图片确认环境正常。
4. 使用 Claude Code 编写一个 Python 脚本，调用项目暴露的 OpenAI 兼容 API 端点，实现批量文生图：读取一个 prompt 列表 JSON，逐条请求并保存图片到指定文件夹。
5. 在脚本中加入失败重试与显存不足时的降级逻辑（如降低分辨率或切换更小模型），并输出生成日志。
6. 用 Claude Code 生成一个简单的 HTML 页面，通过 fetch 调用同一 API，实现输入 prompt 后展示生成图片的迷你应用。"
pitfallGuide: "需要 NVIDIA 显卡并安装匹配的驱动，AMD/Intel 核显无法使用\n解压路径避免中文和空格，否则可能启动失败\n8GB 显存需选用 FP8/GGUF 低量化模型，否则易显存溢出\n首次启动会下载或加载模型，耗时较长，需预留磁盘空间\n便携包来源需自行核验，避免下载到非官方修改版本"
targetAudience: ["内容创作者", "独立开发者", "创业者"]
useCases: ["本地批量生成营销配图", "为个人项目搭建私有 AI 绘图 API", "离线环境下生成设计素材", "快速验证文生图产品原型"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Fooocus — Standalone Windows 10/11 (x64) local CUDA 12.8 / FP8 / GGUF inference runner and portable WebUI workspace (v3.4.9).

> GitHub: [protobufrafters13/fooocus-fp8](https://github.com/protobufrafters13/fooocus-fp8) | ⭐ 299 | Python
