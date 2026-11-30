---
title: Low-level settings
sidebar_position: 6
---

## 如何进入低级设置

:::caution

更改「低级设置」可能会导致 AdGuard VPN 的性能出现问题，也可能会断开互联网连接或危及您的安全和隐私。如果您知道自己在设置什么，或者是我们的客户支持要求您这样做，请打开此部分。

:::

要转到「低级设置」，请打开 AdGuard VPN 应用并点击屏幕右下角的齿轮图标。然后选择「常规模式」→「高级」→「低级设置」。

## 低级设置

下方列出了 AdGuard VPN 中所有可用的低级设置，并解释了它们的作用。我们再次强烈建议您不要在未充分了解的情况下随意更改这些设置，即使您已经阅读了本指南。当您知道自己在做什么，但想要复习具体细节时，可以将它当作速查表来使用。

### AdGuard VPN 协议

AdGuard VPN 采用 TrustTunnel，是一款我们自主开发的现代开源 VPN 协议，并开源共享，供任何人使用、审计与实现。[访问官网](https://trusttunnel.org/)，深入了解其工作原理，探索它与传统 VPN 协议有何不同。

### Include Wi-Fi gateway in VPN routes

If this setting is enabled, the gateway IP addresses will be added to VPN routes when on Wi-Fi.

如果禁用它，则路由配置（被过滤的IP范围）将会被更改。用户所连接网络的Wi-Fi网关将被排除，因此不会受到过滤。

此设置默认已启用。

### 数据包捕获（PCAP）

如果已启用此设置，AdGuard VPN 会在应用程序缓存目录中创建一个以时间戳命名的 .pcap 文件（例如 1682599851461.pcap）。该文件列出了通过 VPN 传输的所有网络数据包，可以使用 [Wireshark 程序](https://www.wireshark.org/) 进行分析。

### 看门狗功能

看门狗监控 VPN 的进程状态，以检查其是否存在任何问题。启用后，AdGuard VPN 将会保护自身免受激进的省电应用程序的干扰，否则这些应用程序可能会强制关闭它。

### 首选IP协议版本

您可以在此设置端点地址。有三种选项：IPv4、IPv6 、 IPv4 和 IPv6（如果您的设备同时支持这两者）。

:::caution

Before you choose between IPv6 and IPv4, make sure that your network supports that protocol. For example, if you select IPv6 and your network only supports IPv4, you will have problems connecting to the Internet. And vice versa.

:::

### IPv4 ranges excluded from VPN

VPN tunneling for the IPv4 ranges listed in this section will be disabled.

### IPv6 interface

After enabling this option you will have an IPv6 address while routing traffic through the VPN connection. You can set up the exclusions in the _IPv6 ranges excluded from VPN_.

### IPv6 ranges excluded from VPN

VPN tunneling for the IPv6 ranges listed in this section will be disabled.

:::note

You need to enable _IPv6 interface_ setting in _Low-level settings_ first, otherwise this setting will not be applied.

:::

### MTU (maximum transmission unit)

Here you can set the maximum size (in bytes) of the data packet used in local VPN. The recommended range is 1500-9000 bytes.

### Excluded apps

You can list here UIDs (unique identifiers) or package names of the apps that you want to exclude from VPN routing.

Unlike with apps added to regular _Exclusions_, the traffic of apps added to _Excluded apps_ doesn’t go to the local VPN service on your device at all. Instead, it goes directly to the destination.

### Proxy server port

Here you can set up the internal SOCKS5 proxy server port. The default option is 1080.

## Related articles

- [Advanced settings](/adguard-vpn-for-android/features/advanced-settings/)
- [What type of encryption is used in AdGuard VPN](/general/adguard-vpn-encryption/)
