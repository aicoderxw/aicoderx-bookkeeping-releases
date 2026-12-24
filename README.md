# aicoderx-bookkeeping-releases

> 「艾记」（原「简记」）Android 个人记账 App 的**版本发布仓库**：只存放安装包（APK）、更新清单（`update.json`）与发布说明。源码仓库 `aicoderxw/aicoderx-bookkeeping` 保持私有。

## 应用内更新地址

应用通过以下固定地址获取最新版本清单（GitHub Releases 的 `latest` 快捷链接，无需登录）：

```
https://github.com/aicoderxw/aicoderx-bookkeeping-releases/releases/latest/download/update.json
```

清单中的 `apkUrl` 指向对应版本的 APK 资产；应用会校验 `sizeBytes` 与 `sha256` 后再交给系统安装器。

## 版本列表

| 版本 | versionCode | 日期 | 应用名 | 安装包 | 说明 |
|---|---:|---|---|---|---|
| **v1.2.0（latest）** | 4 | 2026-12-24 | 艾记 | [aiji-v1.2.0.apk](https://github.com/aicoderxw/aicoderx-bookkeeping-releases/releases/download/v1.2.0/aiji-v1.2.0.apk) | [release-notes/v1.2.0.md](release-notes/v1.2.0.md) |
| v1.1.1 | 3 | 2026-12-24 | 艾记 | [aiji-v1.1.1.apk](https://github.com/aicoderxw/aicoderx-bookkeeping-releases/releases/download/v1.1.1/aiji-v1.1.1.apk) | [release-notes/v1.1.1.md](release-notes/v1.1.1.md) |
| v1.1.0 | 2 | 2026-12-24 | 简记 | [jianji-v1.1.0.apk](https://github.com/aicoderxw/aicoderx-bookkeeping-releases/releases/download/v1.1.0/jianji-v1.1.0.apk) | [release-notes/v1.1.0.md](release-notes/v1.1.0.md) |
| v1.0.0 | 1 | 2026-12-24 | 简记 | [jianji-v1.0.0.apk](https://github.com/aicoderxw/aicoderx-bookkeeping-releases/releases/download/v1.0.0/jianji-v1.0.0.apk) | [release-notes/v1.0.0.md](release-notes/v1.0.0.md) |

当前 `update.json` 对应 **v1.2.0（versionCode 4，艾记）**。v1.1.1 与更早版本包名与签名相同，可直接升级到 v1.2.0；v1.1.0 及更早版本的应用名为「简记」。

## 发布新版本

1. 在源码仓库更新 `versionCode` / `versionName`，构建签名 Release APK。
2. 计算 APK 的 `sha256` 与 `sizeBytes`，生成新的 `update.json`（`schema` 固定为 1）。
3. 在本仓库创建新的 GitHub Release（tag 形如 `v1.2.0`），上传 APK 与 `update.json` 两个资产。
4. 更新本仓库 main 分支的 `update.json`、`release-notes/` 与 README 表格。

## 安全与隐私

- 更新源为公开仓库，不包含任何用户数据或源码。
- APK 使用与旧版本相同的签名密钥签名（Android 会拒绝签名不一致的覆盖安装）。
- 应用仅在检查更新与下载 APK 时访问本仓库，其余功能完全离线可用。
