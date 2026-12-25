# mchub-apk / 云屿 Android 发布仓库

本仓库仅承载「云屿」Android 客户端（`com.mchub.app`）的 APK Release，供扫描站点详情页二维码的设备经 GitHub 镜像（如 gh-proxy.org）匿名直链下载，不经过 tailnet 中继。

- 源码在私有仓库 [OblivionCH/mchub](https://github.com/OblivionCH/mchub)，发版由其 CI（tag `apk-v*`）自动同步到本仓库。
- 每个 Release 附带 `.sha256` 校验文件；APK 由 CI 构建并已通过站点软件中心上架校验。
