---
title: Routing WhatsApp and Discord traffic in Selective mode
sidebar_position: 3
slug: /general/selective-mode-filtering-issues
---

Når AdGuard VPN er aktiv _selektivt_, filtrerer den kun websteds- og app-trafik fra undtagelseslisterne. Al øvrig trafik omgår VPN-tunnelen. Denne mekanisme fungerer kun pålideligt, såfremt systemet entydeligt kan identificere de netværksforbindelser, som tilhører en bestemt app.

Grundet netværksarkitekturen i WhatsApp og Discord, samt IP-rutningsbegrænsninger i øvrigt, kan AdGuard VPN ikke altid korrekt opfange og rute al deres trafik igennem tunnelen.

## Hvorfor WhatsApp- og Discord-trafik ikke er fuldt filtreret

Noget **WhatsApp**-trafik kan omgå VPN-tunnelen, fordi appen:

1. Anvender dynamiske IP-adresser
2. Opererer via omfattende CDN- og Meta-infrastruktur
3. Ikke tilbyder offentlige, opdaterede lister over IP-adresser brugt af appen

Som følge heraf kan AdGuard VPN ikke garantere, at al WhatsApp-trafik rutes igennem tunnelen, når den opererer _selektivt_.

Situationen med **Discord** er tilsvarende:

1. Appen bruger flere domæner og IP-adresser til chats, medier og stemmeforbindelser
2. Nogle forbindelser kan etableres direkte uden en entydig tilknytning til appen

Som følge heraf kan Discord delvist eller helt ophøre med at fungere, når AdGuard VPN er aktiv _selektivt_.

## Anbefalet løsning

For stabil operation af WhatsApp og Discord anbefaler vi:

1. Brug af en tilstand, hvor AdGuard VPN er aktiv for alle apps. I denne tilstand rutes al trafik igennem VPN-tunnelen.
2. Undgå selektiv AdGuard VPN-operation til messengere med dynamiske netværksarkitekturer

## Related articles

- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
