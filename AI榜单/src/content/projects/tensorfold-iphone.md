---
title: "TensorFold iPhone 离线大模型"
description: "在8GB iPhone上离线运行Qwen4-35B语音文本聊天"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/ThinkOffApp/tensorfold-iphone"
githubStars: 401
githubOwner: "ThinkOffApp"
githubRepo: "tensorfold-iphone"
category: "multimodal"
tags: ["on-device-ai", "ios", "local-llm", "voice-chat"]
editorialScore: 4
deploymentRating: 2
vibeCodingRating: 4
commercialSummary: "让用户在无网络环境下用iPhone本地运行350亿参数大模型，实现语音和文字对话。适合注重隐私、需要在飞机/野外等离线场景使用AI的开发者与专业用户。"
vibeCodingPrompt: "请使用Claude Code帮我基于ThinkOffApp/tensorfold-iphone搭建一个离线语音聊天应用。步骤：1) 克隆仓库并查看README的Build from Source部分，确认Xcode与iOS版本要求；2) 运行ENGINE_PINS.json指定的TensorFold引擎分支，执行swift build验证34个macOS单元测试通过；3) 在Xcode中配置签名并连接iPhone 16 Pro Max（8GB RAM）真机；4) 按README的Model Download流程下载Qwen4-35B-A3B NVFP4模型到设备；5) 运行App，开启飞行模式测试语音输入与文本回复；6) 记录tok/s性能并检查内存占用是否稳定。"
pitfallGuide: "仅实测iPhone 16 Pro Max 8GB，其他机型未验证，内存不足会崩溃\n需从源码编译并配置Xcode签名，非技术用户无法10分钟跑通\n模型文件体积大，需按README无数据线下载流程操作\nApp为AGPL-3.0，商用需注意开源义务；引擎为Apache 2.0\n预览版性能约5 tok/s，不适合长文本实时对话"
targetAudience: ["独立开发者", "AI 研究者", "技术负责人"]
useCases: ["飞机/野外离线语音助手", "隐私敏感的本地对话场景", "iOS端本地大模型性能测试", "无网络环境下的文本问答"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。TensorFold for iPhone: offline voice and text chat running Qwen4-35B-A3B on an 8 GB iPhone (preview). App: AGPL-3.0. TensorFold engine: Apache 2.0.

> GitHub: [ThinkOffApp/tensorfold-iphone](https://github.com/ThinkOffApp/tensorfold-iphone) | ⭐ 401 | Swift
