---
title: How to set up AdGuard VPN for Linux on a Keenetic router
sidebar_position: 2
---

:::info System requirements

AdGuard VPN for Linux, also known as AdGuard VPN CLI, requires at least 22 MB of free storage space on your router’s built-in memory or external USB after other necessary packages are installed.

:::

## 1. Make sure that SSH is enabled on your router

The SSH client is used to send commands to your router from your computer.

To run the SSH server, the _SSH server_ system component must be installed in the Keenetic. You can do this on the _General system settings_ page in the _Component options_ section by clicking the _Component options_ button. Search for SSH server and install it. This will update your Keenetic OS.

Once the component is installed, the SSH server will be turned on automatically.

To see how to set up SSH server to have optimal security settings, visit [the Keenetic Wiki](https://help.keenetic.com/hc/en-us/articles/360000387189-SSH-remote-access-to-the-Keenetic-command-line).

## 2. Determine your router’s IP address

The default IP address for most routers is `192.168.1.1` or `192.168.0.1`. If you’ve changed the IP address or if you’re unsure, you can find it by checking the IP configuration on a connected device.

### On Windows

1. Open Command Prompt:

    ```bash
    ipconfig
    ```

2. Look for the _Default Gateway_ under your active network connection. This is your router’s IP address.

### On macOS and Linux

1. On Linux, open Terminal and run this command:

    ```bash
    ip route | grep default
    ```

    Or this on Mac:

    ```text
    route -n get default
    ```

2. Look for the _default_ entry. The IP address next to it is your router’s IP address.

<!-- comment -->

## 3. Verwenden eines SSH-Clients, um sich mit dem Router zu verbinden

Sie benötigen einen SSH-Client. Auf den meisten Linux- und macOS-Systemen ist ein SSH-Client vorinstalliert. Unter Windows können Sie PowerShell, den integrierten SSH-Client in Windows 10/11 oder eine Anwendung eines Drittanbieters wie PuTTY verwenden.

### Integrierter SSH-Client (Linux, macOS und Windows 10/11)

1. Öffnen Sie das Terminal oder die PowerShell.

2. Führen Sie den folgenden SSH-Befehl aus:

    ```bash
    ssh admin@192.168.1.1
    ```

    Ersetzen Sie `192.168.1.1` durch die IP-Adresse Ihres Routers.

3. Wenn Sie sich zum ersten Mal über SSH mit dem Router verbinden, wird eine Meldung wie diese angezeigt:

    ```text
    Die Authentizität des Host '192.168.1.1 (192.168.1.1)' konnte nicht festgestellt werden.
    Der Fingerabdruck des ECDSA-Schlüssels lautet SHA256:...
    Möchten Sie die Verbindung wirklich fortsetzen (Ja/Nein/[Fingerabdruck])?
    ```

    Geben Sie `Ja` ein und drücken Sie die Eingabetaste.

4. Geben Sie das Passwort des Routers ein, wenn Sie dazu aufgefordert werden. Der Standard-Benutzername lautet `root` und das Standard-Passwort lautet `keenetic`.

<!-- comment -->

### PuTTY (Windows 8 und älter)

1. Download and install PuTTY from [the official website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

2. Öffnen Sie PuTTY.

3. Geben Sie in das Feld _Hostname (oder IP-Adresse)_ die IP-Adresse Ihres Routers ein (z. B. `192.168.1.1`)

4. Stellen Sie sicher, dass der _Verbindungstyp_ auf SSH festgelegt ist.

5. Klicken Sie auf _Öffnen_.

6. Wenn sich das Terminalfenster öffnet, melden Sie sich an. Der Standard-Benutzername lautet `root` und das Standard-Passwort lautet `keenetic`.

Sobald Sie angemeldet sind, können Sie verschiedene Befehle verwenden, um mit dem Linux-basierten Betriebssystem Ihres Routers zu interagieren.

## 4. „OPKG Entware” installieren

Bei Keenetic-Modellen, die mit einem USB-Anschluss ausgestattet sind (außer Keenetic 4G), können Sie den OPKG-Paketmanager verwenden. Damit können Sie Softwarepakete von Drittanbietern installieren, um die Fähigkeiten des Routers zu erweitern.

Starting with version 3.7, for some Keenetic models, it is possible to write OPKG Entware to the [UBIFS](https://en.wikipedia.org/wiki/UBIFS) partition of the router’s NAND flash memory, i.e. to the built-in memory of the router. Installieren Sie das Entware-Repository-Paketsystem auf einem USB-Laufwerk oder im internen Speicher des Routers, indem Sie die nachstehenden Schritte ausführen.

### So installieren Sie OPKG Entware auf einem USB-Laufwerk

Es ist möglich, OPKG-Pakete auf den Keenetic-Modellen mit USB-Anschlüssen zu installieren, die USB-Sticks unterstützen. These are: KN-1010/1011, KN-1410, KN-1710/1711, KN-1810, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710.

Eine ausführliche Anleitung finden Sie im [offiziellen Keenetic-Wiki](https://help.keenetic.com/hc/en-us/articles/360021214160-Installing-the-Entware-repository-package-system-on-a-USB-drive).

### So installieren Sie OPKG Entware in den internen Speicher des Routers

Diese Methode funktioniert mit den folgenden Modellen: KN-1010/1011, KN-1810/1811, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710, KN-3810, KN-3610 mit der KeeneticOS Version 3.7 und höher.

Eine ausführliche Anleitung finden Sie im [offiziellen Keenetic-Wiki](https://help.keenetic.com/hc/en-us/articles/360021888880-Installing-OPKG-Entware-in-the-router-s-internal-memory).

Wenn Ihr Router die Installation von Paketen auf seinem internen Speicher nicht unterstützt, befolgen Sie die Anweisungen zur Installation von Paketen auf einem USB-Laufwerk.

## 5. AdGuard VPN CLI installieren

Führen Sie in Ihrem SSH-Client den folgenden Code aus, um die für AdGuard VPN CLI erforderlichen Pakete zu installieren:

```bash
opkg install curl sudo ca-certificates
```

Go to the `/opt` folder by typing `cd /opt` and run the AdGuard VPN CLI installation script:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

Auf die Frage „Möchten Sie die Binärdatei nach `/usr/local/bin?` verliken“ antworten Sie mit `n` und führen diese Zeile aus:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

## 6. AdGuard VPN CLI einrichten

1. Melden Sie sich bei Ihrem Konto an

    Um AdGuard VPN für Linux nutzen zu können, benötigen Sie ein AdGuard-Konto. You can sign up or log in on our [website](https://auth.adguardaccount.com/login.html) or in Terminal.

    Bevor Sie sich anmelden, rufen Sie Terminal auf und stellen Sie sicher, dass Sie sich in der richtigen Shell-Oberfläche befinden. Wenn dieser Text angezeigt wird:

    ```text
    KeeneticOS version 4.01.C.7.0-1, copyright (c) 2010-2024 Keenetic Ltd.

    THIS SOFTWARE IS A SUBJECT OF KEENETIC LIMITED END-USER LICENCE AGREEMENT. BY USING IT YOU AGREE ON TERMS AND CONDITIONS HEREOF. FOR MORE INFORMATION PLEASE CHECK https://keenetic.com/legal
    ```

    Führen Sie diesen Befehl aus, um in die für die nächsten Schritte benötigte Shell zu gelangen:

    ```bash
    exec sh
    ```

    Wenn der folgende Text angezeigt wird, können Sie die Einrichtung fortsetzen:

    ```bash
    BusyBox v1.36.1 (2024-08-08 16:11:23 UTC) built-in shell (ash)

    / #
    ```

    Für Keenetic-Router importieren Sie das SSL-Zertifikat und legen Sie einen Ordner für das Benutzerverzeichnis fest. Standardmäßig wird sie möglicherweise in einem temporären Verzeichnis gespeichert, sodass Ihre Einstellungen nach einem Neustart verloren gehen könnten. Führen Sie vor jeder neuen Sitzung und vor der Verwendung von AdGuard VPN CLI die folgenden Befehle aus:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    ```

    To sign up or log in, type:

    ```bash
    adguardvpn-cli login
    ```

2. Mit VPN verbinden

    Select a VPN server location that best suits your needs.

    In general, the closer the server is to you, the faster the connection.

    To view available locations, type:

    ```bash
    adguardvpn-cli list-locations
    ```

    To connect to a specific location, type:

    ```bash
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Replace `LOCATION_NAME` with the city, country, or ISO code of the location you want to connect to.

    For quick connect, type:

    ```bash
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the location with the lowest ping and remember it for future quick connections.

3. Einstellungen anpassen

    Rufen Sie eine Liste aller verfügbaren AdGuard VPN-Befehle auf und passen Sie den VPN-Client an Ihre Bedürfnisse an.

    Um alle Befehle anzuzeigen, geben Sie ein:

    ```bash
    adguardvpn-cli --help-all
    ```

4. Geben Sie `yes` ein, wenn Sie gefragt werden: „Möchten Sie Standardrouten im TUN-Modus festlegen?“

AdGuard VPN CLI erstellt eine tun0-Schnittstelle für VPN-Tunneling.

## 7. Firewall-Regeln einrichten

Dieser Schritt dient dazu, Firewall-Regeln auf einem Keenetic-Router zu konfigurieren, um den Datenverkehr durch AdGuard VPN führen zu können.

1. **Installieren Sie `iptables`, indem Sie diesen Befehl über SSH ausführen:**

    ```bash
    opkg install iptables
    ```

    Diese Zeile installiert das Paket `iptables` , ein Werkzeug zur Verwaltung von Netzwerk-Paketfilterregeln auf Linux-Systemen.

2. **Erstellen Sie ein neues Shell-Skript, indem Sie den folgenden Befehl ausführen:**

    ```bash

    cat << 'EOF' > /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    #!/opt/bin/sh
    for ipt in iptables ip6tables; do
        $ipt -D FORWARD -j ADGUARD_FORWARD || true
        $ipt -F ADGUARD_FORWARD || true
        $ipt -X ADGUARD_FORWARD || true
        $ipt -N ADGUARD_FORWARD
        $ipt -I FORWARD -j ADGUARD_FORWARD
        $ipt -A ADGUARD_FORWARD -i br0 -o tun0 -j ACCEPT
    done
    EOF
    ```

    Und machen Sie es ausführbar:

    ```bash
    chmod +x /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    ```

    Wenn Sie über weitere brX-Schnittstellen verfügen, sollten Sie diese ebenfalls in das Skript einbeziehen, um deren Datenverkehr umzuleiten. Alternativ können Sie auch eine andere Routing-Regel für diese Schnittstellen angeben.

Dadurch wird ein neues Shell-Skript mit dem Namen `001-adguardvpn.sh` im Ordner `/opt/etc/ndm/netfilter.d/` erstellt, in dem netzwerkbezogene Skripte normalerweise auf einem Keenetic-Router gespeichert werden.

Das Skript erstellt eine benutzerdefinierte Firewall-Regel, um sicherzustellen, dass der Datenverkehr aus Ihrem LAN (`br0`) über die AdGuard VPN-Schnittstelle (`tun0`) geleitet wird. Es werden zunächst alle früheren Regeln, die sich auf diese Konfiguration beziehen, bereinigt und dann neue Regeln aufgestellt, um den Datenverkehr entsprechend zu leiten.

## 8. Automatischen Start für AdGuard VPN CLI einrichten

Das folgende Skript baut automatisch eine VPN-Verbindung mit AdGuard VPN auf Ihrem Keenetic-Router auf, sobald die WAN-Schnittstelle verfügbar ist (z.B. nach einem Neustart oder einer erneuten Verbindung zum Internet).

Führen Sie den folgenden Befehl aus:

```bash
cat << E0F > /opt/etc/ndm/wan.d/001-adguardvpn.sh
#!/opt/bin/sh
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
/opt/adguardvpn_cli/adguardvpn-cli connect &
exit 0
E0F
```

Und machen Sie es ausführbar:

```bash
chmod +x /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

Das Skript namens `001-adguardvpn.sh` wird in `/opt/etc/ndm/wan.d/` gespeichert.

AdGuard VPN wird gestartet, sobald eine Internetverbindung besteht.

Starten Sie Ihren Router neu, um die Einrichtung abzuschließen.

Das war's! Jetzt haben Sie einen mit AdGuard VPN gesicherten Router.

Wenn Sie das automatische Starten von AdGuard VPN deaktivieren möchten, müssen Sie jenes Skript löschen, welches es aktiviert. Führen Sie dazu den folgenden Befehl aus:

```bash
rm /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
