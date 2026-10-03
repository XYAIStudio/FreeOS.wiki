# FreeOS 0.0.10 桌面升级与窗口恢复指南

请只从 [FreeOS v0.0.10 Release](https://github.com/XYAIStudio/FreeOS/releases/tag/v0.0.10) 下载正式安装包。

## Windows 安装

- 常见 Intel/AMD 电脑：`FreeOS-desktop-windows-amd64-0.0.10.exe`
- Windows ARM 电脑：`FreeOS-desktop-windows-arm64-0.0.10.exe`
- 免安装版：下载对应架构的 `FreeOS-portable-windows-*.zip`，完整解压后运行

从旧版手动升级时，请先从系统托盘退出 FreeOS，再运行 0.0.10 安装程序。升级会保留 `%USERPROFILE%\.freeos` 内的本地账号、模型设置、知识库和组织数据。

## 本版修复

### 应用内更新下载后仍是旧版本

旧逻辑只重启 Python 后端，桌面外壳没有退出，因此新便携运行时无法替换旧版本；如果目录切换失败，还会留下 `portable.new`。0.0.9 起改为完整重启桌面外壳，并且只在解压、版本校验、目录切换和启动文件检查全部成功后清理待更新包。失败时会恢复旧运行时，并保留更新包供下次重试。

### 最小化后再打开只闪一下

0.0.10 修复 Windows 单实例恢复的时序问题。FreeOS 隐藏到托盘后，再点击桌面或开始菜单中的 FreeOS，已有进程会等待 Wails 窗口真正变为可见，不再因过早检查而提示“已在运行”或只闪一下。

## 验证升级

1. 在旧版打开“设置 → 高级设置 → 软件更新”。
2. 检查更新并下载 0.0.10。
3. 下载完成后，FreeOS 应自动退出并重新启动；不要连续重复点击。
4. 重新打开设置或关于页面，确认版本为 `0.0.10`。
5. 退出并再次启动一次，确认组织、本机模型和本地数据仍可读取。

## 验证窗口恢复

1. 启动 FreeOS，等待主界面完全显示。
2. 点击最小化按钮，让窗口进入系统托盘。
3. 再点击桌面或开始菜单中的 FreeOS。
4. 确认已有窗口保持显示，没有错误窗口，也没有启动第二个长期运行的 FreeOS 进程。
5. 连续重复上述步骤 5 次。

## 校验下载文件

Release 页面提供 `SHA256SUMS.txt`。下载后可在 PowerShell 中运行：

```powershell
Get-FileHash .\FreeOS-desktop-windows-amd64-0.0.10.exe -Algorithm SHA256
```

请把结果与 `SHA256SUMS.txt` 中同名文件的一行对照。

如果仍无法升级或恢复窗口，请保留 `%USERPROFILE%\.freeos\updates` 与 `%USERPROFILE%\.freeos\logs`，并附上 Windows 版本、CPU 架构、发生时间和相关日志；提交前移除 API Key、令牌等敏感信息。
