---
layout: about
title: 首页
permalink: /
subtitle: 生物信息 · 肿瘤基因组 · 单细胞与空间组学

selected_papers: false # 首页只展示我自己的发表文章（下方 bibliography），分享的文献在 /publications/
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 5 # leave blank to include all the blog posts
---

我是 champeil，一名肿瘤基因组学与生物信息学研究者。

**研究方向**：生物信息学、肿瘤学、肿瘤基因组学、单细胞测序、空间组学、影像组学、医学影像与 AI。

## 发表文章

{% bibliography --file my_papers %}

## 我的项目

<style>
  .repo-img-light { display: block; }
  .repo-img-dark { display: none; }
  html[data-theme="dark"] .repo-img-light { display: none; }
  html[data-theme="dark"] .repo-img-dark { display: block; }
</style>

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo.liquid repository='champeil/deep_search_agent' %}
  {% include repository/repo.liquid repository='champeil/nextflow_pipeline' %}
  {% include repository/repo.liquid repository='champeil/megaseek' %}
  {% include repository/repo.liquid repository='champeil/hollow' %}
</div>

## make.fun 项目

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo.liquid repository='champeil/gta6' %}
  {% include repository/repo.liquid repository='champeil/tiny-chess-4kb' %}
  {% include repository/repo.liquid repository='champeil/token-radar-01' %}
  {% include repository/repo.liquid repository='champeil/tiny-stack-vm' %}
  {% include repository/repo.liquid repository='champeil/tiny-checkers-4kb' %}
  {% include repository/repo.liquid repository='champeil/knapsack-blitz-v4' %}
  {% include repository/repo.liquid repository='champeil/sudoku-blitz' %}
  {% include repository/repo.liquid repository='champeil/n-queens-blitz' %}
  {% include repository/repo.liquid repository='champeil/15-puzzle' %}
  {% include repository/repo.liquid repository='champeil/sokoban-blitz' %}
  {% include repository/repo.liquid repository='champeil/kakuro-blitz' %}
  {% include repository/repo.liquid repository='champeil/knapsack-64' %}
  {% include repository/repo.liquid repository='champeil/skyscrapers-blitz' %}
  {% include repository/repo.liquid repository='champeil/max-flow-blitz' %}
  {% include repository/repo.liquid repository='champeil/maze-64' %}
  {% include repository/repo.liquid repository='champeil/subset-sum-blitz' %}
  {% include repository/repo.liquid repository='champeil/cube-2x2' %}
  {% include repository/repo.liquid repository='champeil/lights-out-blitz' %}
</div>

更多见 [make.fun/u/silver-panda-53](https://make.fun/u/silver-panda-53)。

## 这个小站里有什么

- 📝 **文章** — 技术笔记、分析流程与踩坑记录
- 📚 **文献分享** — 读过的论文解读，支持关键词检索
- 💻 **GitHub 项目分享** — 开源项目整理，支持关键词检索

欢迎交流。
