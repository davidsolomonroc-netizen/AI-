---
title: "FaceFusion FP8 本地换脸工作站"
description: "Windows 一键本地 CUDA/FP8 换脸 WebUI"
publishDate: 2026-11-30
featured: false
githubUrl: "https://github.com/closure5573/facefusion-fp8"
githubStars: 401
githubOwner: "closure5573"
githubRepo: "facefusion-fp8"
category: "multimodal"
tags: ["face-swap", "windows", "cuda", "gguf"]
editorialScore: 3
deploymentRating: 3
vibeCodingRating: 3
commercialSummary: "这是一个为 Windows 用户打包好的本地 AI 换脸工具，内置 CUDA 和低显存优化，无需配置 Python 环境即可开箱使用。适合内容创作者、影视后期和需要批量处理人脸素材的团队，可快速生成换脸视频或图片。"
vibeCodingPrompt: "在 Windows 10/11 电脑上，从项目 docs/SETUP.md 下载 v3.1.8 便携包并解压到非中文路径。运行启动脚本后，浏览器打开 127.0.0.1:7860 进入 WebUI。用 Claude Code 编写一个 Python 脚本，调用其本地 API（OpenAI 兼容端点）批量上传源人脸图片和目标视频，提交换脸任务并轮询结果，最后将输出文件按原文件名保存到指定目录。脚本需支持失败重试和日志记录。"
pitfallGuide: "1. 确保使用 NVIDIA RTX 显卡并安装最新驱动，否则 CUDA 无法工作。
2. 解压路径不要包含中文或空格，避免启动失败。
3. 8GB 显存以下建议启用 FP8/GGUF 量化模式，否则可能爆显存。
4. 首次运行需下载模型文件，保持网络畅通。
5. 换脸涉及肖像权，商用前务必获得授权。"
targetAudience: ["内容创作者", "独立开发者", "影视后期团队"]
useCases: ["短视频换脸特效制作", "影视预演中替换演员面部", "批量生成营销素材中的人脸替换", "个人娱乐换脸视频生成"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。FaceFusion — Standalone Windows 10/11 (x64) local CUDA 12.8 / FP8 / GGUF inference runner and portable WebUI workspace (v3.1.8).

> GitHub: [closure5573/facefusion-fp8](https://github.com/closure5573/facefusion-fp8) | ⭐ 401 | Python
