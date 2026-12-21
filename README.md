# gitdroid-Homelab v1.7

gitdroid-Homelab 是个人离线云盘 + 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。

v1.7 延续模块化组织：云盘、工作台、中央导入、预览与回收站等能力各自成模块，模块之间通过统一入口衔接。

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
| 中央导入 | 统一承接导入；无限模块缺口统一指向此处 |
| 预览 | 文件预览与打开路由，包括 PDF 自动路由 |
| 回收站 | 删除内容的受控查看与恢复，受访问码保护 |

## 使用方式

1. 在 Android 设备上安装并打开应用。
2. 输入访问码进入工作台。
3. 在云盘中浏览、预览和管理本地文件；需要导入时通过中央导入统一导入，`.micb` 加密包将流式解密并直写云盘。
4. 删除的内容进入回收站，在访问码保护下查看或恢复。

---

# gitdroid-Homelab v1.7 (English)

gitdroid-Homelab is a personal offline cloud drive + workbench: a local file library running on an Android device. No computer and no internet connection are required to browse, preview, and manage files on the device or over the local network.

v1.7 continues the modular organization: cloud drive, workbench, central import, preview, and recycle bin are separate modules connected through a unified entry point.

## v1.7 Highlights

- **Streaming decryption import**: `.micb` encrypted packages are decrypted and imported as a stream, written to the cloud drive while decrypting.
- **Tiered limits**: per-file limit of 100MB; when a single package is ≤79MB, the total limit is 1.5GB; for 80–100MB, the total limit is 500MB.
- **Recycle bin restore fix**: fixed restoring content from the recycle bin, so deleted content can be restored in a controlled way as expected.

## v1.6 Highlights

- **Modular design**: the app is split into modules by responsibility — the cloud drive handles file storage and browsing, the workbench is the daily entry point, central import receives all imports, preview handles opening and routing files, and the recycle bin handles controlled recovery of deleted content.
- **Unlimited-module gaps unified into central import**: gaps from the unlimited module are no longer handled separately; they all point to the central import entry.
- **`.micb` import writes directly to the cloud drive**: importing a `.micb` encrypted package writes its contents straight into the cloud drive, with no manual intermediate step.
- **Data centralized in `.micb` encrypted packages**: personal data is kept together in `.micb` encrypted packages for offline storage and migration.
- **Access-code mechanism**: an access code is required to enter the workbench; the recycle bin is likewise protected by the access code, so deleted content cannot be viewed or restored without it.
- **PDF auto-routing**: PDFs are automatically routed to an appropriate preview.
- **Offline-first**: personal offline cloud drive and workbench in one, with no dependence on cloud services.

## Modules

| Module | Responsibility |
| --- | --- |
| Cloud drive | Storage, browsing, and management of the local file library; `.micb` imports write directly here |
| Workbench | Unified entry point for daily operations, protected by the access code |
| Central import | Receives all imports; unlimited-module gaps all point here |
| Preview | File preview and open-routing, including PDF auto-routing |
| Recycle bin | Controlled viewing and recovery of deleted content, protected by the access code |

## Usage

1. Install and open the app on an Android device.
2. Enter the access code to enter the workbench.
3. Browse, preview, and manage local files in the cloud drive; use central import for imports — `.micb` encrypted packages are decrypted as a stream and written directly to the cloud drive.
4. Deleted content goes to the recycle bin, where it can be viewed or restored under access-code protection.

## License

No open-source license is granted for this repository unless otherwise stated. All rights reserved. / 本仓库未授予开源许可（另有说明除外），保留所有权利。
