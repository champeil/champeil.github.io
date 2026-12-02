---
layout: paper
title: github分享：openset-llm
cate1: GitHub项目
cate2: 大语言模型
description: OpenSet Labs 开源的 CPU 大模型推理引擎，不用 GPU，8 GB 内存就能跑 27B 模型，17–20 tokens/秒，OpenAI 兼容接口
keywords: GitHub项目, github开源项目分享, openset-llm, llm, CPU部署, 大语言模型
---

**github分享：openset-llm**：OpenSet Labs 开源的 CPU 大模型推理引擎，不用 GPU，普通 CPU 就能跑 27B 大模型。它基于 PrismML 的 llama.cpp 分支深度重写，首个模型是 Qwen3.8-27B 的三值量化版 Bonsai-2-27B，权重只有 -1、0、1，模型文件 5.95 GB，8 GB 内存就能跑。亮点：17–20 tokens/秒，约是 ik_llama.cpp 的 4.2 倍、PrismML 原版的 5.9 倍；ptq1-fast 与 attn-fast 内核重写，AVX-512 极致优化；默认开启推测解码，16k 上下文智能体步骤 55 秒，对比 314 秒；精度无损，GSM8K 39/40，代码 pass@1 83.1%；一行命令安装，OpenAI 兼容 API，MIT 开源。适合本地搜索、信息抽取、智能体等隐私敏感或离线场景。目前只支持 Linux/WSL2 的 x86-64 CPU，模型也只有 Bonsai-2-27B 一个。仓库地址：https://github.com/opensetlabs/openset-llm

![openset-llm](/images/paper/gh-openset-llm.webp)

> 首发于小红书（2026-12-02）· [查看原文](https://www.xiaohongshu.com/explore/6b0f804000000000220315f7)
