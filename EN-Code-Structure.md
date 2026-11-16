[中文](Code-Structure) | [English](EN-Code-Structure)

# Code Structure

Repository layout for contributors and downstream developers. For conventions see `AGENTS.md` in the repo root. FlowWeaver originates from [SniShaper](https://github.com/SnishaperTeam/SniShaper) and shares some technical foundations (sing-tun data plane, uTLS/ECH handling), but the codebase evolves independently.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Go 1.27+, Wails v3 bindings, module name `flowweaver` |
| Frontend | React 19 + TypeScript + MUI + Vite, `@iconify/react` icons (Material Symbols / MDI, bundled offline) |
| Core | Mihomo-derived core process (built with the `with_gvisor` tag; TUN depends on gVisor); subscription-node dialing/latency tests reuse the mihomo `adapter` as a library |
| Packaging | Windows MSIX (PFX-signed), 12-target cross-platform CLI matrix |

## Directory Layout

```
FlowWeaver/
├── main.go                 # Entry point: Wails app assembly + tray setup
├── app/                    # Go backend application layer
│   ├── app_api.go          #   App struct and all frontend-bound APIs
│   ├── app_subscription.go #   Subscription APIs (import/switch/node selection) + node/service latency probes
│   ├── app_fragment.go     #   TLS fragmentation config API (get/set/reset)
│   ├── app_system.go       #   System proxy toggle (registry writes)
│   ├── app_profiles.go     #   Configuration profiles: named snapshots (list/create/rename/duplicate/switch/import/export)
│   ├── app_recovery.go     #   Startup recovery of a leftover system proxy (crash safety)
 │   ├── autostart_*.go      #   Autostart (Windows: selectable Task Scheduler / service / registry method, see Settings)
│   ├── app_tray*.go        #   Tray: build, session watch, reshow
│   ├── app_notices.go      #   Notice center: official notice fetching, local cache and read state
│   └── app_update*.go      #   Version check (releases.atom quota-free fast path + GitHub API), download (progress events + mirrors) and self-update install
├── core/                   # Core process management
│   ├── core_client.go      #   Core process launch, RPC client (token-authenticated)
│   ├── core_api.go         #   In-core RPC service (Ping/Shutdown require token match)
│   ├── core_runtime.go     #   Core runtime assembly (TUN, certificates, rules, subscription)
│   └── core_admin_*.go     #   Admin elevation
├── engine and shared feature packages proxy/ and {subscription,singtun,netiface,
│         certmanager,cfpool,dohresolver,rules,tlsfrag,sysproxy,evolution}/   # Moved to snishaper-core
├── pkg/                    # Local feature packages (one)
│   └── sysproxy/           #   Thin facade over core's sysproxy.Manager; UpstreamProxyFunc() routes upstream requests through the system proxy (probe result cached with a TTL)
├── internal/rulesguard/    # Data-guard tests for rules/config.json
├── cli/                    # Headless CLI (build tag: headless)
│   ├── main.go             #   Entry + command dispatch
│   ├── catalog.go          #   Command catalog (single source of truth for help and TUI)
│   └── tui.go              #   Interactive panel
├── updater/                # Portable updater (Windows, produces FlowWeaverUpdater.exe)
│   ├── main.go             #   CLI: -config <json> -package <local bundle> -sha256 <hash>
│   └── …                   #   Only does sha256 verify, unzip, Authenticode validation and install; zero network requests
├── macos/                  # macOS menu bar app (Swift Package + bundle-app.sh)
├── packaging/              # Linux packaging (nfpm template + desktop entry + linuxdeploy)
├── docs/                   # Documentation (build, platform, packaging, macOS, diagnostics; zh/EN/RU)
├── frontend/src/           # React SPA, 13 pages
│                           #   Dashboard, Subscription, Proxies, Rules, Routing,
│                           #   DNS, Evolution, Logs, Connections, Profiles,
│                           #   Settings, About, Welcome
├── common/                 # Cross-platform helpers (open file/URL, paths, crash logs)
├── rules/config.json       # Site-group rules (effective state): hand-editable, local edits survive updates
├── rules/config.upstream.json # Upstream backup (created at runtime, gitignored): replaced wholesale by rule updates; "Revert to default" restores from here
├── config/settings.json    # App settings: ports, TUN (stack/adapter name), theme & appearance mode, TLS fragmentation, Cloudflare IPs, etc.
└── README.md               # Project overview (all other docs live in docs/)
```

## Data Flow

```
Frontend (React HashRouter)
   │  Wails bindings: EventsOn subscriptions + async Go method calls
   ▼
App API (app/app_api.go)
   │
   ├──► snishaper-core/subscription  Clash subscription parsing → nodes/groups/rules
   ├──► snishaper-core/proxy          Proxy server (mode dispatch, multi-protocol dialing, subscription UDP relay)
   ├──► core/                         Core process (TUN, gVisor stack, auto-routing, DNS hijack)
   └──► snishaper-core/{certmanager,dohresolver,cfpool,gfwlist}  Certificates / DoH / CF IP pool / GFWList
```

- Frontend state sync: the backend emits `app:state` / `app:state_changed` events via `emitFrontendState()`; the frontend subscribes and refreshes.
- Subscription activation chain: `sub use` → subscription rules load through the core's `proxy/rules_merge.go` and hide the built-in rules → node selections persist to the subscription store → the core's `proxy/subscription_dialer.go` dials the selected node (TCP/UDP). Nodes carrying their raw Clash config go through the core's `subscription/mihomo.go` via mihomo `adapter.ParseProxy` (protocol/transport support identical to the Clash core; node latency tests are the core's `URLTest`); nodes without raw config fall back to the hand-rolled dialers.
- TLS fragmentation settings fall back across three levels: per-rule `frag` > global `fragment` section in `settings.json` > `tlsfrag.DefaultTLSRF*` presets; `NumRecords=1` with `NumSegments>=2` means TCP-only fragmentation (bytes untouched, cut point moved before the SNI).
- WireGuard tunnels run on a userspace IP stack — no kernel NIC, no routing table changes; TUN UDP traffic goes through `singtun`'s UDP relay via the currently selected subscription node.
- TUN data plane only **sniffs domains for routing rebuild** (reads the first packet for SNI when fake-ip reverse lookup fails) and **never rewrites the ClientHello** — the TLS transcript hash covers the entire handshake, and modifying bytes in transit causes bad record MAC errors. SNI masquerading happens only at the TLS endpoint (MITM outbound replay).
- Core RPC isolation: the core and its client authenticate with a one-shot token (`Ping`/`Shutdown` both verify it), so overlapping instances cannot kill a freshly started core.
- Upstream requests go through the system proxy: notices, update checks/downloads and every other request to upstream services (GitHub) prefer the system proxy (`UpstreamProxyFunc()` in `pkg/sysproxy`, probe result cached with a TTL), falling back to a direct connection when no system proxy is available.
- Self-update split of duties: the main app handles update checks (the `releases.atom` fast path avoids GitHub API rate limits; the API is called once only when a new version exists) and downloads (progress events + mirrors); the updater `FlowWeaverUpdater.exe` only does sha256 verification, unpacking and installation (`-package`/`-sha256`) and makes zero network requests itself. Installation comes in two flavors: bundles containing an Inno installer go through the runas install flow; flat portable bundles (containing `flowweaver.exe`, no installer) terminate the app, overwrite the app directory in place, then relaunch the main program (the running updater renames itself first to make room; the old file is deleted on the next restart; `config/settings.json` and `rules/config.json` are user data and are preserved during overwrites, managed from the in-app pages).

## snishaper-core Dependency

The proxy engine comes from `github.com/SnishaperTeam/snishaper-core` (pinned to v0.7.0 in `go.mod`, **no `replace`**) instead of being forked into this repo:

- Imported directly here: `proxy`, `certmanager`, `cfpool`, `dohresolver`, `netiface`, `singtun`, `subscription`, `sysproxy`, `evolution`, `config`, `log`
- `tlsfrag` (core's `proxy/proxy.go`, `proxy/tls_fragment.go`) and `gfwlist` (core's `proxy/auto_routing.go`) are used inside core and are not imported here
- `pkg/sysproxy` is only a thin facade: it holds one core `sysproxy.Manager` and forwards the original package-level helpers, so call sites are unchanged. Core's `Manager` keeps the original proxy snapshot and status cache per instance, and the sudo user is injected through `sysproxy.WithRunAsUser`
- Product differences are injected rather than forked: `config.Brand{Name: core.ProductName}` (`core.ProductName = "FlowWeaver"`), `proxy.WithProductName(core.ProductName)`, and `subscription.WithProductName(core.ProductName)` at both `subscription.NewStore` call sites
- Core builds the subscription download User-Agent from `config.Brand` (`clash-verge/v2.0 <product>`). Core v0.3.0 and earlier hardcoded `FlowWeaver` there and logged every sniffed SNI at info level; since v0.4.0 `sysproxy` and `evolution` also live in the library (each app used to carry a byte-identical copy), so this repo requires `^v0.4.0`
- `netiface` is per-instance: create with `netiface.NewSelector()` and refresh with `(*netiface.Selector).Invalidate()` after TUN start/stop, replacing the old package-global `netiface.InvalidateCache()`
- Since core v0.7.0 rules live in two files: `rules/config.json` is the hand-editable effective state and `rules/config.upstream.json` the pristine upstream backup (replaced wholesale on rule updates); the user diff is derived on demand from the two; layer info and reverting go through the core's `GetRulesLayerInfo` / `Revert*ToUpstream` APIs

## Build and Test

- Full build: `.\build_windows.ps1 -All -Silent` (per-platform: `-Platform windows -Arch x64 -Type cli,gui`; backend/frontend only: the 3-tuple `-Build windows,gui,backend`, where the scope is the third element — `-Build backend` alone is invalid. Linux/macOS: `./build.sh`; 12-target matrix in docs/build.md)
- Go build check: `go build -tags with_gvisor ./...`
- Go tests: `go test -tags with_gvisor ./...` (`flowweaver/app`, `flowweaver/common`, `flowweaver/core`, `flowweaver/internal/rulesguard`)
- Go static check: `go vet -tags with_gvisor ./...`
- Frontend type check (authoritative): `cd frontend && ./node_modules/.bin/tsc --noEmit`
- Headless CLI: see the build section of the [CLI Reference](EN-CLI-Reference)

## Contributing Notes

- Commit messages in English, conventional-commit style (`feat:` / `fix:` / `refactor:` ...).
- New UI copy must be added to the zh / en / ru i18n JSON files in the same change, with matching placeholders.
- Any change that alters a file's purpose or adds new files must update this Wiki (zh + EN pages) in the same change.
- Changes to security-sensitive areas (certificates, TUN, system proxy, core RPC token) require maintainer review.
