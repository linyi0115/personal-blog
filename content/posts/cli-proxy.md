---
title: 第一次用 PowerShell 理解 Clash 代理
date: 2027-01-01T09:30:00+08:00
lastmod: 2027-01-02T11:43:00+08:00
slug: cli-proxy
draft: false
tags:
  - Windows
  - PowerShell
categories:
  - 技术
---

最近开始重新学习计算机，今天尝试用 Windows PowerShell 实际操作了一下 curl 和 Clash，顺便弄明白了几个以前似懂非懂的概念。

一开始，我以为安装了 Clash 就意味着命令行也会自动走代理。实际并不是这样。

Clash 启动后，会在本机监听一个端口。我使用的端口是 7890，对应地址：

`127.0.0.1:7890`

其中，`127.0.0.1` 代表本机，`7890` 是代理服务的端口。

接着，我尝试了几个命令：

```powershell
curl.exe -I https://github.com
```

用来查看网站的 HTTP 响应头。

```powershell
curl.exe -v -I https://github.com
```

通过 `-v` 查看详细连接过程，可以观察 DNS 解析、IP 地址和连接状态。

```powershell
Get-ChildItem Env:*PROXY*
```

查看当前 PowerShell 中的代理环境变量。

还学习了如何通过 `$env:https_proxy` 等环境变量，让支持相关配置的程序使用本地代理。

最后，我关闭 Clash，并使用：

```powershell
curl.exe -v -I --noproxy "*" https://github.com
```

测试不经过代理的直接连接。结果 GitHub 仍然可以正常访问。

这次实践让我初步理清了几个概念：

- DNS：负责域名解析。
- IP：用于定位网络中的主机或接口。
- 端口：帮助操作系统区分不同的通信服务。
- 代理环境变量：告诉支持它的程序应该使用哪个代理。
- curl：可以在命令行中发起网络请求。

以前看这些概念，总觉得它们彼此独立。真正动手操作后，才逐渐理解它们之间的联系。

不必急着背下所有命令，先弄清楚每条命令在解决什么问题。

从看懂命令开始，慢慢做到自己解决问题。

这是我的计算机学习记录，继续积累。
