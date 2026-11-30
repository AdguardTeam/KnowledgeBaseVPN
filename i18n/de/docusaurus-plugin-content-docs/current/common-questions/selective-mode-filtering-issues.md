---
title: Routing WhatsApp and Discord traffic in Selective mode
sidebar_position: 3
slug: /general/selective-mode-filtering-issues
---

Wenn AdGuard VPN _selektiv_ aktiv ist, werden nur Website- und App-Daten aus den Ausschlusslisten gefiltert. Der gesamte restliche Datenverkehr umgeht den VPN-Tunnel. Dieser Mechanismus funktioniert nur dann zuverlässig, wenn das System eindeutig erkennen kann, welche Netzwerkverbindungen zu einer bestimmten App gehören.

Aufgrund der Netzwerkarchitektur von WhatsApp und Discord sowie Einschränkungen beim IP-Routing kann AdGuard VPN nicht immer den gesamten Datenverkehr korrekt erfassen und durch den Tunnel leiten.

## Gründe, warum der WhatsApp- und Discord-Datenverkehr nicht vollständig gefiltert wird

Ein Teil des **WhatsApp**-Datenverkehrs kann den VPN-Tunnel umgehen, da die App:

1. Dynamische IP-Adressen verwendet
2. Über große CDN- und Meta-Infrastrukturen betrieben wird
3. Keine öffentlichen, aktuellen Listen der von der App verwendeten IP-Adressen zur Verfügung stellt

Daher kann AdGuard VPN nicht garantieren, dass der gesamte WhatsApp-Datenverkehr bei _selektivem_ Betrieb über den Tunnel geleitet wird.

Ähnlich ist die Situation bei **Discord**:

1. Die App verwendet mehrere Domains und IP-Adressen für Chats, Medien und Sprachverbindungen
2. Einige Verbindungen können direkt ohne eindeutige Zuordnung zur App aufgebaut werden

Infolgedessen kann Discord teilweise oder vollständig ausfallen, wenn AdGuard VPN _selektiv_ aktiv ist.

## Empfohlene Lösung

Für einen stabilen Betrieb von WhatsApp und Discord empfiehlt sich:

1. Verwenden Sie einen Modus, in dem AdGuard VPN für alle Apps aktiv ist. In diesem Modus wird der gesamte Datenverkehr über den VPN-Tunnel geleitet.
2. Vermeidung des selektiven AdGuard-VPN-Betriebs für Nachrichten-Apps mit dynamischen Netzwerkarchitekturen

## Related articles

- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
