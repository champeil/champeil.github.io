---
layout: paper
title: github项目：megaseek
cate1: GitHub项目
cate2: magpie-plugin
description: MegaSeek 的 magpie provider 插件：每天 1 亿免费 token 的 DeepSeek V4.1 Flash，用量本地统计、并发限制、多账号实时轮转
keywords: GitHub项目, magpie-plugin, github开源项目分享, megaseek, magpie, deepseek, 免费token, 自建项目
---

**github项目：megaseek**：给 [magpie](https://usemagpie.ai) 写的 MegaSeek provider 插件，仿 100milionseek 插件开发。MegaSeek 每号每天免费 1 亿 token 跑 DeepSeek V4.1 Flash（200K 上下文，00:00 UTC 重置，Free 档 10 RPM、并发 3）。插件把每日上限、重置时间、并发限制和多账号实时轮转接进 magpie：接近上限的账号排后面，用完的停到重置时刻自动轮转下一个；输入的 API key 由 magpie 保存（plugin-auth.json），重启不用重输。

用量是本地统计、不远程获取：MegaSeek 只在聊天响应头里报用量（GET /v1/models 不带配额头，真实 key 实测），插件把每次响应记到本地账本（官方快照 + 本次用量，没头时按 usage 本地累加，流式也算），用量窗口只读账本文件，网页、CLI、重启后都是同一份。已在自己的 magpie 上用真实 key 实测通，MIT 开源。

安装：`magpie plugin add github:champeil/megaseek`，然后 `magpie plugin login megaseek` 输入 MegaSeek 的 API key，模型选 `megaseek/deepseek-v4.1-flash`。仓库打了 magpie-plugin 标签，也能在 magpie 的 Plugins → Discover → Unofficial 里找到。

仓库地址：https://github.com/champeil/megaseek
