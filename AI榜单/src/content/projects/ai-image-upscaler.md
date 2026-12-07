---
title: "本地 AI 图片放大工具"
description: "Windows 本地 AI 图片无损放大 4 倍"
publishDate: 2026-12-07
featured: false
githubUrl: "https://github.com/Onyxoacolander/ai-image-upscaler"
githubStars: 176
githubOwner: "Onyxoacolander"
githubRepo: "ai-image-upscaler"
category: "multimodal"
tags: ["image-upscaling", "local-inference", "onnx", "desktop"]
editorialScore: 4
deploymentRating: 4
vibeCodingRating: 3
commercialSummary: "一款完全离线的 Windows 桌面工具，用本地 AI 模型把照片和插画放大 2 倍或 4 倍，不上传、不限次数、无需账号。适合摄影师、设计师、电商卖家和普通用户批量处理图片，兼顾隐私与成本。"
vibeCodingPrompt: "1. 从 GitHub Releases 下载并安装 ai-image-upscaler（Windows 10/11）。2. 首次启动等待模型自动下载完成。3. 在 Claude Code 中创建一个 Python 脚本，使用 subprocess 调用该应用的命令行或 GUI 自动化接口（如 pyautogui）批量处理指定文件夹内的图片。4. 脚本读取输入目录，按文件扩展名过滤，调用应用依次放大 4 倍，输出到指定目录。5. 加入日志与异常处理，记录每张图的处理状态。6. 用 Claude Code 生成一个简单的 Tkinter 界面，让用户选择输入/输出文件夹和放大倍数，后台调用上述脚本。"
pitfallGuide: "仅支持 Windows 10/11，Mac/Linux 用户无法直接使用\n首次运行需联网下载模型，离线环境需提前手动放置模型文件\n不同模型适合不同内容：截图/文字用 Clean，动漫用 Anime，照片用 General\n批量处理大量图片时注意磁盘空间和内存占用，建议分批处理\nGUI 自动化脚本可能受窗口焦点影响，建议优先使用命令行或官方 API"
targetAudience: ["内容创作者", "独立开发者", "产品经理", "企业团队"]
useCases: ["电商产品图批量高清化", "老照片修复与放大", "设计素材/插画放大打印", "截图与文档图像清晰化"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Free AI image upscaler for Windows. Upscale photos up to 4x with a local model. No cloud, no upload limits, no account.

> GitHub: [Onyxoacolander/ai-image-upscaler](https://github.com/Onyxoacolander/ai-image-upscaler) | ⭐ 176 | 多种语言
