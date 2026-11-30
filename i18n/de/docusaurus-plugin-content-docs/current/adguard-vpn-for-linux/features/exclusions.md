---
title: Ausschlüsse
sidebar_position: 5
---

Mit der Funktion _Ausschlüsse_ können Sie entscheiden, welcher Datenverkehr von Domains vom VPN-Routing ausgeschlossen werden soll. Dies ist praktisch, wenn Sie VPN für einige Websites nicht benötigen, da Sie sich so das ständige Ein- und Ausschalten von VPN ersparen können.

Genau wie in AdGuard VPN für andere Plattformen können Sie in AdGuard VPN für Linux Ausschlüsse in zwei Modi verwenden: Allgemein (VPN wird für alle Domains mit Ausnahme derer in der Ausschlussliste aktiviert) und Selektiv (VPN wird nur für die Domains in der Ausschlussliste aktiviert).

:::note

Jeder Modus verfügt über eine eigene Ausschlussliste.

:::

![Exclusions](https://cdn.adguard-vpn.com/blog/new/m6pkdVPN-CLI-exclusions.png)

## Kurzanleitung

Um alle ausschlussbezogenen Befehle anzuzeigen, geben Sie Folgendes ein:

    adguardvpn-cli site-exclusions -h

Um eine Domain zur Ausschlussliste des aktuellen Modus hinzuzufügen, geben Sie Folgendes ein:

    adguardvpn-cli site-exclusions add %domain_name%

:::tip

Unterstützte Eingabeformate: `domain.com`, `sub.domain.com`, `www.domain.com`. To add two or more exclusions at once, list them separated by spaces. Verwenden Sie doppelte Anführungszeichen für Platzhalter: `"*.domain.com"`

Command example: `adguardvpn-cli site-exclusions add www.google.com`

:::

Um eine Domain aus der Liste der Ausnahmen zu entfernen, geben Sie ein:

    adguardvpn-cli site-exclusions remove %domain_name%

Um die aktuelle Ausschlussliste anzuzeigen, geben Sie ein:

    adguardvpn-cli site-exclusions show

Um alle Ausschlüsse zu entfernen, geben Sie ein:

    adguardvpn-cli site-exclusions clear

Um den Ausschlussmodus zu ändern, geben Sie ein:

    adguardvpn-cli site-exclusions mode %mode_name%

(Oder Sie können den aktuellen Modus einfach mit `adguardvpn-cli site-exclusions mode` überprüfen)

wobei %mode_name% `allgemein` oder `selektiv` ist.

:::note

Die oben aufgeführten Befehle (`add`, `remove`, `show`, `clear`) werden auf die Ausschlussliste des aktuellen Modus angewendet. Um einen Befehl für einen bestimmten Modus auszuführen, fügen Sie z. B. `--for-mode %mode_name% type` hinzu:

    adguardvpn-cli site-exclusions add %domain_name% --for-mode %mode_name%

:::

## Related articles

- [VPN modes: TUN and SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
