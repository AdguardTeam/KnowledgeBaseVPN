---
title: How to set up AdGuard VPN for Linux on an OpenWRT router
sidebar_position: 3
---

:::info Requisitos do sistema

AdGuard VPN for Linux, also known as AdGuard VPN CLI, requires at least 22 MB of free storage space on your router’s built-in memory or external USB after installing necessary packages.

:::

## 1. Certifique-se de que o SSH esteja ativado em seu roteador

This setting is usually found in the router’s web interface.

For OpenWrt:

1. Log into the web interface. Typically, this is accessible via a web browser at [`http://192.168.1.1`](http://192.168.1.1/).

2. Navigate to _System_ → _Administration_.

3. Make sure that _SSH Access_ is enabled.

By default, OpenWrt allows SSH access to the router.

## 2. Determine o endereço IP do seu roteador

A maioria dos roteadores usa o endereço IP padrão `192.168.1.1` ou `192.168.0.1`. Se o endereço IP foi modificado ou se você não sabe qual é, verifique as configurações de IP em um dispositivo conectado à mesma rede.

### No Windows

1. Open command prompt:

    ```text
    ipconfig
    ```

2. Procure por _Gateway Padrão_ em sua conexão de rede ativa. Este é o endereço IP do seu roteador.

### No macOS e Linux

1. Open Terminal and run this on Linux:

    ```text
    ip route | grep default
    ```

    Ou use este comando no Mac:

    ```text
    route -n get default
    ```

2. Procure pela entrada "default". O endereço IP exibido é o do seu roteador.

<!-- comment -->

## 3. Conecte-se ao roteador usando um cliente SSH

A maioria dos sistemas Linux e macOS vem com um cliente SSH pré-instalado. No Windows, você pode utilizar o PowerShell, o cliente SSH nativo do Windows 10/11 ou um programa de terceiros como o PuTTY.

### Cliente SSH integrado (Linux, macOS e Windows 10/11)

1. Abra o Terminal ou o PowerShell.

2. Execute o comando SSH:

    ```text
    ssh root@192.168.1.1
    ```

    Substitua `192.168.1.1` pelo endereço IP do seu roteador.

3. Caso seja a primeira vez que você se conecta ao roteador por SSH, uma mensagem parecida com esta será exibida:

    ```text
    Não foi possível estabelecer a autenticidade do host '192.168.1.1 (192.168.1.1)'.
    A impressão digital da chave ECDSA é SHA256: ...
    Tem certeza de que continuar a conexão (yes/no/[fingerprint])?
    ```

    Digite `Yes` e pressione Enter.

4. Insira a senha do roteador quando for solicitado. A senha padrão do OpenWrt geralmente é em branco (basta pressionar Enter), mas o ideal é que você tenha configurado uma senha durante a instalação inicial.

<!-- comment -->

### PuTTY (Windows)

1. Baixe e instale o PuTTY do [site oficial](https://www.putty.org/).

2. Abra o PuTTY.

3. No campo _Host Name (or IP address)_, insira o endereço IP do seu roteador (ex.: `192.168.1.1`)

4. Certifique-se de que o _Connection type_ esteja definido como SSH.

5. Clique em _Abrir_.

6. Quando a janela do Terminal abrir, faça login. The default username is `root` and the default password is typically empty (just press Enter), but you should have set a password during the initial setup.

<!-- comment -->

## 4. Comandos básicos de SSH

Uma vez conectado, você terá acesso a diversos comandos para interagir com o sistema operacional Linux embarcado no seu roteador.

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

## 5. Configurar o AdGuard VPN CLI

1. Faça login na sua conta

    Para usar o AdGuard VPN para Linux, você precisa ter uma conta AdGuard.

    You can sign up or log in on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    To sign up or log in, type:

    ```jsx
    adguardvpn-cli login
    ```

    Note: If failed to link the binary to `/usr/local/bin`, use full file path to run all commands. For example, `/opt/adguardvpn_cli/adguardvpn-cli login`

2. Conectar à VPN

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

3. Ajuste suas configurações

    Acesse a lista completa de comandos do AdGuard VPN e personalize o cliente VPN conforme suas necessidades.

    Para ver todos os comandos, digite:

    ```jsx
    adguardvpn-cli --help-all
    ```

    AdGuard VPN CLI will create a tun0 interface for VPN tunneling.

<!-- comment -->

## 6. Configurar regras de firewall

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
