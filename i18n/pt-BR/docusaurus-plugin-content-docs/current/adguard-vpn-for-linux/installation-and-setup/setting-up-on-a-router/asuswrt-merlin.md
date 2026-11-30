---
title: Como configurar o AdGuard VPN para Linux em um roteador Asuswrt-Merlin
sidebar_position: 4
---

:::info Requisitos do sistema

1. São necessários ao menos 22 MB de espaço livre no armazenamento do seu roteador ou USB externo para o AdGuard VPN CLI, depois de instalar os pacotes obrigatórios.
2. **Firmware Asuswrt-Merlin**: Verifique se o roteador está executando o firmware Asuswrt-Merlin.
3. **Unidade USB**: Uma unidade USB formatada em um sistema de arquivos nativo do Linux (ext2, ext3 ou ext4). Veremos como formatar o disco neste guia.

:::

## 1. Determine o endereço IP do seu roteador

A maioria dos roteadores usa o endereço IP padrão `192.168.1.1` ou `192.168.0.1`. Se o endereço IP foi modificado ou se você não sabe qual é, verifique as configurações de IP em um dispositivo conectado à mesma rede.

### No Windows

1. Abra o prompt de comando:

    ```bash
    ipconfig
    ```

2. Procure por _Gateway Padrão_ em sua conexão de rede ativa. Este é o endereço IP do seu roteador.

### No Mac/Linux

1. No Linux, abra o Terminal e execute o comando:

    ```bash
    ip route | grep default
    ```

    Para Mac, use este outro:

    ```bash
    route -n get default
    ```

2. Procure a entrada _padrão_. O endereço IP exibido é o do seu roteador.

<!-- comment -->

## 2. Certifique-se de que o SSH e os scripts personalizados JFFS estejam ativados no roteador

Primeiro, certifique-se de que o acesso SSH esteja ativado no seu roteador. Normalmente, essa configuração é encontrada na interface web do roteador. Os scripts personalizados JFFS serão usados para definir as regras de roteamento.

1. Faça login na interface web. Normalmente, você acessa isso pelo navegador em [`http://192.168.1.1`](http://192.168.1.1/). Caso contrário, substitua [`192.168.1.1`] (http://192.168.1.1/) pelo endereço IP do roteador.

2. Role para baixo até _Configurações avançadas_, _Administração_ → _Sistema_.

3. Desça até _Serviço_, clique em _Habilitar SSH_ → _LAN_.

4. Selecione _22_ em _Porta_ e _Sim_ em\* Permitir Login com Senha\*.

5. Suba até _Partição JFFS2 Persistente_ e ative _Scripts e configurações personalizadas JFFS_.

6. Clique em _Aplicar_ na parte inferior da página.

<!-- comment -->

## 3. Conecte-se ao roteador usando um cliente SSH

Será necessário um cliente SSH. A maioria dos sistemas Linux e macOS vem com um cliente SSH pré-instalado. No Windows, você pode usar o PowerShell, o cliente SSH integrado no Windows 10/11 ou um aplicativo de terceiros, como o PuTTY.

### Cliente SSH integrado (Linux, macOS e Windows 10/11)

1. Abra o Terminal ou o PowerShell.
2. Execute o comando SSH:

    ```bash
    ssh admin@192.168.1.1
    ```

    Substitua `192.168.1.1` pelo endereço IP do roteador e `admin` pelo seu nome de usuário de administrador.

3. Caso seja a primeira vez que você se conecta ao roteador por SSH, uma mensagem parecida com esta será exibida:

    ```text
    A autenticidade do host '192.168.1.1 (192.168.1.1)' não pode ser estabelecida.
    A impressão digital da chave ECDSA é SHA256:...
    Tem certeza de que deseja continuar a conexão (sim/não/[fingerprint])?
    ```

    Digite `yes` e pressione Enter.

4. Insira a senha do roteador quando for solicitado. O nome de usuário e a senha de login SSH são os mesmos das credenciais de administrador.

<!-- comment -->

### PuTTY (Windows anterior ao 10)

1. Baixe e instale o PuTTY do [site oficial](https://www.putty.org/).
2. Abra o PuTTY.
3. No campo _Host Name (or IP address)_, digite o endereço IP do roteador (por exemplo, `192.168.1.1`).
4. Certifique-se de que o _Connection type_ esteja definido como SSH.
5. Clique em _Abrir_.
6. Assim que a janela do Terminal for aberta, insira as credenciais do roteador. O usuário e a senha do SSH são iguais às credenciais de administrador.

<!-- comment -->

## 4. Instale o Entware usando SSH

Uma vez conectado ao seu cliente SSH, você poderá usar diversos comandos para interagir com o sistema operacional baseado em Linux do seu roteador. Para continuar, instale o Gerenciador de Pacotes OPKG Entware. Com ele, você pode instalar pacotes de software de terceiros para ampliar as funcionalidades do roteador. Se ele já estiver instalado, avance para a próxima etapa.

Atenção: Não é possível usar o Optware (alternativa desatualizada) e o Entware ao mesmo tempo.

O DownloadMaster da Asus usa o Optware como base e, por isso, não funciona com o Entware. Será necessário desinstalar o DownloadMaster e procurar as alternativas oferecidas pelo Entware.

Após a desinstalação, certifique-se de que o diretório `asusware.arm` ou `asusware.*` na partição de disco montada seja excluído. Caso contrário, o Entware não funcionará corretamente. Depois de desinstalar o DownloadMaster, verifique se o roteador foi reinicializado.

Será necessário conectar um disco USB formatado em um sistema de arquivos nativo do Linux (ext2, ext3 ou ext4). Para formatar um disco, utilize o amtm. Conecte um disco USB ao seu roteador e, em seguida, execute o amtm com:

```bash
amtm
```

Utilize esta opção para formatar um disco e montá-lo no roteador:

```bash
fd
```

Execute o processo de formatação e selecione as opções recomendadas. Todos os arquivos do disco USB serão excluídos. Para que esta configuração funcione, o disco USB deve permanecer sempre conectado.

Após montar seu USB, o roteador irá reiniciar. Para iniciar o processo de instalação, primeiro reconecte-se ao roteador por SSH.

Em seguida, inicie o aplicativo amtm digitando o seguinte comando:

```bash
amtm
```

O menu exibirá a opção `ep` para iniciar a instalação do Entware.

Se você estiver usando uma versão de firmware anterior à 384.15 (ou 384.13_4 para os modelos RT-AC87U e RT-AC3200), inicie a instalação executando o seguinte comando:

```bash
entware-setup.sh
```

Se o script entware-setup.sh não for encontrado, baixe e execute o script a seguir para instalar o Entware:

```bash
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```

Saia do amtm pressionando `e`.

## 5. Instalar o AdGuard VPN CLI

Atualize as listas de pacotes:

```bash
opkg update
```

Instale os pacotes necessários:

```bash
opkg install curl ca-certificates
```

Vá para a pasta /opt executando `cd /opt` e execute o script de instalação da CLI do AdGuardVPN:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

Quando for perguntado "Deseja vincular o binário a `/usr/local/bin?`", responda `y` Se a vinculação do binário falhar, execute o seguinte comando:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

Importe o certificado SSL e o módulo tun e defina uma pasta alternativa para o diretório do usuário. Por padrão, ele será armazenado em /tmp e você perderá suas configurações após reiniciar. Execute este comando antes de iniciar uma nova sessão.

```bash
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
modprobe tun
```

## 6 Configurar o AdGuard VPN CLI

1. Faça login na sua conta

    Para usar o AdGuard VPN para Linux, você precisa ter uma conta AdGuard.

    You can sign up on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    Para se cadastrar ou fazer login, digite:

    ```jsx
    adguardvpn-cli login
    ```

2. Conectar à VPN

    Selecione a localização do servidor VPN que melhor atenda às suas necessidades.

    Em geral, quanto mais próximo o servidor, mais rápida a conexão.

    Para ver as localizações disponíveis, digite:

    ```jsx
    adguardvpn-cli list-locations
    ```

    Para se conectar a uma localização específica, digite:

    ```jsx
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Substitua LOCATION_NAME pela cidade, país ou código ISO da localização ao qual você deseja se conectar.

    Para conexão rápida, digite:

    ```jsx
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the fastest location available and remember it for future quick connections.

    Responda 'yes' quando for perguntado "Você gostaria de definir rotas padrão no modo TUN?"

    O AdGuard VPN CLI criará uma interface tun0 para o tunelamento VPN.

3. Ajuste suas configurações

    Acesse a lista completa de comandos do AdGuard VPN e personalize o cliente VPN conforme suas necessidades.

    Para ver todos os comandos, digite:

    ```jsx
    adguardvpn-cli --help-all
    ```

<!-- comment -->

## 7. Configure suas regras de firewall e a inicialização automática do AdGuard VPN

Esta etapa configura as regras de firewall em um roteador Asuswrt-Merlin para rotear o tráfego através do AdGuard VPN.

1. Crie um novo script executando o seguinte comando:

    ```bash
    cat << 'EOF' > /jffs/scripts/wan-event
    #!/bin/sh

    if [ "$2" = "connected" ]; then
        export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
        export HOME=/opt/home/admin
        modprobe tun
        /opt/adguardvpn_cli/adguardvpn-cli connect &
        for ipt in iptables ip6tables; do
            $ipt -D FORWARD -j ADGUARD_FORWARD || true
            $ipt -F ADGUARD_FORWARD || true
            $ipt -X ADGUARD_FORWARD || true
            $ipt -N ADGUARD_FORWARD
            $ipt -I FORWARD -j ADGUARD_FORWARD
            $ipt -A ADGUARD_FORWARD -i br0 -o tun0 -j ACCEPT
        done
        exit 0
    fi
    EOF
    ```

    E faça com que ele seja executável:

    ```bash
    chmod a+rx /jffs/scripts/wan-event
    ```

    Se você tiver mais interfaces brX, certifique-se de incluí-las no script também para rotear o tráfego delas. Ou então, defina uma regra de roteamento diferente para essas interfaces.

    Esse script vai assegurar que todo o tráfego seja roteado através do túnel da VPN. Após a reinicialização ou a reconexão à Internet, o AdGuard VPN se conectará automaticamente ao seu último local usado.

2. Reinicie o seu roteador para concluir a configuração.

    Parabéns! Agora seu roteador está protegido com o AdGuard VPN.

    Se você quiser se conectar novamente ao seu roteador via SSH para enviar comandos ao AdGuard VPN, execute o seguinte comando primeiro:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    modprobe tun
    ```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
