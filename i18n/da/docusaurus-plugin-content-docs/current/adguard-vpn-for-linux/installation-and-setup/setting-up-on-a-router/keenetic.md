---
title: How to set up AdGuard VPN for Linux on a Keenetic router
sidebar_position: 2
---

:::info Systemkrav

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

## 3. Brug en SSH-klient til at oprette forbindelse til routeren

En SSH-klient er nødvendig. De fleste Linux- og macOS-systemer leveres med en præinstalleret SSH-klient. I Windows kan man bruge PowerShell, den indbyggede SSH-klient i Windows 10/11 eller en tredjepartsapplikation såsom PuTTY.

### Indbygget SSH-klient (Linux, macOS og Windows 10/11)

1. Åbn Terminal eller PowerShell.

2. Eksekvér SSH-kommandoen:

    ```bash
    ssh admin@192.168.1.1
    ```

    Erstat `192.168.1.1` med routerens IP-adresse.

3. Er det første gang, der oprettes forbindelse til routeren via SSH, vises en meddelelse i stil med denne:

    ```text
    Ægtheden af værten '192.168.1.1 (192.168.1.1)' kan ikke fastslås.
    ECDSA-nøglefingeraftryk er SHA256:...
    Sikker på, at der fortsat skal oprettes forbindelse (ja/nej/[fingeraftryk])?
    ```

    Skriv "ja" og tryk på Retur.

4. Angiv på anmodning routerens adgangskode. Standardbrugernavnet er `root` og standardadgangskoden er `keenetic`.

<!-- comment -->

### PuTTY (Windows 8 og ældre)

1. Download and install PuTTY from [the official website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

2. Åbn PuTTY.

3. Angiv i feltet _Værtsnavn (eller IP-adresse)_ routerens IP-adresse (f.eks. `192.168.1.1`)

4. Sørg for, at _Forbindelsestype_ er sat til SSH.

5. Klik på _Åbn_.

6. Når terminalvinduet åbnes, log ind. Standardbrugernavnet er `root` og standardadgangskoden er `keenetic`.

Efter indlogning kan forskellige kommandoer bruges til interaktion med routerens Linux-baserede operativsystem.

## 4. Installér OPKG Entware

På Keenetic-modeller udstyret med en USB-port (undtagen Keenetic 4G) kan OPKG-pakkehåndteringen bruges. Den muliggør at installere tredjeparts softwarepakker til udvidelse af routerens funktionaliteter.

Starting with version 3.7, for some Keenetic models, it is possible to write OPKG Entware to the [UBIFS](https://en.wikipedia.org/wiki/UBIFS) partition of the router’s NAND flash memory, i.e. to the built-in memory of the router. Følg nedenstående trin for at installere Entware-depotpakkesystemet på et USB-drev eller routerens interne lager.

### Sådan installeres OPKG Entware på et USB-drev

Det er muligt at installere OPKG-pakker på Keenetic-modellerne med USB-porte, som understøtter USB-flashdrev. These are: KN-1010/1011, KN-1410, KN-1710/1711, KN-1810, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710.

For detaljeret vejledning, besøg [den officielle Keenetic Wiki](https://help.keenetic.com/hc/en-us/articles/360021214160-Installing-the-Entware-repository-package-system-on-a-USB-drive).

### Sådan installeres OPKG Entware på routerens interne lager

Denne metode vil fungere på flg. modeller: KN-1010/1011, KN-1810/1811, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710, KN-3610, KN-3810 med minimum KeeneticOS-version 3.7.

For detaljeret vejledning, besøg [den officielle Keenetic Wiki](https://help.keenetic.com/hc/en-us/articles/360021888880-Installing-OPKG-Entware-in-the-router-s-internal-memory).

Understøtter routeren ikke installation af pakker på sit interne lager, følg vejledningen til installation af pakker på et USB-drev.

## 5. Installér AdGuard VPN CLI

Eksekvér i SSH-klienten flg. kode for at installere de pakker, som kræves til AdGuard VPN CLI:

```bash
opkg install curl sudo ca-certificates
```

Go to the `/opt` folder by typing `cd /opt` and run the AdGuard VPN CLI installation script:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

When asked “Would you like to link the binary to `/usr/local/bin?`“, reply `n` and run this line:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

## 6. Opsæt AdGuard VPN CLI

1. Log ind på kontoen

    Brug af AdGuard VPN til Linux kræver en AdGuard-konto. You can sign up or log in on our [website](https://auth.adguardaccount.com/login.html) or in Terminal.

    Inden indlogning, gå til Terminal for at tjekke, at den rigtige shell-grænseflade er valgt. Ses den følgende tekst:

    ```text
    KeeneticOS version 4.01.C.7.0-1, copyright (c) 2010-2024 Keenetic Ltd.

    DENNE SOFTWARE ER UNDERLAGT KEENETIC LIMITED SLUTBRUGERLICENSAFTALE. VED AT BRUGE DEN ACCEPTERER MAN VILKÅR OG BETINGELSER HERFOR. FOR MERE INFORMATION, SE VENLIGST https://keenetic.com/legal
    ```

    Eksekvér flg. kommando for at afslutte til den shell, der er nødvendig for de næste trin:

    ```bash
    exec sh
    ```

    Opsætningen kan fortsættes, hvis flg. tekst ses:

    ```bash
    BusyBox v1.36.1 (2024-08-08 16:11:23 UTC) built-in shell (ash)

    / #
    ```

    Importér på Keenetic-routere SSL-certifikatet og angiv en mappe som brugermappen. Som standard kan den gemmes i en midlertidig mappe, men indstillingerne mistes så efter en genstart. Eksekvér flg. kommandoer før hver ny session og før brug af AdGuard VPN CLI:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    ```

    To sign up or log in, type:

    ```bash
    adguardvpn-cli login
    ```

2. Opret forbindelse til VPN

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

3. Justering af indstillingerne

    Hent en liste over alle tilgængelige AdGuard VPN-kommandoer og tilpas VPN-klienten efter behov.

    For at se alle kommandoer, skriv:

    ```bash
    adguardvpn-cli --help-all
    ```

4. Skriv "ja" til spørgsmålet "Opsæt standardruter i TUN-tilstand?"

AdGuard VPN CLI opretter en tun0-grænseflade til VPN-tunneling.

## 7. Opsæt firewall-regler

Dette trin er designet til at opsætte firewall-regler på en Keenetic-router til rutning af trafik igennem AdGuard VPN.

1. **Installér 'iptables' ved at eksekvere flg. kommando via SSH:**

    ```bash
    opkg install iptables
    ```

    Denne linje installerer `iptables`-pakken — et værktøj til håndtering af filtreringsregler for netværkspakker på Linux-systemer.

2. **Opret et nyt shell-script ved at eksekvere flg. kommando:**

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

    Og gør det eksekverbart:

    ```bash
    chmod +x /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    ```

    Eksisterer flere brX-grænseflader, sørg da for at inkludere dem i scriptet for også at rute deres trafik. Alternativt, sørg for at angive en anden rutningsregel for disse grænseflader.

Dette opretter et nyt shell-script ved navn `001-adguardvpn.sh` i mappen `/opt/etc/ndm/netfilter.d/`, hvilket er dér, hvor netværksrelaterede scripts typisk lagres på en Keenetic-router.

Scriptet opretter en tilpasset firewall-regel til at sikre, at trafik fra LAN'et (`br0`) rutes igennem AdGuard VPN-grænsefladen (`tun0`). Det rydder først op i tidligere regler relateret til denne opsætning og opsætter dernæst nye regler til korrekt rutning af trafikken.

## 8. Opsæt automatisk start af AdGuard VPN CLI

Flg. script er designet til automatisk at etablere en VPN-forbindelse vha. AdGuard VPN på Keenetic-routeren, når WAN-grænsefladen bliver tilgængelig (f.eks. efter en genstart eller genoprettet internetforbindelse).

Eksekvér flg. kommando:

```bash
cat << E0F > /opt/etc/ndm/wan.d/001-adguardvpn.sh
#!/opt/bin/sh
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
/opt/adguardvpn_cli/adguardvpn-cli connect &
exit 0
E0F
```

Og gør det eksekverbart:

```bash
chmod +x /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

Scriptet ved navn `001-adguardvpn.sh` gemmes i `/opt/etc/ndm/wan.d/`.

Det starter AdGuard VPN, når internet er forbundet.

Genstart routeren for at færdiggøre opsætningen.

Tillykke! Nu er routeren sikret med AdGuard VPN.

Ønskes autostart af AdGuard VPN deaktiveret, skal det script, der aktiverer det, slettes. For at gøre dette, eksekvér flg. kommando:

```bash
rm /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
