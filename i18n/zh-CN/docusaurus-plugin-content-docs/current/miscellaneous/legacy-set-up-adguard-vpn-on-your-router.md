---
title: How to set up AdGuard VPN on your router
sidebar_position: 7
unlisted: true
slug: /general/set-up-adguard-vpn-on-your-router
---

在您的路由器上设置 AdGuard VPN，可以保护连接到您网络的所有设备。这包括智能电视、多媒体播放器、游戏主机和其他不直接支持VPN应用程序的小工具。

:::note

此选项仅在您拥有 AdGuard VPN 订阅，并且您的路由器&#x5728;_&#x56;PN 客户端_（**不是** _VPN 服务器_）设置中支持 IPsec 时才可用。 If IPsec is not listed in the _VPN CLient_ settings, you can try setting up [AdGuard VPN for Linux](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router). 此方案基于 [TrustTunnel](https://trusttunnel.org/)，是一款由 AdGuard VPN 开发的开源协议，兼容 Keenetic、OpenWRT 及 Asuswrt-Merlin 路由器。

:::

## How to set up AdGuard VPN on your router

1. In your [AdGuard account](https://auth.adguardaccount.com/login.html), select AdGuard VPN.
2. Under _Devices_, click _Add router_.

    ![添加路由器 \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/2_year.jpg)

3. Select the desired VPN server location and generate credentials.

    ![生成凭据 \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/configure_router.png)

    :::note

    The next steps may vary depending on your router. We have used the Keenetic router as an example.

    :::

4. In your admin page, go to the router settings.
5. Enable _VPN Client_ and click _Add VPN server_.
6. 选择 IPsec-client（对于某些路由器品牌，它可能被称为 IKEv2；而不是 L2TP/IPsec）。
7. Enter the credentials you created in step 3.

    ![输入凭证 \*mobile_border](https://cdn.adguardvpn.com/content/kb/vpn/general/vpn_connection.jpg)

8. Connect devices to your router.

:::note

You’ll need to update your router settings if you want to change the VPN server location.

:::

## 已知与 AdGuard VPN 不兼容的路由器

- **Asus**
    - 只在 _VPN 服务器_ 设置中有 IPsec，而没有在正确的 _VPN Fusion_/_VPN 客户端_ 设置中设置 IPsec。
