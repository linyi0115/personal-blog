---
title: 域名已经指向 GitHub，HTTPS 还是打不开
date: 2026-12-31T00:20:00+08:00
slug: github-pages-https
draft: false
description: HTTP 能打开，HTTPS 报证书不匹配。DNS 是对的，缺的是重新申请证书。
tags:
  - GitHub Pages
  - HTTPS
  - DNS
categories:
  - 技术
---

## 当时看到的情况

`linyi0811.top` 的解析已经指到 GitHub Pages 的四个地址：

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

`www.linyi0811.top` 是 CNAME，指向 `linyi0115.github.io`。仓库的 `static/CNAME` 里写的是 `linyi0811.top`。

这时候用浏览器打开 `http://linyi0811.top/` 能看到博客，换成 `https://` 就会失败。命令行里的报错是证书上的名字对不上：

```text
schannel: SNI or certificate check failed: SEC_E_WRONG_PRINCIPAL
```

也就是说，请求已经到了 GitHub 的服务器，但服务器拿出来的证书还不是给这个域名的。

GitHub 仓库的 Pages 设置里，自定义域名填着 `linyi0811.top`，DNS 检查后来也显示成功。可是 Enforce HTTPS 一直是灰的，提示域名还不能支持 HTTPS。DNS 配对了，不等于证书已经签下来。

## 重新申请证书

处理办法是让 GitHub 重新走一遍申请：

1. 打开仓库的 Pages 设置。
2. 在 Custom domain 旁边点 Remove，去掉 `linyi0811.top`。
3. 再填回 `linyi0811.top`，点 Save。
4. 等页面出现证书正在签发。
5. 证书好了以后，勾选 Enforce HTTPS。

重新保存之后，页面先显示 DNS 检查成功，并提示证书大约 15 分钟内签发。实际等了几分钟，`https://linyi0811.top/` 就能打开了。

勾选 Enforce HTTPS 之后，`http://linyi0811.top/` 没有马上跳转，还是返回了原来的页面。响应头里能看到缓存。过了几分钟再查，HTTP 才变成 301，跳到 HTTPS。`www` 也会跳到主域名。

如果自己的浏览器还提示证书错误，先强制刷新。本地如果还留着旧的失败结果，关掉标签页再开一次。
