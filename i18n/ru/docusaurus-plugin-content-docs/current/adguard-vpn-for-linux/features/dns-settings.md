---
title: Настройки DNS
sidebar_position: 6
---

Для установки DNS-сервера введите:

```shell
adguardvpn-cli config set-dns <server_address>
```

Замените `<server_address>` на адрес вашего DNS-сервера. Чтобы использовать этот DNS-сервер на системном уровне, введите:

```shell
adguardvpn-cli config set-change-system-dns on
```

Если установить параметр в значение `off`, системные DNS-настройки останутся без изменений, и DNS-запросы могут обходить VPN-туннель.

:::note

В режиме SOCKS5 команды `set-dns` и `set-change-system-dns` неактивны. Поведение DNS определяется исключительно настройками каждого приложения.

:::

## Ещё по теме

- [Режимы VPN: TUN и SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [Что такое утечка DNS и как её обнаружить](/general/dns-leaks/)
