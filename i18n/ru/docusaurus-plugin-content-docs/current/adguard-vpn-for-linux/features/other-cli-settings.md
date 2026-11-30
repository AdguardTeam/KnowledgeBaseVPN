---
title: Другие настройки CLI
sidebar_position: 7
---

## Установите протокол

Чтобы установить протокол, используемый AdGuard VPN (HTTP2, QUIC или автоматический выбор между ними), введите одну из команд:

```shell
adguardvpn-cli config set-use-quic on
```

## Подробное логирование

Чтобы сообщить об ошибке, вам может потребоваться поделиться отладочными логами с разработчиками или командой поддержки. Чтобы включить отладочные логи, введите:

```shell
adguardvpn-cli config set-debug-logging on
```

Отключите эту настройку после экспорта логов.

## Ещё по теме

- [Настройки](/adguard-vpn-for-linux/features/settings/)
- [Отправка обратной связи](/adguard-vpn-for-linux/solving-problems/feedback/)
