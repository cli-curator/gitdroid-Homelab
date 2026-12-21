# go 分支说明 / Go Branch — v2.7-go

[中文](#中文) · [English](#english)

> 本文件说明 `go` 分支的用途。Go 版已正式发布，与主线 `main` 并列供用户按需选择；主线 v2.7 为 Latest，Go 版正式发布为 **v2.7-go**，与主线 v2.7 同步。
> This file explains the purpose of the `go` branch. The Go edition is an official release, offered alongside the mainline `main` branch for users to choose; mainline v2.7 is Latest, and the Go edition is officially released as **v2.7-go**, in sync with mainline v2.7.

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

- **Go 版正式分支**：`go` 分支为正式 Go 版分支，与主线并列供用户按需选择；当前正式发布为 **v2.7-go**，主线 v2.7 为 Latest。
- **服务端 Go 重写**：服务端以 Go 重写，Go 适配器由 Go 代码实现。
- **与主线 v2.7 同步**：`.part` 合并、流式加密、多选，以及延续能力——自适应适配器自动路由五档、蓝狐（Blue Fox）强制竖屏、本地盘（Local Disk）不限量、中英双语标签静态呈现。
- **模块化**：模块化折中档，可选能力以 `.micb` 模块包按需导入；PDF 引擎拆为独立模块，按需加载与导入，与核心功能解耦。
- **下载**：从 [GitHub v2.7-go Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7-go) 下载 `gitdroid-Homelab-go.apk`（4.61 MB），在 Android 设备上安装；主线版见 [v2.7（Latest）](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7)。

## English

- **Official Go branch**: The `go` branch is the official Go-edition branch, offered alongside the mainline for users to choose; the current official release is **v2.7-go**, and mainline v2.7 is Latest.
- **Server rewritten in Go**: The server side is rewritten in Go, and the Go adapter is implemented in Go code.
- **In sync with mainline v2.7**: `.part` merge, streaming encryption and multi-select, plus carried-over capabilities — adaptive adapter with five-tier auto-routing, Blue Fox forced portrait, unlimited Local Disk, and static bilingual (Chinese/English) labels.
- **Modular**: modular compromise tier, with optional capabilities as `.micb` module packages imported on demand; the PDF engine is modularized as a separate module, loaded and imported on demand and decoupled from the core features.
- **Download**: download `gitdroid-Homelab-go.apk` (4.61 MB) from the [GitHub v2.7-go release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7-go) and install it on an Android device; for the mainline edition, see [v2.7 (Latest)](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7).

## 说明 / Notes

- 本分支为正式 Go 版分支，正式发布为 v2.7-go；主线 v2.7 为 Latest。Codeberg 镜像同步 v2.7 说明，因配额尚未批准未上传 APK，请从 GitHub 下载。
- This is the official Go-edition branch, officially released as v2.7-go; mainline v2.7 is Latest. The Codeberg mirror syncs the v2.7 description only, with no APK attached as its quota has not been approved yet — download from GitHub.
