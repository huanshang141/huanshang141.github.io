---
title: 第一张图：把图片交给 Cloudflare R2
date: 2026-08-29 22:50:00
slug: first-image-on-r2
tags:
  - 博客搭建
  - 图床
categories:
  - 建站记录
cover: https://pub-615a70ca722f4b4f8b1bfcb0b5fc0942.r2.dev/2026/08/30/a9c7a7dfa9c4c1bca029ebf76dcf5b57.webp
description: 第一篇正式文章。它要验证的是一件事——图片不在仓库里、不进构建产物、也不经过服务器，页面打开时它还能正常出现。
---

这篇文章是一次端到端的验证：写 Markdown、push、GitHub Actions 构建、发布到 GitHub Pages，最后打开页面看这张图在不在。

## 图片现在在哪里

这张图只有两个副本：

- **发布副本**在 Cloudflare R2，Markdown 里写的就是这个地址，页面加载时直接从 R2 取
- **原稿**在项目根目录的 `images-original/2026/08/` 下，进 git 版本控制，但不进构建产物

图床上那份丢了不要紧，重新上传一遍就行。原稿没了才是真的没了，所以它必须留在本地。

## 下面这张图走的是完整链路

![第一张上传到 R2 的图](https://pub-615a70ca722f4b4f8b1bfcb0b5fc0942.r2.dev/2026/08/30/a9c7a7dfa9c4c1bca029ebf76dcf5b57.webp)

点一下这张图，会触发灯箱（medium_zoom）放大。如果灯箱没反应，说明主题配置里的 `lightbox` 没生效；如果图裂了，说明 R2 那条链断了——两种失败的排查方向完全不同。

## 这次验证要确认的几件事

1. push 之后 Actions 会不会自己跑起来
2. 跑完之后 `https://huanshang141.github.io/` 能不能打开
3. 页面里的图是不是从 R2 加载的
4. 样式有没有丢（CSS 引用是 `/css/...` 而不是 `./css/...`）

前三条是这个仓库存在的理由，第四条是 ADR 0001 定下的那条约束——仓库名取 `<username>.github.io`，让两个入口都落在根路径，一份产物两处可用。
