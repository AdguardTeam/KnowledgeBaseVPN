---
title: How to set up AdGuard VPN for Linux on an OpenWRT router
sidebar_position: 3
---

:::info Systemkrav

AdGuard VPN for Linux, also known as AdGuard VPN CLI, requires at least 22 MB of free storage space on your router’s built-in memory or external USB after installing necessary packages.

:::

## 1. Make sure that SSH is enabled on your router

This setting is usually found in the router’s web interface.

For OpenWrt:

1. Log into the web interface. Typically, this is accessible via a web browser at [`http://192.168.1.1`](http://192.168.1.1/).

2. Navigate to _System_ → _Administration_.

3. Make sure that _SSH Access_ is enabled.

By default, OpenWrt allows SSH access to the router.

## 2. Determine your router’s IP address

The default IP address for most routers is `192.168.1.1` or `192.168.0.1`. If you’ve changed the IP address or if you’re unsure, you can find it by checking the IP configuration on a connected device.

### On Windows

1. Open command prompt:

    ```text
    ipconfig
    ```

2. Look for the _Default Gateway_ under your active network connection. This is your router’s IP address.

### On macOS and Linux

1. Open Terminal and run this on Linux:

    ```text
    ip route | grep default
    ```

    Or this on Mac:

    ```text
    route -n get default
    ```

2. Look for the _default_ entry. The IP address next to it is your router’s IP address.

<!-- comment -->

## 3. Brug en SSH-klient til at oprette forbindelse til routeren

De fleste Linux- og macOS-systemer leveres med en præinstalleret SSH-klient. I Windows kan man bruge PowerShell, den indbyggede SSH-klient i Windows 10/11 eller en tredjepartsapplikation såsom PuTTY.

### Indbygget SSH-klient (Linux, macOS og Windows 10/11)

1. Åbn Terminal eller PowerShell.

2. Eksekvér SSH-kommandoen:

    ```text
    ssh root@192.168.1.1
    ```

    Erstat `192.168.1.1` med routerens IP-adresse.

3. Er første gang, der oprettes forbindelse til routeren via SSH, vises en meddelelse i stil med denne:

    ```text
    Ægtheden af værten '192.168.1.1 (192.168.1.1)' kan ikke fastslås.
    ECDSA-nøglefingeraftryk er SHA256: ...
    Sikker på, at der fortsat skal oprettes forbindelse? (Ja/Nej/[Fingeraftryk])
    ```

    Skriv `Ja`, og tryk på Retur.

4. Angiv på anmodning routerens adgangskode. Standardadgangskoden til OpenWrt er typisk tom (tryk blot på Retur), men man bør have angivet en adgangskode under den indledende opsætning.

<!-- comment -->

### PuTTY (Windows)

1. Download og installér PuTTY fra [det officielle websted](https://www.putty.org/).

2. Åbn PuTTY.

3. Angiv i feltet _Værtsnavn (eller IP-adresse)_ routerens IP-adresse (f.eks. `192.168.1.1`).

4. Sørg for, at _Forbindelsestype_ er sat til SSH.

5. Klik på _Åbn_.

6. Når terminalvinduet åbnes, log ind. The default username is `root` and the default password is typically empty (just press Enter), but you should have set a password during the initial setup.

<!-- comment -->

## 4. Basis SSH-kommandoer

Efter indlogning kan forskellige kommandoer bruges til interaktion med routerens Linux-baserede operativsystem.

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

## 5. Opsæt AdGuard VPN CLI

1. Log ind på kontoen

    Brug af AdGuard VPN til Linux kræver en AdGuard-konto.

    You can sign up or log in on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    To sign up or log in, type:

    ```jsx
    adguardvpn-cli login
    ```

    Note: If failed to link the binary to `/usr/local/bin`, use full file path to run all commands. For example, `/opt/adguardvpn_cli/adguardvpn-cli login`

2. Opret forbindelse til VPN

    Select a VPN server location that best suits your needs.

    In general, the closer the server is to you, the faster the connection.

    To view available locations, type:

    ```jsx
    adguardvpn-cli list-locations
    ```

    To connect to a specific location, type:

    ```jsx
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Replace LOCATION_NAME with the city, country, or ISO code of the location you want to connect to.

    For quick connect, type:

    ```jsx
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the fastest location available and remember it for future quick connections.

3. Justering af indstillingerne

    Hent en liste over alle tilgængelige AdGuard VPN-kommandoer og tilpas VPN-klienten efter behov.

    For at se alle kommandoer, skriv:

    ```jsx
    adguardvpn-cli --help-all
    ```

    AdGuard VPN CLI will create a tun0 interface for VPN tunneling.

<!-- comment -->

## 6. Opsæt firewall-regler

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
