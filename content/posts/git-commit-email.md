---
title: 提交记录里不要留下私人邮箱
date: 2026-12-30T11:00:00+08:00
slug: git-commit-email
draft: false
description: 仓库文件里没有邮箱，公开的提交记录里有。以后的提交可以换成 GitHub 的隐藏邮箱。
tags:
  - Git
  - GitHub
categories:
  - 技术
---

## 问题在哪

博客仓库是公开的。文章和配置里没有写邮箱，但每次 `git commit` 都会把作者邮箱写进提交记录。别人打开仓库的提交历史就能看到。

查的时候用：

```powershell
git log --format="%h %ae"
```

这台电脑的全局设置里是私人邮箱，所以这个仓库之前的提交都带着它。

## 以后怎么改

只改这一个仓库，用本地配置，不动全局：

```powershell
git config --local user.email "你的GitHub数字ID+用户名@users.noreply.github.com"
git var GIT_AUTHOR_IDENT
```

第二行用来确认下一次提交会用哪个邮箱。GitHub 的隐藏邮箱可以在邮箱设置页看到，格式一般是 `数字ID+用户名@users.noreply.github.com`。

改完以后，新提交不会再带私人邮箱。已经推上去的旧提交还在，历史记录不会因为改了本地配置就消失。要清掉旧记录，得改写历史再强制推送，这个仓库的主分支我不打算这么做。

另外可以在 GitHub 的邮箱设置里打开两件事：

- Keep my email addresses private
- Block command line pushes that expose my email

打开之后，如果哪次提交又带上了私人邮箱，推送会被拦住。
