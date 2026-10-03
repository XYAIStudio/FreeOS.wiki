# FreeOS 0.0.9 桌面升级修复指南

请只从 [FreeOS v0.0.9 Release](https://github.com/XYAIStudio/FreeOS/releases/tag/v0.0.9) 下载正式安装包。

## Windows 安装

- 常见 Intel/AMD 电脑：`FreeOS-desktop-windows-amd64-0.0.9.exe`
- Windows ARM 电脑：`FreeOS-desktop-windows-arm64-0.0.9.exe`
- 免安装版：下载对应架构的 `FreeOS-portable-windows-*.zip`，完整解压后运行

从 0.0.8 或更早版本手动升级时，请先从系统托盘退出旧版 FreeOS，再运行 0.0.9 安装程序。升级会保留 `%USERPROFILE%\.freeos` 内的本地账号、模型设置、知识库和组织数据。

## 本版修复

此前应用内更新下载完成后只重启了 Python 后端，桌面外壳仍在运行，因此新便携运行时没有机会替换旧版本；用户重新打开后仍会看到旧版本。0.0.9 做了三项修复：

1. 下载完成后完整退出并重新启动 FreeOS 桌面外壳。
2. 新实例等待旧进程退出后再取得单实例锁，避免更新重启被误判为重复启动。
3. 只有在解压、版本校验、目录切换和启动文件检查全部成功后才清理待更新包；替换失败会恢复旧运行时，并在下次启动继续尝试。

## 验证应用内升级

1. 在旧版 FreeOS 打开“设置 → 高级设置 → 软件更新”。
2. 点击检查更新并下载 0.0.9。
3. 下载完成后，FreeOS 应自动退出并重新启动；不要重复双击桌面图标。
4. 重新打开“设置”或关于页面，确认版本为 `0.0.9`。
5. 退出并再次启动一次，确认仍为 `0.0.9`，且组织、本机模型和本地数据可以正常读取。

如果自动更新仍失败，请先保留 `%USERPROFILE%\.freeos\updates` 与 `%USERPROFILE%\.freeos\logs`，再使用本页上方对应架构的正式安装包手动覆盖安装。反馈时附上 Windows 版本、CPU 架构、发生时间和日志，并移除 API Key、令牌等敏感信息。

## 校验下载文件

正式制品生成后，可在 PowerShell 中运行：

```powershell
Get-FileHash .\FreeOS-desktop-windows-amd64-0.0.9.exe -Algorithm SHA256
```

请将结果与 Release 页面随附的 `SHA256SUMS.txt` 对照。
