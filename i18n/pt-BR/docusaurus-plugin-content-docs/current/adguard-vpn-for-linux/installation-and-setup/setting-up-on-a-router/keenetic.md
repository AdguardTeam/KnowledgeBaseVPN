---
title: Como configurar o AdGuard VPN para Linux em um roteador Keenetic
sidebar_position: 2
---

:::info Requisitos do sistema

O AdGuard VPN para Linux, também conhecido como AdGuard VPN CLI, requer pelo menos 22 MB de espaço de armazenamento livre na memória interna do roteador ou em um dispositivo USB externo, após a instalação dos outros pacotes necessários.

:::

## 1. Certifique-se de que o SSH esteja ativado em seu roteador

O cliente SSH é usado para enviar comandos ao seu roteador a partir do seu computador.

Para executar o servidor SSH, o componente de sistema _Servidor SSH_ deve estar instalado no Keenetic. Você pode fazer isso na página _Configurações gerais do sistema_, na seção _Opções de componentes_, clicando no botão _Opções de componentes_. Procure por Servidor SSH e instale-o. Isso atualizará o seu sistema operacional Keenetic.

Uma vez que o componente for instalado, o servidor SSH será ligado automaticamente.

Para saber como configurar o servidor SSH com as configurações de segurança ideais, acesse [Wiki da Keenetic](https://help.keenetic.com/hc/en-us/articles/360000387189-SSH-remote-access-to-the-Keenetic-command-line).

## 2. Determine o endereço IP do seu roteador

A maioria dos roteadores usa o endereço IP padrão `192.168.1.1` ou `192.168.0.1`. Se o endereço IP foi modificado ou se você não sabe qual é, verifique as configurações de IP em um dispositivo conectado à mesma rede.

### No Windows

1. Abra o Prompt de Comando:

    ```bash
    ipconfig
    ```

2. Procure por _Gateway Padrão_ em sua conexão de rede ativa. Este é o endereço IP do seu roteador.

### No macOS e Linux

1. No Linux, abra o Terminal e execute este comando:

    ```bash
    ip route | grep default
    ```

    Ou use este comando no Mac:

    ```text
    route -n get default
    ```

2. Procure pela entrada "default". O endereço IP exibido é o do seu roteador.

<!-- comment -->

## 3. Conecte-se ao roteador usando um cliente SSH

Será necessário um cliente SSH. A maioria dos sistemas Linux e macOS vem com um cliente SSH pré-instalado. No Windows, você pode utilizar o PowerShell, o cliente SSH nativo do Windows 10/11 ou um programa de terceiros como o PuTTY.

### Cliente SSH integrado (Linux, macOS e Windows 10/11)

1. Abra o Terminal ou o PowerShell.

2. Execute o comando SSH:

    ```bash
    ssh admin@192.168.1.1
    ```

    Substitua `192.168.1.1` pelo endereço IP do seu roteador.

3. Caso seja a primeira vez que você se conecta ao roteador por SSH, uma mensagem parecida com esta será exibida:

    ```text
    Não foi possível estabelecer a autenticidade do host '192.168.1.1 (192.168.1.1)'.
    A impressão digital da chave ECDSA é SHA256: ...
    Tem certeza de que continuar a conexão (yes/no/[fingerprint])?
    ```

    Digite `yes` e pressione Enter.

4. Insira a senha do roteador quando for solicitado. O usuário padrão é 'root' e a senha padrão é 'keenetic'.

<!-- comment -->

### PuTTY (Windows 8 e versões anteriores)

1. Download and install PuTTY from [the official website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

2. Abra o PuTTY.

3. No campo _Host Name (or IP address)_, insira o endereço IP do seu roteador (ex.: `192.168.1.1`)

4. Certifique-se de que o _Connection type_ esteja definido como SSH.

5. Clique em _Abrir_.

6. Quando a janela do Terminal abrir, faça login. O usuário padrão é 'root' e a senha padrão é 'keenetic'.

Uma vez conectado, você terá acesso a diversos comandos para interagir com o sistema operacional Linux embarcado no seu roteador.

## 4. Instalar o OPKG Entware

Nos modelos Keenetic equipados com uma porta USB (exceto o Keenetic 4G), você pode usar o gerenciador de pacotes OPKG. Com ele, você pode instalar pacotes de software de terceiros para ampliar as funcionalidades do roteador.

A partir da versão 3.7, para alguns modelos Keenetic, é possível instalar o OPKG Entware na partição [UBIFS](https://en.wikipedia.org/wiki/UBIFS) da memória flash NAND do roteador, ou seja, na memória interna do roteador. Siga as etapas abaixo para instalar o sistema de pacotes do repositório Entware em uma unidade USB ou na memória interna do roteador.

### Como instalar o OPKG Entware em uma unidade USB

É possível instalar pacotes OPKG nos modelos Keenetic com portas USB que suportam pendrives. These are: KN-1010/1011, KN-1410, KN-1710/1711, KN-1810, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710.

Para obter instruções detalhadas, acesse a [Wiki oficial da Keenetic](https://help.keenetic.com/hc/en-us/articles/360021214160-Installing-the-Entware-repository-package-system-on-a-USB-drive).

### Como instalar o OPKG Entware na memória interna do roteador

Este método é compatível com os seguintes modelos: KN-1010/1011, KN-1810/1811, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710, KN-3810, KN-3610 with the KeeneticOS version 3.7 and later.

Para obter instruções detalhadas, acesse a [Wiki oficial da Keenetic](https://help.keenetic.com/hc/en-us/articles/360021888880-Installing-OPKG-Entware-in-the-router-s-internal-memory).

Caso seu roteador não ofereça suporte à instalação de pacotes na memória interna, siga as instruções de instalação de pacotes em uma unidade USB.

## 5. Instalar o AdGuard VPN CLI

No seu cliente SSH, execute o seguinte código para instalar os pacotes necessários para o AdGuard VPN CLI:

```bash
opkg install curl sudo ca-certificates
```

Go to the `/opt` folder by typing `cd /opt` and run the AdGuard VPN CLI installation script:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

Quando for perguntado "Deseja vincular o binário a `/usr/local/bin?`", responda `n` e execute o seguinte comando:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

## 6. Configurar o AdGuard VPN CLI

1. Faça login na sua conta

    Para usar o AdGuard VPN para Linux, você precisa ter uma conta AdGuard. You can sign up or log in on our [website](https://auth.adguardaccount.com/login.html) or in Terminal.

    Antes de fazer login, vá para o Terminal e certifique-se de que você está na interface shell correta. Se você vir o seguinte texto:

    ```text
    KeeneticOS versão 4.01.C.7.0-1, copyright (c) 2010-2024 Keenetic Ltd.

    ESTE SOFTWARE É REGIDO PELO ACORDO DE LICENÇA DE USUÁRIO FINAL DA KEENETIC LIMITED. AO UTILIZÁ-LO, VOCÊ ACEITA OS SEUS TERMOS E CONDIÇÕES. PARA MAIS INFORMAÇÕES, ACESSE https://keenetic.com/legal
    ```

    Execute este comando para sair para o shell necessário para as próximas etapas:

    ```bash
    exec sh
    ```

    Se você vir o texto a seguir, pode prosseguir com a instalação:

    ```bash
    BusyBox v1.36.1 (2024-08-08 16:11:23 UTC) shell integrado (ash)
    / #
    ```

    For Keenetic routers, import the SSL certificate and set a folder for the user directory. By default, it may be stored in a temporary directory, and you may lose your settings after a reboot. Run the following commands before each new session and before using AdGuard VPN CLI:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    ```

    To sign up or log in, type:

    ```bash
    adguardvpn-cli login
    ```

2. Conectar à VPN

    Select a VPN server location that best suits your needs.

    In general, the closer the server is to you, the faster the connection.

    To view available locations, type:

    ```bash
    adguardvpn-cli list-locations
    ```

    To connect to a specific location, type:

    ```bash
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Replace `LOCATION_NAME` with the city, country, or ISO code of the location you want to connect to.

    For quick connect, type:

    ```bash
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the location with the lowest ping and remember it for future quick connections.

3. Ajuste suas configurações

    Acesse a lista completa de comandos do AdGuard VPN e personalize o cliente VPN conforme suas necessidades.

    Para ver todos os comandos, digite:

    ```bash
    adguardvpn-cli --help-all
    ```

4. Responda 'yes' quando for perguntado "Você gostaria de definir rotas padrão no modo TUN?"

O AdGuard VPN CLI criará uma interface tun0 para o tunelamento VPN.

## 7. Configurar regras de firewall

O objetivo desta etapa é configurar regras de firewall em roteadores Keenetic para rotear o tráfego pelo AdGuard VPN.

1. **Instale o `iptables` executando este comando via SSH:**

    ```bash
    opkg install iptables
    ```

    Esse comando instala o pacote `iptables`, que é uma ferramenta para gerenciar regras de filtragem de pacotes de rede em sistemas Linux.

2. **Crie um novo script shell executando o seguinte comando:**

    ```bash

    cat << 'EOF' > /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    #!/opt/bin/sh
    for ipt in iptables ip6tables; do
        $ipt -D FORWARD -j ADGUARD_FORWARD || true
        $ipt -F ADGUARD_FORWARD || true
        $ipt -X ADGUARD_FORWARD || true
        $ipt -N ADGUARD_FORWARD
        $ipt -I FORWARD -j ADGUARD_FORWARD
        $ipt -A ADGUARD_FORWARD -i br0 -o tun0 -j ACCEPT
    done
    EOF
    ```

    E faça com que ele seja executável:

    ```bash
    chmod +x /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    ```

    Se você tiver mais interfaces brX, certifique-se de incluí-las no script também para rotear o tráfego delas. Ou então, defina uma regra de roteamento diferente para essas interfaces.

Esta ação criará um novo script shell com o nome `001-adguardvpn.sh` no diretório `/opt/etc/ndm/netfilter.d/`, local onde os scripts de rede são geralmente armazenados em roteadores Keenetic.

O script cria uma regra de firewall personalizada para garantir que o tráfego da sua LAN (`br0`) seja roteado através da interface do AdGuard VPN (`tun0`). Primeiro, ele remove quaisquer regras anteriores relacionadas a essa configuração e, depois, define novas regras para direcionar o tráfego corretamente.

## 8. Configurar a inicialização automática para o AdGuard VPN CLI

O script a seguir serve para estabelecer automaticamente uma conexão VPN utilizando o AdGuard VPN no seu roteador Keenetic quando a interface WAN ficar disponível (por exemplo, depois de reiniciar ou reconectar à Internet).

Execute o seguinte comando:

```bash
cat << E0F > /opt/etc/ndm/wan.d/001-adguardvpn.sh
#!/opt/bin/sh
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
/opt/adguardvpn_cli/adguardvpn-cli connect &
exit 0
E0F
```

E faça com que ele seja executável:

```bash
chmod +x /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

O script chamado `001-adguardvpn.sh` será salvo em `/opt/etc/ndm/wan.d/`.

Isso fará com que o AdGuard VPN seja iniciado quando houver conexão com a Internet.

Reinicie o seu roteador para concluir a configuração.

Parabéns! Agora seu roteador está protegido com o AdGuard VPN.

Se você deseja desativar o início automático do AdGuard VPN, é necessário excluir o script que o ativa. Para fazer isso, execute o seguinte comando:

```bash
rm /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
