# FreeOS 0.0.7 安装与本机模型指南

请只从 [FreeOS v0.0.7 Release](https://github.com/XYAIStudio/FreeOS/releases/tag/v0.0.7) 下载正式安装包。

## Windows 安装

- 常见 Intel/AMD 电脑：`FreeOS-desktop-windows-amd64-0.0.7.exe`
- Windows ARM 电脑：`FreeOS-desktop-windows-arm64-0.0.7.exe`
- 免安装版：下载对应架构的 `FreeOS-portable-windows-*.zip`，完整解压后运行

升级前请从系统托盘退出旧版 FreeOS。安装程序会保留 `%USERPROFILE%\.freeos` 内的账号、模型设置、知识库和组织数据。

## 第一次使用本机模型

1. 打开“设置 → 模型 → 本地”。
2. 已安装 Ollama 时，FreeOS 会检测状态；服务未启动时，由用户点击“启动 Ollama”。
3. 没有 Ollama 或 GGUF 时，选择推荐模型并点击一键安装。Windows amd64 安装包已内置 llama.cpp，不需要另装推理程序。
4. FreeOS 显示下载进度，并在网络中断、取消或程序重启后允许继续下载。
5. 下载完成后会校验模型、启动 llama.cpp、执行轻量测速，并把成功模型设为默认对话模型。

模型文件默认保存在 FreeOS 数据目录的 `models` 文件夹。下载前会检查剩余空间，并额外预留 256 MiB。

## macOS 与其他本机运行时

macOS 包可以连接已安装的 Ollama，也可接入 LM Studio、llama.cpp server、vLLM 等 OpenAI 兼容本机服务。0.0.7 内置 llama.cpp 首先覆盖 Windows amd64。

## 故障排查

- 下载中断：回到本地模型页点击“继续下载”，不要删除同名 `.part` 文件。
- 模型启动失败：查看 `%USERPROFILE%\.freeos\logs\llama-sidecar.log`，确认内存或显存足够。
- 重启后未恢复：确认模型文件仍在原路径；用户主动点击“停止”后，FreeOS 不会自动拉起。
- 反馈问题时附上发生时间、FreeOS 版本和相关日志，并移除 API Key、令牌等敏感信息。