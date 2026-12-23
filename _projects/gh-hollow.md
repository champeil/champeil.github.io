---
layout: paper
title: github项目：hollow
cate1: GitHub项目
cate2: magpie-plugin
description: Hollow API 的 magpie provider 插件：每天 500 美元免费额度加额外余额，用量远程读取、多账号实时轮转
keywords: GitHub项目, magpie-plugin, github开源项目分享, hollow, magpie, 免费额度, 自建项目
---

**github项目：hollow**：给 [magpie](https://usemagpie.ai) 写的 Hollow API provider 插件，继 megaseek 插件之后的第二个。Hollow 是 new-api 架构的中转站，每天 500 美元免费额度（00:00 UTC 重置），还有邀请奖励、Gold 余额等额外额度；免费组模型 gpt-6-luna、gpt-6.1-sol、gpt-6.2-sol、gpt-6.3-astra（Astra 单独 90 美元/天、3 RPM），Premium 组 31 个 Gold 模型账号能用的自动列出，上下文都是宣称的 2M 虚拟窗口。

和 MegaSeek 不同，Hollow 开放了远程获取用量的接口（`GET /api/usage/token/`，API key 鉴权），用量是服务器的真实数字实时读取，不用本地统计、不用发种子聊天。插件把余额窗口、重置时间和多账号轮转接进 magpie：余额不足的账号停到 UTC 零点重置、自动轮转下一个 key，429 原样透传不误杀；输入的 API key 由 magpie 保存，重启不用重输。MIT 开源。

安装：`magpie plugin add github:champeil/hollow`，然后 `magpie plugin login hollow` 输入 Hollow 的 API key，模型选 `hollow/gpt-6.2-sol`。仓库打了 magpie-plugin 标签，也能在 magpie 的 Plugins → Discover → Unofficial 里找到。

仓库地址：https://github.com/champeil/hollow
