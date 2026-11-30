---
title: Come impostare AdGuard VPN per Linux su un router OpenWRT
sidebar_position: 3
---

:::info Requisiti di sistema

AdGuard VPN per Linux, conosciuta anche come AdGuard VPN CLI, richiede almeno 22MB di spazio di archiviazione libero nella memoria integrata del router o una chiavetta USB esterna dopo l'installazione dei pacchetti necessari.

:::

## 1. Assicurati che SSH sia abilitato nel tuo router

Questa impostazione di solito si trova sull'interfaccia web del router.

Per OpenWRT:

1. Accedi all'interfaccia web. Di solito, questa è accessibile via web browser all'indirizzo  ['http://192.168.1.1'](http://192.168.1.1/).

2. Vai su _Sistema_→ _Amministrazione_.

3. Assicurati che _Accesso SSH_ sia abilitato.

Di default, OpenWRT consente l'accesso SSH al router.

## 2. Determinare l'indirizzo IP del tuo router

L'indirizzo IP di default per la maggior parte dei router è '192.168.1.1' oppure '192.168.0.1'. Se hai cambiato l'indirizzo IP o non sei sicuro, puoi trovarlo controllando la configurazione IP di un dispositivo connesso.

### Su Windows

1. Apri prompt dei comandi:

    ```text
    ipconfig
    ```

2. Cerca la voce _Default Gateway_ sotto la tua connessione di rete attiva. Questo è l'indirizzo IP del tuo router.

### Su macOS e Linux

1. Apri il Terminale ed digita questo su Linux:

    ```text
    ip route | grep default
    ```

    O questo su Mac:

    ```text
    route -n get default
    ```

2. Cerca la voce _Default_. L'indirizzo IP che vedi è l'indirizzo IP del tuo router.

<!-- comment -->

## 3. Usa un client SSH per connetterti al router

La maggior parte dei sistemi Linux e macOS vengono forniti con un client SSH pre-installato. Su Windows, puoi usare PowerShell, il client SSH integrato in Windows 10/11, o un'applicazione di terze parti come PuTTY.

### Client SSH integrato (Linux, macOS, Windows 10/11)

1. Apri il Terminale o PowerShell.

2. Esegui il comando SSH:

    ```text
    ssh root@192.168.1.1
    ```

    Sostituisci '192.168.1.1' con l'indirizzo IP del tuo router.

3. Se è la prima volta che ti connetti al router via SSH, vedrai un messaggio simile al seguente:

    ```text
    Non è stato possibile stabilire l'autenticità dell'host '192.168.1.1 (192.168.1.1)'. La ECDSA key fingerprint è SHA256: ...
    Sei sicuro di voler continuare a connetterti? (Si/No/[Fingerprint])
    ```

    Digita 'Si' e premi Invio.

4. Inserisci la password del tuo router quando richiesto. La password di default per OpenWRT di solito è vuota (basta premere Invio), ma avresti dovuto impostare una password durante la configurazione iniziale.

<!-- comment -->

### PuTTY (Windows)

1. Scarica e installa PuTTY dal [sito ufficiale](https://www.putty.org/).

2. Apri PuTTY.

3. Nel campo _Host Name (or IP address)_, inserisci l'indirizzo IP del tuo router (Per esempio, '192.168.1.1').

4. Assicurati che _Connection type_ è impostati su SSH.

5. Premi _Open_.

6. Quando si apre il terminale, accedi. The default username is `root` and the default password is typically empty (just press Enter), but you should have set a password during the initial setup.

<!-- comment -->

## 4. Comandi SSH di base

Una volta effettuato l'accesso, puoi usare vari comandi per interagire con il sistema operativo basato su Linux del tuo router.

:::note

OpenWrt 25.12 and later use the `apk` package manager, while OpenWrt 24.10 and earlier use `opkg`. To check your OpenWrt version, run `cat /etc/openwrt_release`.

:::

### OpenWrt 25.12 and later

Update package lists:

```text
apk update
```

Install required packages:

```text
apk add curl kmod-tun ca-certificates
```

### OpenWrt 24.10 and earlier

Update package lists:

```text
opkg update
```

Install required packages:

```text
opkg install curl kmod-tun ca-certificates
```

Run the AdGuard VPN CLI installation script:

```text
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

## 5. Impostare AdGuard VPN CLI

1. Accedi al tuo account

    Per utilizzare AdGuard VPN per Linux, ti serve un account AdGuard.

    You can sign up or log in on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    To sign up or log in, type:

    ```jsx
    adguardvpn-cli login
    ```

    Note: If failed to link the binary to `/usr/local/bin`, use full file path to run all commands. For example, `/opt/adguardvpn_cli/adguardvpn-cli login`

2. Connessione alla VPN

    Seleziona la posizione del server VPN più adatta alle tue esigenze.

    In generale, il server più vicino a te, è quello con la connessione più veloce.

    Per vedere tutte le posizioni disponibili, scrivi:

    ```jsx
    adguardvpn-cli list-locations
    ```

    Per connetterti ad una posizione specifica, scrivi:

    ```jsx
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Replace LOCATION_NAME with the city, country, or ISO code of the location you want to connect to.

    Per la connessione veloce, scrivere:

    ```jsx
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the fastest location available and remember it for future quick connections.

3. Regolare le impostazioni

    Ottieni una lista di tutti i comandi disponibili per AdGuard VPN e personalizza il client VPN alle tue necessità.

    Per vedere tutti i comandi, scrivi:

    ```jsx
    adguardvpn-cli --help-all
    ```

    AdGuard VPN CLI will create a tun0 interface for VPN tunneling.

<!-- comment -->

## 6. Creare regole di firewall

You can do it in the web interface or in the command line. Steps below describe setup via SSH command line.

1. Add a new unmanaged interface via SSH

    ```shell
    ssh root@router_ip
    uci set network.tun0='interface'
    uci set network.tun0.proto='none'
    uci set network.tun0.device='tun0'
    uci commit network
    /etc/init.d/network reload
    ```

2. Add tun0 to WAN zone

    For traffic to go through VPN, add tun0 to WAN zone.
    The WAN interface which connects to the Internet will typically be in a zone named `wan` or something similar. Check your router’s configuration files or firewall settings to find out which zone is associated with the WAN interface.

    To do so, list the existing firewall zones:

    ```shell
    uci show firewall
    ```

    This will show a config file with all zones listed. Look for a section like `firewall.@zone[1]` or similar where `option name 'wan'` is defined. The number `[1]` could be different depending on your configuration.

    Run this SSH command, replace `zone[1]` with correct `wan` zone identified before:

    ```shell
    uci show firewall | grep "=zone"
    uci add_list firewall.@zone[1].network='tun0'
    uci commit firewall
    /etc/init.d/firewall reload
    ```

    If you want to disable all traffic that is not protected by VPN, run the following command. This way you won’t have an Internet connection at all if VPN disconnects. If you choose not to do this step, your real IP will be exposed if the VPN disconnects.

    ```shell
    uci del_list firewall.@zone[1].network='wan'
    uci del_list firewall.@zone[1].network='wan6'
    uci commit firewall
    /etc/init.d/firewall reload
    ```

    If you’ve changed your mind and want to allow direct traffic, run the following command:

    ```shell
    uci add_list firewall.@zone[1].network='wan'
    uci add_list firewall.@zone[1].network='wan6'
    uci commit firewall
    /etc/init.d/firewall reload
    ```

<!-- comment -->

## 7.  Set up automatic launch for AdGuard VPN CLI

To automatically launch AdGuard VPN CLI after rebooting the router, create a file at `…/etc/init.d/adguardvpn`.

Paste this into the file:

```text
#!/bin/sh /etc/rc.common
# Example script
# Copyright (C) 2007 OpenWrt.org
START=99
STOP=99
HOME=/root
start() {
        /opt/adguardvpn_cli/adguardvpn-cli connect
}

stop() {
        /opt/adguardvpn_cli/adguardvpn-cli disconnect

}
```

Run this to grant access to and enable auto-launch:

```jsc
 chmod +x /etc/init.d/adguardvpn
 /etc/init.d/adguardvpn enable
```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
