---
title: Исключения
sidebar_position: 2
---

Вы можете найти вкладку «Исключения», нажав на вторую иконку в нижней панели.

По умолчанию, AdGuard VPN активен для всех сайтов, кроме тех, что добавлены в исключения. Вы также можете включить его выборочно — VPN будет активен только для указанных сайтов. To switch to this mode, tap _Change mode_.

:::note

У каждого режима свой список исключений.

:::

You can add domains (e.g., `google.com`) or subdomains (e.g., `news.google.com`) of websites to the lists in three ways:

- Введите их вручную в приложении
- [Choose from domain lists for popular services](#domain-lists-for-popular-services)
- Добавьте их прямо из браузера, поделившись нужными страницами с помощью AdGuard VPN

![Exclusions \*mobile_border](https://cdn.adguard-vpn.com/blog/new/lpjs7iexclusions-as-of-v2-4.png)

When you manually add a domain, all subdomains are added automatically (it looks like `*.google.com`). Want to keep only `google.com` or turn VPN off for a specific domain? Нажмите на строку с сайтом — это откроет отдельный экран, где вы можете управлять поддоменами. Просто снимите флажки с тех, которые вам не нужны.

![Subdomains \*mobile_border](https://cdn.adguard-vpn.com/content/release_notes/vpn/ios/v2.4/domains_en.png)

Если вы вручную добавляете поддомен, основной домен также будет добавлен — но флажок рядом с ним не будет установлен.

## Списки доменов для популярных сервисов

С крупными сервисами, такими как Google, дело обстоит сложнее. Обычно они используют более одного домена — один для медиафайлов, другой для API, а также домены для разных стран. Например, в случае с Google у нас в списке 416 доменов — все они должны быть добавлены в исключения, чтобы полностью отключить (или включить) VPN для сервиса.

Вот как добавить все необходимые домены для популярного сервиса в список исключений:

1. Open _Exclusions_.
2. Tap _Add website_.
3. Tap _From list_.
4. Find the desired service in the list and tap _Add_.

![List of popular services \*mobile_border](https://cdn.adguard-vpn.com/content/release_notes/vpn/ios/v2.4/add_website_en.png)

## Готовые исключения для российских сервисов

Если язык вашего приложения русский, вы можете добавить в список исключений популярные российские сайты и сервисы — банки, государственные службы и маркетплейсы.

After two successful VPN connections in _General_ mode, a dialog appears on the main screen, offering to add the list with one tap.

:::note

Доступность зависит от языка приложения, а не от вашего местоположения.

:::

Этот список не перезапишет ваши собственные исключения и не создаст дубликаты. Once it is added, the app takes you to the _Exclusions_ screen and shows an _Undo_ option so you can revert the change.

## Импорт/экспорт исключений

Другая полезная функция — это импорт и экспорт списков исключений. Таким образом, вы можете обмениваться списками исключений с другими устройствами.

Вы можете сделать это в четыре шага:

1. Откройте AdGuard VPN на устройстве, откуда хотите экспортировать списки исключений. Find the appropriate section and click the _Export_ button. The `exclusions.zip` archive will be downloaded.

2. There are two `.txt` files inside the archive, one for each of General and Selective lists. Добавьте в них новые исключения, удалите существующие или просто оставьте архив с файлами как есть.

3. When transferring between different devices, don’t forget to send the `.zip` file to the device for import. For example, if you import exclusion lists from your iOS device to your Mac, make sure to send the `.zip` file to your Mac beforehand.

4. Откройте AdGuard VPN на устройстве, куда вы хотите импортировать архив с готовыми списками исключений. Find the appropriate section, click the _Import_ button and select the archive.

**In AdGuard VPN for iOS, the export and import features can be accessed by tapping the three-dot icon in the upper right corner of the Exclusions screen**.

![Import/export exclusions \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/ios/2.2/exclusions-3dot-menu.png)

## Ещё по теме

- [Режимы VPN и списки исключений](/general/vpn-modes-exclusions/)
- [Routing WhatsApp and Discord traffic in Selective mode](/general/selective-mode-filtering-issues/)
