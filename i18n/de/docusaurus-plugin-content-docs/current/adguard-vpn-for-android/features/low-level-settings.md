---
title: Low-level settings
sidebar_position: 6
---

## So öffnen Sie die Low-Level-Einstellungen

:::caution

Das Ändern von _Low-Level-Einstellungen_ kann zu Problemen mit der Leistung von AdGuard VPN führen, die Internetverbindung unterbrechen oder Ihre Sicherheit und Privatsphäre gefährden. Sie sollten diesen Bereich nur öffnen, wenn Sie wissen, was Sie tun, oder wenn Sie von unserem Support-Team dazu aufgefordert wurden.

:::

Um auf die _Low-Level-Einstellungen_ zuzugreifen, öffnen Sie die AdGuard VPN-App und tippen Sie auf das Zahnradsymbol in der unteren rechten Ecke des Bildschirms. Wählen Sie dann _Allgemein_ → _Erweitert_ → _Low-Level-Einstellungen_.

## Low-Level-Einstellungen

Im Folgenden listen wir alle Einstellungen auf, die in AdGuard VPN für Android verfügbar sind, und erklären, was sie bewirken. Wir bitten Sie noch einmal, nicht an diesen Einstellungen herumzuspielen, auch wenn Sie diese Anleitung gelesen haben. Betrachten Sie es als Spickzettel für den Fall, dass Sie wissen, was Sie tun, aber bestimmte Dinge auffrischen wollen.

### AdGuard VPN-Protokoll

Standardmäßig verwendet das AdGuard VPN-Protokoll die dynamische VPN-Protokollauswahl (Option _Automatisch auswählen_). [Besuchen Sie die Website](https://trusttunnel.org/) um zu lernen, wie es funktioniert und warum es sich von herkömmlichen VPN-Protokollen unterscheidet.

### WLAN-Gateway in VPN-Routen einbeziehen

Wenn diese Einstellung aktiviert ist, werden die IP-Adressen des Gateways zu den VPN-Routen hinzugefügt, wenn WLAN verwendet wird.

Wenn Sie diese Funktion deaktivieren, wird die Routenkonfiguration (gefilterte IP-Bereiche) geändert. Das WLAN-Gateway des Netzes, mit dem der Benutzer verbunden ist, wird ausgeschlossen und unterliegt daher nicht der Filterung.

Diese Einstellung ist standardmäßig aktiviert.

### Paket-Erfassung (PCAP)

Wenn diese Einstellung aktiviert ist, erstellt AdGuard VPN eine `.pcap`-Datei mit einem Zeitstempel als Namen (z.B. `1682599851461.pcap`) im App-Cache-Verzeichnis. Diese Datei listet alle durch das VPN übertragenen Netzwerkpakete auf und kann mit dem Programm [Wireshark](https://www.wireshark.org/) analysiert werden.

### Watchdog

„Watchdog“ überwacht den Zustand des VPN-Prozesses, um zu prüfen, inwieweit es Probleme damit gibt. Wenn diese Funktion aktiviert ist, schützt sich AdGuard VPN selbst vor aggressiven Akkuspar-Apps, die es sonst ausschalten könnten.

### Bevorzugte IP-Version

Hier können Sie die Endpunktadressen einrichten. Es gibt drei Optionen: IPv4, IPv6 oder IPv4 und IPv6 (wenn Ihr Gerät beides unterstützt).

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
