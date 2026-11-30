---
title: "纯汇编极简LLM推理引擎"
description: "零依赖汇编实现的Qwen3推理与裸机OS"
publishDate: 2026-11-30
featured: false
githubUrl: "https://github.com/alesha-pro/llm.asm"
githubStars: 3925
githubOwner: "alesha-pro"
githubRepo: "llm.asm"
category: "dev-tools"
tags: ["assembly", "llm-inference", "bare-metal", "zero-dependency"]
editorialScore: 5
deploymentRating: 2
vibeCodingRating: 3
commercialSummary: "在极简汇编代码中实现大模型推理，无需任何依赖库，可在裸机或嵌入式环境运行。适合对性能、体积和可控性有极致要求的底层开发者与研究者。"
vibeCodingPrompt: "1. 克隆仓库：git clone https://github.com/alesha-pro/llm.asm
2. 进入 01-qwen3-inference 目录，阅读 README 了解构建依赖（NASM、ld）
3. 运行 make 编译生成静态 ELF 可执行文件
4. 下载 Qwen3-0.6B 模型并转换为 .asmbin 格式（参考文档）
5. 执行 ./qwen3_infer 进行推理测试
6. 如需裸机版本，进入 02-baremetal-os 目录，make 生成 ISO 并用 QEMU 启动
7. 集成到自己的项目：将汇编源文件加入构建系统，按需修改输入输出接口"
pitfallGuide: "需要熟悉 x86-64 汇编和 NASM 工具链，非技术用户上手困难
模型需转换为专用 .asmbin 格式，转换流程需参考文档
裸机版本需自行准备 QEMU 或真实硬件环境
性能调优依赖 CPU 特性（AVX2），需确认硬件支持
项目处于早期阶段，API 可能变动，建议锁定 commit"
targetAudience: ["AI 研究者", "技术负责人", "独立开发者"]
useCases: ["嵌入式设备上的本地 LLM 推理", "教学演示：从零理解 Transformer 与汇编优化", "极简部署场景下的模型服务", "性能基准对比研究"]
---
## 🤖 自动发现

本项目由 AI 榜单自动发现系统收录。Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB), and from-scratch Mini-GPT trainer with live Braille TUI (32 KB) in 100% pure x86-64 NASM assembly. Zero C, zero libc, zero dependencies.

> GitHub: [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | ⭐ 3925 | Python
