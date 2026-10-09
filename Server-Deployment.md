[中文](Server-Deployment) | [English](EN-Server-Deployment)

# 服务端部署指南 (Server-Deployment)

FlowWeaver 的 Server 模式是可选组件，用于绕过基于 IP 的严密封锁。它通过轻量级的 L7 层协议转换进行转发（URL 路径格式 `/{token}/{target_host}/{path}`），而非传统的代理协议；对防火墙而言只是访问 CDN / VPS 的普通 HTTPS 流量。

服务端组件（sni-server）与 [SniShaper](https://github.com/SnishaperTeam/SniShaper) 项目共用，两者的 Server 模式协议互通。部署方式（Cloudflare Workers 与 VPS 自建两种）详见 SniShaper Wiki 的 [服务端部署](https://github.com/SnishaperTeam/SniShaper/wiki/Server-Deployment) 页面。

### 要点回顾

*   **Cloudflare Workers 中转**：创建 Worker 并部署服务端脚本，设置环境变量 `AUTH_SECRET` 作为鉴权密码，得到 Worker 域名。
*   **VPS 自建**：在自有海外服务器上部署 sni-server，限制更少；可配合 `cloudflared` (CF Tunnel) 以利用 ECH 和优选 IP。
*   **安全特性**：Token 不匹配时服务端返回标准 404 页面；转发前剥离 `X-Forwarded-For`、`X-Real-IP` 等暴露身份的请求头，并移除限制性 CSP。

### 在 FlowWeaver 中配置关联

*   **配置节点**：通过 CLI `flowweaver upstreams list|add|update` 管理上游 Server 节点（主机名 + 鉴权密码，add / update 接受 JSON），或在对应规则分组的「上游地址」字段直接填写 Server 主机。
*   **规则应用**：在「规则设置」中，将目标分组的「工作模式」切换为 **Server**。
*   **逻辑说明**：当规则命中 Server 模式时，FlowWeaver 会自动将请求进行 L7 修改并发送至配置的服务端。
