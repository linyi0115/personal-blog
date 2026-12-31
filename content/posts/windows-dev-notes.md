---
title: Windows 下把博客跑起来
date: 2026-12-12T21:30:00+08:00
lastmod: 2026-12-31T12:20:00+08:00
slug: windows-dev-notes
draft: false
description: Hugo 能启动还不够。这台电脑上 Dart Sass 不在 PATH 里，预览会直接失败。
tags:
  - Windows
  - Hugo
categories:
  - 技术
---

## 先确认工具

站点用 Hugo 生成，主题 FixIt 的样式要靠 Dart Sass 编译。这台电脑上两样都装过，但 Sass 没有进系统 PATH，所以只敲 `hugo server` 不够。

先确认 Hugo 在：

```powershell
hugo version
```

我这边看到的是 `hugo v0.162.1+extended`。如果命令找不到，说明 Hugo 没装好，或者当前窗口还没读到新的 PATH。

Sass 放在用户目录里，不在默认路径。预览前要先把它加进这次 PowerShell 的 PATH：

```powershell
$env:Path = "$env:LOCALAPPDATA\blog-tools\dart-sass;" + $env:Path
sass --version
```

`sass --version` 能出版本号，再进项目目录启动预览：

```powershell
hugo server -D --disableFastRender
```

## 启动预览

浏览器打开 [http://localhost:1313/](http://localhost:1313/)。改文章、改 `hugo.toml`、改 `assets/css/_custom.scss` 之后，页面会自己刷新。

有一次样式没出来，原因就是新开了一个没加 PATH 的窗口。Hugo 本身还在跑，报错出在 Sass。所以我现在把上面那行 PATH 和启动命令写在一起，避免下次又漏掉。

正式发布不靠本地的 `public/`。推送到 GitHub 的 `master` 之后，仓库里的 Actions 会重新构建。本地 `hugo` 只用来确认能不能生成成功。
