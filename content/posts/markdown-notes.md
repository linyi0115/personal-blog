---
title: 用 Markdown 写博客的几个习惯
date: 2026-12-20T10:00:00+08:00
slug: markdown-notes
draft: false
description: 标题、代码块和图片，先按这套写法保持整齐。
tags:
  - Markdown
  - Hugo
categories:
  - 技术
---

博客文章都放在 `content/posts/` 里，一篇一个 Markdown 文件。

## 一篇文章最少要有这些

```yaml
---
title: 文章标题
date: 2026-12-20T10:00:00+08:00
draft: false
tags:
  - Markdown
categories:
  - 技术
---
```

## 写的时候注意

1. 标题层级从 `##` 开始，页面上已经有文章大标题。
2. 代码块标明语言，方便高亮。
3. 图片放到 `static/` 或文章同目录，正文里用相对路径引用。

本地预览时运行：

```powershell
hugo server -D
```

浏览器打开 `http://localhost:1313/` 就能看到效果。
