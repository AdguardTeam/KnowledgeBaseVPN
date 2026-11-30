---
title: Исключения
sidebar_position: 2
---

По умолчанию AdGuard VPN для Windows работает везде. Вы можете добавить в список исключений сайты и приложения, которые хотите исключить из VPN-туннеля. Или же AdGuard VPN может работать только на тех сайтах и приложениях, которые вы укажете в списке исключений. Обратите внимание, что эти два списка исключений не зависят друг от друга.

![Exclusions \*border](https://cdn.adguardvpn.com/content/kb/VPN/windows/new_exclusions_screen.png)

You can add websites to exclusions **manually** by entering their domain names. The app also offers you an option to choose popular websites **from the list**.

![Add Exclusions from list \*border](https://cdn.adguardvpn.com/content/kb/VPN/windows/new_exclusions_from_list_en.png)

:::note

При ручном добавлении доменов нужно учитывать некоторые детали. For example, if you manually exclude the domain `google.com`, all the subdomains `*.google.com` will also be added to the exclusions list. However, domain names with other top-level domains such as `google.es` or `google.it` will not be excluded. Or you can add `youtube.com` to the exclusions, but the domain of the same service `youtu.be` will not be included in the list.

:::

We recommend using the **From the list** option. Сайты сгруппированы в восемь категорий: Сервисы для работы, Сервисы потокового видео, Социальные сети, Шопинг, Поисковые системы, Мессенджеры, Игры. В каждую группу мы поместили все доменные имена и поддомены, относящиеся к каждому сервису.

:::info Browsers added to Exclusions

Начиная с версии 2.4, все браузеры автоматически добавляются в список исключений, когда ВПН активен только для выбранных приложений и сайтов. Это изменение обеспечит больше удобства пользователям, которые часто путались и не знали, считать ли свои браузеры приложениями или нет. Это применимо при следующих условиях:

- Пользователь впервые установил AdGuard VPN
- Пользователь не изменял настройки Исключений до версии 2.4

:::

## Импорт/экспорт списков исключений

To export the list of exclusions from AdGuard VPN for Windows to your computer, click **Export exclusions**, select the folder where the list will be stored and click **Save**. The archive `exclusions.zip` with two `.txt` files will be downloaded, one for each of the lists. Вы можете их редактировать, добавляя новые исключения или удаляя старые.

On the destination device, open AdGuard VPN, click _Exclusions_, and select _Websites_ or _Apps_. Click _Import exclusions_ and select the received archive.

## Исключения подсетей

Эта функция позволяет добавлять подсети, чтобы исключить трафик от определённых устройств, подключённых к вашей сети. Например, от вашего робота-пылесоса.

## Ещё по теме

- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
