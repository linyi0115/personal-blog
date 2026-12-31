---
title: 文档
date: 2026-12-27T15:00:00+08:00
comment: false
---

本地预览：

```powershell
$env:Path = "$env:LOCALAPPDATA\blog-tools\dart-sass;" + $env:Path
hugo server -D --disableFastRender
```

新文章放在 `content/posts/`。站点名字、头像这些在 `hugo.toml` 里改。

改完推到 GitHub，页面会自己更新。
