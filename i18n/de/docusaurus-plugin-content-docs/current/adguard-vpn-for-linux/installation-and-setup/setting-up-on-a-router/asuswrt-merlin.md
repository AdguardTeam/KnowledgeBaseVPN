---
title: How to set up AdGuard VPN for Linux on an Asuswrt-Merlin router
sidebar_position: 4
---

:::info System requirements

1. AdGuard VPN CLI requires at least 22 MB of free storage space on your router’s disk or external USB after installing necessary packages.
2. **Asuswrt-Merlin firmware**: Make sure your router is running the Asuswrt-Merlin firmware.
3. **USB drive**: A USB drive formatted in a native Linux file system (ext2, ext3, or ext4). We will go through the formatting process in this guide.

:::

## 1. Determine your router’s IP address

The default IP address for most routers is `192.168.1.1` or `192.168.0.1`. If you’ve changed the IP address or if you’re unsure, you can find it by checking the IP configuration on a connected device.

### On Windows

1. Open Command Prompt:

    ```bash
    ipconfig
    ```

2. Look for the _Default Gateway_ under your active network connection. This is your router’s IP address.

### On Mac/Linux

1. Open Terminal and run this command for Linux:

    ```bash
    ip route | grep default
    ```

    Or this one for Mac:

    ```bash
    route -n get default
    ```

2. Look for the _default_ entry. The IP address next to it is your router’s IP address.

<!-- comment -->

## 2. Sicherstellen, dass die benutzerdefinierten SSH- und JFFS-Skripte auf dem Router aktiviert sind

Stellen Sie zunächst sicher, dass der SSH-Zugang auf Ihrem Router aktiviert ist. Diese Einstellung findet sich in der Regel auf der Weboberfläche des Routers. JFFS-Skripte werden zur Festlegung von Routing-Regeln verwendet.

1. Melden Sie sich an der Weboberfläche an. Diese ist in der Regel über einen Webbrowser unter [`http://192.168.1.1`](http://192.168.1.1/) zugänglich. Andernfalls ersetzen Sie [`192.168.1.1`](http://192.168.1.1/) durch die IP-Adresse Ihres Routers.

2. Blättern Sie nach unten zu _Erweiterte Einstellungen_, _Verwaltung_ ➜ _System_.

3. Blättern Sie zu _Service_, klicken Sie auf _SSH aktivieren_ ➜ _LAN_.

4. Wählen Sie _22_ unter _Port_ und _Ja_ unter _Passwortanmeldung zulassen_.

5. Öffnen Sie die _Persistente JFFS2-Partition_ und aktivieren Sie _Benutzerdefinierte JFFS-Skripte und -Konfigurationen_.

6. Klicken Sie unten auf der Seite auf _Anwenden_.

<!-- comment -->

## 3. Verwenden eines SSH-Clients, um sich mit dem Router zu verbinden

Sie benötigen einen SSH-Client. Auf den meisten Linux- und macOS-Systemen ist ein SSH-Client vorinstalliert. Unter Windows können Sie PowerShell, den integrierten SSH-Client in Windows 10/11 oder eine Anwendung eines Drittanbieters wie PuTTY verwenden.

### Integrierter SSH-Client (Linux, macOS und Windows 10/11)

1. Öffnen Sie das Terminal oder die PowerShell.
2. Führen Sie den folgenden SSH-Befehl aus:

    ```bash
    ssh admin@192.168.1.1
    ```

    Ersetzen Sie `192.168.1.1` durch die IP-Adresse Ihres Routers und `admin` durch Ihren Benutzernamen des Administrators.

3. Wenn Sie sich zum ersten Mal über SSH mit dem Router verbinden, wird eine Meldung wie diese angezeigt:

    ```text
    Die Authentizität des Host '192.168.1.1 (192.168.1.1)' konnte nicht festgestellt werden.
    Der Fingerabdruck des ECDSA-Schlüssels lautet SHA256:...
    Möchten Sie die Verbindung wirklich fortsetzen (Ja/Nein/[Fingerabdruck])?
    ```

    Geben Sie `Ja` ein und drücken Sie die Eingabetaste.

4. Geben Sie das Passwort des Routers ein, wenn Sie dazu aufgefordert werden. Der SSH-Benutzername und das Passwort sind identisch mit den Admin-Anmeldedaten.

<!-- comment -->

### PuTTY (vor Windows 10)

1. Laden Sie PuTTY von [der offiziellen Website](https://www.putty.org/) herunter und installieren Sie es.
2. Öffnen Sie PuTTY.
3. Geben Sie in das Feld _Hostname (oder IP-Adresse)_ die IP-Adresse Ihres Routers ein (z.B. `192.168.1.1`).
4. Stellen Sie sicher, dass der _Verbindungstyp_ auf SSH eingestellt ist.
5. Klicken Sie auf _Öffnen_.
6. Wenn das Terminalfenster geöffnet wird, geben Sie die Anmeldedaten des Routers ein. Der SSH-Benutzername und das Passwort sind identisch mit den Admin-Anmeldedaten.

<!-- comment -->

## 4. Entware über SSH installieren

Sobald Sie bei Ihrem SSH-Client angemeldet sind, können Sie verschiedene Befehle verwenden, um mit dem Linux-basierten Betriebssystem Ihres Routers zu interagieren. Um fortzufahren, müssen Sie den Entware OPKG Manager installieren. Damit können Sie Softwarepakete von Drittanbietern installieren, um die Routerfunktionen zu erweitern. Fahren Sie mit dem nächsten Schritt fort, wenn Sie es bereits installiert haben.

Beachten Sie, dass Sie Optware (veraltete Alternative) und Entware nicht gleichzeitig verwenden können.

Der Asus DownloadMaster basiert auf Optware und ist daher nicht mit Entware kompatibel. Sie müssen DownloadMaster deinstallieren und sich die von Entware angebotenen Alternativen in Betracht ziehen.

After uninstalling, make sure that `asusware.arm` or `asusware.*` dir on the mounted disk partition is deleted. Otherwise, Entware won’t work properly. Stellen Sie nach der Deinstallation von DownloadMaster sicher, dass der Router neu gebootet wird.

You will need to plug a USB disk that’s formatted in a native Linux file system (ext2, ext3 or ext4). Zum Formatieren eines Datenträgers verwenden Sie amtm. Schließen Sie einen USB-Datenträger an Ihren Router an, und starten Sie „amtm” mit:

```bash
amtm
```

Mit dieser Option können Sie einen Datenträger formatieren und in den Router einbinden:

```bash
fd
```

Folgen Sie den Formatierungsanweisungen und wählen Sie die empfohlenen Optionen aus. Alle Dateien auf dem USB-Datenträger werden gelöscht. Damit diese Einrichtung funktioniert, muss die USB-Festplatte dauerhaft angeschlossen bleiben.

Nach dem Einstecken des USB- Datenträgers wird der Router neu gestartet. Um den Installationsprozess zu starten, verbinden Sie sich zunächst über SSH mit Ihrem Router.

Starten Sie dann die Anwendung „amtm”, indem Sie sie einfach ausführen:

```bash
amtm
```

Das Menü bietet Ihnen die Option `ep`, um die Entware-Installation zu starten.

Wenn Sie eine ältere Firmware-Version als 384.15 (bzw. 384.13_4 für den RT-AC87U und RT-AC3200) verwenden, starten Sie die Installation stattdessen mit dem folgenden Befehl:

```bash
entware-setup.sh
```

Wenn das Skript „entware-setup.sh” nicht gefunden wird, laden Sie das folgende Skript herunter und führen Sie es aus, um Entware zu installieren:

```bash
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```

Beenden Sie „amtm“ durch Drücken von `e`.

## 5. AdGuard VPN CLI installieren

Aktualisieren Sie die Paketlisten:

```bash
opkg update
```

Installieren Sie die erforderlichen Pakete:

```bash
opkg install curl ca-certificates
```

Wechseln Sie in den Ordner /opt mit `cd /opt` und führen Sie das AdGuardVPN CLI-Installationsskript aus:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

When asked “Would you like to link the binary to `/usr/local/bin?`“, reply `y`. Sollte das Verlinken der Binärdatei fehlschlagen, führen Sie diese Zeile aus:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

Importieren Sie das SSL-Zertifikat und das tun-Modul und legen Sie einen alternativen Ordner für das Benutzerverzeichnis fest. Standardmäßig wird sie in /tmp gespeichert, und nach einem Neustart gehen die Einstellungen verloren. Führen Sie dies vor jeder neuen Sitzung aus:

```bash
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
modprobe tun
```

## 6. AdGuard VPN CLI einrichten

1. Melden Sie sich bei Ihrem Konto an

    Um AdGuard VPN für Linux nutzen zu können, benötigen Sie ein AdGuard-Konto.

    You can sign up on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    Um sich zu registrieren oder anzumelden, geben Sie Folgendes ein:

    ```jsx
    adguardvpn-cli login
    ```

2. Mit VPN verbinden

    Wählen Sie einen VPN-Serverstandort, der Ihren Anforderungen am besten entspricht.

    Im Allgemeinen gilt: Je näher der Server, desto schneller die Verbindung.

    Um die verfügbaren Standorte anzuzeigen, geben Sie Folgendes ein:

    ```jsx
    adguardvpn-cli list-locations
    ```

    Um eine Verbindung zu einem bestimmten Standort herzustellen, geben Sie ein:

    ```jsx
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Ersetzen Sie LOCATION_NAME durch die Stadt, das Land oder den ISO-Code des Ortes, zu dem Sie eine Verbindung herstellen möchten.

    Für eine Schnellverbindung, geben Sie ein:

    ```jsx
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the fastest location available and remember it for future quick connections.

    Geben Sie `yes` ein, wenn Sie gefragt werden: „Möchten Sie Standardrouten im TUN-Modus festlegen?“

    AdGuard VPN CLI erstellt eine tun0-Schnittstelle für VPN-Tunneling.

3. Einstellungen anpassen

    Rufen Sie eine Liste aller verfügbaren AdGuard VPN-Befehle auf und passen Sie den VPN-Client an Ihre Bedürfnisse an.

    Um alle Befehle anzuzeigen, geben Sie ein:

    ```jsx
    adguardvpn-cli --help-all
    ```

<!-- comment -->

## 7. Firewall-Regeln und automatischer Start für AdGuard VPN einrichten

In diesem Schritt werden Firewall-Regeln auf einem Asuswrt-Merlin-Router konfiguriert, um den Datenverkehr durch AdGuard VPN zu leiten.

1. Erstellen Sie ein neues Skript, indem Sie den folgenden Befehl ausführen:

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

    Und machen Sie es ausführbar:

    ```bash
    chmod a+rx /jffs/scripts/wan-event
    ```

    Wenn Sie über weitere brX-Schnittstellen verfügen, sollten Sie diese ebenfalls in das Skript einbeziehen, um deren Datenverkehr umzuleiten. Alternativ können Sie auch eine andere Routing-Regel für diese Schnittstellen angeben.

    Dieses Skript stellt sicher, dass der gesamte Datenverkehr durch den VPN-Tunnel geleitet wird. Nach einem Neustart oder einer erneuten Verbindung mit dem Internet stellt AdGuard VPN automatisch eine Verbindung zu Ihrem zuletzt verwendeten Standort her.

2. Starten Sie Ihren Router neu, um die Einrichtung abzuschließen.

    Das war's! Jetzt haben Sie einen mit AdGuard VPN gesicherten Router.

    Wenn Sie sich wieder per SSH in Ihren Router einwählen möchten, um Befehle an AdGuard VPN zu senden, müssen Sie dies zuerst ausführen:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    modprobe tun
    ```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
