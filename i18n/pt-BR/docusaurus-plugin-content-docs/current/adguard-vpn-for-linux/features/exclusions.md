---
title: Exclusões
sidebar_position: 5
---

Com o recurso Exclusões, você pode definir quais tráfegos de domínios não devem passar pela VPN. Isso é útil quando você não precisa que a VPN funcione para alguns sites, pois evita o incômodo de ficar ativando e desativando a VPN constantemente.

Da mesma forma que no AdGuard VPN para outras plataformas, no AdGuard VPN para Linux é possível utilizar as Exclusões de duas formas: Geral (a VPN funciona para todos os domínios, com exceção dos que estão na lista de exclusões) e Seletivo (a VPN funciona somente para os domínios presentes na lista de exclusões).

:::note

Cada modo tem sua própria lista de exclusões.

:::

![Exclusions](https://cdn.adguard-vpn.com/blog/new/m6pkdVPN-CLI-exclusions.png)

## Como usar

Para exibir todos os comandos relacionados à exclusão, digite:

    adguardvpn-cli site-exclusions -h

Para adicionar um domínio à lista de exclusões do modo atualmente em uso, digite:

    adguardvpn-cli site-exclusions add %domain_name%

:::tip

Formatos aceitos: `domain.com`, `sub.domain.com`, `www.domain.com`. To add two or more exclusions at once, list them separated by spaces. Use aspas duplas para curingas: `"*.domain.com"`

Command example: `adguardvpn-cli site-exclusions add www.google.com`

:::

Para excluir um domínio da lista de exclusão, digite:

    adguardvpn-cli site-exclusions remove %domain_name%

Para exibir a lista de exclusões em uso, use o comando:

    adguardvpn-cli site-exclusions show

Para remover todas as exclusões, digite:

    adguardvpn-cli site-exclusions clear

Para mudar o modo de Exclusões, digite:

    adguardvpn-cli site-exclusions mode %mode_name%

(Ou você pode simplesmente checar o modo atual usando `adguardvpn-cli site-exclusions mode`)

sendo que %mode_name% deve ser 'general' ou 'selective'.

:::note

Os comandos listados acima (`add`, `remove`, `show`, `clear`) são válidos para a lista de exclusões do modo que está atualmente em uso. Para executar um comando para um modo específico, adicione `--for-mode %mode_name% type`, por exemplo:

    adguardvpn-cli site-exclusions add %domain_name% --for-mode %mode_name%

:::

## Related articles

- [VPN modes: TUN and SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
