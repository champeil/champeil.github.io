---
layout: paper
title: ai skill：SlicerDS
cate1: GitHub项目
cate2: 扩散磁共振
description: 3D Slicer 里的扩散磁共振（dMRI）分析模块，不用 T1 加权像就能完成解剖重建、微结构成像、白质纤维追踪和脑连接组分析，自带 Agent Skill 帮你跑全流程
keywords: GitHub项目, 扩散磁共振, github开源项目分享, slicerdspace, 3DSlicer, dMRI
---

**ai skill：SlicerDS**：SlicerDSpace 是 3D Slicer 里的一个扩散磁共振（dMRI）分析模块，不用 T1 加权像，就能在一个场景里完成解剖重建、微结构成像、白质纤维追踪和脑连接组分析。它最特别的是自带一个 Agent Skill：本地 AI 助手照着 SKILL.md 就能帮你装模块、备环境、选分析路线、跑实验、查结果和质控，不用再翻文档。亮点：不用 T1 像，DDSeg、DDSurfer 直接从扩散数据做组织分割、脑区划分和皮层表面重建；全流程覆盖，脑 mask、预处理、DTI / NODDI / DKI 微结构、DTI / UKF / CSD 纤维追踪、WMQL / WMA 纤维束分类、连接组矩阵；三步走，doctor 检查、plan 出方案、execute 执行，跑之前先看 plan，确认了才跑；严谨不瞎猜，缺相位编码方向就停下来问你，绝不替你猜，装好了也不等于授权跑科学分析；一键部署包自带 Python 3.12、PyTorch、UKFTractography、MRtrix3 / FSL，不用另装扩展。基于 3D Slicer 5.10（Linux 已验证），BSD-3-Clause 开源，适合做扩散 MRI 研究的同行。仓库地址：https://github.com/NeuroDMRI/SlicerDSpace

![SlicerDSpace](/images/paper/gh-slicerdspace.webp)

> 首发于小红书（2026-12-07）· [查看原文](https://www.xiaohongshu.com/explore/6b161120000000000f03374c?xsec_token=ABiClj3UjJnSHxEt8xWzHtC_YLsAHZq8tSimFtUBxaMmw=&xsec_source=pc_user)
