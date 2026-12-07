# Why's Repo

个人 iOS 越狱插件源 · 支持 Sileo / Zebra / Installer

## 添加源

在 Sileo / Zebra / Installer 中添加：

```
https://whywhyseeya.github.io/repo/
```

## 发布新插件

1. 把 `.deb` 放进 `debs/`
2. 提交并推送到 `main`
3. GitHub Actions 自动重建 APT 索引并发布到 GitHub Pages

首页 `index.html` 会读取 `Packages` 自动渲染插件列表（含搜索与架构筛选），新增插件无需改页面。
