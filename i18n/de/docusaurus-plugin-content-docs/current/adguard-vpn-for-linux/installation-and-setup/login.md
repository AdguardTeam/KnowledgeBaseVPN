---
title: Login, connection, and update
sidebar_position: 3
---

## Log in and log out

To log in or create an account, type:

    adguardvpn-cli login

Wenn das Menü angezeigt wird:

    b – Link im Browser öffnen
    s – Geschwindigkeit prüfen
    x – Abbrechen

Wählen Sie „b“, um die Authentifizierungsseite in Ihrem Standardbrowser zu öffnen. Geben Sie Ihre E-Mail-Adresse ein. Sobald Sie angemeldet sind, wird im Terminal die Meldung _Anmeldung erfolgreich_ angezeigt.

Sie können Ihre bevorzugte Anmeldemethode (Passwort oder Einmalcode) und die Zwei-Faktor-Authentifizierung in Ihrem [AdGuard-Konto](https://adguardaccount.com/account/settings) einrichten.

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
