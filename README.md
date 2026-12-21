# gitdroid-Homelab v1.9

gitdroid-Homelab 是个人离线云盘 + 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。

v1.9 延续模块化组织：云盘、工作台、中央导入、预览与回收站等能力各自成模块，模块之间通过统一入口衔接。

## v1.9 要点

- 云盘不限量：云盘不限量，不再受阶梯限额约束。

- 分片合并与阶梯限额只在工作台仓库：分片合并与阶梯限额仅适用于工作台仓库，不适用于云盘。

- v1.8 已封存归档：v1.8 已封存归档，当前版本为 v1.9。


## v1.8 要点

- **导入后自动合并 `.part` 分片**：导入完成后，自动合并 `.part` 分片，无需手动拼接。
- **哈希校验**：合并后进行哈希校验，确认文件完整性。
- **缺片明示**：如有分片缺失，会明确提示缺失情况，不会静默生成不完整文件。

## v1.7 要点

- **流式解密导入**：`.micb` 加密包以流式方式解密并导入，边解密边写入云盘。
- **阶梯限额**：单文件上限 100MB；单包 ≤79MB 时总限 1.5GB；80–100MB 时总限 500MB。
- **回收站恢复修复**：修复回收站内容恢复的问题，删除内容可正常受控恢复。

## v1.6 要点

- **模块化说明**：应用按模块划分职责，云盘负责文件存储与浏览，工作台负责日常操作入口，中央导入负责统一接收导入内容，预览模块负责文件打开与路由，回收站负责删除内容的受控恢复。
- **无限模块缺口统一指向中央导入**：无限模块的缺口不再分散处理，统一指向中央导入入口，由中央导入集中承接。
- **`.micb` 导入直写云盘**：导入 `.micb` 加密包时，内容直接写入云盘，无需再经中间步骤手动搬运。
- **数据集中 `.micb` 加密包**：个人数据集中收纳于 `.micb` 加密包，便于离线保存与迁移。
- **访问码机制**：通过访问码进入工作台；回收站同样受访问码保护，删除内容不会被无码查看或恢复。
- **PDF 自动路由**：打开 PDF 时自动路由到合适的预览方式。
- **离线优先**：个人离线云盘与工作台一体，不依赖云端服务。

## 模块一览

| 模块 | 职责 |
| --- | --- |
| 云盘 | 本地文件库的存储、浏览与管理；`.micb` 导入直写于此 |
| 工作台 | 日常操作的统一入口，受访问码保护 |
| 中央导入 | 统一接收导入内容；无限模块缺口统一指向此处；导入后自动合并 `.part` 分片并哈希校验，缺片明示 |
| 预览 | 文件打开与路由，PDF 自动路由到合适的预览方式 |
| 回收站 | 删除内容的受控恢复，同样受访问码保护 |

## 使用方式

1. 在 Android 设备上安装并打开 gitdroid-Homelab。
2. 使用访问码进入工作台。
3. 通过中央导入导入 `.micb` 加密包，内容将直写云盘；如导入内容包含 `.part` 分片，导入后将自动合并并进行哈希校验，如有缺片会明确提示。
4. 在云盘中浏览、预览和管理文件；删除的内容可在回收站中受控恢复。

## 说明

本应用为个人备份工具，面向离线与局域网场景设计，不依赖云端服务。

---

# gitdroid-Homelab v1.9 (English)

gitdroid-Homelab is a personal offline cloud drive + workspace: a local file library running on an Android device. No computer and no internet connection are required to browse, preview, and manage files on the device or over the local network.

v1.9 continues the modular organization: the cloud drive, workspace, central import, preview, and recycle bin are separate modules connected through a unified entry point.

## What's new in v1.9

- Unlimited cloud drive: the cloud drive is unlimited and no longer subject to tiered quotas.
- Shard merging and tiered quotas only in the workspace repository: shard merging and tiered quotas apply only to the workspace repository, not to the cloud drive.
- v1.8 sealed and archived: v1.8 has been sealed and archived; the current version is v1.9.

## What's new in v1.8

- **Automatic `.part` shard merging after import**: After import completes, `.part` shards are merged automatically, with no manual joining required.
- **Hash verification**: The merged file is verified by hash to confirm its integrity.
- **Missing shards are reported explicitly**: If any shard is missing, the app clearly reports what is missing instead of silently producing an incomplete file.

## Highlights from v1.7

- **Streaming decrypted import**: `.micb` encrypted packages are decrypted and imported in a streaming manner, writing to the cloud drive as decryption proceeds.
- **Tiered quotas**: Single-file limit of 100MB; total limit of 1.5GB when a package is ≤79MB; total limit of 500MB for 80–100MB.
- **Recycle-bin restore fix**: Fixed restoring content from the recycle bin, so deleted content can be restored in a controlled way.

## Highlights from v1.6

- **Modular design**: The app is organized by module — the cloud drive handles file storage and browsing, the workspace is the daily entry point, central import receives all imported content, the preview module handles file opening and routing, and the recycle bin handles controlled restoration of deleted content.
- **Unlimited-module gaps unified to central import**: Gaps in the unlimited module are no longer handled in scattered places; they all point to the central import entry, which handles them centrally.
- **`.micb` import writes directly to the cloud drive**: When importing a `.micb` encrypted package, content is written directly to the cloud drive with no manual intermediate steps.
- **Data consolidated in `.micb` encrypted packages**: Personal data is consolidated in `.micb` encrypted packages for offline storage and migration.
- **Access-code mechanism**: Enter the workspace with an access code; the recycle bin is protected by the same access code, so deleted content cannot be viewed or restored without it.
- **Automatic PDF routing**: PDFs are automatically routed to an appropriate preview method when opened.
- **Offline first**: A personal offline cloud drive and workspace in one, with no dependence on cloud services.

## Modules

| Module | Responsibility |
| --- | --- |
| Cloud drive | Storage, browsing, and management of the local file library; `.micb` imports write directly here |
| Workspace | Unified entry point for daily operations, protected by an access code |
| Central import | Receives all imported content; unlimited-module gaps point here; automatically merges `.part` shards after import with hash verification, and reports missing shards explicitly |
| Preview | File opening and routing; PDFs are automatically routed to an appropriate preview method |
| Recycle bin | Controlled restoration of deleted content, also protected by an access code |

## How to use

1. Install and open gitdroid-Homelab on an Android device.
2. Enter the workspace with your access code.
3. Import a `.micb` encrypted package through central import; content is written directly to the cloud drive. If the import contains `.part` shards, they are merged automatically after import and verified by hash; any missing shards are reported explicitly.
4. Browse, preview, and manage files in the cloud drive; deleted content can be restored from the recycle bin in a controlled way.

## Notes

This app is a personal backup tool designed for offline and local-network use, with no dependence on cloud services.
