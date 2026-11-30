---
title: Undtagelser
sidebar_position: 5
---

Funktionen _Undtagelser_ muliggør at beslutte, hvilke domæners trafik, som skal undtages fra VPN-routing. Dette er praktisk, når VPN ikke behøves for visse websteder, da det fjerner besværet med konstant at skulle slå VPN til og fra.

Ligesom i AdGuard VPN til andre platforme, kan der i AdGuard VPN til Linux bruges undtagelser i to tilstande: Generel (VPN er aktiv for alle domæner undtagen dem på undtagelseslisten) og Selektiv (VPN er kun aktiv for domæner på undtagelseslisten).

:::note

Hver tilstand har sin egen undtagelsesliste.

:::

![Exclusions](https://cdn.adguard-vpn.com/blog/new/m6pkdVPN-CLI-exclusions.png)

## Anvendelse

For at se alle undtagelsesrelaterede kommandoer, skriv:

    adguardvpn-cli site-exclusions -h

For at føje et domæne til undtagelseslisten i den aktuelle tilstand, skriv:

    adguardvpn-cli site-exclusions add %domain_name%

:::tip

Understøttede inputformater: `domain.com`, `sub.domain.com`, `www.domain.com`. To add two or more exclusions at once, list them separated by spaces. Brug anførselstegn som jokertegn: `"*.domain.com"`

Command example: `adguardvpn-cli site-exclusions add www.google.com`

:::

For at fjerne et domæne fra undtagelseslisten, skriv:

    adguardvpn-cli site-exclusions remove %domain_name%

For at se den aktuelle undtagelsesliste, skriv:

    adguardvpn-cli site-exclusions show

For at fjerne alle undtagelser, skriv:

    adguardvpn-cli site-exclusions clear

For at ændre Undtagelses-tilstand, skriv:

    adguardvpn-cli site-exclusions mode %mode_name%

(Eller den aktuelle tilstand kan blot tjekkes med `adguardvpn-cli site-exclusions mode`)

hvor %mode_name% er `generel` eller `selektiv`.

:::note

De ovenfor nævnte kommandoer (`add`, `remove`, `show`, `clear`) anvendes på undtagelseslisten for den aktuelle tilstand. For at udføre en kommando for en bestemt tilstand, tilføj `--for-mode %mode_name% type`, f.eks.:

    adguardvpn-cli site-exclusions add %domain_name% --for-mode %mode_name%

:::

## Related articles

- [VPN modes: TUN and SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
