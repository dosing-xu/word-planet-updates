# 啵啵的单词星球 · 更新仓库

这里只存放《啵啵的单词星球》的更新清单 `release/update.json` 与签名安装包，用于应用内“检查新版本 → 下载 → 安装”。不含源码、账号或隐私数据。

- 应用内读取：`release/update.json`（同时从 jsDelivr、Fastly、GitHub Raw 三个源取版本号最新的一份）
- 当前版本：v7.0.8（versionCode 15）
- 发布新版本：把新 APK 放进 `release/`，更新 `release/update.json` 的 versionCode / versionName / apkUrls / sha256 / size / releasedAt / notes，提交并推送；三个 CDN 路径变化后会自动刷新，必要时调用 `https://purge.jsdelivr.net/gh/dosing-xu/word-planet-updates@main/release/update.json` 清缓存。
