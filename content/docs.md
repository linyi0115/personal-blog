---
title: 文档
subtitle: 本地预览、发文和发布。
date: 2026-12-27T15:00:00+08:00
lastmod: 2026-12-31T12:20:00+08:00
comment: false
---

## 本地预览

这台电脑上的 Dart Sass 不在默认 PATH 里，先执行：

```powershell
$env:Path = "$env:LOCALAPPDATA\blog-tools\dart-sass;" + $env:Path
hugo server -D --disableFastRender
```

然后打开 [http://localhost:1313/](http://localhost:1313/)。

## 写一篇新文章

在 `content/posts/` 新建 Markdown 文件。头信息至少要有 `title`、`date`、`slug`、`draft: false` 和 `description`。文章地址是 `/p/slug/`。

## 改站点信息

主要改 `hugo.toml`：

- `title`、`params.author.name`
- 首页标题和简介：`params.home.profile`
- GitHub：`params.social`
- 头像：替换 `static/images/avatar.png`

## 发布

提交后推送到 GitHub 的 `master`。Actions 会构建并发布到 GitHub Pages。
