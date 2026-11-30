---
title: Исключения
sidebar_position: 2
---

The _Exclusions_ option allows you to configure website routing. You can choose between two options, each maintaining a separate list:

- **VPN is on everywhere except for the websites below**: AdGuard VPN works on all websites by default, with the exception of the domains added to this list.
- **VPN is on selectively: only for the websites below**: AdGuard VPN works only on the websites added to this list and remains inactive for all others.

When adding a website to an exclusions list, you can enter the domain manually or select the _From the list_ option. It provides predefined categories (such as _Shopping_ or _Messengers_) with popular services, allowing you to add all relevant domains for a service in one click.

Managing exclusions via the _Settings_ tab applies the lists to the active profile. You can also configure exclusions for any profile under _Manage profiles_.

## Импорт и экспорт

Вы можете не только добавлять и удалять сайты, но и переносить готовые списки исключений на другие устройства, на которых установлен AdGuard VPN. To export your exclusions list, follow the 4-step instruction below:

1. Open AdGuard VPN Browser Extension from where you want to export your exclusions lists. Find the appropriate section and click the _Export_ button. The `exclusions.zip` archive will be downloaded.
2. There are two `.txt` files inside the archive, one for each of the two exclusions lists. Добавляйте к ним дополнительные исключения, удаляйте существующие, переименовывайте файлы или просто оставьте архив как есть.
3. When transferring between different devices, send the `.zip` file to the device for import.
4. Откройте на этом устройстве AdGuard VPN. Find the appropriate section, click the _Import_ button and select the archive.

Готово!

## Ещё по теме

- [Режимы VPN и списки исключений](/general/vpn-modes-exclusions/)
- [Профили](/adguard-vpn-browser-extension/features/profiles/)
