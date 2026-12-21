# gitdroid-Homelab v2.1

[中文](#中文) · [English](#english)

> **⚠️ v2.0 已封存，请勿安装：** v2.0 存在闪退问题，已封存（archived）。请改用当前版本 **v2.1**。
> **⚠️ v2.0 is archived — do not install:** v2.0 crashes on launch and has been archived. Please use the current release, **v2.1**, instead.

## 中文

gitdroid-Homelab 是个人离线本地盘（Local Disk）+ 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。

v2.1 延续模块化组织：本地盘、工作台、中央导入、预览与回收站等能力各自成模块，模块之间通过统一入口衔接。

### v2.1 要点

- **当前版本为 v2.1**：请从 Releases 下载 v2.1 的 APK 安装。
- **v2.0 已封存，勿装**：v2.0 存在闪退问题，已封存，请勿下载或安装 v2.0。
- **云盘改名本地盘（Local Disk）**：原“云盘”正式改名为“本地盘 / Local Disk”，强调文件保存在本机、离线可用。
- **中英语言设置**：可在设置中切换中文 / English 界面语言。
- **分片合并精细识别**：分片合并采用更精细的识别方式；批处理每组 4 个，且只在工作台进行。
- **`.micb` 导入自动分类**：导入 `.micb` 后，内容自动分类到对应目录 / 文件夹。
- **本地盘不限量**：本地盘不限量，不再受阶梯限额约束。

### 模块

- **本地盘（Local Disk）**：文件存储与浏览，不限量。
- **工作台**：日常操作入口；分片合并批处理只在此进行，每组 4 个。
- **中央导入**：统一接收导入内容；`.micb` 导入后自动分类到对应目录 / 文件夹。
- **预览**：文件打开与路由。
- **回收站**：删除内容的受控恢复。

### 使用

1. 在 Android 设备上安装 APK（见 [Releases](https://github.com/cli-curator/gitdroid-Homelab/releases)）。
2. 打开应用，在设置中选择中文或 English。
3. 通过中央导入导入文件或 `.micb` 加密包，内容进入本地盘并自动分类。
4. 在本地盘中浏览、预览和管理文件；在工作台进行分片合并批处理（每组 4 个）。

### 下载与安装

- 最新版：**v2.1**，见 [Releases](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.1)。
- **v2.0 已封存（闪退），请勿安装。**
- 在 Android 设备上下载并安装 `gitdroid-Homelab.apk`（需允许安装未知来源应用）。
- 首次打开后按提示授予所需权限，即可离线使用。

### 版本说明

- **v2.1（当前版本）**：请使用此版本。
- **v2.0（已封存，勿装）**：存在闪退问题，已封存；本地盘改名、中英语言设置、分片合并精细识别、`.micb` 自动分类、本地盘不限量等改动请在 v2.1 中使用。
- **v1.x**：旧版“云盘”系列，已被本地盘（Local Disk）取代，仅作历史保留。

### 隐私

- 文件与数据保存在本机，离线可用，不依赖外网。
- `.micb` 为加密包格式，导入后在本机解密与分类。

---

## English

gitdroid-Homelab is a personal offline Local Disk + workspace: a local file library running on an Android device. No computer and no internet connection are required to browse, preview, and manage files on the device or over the local network.

v2.1 keeps the modular organization: Local Disk, workspace, central import, preview, and recycle bin are separate modules connected through a unified entry point.

### What's new in v2.1

- **v2.1 is the current release**: download and install the v2.1 APK from Releases.
- **v2.0 is archived — do not install**: v2.0 crashes on launch and has been archived. Do not download or install v2.0.
- **Renamed to Local Disk**: the former “cloud disk” is now officially “本地盘 / Local Disk”, emphasizing on-device, offline storage.
- **Chinese / English language setting**: switch the UI language between 中文 and English in Settings.
- **Finer shard-merge recognition**: shard merging uses finer-grained recognition; batch processing runs in groups of 4, only in the workspace.
- **Automatic `.micb` classification**: after importing a `.micb` file, its contents are automatically classified into the corresponding directories / folders.
- **Unlimited Local Disk**: Local Disk is unlimited, no longer constrained by tiered quotas.

### Modules

- **Local Disk**: file storage and browsing, unlimited.
- **Workspace**: the everyday entry point; shard-merge batch processing happens only here, in groups of 4.
- **Central import**: a unified intake for imported content; `.micb` imports are auto-classified into the corresponding directories / folders.
- **Preview**: file opening and routing.
- **Recycle bin**: controlled recovery of deleted content.

### Usage

1. Install the APK on an Android device (see [Releases](https://github.com/cli-curator/gitdroid-Homelab/releases)).
2. Open the app and choose 中文 or English in Settings.
3. Import files or `.micb` encrypted packages via central import; contents enter Local Disk and are auto-classified.
4. Browse, preview, and manage files in Local Disk; run shard-merge batches (groups of 4) in the workspace.

### Download & install

- Latest: **v2.1**, see [Releases](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.1).
- **v2.0 is archived (crashes on launch) — do not install it.**
- Download and install `gitdroid-Homelab.apk` on an Android device (allow installation from unknown sources).
- On first launch, grant the requested permissions and use it offline.

### Versions

- **v2.1 (current)**: please use this release.
- **v2.0 (archived — do not install)**: crashes on launch and has been archived; use the Local Disk rename, Chinese/English setting, finer shard-merge recognition, automatic `.micb` classification, and unlimited Local Disk in v2.1 instead.
- **v1.x**: the former “cloud disk” series, superseded by Local Disk; kept for history only.

### Privacy

- Files and data stay on the device and work offline, without relying on the internet.
- `.micb` is an encrypted package format, decrypted and classified locally after import.

---

[Latest Release](https://github.com/cli-curator/gitdroid-Homelab/releases/tag/v2.1) · [All Releases](https://github.com/cli-curator/gitdroid-Homelab/releases)
