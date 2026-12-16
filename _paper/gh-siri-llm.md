---
layout: paper
title: github项目分享：siri-llm
cate1: GitHub项目
cate2: 大语言模型
description: MITM 请求重写把国行 Siri 的千问请求转发到自己的大模型，零服务器、零代码，Surge/Loon/Quantumult X/Stash 通用
keywords: github开源项目分享, siri模型, mitm, siri
---

siri-llm（Siri 大模型）是面向国行 iPhone 的开源规则/脚本：通过 MITM 请求重写，把 Siri 发往千问的 AI 请求转发到你自己的大模型，不用换设备、不用租服务器，国行 Siri 就能用上 Claude、GPT、Gemini、DeepSeek。

它不是独立 App，而是一套适配 iOS 代理工具的规则文件。装好并开启 MITM、信任证书后，打开 iOS 设置 → 千问 → 反馈与申诉，浏览器会弹出可视化设置面板，模型、密钥、提示词和各项开关都在里面改。

亮点：
1. 零服务器、零代码：装好规则文件就能切换 Siri 的大脑，门槛极低。
2. 模型生态广：原生支持 Grok、Claude、GPT、Gemini、DeepSeek，兼容 OpenAI 与 Claude 格式中转，还能添加自定义服务商。
3. 接管面广：除通用问答，还接管 AI 画图、写作工具「撰写」和视觉智能，每项可独立开关，关掉的原样退回千问。
4. 配置便捷：网页可视化面板点选完成；Surge、Loon 也可在模块/插件参数里改。
5. 四工具通用：Surge 模块、Loon 插件、Quantumult X 远程重写、Stash 覆写。
6. MIT 开源，代码可审计、可二次开发，附 USAGE.md 与 DEVELOPMENT.md。
7. 已有真机验证：Surge、Loon 文字问答与 Loon 设置面板已跑通；画图、写作工具、视觉智能及 Quantumult X、Stash 仍在持续验证。

仓库地址：https://github.com/githubdulong/Script/tree/master/BabyBackup/siri-llm

![siri-llm](/images/paper/gh-siri-llm.webp)

> 首发于小红书（2026-12-16）· [查看原文](https://www.xiaohongshu.com/explore/6b22493000000000130068b3)
