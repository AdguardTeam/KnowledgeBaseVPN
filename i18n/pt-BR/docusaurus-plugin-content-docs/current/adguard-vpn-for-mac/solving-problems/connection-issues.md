---
title: Resolução de problemas de conexão do AdGuard VPN
sidebar_position: 2
---

Os problemas de conexão do AdGuard VPN são normalmente relacionados à rede (afetando redes Wi-Fi específicas) ou relacionados ao dispositivo (ocorrendo em todas as conexões). As seções a seguir ajudarão você a identificar e resolver esses problemas. Antes de prosseguir, certifique-se de que você está usando a versão mais recente do AdGuard VPN e tenha tentado reiniciar tanto seu dispositivo quanto o roteador.

## Problemas de conexão em redes Wi-Fi específicas

Quando o AdGuard VPN não está funcionando corretamente em uma determinada rede Wi-Fi:

1. Verifique as configurações do roteador e os serviços ativos. Alguns deles podem interferir com o AdGuard VPN:

   - Outras VPNs (executando simultaneamente)
   - Firewalls (bloqueando o tráfego de VPN)
   - Filtragens de rede (por exemplo, filtragens de Internet integradas em roteadores Keenetic, consulte o [guia do fabricante](https://help.keenetic.com/hc/en-us/articles/4415711575698-Content-filtering-and-ad-blocking-options) para mais detalhes)

2. Desative serviços e configurações conflitantes

3. Reinicie o seu roteador e reinicie o AdGuard VPN

Se o problema persistir, entre em contato com a equipe de suporte do AdGuard VPN pelo e-mail support@adguard-vpn.com.

## Connection issues on one device

Check system time settings — incorrect date and time may block the app from connecting to the server.

- Enable automatic time synchronization
- Manually set correct time if needed

If the problem persists, there might be two solutions:

1. Disable _Screen time_. Follow [Apple’s official guide](https://support.apple.com/ru-ru/guide/mac-help/mchl7a0a2743/15.0/mac/15.0) for details.

2. Temporarily disable other software. Common conflicts include:

- Antivirus programs
- Proxy tools
- Firewalls and third-party DNS services

Restart your PC and check if the issue is resolved. If the problem persists, please contact the AdGuard VPN support team at support@adguard-vpn.com.

## Related articles

- [How to collect and send logs](/adguard-vpn-for-mac/solving-problems/logs/)
- [Advanced settings](/adguard-vpn-for-mac/features/advanced-settings/)
