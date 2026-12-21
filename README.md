# gitdroid-Homelab v2.3-go（Go 版 / Go edition）

[中文](#中文) · [English](#english)

> **🧪 实验候选（experimental candidate）：** 本页是 `go` 分支的专属说明，不是主线版本说明。Go 版为实验候选构建，尚未替代主线；求稳请用主线 **v2.3**（Latest），尝鲜与验证 Go 服务端请用 **v2.3-go**。
> **🧪 Experimental candidate:** This page describes the `go` branch only — it is not the mainline release. The Go edition is an experimental candidate and does not replace the mainline yet. For stability use mainline **v2.3** (Latest); to try and validate the Go server, use **v2.3-go**.

## 中文

gitdroid-Homelab 是个人离线本地盘（Local Disk）+ 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。本分支（`go`）是其 **Go 版**：服务端以 Go 重写，并按模块化方式组织。

### Go 版要点

- **服务端 Go 重写**：服务端代码位于 `server-go/`，以 Go 重新实现，目标是更轻的部署与更清晰的模块边界。
- **模块化**：服务端按模块拆分（`server-go/modules/`），PDF 引擎等能力以模块形式组织（`server-go/modules/pdfengine/`），可独立演进、按需取舍。
- **客户端**：Android 客户端位于 `server-go/android/`。
- **实验候选定位**：v2.3-go 为实验候选版（pre-release），用于验证 Go 服务端与模块化结构，功能与稳定性仍在打磨，不作为主线推荐版。
- **下载**：从 [v2.3-go Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.3-go) 下载 Go 版 APK `gitdroid-Homelab-go.apk`（约 4.8MB）。
- **详细说明**：见本分支 [`README-go.md`](README-go.md)。

### 与主线的区别

| | 主线 v2.3（Latest） | Go 版 v2.3-go（本分支） |
| --- | --- | --- |
| 分支 | `main` | `go` |
| 定位 | 正式推荐版 | 实验候选（pre-release） |
| 服务端 | 主线实现 | **Go 重写**（`server-go/`） |
| 模块化 | 模块化折中档：MuPDF、Monaco 语言包拆为 `.micb` 模块包按需导入 | 服务端模块化：`server-go/modules/`（含 PDF 引擎模块） |
| APK | 约 2.7MB，另附 `.micb` 模块包 | `gitdroid-Homelab-go.apk`，约 4.8MB |

> 注：旧版 v2.0 存在闪退问题，已封存（archived），请勿安装。

## English

gitdroid-Homelab is a personal offline local disk + workspace: a local file library running on an Android device — no computer and no internet connection needed — for browsing, previewing and managing files on-device or over the LAN. This branch (`go`) is its **Go edition**: the server is rewritten in Go and organized in a modular way.

### Go edition highlights

- **Server rewritten in Go**: the server lives in `server-go/`, reimplemented in Go for lighter deployment and clearer module boundaries.
- **Modular design**: the server is split into modules (`server-go/modules/`); capabilities such as the PDF engine are organized as modules (`server-go/modules/pdfengine/`) that can evolve independently.
- **Client**: the Android client lives in `server-go/android/`.
- **Experimental candidate**: v2.3-go is an experimental candidate (pre-release) for validating the Go server and its modular structure. Features and stability are still being polished; it is not the recommended mainline build.
- **Download**: get the Go-edition APK `gitdroid-Homelab-go.apk` (about 4.8 MB) from the [v2.3-go Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.3-go).
- **Details**: see [`README-go.md`](README-go.md) on this branch.

### How it differs from the mainline

| | Mainline v2.3 (Latest) | Go edition v2.3-go (this branch) |
| --- | --- | --- |
| Branch | `main` | `go` |
| Status | Recommended release | Experimental candidate (pre-release) |
| Server | Mainline implementation | **Rewritten in Go** (`server-go/`) |
| Modularity | Modular compromise: MuPDF and Monaco language packs ship as optional `.micb` module packs | Server-side modules: `server-go/modules/` (including the PDF engine module) |
| APK | About 2.7 MB, plus `.micb` module packs | `gitdroid-Homelab-go.apk`, about 4.8 MB |

> Note: the old v2.0 crashes on launch and has been archived — do not install it.
