---
title: Низкоуровневые настройки
sidebar_position: 6
---

:::caution

Изменение _Низкоуровневых настроек_ может ухудшить работу AdGuard VPN, нарушить интернет-соединение или поставить под угрозу вашу безопасность и конфиденциальность. Изменять эти настройки следует только в том случае, если вы знаете, что делаете, или если вас об этом попросила наша служба поддержки.

:::

Чтобы открыть _Низкоуровневые настройки_, запустите AdGuard VPN, нажмите иконку настроек (⚙) в правом нижнем углу главного экрана и выберите _Основные_ → _Расширенные_. Раздел _Низкоуровневые настройки_ — внизу экрана, под пунктами _Экспорт логов и системной информации_ и _Диагностические данные_.

## протокол AdGuard VPN

По умолчанию протокол AdGuard VPN выбирается динамически (_Автоматический выбор_). AdGuard VPN сам определяет, какой протокол — TrustTunnel HTTP/2 или TrustTunnel QUIC — обеспечит лучшую производительность, и сразу переключается на него. Это повышает скорость и стабильность VPN, что особенно полезно в регионах, где использование VPN ограничено или ненадежно.

При желании можно переключить AdGuard VPN на TrustTunnel HTTP/2 или TrustTunnel QUIC вместо _Автоматического выбора_. Каждый протокол имеет свои преимущества, но оптимальный выбор может зависеть от вашего местоположения, состояния сети и даже от сервера, к которому вы подключаетесь.

- **Автоматический выбор**: протокол выбирается по скорости и условиям сети.
- **TrustTunnel HTTP/2**: наш протокол на основе HTTP/2-over-TLS.
- **TrustTunnel QUIC**: наш протокол на основе HTTP/3 over QUIC.

## Строгая VPN-маршрутизация

Если включить, AdGuard VPN не даёт приложениям обходить VPN, направляя их трафик через VPN-туннель. Эта настройка отключена по умолчанию.

## IPv6-интерфейс

When enabled, your device gets an IPv6 address while routing traffic through the VPN connection. You can configure exceptions in _IPv6 ranges excluded from VPN_.

## Диапазоны IPv4, исключённые из VPN

VPN tunneling for the IPv4 ranges listed here is disabled. Enter one IP range per line in CIDR notation (for example, `192.168.0.0/16`) and use `//` to add comments.

## Диапазоны IPv6, исключённые из VPN

VPN tunneling for the IPv6 ranges listed here is disabled. The format is the same as for IPv4 ranges: one range per line, with `//` for comments.

:::note

To use this setting, enable _IPv6 interface_ first. Otherwise, the exclusions will not be applied.

:::

## Предпочитаемая версия IP

Here you can choose which endpoints AdGuard VPN connects to: _IPv4 and IPv6_, _IPv4_, or _IPv6_. The default option is _IPv4 and IPv6_.

:::caution

Before you choose between IPv6 and IPv4, make sure that your network supports that protocol. For example, if you select IPv6 and your network only supports IPv4, you may have problems connecting to the Internet — and vice versa.

:::

## Ещё по теме

- [Advanced settings](/adguard-vpn-for-ios/features/advanced-settings/)
- [Какое шифрование используется в AdGuard VPN](/general/adguard-vpn-encryption/)
