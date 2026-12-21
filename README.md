# gitdroid-Homelab v2.3-go（Go 版 / Go edition）

[中文](#中文) · [English](#english)

> **✅ 正式 Go 版（official Go edition）：** 本页是 `go` 分支的专属说明。Go 版已正式发布，与主线并列供用户按需选择：主线 **v2.3**（Latest）与 Go 版 **v2.3-go** 均为正式版，偏好主线实现请用主线版，偏好 Go 服务端请用 Go 版。
> **✅ Official Go edition:** This page describes the `go` branch. The Go edition is now an official release, offered alongside the mainline for users to choose: mainline **v2.3** (Latest) and Go edition **v2.3-go** are both official releases — use the mainline edition if you prefer the mainline implementation, or the Go edition if you prefer the Go server.

## 中文

gitdroid-Homelab 是个人离线本地盘（Local Disk）+ 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。本分支（`go`）是其 **Go 版**：服务端以 Go 重写，并按模块化方式组织。

### Go 版要点
- **服务端 Go 重写**：服务端代码位于 `server-go/`，以 Go 重新实现，目标是更轻的部署与更清晰的模块边界。
- **模块化**：服务端按模块拆分（`server-go/modules/`），PDF 引擎等能力以模块形式组织（`server-go/modules/pdfengine/`），可独立演进、按需取舍。
- **客户端**：Android 客户端位于 `server-go/android/`。
- **正式发布定位**：v2.3-go 为 Go 版正式发布，与主线 v2.3（Latest）并列供用户按需选择。
- **下载**：从 [v2.3-go Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.3-go) 下载 Go 版 APK `gitdroid-Homelab-go.apk`（约 4.8MB）。
- **详细说明**：见本分支 [`README-go.md`](README-go.md)。

### 与主线的区别
| | 主线 v2.3（Latest） | Go 版 v2.3-go（本分支） |
| --- | --- | --- |
| 分支 | `main` | `go` |
| 定位 | 正式版（Latest） | 正式版（与主线并列供选） |
| 服务端 | 主线实现 | Go 重写（`server-go/`） |
| 模块化 | 模块化折中档：MuPDF、Monaco 语言包拆为 `.micb` 模块包按需导入 | 服务端模块化：`server-go/modules/`（含 PDF 引擎模块） |
| APK | 约 2.7MB，另附 `.micb` 模块包 | `gitdroid-Homelab-go.apk`，约 4.8MB |

> 注：旧版 v2.0 存在闪退问题，已封存（archived），请勿安装。

## English

gitdroid-Homelab is a personal offline local disk + workspace: a local file library running on an Android device — no computer and no internet connection needed — for browsing, previewing, and managing files on the device or over the local network. This branch (`go`) is its **Go edition**: the server is rewritten in Go and organized in a modular way.

### Go edition highlights
- **Server rewritten in Go**: the server lives in `server-go/`, reimplemented in Go for lighter deployment and clearer module boundaries.
- **Modular design**: the server is split into modules (`server-go/modules/`); capabilities such as the PDF engine are organized as modules (`server-go/modules/pdfengine/`) that can evolve independently.
- **Client**: the Android client lives in `server-go/android/`.
- **Official release**: v2.3-go is the official Go-edition release, offered alongside mainline v2.3 (Latest) for users to choose.
- **Download**: get the Go-edition APK `gitdroid-Homelab-go.apk` (about 4.8 MB) from the [v2.3-go Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.3-go).
- **Details**: see [`README-go.md`](README-go.md) on this branch.

### How it differs from the mainline
| | Mainline v2.3 (Latest) | Go edition v2.3-go (this branch) |
| --- | --- | --- |
| Branch | `main` | `go` |
| Status | Official release (Latest) | Official release (alongside the mainline) |
| Server | Mainline implementation | Rewritten in Go (`server-go/`) |
| Modularity | Modular compromise: MuPDF and Monaco language packs ship as optional `.micb` module packs | Server-side modules: `server-go/modules/` (including the PDF engine module) |
| APK | About 2.7 MB, plus `.micb` module packs | `gitdroid-Homelab-go.apk`, about 4.8 MB |

> Note: the old v2.0 crashes on launch and has been archived — do not install it.
