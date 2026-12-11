# tix-desktop

[English](README.md) | **简体中文**

基于 **MyGo** 与纯 Go（`CGO_ENABLED=0`）构建的 **Tix** 生态跨平台桌面客户端。

关于客户端桥接集成、运行模式拓扑、本地安全模型与 UI 渲染边界，请参阅 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 概述

`tix-desktop`（`github.com/zakotixera/tix-desktop`）是 Tix 生态的桌面端组合根，面向 `windows`、`darwin`、`linux`（`amd64` / `arm64`）交付便携单二进制应用，并原生支持 `tix-shared/client.RuntimeMode` 定义的三种运行模式：

- **云端 SaaS 模式（`cloud_saas`）：** 作为轻量交互客户端通过全双工 WebSocket 连接 `tix-server` 的控制平面（`tix-control`），任务全部在云端工作节点运行，本地零执行负载。
- **混合客户端边缘模式（`hybrid_edge`）：** 连接 `tix-control` 控制平面，同时在本机进程内运行独立的 `tix-engine` 共享执行库，并注册为租户专属的 `ModeClientEdge` 边缘工作节点。
- **独立本地模式（`standalone_local`）：** 无需服务端，直接在本机运行 `tix-engine` 共享执行库与编译集成的 `tix-api-*` 平台适配器。

## 架构亮点

- **纯 Go 与 `CGO_ENABLED=0` 跨平台编译：** 零 CGO 依赖，不引入任何服务端数据库或 Redis 组件。
- **双模 `MyGo` UI 就绪（`client.Bridge`）：** 基于 `tix-shared/client.Bridge` 构建，同时兼容无锁 `atomic.Pointer` 快照（`StateStore`）驱动的 60/120 FPS 原生 Go UI 渲染与 `mygo.Bind()` 类型化 `protocol.Envelope[T]` WebView IPC。
- **即时收银台与交互验证体验：** 实时弹出 `OrderCashierAlert` 锁单支付交接、交互式 `challenge.Handler` 验证弹窗、`logx.RingBuffer` 任务日志流以及 `notify.DesktopBackend` 系统弹窗与内置闭集音效提醒。
- **本地加密状态托管：** 使用 `tix-shared/secret.KeyRing` AES-256-GCM 信封加密保护本地持久化的账号会话与配置资料。

## 当前状态

> 仓库已初始化。架构设计与模块边界已在 [ARCHITECTURE.md](ARCHITECTURE.md) 中定义，后续将推进 Go/MyGo 项目脚手架与界面实现。

## 关联仓库

- `tix-shared` — 核心共享原语、`client.Bridge`、`notify`、`spi` 与 `protocol`。
- `tix-engine` — 同时供 `tix-server` 工作节点与 `tix-desktop`（`hybrid_edge` 与 `standalone_local` 模式）复用的独立 Go 执行库。
- `tix-api-*` — 编译集成至桌面客户端中的纯 Go 平台 SPI 适配器。
- `tix-server` — 为 `cloud_saas` 与 `hybrid_edge` 模式提供远程控制平面（`tix-control`）与云端工作节点（`tix-worker`）的服务端仓库。
- `tix-web` — 浏览器端控制台（在启用 WebView 模式时可按需共享前端 UI 包）。
- `tix-docs` — 组织级架构蓝图（`docs/architecture/repository-family.md`）。

## 开源许可

基于 [Apache License, Version 2.0](LICENSE) 许可发布。
