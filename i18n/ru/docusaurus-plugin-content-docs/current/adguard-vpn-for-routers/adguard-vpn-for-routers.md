---
title: AdGuard VPN для роутеров
sidebar_position: 1
---

:::info

This article covers setting up AdGuard VPN on a router.

:::

Настройка AdGuard VPN на вашем роутере позволяет защитить каждое устройство, подключённое к вашей домашней сети. Это могут быть смарт-телевизоры, медиаплееры, игровые консоли и другие гаджеты, которые не поддерживают VPN-приложения напрямую.

:::note

Эта опция доступна только в том случае, если у вас есть подписка на AdGuard VPN и ваш роутер поддерживает IPsec в настройках _VPN-клиента_ (**не** _VPN-сервера_). If IPsec is not listed in the _VPN Client_ settings, you can try setting up [AdGuard VPN for Linux](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/). Это решение использует [TrustTunnel](https://trusttunnel.org/) — протокол с открытым исходным кодом, разработанный AdGuard VPN, — и совместимо с роутерами Keenetic, OpenWRT и Asuswrt-Merlin.

:::

## Установка

AdGuard VPN can be set up on most routers that support IPsec in the _VPN Client_ settings. We also have step-by-step guides for MikroTik, Keenetic, and Asuswrt-Merlin routers.

- [General setup on most routers](/adguard-vpn-for-routers/installation/general-setup/)
- [Installation on MikroTik routers](/adguard-vpn-for-routers/installation/mikrotik/)
- [Installation on Keenetic routers](/adguard-vpn-for-routers/installation/keenetic/)
- [Installation on Asuswrt-Merlin routers](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/asuswrt-merlin/)

## Решение проблем

Known issues and possible solutions, including connection problems with IKEv2 and questions about the pre-shared key.

- [Solving problems](/adguard-vpn-for-routers/solving-problems/)
