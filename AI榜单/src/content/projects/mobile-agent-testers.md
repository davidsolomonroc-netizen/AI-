---
title: "移动端 AI 测试军团"
description: "20个AI测试员并行测移动应用"
publishDate: 2026-11-23
featured: false
githubUrl: "https://github.com/pierridotite/mobile-agent-testers"
githubStars: 1051
githubOwner: "pierridotite"
githubRepo: "mobile-agent-testers"
category: "dev-tools"
tags: ["mobile-testing", "ai-agents", "claude-code", "accessibility"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "无需编写测试脚本，20个AI测试员在GitHub免费服务器上并行模拟不同手机、语言和字号下的真实用户操作，自动发现界面错乱、翻译错误、布局和可访问性缺陷。适合移动应用开发团队和独立开发者，用极低成本大幅提升应用质量。"
vibeCodingPrompt: "1. 在GitHub上fork本项目仓库。2. 在仓库设置中配置Claude API密钥或订阅凭证。3. 修改personas.json定义测试角色（如设备型号、语言、字号）。4. 在workflow文件中指定你的移动应用构建产物或安装包路径。5. 推送代码触发GitHub Actions，等待AI测试员并行运行并生成带截图的缺陷报告。6. 在Actions日志或产物中查看报告，根据建议修复应用。"
pitfallGuide: "确保GitHub仓库为公开仓库以使用免费runner，私有仓库需付费。\n需提前配置Claude API密钥或订阅，模型调用会产生费用。\n首次运行可能需调整模拟器启动参数，避免超时。\n测试角色定义需贴合真实用户场景，否则覆盖不全。\n应用安装包需兼容模拟器架构（x86_64/arm64）。"
targetAudience: ["独立开发者", "创业者", "产品经理", "企业团队"]
useCases: ["移动应用发布前的自动化探索测试", "多语言和可访问性回归测试", "跨设备兼容性验证", "快速发现UI布局和翻译缺陷"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。20 AI testers on 20 different phones, in parallel, on GitHub's free runners: Claude Code agents on iOS Simulators and Android emulators that find broken flows, translation, layout and accessibility bugs

> GitHub: [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) | ⭐ 1051 | Python
