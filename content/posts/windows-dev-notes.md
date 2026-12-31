---
title: 本地预览
date: 2026-12-12T21:30:00+08:00
slug: windows-dev-notes
draft: false
tags:
  - Windows
  - Hugo
categories:
  - 技术
---

这台电脑上 Sass 不在默认路径里，预览前要先加一下：

```powershell
$env:Path = "$env:LOCALAPPDATA\blog-tools\dart-sass;" + $env:Path
hugo server -D --disableFastRender
```

然后打开 http://localhost:1313/ 。
