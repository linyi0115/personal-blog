# 林逸的小窝

个人博客，基于 Hugo 和 FixIt 主题。正式域名是 https://linyi0811.top/ 。

推送到 GitHub 的 `master` 分支后，GitHub Actions 会自动构建并发布到 GitHub Pages。

## 本地预览

需要 Hugo Extended 和 Dart Sass。本机的 Dart Sass 在 `%LOCALAPPDATA%\blog-tools\dart-sass`。

```powershell
$env:Path = "$env:LOCALAPPDATA\blog-tools\dart-sass;" + $env:Path
hugo server -D --disableFastRender
```

打开 http://localhost:1313/

## 写文章

在 `content/posts/` 新增 Markdown 文件。站点名称、头像和社交链接在 `hugo.toml` 里修改。
