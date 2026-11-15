[中文](GUI-Configuration) | [English](EN-GUI-Configuration)

# GUI Configuration Guide

Almost all FlowWeaver features can be operated directly in the GUI without editing configuration files. The interface has 13 pages: Dashboard, Subscription, Proxies, Rules, Routing, DNS, Evolution, Logs, Connections, Profiles, Settings, About, Welcome.

### 1. Dashboard
- **Start Proxy**: Starts the local HTTP + SOCKS5 mixed-port proxy.
- **System Proxy**: When enabled, FlowWeaver automatically sets the system HTTP/HTTPS proxy.

### 2. Subscription and Node Selection
- **Subscription page**: Paste a Clash subscription link to import; once activated, its nodes, proxy groups and routing rules load automatically, and the built-in rules are hidden.
- **Proxies page**: A Clash Verge-style node list — select nodes per proxy group. Supports ss (AEAD-2022), vmess, vless, trojan, tuic, hysteria2, wireguard, socks5, http; every protocol except http supports UDP.

### 3. Rule Management

When adding a domain in "Rule Settings":
- **Default Wildcard**: You can enter just one domain (e.g., `pixiv.net`) — the system matches by suffix, automatically covering related sites like `www.pixiv.net`.
- **Intelligent Priority System**: FlowWeaver has built-in matching weights, in this order:
    1. **Exact Match** (Highest): e.g., `google.com`.
    2. **Regex Match**: starts with `~` (e.g., `~.*google.*`).
    3. **Suffix/Wildcard Match**: the longer the domain, the higher the weight.
    The system automatically picks the most precise rule, so you never have to worry about rule conflicts.
- **Upstream Address**: each rule can specify an upstream IP (`DIRECT` means a direct outbound).

### 4. Fake SNI One-Click Generation

In the rule edit dialog, click the "Generate Fake SNI" button:
- **Function**: Automatically converts `a.b.c` to `a-b-c.mapped`.
- **Principle**: Bypasses the GFW's SNI blacklist blocking by transforming the SNI string.

### 5. ECH Configuration
- **ECH Mapping**: Automatically fetches and stores the `echconfig` (public name, HPKE config) for target domains.
- **Bootstrap ECH**: When enabled, the software uses built-in DoH to query ECH records for unknown domains.

### 6. Cloudflare IP Pool

Enable "Auto-update optimized IPs" in "Settings":
- **Dynamic Monitoring**: FlowWeaver periodically pulls the lowest-latency, lowest-loss edge nodes from built-in IP sources.
- **Adaptive Switching**: When an IP degrades, the tool automatically switches to another one to keep connections stable.

### 7. DNS Resolution Strategy

Assign a specific DNS resolution mode per rule:
- `prefer_ipv4` / `prefer_ipv6`: default resolution strategies.
- `ipv4_only` / `ipv6_only`: specific benefits in IPv6-only or certain dual-stack environments.

### 8. First-Launch Tutorial
- After selecting the language on first launch, a spotlight tutorial highlights the real UI elements: you actually click the "Start Proxy" and "System Proxy" buttons and are guided past subscription import, node selection, and the TUN settings.
- Once finished (or skipped), a flag is written to the registry at `HKCU\Software\FlowWeaver` (`tutorial_done`), so the tutorial does not reappear after an app update.
- To replay it later: **Settings → General → Getting Started → Replay Tutorial**. For advanced topics, keep reading this Wiki.

### 9. Layered Rules & Update Protection (v0.7.0+)

Rules live in two files; a rules update ("Check for Updates") replaces only the upstream backup and never loses your local changes:
- `rules/config.json`: the **effective state** (hand-editable working file) — GUI edits and hand edits alike are stored here.
- `rules/config.upstream.json`: the **upstream backup** (created at runtime), replaced wholesale by rules updates.
- The diff between the two is your local change set; updates re-apply it on top of the new upstream, and your local version wins on conflict.

On the Rules page:
- **"Modified" badge**: the rule comes from upstream, but you changed its parameters locally.
- **"Custom" badge**: the rule was created manually by you.
- **Revert to default**: rules with the "Modified" badge offer a history-icon action; after confirmation it discards your local changes and restores the upstream default.

### 10. Live Connection Viewer

The "Connections" page in the sidebar shows the connections currently flowing through the core in real time:

*   **Connection details**: host (domain or IP), destination (dialed ip:port), matched rule, effective proxy mode, up/down traffic counters, connection age, and state.
*   **Search & copy**: the search box filters live by host / rule / mode; each row has a one-click copy of its JSON details for troubleshooting.
*   **Honest rendering**: unknown or unavailable fields render as "—" instead of being presented as confirmed data.
*   **Bounded memory**: the core-side connection registry is capped at 4096 entries; the oldest finished connections are evicted, so it never grows without bound.

### 11. Rule Match Explanation

The "Test domain" button at the top of the Rules page: enter a domain (optionally a process name) to simulate how it would be handled.

*   **Consistent with the real engine**: the simulation runs through the exact same matching pipeline as real connections (process rules, auto-routing fallback, MITM downgrade included), so there are never two conflicting implementations.
*   **Result contents**: the matched rule, effective mode, source (manual/auto/default), upstream, DNS mode, Fake SNI, ECH, plus the candidate rules ranked by priority with their scores (exact > regex > keyword > suffix; a longer pattern wins within a class).
*   **Clearly marked as simulated**: the result carries a "Simulated" badge — it is a prediction, not the decision made for a real connection.

### 12. Automatic Network Recovery After a Crash

At startup the app automatically detects system proxy settings left behind by an unexpected exit or crash:

*   **Safe recovery**: the leftover system proxy is disabled only when it still matches the marker recorded when the app enabled it — only changes verifiably made by FlowWeaver are ever restored.
*   **User settings are never overwritten**: if the system proxy has since been changed by you or another program, it is left untouched and only reported in the UI.
*   **Visible results**: detection and recovery are surfaced through UI notifications and logs; a failed recovery (e.g. missing administrator rights) shows an actionable error message.
*   Nothing happens when there is no leftover state (clean shutdown, or system proxy was never enabled).

### 13. Configuration Profiles

The standalone "Configuration Profiles" page in the sidebar saves named configuration snapshots for different networks or scenarios (card-grid layout; the active profile is highlighted with a check mark):

*   **Full toolset**: create from current, rename, duplicate, switch, import and export; each profile stores its own rules (including per-site-group DNS modes), upstreams and port.
*   **Safe switching**: switching stops the proxy and drops active connections, snapshots the current config back into the outgoing profile (unsaved edits are kept), then replaces the live config with the target profile. Restart the proxy manually afterwards (the UI says so).
*   **Validated imports**: imported files are checked through the same load pipeline as live matching; invalid or future-version profiles are rejected with the reason shown.
*   **Opt-in and isolated**: installations that never use profiles are completely unaffected; profiles live under the `profiles/` subdirectory of the user config directory, one subdirectory per profile.

### 14. Configuration Migration Report

When loading the configuration at startup involves a version migration, field fixes, backups or validation findings, a dismissible migration report appears at the top of the dashboard:

*   **Graded content**: applied changes (info), warnings (yellow), errors (red — the configuration could not be migrated safely and was left untouched).
*   **Upgrade protection**: a configuration version newer than this build refuses to load with an "upgrade FlowWeaver first" message — never a silent downgrade.
*   **Automatic backups**: the original config files are backed up before a migration rewrites them; the backup paths are shown with the report.
*   Nothing is displayed when no migration happened. Rule-file imports (the profiles feature) validate through the same pipeline.

### 15. Diagnostics Export

The "Diagnostics" button on the Logs page exports a zip for bug reports in one click; a preview dialog lists the included files and the redacted fields before anything is written:

*   **Read-only export**: only runtime state and config files are read (diagnostics snapshot, self-check result, sanitized settings/rules copies, sanitized recent logs), so a failure never affects the running proxy.
*   **Redaction**: credential keys in configs (api_key / token / secret / password / authorization), URL userinfo, query-string tokens and bearer tokens become `[REDACTED]`; an unparseable config is exported as redacted text instead of being silently dropped.
*   **Output**: the zip sits next to the logs as `flowweaver-diagnostics-<timestamp>.zip` and is revealed in the file manager after export.

---

> [!NOTE]
> After GUI operations, make sure to click "Save Config" — changes take effect immediately without restarting. All GUI changes are written to the configuration files automatically (rule edits go to the effective rules file `rules/config.json`, so a rules update never overwrites them).

### 15. Announcements

The announcement strip at the top of the dashboard shows official maintenance notices, release updates and subscription changes, fetched from `https://jetcpp.ccwu.cc/api/notices` with a 10-minute cache:

*   **Unread first**: the strip always shows the newest unread announcement; "View all" opens the history list and the close button marks the current one as read.
*   **History archive**: history is sorted by publish time (pinned first); expired announcements stay listed but are dimmed.
*   **Multilingual**: each announcement ships Chinese, English and Russian texts, following the UI language with Chinese fallback.
*   **Offline fallback**: when the fetch fails, the local cache (`config/notices_cache.json`) is used with a staleness notice; nothing is shown when nothing was ever fetched.
*   **Fetch order**: local proxy (when the proxy runs) → direct → CDN mirror, so censored networks need no extra configuration.