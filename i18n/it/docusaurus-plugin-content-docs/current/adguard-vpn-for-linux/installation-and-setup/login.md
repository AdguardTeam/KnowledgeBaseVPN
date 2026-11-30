---
title: Accesso, connessione e aggiornamento
sidebar_position: 3
---

## Accedi e disconnettiti

Per accedere o creare un profilo, scrivi:

    adguardvpn-cli login

Quando viene visualizzato il menù:

    b - Apri link nel browser
    s - Controllo velocità
    x - annulla

seleziona 'b' per aprire la pagina di autenticazione nel tuo browser predefinito. Inserisci il tuo indirizzo mail. Quando hai effettuato l'accesso, vedrai all'interno del terminale il messaggio _Accesso effettuato con successo_.

Puoi impostare il tuo metodo preferito di accesso (password o codice monouso) e l'autenticazione a due fattori dal tuo [account AdGuard](https://adguardaccount.com/account/settings).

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
