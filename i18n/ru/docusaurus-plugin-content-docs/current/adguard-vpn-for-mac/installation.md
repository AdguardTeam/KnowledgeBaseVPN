---
title: Установка и удаление AdGuard VPN для Mac
sidebar_position: 4
---

## Системные требования

**Operating system version**: macOS 12 Monterey or higher

**Объём оперативной памяти**: от 2 Гб

**Свободное пространство на диске**: 120 МБ

## Как установить AdGuard VPN для Mac

1. Чтобы установить AdGuard VPN для Mac, просто перейдите [по этой ссылке](https://agrd.io/mac_vpn) или откройте браузер, введите в адресной строке *adguard-vpn.com* и на открывшейся странице нажмите *«Скачать»*. ![Скачать AdGuard VPN с официального сайта](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/mac-install-ru.png)
2. Дождитесь окончания загрузки файла *AdGuardVPN.dmg* и откройте его в папке *Загрузки*.
3. Дождитесь, пока откроется окно программы установки. В нём дважды нажмите на иконку. ![Окно установки программы *mobile_border](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/mac-install-ru-1.png)
4. При первом запуске AdGuard VPN операционная система покажет на экране предупреждение о том, что это приложение загружено из интернета. Нажмите *Открыть*.
5. Далее нажмите *Продолжить* и *Установить*.

![Нажмите «Продолжить»](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/.mac-install-2-en~imageoptim.png)

![Нажмите «Установить»](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/mac-install-3-en.png)
6. Подождите, пока установщик загрузит необходимые файлы.

AdGuard VPN для Mac установлен!

## Как установить AdGuard VPN для Mac из Mac App Store

1. Откройте Mac App Store и найдите AdGuard VPN для Mac.
1. Нажмите *Получить* → *Установить*.

:::note

Между версией AdGuard VPN для Mac из Mac App Store и отдельной версией есть некоторые различия. [Подробнее](https://adguard-vpn.com/kb/adguard-vpn-for-mac/versions/).

:::

### Установка на старые версии macOS

AdGuard VPN for Mac requires macOS 12 Monterey or later. If you’re using macOS 10.15 Catalina, you can still [download and install an older, compatible version](https://agrd.io/adguard_vpn_for_macoscatalina) of the app.

## Sign in to AdGuard VPN for Mac

To use AdGuard VPN for Mac, you need to log into your [AdGuard account](https://adguardaccount.com/). You can sign in with your AdGuard account credentials or with an external account: Apple, Google, or Facebook. If you use an external account, make sure it is bound to the same email address as your AdGuard account. If there is a suitable subscription in your AdGuard account, it will be activated automatically in the desktop app.

Все ещё нет AdGuard аккаунта? Создайте его [здесь](https://auth.adguardaccount.com/registration.html).

## Как удалить AdGuard VPN для Mac

### Стандартное удаление

Чтобы удалить AdGuard VPN для Mac, выполните два простых шага:

1. Откройте Finder и в нём перейдите в раздел «Программы».

2. Выберите в списке *AdGuard VPN*, кликните по нему правой кнопкой мыши и нажмите *Переместить в корзину*.

![Обычное удаление](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/mac-uninstall-1-ru.png)

:::note

Even if you delete AdGuard VPN, macOS remembers your sign-in details. If you reinstall the app, you will automatically stay logged in.

If you are selling or giving away your Mac, or simply want to remove your account completely, log out of the app before moving it to *Trash*, or follow the [advanced uninstallation](#advanced-uninstallation) steps below.

:::

### Продвинутое удаление

Иногда, в результате неправильного удаления или в других редких случаях, стандартного удаления может оказаться недостаточно. В этом случае в поддержке вас могут попросить выполнить расширенное удаление, чтобы полностью удалить AdGuard VPN с вашего Mac. Для этого выполните следующие шаги:

1. Выполните действия, описаннные в разделе [Стандартное удаление](#how-to-uninstall-adguard-vpn-for-mac).
2. Откройте Finder и в поиске введите `Связка ключей`. ![Продвинутое удаление Введите «Связка ключей»](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/mac-key-chain-ru.png)
3. Нажмите на значок найденной программы и в её внутреннем поиске введите `com.adguard.mac.vpn`. Если в результатах поиска есть такая запись, удалите её.
4. Вернитесь в Finder и в поиске введите `Терминал`. ![Продвинутое удаление Введите Терминал](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/mac-terminal-ru.png)
5. Откройте найденную программу и введите команду — `defaults delete com.adguard.mac.vpn`.
6. Нажмите *Пробел* и введите ещё одну команду — `rm -f ~/Library/Group\ Containers/TC3Q7MAJXF.com.adguard.mac/Library/Preferences/TC3Q7MAJXF.com.adguard.mac.plist`.

AdGuard VPN полностью удалён с вашего Mac.

You can learn more about AdGuard VPN for Mac in [this article](/adguard-vpn-for-mac/).

## Ещё по теме

- [Mac App Store vs standalone version](/adguard-vpn-for-mac/versions/)
- [How to install AdGuard VPN on older OS versions](/general/older_os/)
