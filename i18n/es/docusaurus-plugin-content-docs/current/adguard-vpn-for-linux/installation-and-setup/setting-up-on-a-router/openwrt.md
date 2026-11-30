---
title: Cómo configurar AdGuard VPN para Linux en un router OpenWRT
sidebar_position: 3
---

:::info Requisitos del sistema

AdGuard VPN para Linux, también conocido como AdGuard VPN CLI, requiere 22 MB de espacio de almacenamiento libre en la memoria incorporada en el router o USB externo después de que se instalen otros paquetes necesarios.

:::

## 1. Asegúrate de que SSH esté habilitado en tu router

Esta configuración se encuentra usualmente en la interfaz web del router.

Para OpenWrt:

1. Inicia sesión en la interfaz web. Generalmente puedes acceder a esto a través de un navegador en [`http://192.168.1.1`](http://192.168.1.1/).

2. Ve a _Sistema_ → _Administración_.

3. Asegúrate de que el _Acceso SSH_ esté habilitado.

Por defecto, OpenWrt permite el acceso SSH al router.

## 2. Determina la dirección IP de tu router

La dirección IP predeterminada para la mayoría de los routers es `192.168.1.1` o `192.168.0.1`. Si has cambiado la dirección IP o no estás seguro, puedes encontrarla verificando la configuración IP en un dispositivo conectado.

### En Windows

1. Abre el Símbolo del Sistema:

    ```text
    ipconfig
    ```

2. Busca la _Puerta de enlace predeterminada_ en tu conexión de red activa. Esta es la dirección IP de tu router.

### En macOS y Linux

1. Abre la terminal y ejecuta este comando para Linux:

    ```text
    ip route | grep default
    ```

    O este en Mac:

    ```text
    route -n get default
    ```

2. Busca la entrada _default_. La dirección IP que está junto a ella es la dirección IP de tu router.

<!-- comment -->

## 3. Usa un cliente SSH para conectarte al router

La mayoría de los sistemas Linux y macOS vienen con un cliente SSH preinstalado. Para Windows, puedes usar PowerShell, el cliente SSH integrado en Windows 10/11, o una aplicación de terceros como PuTTY.

### Cliente SSH integrado (Linux, macOS y Windows 10/11)

1. Abre Terminal o PowerShell.

2. Ejecuta el comando SSH:

    ```text
    ssh admin@192.168.1.1
    ```

    Sustituye `192.168.1.1` por la dirección IP de tu router.

3. Si es la primera vez que te conectas al router vía SSH, verás un mensaje como:

    ```text
    La autenticidad del host '192.168.1.1 (192.168.1.1)' no se puede establecer.
    La huella digital de la clave ECDSA es SHA256:...
    ¿Estás seguro de que deseas continuar? conectándote
    (si/no/[fingerprint])
    ```

    Escribe `Sí` y presiona Ingresar.

4. Introduzca la contraseña del router cuando se le solicite. La contraseña por defecto para OpenWrt suele estar vacía (basta con pulsar Intro), pero deberías haber establecido una contraseña durante la configuración inicial.

<!-- comment -->

### PuTTY (Windows)

1. Descarga e instala PuTTY desde [el sitio web oficial](https://www.putty.org/).

2. Abre PuTTY.

3. En el campo _Nombre de host (o dirección IP)_, introduce la dirección IP de tu router (por ejemplo, `192.168.1.1`).

4. Asegúrate de que el _Tipo de conexión_ esté configurado en SSH.

5. Haz clic en Abrir\*.

6. Cuando se abra la ventana del Terminal, inicia sesión. The default username is `root` and the default password is typically empty (just press Enter), but you should have set a password during the initial setup.

<!-- comment -->

## 4. Basic SSH commands

Once logged in, you can use various commands to interact with your router’s Linux-based operating system.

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

## 5. Set up AdGuard VPN CLI

1. Log in to your account

    To use AdGuard VPN for Linux, you need an AdGuard account.

    You can sign up or log in on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    To sign up or log in, type:

    ```jsx
    adguardvpn-cli login
    ```

    Note: If failed to link the binary to `/usr/local/bin`, use full file path to run all commands. For example, `/opt/adguardvpn_cli/adguardvpn-cli login`

2. Connect to VPN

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

3. Adjust your settings

    Get a list of all available AdGuard VPN commands and customize the VPN client to your needs.

    To view all commands, type:

    ```jsx
    adguardvpn-cli --help-all
    ```

    AdGuard VPN CLI will create a tun0 interface for VPN tunneling.

<!-- comment -->

## 6. Set up firewall rules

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
