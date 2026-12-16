---
layout: paper
title: github项目分享：freefall
cate1: GitHub项目
cate2: AI 应用
description: 开源 macOS 语音与屏幕助手，OpenAI Skydive 免费平替，不绑定模型供应商，云端与本地模型都能用
keywords: github开源项目分享, skydrive, skydrive平替, freefall
---

freefall 是开源的 macOS 语音与屏幕助手，定位 OpenAI Skydive 的免费平替：你说话，它看屏幕、动鼠标键盘替你操作电脑，而且不绑定任何模型供应商，从 OpenAI、Anthropic 到本地模型都能用。仓库已 11.1k Star、2.0k Fork，MIT 开源，最新版 v0.2.0。

亮点：
1. 模型彻底开放：一个 vendor:model 字符串自由切换规划模型和决策模型，云端支持 OpenAI、Anthropic、Gemini、OpenRouter、DeepSeek，本地支持 Ollama、LM Studio、vLLM 等 OpenAI 兼容服务；还能直接用 ChatGPT 订阅（经已登录的 Codex CLI，无需 API Key）。
2. 为速度而生：持续捕获屏幕变化帧、规划模型逐行输出命令逐行执行、快速判断分流给轻量决策模型（自测简单判断 736ms vs 主 API 2619ms）；「向下滚动」「打开 Safari」等即时命令本地约 1 毫秒执行，不调模型。
3. 安全护栏齐全：四种模式（演练只规划、后台不抢鼠标、驾驶全控、引导只高亮不点击）；发送、删除、支付、输密码等高风险操作强制确认；1 秒内连按两次 Esc 紧急停止；语音转文字可全本地跑，数据不出电脑。
4. 可被其他 Agent 调用：freefall mcp 把屏幕观察、任务执行、安全校验暴露给 Claude Code、Codex、Cursor；freefall serve 可作本地 WebSocket 大脑服务器。
5. macOS 14+ 功能最完整，Windows 与 Linux 为预览版。

仓库地址：https://github.com/walidboulanouar/freefall

![freefall](/images/paper/gh-freefall.webp)

> 首发于小红书（2026-12-16）· [查看原文](https://www.xiaohongshu.com/explore/6b224a2c0000000013006ecb)
