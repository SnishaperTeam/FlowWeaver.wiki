[中文](Server-Deployment) | [English](EN-Server-Deployment)

# Server Deployment Guide

FlowWeaver's Server mode is an optional component for bypassing IP-based blocking. It uses a lightweight L7 relay (URL path format `/{token}/{target_host}/{path}`) instead of a conventional proxy protocol; to the firewall it is nothing more than ordinary HTTPS traffic towards a CDN / VPS.

The server-side component (sni-server) is shared with the [SniShaper](https://github.com/SnishaperTeam/SniShaper) project, and both projects' Server modes speak the same protocol. For deployment instructions (Cloudflare Workers and self-hosted VPS), see the [Server Deployment](https://github.com/SnishaperTeam/SniShaper/wiki/EN-Server-Deployment) page in the SniShaper wiki.

### Key Points

*   **Cloudflare Workers relay**: create a Worker, deploy the server-side script, set the `AUTH_SECRET` environment variable as the auth password, and note your Worker domain.
*   **Self-hosted VPS**: deploy sni-server on your own overseas server for fewer restrictions; combine with `cloudflared` (CF Tunnel) to leverage ECH and IP optimization.
*   **Security features**: the server returns a standard 404 page for mismatched tokens; it strips identity-revealing headers like `X-Forwarded-For` and `X-Real-IP` before forwarding, and removes restrictive CSP policies.

### Configuration in FlowWeaver

*   **Configure the node**: manage upstream Server nodes via the CLI `flowweaver upstreams list|add|update` (hostname + auth secret; add / update accept JSON), or fill the Server host directly into a rule group's "Upstream Address" field.
*   **Apply the rule**: in "Rule Settings", switch the target group's "Operation Mode" to **Server**.
*   **Logic**: when a rule hits Server mode, FlowWeaver automatically performs the L7 modification and sends the request to the configured server.
