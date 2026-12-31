---
title: 这个仓库里的文章怎么写
date: 2026-12-20T10:00:00+08:00
lastmod: 2026-12-31T12:20:00+08:00
slug: markdown-notes
draft: false
description: 文章放在 content/posts，地址由 slug 决定。头信息写错，首页和归档都会对不上。
tags:
  - Markdown
  - Hugo
categories:
  - 技术
---

## 地址

一篇文章就是 `content/posts/` 里的一个 Markdown 文件。文件名可以随便起，对外地址看头信息里的 `slug`。

比如 `windows-dev-notes.md` 里写了：

```yaml
slug: windows-dev-notes
```

`hugo.toml` 里文章路径是 `/p/:slugorcontentbasename`，所以这篇的地址是 `/p/windows-dev-notes/`。

## 头信息

头信息我现在固定写这些：

```yaml
---
title: 文章标题
date: 2026-12-31T12:00:00+08:00
lastmod: 2026-12-31T12:00:00+08:00
slug: post-slug
draft: false
description: 首页列表里显示的那一句
tags:
  - Hugo
categories:
  - 技术
---
```

`draft: false` 才会出现在正式站点上。`description` 会显示在首页的文章列表里，所以不要写成和标题重复的空话。

正文从 `##` 开始。页面上方已经有文章标题，再写一个 `#` 会叠两层。

代码块标明语言，比如 `powershell`。FixIt 会给代码块加上复制按钮，读者不用自己选中整段。

本地看效果时，还是先把 Dart Sass 加进 PATH，再运行：

```powershell
$env:Path = "$env:LOCALAPPDATA\blog-tools\dart-sass;" + $env:Path
hugo server -D --disableFastRender
```

改完保存，刷新 `http://localhost:1313/` 就能看到。确认没问题再提交并推送。
