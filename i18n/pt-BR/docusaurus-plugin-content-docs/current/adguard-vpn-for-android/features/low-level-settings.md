---
title: Low-level settings
sidebar_position: 6
---

## Como acessar as Configurações de baixo nível

:::caution

Alterar as _Configurações de baixo nível_ pode causar problemas no desempenho do AdGuard VPN, interromper a conexão com a Internet ou comprometer sua segurança e privacidade. Você só deve abrir essa seção se souber o que está fazendo ou se tiver sido solicitado a fazê-lo por nossa equipe de suporte.

:::

Para acessar as _Configurações de baixo nível_, abra o aplicativo AdGuard VPN e toque no ícone de engrenagem no canto inferior direito da tela. Em seguida, escolha _Geral_ → _Avançado_ → _Configurações de baixo nível_.

## Configurações de baixo nível

Abaixo, listamos todas as configurações de baixo nível disponíveis no AdGuard VPN para Android e explicamos o que elas fazem. Novamente, alertamos para que não altere essas configurações sem saber o que está fazendo, mesmo que tenha lido este guia. Use isso como um guia rápido para quando você já souber o que está fazendo, mas precisar relembrar alguns detalhes específicos.

### Protocolo AdGuard VPN

AdGuard VPN usa o TrustTunnel — um protocolo VPN moderno e de código aberto desenvolvido por nós, disponível para qualquer pessoa usar, auditar e implementar. [Visite o site](https://trusttunnel.org/) para saber como funciona e por que é diferente dos protocolos VPN tradicionais.

### Include Wi-Fi gateway in VPN routes

If this setting is enabled, the gateway IP addresses will be added to VPN routes when on Wi-Fi.

Se você desativar essa opção, a configuração de rota (intervalos de IP que são filtrados) será alterada. O gateway Wi-Fi da rede à qual o usuário está conectado será excluído e, portanto, não será filtrado.

Essa configuração é ativada por padrão.

### Captura de pacotes (PCAP)

Se essa configuração estiver ativada, o AdGuard VPN criará um arquivo `.pcap` nomeado com a data e hora (por exemplo, `1682599851461.pcap`) no diretório de cache do aplicativo. Esse arquivo contém todos os pacotes de rede que passaram pela VPN e pode ser analisado com o [programa Wireshark](https://www.wireshark.org/).

### Watchdog

O Monitoramento (Watchdog) acompanha o status da VPN para identificar possíveis problemas. Quando ativado, o AdGuard VPN se protegerá contra aplicativos agressivos de economia de bateria que, de outra forma, poderiam encerrá-lo.

### Versão de IP preferencial

Aqui você pode configurar os endereços de endpoint. There are three options: IPv4, IPv6, or IPv4 and IPv6 (if your device supports both).

:::caution

Before you choose between IPv6 and IPv4, make sure that your network supports that protocol. For example, if you select IPv6 and your network only supports IPv4, you will have problems connecting to the Internet. And vice versa.

:::

### IPv4 ranges excluded from VPN

VPN tunneling for the IPv4 ranges listed in this section will be disabled.

### IPv6 interface

After enabling this option you will have an IPv6 address while routing traffic through the VPN connection. You can set up the exclusions in the _IPv6 ranges excluded from VPN_.

### IPv6 ranges excluded from VPN

VPN tunneling for the IPv6 ranges listed in this section will be disabled.

:::note

You need to enable _IPv6 interface_ setting in _Low-level settings_ first, otherwise this setting will not be applied.

:::

### MTU (maximum transmission unit)

Here you can set the maximum size (in bytes) of the data packet used in local VPN. The recommended range is 1500-9000 bytes.

### Excluded apps

You can list here UIDs (unique identifiers) or package names of the apps that you want to exclude from VPN routing.

Unlike with apps added to regular _Exclusions_, the traffic of apps added to _Excluded apps_ doesn’t go to the local VPN service on your device at all. Instead, it goes directly to the destination.

### Proxy server port

Here you can set up the internal SOCKS5 proxy server port. The default option is 1080.

## Related articles

- [Advanced settings](/adguard-vpn-for-android/features/advanced-settings/)
- [What type of encryption is used in AdGuard VPN](/general/adguard-vpn-encryption/)
