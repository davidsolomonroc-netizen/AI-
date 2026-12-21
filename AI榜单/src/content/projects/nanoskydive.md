---
title: "NanoSkydive：极简桌面操控代理"
description: "900行代码让视觉模型操控桌面、浏览器和机械臂"
publishDate: 2026-12-21
featured: false
githubUrl: "https://github.com/TianyuCodings/NanoSkydive"
githubStars: 176
githubOwner: "TianyuCodings"
githubRepo: "NanoSkydive"
category: "agent-framework"
tags: ["computer-use", "vision-language-model", "robotics", "macos"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "NanoSkydive 用不到 1000 行代码让 AI 像人一样看屏幕、点鼠标、敲键盘，还能控制网页和机械臂。适合想快速搭建桌面自动化工具、做机器人视觉操控实验的开发者和小团队，无需训练模型，接入现成视觉模型即可。"
vibeCodingPrompt: "请用 NanoSkydive 搭建一个自动化桌面任务应用。步骤：1) 克隆仓库并安装 uv，配置 .env 中的 OPENROUTER_API_KEY；2) 先跑 `uv run nano.py --env playground --set scene=calc --set 'goal={\"result\": 84}' \"what is 12 times 7? use the calculator\"` 验证环境；3) 阅读 nano.py 和 desktop.py，理解 Env 类的 observe()/act() 接口；4) 新建 my_env.py，继承 Env 实现自定义环境的 observe()（截图或状态）和 act()（执行动作）；5) 用 `uv run nano.py --env my_env \"你的任务描述\"` 运行；6) 如需真实桌面操控，在 macOS 上使用 --live --app 参数并授予辅助功能权限。"
pitfallGuide: "需要 OpenRouter API Key，且视觉模型调用按次计费（约 $0.01-0.02/请求），注意控制成本。
macOS 真实桌面操控需要系统辅助功能权限，首次运行需手动授权。
Linux 桌面环境依赖 xdotool 和 Xvfb，Docker 中运行需额外配置显示。
--live 模式会真实操作鼠标键盘，建议先用 playground 环境测试，避免误操作。
浏览器环境需要预先安装 Chrome 或 Chromium。"
targetAudience: ["独立开发者", "AI 研究者", "技术负责人", "创业者"]
useCases: ["桌面应用自动化操作与测试", "网页端视觉代理任务执行", "机器人视觉操控实验", "快速原型验证计算机使用代理"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。A nano Skydive for macOS and Linux: two off-the-shelf vision models and one tiny loop that drive your desktop, a web page or a robot arm. ~900 lines, no app, no training.

> GitHub: [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | ⭐ 176 | Python
