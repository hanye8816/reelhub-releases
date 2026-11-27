# ReelHub Releases

用于托管 ReelHub 安卓应用的远程更新清单（`update.json`）和安装包（GitHub Releases）。

## 更新清单地址
`https://raw.githubusercontent.com/hanye8816/reelhub-releases/main/update.json`

## 发布新版本步骤
1. 在客户端 `app/build.gradle.kts` 中提高 `versionCode` 和 `versionName` 并打出新 APK。
2. 在本仓库创建新的 Release（如 `v0.3.3`）并上传 APK。
3. 编辑根目录的 `update.json`：更新 `latestVersionCode`、`latestVersionName`、`title`、`changelog`、`downloadUrl` 和 `sha256`。
