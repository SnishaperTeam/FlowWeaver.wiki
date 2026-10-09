[中文](Home) | [English](EN-Home)

# 欢迎使用 FlowWeaver Wiki

FlowWeaver 是一款功能全面的本地代理客户端与网关工具，围绕 **Clash 订阅**、**全协议节点**、**TUN 虚拟网卡** 和 **WireGuard 隧道** 构建。

### 与 SniShaper 的关系

FlowWeaver 源自 [SniShaper](https://github.com/SnishaperTeam/SniShaper)，由原作者主导开发，两者并行维护：

| | [SniShaper](https://github.com/SnishaperTeam/SniShaper) | FlowWeaver |
|---|---|---|
| 定位 | 轻量级代理服务端 | 功能全面的客户端 / 网关 |
| 核心能力 | ECH 注入、TLS 分片、会话迁移 | Clash 订阅适配、全协议节点、WireGuard、TUN 网关 |

两者代码库独立演进，订阅与规则文件格式兼容，可互相导入。

### 特性
- **Clash 订阅导入**：直接导入机场订阅链接，自动解析节点、代理组与分流规则。
- **全协议节点**：ss（AEAD-2022）、vmess、vless、trojan、tuic、hysteria2、wireguard、socks5、http。
- **UDP 转发**：除 http 外全部协议支持 UDP，包括 QUIC / HTTP3。
- **TUN 虚拟网卡**：全局流量透明劫持，自动路由与 DNS 劫持。
- **多种代理模式**：MITM、Transparent、TLS-RF、QUIC、Migration、Direct。

### 快速开始

```bash
flowweaver sub add https://example.com/subscribe MyProvider   # 导入订阅
flowweaver sub use MyProvider                                  # 启用订阅
flowweaver sub select Proxy "HK-01"                            # 选择节点
flowweaver proxy on                                            # 启动代理
```

GUI 用户从 [Releases](https://github.com/SnishaperTeam/FlowWeaver/releases) 下载对应平台版本。完整流程见 [完整使用指南](Usage-Guide)。

### 文档导航
- **[完整使用指南](Usage-Guide)**：订阅导入、节点选择、代理与 TUN 的完整使用方法。
- **[核心模式详解](Core-Proxy-Modes)**：Transparent、MITM、QUIC、TLS-RF、Migration、Server、WARP 七大模式。
- **[智能分流详解](Auto-Routing)**：GFWList 自动分流的工作流程。
- **[规则自定义指南](Custom-Rules-Guide)**：如何为特定站点优化规则。
- **[界面配置指南](GUI-Configuration)**：GUI 各页面的配置要点。
- **[证书重新安装](Installation-Certificate)**：MITM / QUIC 模式的根证书安装。
- **[服务端部署](Server-Deployment)**：Server 模式的服务端组件部署。
- **[CLI 命令参考](CLI-Reference)**：跨平台 CLI 与 TUI 的全部命令（含订阅命令组）。
- **[代码结构](Code-Structure)**：面向贡献者的仓库结构与数据流。
- **[常见问题与排障](FAQ)**：证书告警、规则不生效、订阅更新等问题。
