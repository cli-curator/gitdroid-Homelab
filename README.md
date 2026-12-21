# gitdroid-Homelab v2.7-go（Go 版 / Go edition）

[中文](#中文) · [English](#english)

> **✅ 正式 Go 版（official Go edition）：** 本页是 `go` 分支的专属说明。Go 版已正式发布，与主线并列供用户按需选择：主线 **v2.7**（Latest）与 Go 版 **v2.7-go** 均为正式版，偏好主线实现请用主线版，偏好 Go 服务端请用 Go 版。
> **✅ Official Go edition:** This page describes the `go` branch. The Go edition is an official release, offered alongside the mainline for users to choose: mainline **v2.7** (Latest) and Go edition **v2.7-go** are both official releases — use the mainline edition if you prefer the mainline implementation, or the Go edition if you prefer the Go server.

## v2.7-go `.part` 合并 · 流式加密 · 多选 / `.part` Merge · Streaming Encryption · Multi-select

- Go 版 v2.7-go 正式版附 Go APK，与主线 v2.7（Latest）同步发布，双版本同步。
- `.part` 合并：`.part` 分片合并与分片合并精细识别（批处理每组 4 个，只在工作台进行），接续 v2.5 `.part` 合并项目。
- 流式加密：文件以流式方式加密 / 解密处理，面向大文件与加密存储。
- 多选：支持多选文件，批量导入、合并与管理。
- EN: Go edition v2.7-go stable with Go APK, in sync with mainline v2.7 (Latest); both editions stay in sync.
- `.part` merge: `.part` shard merging with fine-grained shard-merge recognition (workspace batch processing, in groups of 4), carrying forward the v2.5 `.part` merge project.
- Streaming encryption: files are encrypted / decrypted as streams, for large files and encrypted storage.
- Multi-select: select multiple files for batch import, merging and management.

## 中文

gitdroid-Homelab 是个人离线本地盘（Local Disk）+ 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。本分支（`go`）是其 **Go 版**：服务端以 Go 重写，并按模块化方式组织。

### Go 版要点

- **服务端 Go 重写**：服务端代码位于 `server-go/`，以 Go 重新实现，目标是更轻的部署与更清晰的模块边界；Go 适配器由 Go 代码实现。
- **与主线 v2.7 同步**：`.part` 合并、流式加密、多选，以及延续能力——自适应适配器自动路由五档、蓝狐（Blue Fox）强制竖屏、本地盘（Local Disk）不限量、中英双语标签静态呈现。
- **模块化**：服务端按模块拆分（`server-go/modules/`），PDF 引擎等能力以模块形式组织（`server-go/modules/pdfengine/`），可独立演进、按需取舍；可选能力以 `.micb` 模块包按需导入。
- **客户端**：Android 客户端位于 `server-go/android/`。
- **正式发布定位**：v2.7-go 为 Go 版正式发布，与主线 v2.7（Latest）并列供用户按需选择。
- **下载**：从 [v2.7-go Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7-go) 下载 Go 版 APK `gitdroid-Homelab-go.apk`（4.61 MB），在 Android 设备上安装。
- **详细说明**：见本分支 [`README-go.md`](README-go.md)。

### 与主线的区别

| | 主线 v2.7（Latest） | Go 版 v2.7-go（本分支） |
| --- | --- | --- |
| 分支 | `main` | `go` |
| 定位 | 正式版（Latest） | 正式版（与主线并列供选） |
| 服务端 | 主线实现 | Go 重写（`server-go/`） |
| 模块化 | 模块化折中档：MuPDF、Monaco 语言包拆为 `.micb` 模块包按需导入 | 服务端模块化：`server-go/modules/`（含 PDF 引擎模块） |
| APK | `gitdroid-Homelab.apk`，2.63 MB | `gitdroid-Homelab-go.apk`，4.61 MB |

> 注：旧版 v2.0 存在闪退问题，已封存（archived），请勿安装；请改用 v2.7 / v2.7-go。Codeberg 镜像同步 v2.7 说明，因配额尚未批准未上传 APK，请从 GitHub 下载。

## English

gitdroid-Homelab is a personal offline Local Disk + workspace: a local file library running on an Android device — no computer and no internet connection needed — for browsing, previewing and managing files on the device or over the LAN. This branch (`go`) is its **Go edition**: the server side is rewritten in Go and organized in modules.

### Go edition highlights

- **Server rewritten in Go**: the server lives in `server-go/`, reimplemented in Go for lighter deployment and clearer module boundaries; the Go adapter is implemented in Go code.
- **In sync with mainline v2.7**: `.part` merge, streaming encryption and multi-select, plus carried-over capabilities — adaptive adapter with five-tier auto-routing, Blue Fox forced portrait, unlimited Local Disk, and static bilingual (Chinese/English) labels.
- **Modular design**: the server is split into modules (`server-go/modules/`); capabilities such as the PDF engine are organized as modules (`server-go/modules/pdfengine/`), evolving independently and taken as needed; optional capabilities ship as `.micb` module packages imported on demand.
- **Client**: the Android client lives in `server-go/android/`.
- **Official release**: v2.7-go is the official Go-edition release, offered alongside mainline v2.7 (Latest) for users to choose.
- **Download**: get the Go-edition APK `gitdroid-Homelab-go.apk` (4.61 MB) from the [v2.7-go release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7-go) and install it on an Android device.
- **Details**: see [`README-go.md`](README-go.md) on this branch.

### How it differs from the mainline

| | Mainline v2.7 (Latest) | Go edition v2.7-go (this branch) |
| --- | --- | --- |
| Branch | `main` | `go` |
| Status | Official release (Latest) | Official release (alongside the mainline) |
| Server | Mainline implementation | Rewritten in Go (`server-go/`) |
| Modularity | Modular compromise: MuPDF and Monaco language packs ship as optional `.micb` module packs | Server-side modularity: `server-go/modules/` (including the PDF engine module) |
| APK | `gitdroid-Homelab.apk`, 2.63 MB | `gitdroid-Homelab-go.apk`, 4.61 MB |

> Note: the old v2.0 crashes on launch and has been archived — do not install it; use v2.7 / v2.7-go instead. The Codeberg mirror syncs the v2.7 description only, with no APK attached as its quota has not been approved yet — download from GitHub.
