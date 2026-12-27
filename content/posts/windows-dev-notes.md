---
title: Windows 下把博客跑起来
date: 2026-12-12T21:30:00+08:00
slug: windows-dev-notes
draft: false
description: 这台电脑上预览 Hugo 站点需要准备的东西。
tags:
  - Windows
  - Hugo
categories:
  - 技术
---

这个站点用 Hugo 生成静态页面，主题是 FixIt。本机需要：

- Hugo Extended
- Dart Sass
- Git

确认安装成功：

```powershell
hugo version
sass --version
```

进入项目目录后启动预览：

```powershell
hugo server -D --disableFastRender
```

改完文章或配置后，页面会自动刷新。准备发布时再执行 `hugo`，生成结果在 `public/` 目录。
