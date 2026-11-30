---
title: Продвинутые настройки
sidebar_position: 5
---

To open _Advanced_ settings, tap the Settings icon (⚙) in the bottom right corner of the app’s main screen, then tap _General_ → _Advanced_.

In _Advanced_ settings, you can find several sections — _Operating mode_, _Logging level_, _Export logs and system info_, and _Diagnostic data_. The _Low-level settings_ section at the bottom of the screen is described in a [separate article](/adguard-vpn-for-ios/features/low-level-settings/).

## Режим работы

AdGuard VPN for iOS can operate in two modes: **VPN** and **Integrated**.

The _VPN_ mode uses [TrustTunnel](https://trusttunnel.org/) — a modern, open-source protocol developed by us. Он обеспечивает лучшую комбинацию скорости и безопасности соединения. In this mode, AdGuard VPN will not work with [AdGuard Ad Blocker for iOS](https://adguard.com/adguard-ios/overview.html).

In **Integrated mode**, AdGuard VPN will be able to work simultaneously with AdGuard Ad Blocker for iOS using the IPSec protocol. Этот протокол также безопасен, но он немного медленнее и его легче обнаружить. Для настройки интеграции не нужно выполнять никаких дополнительных действий: просто установите оба приложения и переключитесь в этот режим.

:::note

In **Integrated** mode, you can’t use the Exclusions feature or choose a DNS server.

:::

Read more about it in [Compatibility with AdGuard Ad Blocker](/adguard-vpn-for-ios/compatibility-with-adguard-ad-blocker/).

## Уровень логирования

Эта настройка используется в основном для отладки и поиска неполадок. Уровни расширенного и экстремального логирования записывают более подробную информацию, которая может помочь выявить и исправить различные проблемы или ошибки.

:::caution

**It is not recommended to enable the Extended or Extreme logging level unless requested by our support team**.

:::

## Экспортировать логи и информацию о системе

Эту опцию можно использовать, чтобы отправить логи приложения и информацию о системе нашей команде поддержки или кому-либо ещё.

## Диагностические данные

Эта опция позволяет экспортировать техническую информацию. Она может быть полезна при решении проблем и иногда запрашивается нашей командой поддержки и разработчиками.

## Низкоуровневые настройки

Low-level settings include the VPN protocol, strict VPN routing, IPv6 interface, IP ranges excluded from VPN, and the preferred IP version. Read more about them in [Low-level settings](/adguard-vpn-for-ios/features/low-level-settings/).

## Ещё по теме

- [Low-level settings](/adguard-vpn-for-ios/features/low-level-settings/)
- [How to collect and send logs](/adguard-vpn-for-ios/solving-problems/logs/)
