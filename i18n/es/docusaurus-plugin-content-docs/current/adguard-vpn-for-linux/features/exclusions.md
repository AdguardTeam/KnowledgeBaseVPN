---
title: Exclusiones
sidebar_position: 5
---

La función _Exclusiones_ le permite decidir qué tráfico de dominios debe excluirse del enrutamiento VPN. Esto es útil cuando no necesitas que la VPN funcione en algunos sitios web, porque te ahorra la molestia de activar y desactivar constantemente la VPN.

Al igual que en AdGuard VPN para otras plataformas, en AdGuard VPN para Linux puede utilizar Exclusiones en dos modos: General (VPN se habilita para todos los dominios excepto los de la lista de exclusiones) y Selectivo (VPN se habilita solo para los dominios de la lista de exclusiones).

:::note

Cada modo tiene su propia lista de exclusiones.

:::

![Exclusiones](https://cdn.adguard-vpn.com/blog/new/m6pkdVPN-CLI-exclusions.png)

## Cómo utilizarlo

Para ver todos los comandos relacionados con la exclusión, escriba:

    adguardvpn-cli site-exclusions -h

Para añadir un dominio a la lista de exclusión del modo actual, escriba:

    adguardvpn-cli site-exclusions add %domain_name%

:::tip

Formatos de entrada soportados: `dominio.com`, `sub.dominio.com`, `www.domain.com`. Para añadir dos o más exclusiones a la vez, enumérelas separadas por espacios. Utilice comillas dobles para los comodines: `"*.dominio.com"`

Ejemplo de comando: `adguardvpn-cli site-exclusions add www.google.com`

:::

Para eliminar un dominio de la lista de exclusiones, escriba:

    adguardvpn-cli site-exclusions remove %domain_name%

Para ver la lista de exclusión actual, escriba:

    adguardvpn-cli site-exclusions remove

Para eliminar todas las exclusiones, escriba:

    adguardvpn-cli site-exclusions remove

Para cambiar el modo de Exclusiones, escriba:

    adguardvpn-cli site-exclusions remove %mode_name%

(O simplemente puede comprobar el modo actual usando `adguardvpn-cli site-exclusions mode`)

donde %mode_name% es `general` o `selectivo`.

:::note

Los comandos anteriores (`add`, `remove`, `show`, `clear`) se aplican a la lista de exclusión del modo actual. Para ejecutar un comando para un modo específico, añada `--for-mode %mode_name% type`, por ejemplo:

    adguardvpn-cli site-exclusions add %domain_name% --for-mode %mode_name%

:::

## Related articles

- [VPN modes: TUN and SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
