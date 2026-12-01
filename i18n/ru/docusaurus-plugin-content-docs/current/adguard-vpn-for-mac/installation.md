---
title: Установка и удаление AdGuard VPN для Mac
sidebar_position: 4
---

## Системные требования

**ОС**: macOS 12 Monterey или более поздней версии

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

Начиная с версии 2.6 AdGuard VPN для Mac больше не поддерживает версии macOS старше Big Sur. Если вы используете macOS 10.15 Catalina, вы по-прежнему можете [скачать и установить более старую, совместимую версию](https://agrd.io/adguard_vpn_for_macoscatalina) приложения.

## Вход в AdGuard VPN для Mac

Чтобы пользоваться AdGuard VPN для Mac, войдите в [личный кабинет AdGuard](https://adguardaccount.com/). Войти можно по данным аккаунта AdGuard или через внешний аккаунт: Apple, Google или Facebook. Если вы используете внешний аккаунт, убедитесь, что он привязан к тому же адресу почты, что и аккаунт AdGuard. Если в аккаунте AdGuard есть подходящая подписка, она автоматически активируется в приложении.

Все ещё нет AdGuard аккаунта? Создайте его [здесь](https://auth.adguardaccount.com/registration.html).

## Как удалить AdGuard VPN для Mac

### Стандартное удаление

Чтобы удалить AdGuard VPN для Mac, выполните два простых шага:

1. Откройте Finder и в нём перейдите в раздел «Программы».

2. Выберите в списке *AdGuard VPN*, кликните по нему правой кнопкой мыши и нажмите *Переместить в корзину*.

![Обычное удаление](https://cdn.adguardvpn.com/public/Adguard/kb/vpn-install/mac-uninstall-1-ru.png)

:::note

Даже если вы удалите AdGuard VPN, macOS запомнит данные для входа. Если вы переустановите приложение, вы автоматически останетесь в аккаунте.

Если вы продаёте или отдаёте свой Mac или просто хотите полностью удалить аккаунт, выйдите из приложения, прежде чем переместить его в *Корзину*, или выполните шаги из раздела [Продвинутое удаление](#advanced-uninstallation) ниже.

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

[Подробнее об AdGuard VPN для Mac](/adguard-vpn-for-mac/).

## Ещё по теме

- [Версия из Mac App Store и отдельная версия](/adguard-vpn-for-mac/versions/)
- [Как установить AdGuard VPN на старые версии ОС](/general/older_os/)
