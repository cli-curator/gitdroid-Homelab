# gitdroid-Homelab v2.0

[中文](#中文) · [English](#english)

## 中文

gitdroid-Homelab 是个人离线本地盘（Local Disk）+ 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。

v2.0 延续模块化组织：本地盘、工作台、中央导入、预览与回收站等能力各自成模块，模块之间通过统一入口衔接。

### v2.0 要点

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
4. 在本机或同一局域网内浏览、预览和管理文件。

### 数据与安全

个人数据集中收纳于 `.micb` 加密包，便于离线保存与迁移；导入完成后自动合并 `.part` 分片并进行哈希校验，如有分片缺失会明确提示，不会静默生成不完整文件。

### 版本历史

- **v2.0**：云盘改名本地盘（Local Disk）；中英语言设置；分片合并精细识别，批处理每组 4 个、只在工作台；`.micb` 导入自动分类到目录 / 文件夹；本地盘不限量。
- **v1.9**：云盘不限量；分片合并与阶梯限额只在工作台仓库。
- **v1.8**：导入后自动合并 `.part` 分片、哈希校验、缺片明示。
- **v1.7**：`.micb` 流式解密导入；阶梯限额；回收站恢复修复。
- **v1.6**：模块化组织；`.micb` 导入直写；数据集中于 `.micb` 加密包。

---

## English

gitdroid-Homelab is a personal offline Local Disk + workspace: a local file library running on an Android device. No computer and no internet connection are required to browse, preview, and manage files on the device or over the local network.

v2.0 keeps the modular design: Local Disk, workspace, central import, preview, and recycle bin are separate modules connected through a unified entry point.

### What's new in v2.0

- **Cloud drive renamed to Local Disk**: the former “cloud drive” is now officially “本地盘 / Local Disk”, emphasizing on-device, offline storage.
- **Chinese / English language setting**: switch the interface language between 中文 and English in Settings.
- **Fine-grained shard-merge recognition**: shard merging uses finer recognition; batch processing runs in groups of 4 and only in the workspace.
- **Automatic `.micb` import classification**: after importing a `.micb` package, its contents are automatically classified into the corresponding directories / folders.
- **Unlimited Local Disk**: Local Disk is unlimited and no longer constrained by tiered quotas.

### Modules

- **Local Disk**: file storage and browsing, unlimited.
- **Workspace**: everyday operations; shard-merge batch processing happens only here, in groups of 4.
- **Central import**: unified import entry; `.micb` contents are automatically classified into directories / folders after import.
- **Preview**: file opening and routing.
- **Recycle bin**: controlled recovery of deleted content.

### Getting started

1. Install the APK on an Android device (see [Releases](https://github.com/cli-curator/gitdroid-Homelab/releases)).
2. Open the app and choose 中文 or English in Settings.
3. Import files or a `.micb` encrypted package via central import; contents enter Local Disk and are classified automatically.
4. Browse, preview, and manage files on the device or on the same local network.

### Data and security

Personal data is kept in `.micb` encrypted packages for offline storage and migration. After import, `.part` shards are merged automatically and verified by hash; missing shards are reported explicitly instead of silently producing incomplete files.

### Version history

- **v2.0**: cloud drive renamed to Local Disk; Chinese / English language setting; fine-grained shard-merge recognition with batch processing in groups of 4, workspace only; automatic `.micb` import classification into directories / folders; unlimited Local Disk.
- **v1.9**: unlimited cloud drive; shard merging and tiered quotas limited to the workspace repository.
- **v1.8**: automatic `.part` shard merging after import, hash verification, explicit missing-shard reporting.
- **v1.7**: streaming `.micb` decryption import; tiered quotas; recycle-bin recovery fix.
- **v1.6**: modular design; direct `.micb` import; data centralized in `.micb` encrypted packages.
