---
title: Как настроить AdGuard VPN на роутере
sidebar_position: 7
unlisted: true
slug: /general/set-up-adguard-vpn-on-your-router
---

Настройка AdGuard VPN на роутере позволяет защитить все устройства, подключённые к вашей сети. Это могут быть смарт-телевизоры, медиаплееры, игровые консоли и другие гаджеты, которые не поддерживают VPN-приложения напрямую.

:::note

Эта опция доступна только в том случае, если у вас есть подписка на AdGuard VPN и ваш роутер поддерживает IPsec в настройках _VPN-клиента_ (**не** _VPN-сервера_). If IPsec is not listed in the _VPN CLient_ settings, you can try setting up [AdGuard VPN for Linux](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router). Это решение использует [TrustTunnel](https://trusttunnel.org/) — протокол с открытым исходным кодом, разработанный AdGuard VPN, — и совместимо с роутерами Keenetic, OpenWRT и Asuswrt-Merlin.

:::

## Как настроить AdGuard VPN на роутере

1. [В личном кабинете AdGuard](https://auth.adguardaccount.com/login.html) выберите AdGuard VPN.
2. В разделе _Устройства_ нажмите _Добавить роутер_.

    ![Добавить роутер \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/2_year.jpg)

3. Выберите нужную локацию VPN-сервера и сгенерируйте учётные данные.

    ![Сгенерировать учётные данные \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/configure_router.png)

    :::note

    Следующие шаги могут отличаться в зависимости от вашего роутера. В качестве примера мы использовали роутер Keenetic.

    :::

4. На странице администратора перейдите в настройки роутера.
5. Включите _VPN-клиент_ и нажмите _Добавить VPN-сервер_.
6. Выберите IPsec-клиент (для некоторых марок роутеров он может называться IKEv2, но не L2TP/IPsec).
7. Введите учётные данные, созданные в шаге 3.

    ![Введите учётные данные \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/vpn_connection.jpg)

8. Подключите устройства к роутеру.

:::note

Если вы хотите изменить локацию VPN-сервера, вам нужно будет обновить настройки роутера.

:::

## Роутеры, несовместимые с AdGuard VPN

- **ASUS**
    - Есть IPsec только в настройках _VPN-сервера_, а не в настройках _VPN Fusion_/_VPN-клиента_
