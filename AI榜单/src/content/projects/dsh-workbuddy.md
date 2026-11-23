---
title: "WorkBuddy 账号接入器"
description: "把 WorkBuddy 账号池接入 DeepSeek Harness 的统一模型通道"
publishDate: 2026-11-23
featured: false
githubUrl: "https://github.com/LIUFelix2004/dsh-workbuddy"
githubStars: 148
githubOwner: "LIUFelix2004"
githubRepo: "dsh-workbuddy"
category: "dev-tools"
tags: ["llm-proxy", "account-pool", "deepseek-harness", "multi-account"]
editorialScore: 3
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "它解决的是多账号 LLM 额度分散的问题：把多个 WorkBuddy 账号合成一家提供商，请求自动轮转、余额分账号显示。适合手里有多个订阅账号、想在一个客户端里统一调用模型的开发者和小团队。"
vibeCodingPrompt: "1. 确认本机 Node.js >= 18 且 DeepSeek Harness 版本 >= 0.2.1。2. 执行 `dsh plugin --profile web add https://github.com/LIUFelix2004/dsh-workbuddy` 安装插件，profile 按实际使用改成 web 或 desktop。3. 重启 `dsh web` 或桌面端，确认模型选择器里出现 WorkBuddy 提供商。4. 在插件配置里粘贴一条或多条 WorkBuddy 账号 JSON，每个账号会生成独立的 `wb-xxxxxxxx` 路由。5. 在 DSH 里发一条测试对话，验证模型列表、积分余额和请求轮转是否正常。6. 如果遇到 11128 拦截，检查插件是否已自动改写 system 文本和 User-Agent；必要时在 fetch 守卫层加日志排查。"
pitfallGuide: "需要 DeepSeek Harness 0.2.1 以上和 Node.js 18 以上，版本不够会直接装不上
账号 JSON 属于敏感凭据，配置里只存引用，注意不要提交到仓库
11128 渠道校验依赖自动改写 system 和 User-Agent，网关策略变化时可能失效
多账号轮询有冷却和失败换号机制，但账号被封或额度耗尽时仍需手动清理
该插件本质是账号池代理，使用前确认符合 WorkBuddy 服务条款"
targetAudience: ["独立开发者", "技术负责人", "企业团队"]
useCases: ["多账号 LLM 额度统一调度", "在 DeepSeek Harness 中集中管理模型提供商", "绕过网关渠道校验的自动化请求转发", "给内部团队搭建共享模型调用入口"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Import WorkBuddy accounts into DeepSeek Harness as model providers: one route per account, full model list, per-account credit balance, and an automatic workaround for the gateway 11128 channel check.

> GitHub: [LIUFelix2004/dsh-workbuddy](https://github.com/LIUFelix2004/dsh-workbuddy) | ⭐ 148 | JavaScript
