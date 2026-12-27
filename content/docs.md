---
title: 文档
subtitle: 怎么预览、发文和改成自己的信息。
date: 2026-12-27T15:00:00+08:00
comment: false
---

## 本地预览

在项目目录执行：

```powershell
hugo server -D --disableFastRender
```

然后打开 [http://localhost:1313/](http://localhost:1313/)。

## 写一篇新文章

在 `content/posts/` 新建 Markdown 文件，参考现有示例的头信息。`draft: false` 才会在正式构建时出现。

想法类文章把分类或标签写成 `想法`，就会出现在想法页。

## 改成你自己的站点

主要改 `hugo.toml`：

- `title`、`params.author.name`
- 首页标题和简介：`params.home.profile`
- GitHub、邮箱：`params.social`
- 头像：替换 `static/images/avatar.svg`

## 发布

```powershell
hugo
```

生成的静态文件在 `public/`，可以放到 GitHub Pages、Cloudflare Pages 或其他静态托管。
