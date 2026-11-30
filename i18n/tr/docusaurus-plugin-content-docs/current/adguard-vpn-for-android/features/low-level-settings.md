---
title: Low-level settings
sidebar_position: 6
---

## How to reach Low-level settings

:::caution

Changing _Low-level settings_ can cause problems with the performance of AdGuard VPN, may break the Internet connection or compromise your security and privacy. Bu bölümü yalnızca ne yaptığınızı biliyorsanız ya da destek ekibimiz tarafından talimat aldıysanız açmalısınız.

:::

_Alt seviye ayarlara_ erişmek için AdGuard VPN uygulamasını açın ve ekranın sağ alt köşesindeki dişli çark simgesine dokunun. Ardından _Genel_ → _Gelişmiş_ → _Düşük seviyeli ayarlar_ seçeneğini seçin.

## Low-level settings

Below we list all low-level settings available in AdGuard VPN for Android and explain what they do. Bu kılavuzu okumuş olsanız bile bu ayarlarla körü körüne oynamamanızı bir kez daha öneriyoruz. Bunu ne yaptığınızı bildiğiniz ancak ayrıntıları tazelemek istediğiniz zamanlar için bir kopya kağıdı olarak düşünün.

### AdGuard VPN protocol

AdGuard VPN uses TrustTunnel — a modern, open-source VPN protocol developed by us and available for anyone to use, audit, and implement. [Visit the website](https://trusttunnel.org/) to learn how it works and why it’s different from traditional VPN protocols.

### Include Wi-Fi gateway in VPN routes

If this setting is enabled, the gateway IP addresses will be added to VPN routes when on Wi-Fi.

If you disable it, then the route configuration (IP ranges that are filtered) will be changed. The Wi-Fi gateway of the network to which the user is connected will be excluded, and therefore, it will not be subject to filtering.

This setting is enabled by default.

### Packet capture (PCAP)

If this setting is enabled, AdGuard VPN will create a `.pcap` file with a timestamp for its name (for instance, `1682599851461.pcap`) in the app cache directory. This file lists all network packets transferred through the VPN and can be analyzed with the [Wireshark program](https://www.wireshark.org/).

### Watchdog

Watchdog monitors the VPN process state to check if there are any problems with it. When enabled, AdGuard VPN will protect itself against aggressive battery saver apps that could otherwise kill it.

### Preferred IP version

Here you can set up the endpoint addresses. Üç seçenek vardır: IPv4, IPv6 veya IPv4 ve IPv6 (cihazınız her ikisini de destekliyorsa).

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
