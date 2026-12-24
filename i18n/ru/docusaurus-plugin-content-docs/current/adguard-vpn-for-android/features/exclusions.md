---
title: Исключения
sidebar_position: 2
---

Списки исключений позволяют выбирать, на каких сайтах и в каких приложениях будет работать VPN. To access _Exclusions_, tap the second icon from the left at the bottom of the screen.

![Exclusions \*mobile_border](https://cdn.adguard-vpn.com/content/kb/vpn/android/exclusions.jpg)

По умолчанию AdGuard VPN работает для всех сайтов и приложений, кроме добавленных в исключения: если вы не укажете приложение или сайт, VPN для них будет активен. You can also turn it on **selectively** — only for specified apps or websites. To switch to this mode, tap _Change mode_.

![Change mode \*mobile_border](https://cdn.adguard-vpn.com/content/kb/vpn/android/change_mode.jpg)

:::caution

Be careful when using your VPN **selectively**.

Если вы уберете браузер из VPN-туннеля, исключение сайтов для него не будет работать.

If you switch to this mode for websites, don’t forget to add the domains of the apps you want to use — for example, `facebook.com` for Facebook.

:::

## Сайты

You can add a domain (e.g., `google.com`) or subdomain (e.g., `*.google.com`) to exclusions in three ways:

- Введите его вручную в приложении
- Добавьте его прямо из браузера, поделившись сайтом с помощью AdGuard VPN
- Добавьте его из встроенного списка сервисов

![Add manually \*mobile_border](https://cdn.adguard-vpn.com/content/kb/vpn/android/manually.jpg)

![Add from the list \*mobile_border](https://cdn.adguard-vpn.com/content/kb/vpn/android/from_list.jpg)

:::note

При ручном добавлении доменов нужно учитывать некоторые нюансы. For example, if you manually exclude the domain `yahoo.com`, all `*.yahoo.com` subdomains will also be listed in exclusions. However, domain names with other top-level domains, such as `yahoo.jp` or `yahoo.fr`, will not be excluded.

If you add `youtube.com` to exclusions, the domain of the same service `youtu.be` won’t be added. В этом случае безопаснее использовать встроенные списки сервисов. Они содержат все поддомены, связанные с каждой платформой.

:::

Поскольку в списках сервисов можно включать поддомены, мы добавили поля, отражающие статус каждого сервиса:

- **Fully enabled** is indicated by a white check mark on a green background
- **Partially enabled** (enabled subdomains without the main domain) is marked with a green square on a white background
- **Fully disabled** is marked with a blank checkbox

![Website exclusions \*mobile_border](https://cdn.adguard-vpn.com/content/kb/vpn/android/websites.png)

If you’ve accidentally deleted a domain or subdomain, just tap _Reset to default_.

![Reset to default \*mobile_border](https://cdn.adguard-vpn.com/content/kb/vpn/android/reset.jpg)

## Готовые исключения для российских сервисов

Если язык вашего приложения русский, вы можете добавить в список исключений популярные российские сайты и сервисы — банки, государственные службы и маркетплейсы.

После двух успешных VPN-подключений в _общем_ режиме на главном экране появляется окно с предложением добавить список в одно касание.

:::note

Доступность зависит от языка приложения, а не от вашего местоположения.

:::

Этот список не перезапишет ваши собственные исключения и не создаст дубликаты. Once it is added, the app takes you to the _Exclusions_ screen and shows an _Undo_ option so you can revert the change.

## Приложения

Вы также можете управлять VPN для приложений. To exclude an app from the VPN tunnel, tap _Add app_. To use VPN **selectively**, tap _Change mode_.

![App exclusions \*mobile_border](https://cdn.adguard-vpn.com/content/kb/vpn/android/apps.jpg)

:::caution

In _Integrated mode_, you can only manage apps through AdGuard Ad Blocker.

:::

## Ещё по теме

- [Режимы VPN и списки исключений](/general/vpn-modes-exclusions/)
- [Routing WhatsApp and Discord traffic in Selective mode](/general/selective-mode-filtering-issues/)
