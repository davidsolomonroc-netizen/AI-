---
title: "机器人反重力插件"
description: "用AI生成机器人控制器，仿真到真机无缝部署"
publishDate: 2026-11-23
featured: false
githubUrl: "https://github.com/google-deepmind/robotics-antigravity-plugin"
githubStars: 232
githubOwner: "google-deepmind"
githubRepo: "robotics-antigravity-plugin"
category: "agent-framework"
tags: ["robotics", "mujoco", "gemini", "simulation"]
editorialScore: 4
deploymentRating: 3
vibeCodingRating: 4
commercialSummary: "让AI代理直接编写机器人控制代码，先在MuJoCo仿真中测试，再无缝迁移到真实机械臂。适合机器人研究者、自动化工程师和希望快速验证机器人应用原型的团队。"
vibeCodingPrompt: "1. 克隆仓库并安装依赖：git clone https://github.com/google-deepmind/robotics-antigravity-plugin && cd robotics-antigravity-plugin && pip install -e .
2. 安装MuJoCo仿真环境：pip install mujoco
3. 配置Gemini API密钥（参考README中的环境变量设置）
4. 在Claude Code中打开项目，用自然语言描述任务，例如：'创建一个MuJoCo场景，让SO-101机械臂将不同形状的物体分拣到两个盒子中，并生成成功轨迹'。
5. 运行生成的仿真脚本验证效果：python your_script.py
6. 如需连接真实机器人，参考README中的硬件接口配置，将仿真控制器代码部署到真实机械臂。"
pitfallGuide: "需要配置Gemini API密钥，否则无法使用AI生成功能
MuJoCo仿真需要一定的物理参数调优，初次运行可能不稳定
真实机器人部署需要额外硬件驱动和通信配置，非即插即用
生成的控制器代码需人工检查安全性，避免真机碰撞
项目依赖较新，建议使用Python 3.10+环境"
targetAudience: ["AI 研究者", "技术负责人", "独立开发者", "企业团队"]
useCases: ["快速生成机器人抓取和分拣任务的仿真原型", "在MuJoCo中测试控制算法后再部署到真实机械臂", "用自然语言描述任务自动生成机器人控制代码", "教育场景中演示从仿真到真机的闭环控制流程"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。GDM Robotics Skills for agentic robotics workflows across simulation and real robots.

> GitHub: [google-deepmind/robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) | ⭐ 232 | Python
