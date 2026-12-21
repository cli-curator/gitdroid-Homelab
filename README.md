# gitdroid-Homelab v1.6

gitdroid-Homelab 是个人离线云盘 + 工作台：运行在 Android 设备上的本地文件库，无需电脑、无需连接外网，即可在本机或局域网内浏览、预览和管理文件。

v1.6 采用模块化组织：云盘、工作台、中央导入、预览与回收站等能力各自成模块，模块之间通过统一入口衔接。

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

## 安装

1. 从本仓库 Release **v1.6** 下载 `gitdroid-Homelab.apk`。
2. 在 Android 设备上安装并打开，按提示授予所需权限。
3. 按应用界面提示使用访问码进入工作台。

## 说明

- 本仓库为公开仓库，APK 通过 Release 发布。
- 个人数据以 `.micb` 加密包形式集中保存；请妥善保管访问码与加密包备份。

---

gitdroid-Homelab v1.6 is a personal offline cloud drive and workspace for Android, organized into modules (cloud drive, workspace, central import, preview, and recycle bin). In v1.6, gaps in the unlimited module uniformly point to the central import entry, and importing a `.micb` encrypted package writes directly into the cloud drive. Data is consolidated in `.micb` encrypted packages, access is protected by an access code, and PDFs are routed automatically to a suitable preview.
