---
layout: post
title: megaseek：给 magpie 写的 MegaSeek 插件，每天 1 亿免费 token
date: 2026-12-22
author: champeil
description: MegaSeek 的 magpie provider 插件：每天 1 亿免费 token 的 DeepSeek V4.1 Flash，用量本地统计、并发限制、多账号实时轮转，API key 保存不用重输
categories: magpie-plugin
keywords: magpie-plugin, megaseek, magpie, deepseek, 免费token, github开源项目分享
---

今天发布了一个自己写的 magpie 插件：[megaseek](https://github.com/champeil/megaseek)，仿 100milionseek 插件开发，分类 magpie-plugin。

MegaSeek 每号每天免费 1 亿 token 跑 DeepSeek V4.1 Flash（200K 上下文，00:00 UTC 重置，Free 档 10 RPM、并发 3）。插件把每日上限、重置时间、并发限制和多账号实时轮转接进 magpie：接近上限的账号排后面，用完的停到重置时刻自动轮转下一个；输入的 API key 由 magpie 保存，重启不用重输。

用量是本地统计、不远程获取：MegaSeek 只在聊天响应头里报用量（GET /v1/models 不带配额头，真实 key 实测），插件把每次响应记到本地账本（官方快照 + 本次用量，没头时按 usage 本地累加，流式也算），用量窗口只读账本文件，网页、CLI、重启后都是同一份。已在自己的 magpie 上用真实 key 实测通，MIT 开源。

安装：`magpie plugin add github:champeil/megaseek`，然后 `magpie plugin login megaseek` 输入 MegaSeek 的 API key，模型选 `megaseek/deepseek-v4.1-flash`。仓库打了 magpie-plugin 标签，也能在 magpie 的 Plugins → Discover → Unofficial 里找到。

项目页：[github项目：megaseek](https://champeil.github.io/paper/gh-megaseek/)
