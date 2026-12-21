---
layout: paper
title: github项目分享：NOCA
cate1: GitHub项目
cate2: AI 应用
description: NVIDIA 开源的实验性研究工具包，研究 AI 智能体在桌面、浏览器和终端中安全操作电脑，沙箱隔离、凭证分离、不绑模型
keywords: github开源项目分享, noca, computer use
---

NOCA（NVIDIA Open Computer Agent）是 NVIDIA 开源的实验性研究工具包，研究 AI 智能体如何在桌面应用、浏览器和终端里安全地操作电脑。仓库 2.7k Star、302 Fork，Apache-2.0 开源，最新版 v0.0.1。标语很直白：Run AI agents across multiple desktops from one terminal（一个终端，跑遍多台桌面）。

亮点：
1. 安全靠系统强制，不靠模型自律：权限有界、效果符合意图、结果可验证三项条件，由沙箱、凭证分离、工具审批和确定性执行层保障，模型只提计划，执行与否由模型外部的代码决定。
2. 真隔离：智能体跑在 NVIDIA OpenShell 沙箱里（文件系统与网络策略受限），实际控制的桌面在独立目标机器上（本机、Multipass VM、远程 SSH、物理机都行）；凭证由宿主侧路由，智能体本身不持有凭证。
3. 多目标并行编排：一个终端同时跑多个目标，演示里 8 个 VM、8 个沙箱、8 个任务并行；Native、Codex、Lite 三种执行模式。
4. 可观测可复现：工具审批、动作记录、中间状态、结果全保留，可回溯每一步；附可重复示例任务（图片推断地理位置、看 CAD 视频重建零件、KiCad PCB 布线等）。
5. 不绑模型：规划、执行、评估三角色的模型可自由替换，对比不同组合在同一安全约束下的表现；支持 MCP 工具，不捆绑模型权重。

定位提醒：这是研究框架不是开箱产品，可靠性取决于你配的模型与权限策略。

仓库地址：https://github.com/NVIDIA/NOCA

![NOCA](/images/paper/gh-noca.webp)

> 首发于小红书（2026-12-21）· [查看原文](https://www.xiaohongshu.com/explore/6b288c2f000000001201ecbd?xsec_token=YB8i-TerPAL1y4qMj97-dbnY04lkfQBpbhKZ9FqHt8fqY%3D&xsec_source=pc_creatormng)
