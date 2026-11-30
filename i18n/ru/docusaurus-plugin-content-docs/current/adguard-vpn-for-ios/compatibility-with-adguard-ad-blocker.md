---
title: Как совместить работу AdGuard VPN и Блокировщика рекламы AdGuard
sidebar_position: 3
---

AdGuard VPN has two operating modes: _VPN_ and _Integrated_.

The _VPN_ mode is enabled by default and uses [TrustTunnel](https://trusttunnel.org/) — a modern, open-source protocol developed by us. Он обеспечивает лучшую комбинацию скорости и безопасности соединения. Однако этот режим работы не позволяет одновременно работать AdGuard VPN и Блокировщику рекламы AdGuard.

_Integrated mode_, in turn, uses the IPsec protocol, which makes it possible for the AdGuard apps to work together.

Если у вас при установке AdGuard VPN уже есть Блокировщик AdGuard, то этот режим включится автоматически и позволит вам пользоваться нашими приложениями одновременно.

Если же сначала вы установили AdGuard VPN, а уже потом решили попробовать Блокировщик AdGuard, то, чтобы пользоваться ими совместно, выполните следующие действия:

1. Откройте приложение AdGuard VPN для iOS и нажмите на иконку Настроек ⚙ в правом нижнем углу экрана.

2. Tap _General_ → _Operating mode_.

3. Switch the mode from _VPN_ to _Integrated_. Готово!

:::note

In _Integrated mode_, _Exclusions_ and _DNS server_ are not available.

:::

## Ещё по теме

- [Advanced settings](/adguard-vpn-for-ios/features/advanced-settings/)
- [Exclusions](/adguard-vpn-for-ios/features/exclusions/)
