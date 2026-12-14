# okla-ops.github.io

「长读」的站点根目录发布仓库，让应用可以直接通过 **https://okla-ops.github.io/** 访问，而不是带仓库名的子路径。

## 这个仓库里有什么

- `.github/workflows/deploy.yml`：从 `okla-ops/changdu-reader` 拉源码 → 构建 → 发布到 GitHub Pages 根目录。
- `assetlinks.json`：Android 应用（TWA 安装包）的数字资产链接，放在站点的 `.well-known/assetlinks.json`，用于让安装包以全屏方式打开、不显示网址栏。

## 源码在哪里

应用源码在 [okla-ops/changdu-reader](https://github.com/okla-ops/changdu-reader)。改代码请改那边，然后在本仓库的 Actions 里手动跑一次 `Publish site root`（或等每 6 小时的自动同步）。

## 两个地址的关系

- `https://okla-ops.github.io/` —— 根目录站点（本仓库，推荐用这个）
- `https://okla-ops.github.io/changdu-reader/` —— 原来的仓库子路径站点，仍然可用
