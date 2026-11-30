---
title: Login, connection, and update
sidebar_position: 3
---

## Log in and log out

To log in or create an account, type:

    adguardvpn-cli login

当出现菜单提示时：

    b - 在浏览器中打开链接
    s - 加速检查
    x - 取消

选择 `b` 在默认浏览器中打开身份验证页面。输入您的电子邮件地址。登录后，您将在终端中看到 "成功登录\*"信息。

您可以在 [AdGuard 账户设置](https://adguardaccount.com/account/settings) 中设置首选登录方法（密码或一次性代码）和双因素验证。

:::note
You can also create an AdGuard account on our [website](https://auth.adguardaccount.com/login.html) and then log in to AdGuard VPN for Linux using your credentials.
:::

To log out of AdGuard VPN, type:

    adguardvpn-cli logout

## Connect to VPN

For quick connection, type:

    adguardvpn-cli connect

AdGuard VPN will connect to the fastest available or the last used location.

To view available locations, type:

    adguardvpn-cli list-locations

To connect to a specific location, type:

```shell
adguardvpn-cli connect -l <location>
```

Replace `<location>` with the city, country, or ISO code of the location you want to connect to.

If required, enter your admin password.

## Check for updates

To check for updates, type:

    adguardvpn-cli check-update

## Check your subscription info

To check your current subscription information and status, type:

    adguardvpn-cli license

You will see your email and subscription type. Paid users will also see the expiration date of their subscription.

## Related articles

- [Installation and removal](/adguard-vpn-for-linux/installation-and-setup/installation/)
- [How to subscribe](/general/subscription/)
