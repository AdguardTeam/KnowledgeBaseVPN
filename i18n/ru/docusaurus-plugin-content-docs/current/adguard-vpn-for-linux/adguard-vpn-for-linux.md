---
title: AdGuard VPN для Linux
sidebar_position: 1
---

:::info

В этой статье рассматривается AdGuard VPN CLI для Linux и macOS, а также для роутеров на базе MIPS или MIPSel.

:::

AdGuard VPN для Linux, также известный как AdGuard VPN CLI, представляет собой VPN-клиент командной строки. Вы можете использовать его на устройствах Linux или macOS, а также на роутерах MIPS или MIPSel.

Откройте Терминал, чтобы просмотреть все доступные команды. На Linux нажмите Ctrl+Alt+T. На macOS найдите его через Spotlight. Затем введите:

```
adguardvpn-cli --help-all
```

## Начало работы

Чтобы начать пользоваться AdGuard VPN для Linux, установите его, войдите в личный кабинет AdGuard и подключитесь к серверу. По умолчанию AdGuard VPN подключается к самой быстрой доступной или последней использованной локации.

- [Установка и удаление](/adguard-vpn-for-linux/installation-and-setup/installation/)
- [Вход, подключение и обновление](/adguard-vpn-for-linux/installation-and-setup/login/)

## Использование VPN для отдельных сайтов и приложений

Функция _Исключения_ позволяет вам выбирать, какой трафик доменов следует исключить из маршрутизации VPN. Исключения можно использовать в двух режимах: общий и выборочный.

- [Исключения](/adguard-vpn-for-linux/features/exclusions/)

## Настройки

Настройками AdGuard VPN для Linux можно управлять из командной строки: выбирать режим TUN или SOCKS5, настраивать маршрутизацию трафика, DNS и другое.

- [Настройки](/adguard-vpn-for-linux/features/settings/)
- [Режимы VPN: TUN и SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [Режимы маршрутизации трафика](/adguard-vpn-for-linux/features/traffic-routing-modes/)
- [Настройки DNS](/adguard-vpn-for-linux/features/dns-settings/)
- [Другие настройки CLI](/adguard-vpn-for-linux/features/other-cli-settings/)

## Автозаполнение командной строки

Автодополнение в командной строке упрощает работу с длинными командами: начните вводить команду и нажмите Tab ↹, чтобы дополнить её или увидеть доступные варианты.

- [Автодополнение в командной строке](/adguard-vpn-for-linux/features/autocomplete/)

## Настройка на роутере

AdGuard VPN CLI можно установить на роутеры Keenetic, OpenWRT, Asuswrt-Merlin и MikroTik.

- [Настройка на роутере](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/)

## Решение проблем

Если вы нашли ошибку или хотите предложить новую функцию, заполните форму обратной связи или создайте задачу на GitHub. Если поддержка попросит отправить логи, используйте команду `export-logs`.

- [Решение проблем](/adguard-vpn-for-linux/solving-problems/)
