---
title: How to set up AdGuard VPN on your router
sidebar_position: 7
unlisted: true
slug: /general/set-up-adguard-vpn-on-your-router
---

Nastavení AdGuard VPN na vašem routeru vám umožní chránit všechna zařízení připojená k síti. Patří sem chytré televizory, přehrávače médií, herní konzole a další zařízení, která přímo nepodporují aplikace VPN.

:::note

Tato možnost je k dispozici pouze v případě, že máte předplatné AdGuard VPN a váš router podporuje IPsec v nastavení _VPN Client_ (**ne** _VPN Server_). If IPsec is not listed in the _VPN CLient_ settings, you can try setting up [AdGuard VPN for Linux](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router). Toto řešení využívá [TrustTunnel](https://trusttunnel.org/) — protokol s otevřeným zdrojovým kódem vyvinutý AdGuard VPN — a je kompatibilní s routery Keenetic, OpenWRT a Asuswrt-Merlin.

:::

## How to set up AdGuard VPN on your router

1. Ve svém [AdGuard účtu](https://auth.adguardaccount.com/login.html) vyberte AdGuard VPN.
2. Under _Devices_, click _Add router_.

    ![Add router \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/2_year.jpg)

3. Select the desired VPN server location and generate credentials.

    ![Generate credentials \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/configure_router.png)

    :::note

    The next steps may vary depending on your router. We have used the Keenetic router as an example.

    :::

4. In your admin page, go to the router settings.
5. Enable _VPN Client_ and click _Add VPN server_.
6. Select IPsec-client (it may for some router brands be called IKEv2; not L2TP/IPsec).
7. Enter the credentials you created in step 3.

    ![Enter the credentials \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/vpn_connection.jpg)

8. Connect devices to your router.

:::note

You’ll need to update your router settings if you want to change the VPN server location.

:::

## Routers known to be incompatible with AdGuard VPN

- **ASUS**
    - Only has IPsec in the _VPN Server_ settings, and not in the correct _VPN Fusion_/_VPN Client_ settings
