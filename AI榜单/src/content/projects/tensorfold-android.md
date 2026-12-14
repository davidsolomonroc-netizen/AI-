---
title: "TensorFold安卓端侧大模型"
description: "手机GPU离线运行Qwen4-35B语音文字聊天"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/ThinkOffApp/tensorfold-android"
githubStars: 149
githubOwner: "ThinkOffApp"
githubRepo: "tensorfold-android"
category: "multimodal"
tags: ["on-device-ai", "android", "local-llm", "vulkan"]
editorialScore: 4
deploymentRating: 2
vibeCodingRating: 4
commercialSummary: "让安卓手机在完全离线状态下用GPU运行35B参数大模型并支持语音对话，解决隐私敏感和网络受限场景的AI使用问题。适合注重数据隐私的个人用户、户外/工业场景工作者以及希望探索端侧AI的开发者。"
vibeCodingPrompt: "1. 克隆仓库 ThinkOffApp/tensorfold-android 并阅读 README 的 Build from Source 部分。2. 用 Android Studio 打开项目，配置 NDK 和 Vulkan 依赖，编译 debug APK。3. 按 README 的 Model 章节下载 Qwen4-35B-A3B NVFP4 模型文件，通过 adb push 推送到手机指定目录。4. 在骁龙8 Gen3及以上手机安装 APK，首次启动后进入 Settings 运行 GPU self-check 确认模型输出正确。5. 用 Claude Code 在 app 模块新增一个离线语音笔记功能：调用现有语音识别接口录音转文字，再调用 TensorFold 引擎生成摘要并保存到本地 Room 数据库。6. 用 adb logcat 和 Settings > Copy diagnostics 调试，确保 Vulkan 初始化成功且无崩溃。"
pitfallGuide: "仅支持部分骁龙旗舰机型（Galaxy Z Fold8/S26 Ultra实测），其他手机可能无法运行或输出乱码。
必须使用支持 Vulkan 的 GPU，项目无 CPU 回退路径，低端机直接不可用。
模型文件体积大，需预留足够存储空间并通过 adb 手动推送，不能自动下载。
首次回复前务必运行 GPU self-check，若失败先复制诊断信息排查再使用。
注意许可证：App 为 AGPL-3.0，商用需评估开源义务，引擎为 Apache 2.0。"
targetAudience: ["独立开发者", "AI 研究者", "技术负责人"]
useCases: ["无网络环境下的离线语音助手", "隐私敏感场景的本地AI对话", "端侧大模型性能测试与调优", "工业/户外现场语音记录与摘要"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Offline voice and text chat on Android: Qwen4-35B-A3B runs fully on the phone's GPU (Vulkan) with TensorFold. App AGPL-3.0, engine Apache 2.0.

> GitHub: [ThinkOffApp/tensorfold-android](https://github.com/ThinkOffApp/tensorfold-android) | ⭐ 149 | Java
