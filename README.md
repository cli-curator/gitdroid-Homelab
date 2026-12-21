# gitdroid-Homelab v2.7

[中文](#中文) · [English](#english)

## v2.7 `.part` 合并 · 流式加密 · 多选 / `.part` Merge · Streaming Encryption · Multi-select

- 双版本：主线 v2.7 Latest 附 APK，Go 版 v2.7-go 正式版附 Go APK，双版本同步。
- `.part` 合并：`.part` 分片合并与分片合并精细识别（批处理每组 4 个，只在工作台进行），接续 v2.5 `.part` 合并项目。
- 流式加密：文件以流式方式加密 / 解密处理，面向大文件与加密存储。
- 多选：支持多选文件，批量导入、合并与管理。
- 延续能力：自适应适配器自动路由五档、蓝狐（Blue Fox）强制竖屏、本地盘（Local Disk）不限量、中英双语标签静态呈现。
- EN: Mainline v2.7 Latest with APK; Go v2.7-go stable with Go APK, both editions in sync.
- `.part` merge: `.part` shard merging with fine-grained shard-merge recognition (workspace batch processing, in groups of 4), carrying forward the v2.5 `.part` merge project.
- Streaming encryption: files are encrypted / decrypted as streams, for large files and encrypted storage.
- Multi-select: select multiple files for batch import, merging and management.
- Carried over: adaptive adapter with five-tier auto-routing, Blue Fox forced portrait, unlimited Local Disk, and static bilingual (Chinese/English) labels.

> **⚠️ v2.0 已封存，请勿安装：** v2.0 存在闪退问题，已封存（archived）。请改用当前版本 **v2.7**。
> **⚠️ v2.0 is archived — do not install:** v2.0 crashes on launch and has been archived. Please use the current release, **v2.7**, instead.

## 中文

gitdroid-Homelab 是个人离线本地盘（Local Disk）+ 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。

### v2.7 要点

- **当前版本为 v2.7**：主线 v2.7（Latest）与 Go 版 v2.7-go（正式版）同步发布。
- **`.part` 合并**：`.part` 分片合并与分片合并精细识别（批处理每组 4 个，只在工作台进行）。
- **流式加密**：文件以流式方式加密 / 解密处理，面向大文件与加密存储。
- **多选**：支持多选文件，批量导入、合并与管理。
- **延续能力**：自适应适配器自动路由五档、蓝狐（Blue Fox）强制竖屏、本地盘（Local Disk）不限量、中英双语标签静态呈现、模块化折中档（可选能力以 `.micb` 模块包按需导入）。
- **v2.0 已封存，勿装**：v2.0 存在闪退问题，已封存，请勿下载或安装 v2.0。

### 下载与安装

1. 主线版：从 [GitHub v2.7 Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7) 下载 `gitdroid-Homelab.apk`（2.63 MB），在 Android 设备上安装。
2. Go 版：从 [GitHub v2.7-go Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7-go) 下载 `gitdroid-Homelab-go.apk`（4.61 MB）。
3. Codeberg 镜像（[YUMMRED-PAN/gitdroid-Homelab](https://codeberg.org/YUMMRED-PAN/gitdroid-Homelab/releases/tag/v2.7)）同步 v2.7 说明；因配额尚未批准，Codeberg 未上传 APK 附件，请从 GitHub 下载 APK。

### 功能概览

- **本地盘（Local Disk）**：文件保存在本机、离线可用，且不限量。
- **工作台**：集中处理导入、`.part` 分片合并等批处理任务。
- **中央导入**：统一入口导入文件与 `.micb` 包，导入后自动分类。
- **流式加密**：文件以流式方式加密 / 解密处理，面向大文件与加密存储。
- **多选**：多选文件批量导入、合并与管理。
- **预览**：在本机或局域网内预览文件。
- **回收站**：误删文件可回收恢复。
- **中英双语**：界面标签中英双语静态呈现，不动态翻译，浏览与操作更流畅。

### 说明

本项目为个人备份 / 本地文件管理工具，数据保存在设备本地。请自行妥善备份重要文件。

---

## English

gitdroid-Homelab is a personal offline Local Disk + workspace: a local file library running on an Android device. Browse, preview and manage files on the device or over the LAN — no computer and no internet connection required.

### v2.7 highlights

- **Current version: v2.7** — mainline v2.7 (Latest) and the Go edition v2.7-go (stable) are released in sync.
- **`.part` merge**: `.part` shard merging with fine-grained shard-merge recognition (workspace batch processing, in groups of 4).
- **Streaming encryption**: files are encrypted / decrypted as streams, for large files and encrypted storage.
- **Multi-select**: select multiple files for batch import, merging and management.
- **Carried over**: adaptive adapter with five-tier auto-routing, Blue Fox forced portrait, unlimited Local Disk, static bilingual (Chinese/English) labels, and the modular compromise tier (optional capabilities as `.micb` module packages, imported on demand).
- **v2.0 is archived — do not install**: v2.0 crashes on launch and has been archived.

### Download and install

1. Mainline: download `gitdroid-Homelab.apk` (2.63 MB) from the [GitHub v2.7 release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7) and install it on an Android device.
2. Go edition: download `gitdroid-Homelab-go.apk` (4.61 MB) from the [GitHub v2.7-go release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.7-go).
3. The Codeberg mirror ([YUMMRED-PAN/gitdroid-Homelab](https://codeberg.org/YUMMRED-PAN/gitdroid-Homelab/releases/tag/v2.7)) syncs the v2.7 description; as its quota has not been approved yet, no APK is attached there — download the APK from GitHub.

### Features

- **Local Disk**: files stay on the device, available offline, with no quota limit.
- **Workspace**: central place for import, `.part` shard merging and other batch tasks.
- **Central import**: one entry point for files and `.micb` packages, classified automatically after import.
- **Streaming encryption**: files are encrypted / decrypted as streams, for large files and encrypted storage.
- **Multi-select**: batch import, merging and management of multiple selected files.
- **Preview**: preview files on the device or over the LAN.
- **Recycle bin**: recover accidentally deleted files.
- **Bilingual UI**: Chinese/English labels are rendered statically, with no dynamic translation, for smoother browsing and operation.

### Notes

This is a personal backup / local file management tool; data stays on the device. Please keep your own backups of important files.
