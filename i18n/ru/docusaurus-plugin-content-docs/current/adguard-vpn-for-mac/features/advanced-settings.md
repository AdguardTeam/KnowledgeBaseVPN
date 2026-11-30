---
title: Продвинутые настройки
sidebar_position: 6
---

![Advanced settings](https://cdn.adguardvpn.com/content/kb/vpn/mac/advanced-settings_new_en.png)

In _Advanced settings_, you can configure logging, hide the menu bar icon, select the VPN protocol, and manage the IPv6 interface.

## Уровень логирования

В программе всего два уровня логирования, но мы настоятельно рекомендуем вам использовать первый, заданный по умолчанию. Вторая опция (расширенное логирование) должна быть установлена только для фиксирования странного поведения программы после консультации с нашей техподдержкой. Если вы включили расширенный уровень логирования, обязательно переключитесь на уровень по умолчанию после записи логов.

## Скрыть иконку меню

Although this option is located in _Advanced settings_, it can be enabled without hesitation. Вы можете скрыть значок AdGuard VPN из строки меню, это не помешает работе нашего приложения в фоновом режиме.

## протокол AdGuard VPN

![Select VPN protocol](https://cdn.adtidy.org/content/release_notes/vpn/mac/v2.7/protocol_en.png)

By default, AdGuard VPN protocol uses dynamic VPN protocol selection (_Auto-select_ option). Это означает, что AdGuard VPN автоматически определяет, какой протокол — HTTP2/TLS или HTTP3/QUIC — обеспечит наилучшую производительность, и мгновенно переключается на него. Это повышает скорость и стабильность VPN, что особенно полезно в регионах, где использование VPN ограничено или ненадежно.

If you wish, you can switch AdGuard VPN to use only HTTP2/TLS or HTTP3/QUIC protocol instead of _Auto-select_. Каждый протокол имеет свои преимущества, но оптимальный выбор может зависеть от вашего местоположения, состояния сети и даже от сервера, к которому вы подключаетесь.

## IPv6-интерфейс

![IPv6 interface](https://cdn.adtidy.org/content/release_notes/vpn/mac/v2.10.1/ipv6_interface_en.png)

The **IPv6 interface** setting controls whether IPv6 traffic is available while you’re connected to AdGuard VPN. It’s enabled by default, so you can use IPv6 if your network supports it. If YouTube, Gemini, or other Google services don’t work with the VPN on, try turning this setting off. This blocks IPv6 traffic and lets you check whether the services work over IPv4.

## Ещё по теме

- [App settings](/adguard-vpn-for-mac/features/app-settings/)
- [How to collect and send logs](/adguard-vpn-for-mac/solving-problems/logs/)
