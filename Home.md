# FreeOS Wiki

<p>
  <a href="https://github.com/TencentCloud/Octop"><img alt="Upstream: Octop" src="https://img.shields.io/badge/upstream-Octop-MIT-1677ff" /></a>
  <a href="https://github.com/XYAIStudio/openXYOS"><img alt="Organization module: openXYOS" src="https://img.shields.io/badge/organization-openXYOS-Apache--2.0-0f766e" /></a>
</p>
FreeOS 是面向组织协作、知识沉淀和智能体编排的本地优先平台。它与 openXYOS 配合使用：FreeOS 提供商业化增强服务；openXYOS 让用户在本机把行业经验沉淀为自己的管理系统。

## 从这里开始

- [产品边界：FreeOS 与 openXYOS](FreeOS-and-openXYOS)
- [本地 OpenXYOS 工作台](Local-OpenXYOS-Workspace)
- [部署与发布说明](Deployment-and-Releases)
- [FreeOS 0.0.10 桌面升级与窗口恢复指南](FreeOS-0.0.10-桌面升级与窗口恢复指南)
- [FreeOS 0.0.7 安装与本机模型指南](FreeOS-0.0.7-安装与本机模型指南)
- [社区参与方式](Community-Guide)

## 当前发布

当前稳定发布为 [v0.0.10](https://github.com/XYAIStudio/FreeOS/releases/tag/v0.0.10)。本版修复应用内更新下载完成后仍停留在旧版本，以及 Windows 窗口最小化到托盘后，再点击 FreeOS 无法稳定恢复的问题；同时保留内置 llama.cpp、一键下载、断点续传、首次测速和默认模型设置。

## 设计原则

1. 用户的行业知识、流程和数据模型由用户掌握。
2. 本地试验、定制与基础运行不依赖 FreeOS 付费账户。
3. 外部模型 API Key 只用于用户配置的模型连接，不写入仓库或发布包。
4. 导出的系统代码应能由客户独立部署、审阅和继续开发。
