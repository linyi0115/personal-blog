---
title: 命令行开代理
date: 2027-01-01T09:30:00+08:00
slug: cli-proxy
draft: false
tags:
  - Windows
categories:
  - 技术
---

系统代理开着的时候，浏览器能走，命令行不一定跟着走。我这边代理在 `127.0.0.1:7890`。

当前这个窗口里临时打开：

```powershell
$env:HTTP_PROXY = "http://127.0.0.1:7890"
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
```

看一下有没有生效：

```powershell
curl.exe -I https://github.com
```

关掉这个窗口就没了。要取消的话：

```powershell
Remove-Item Env:HTTP_PROXY
Remove-Item Env:HTTPS_PROXY
```
