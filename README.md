# SuperGate 更新仓库

豆包 / SuperGate Android 应用（包名 `com.supergate.app`）的**应用内更新清单**与发布说明。

SuperGate 是一个装在安卓手机上的「本地 AI 网关」：统一端口 `8080` 对外提供 `/v1/chat/completions`，把 Grok 主通道、KiloCode、OpenCode Zen 三家上游合在一起，某家额度用尽自动换另一家；自带聊天页、运行日志与悬浮窗。

应用首页的「应用更新」卡片会并行从多个地址拉取 `update.json`（jsDelivr / GitHub Raw / GitHub API / gh-proxy），拿到 `versionCode` 更大的版本就提示更新；下载后自动校验大小、SHA-256、包名、版本号和签名证书，校验不过自动换下一个下载源。

## 目录

| 路径 | 说明 |
| --- | --- |
| `update.json` | 更新清单（客户端只认这个文件） |
| `release-notes/<版本>.md` | 每个版本的更新说明 |
| `apk/SuperGate_<版本>.apk.b64` | 安装包 base64 镜像（由 Actions 自动生成，供 jsDelivr 加速） |
| `.github/workflows/publish.yml` | 发布流水线：下载 → 校验 SHA-256 → 建 Release 上传 APK → 生成 b64 镜像 |
| `trigger/` | 向 `trigger/` 推一个文件即触发发布流水线 |

## update.json 字段

| 字段 | 说明 |
| --- | --- |
| `versionCode` | 整数，必须严格大于手机已装版本，客户端只认它 |
| `versionName` | 展示用版本名，小步递增：0.0.1 → 0.0.2 → … |
| `apkUrl` | 主下载地址 |
| `apkUrls` | 备用地址数组，按顺序回退；`.b64` 结尾的地址会被客户端解码；GitHub / Raw 地址会自动补 gh-proxy、ghfast 镜像 |
| `sha256` | 安装包 SHA-256，必须一致 |
| `sizeBytes` | 安装包字节数 |
| `forceUpdate` | true 时不显示「稍后再说」 |
| `notes` | 更新弹窗里的说明文字 |

## 发布新版本（如 0.0.2）

1. 把新版 `update.json`（`versionCode` +1、`versionName` 改为 `0.0.2`、`sha256`/`sizeBytes` 更新）和 `release-notes/0.0.2.md` 推上来；
2. 在 Actions 里手动运行 `publish-supergate`，填入 `version=0.0.2`、`sha256`、`url`（临时下载地址）；
3. 流水线校验通过后会自动创建 Release 并上传 APK，同时生成 `apk/SuperGate_0.0.2.apk.b64` 镜像。

## 版本规则

从 0.0.1 起，每次更新只进一位：`0.0.1 → 0.0.2 → 0.0.3`；内部 `versionCode` 持续递增，保证能直接覆盖安装（签名不变）。

## 当前版本

- versionName `0.0.1` · versionCode `18`（应用内更新版）
- 大小 4,671,477 字节
- SHA-256 `baf5e888937258f7d66ffb85d970a0e4e6f9937c57ac5152c33f13949b226148`
- 签名证书 SHA-256 `f2207124efb8ebd57bbda90b7e37d657ee05806bfe469fb84c676a86b3da7a95`
- 详细说明见 [`release-notes/0.0.1.md`](release-notes/0.0.1.md)

## 注意

- 公共免费通道（KiloCode / OpenCode Zen）是匿名接口，请求会经过第三方服务器，**不要发送隐私或敏感内容**。
- 本应用只做本地转发，不上传任何统计；日志只记录模型名、通道、状态码，不记录对话内容。
