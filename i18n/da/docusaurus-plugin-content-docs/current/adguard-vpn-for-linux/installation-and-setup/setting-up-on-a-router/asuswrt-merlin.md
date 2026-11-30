---
title: How to set up AdGuard VPN for Linux on an Asuswrt-Merlin router
sidebar_position: 4
---

:::info Systemkrav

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

## 2. Sørg for, at tilpassede SSH- og JFFS-scripts er aktiverede på routeren

Sørg først for, at routeren har SSH aktiveret. Denne indstilling findes normalt i routerens webgrænseflade. JFFS-tilpassede scripts vil blive brugt til at angive rutningsregler.

1. Log ind på webgrænsefladen. Denne er typisk tilgængelig via en webbrowser på [`http://192.168.1.1`](http://192.168.1.1/). Ellers erstat [`192.168.1.1`](http://192.168.1.1/) med routerens reelle IP-adresse.

2. Rul ned til _Avancerede indstillinger_, _Håndtering_ → _System_.

3. Rul til _Tjeneste_, klik på _Aktivér SSH_ → _LAN_.

4. Vælg _22_ for _Port_ og _Ja_ for _Tillad adgangskodelogin_.

5. Gå op til _Vedvarende JFFS2-partition_ og aktivér _Tilpassede JFFS-scripts og opsætninger_.

6. Klik på _Anvend_ nederst på siden.

<!-- comment -->

## 3. Brug en SSH-klient til at oprette forbindelse til routeren

En SSH-klient er nødvendig. De fleste Linux- og macOS-systemer leveres med en præinstalleret SSH-klient. I Windows kan man bruge PowerShell, den indbyggede SSH-klient i Windows 10/11 eller en tredjepartsapplikation såsom PuTTY.

### Indbygget SSH-klient (Linux, macOS og Windows 10/11)

1. Åbn Terminal eller PowerShell.
2. Eksekvér SSH-kommandoen:

    ```bash
    ssh admin@192.168.1.1
    ```

    Erstat `192.168.1.1` med routerens IP-adresse og `admin` med det relevante admin-brugernavn.

3. Er det første gang, der oprettes forbindelse til routeren via SSH, vises en meddelelse i stil med denne:

    ```text
    Ægtheden af værten '192.168.1.1 (192.168.1.1)' kan ikke fastslås.
    ECDSA-nøglefingeraftryk er SHA256:...
    Sikker på, at der fortsat skal oprettes forbindelse (ja/nej/[fingeraftryk])?
    ```

    Skriv "ja" og tryk på Retur.

4. Angiv på anmodning routerens adgangskode. SSH login-brugernavnet og -adgangskoden er de samme som admin-legimationsoplysningerne.

<!-- comment -->

### PuTTY (før Windows 10)

1. Download og installér PuTTY fra [det officielle websted](https://www.putty.org/).
2. Åbn PuTTY.
3. Angiv i feltet _Værtsnavn (eller IP-adresse)_ routerens IP-adresse (f.eks. `192.168.1.1`).
4. Sørg for, at _Forbindelsestype_ er sat til SSH.
5. Klik på _Åbn_.
6. Når terminalvinduet åbnes, angiv routerens legitimationsoplysninger. SSH login-brugernavnet og -adgangskoden er de samme som admin-legimationsoplysningerne.

<!-- comment -->

## 4. Installér Entware vha. SSH

Efter indlogning i SSH-klienten, kan diverse kommandoer bruges til interaktion med routerens Linux-baseret operativsystem. For at fortsætte, skal Entware OPKG Manager installeres. Den muliggør at installere tredjeparts softwarepakker til udvidelse af routers muligheder. Overspring til næste trin, hvis den allerede er installeret.

Bemærk, at der ikke kan bruges både Optware (forældet alternativ) og Entware samtidig.

Asus DownloadMaster er baseret på Optware og er derfor ikke kompatibel med Entware. Det vil være nødvendigt at afinstallere DownloadMaster og se på alternativerne fra Entware.

After uninstalling, make sure that `asusware.arm` or `asusware.*` dir on the mounted disk partition is deleted. Otherwise, Entware won’t work properly. Efter afinstallation af DownloadMaster, sørg for genstarte routeren.

You will need to plug a USB disk that’s formatted in a native Linux file system (ext2, ext3 or ext4). Til diskformatering bruges amtm. Slut en USB-disk til routeren og start dernæst amtm med:

```bash
amtm
```

Brug denne mulighed til at formatere en disk og indlæse den på routeren:

```bash
fd
```

Gå gennem formateringsprocessen og vælg de anbefalede indstillinger. Alle filer på USB-disken slettes. For at denne opsætning skal fungere, skal USB-disken altid forblive tilsluttet.

Når USB'en er indlæst, genstarter routeren. For at starte installationsprocessen, opret først forbindelse til router igen via SSH.

Start dernæst amtm-applikationen ved blot at eksekvere:

```bash
amtm
```

Menuen vil tilbyde muligheden "ep" for at starte Entware-installationen.

Køres en firmwareversion ældre end 384.15 (eller 384.13_4 for RT-AC87U og RT-AC3200), så startes installationen ved i stedet at eksekvere flg. kommando.

```bash
entware-setup.sh
```

Findes scriptet entware-setup.sh ikke, download og eksekvér flg. script for at installere Entware:

```bash
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```

Afslut amtm ved at trykke på `e`.

## 5. Installér AdGuard VPN CLI

Opdatér pakkelisterne:

```bash
opkg update
```

Installér de nødvendige pakker:

```bash
opkg install curl ca-certificates
```

Gå til /opt-mappen ved at eksekvere `cd /opt` og eksekvere AdGuardVPN CLI installations-scriptet:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

When asked “Would you like to link the binary to `/usr/local/bin?`“, reply `y`. Mislykkes det at linke den binære, eksekvér denne linje:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

Importér SSL-certifikatet og tun-modulet og indstil en alternativ mappe som brugermappen. Som standard gemmes den i /tmp, og man mister sine indstillinger efter en genstart. Eksekvér dette før hver ny session.

```bash
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
modprobe tun
```

## 6. Opsæt AdGuard VPN CLI

1. Log ind på kontoen

    Brug af AdGuard VPN til Linux kræver en AdGuard-konto.

    You can sign up on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    For at tilmelde eller logge ind, skriv:

    ```jsx
    adguardvpn-cli login
    ```

2. Opret forbindelse til VPN

    Vælg en VPN-serverlokation efter ønske.

    Det gælder generelt, at jo tættere på serveren er, jo hurtigere er forbindelsen.

    For at se tilgængelige lokationer, skriv:

    ```jsx
    adguardvpn-cli list-locations
    ```

    For at oprette forbindelse til en bestemt lokation, skriv:

    ```jsx
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Erstat LOCATION_NAME med byen, landet eller ISO-koden på lokationen, der skal oprettes forbindelse til.

    For hurtig forbindelsesoprettelse, skriv:

    ```jsx
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the fastest location available and remember it for future quick connections.

    Skriv "ja" til spørgsmålet "Opsæt standardruter i TUN-tilstand?"

    AdGuard VPN CLI opretter en tun0-grænseflade til VPN-tunneling.

3. Justering af indstillingerne

    Hent en liste over alle tilgængelige AdGuard VPN-kommandoer og tilpas VPN-klienten efter behov.

    For at se alle kommandoer, skriv:

    ```jsx
    adguardvpn-cli --help-all
    ```

<!-- comment -->

## 7. Opsæt firewall-regler og autostart for AdGuard VPN

Dette trin opsætter firewall-regler på en Asuswrt-Merlin router til rutning af trafik igennem AdGuard VPN.

1. Opret et nyt script ved at eksekvere flg. kommando:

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

    Og gør det eksekverbart:

    ```bash
    chmod a+rx /jffs/scripts/wan-event
    ```

    Eksisterer flere brX-grænseflader, sørg da for at inkludere dem i scriptet for også at rute deres trafik. Alternativt, sørg for at angive en anden rutningsregel for disse grænseflader.

    Dette script vil sikre, at al trafik passerer igennem VPN-tunnelen. Efter genstart eller genoprettelse af internetforbindelsen opretter AdGuard VPN automatisk forbindelse til den senest brugte lokation.

2. Genstart routeren for at færdiggøre opsætningen.

    Tillykke! Nu er routeren sikret med AdGuard VPN.

    Ønskes routeren tilgået igen via SSH for at sende kommandoer til AdGuard VPN, sørg for at eksekvere flg. først:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    modprobe tun
    ```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
