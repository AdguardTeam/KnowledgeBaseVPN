---
title: Low-level settings
sidebar_position: 6
---

## 如何找到底層設定

:::caution

更改 _底層設定_ 可能會導致 AdGuard VPN 的性能問題，可能會中斷 互聯網 連接或危及您的 安全性 和 隱私。只有當你知道自己在做什麼，或者是我們的客戶支援要求你這樣做時，才應該開啟這個部分。

:::

若要存取 _底層設定_，請開啟 AdGuard VPN 應用程式，然後點選畫面右下角的齒輪圖示。然後選擇 _一般模式_ → _進階_ → _底層設定_。

## 底層設定

以下是我們列出的所有在 AdGuard VPN 的低層設定，並解釋它們的作用。我們再次懇請您不要盲目更改這些設定，即使您已經閱讀了本指南。將其視為當您知道自己在做什麼但想要回顧具體事項時的備忘單。

### AdGuard VPN 協定

AdGuard VPN uses TrustTunnel — a modern, open-source VPN protocol developed by us and available for anyone to use, audit, and implement. [Visit the website](https://trusttunnel.org/) to learn how it works and why it’s different from traditional VPN protocols.

### Include Wi-Fi gateway in VPN routes

If this setting is enabled, the gateway IP addresses will be added to VPN routes when on Wi-Fi.

如果停用它，則路由配置（過濾的 IP 範圍）將會變更。用戶連接的網路的Wi-Fi網關將被排除，因此不會受到過濾。

此設定預設為啟用。

### 封包擷取（PCAP）

如果啟用此設置，AdGuard VPN 將在應用程式快取目錄中建立一個「.pcap」文件，其名稱帶有時間戳記（例如「1682599851461.pcap」）。該文件列出了透過 VPN 傳輸的所有網路封包，可以使用 [Wireshark 程式](https://www.wireshark.org/) 進行分析。

### 看門狗功能 （Watchdog）

Watchdog 會監視 VPN 進程狀態，以檢查它是否有任何問題。當已啟用時，AdGuard VPN 將保護自己免受可能終止它的強效省電應用程式的影響。

### 被偏好的 IP 版本

您可以在此處設定終端節點位址。一共有三種選項：IPv4、IPv6 或 IPv4 及 IPv6（若您的裝置同時支援兩者）。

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
