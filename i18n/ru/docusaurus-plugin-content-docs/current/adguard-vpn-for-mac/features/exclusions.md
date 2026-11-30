---
title: Исключения
sidebar_position: 2
---

![Exclusions](https://cdn.adguardvpn.com/content/kb/vpn/mac/exclusions_new_en.png)

AdGuard VPN has several features that make it unique, and one of them is definitely _Exclusions_. По умолчанию AdGuard VPN будет работать на всех сайтах и во всех приложениях, за исключением тех, что входят в список исключений. Но вы можете переключиться в другой режим, и тогда AdGuard VPN будет работать только на сайтах и в приложениях из списка исключений.

![Exclusions screen](https://cdn.adguardvpn.com/content/kb/vpn/mac/services_new_en.png)

Вы также можете добавлять сайты в Исключения вручную или выбирать их из встроенных списков популярных сервисов. Списки разделены на восемь категорий: Сервисы для работы, Сервисы потокового видео, Социальные сети, Шопинг, Поисковые системы, Мессенджеры, Игры. Любую из этих услуг можно добавить в список исключений одним щелчком мыши! Это особенно удобно, если вы используете Выборочный режим.

Список исключений может быть легко настроен. Если вы добавили домен и некоторые из его поддоменов, они будут сгруппированы внутри корневого домена. When adding a root domain (`example.com`) its mask is added too (`*.example.com`).

:::info Browsers added to Exclusions

Начиная с версии 2.4, все браузеры автоматически добавляются в список исключений, когда ВПН активен только для выбранных приложений и сайтов. Это изменение обеспечит больше удобства пользователям, которые часто путались и не знали, считать ли свои браузеры приложениями или нет. Это применимо при следующих условиях:

- Пользователь впервые установил AdGuard VPN
- Пользователь не изменял настройки Исключений до версии 2.4

:::

If you’ve added a service, changed or removed something and now want to recover initial settings, just press _Reset to default_ next to the domain — this action will restore any missing domains and tick all checkboxes.

Более того, готовые списки исключений можно перенести на другие устройства с установленным VPN-сервисом AdGuard. Для включения исключений при экспорте выполните следующие четыре шага:

1. Откройте AdGuard VPN на устройстве, откуда хотите экспортировать списки исключений. Find the appropriate section and click the _Export_ button. The `exclusions.zip` archive will be downloaded.
2. There are two `.txt` files inside the archive, each for General and Selective lists. Вы можете добавить в них больше исключений, удалить имеющиеся, переименовать файлы или просто оставить архив как есть.
3. When transferring between different devices, don’t forget to send the `.zip` file to the device for import. For example, if you import exclusion lists from your Mac to your iPhone, make sure to send the `.zip` file to your phone beforehand.
4. Откройте AdGuard VPN на устройстве, куда хотите импортировать готовый архив со списками исключений. Find the appropriate section, click the _Import_ button and select the archive. Готово!

:::note

Файлы архивов, полученные с других устройств, можно аналогичным образом импортировать в ваш AdGuard VPN для Mac.

:::

## Ещё по теме

- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
