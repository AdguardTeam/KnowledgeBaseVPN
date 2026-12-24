---
title: AdGuard VPN для роутеров
sidebar_position: 1
---

:::info

В этой статье рассказывается, как настроить AdGuard VPN на роутере.

:::

Настройка AdGuard VPN на вашем роутере позволяет защитить каждое устройство, подключённое к вашей домашней сети. Это могут быть смарт-телевизоры, медиаплееры, игровые консоли и другие гаджеты, которые не поддерживают VPN-приложения напрямую.

:::note

Эта опция доступна только в том случае, если у вас есть подписка на AdGuard VPN и ваш роутер поддерживает IPsec в настройках _VPN-клиента_ (**не** _VPN-сервера_). Если в настройках _VPN-клиента_ нет IPsec, попробуйте настроить [AdGuard VPN для Linux](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/). Это решение использует [TrustTunnel](https://trusttunnel.org/) — протокол с открытым исходным кодом, разработанный AdGuard VPN, — и совместимо с роутерами Keenetic, OpenWRT и Asuswrt-Merlin.

:::

## Установка

AdGuard VPN можно настроить на большинстве роутеров, где в настройках _VPN-клиента_ поддерживается IPsec. Есть также пошаговые руководства для роутеров MikroTik, Keenetic и Asuswrt-Merlin.

- [Общая настройка на большинстве роутеров](/adguard-vpn-for-routers/installation/general-setup/)
- [Установка на роутеры MikroTik](/adguard-vpn-for-routers/installation/mikrotik/)
- [Установка на роутеры Keenetic](/adguard-vpn-for-routers/installation/keenetic/)
- [Установка на роутеры Asuswrt-Merlin](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/asuswrt-merlin/)

## Решение проблем

Известные проблемы и возможные решения, включая проблемы с подключением по IKEv2 и вопросы о предварительно согласованном ключе.

- [Решение проблем](/adguard-vpn-for-routers/solving-problems/)
