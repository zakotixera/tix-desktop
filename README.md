# tix-desktop

**English** | [简体中文](README.zh-CN.md)

Cross-platform desktop client for the **Tix** ecosystem built with **MyGo** and pure Go (`CGO_ENABLED=0`).

See [ARCHITECTURE.md](ARCHITECTURE.md) for the client bridge integration, runtime mode topology, local security model, and UI rendering boundaries.

## Overview

`tix-desktop` (`github.com/zakotixera/tix-desktop`) is the desktop composition root of the Tix ecosystem. It ships as a portable single binary across `windows`, `darwin`, and `linux` (`amd64` / `arm64`) and seamlessly operates in all three `tix-shared/client.RuntimeMode` topologies:

- **Cloud SaaS (`cloud_saas`):** Thin interactive client connected to the control plane (`tix-control`) of `tix-server` over duplex WebSockets — tasks execute remotely on cloud workers, with zero local execution.
- **Hybrid Client-Edge (`hybrid_edge`):** Connects to `tix-control` while running an in-process instance of the shared `tix-engine` library as a tenant-owned `ModeClientEdge` worker node.
- **Standalone Local (`standalone_local`):** Zero-server local execution running the shared `tix-engine` library and compiled-in `tix-api-*` adapters directly on the user's machine.

## Architecture Highlights

- **Pure Go, `CGO_ENABLED=0` Cross-Compilation:** Zero CGO dependencies and zero server database/Redis bloat.
- **Dual-UI `MyGo` Ready (`client.Bridge`):** Built on `tix-shared/client.Bridge`, supporting both lock-free `atomic.Pointer` snapshots (`StateStore`) for 60/120 FPS Native Go UI rendering and `mygo.Bind()` typed `protocol.Envelope[T]` IPC for WebView frontends.
- **Instant Cashier & Verification UX:** Surfaces real-time `OrderCashierAlert` payment handoffs, interactive `challenge.Handler` verification prompts, live `logx.RingBuffer` task logs, and `notify.DesktopBackend` toasts with closed-track built-in audio cues.
- **Encrypted Local State:** Protects stored account sessions and profile data on disk with `tix-shared/secret.KeyRing` AES-256-GCM envelopes.

## Status

> Repository initialized. Architectural design and module boundaries are defined in [ARCHITECTURE.md](ARCHITECTURE.md); Go/MyGo scaffolding and UI implementation will follow.

## Related Repositories

- `tix-shared` — Shared primitives, `client.Bridge`, `notify`, `spi`, and `protocol`.
- `tix-engine` — Standalone Go execution library shared by both `tix-server` workers and `tix-desktop` (`hybrid_edge` and `standalone_local` modes).
- `tix-api-*` — Pure-Go platform SPI adapters compiled into the desktop binary.
- `tix-server` — Server repository providing the remote control plane (`tix-control`) and cloud workers (`tix-worker`) for `cloud_saas` and `hybrid_edge` modes.
- `tix-web` — Browser console (and optional shared frontend UI package if WebView mode is enabled).
- `tix-docs` — Org-wide architecture blueprints (`docs/architecture/repository-family.md`).

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
