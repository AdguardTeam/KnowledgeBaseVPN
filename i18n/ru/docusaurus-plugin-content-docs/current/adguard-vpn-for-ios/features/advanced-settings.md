---
title: Продвинутые настройки
sidebar_position: 5
---

Чтобы открыть _Расширенные_ настройки, нажмите иконку настроек (⚙) в правом нижнем углу главного экрана приложения, затем выберите _Основные_ → _Расширенные_.

В _Расширенных_ настройках есть несколько разделов: _Режим работы_, _Уровень логирования_, _Экспорт логов и системной информации_ и _Диагностические данные_. Раздел _Низкоуровневые настройки_ внизу экрана описан в [отдельной статье](/adguard-vpn-for-ios/features/low-level-settings/).

## Режим работы

AdGuard VPN для iOS может работать в двух режимах: **VPN** и **Интегрированный**.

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
- [Как собрать и отправить логи](/adguard-vpn-for-ios/solving-problems/logs/)
