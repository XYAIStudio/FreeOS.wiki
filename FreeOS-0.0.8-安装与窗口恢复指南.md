# FreeOS 0.0.8 安装与窗口恢复指南

请只从 [FreeOS v0.0.8 Release](https://github.com/XYAIStudio/FreeOS/releases/tag/v0.0.8) 下载正式安装包。

## Windows 安装

- 常见 Intel/AMD 电脑：`FreeOS-desktop-windows-amd64-0.0.8.exe`
- Windows ARM 电脑：`FreeOS-desktop-windows-arm64-0.0.8.exe`
- 免安装版：下载对应架构的 `FreeOS-portable-windows-*.zip`，完整解压后运行

升级前请从系统托盘退出旧版 FreeOS，再运行 0.0.8 安装程序。升级会保留 `%USERPROFILE%\.freeos` 内的本地账号、模型设置、知识库和组织数据。

Windows amd64 安装包 SHA-256：

```text
84C79D7690AFD0E798D76C140D525D5032658C9F713CBEDDEBF462100673C56E
```

可以在 PowerShell 中核对：

```powershell
Get-FileHash .\FreeOS-desktop-windows-amd64-0.0.8.exe -Algorithm SHA256
```

## 本版修复

0.0.7 在部分 Windows 电脑上存在窗口恢复竞态：窗口最小化后，点击托盘菜单中的“显示 FreeOS”，窗口可能只闪现一下就再次最小化。0.0.8 会在恢复窗口时连续确认取消最小化、显示和聚焦，并忽略 Windows/Wails 延迟送达的旧最小化事件。

## 验证窗口恢复

1. 启动 FreeOS，等待主界面完全显示。
2. 点击窗口最小化按钮。
3. 在系统托盘找到 FreeOS，点击“显示 FreeOS”。
4. 确认窗口保持显示，不再自动缩回。
5. 连续重复第 2—4 步至少 5 次。
6. 再测试一次：最小化后立即点击“显示 FreeOS”，以及等待 2 秒后再点击。

如果窗口仍异常，请在任务管理器结束所有 FreeOS 进程，只启动 0.0.8 一次后复测。反馈时附上 Windows 版本、CPU 架构、发生时间和 `%USERPROFILE%\.freeos\logs` 中对应日志，并移除 API Key、令牌等敏感信息。

## 本机模型

0.0.8 延续 0.0.7 的本机模型功能，包括 Ollama 检测与启动、Windows amd64 内置 llama.cpp、模型一键下载、断点续传、首次测速和默认模型设置。详细步骤见 [FreeOS 0.0.7 安装与本机模型指南](FreeOS-0.0.7-安装与本机模型指南)。
