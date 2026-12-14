---
title: "本地大模型浏览器代理"
description: "便携式Windows程序，离线运行GGUF模型并作为浏览器AI代理"
publishDate: 2026-12-14
featured: false
githubUrl: "https://github.com/MANMAY01-bug/local-llm-chat-ui"
githubStars: 224
githubOwner: "MANMAY01-bug"
githubRepo: "local-llm-chat-ui"
category: "agent-framework"
tags: ["local-llm", "windows", "gguf", "browser-agent"]
editorialScore: 4
deploymentRating: 4
vibeCodingRating: 3
commercialSummary: "这是一个无需安装、完全离线的Windows程序，用户只需运行exe并选择本地GGUF模型文件，即可在浏览器中使用AI代理完成多步骤任务。它解决了数据隐私和云端API依赖问题，适合注重隐私的个人用户、小型团队或需要在无网络环境下使用AI的场景。"
vibeCodingPrompt: "1. 下载项目发布的便携exe文件并运行；2. 准备一个GGUF格式的模型文件（如Llama-3-8B-Instruct.Q4_K_M.gguf）；3. 启动程序后选择模型文件，浏览器会自动打开localhost聊天界面；4. 在界面中配置代理参数（如温度、最大token数）；5. 尝试输入多步骤任务，例如“帮我总结这个网页内容并生成待办清单”；6. 如需集成到Claude Code，可将本地API端点（http://localhost:端口）配置为自定义模型提供方，用于代码生成或对话。"
pitfallGuide: "仅支持Windows 10 22H2+/11 x64，ARM64不可用
需要自备GGUF模型文件，程序不包含默认模型
大模型需要足够显存/内存，建议至少8GB RAM
首次运行可能需允许防火墙访问localhost端口
代理功能依赖模型能力，小模型可能无法完成复杂任务"
targetAudience: ["独立开发者", "AI研究者", "企业团队", "内容创作者"]
useCases: ["离线环境下的AI对话与任务执行", "隐私敏感场景的本地模型推理", "快速原型验证GGUF模型能力", "浏览器端多步骤自动化任务"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Portable Windows exe for chatting with local GGUF models - just run it, pick a .gguf file, get a browser chat UI over localhost. No install, no cloud, no API keys.

> GitHub: [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) | ⭐ 224 | CMake
