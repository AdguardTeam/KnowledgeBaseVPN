---
title: Продвинутые настройки
sidebar_position: 5
---

To open _Advanced settings_, tap the gear icon in the bottom right corner of the screen and select _Advanced_.

![Advanced \*mobile_border](https://cdn.adtidy.org/blog/new/mbc4icryptoon.png)

The _Advanced_ section is a set of settings that are not as commonly used.

_Operating mode_ allows you to specify how your traffic is routed. Есть три режима: VPN, SOCKS5 и Интегрированный режим. In the _VPN_ mode, all traffic is routed through AdGuard VPN. In the _SOCKS5_ mode, AdGuard VPN runs a local proxy server that can be used by other apps for traffic routing. _Integrated mode_ allows AdGuard VPN and AdGuard Ad Blocker to work together. Read more about it in [Compatibility with AdGuard Ad Blocker](/adguard-vpn-for-android/compatibility-with-adguard-ad-blocker/).

:::note

Some AdGuard VPN features are disabled in _Integrated mode_: DNS servers, Kill Switch, and App exclusions. Вы можете настроить DNS-защиту и маршрутизировать приложения через прокси AdGuard VPN в приложении Блокировщика AdGuard.

:::

_Post-quantum cryptography_ refers to cryptographic algorithms designed to secure data against potential threats posed by quantum computers, which could eventually break current encryption methods. Эта функция обеспечивает надёжное шифрование данных даже в условиях развития квантовых вычислений, которые могут поставить под угрозу традиционные методы шифрования.

_Logging level_ specifies how many app events are recorded. We don’t recommend enabling the _Extended_ or _Extreme_ logging levels unless requested by our support team.

В этом разделе вы также можете экспортировать логи и системную информацию, чтобы поделиться ими с командой поддержки.

_Diagnostic data_ displays the locally stored technical information about the app, device, and connections. При необходимости вы можете скопировать их и отправить нашей команде поддержки.

The last section of _Advanced settings_ is [_Low-level settings_](/adguard-vpn-for-android/features/low-level-settings/). There you can enable TUN interface logging or IPv6 protocol on the VPN interface, choose a proxy server port, or select the Internet protocol version to use. Мы настоятельно рекомендуем не заходить в этот раздел, если вы не обладаете достаточными техническими знаниями или вас не попросила об этом наша служба поддержки.

## Ещё по теме

- [Low-level settings](/adguard-vpn-for-android/features/low-level-settings/)
- [Compatibility with AdGuard Ad Blocker](/adguard-vpn-for-android/compatibility-with-adguard-ad-blocker/)
