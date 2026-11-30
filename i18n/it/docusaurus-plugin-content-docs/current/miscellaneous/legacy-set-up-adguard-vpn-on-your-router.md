---
title: How to set up AdGuard VPN on your router
sidebar_position: 7
unlisted: true
slug: /general/set-up-adguard-vpn-on-your-router
---

Impostare AdGuard VPN sul tuo router consente di proteggere tutti i dispositivi connessi alla tua rete. Questo include TV intelligenti, lettori multimediali, console di gioco e altri apparecchi che non supportano direttamente le app VPN.

:::note

Quest'opzione è disponibile soltanto se hai un abbonamento ad AdGuard VPN e il tuo router supporta IPsec nelle impostazioni del _Client VPN_ (**NON** _Server VPN_). If IPsec is not listed in the _VPN CLient_ settings, you can try setting up [AdGuard VPN for Linux](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router). Questa soluzione utilizza [TrustTunnel](https://trusttunnel.org/) — un protocollo open source sviluppato da AdGuard VPN — ed è compatibile con router Keenetic, OpenWRT e Asuswrt-Merlin.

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
6. Seleziona il client IPsec (può essere chiamato IKEv2 − non L2TP/IPsec − per alcuni marchi di router).
7. Enter the credentials you created in step 3.

    ![Enter the credentials \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/vpn_connection.jpg)

8. Connect devices to your router.

:::note

You’ll need to update your router settings if you want to change the VPN server location.

:::

## Router noti per essere incompatibili con AdGuard VPN

- **ASUS**
    - Ha solo IPsec nelle impostazioni del _server VPN_, e non nelle corrette impostazioni del _VPN Fusion_/_client VPN_
