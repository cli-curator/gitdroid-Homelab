# gitdroid-Homelab v2.4

[中文](#中文) · [English](#english)
## v2.4 自适应版 / Adaptive
- 双版本：主线v2.4 Latest附APK，Go版v2.4-go正式版附Go APK。
- 自适应适配器自动路由五档：按设备与环境自动选档，无需手动选择，环境变化自动重路由。
  - 蓝狐强制竖屏：Blue Fox界面锁定竖屏，避免横屏错位。
  - Go适配器Go代码：Go版适配器由Go代码实现，与主线同步。
  - EN: Mainline v2.4 Latest with APK; Go v2.4-go stable with Go APK.
  - Adaptive adapter: five-tier auto-routing, no manual choice.
  - Blue Fox: forced portrait.
  - Go adapter in Go code, in sync with mainline.
 


> **⚠️ v2.0 已封存，请勿安装：** v2.0 存在闪退问题，已封存（archived）。请改用当前版本 **v2.4**。
> **⚠️ v2.0 is archived — do not install:** v2.0 crashes on launch and has been archived. Please use the current release, **v2.4**, instead.

## 中文

gitdroid-Homelab 是个人离线本地盘（Local Disk）+ 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。

v2.3 采用**模块化折中档**：核心能力保留在 APK 内，较重或按需使用的能力拆为 `.micb` 模块包随 Release 提供，按需导入，兼顾体积与完整功能。

### v2.3 要点

- **当前版本为 v2.3**：请从 Releases 下载 v2.3 的 APK 安装，APK 约 **2.7MB**。
- **模块化折中档**：核心 APK 瘦身，可选能力模块化，不用则不装，需要时再导入对应 `.micb` 模块包。
- **MuPDF 模块化**：MuPDF（PDF 渲染）不再内置于 APK，改为独立模块包 `gitdroid-module-mupdf.micb`，需要 PDF 预览时导入。
- **Monaco 瘦身**：Monaco 编辑器语言包拆出为 `gitdroid-module-monaco-langs.micb`，核心编辑器保留，语言支持按需导入。
- **模块包随 Release 提供**：v2.3 Release 附 APK 与两个模块包（MuPDF、Monaco 语言包），导入 `.micb` 后内容自动分类到对应目录 / 文件夹。
- **延续 v2.2 能力**：中英双语标签静态呈现、本地盘（Local Disk）不限量、分片合并精细识别（批处理每组 4 个，只在工作台进行）。
- **v2.0 已封存，勿装**：v2.0 存在闪退问题，已封存，请勿下载或安装 v2.0。

### 下载与安装

1. 从 [Releases](https://github.com/cli-curator/gitdroid-Homelab/releases) 下载 v2.3 的 `gitdroid-Homelab.apk`（约 2.7MB）并安装。
2. 按需下载模块包：需要 PDF 预览时导入 `gitdroid-module-mupdf.micb`；需要 Monaco 更多语言支持时导入 `gitdroid-module-monaco-langs.micb`。
3. 在应用内通过中央导入导入 `.micb` 模块包，内容会自动分类。

### 功能概览

- **本地盘（Local Disk）**：原“云盘”改名为“本地盘”，文件保存在本机、离线可用，且不限量。
- **工作台**：集中处理导入、分片合并等批处理任务。
- **中央导入**：统一入口导入文件与 `.micb` 包，导入后自动分类。
- **预览**：在本机或局域网内预览文件；PDF 预览由 MuPDF 模块提供，代码编辑由 Monaco 提供。
- **回收站**：误删文件可回收恢复。
- **中英双语**：界面标签中英双语静态呈现，不动态翻译，浏览与操作更流畅。

### 说明

本项目为个人备份 / 本地文件管理工具，数据保存在设备本地。请自行妥善备份重要文件。

---

## English

gitdroid-Homelab is a personal offline Local Disk + workspace: a local file library running on an Android device. No computer and no internet connection are required — browse, preview and manage files on the device itself or over the local network.

v2.3 takes a **modular compromise** approach: core features stay in the APK, while heavier or optional capabilities ship as `.micb` module packages alongside the Release and are imported on demand, balancing size against completeness.

### v2.3 highlights

- **Current version: v2.3** — download the v2.3 APK from Releases; the APK is about **2.7MB**.
- **Modular compromise tier**: a slim core APK with optional capabilities as modules — skip what you do not need, import a `.micb` module package when you do.
- **MuPDF as a module**: MuPDF (PDF rendering) is no longer bundled in the APK; it ships as the separate `gitdroid-module-mupdf.micb` package. Import it when you need PDF preview.
- **Slimmed Monaco**: Monaco editor language packs are split out into `gitdroid-module-monaco-langs.micb`; the core editor remains, language support is imported on demand.
- **Module packages in the Release**: the v2.3 Release includes the APK plus both module packages (MuPDF and Monaco languages). Imported `.micb` content is automatically classified into the corresponding folders.
- **Carried over from v2.2**: static bilingual (Chinese/English) labels, unlimited Local Disk, and fine-grained shard merging (batches of 4, in the workspace only).
- **v2.0 is archived — do not install**: v2.0 crashes on launch and has been archived; do not download or install v2.0.

### Download & install

1. Download `gitdroid-Homelab.apk` (about 2.7MB) for v2.3 from [Releases](https://github.com/cli-curator/gitdroid-Homelab/releases) and install it.
2. Download module packages as needed: import `gitdroid-module-mupdf.micb` for PDF preview, and `gitdroid-module-monaco-langs.micb` for additional Monaco language support.
3. Import `.micb` module packages through the central import in the app; content is classified automatically.

### Features

- **Local Disk**: formerly “cloud drive”, renamed to Local Disk — files live on the device, work offline, and are unlimited.
- **Workspace**: central place for import, shard merging and other batch tasks.
- **Central import**: one entry point for files and `.micb` packages, with automatic classification after import.
- **Preview**: preview files on-device or over LAN; PDF preview is provided by the MuPDF module and code editing by Monaco.
- **Recycle bin**: recover accidentally deleted files.
- **Bilingual UI**: Chinese/English labels are rendered statically, with no dynamic translation, for smoother browsing and operation.

### Notes

This is a personal backup / local file management tool; data is stored locally on the device. Please keep your own backups of important files.
