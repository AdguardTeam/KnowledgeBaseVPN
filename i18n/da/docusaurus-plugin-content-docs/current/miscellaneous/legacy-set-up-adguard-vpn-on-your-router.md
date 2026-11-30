---
title: How to set up AdGuard VPN on your router
sidebar_position: 7
unlisted: true
slug: /general/set-up-adguard-vpn-on-your-router
---

Opsætning af AdGuard VPN på routeren gør det muligt at beskytte alle enheder tilsluttet netværket. Dette gælder smart-TV'er, medieafspillere, spillekonsoller og andre enheder, som ikke direkte understøtter VPN-apps.

:::note

Denne mulighed er kun tilgængelig med et AdGuard VPN-abonnement og en router, hvis indstillinger understøtter IPsec for _VPN-klient_ (**ikke** _VPN-server_). If IPsec is not listed in the _VPN CLient_ settings, you can try setting up [AdGuard VPN for Linux](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router). This solution uses [TrustTunnel](https://trusttunnel.org/) — an open-source protocol developed by AdGuard VPN — and is compatible with Keenetic, OpenWRT, and Asuswrt-Merlin routers.

:::

## How to set up AdGuard VPN on your router

1. In your [AdGuard account](https://auth.adguardaccount.com/login.html), select AdGuard VPN.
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
