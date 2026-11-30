---
title: Advanced settings
sidebar_position: 6
---

![Advanced settings](https://cdn.adguardvpn.com/content/kb/vpn/mac/advanced-settings_new_en.png)

In _Advanced settings_, you can configure logging, hide the menu bar icon, select the VPN protocol, and manage the IPv6 interface.

## Logging level

There are only two logging levels but we strongly recommend that you use the first, default one. The second option (extended logging) should be set only to record a strange program behavior after consulting our technical support. If you have enabled the extended logging level, make sure to switch to the default one after recording logs.

## Hide menu bar icon

Although this option is located in _Advanced settings_, it can be enabled without hesitation. You can hide the AdGuard VPN icon from the menu bar, it won’t prevent our app from running in the background.

## AdGuard VPN protocol

![Select VPN protocol](https://cdn.adtidy.org/content/release_notes/vpn/mac/v2.7/protocol_en.png)

Per impostazione predefinita, il protocollo AdGuard VPN usa il protocollo di trasporto HTTP/2 per evitare il rilevamento e mantenere alta velocità. Ciò significa che AdGuard VPN individua automaticamente quale protocollo (HTTP2/TLS o HTTP3/QUIC) offre le prestazioni migliori e passa immediatamente a quello. Questo migliora la velocità e la stabilità della VPN, il che è particolarmente utile nelle regioni in cui l'uso della VPN è limitato o inaffidabile.

If you wish, you can switch AdGuard VPN to use only HTTP2/TLS or HTTP3/QUIC protocol instead of _Auto-select_. Each protocol has its strengths, but the best choice can vary depending on your location, network conditions, and even the server you connect to.

## IPv6 interface

![IPv6 interface](https://cdn.adtidy.org/content/release_notes/vpn/mac/v2.10.1/ipv6_interface_en.png)

The **IPv6 interface** setting controls whether IPv6 traffic is available while you’re connected to AdGuard VPN. It’s enabled by default, so you can use IPv6 if your network supports it. If YouTube, Gemini, or other Google services don’t work with the VPN on, try turning this setting off. This blocks IPv6 traffic and lets you check whether the services work over IPv4.

## Related articles

- [App settings](/adguard-vpn-for-mac/features/app-settings/)
- [How to collect and send logs](/adguard-vpn-for-mac/solving-problems/logs/)
