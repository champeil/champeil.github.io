---
layout: paper
title: github项目分享：MobiInfer
cate1: GitHub项目
cate2: AI 应用
description: 上海交通大学 IPADS 实验室开源的端侧大模型推理引擎，让 35B 级 MoE 大模型在骁龙安卓手机上完全本地运行，专家权重闪存流式加载、NPU 原生后端
keywords: github开源项目分享, mobiinfer, 安卓手机, 离线模型
---

MobiInfer-Android 是上海交通大学 IPADS 实验室 SAI 团队开源的端侧大模型推理引擎，让 35B 级 MoE 大模型在骁龙安卓手机上完全本地运行，数据不出手机。仓库 567 Star、64 Fork，Apache-2.0 开源（商业使用需另行授权），最新版 v0.5.9。

亮点：
1. 突破内存限制：35B MoE 量化后权重仍有 17–25GB，超过手机物理内存。解法是专家权重常驻闪存、按需流式加载：热专家常驻内存，冷专家计算时再加载进 NPU；跨层预测预取准确率官方称达 85%，把 I/O 延迟藏进计算；弹性专家缓存可调内存占用，最低 3GB 内存就能跑。
2. 全栈优化：高通 Hexagon NPU 原生后端（Grouped GEMM、Gated Delta Net 等算子专门优化）；专属专家权重缓存替代系统 Page Cache，权重离线转成 NPU 可直接消费的布局；混合精度量化（Q2_K、Q3_K）加 DSpark 草稿模型投机采样。
3. 实测速度：骁龙 8 Elite Gen5 上 Q2_K 解码最高 76.7 tok/s、Q3_K 52.6、Q4_0 38.6；长上下文 Prefill 最高 767.8 tok/s（Gen6）；刷 B 站/抖音时仍有 29.2 tok/s，分屏玩《原神》稳在 45.4。纯 CPU 跑同级模型只有 0.68–1.51 tok/s。
4. 不止聊天：支持 Qwen3.6-35B-A3B、Gemma-4-26B-A4B 等多个 35B 级 MoE 模型，还有文生图、语音识别、图文理解等端侧能力；背后有配套论文（arXiv:2611.08496）。

门槛提醒：仅支持骁龙 8 Elite / Gen5 / Gen6，麒麟、天玑和老骁龙走不了 NPU 路径；默认模型约 25GB，要预留 30GB 以上存储；APK 从 GitHub Releases 手动下，更新频繁。

仓库地址：https://github.com/IPADS-SAI/Mobiinfer-Android

![MobiInfer](/images/paper/gh-mobiinfer.webp)

> 首发于小红书（2026-12-21）· [查看原文](https://www.xiaohongshu.com/explore/6b28c423000000002503a41b?xsec_token=YB8i-TerPAL1y4qMj97-dbnVb62tpCW-xEr48ES8ZTtUM=&xsec_source=pc_creatormng)
