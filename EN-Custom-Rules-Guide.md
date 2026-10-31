[中文](Custom-Rules-Guide) | [English](EN-Custom-Rules-Guide)

# Custom Rules Guide

When built-in rules do not meet your needs, or the target website has tightened its firewall policies, you can manually optimize rules using these steps.

> [!NOTE]
> When a subscription is active, its rules load and the built-in rules are hidden. The rule optimization below targets custom rules in the "Rules" panel; to route subscription traffic through a specific mode, add a separate rule for domains the subscription does not cover.

### 1. Investigation using ITDog

Before adjusting rules, it is recommended to visit [ITDog Website Ping](https://www.itdog.cn/ping/), enter the target domain, and check international (especially US, HK) resolution results.

#### Case A: Resolution results are on Cloudflare (CF)
If the resolved IP belongs to Cloudflare CDN:
- **Optimization Strategy**: Use **ECH (Encrypted Client Hello)**.
- **Action**: In the FlowWeaver rule edit interface, find the ECH page and one-click add to the rule.

#### Case B: Independent IP or non-CF Nodes
If the resolution result is a fixed IP:
- **Optimization Strategy**: Manually specify the upstream IP and combine with SNI modification.
- **Action**:
    1. Get the overseas IP.
    2. In Rule settings, fill the IP into the "Upstream Address" field.
    3. Use **MITM** mode and modify the SNI for access.

### 2. Advanced Mode Selection

#### Blocked Domain Fronting? — Use TLS-RF
If the target website has disabled Domain Fronting:
- **Solution**: Switch to **TLS-RF (TLS Fragmentation)**.

#### Support for HTTP/3? — Use QUIC Direct
If the target site supports QUIC (confirm via https://http3check.net/):
- **Solution**: Switch to **QUIC Direct** mode.
- **Advantage**: QUIC has natural anti-interference characteristics and reconnection mechanisms, providing a more stable connection experience.

#### IP blocked? — Use a subscription node
If the target site's IPs are strictly blocked, or the modes above all fail:
- **Solution**: Point the domain to an available proxy group / node in the subscription rules, or fill a working exit into the rule's "Upstream Address".

### 3. Per-Application Routing

The "Advanced" section of the rule edit dialog now has a "Process" field: fill in a process name (e.g. `Telegram.exe`, `steam.exe`) and the rule only applies to connections coming from that process.

*   **Per-program precision**: the same domain can follow the default rule in the browser while a specific program uses a special mode — no separate port setup needed.
*   **Matching**: process rules score through the same pipeline as domain rules — when the process matches, a process-scoped rule beats the global rule for the same domain; when it does not, traffic falls back to the global rule (unknown processes fail closed to the default route).
*   **UI markers**: rule cards with a process show a process badge; the "Test domain" simulation accepts a process name to preview the match.
*   **Empty = global**: rules without a process behave exactly as before.

---

> [!TIP]
> Rule adjustments take effect in real-time after clicking "Save Config". No software restart is required. CLI users can manage site-group rules with `sites list|show|add|update|delete` (add / update accept JSON).
