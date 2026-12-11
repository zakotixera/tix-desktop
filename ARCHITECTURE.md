# Architecture

`tix-desktop` (`github.com/zakotixera/tix-desktop`) is the cross-platform `MyGo` desktop application and desktop composition root for the **Tix** ecosystem. It wires `tix-shared/client.Bridge`, the shared `tix-engine` library, compiled-in `tix-api-*` SPI adapters, local encrypted storage, and the `MyGo` UI layer into a single `CGO_ENABLED=0` executable.

> For the broader multi-repository topology and cross-repo governance, see `tix-docs` (`docs/architecture/repository-family.md`).

---

## Core Design Principles

- **Strict `CGO_ENABLED=0` Portability:** Builds cleanly for `windows/{amd64,arm64}`, `darwin/{amd64,arm64}`, and `linux/{amd64,arm64}` without C toolchains or server-side database dependencies.
- **Zero-Contention UI State Projection:** All runtime subsystems publish immutable `client.AppSnapshot` trees into `tix-shared/client.StateStore` (`atomic.Pointer`). UI render loops read `Store().Ptr()` with zero mutex contention while subscribing to redraw triggers on state mutations.
- **Unified Runtime Modes Behind One UI:** The UI layer renders solely from `client.Bridge` (`AppSnapshot` + `client.Event`) and never branches business logic across `cloud_saas`, `hybrid_edge`, and `standalone_local` — mode switching happens cleanly inside the controller/backend layer.
- **Encrypted Local Credential Custody:** In `standalone_local` (and cached edge sessions), account cookies/tokens and buyer profiles are sealed at rest via `secret.KeyRing` AES-256-GCM envelopes with AAD binding; sensitive values never appear in UI logs or crash reports.
- **Closed-Track Audio & Interactive Handoff:** Implements `notify.DesktopBackend` using a closed allow-list of embedded built-in audio assets and implements `challenge.Handler` so user verification prompts pause execution cleanly until resolved or timed out.

---

## Client Component Architecture

```mermaid
flowchart TD
    subgraph UI["MyGo Frontend Layer"]
        NATIVE["Native Go UI (package ui - Lock-Free Render Loop)"]
        WEBVIEW["WebView Frontend (mygo.Bind IPC / TypeScript)"]
        AUDIO["Desktop Toast & Built-in Audio Player"]
    end

    subgraph BRIDGE["tix-shared/client"]
        CB["client.Bridge (StateStore + Events + DesktopBackend + ChallengeHandler)"]
    end

    subgraph RUNTIME["tix-desktop Core Runtime"]
        CTRL["Mode Controller (cloud_saas / hybrid_edge / standalone_local)"]
        REMOTE["Remote Client (HTTPS + Duplex WS protocol -> tix-control)"]
        EDGE["Local / Edge Host (shared tix-engine + compiled tix-api-*)"]
        LOCALDB["Local Encrypted Store (config + secret.KeyRing)"]
    end

    SERVER["tix-control (Control Plane from tix-server)"]

    NATIVE -->|"atomic.Pointer Ptr()"| CB
    WEBVIEW <-->|"protocol.Envelope[T]"| CB
    CB -->|"ShowToast / PlaySound"| AUDIO

    CB <--> CTRL
    CTRL -->|"cloud_saas & hybrid_edge"| REMOTE
    CTRL -->|"hybrid_edge & standalone_local"| EDGE
    CTRL --> LOCALDB
    REMOTE <-->|"REST + Duplex Frame"| SERVER
```

---

## Planned Repository Layout

```text
tix-desktop/
├── cmd/
│   └── desktop/         # -> tix-desktop: Main application bootstrap, lifecycle wiring & adapter registration
├── internal/
│   ├── app/             # RuntimeMode orchestrator (cloud_saas / hybrid_edge / standalone_local)
│   ├── remote/          # tix-control REST/WebSocket client, token refresh & ClientEdge lease bridge
│   ├── local/           # In-process tix-engine host, local idempotency store & local notify wiring
│   ├── storage/         # Local encrypted config, session vault (secret.KeyRing) & task persistence
│   ├── desktop/         # OS toast notifications, system tray & closed-track audio playback
│   └── ui/              # MyGo Native Go UI views and/or mygo.Bind() WebView shell integration
├── assets/              # Embedded icons and closed allow-list audio tracks (go:embed)
└── frontend/            # Optional WebView UI assets (or consumed workspace package from tix-web)
```

---

## Mode-Specific Execution Flows

| Runtime Mode | Control & Persistence | Task Execution | Verification & Alerts |
| --- | --- | --- | --- |
| **`cloud_saas`** | Remote `tix-control` (from `tix-server`) | Remote `tix-worker` cluster nodes | Duplex WS frames -> `client.Bridge` -> instant modal / toast / audio |
| **`hybrid_edge`** | Remote `tix-control` (from `tix-server`) | Local in-process `tix-engine` registered as tenant-owned `ModeClientEdge` node | Local or remote prompts routed through `client.Bridge` + remote audit sync |
| **`standalone_local`** | Local encrypted storage (`internal/storage`) | Local in-process `tix-engine` + compiled `tix-api-*` adapters | Local `challenge.Handler`, `notify.DesktopBackend`, and user-configured push channels |

---

## Architectural Invariants

1. **No Server Infrastructure Dependencies:** `tix-desktop` must never import `tix-server` internals, Postgres drivers, or Redis clients.
2. **UI-Thread Isolation:** Blocking network calls, crypto operations, and `tix-engine` execution run strictly off the UI render goroutine; all state flows into the UI asynchronously via `client.StateStore` and `client.Bridge.Events()`.
3. **Composition-Root Adapter Wiring:** Concrete `tix-api-*` modules are imported only in `cmd/desktop` (registering via `spi.MustRegister`), keeping `internal/` decoupled behind `tix-shared/spi`.
4. **Graceful Drain on Exit:** Application shutdown runs `tix-shared/lifecycle` reverse-order drain so active `hybrid_edge` leases release cleanly and local encrypted state flushes atomically.
