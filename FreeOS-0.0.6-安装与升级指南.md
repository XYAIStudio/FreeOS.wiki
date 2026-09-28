# FreeOS 0.0.6 安装与升级指南

FreeOS 0.0.6 集中修复 Windows 桌面启动、托盘恢复、组织模块启动与本地模型兼容问题。请从 [v0.0.6 Release](https://github.com/XYAIStudio/FreeOS/releases/tag/v0.0.6) 下载与你的系统和处理器匹配的文件。

## 选择安装包

| 系统 | 常见处理器 | 推荐文件 |
|---|---|---|
| Windows 10/11 | Intel / AMD 64 位 | `FreeOS-desktop-windows-amd64-0.0.6.exe` |
| Windows 11 ARM | Snapdragon / ARM64 | `FreeOS-desktop-windows-arm64-0.0.6.exe` |
| macOS | Apple Silicon（M1/M2/M3/M4） | `FreeOS-desktop-darwin-arm64-0.0.6.dmg` |
| macOS | Intel | `FreeOS-desktop-darwin-amd64-0.0.6.dmg` |
| Linux | Intel / AMD 64 位 | `FreeOS-desktop-linux-amd64-0.0.6.tar.gz` |
| Linux | ARM64 | `FreeOS-desktop-linux-arm64-0.0.6.tar.gz` |

Release 同时提供便携包。普通 Windows 用户优先使用 `.exe` 安装器；需要免安装或诊断时再使用 portable ZIP。

## Windows 安装

1. 退出旧版 FreeOS，并确认系统托盘里没有仍在运行的 FreeOS。
2. 下载 `FreeOS-desktop-windows-amd64-0.0.6.exe`（ARM 设备选择 arm64）。
3. 双击安装。当前包尚未签署 Authenticode；若 Windows SmartScreen 提示，请核对下载来源确为本仓库 Release，再选择“更多信息 → 仍要运行”。
4. 启动后检查左上角版本为 `v0.0.6`。
5. 首次打开“组织”时等待本地 openXYOS 服务就绪；不要在启动过程中反复点击重启。

## 0.0.6 已修复

- 最小化到托盘后点击“显示 FreeOS”一闪又缩回。
- 组织模块前后端反复停在端口等待，以及桌面和 sidecar 互相争抢生命周期。
- openXYOS 模块开关不能即时生效或刷新后丢失。
- openXYOS 本地数据库异常写入和零字节文件风险。
- qwen2.5vl:3b 等不支持工具调用的 Ollama 模型反复出现 `stream_error`；现在会在确认是“不支持 tools”时回退到普通对话。
- Windows 前端生产构建不兼容 `NODE_ENV=production` 的问题。

## 常见问题

### 组织页面一直等待端口

先完全退出 FreeOS（包括系统托盘），等待数秒后只启动一个实例。0.0.6 会由桌面统一管理 openXYOS 生命周期，并在失败时显示明确错误。若仍失败，请保存 `%APPDATA%` 或 FreeOS 数据目录中的桌面日志后提交 Issue。

### 本地模型仍然报错

先在“模型”中确认 Ollama 服务可用、模型已经下载并设为默认。0.0.6 只对模型明确返回“不支持工具调用”的错误做一次普通对话回退；显存不足、模型损坏、上下文超限和服务断开仍会如实显示，避免掩盖真正故障。

### 从旧版升级后版本仍不对

完全退出旧进程再运行 0.0.6 安装器。安装完成后只从新快捷方式启动，并在界面左上角确认版本。不要把安装包重命名来判断内部版本。

## 验证与反馈

发布前门禁覆盖 Python、前端、openXYOS、Go/Wails、Windows/macOS 多架构构建，并完成 Windows 桌面连续 10 次最小化→托盘恢复测试。发现问题请在 [Issues](https://github.com/XYAIStudio/FreeOS/issues) 提交系统版本、处理器架构、复现步骤和日志。
