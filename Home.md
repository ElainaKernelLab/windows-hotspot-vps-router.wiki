# VPS 热点开关 V3 · Wiki

把一台 Windows 电脑变成「随身 VPS 路由器」：手机连上电脑的 Wi-Fi 热点，出口 IP 就是你 VPS 的公网 IP，**手机上不需要装任何 VPN 软件**。

```
手机 → Windows 移动热点 (NAT) → mihomo TUN → WireGuard → 你的 VPS → 互联网
```

- **一键部署**：自动下载 mihomo 核心，支持断点续传与镜像列表
- **fail-close**：隧道断开 = 手机断网，绝不回退本地宽带
- **绿色软件**：解压即用，卸载按钮完整清理系统改动
- **现代 UI（V3）**：白色 + 初音色 `#39C5BB` 卡片式界面，功能与 V2 完全一致

> **会话模式**：开启期间，电脑本机的全部流量也走 VPS 出口。
>
> **V3 是 V2 的纯界面迭代**：引擎、配置格式与会话标识（TUN 网卡名、防火墙组、端口）都与 V2 相同，
> 可直接接管/清理 V2 残留。**请勿同时运行 V2 与 V3。**

## 下载

发行包在仓库的 [`release/VPS-Hotspot-V3-v3.0.0.zip`](https://github.com/ElainaKernelLab/windows-hotspot-vps-router/blob/main/release/VPS-Hotspot-V3-v3.0.0.zip)（约 206 KB，解压即用），也可从 [Releases](https://github.com/ElainaKernelLab/windows-hotspot-vps-router/releases/latest) 下载。
包内不含 mihomo 核心，首次「部署」时自动下载（约 61 MB）。

> 若点开下载无反应：部分网络环境无法访问 `raw.githubusercontent.com`。
> 改用仓库首页 **Code → Download ZIP**（走 `codeload.github.com`，通常可用），解压后在 `release\` 目录里取发行包。

## 三步上手

1. 解压发行包，双击 `VPS-Hotspot-V3.exe`（需管理员权限，首次会弹 UAC）；
2. 「设置」填写 VPS 服务器、WireGuard 密钥等参数（密钥可在「密钥工具」页一键生成），然后点「部署」；
3. 点「热点会话」卡的「开启」，手机连上 Wi-Fi 后访问 https://api.ipify.org 验证出口 IP。

## 文档目录

| 页面 | 内容 |
|---|---|
| [01 · 概览与架构](01-概览与架构) | 组件、会话模式、fail-close 机制、数据流、安全边界 |
| [02 · VPS 部署指南](02-VPS部署指南) | WireGuard 安装、`wg0.conf` 模板、NAT 与防火墙、验收 |
| [03 · Windows 使用指南](03-Windows使用指南) | 设置字段表、三步上手、镜像与断点续传、出口验证 |
| [04 · 常见问题排障](04-常见问题排障) | 9 类故障场景与 `--status` / `--check` 用法 |
| [05 · 卸载与安全说明](05-卸载与安全说明) | 敏感文件清单、系统改动清单、密钥轮换 |

先读 [02 · VPS 部署指南](02-VPS部署指南) 把服务端配好，再回到 [03 · Windows 使用指南](03-Windows使用指南) 配本机。

## 当前验证状态

> **全部验证完毕**（2026-12-23 更新）：以下各项均已在真机通过。

| 项 | 状态 |
|---|---|
| 引擎单元测试 | 67/67 通过（无需管理员、不联网、不改系统） |
| 引擎 `-Check` 探测 | 通过 |
| 核心下载与断点续传 | 实机验证通过 |
| EXE 编译 / 图标 / 清单 | 构建通过 |
| EXE 首次双击（UAC） | 实机验证通过 |
| 完整会话（手机连热点出 VPS） | 实机验收通过 |

源码与发行包见 [仓库主页](https://github.com/ElainaKernelLab/windows-hotspot-vps-router)。

## English

Turns a Windows PC into a portable "VPS router": phones connect to the PC's Wi-Fi hotspot and
egress through your VPS's public IP over WireGuard — no VPN app needed on the phone.
Fail-close by design: if the tunnel dies, the hotspot goes offline instead of falling back to
home broadband. Documentation is currently Chinese-only.