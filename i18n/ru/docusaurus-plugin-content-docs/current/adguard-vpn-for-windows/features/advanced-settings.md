---
title: Продвинутые настройки
sidebar_position: 6
---

To open _Advanced settings_, go to the _Settings_ tab and select _App settings_ → _Advanced settings_.

Вы вполне можете пользоваться AdGuard VPN для Windows, вообще не открывая Расширенные настройки. Однако они могут быть полезны, если вы найдёте время в них разобраться.

## Режим работы

Несмотря на то, что режимов работы два — VPN и SOCKS5 — мы советуем использовать лишь тот, что выбран по умолчанию (VPN). When the **VPN mode** is enabled, all the traffic of your device will be directed via AdGuard VPN, while in **SOCKS5 mode** AdGuard VPN uses a local proxy server which can be used by other applications to redirect their traffic.

## Уровень логирования

Two levels of logging are available to choose from: **Record by default** and **Record everything**. Первая опция включена по умолчанию. The **Record everything** option should only be activated if our support team has asked you to do so. Using the app in this mode for an extended period of time may increase CPU and battery usage.

Все логи хранятся локально на вашем устройстве, и вы можете отправить их команде поддержки, если возникнет необходимость.

## Постквантовая криптография

![Post-quantum cryptography \*border](https://cdn.adtidy.org/blog/new/qe7fgimage_3.png)

Эта функция шифрует ваш трафик так, что даже квантовые компьютеры не могут его перехватить.

## протокол AdGuard VPN

![Select VPN protocol \*border](https://cdn.adtidy.org/content/release_notes/vpn/windows/v2.7/auto_en.png)

By default, AdGuard VPN protocol uses dynamic VPN protocol selection (_Auto-select_ option). Это означает, что AdGuard VPN автоматически определяет, какой протокол — HTTP2/TLS или HTTP3/QUIC — обеспечит наилучшую производительность, и мгновенно переключается на него. Это повышает скорость и стабильность VPN, что особенно полезно в регионах, где использование VPN ограничено или ненадежно.

If you wish, you can switch AdGuard VPN to use only HTTP2/TLS or HTTP3/QUIC protocol instead of _Auto-select_. Каждый протокол имеет свои преимущества, но оптимальный выбор может зависеть от вашего местоположения, состояния сети и даже от сервера, к которому вы подключаетесь.

## Использовать WinTun

WinTun — это драйвер маршрутизации трафика, обычно используемый для реализации VPN в Windows. Он улучшает качество VPN-подключений за счёт создания виртуального сетевого адаптера. По умолчанию AdGuard VPN использует обычный WFP-драйвер (и TDI-драйвер для Windows 7).

## IPv6-интерфейс

![IPv6 interface \*border](https://cdn.adtidy.org/content/release_notes/vpn/windows/v2.10.1/ipv6_interface_en.png)

The **IPv6 interface** setting controls whether IPv6 traffic is available while you’re connected to AdGuard VPN. It’s enabled by default, so you can use IPv6 if your network supports it. If YouTube, Gemini, or other Google services don’t work with the VPN on, try turning this setting off. This blocks IPv6 traffic and lets you check whether the services work over IPv4.

## Ещё по теме

- [App settings](/adguard-vpn-for-windows/features/app-settings/)
- [How to collect and send logs](/adguard-vpn-for-windows/solving-problems/logs/)
