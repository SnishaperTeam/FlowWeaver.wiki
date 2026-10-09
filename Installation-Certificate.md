[中文](Installation-Certificate) | [English](EN-Installation-Certificate)

# 证书重装指南 (Installation-Certificate)

MITM 与 QUIC 模式需要信任本地根证书，以便对 HTTPS 流量进行解密并修改 SNI 后重新加密。

### 1. 重装步骤 (推荐)
1. 启动 FlowWeaver。
2. 在主界面找到「证书管理」分页或按钮。
3. 点击「**点击重新安装证书**」。
4. 系统会弹出申请管理员权限，确认后将证书安装至「受信任的根证书颁发机构」。

### 2. 手动校验
你可以通过以下方式检查证书是否安装成功：
- `certmgr.msc` -> 受信任的根证书颁发机构 -> 证书。查找是否有 “FlowWeaver CA”。

CLI 用户也可以运行 `flowweaver ca status` 查看安装状态，`flowweaver ca install` 安装（需要管理员 / root）。

---

> [!WARNING]
> **隐私说明**：根证书仅用于本地解密匹配规则的域名流量，数据不会被上传。
> **卸载清理**：如果你不再使用 FlowWeaver，可以手动在系统证书管理中删除 “FlowWeaver CA”，或运行 `flowweaver ca uninstall`。
