---
title: Sådan installeres AdGuard VPN CLI på MikroTik RouterOS
sidebar_position: 5
---

:::info Systemkrav

- RouterOS 7.6+ med Container-funktion og understøttelse af start-on-boot
- SSH-adgang til routeren

:::

Denne vejledning forklarer, hvordan AdGuard VPN CLI Docker-containeren installeres og eksekveres på MikroTik-routere, som kører RouterOS.

Disse indstillinger er blevet testet på RouterOS 7.22. Det er anbefalet at bruge den seneste stabile version af RouterOS for bedre kompatibilitet.

## RouterOS-opsætning

### 1. Opret forbindelse til routeren via SSH

```bash
ssh admin@192.168.1.1
```

:::note

Erstat IP'en med routerens adresse

:::

### 2. Tjek om container-pakken er installeret

```bash
/system/package/print
```

Find `container`-pakken på listen. Er den ikke til stede, installér den:

#### Installation af containerpakke

1. Download `.npk`-filen til den relevante arkitektur og OS-version fra [det officielle websted](https://mikrotik.com/download)

2. Upload `.npk`-filen til routeren:

    ```bash
    scp container-7.X-platform.npk admin@192.168.1.1:
    ```

    Erstat IP'en med routerens adresse.

3. Bekræft, at filen er uploadet:

    ```bash
    /file/print
    ```

    Filen `container-X.XX.npk` bør blive vist.

4. Genstart routeren:

    ```bash
    /system/reboot
    ```

    Efter genstarten forsvinder `.npk`-filen. Dette er forventet og betyder, at installation af pakken blev gennemført.

5. Bekræft:

    ```bash
    /system/package/print
    ```

    `container`-pakken bør vises på listen.

### 3. Slå Containertilstand til

Slå Container-tilstand til og følg vejledningen fra kommandoen. Ændringen af enhedstilstanden skal bekræftes ved at udføre en kold genstart (fysisk frakoble og gentilslutte strømmen).

```bash
/system/device-mode/update container=yes
```

:::warning

Luk ikke terminalen eller afbryd kommandoen, før strømmen frakobles — dette vil annullere operationen.

:::

### 4. Bekræft, at container-tilstanden er aktiv

```bash
/system/device-mode/print
```

Bør nu vise `container: yes`

### 5. Opsætning af netværk til containeren

#### Sådan fungerer det

I denne opsætning:

- Containeren fungerer som en VPN-gateway
- RouterOS ruter udvalgt trafik igennem en separat rutningstabel (`via_vpn`)
- Trafik videresendes til containeren og tunneleres dernæst via AdGuard VPN

Flow:

LAN → RouterOS → Rutningsregel → Container → VPN → Internet

:::warning

Denne opsætning ruter al LAN-trafik igennem VPN-containeren.
Hvis fejlopsat, kan det betyde afbrudt netværksforbindelse eller tab af internetadgang.

:::

Opret en veth-grænseflade:

```bash
/interface/veth/add name=veth1 address=172.17.0.2/24 gateway=172.17.0.1
```

Opret en bridge:

```bash
/interface/bridge/add name=docker
```

Føj veth til bridge:

```bash
/interface/bridge/port/add bridge=docker interface=veth1
```

Tildel bridgen en IP-adresse:

```bash
/ip/address/add address=172.17.0.1/24 interface=docker
```

Opsæt NAT til containerens Internetadgang:

```bash
/ip/firewall/nat/add chain=srcnat src-address=172.17.0.0/24 out-interface=ether1 action=masquerade
```

:::note

Erstat `ether1` med det relevante WAN-grænsefladenavn (f.eks. `ether3`, `ether5`). For at finde dette:

1. Kør `/ip/route/print` og find standardrutningen (`0.0.0.0/0`, routing-table=main) — notér dens gateway-IP
2. Find i samme output den tilsluttede rute (`DAc`) der dækker denne gateway-IP — grænsefladen, der er angivet dér, er WAN-grænsefladen

:::

Opret rutningstabel til VPN

```bash
/routing/table/add name=via_vpn fib
```

Tilføj en standardrutning via containeren

```bash
/ip/route/add dst-address=0.0.0.0/0 gateway=172.17.0.2@main routing-table=via_vpn distance=1 check-gateway=ping
```

Tilføj en rutningsregel

```bash
/routing/rule/add src-address=192.168.88.0/24 action=lookup table=via_vpn
```

:::note

Erstat IP'en med den relevante LAN-netværksadresse

:::

Indstil DNS-servere til LAN-klienter til en offentlig DNS

```bash
/ip/dhcp-server/network/set [find address="192.168.88.0/24"] dns-server=1.1.1.1,8.8.8.8
```

## Kørsel af containeren

### Hent afbildning direkte fra Docker Hub

#### 1. Opsæt containerregister

Indstil Docker Hub URL og midlertidig mappe til afbildningsudpakning

```bash
/container/config/set registry-url=https://registry-1.docker.io tmpdir=disk1/tmp
```

:::note

Erstat `disk1` med navnet på den specifikke disk, der skal arbejdes med, ved at vælge den fra listen vist i `/disk/print`-outputtet.
Dette gælder også for den næste kommando.

:::

#### 2. Tilføj containeren og hent afbildningen

```bash
/container/add name=adguardvpn-cli remote-image=adguard/adguardvpn-cli:latest interface=veth1 root-dir=disk1/adguardvpn-cli start-on-boot=yes logging=yes
```

**Tilgængelige tags:**

- `adguard/adguardvpn-cli:latest` - seneste stabile version
- `adguard/adguardvpn-cli:nightly` - seneste nightly build
- `adguard/adguardvpn-cli:beta` - seneste betaversion
- `adguard/adguardvpn-cli:1.7.6-nightly` - specific version

**Parametre:**

- `name=adguardvpn-cli` - containernavn
- `remote-image` - Docker Hub-afbildningsnavn
- `interface=veth1` - netværksgrænseflade til containeren
- `root-dir=disk1/adguardvpn-cli` - mappe til containerfiler
- `start-on-boot=yes` - auto-start on router reboot
- `logging=yes` - enable logging

#### 3. Tjek downloadstatus

```bash
/container/print
```

Afbildningen downloades automatisk og udpakkes. Afvent, at downloaden fuldføres (status ændres til `stopped`).

#### 4. Start containeren

```bash
/container/start adguardvpn-cli
```

Tjek containerstatussen

```bash
/container/print
```

Containeren skal have `R`-flaget (RUNNING) i den første kolonne.

## Førstegangsopsætning og AdGuard VPN CLI-godkendelse

Containeren vil ved første opstart ikke kunne oprette forbindelse til VPN, da godkendelse kræves.

### 1. Åbn en shell inde i containeren

```bash
/container/shell adguardvpn-cli
```

### 2. Opsæt AdGuard VPN CLI

1. Log ind på kontoen

    Brug af AdGuard VPN til Linux kræver en AdGuard-konto.

    Tilmeld eller log ind via vores [websted](https://auth.adguardaccount.com/login.html) eller via Terminal.

    For at tilmelde eller logge ind, skriv:

    ```bash
    adguardvpn-cli login
    ```

    Bemærk: Mislykkes det at linke den binære til `/usr/local/bin`, brug den fulde filsti ved eksekvering af alle kommandoer. Eksempelvis `/opt/adguardvpn_cli/adguardvpn-cli login`

2. Opret forbindelse til VPN

    Vælg en VPN-serverlokation efter ønske.

    Generelt gælder det, at jo tættere på serveren befinder sig, jo hurtigere er forbindelsen.

    For at få vist tilgængelige lokationer, skriv:

    ```bash
    adguardvpn-cli list-locations
    ```

    For at oprette forbindelse til en bestemt lokation, skriv:

    ```bash
    adguardvpn-cli connect -l LO'KATIONSNAVN
    ```

    Erstat LOKATIONSNAVN med byen, landet eller ISO-koden på lokationen, der skal oprettes forbindelse til.

    For hurtig forbindelsesoprettelse, skriv:

    ```bash
    adguardvpn-cli connect
    ```

    AdGuard VPN vælger så den hurtigste lokation tilgængelig og husker den til fremtidige hurtige forbindelser.

3. Justering af indstillingerne

    Få en liste over alle tilgængelige AdGuard VPN-kommandoer og tilpas VPN-klienten efter behov.

    For at få vist alle kommandoer, skriv:

    ```bash
    adguardvpn-cli --help-all
    ```

    AdGuard VPN CLI opretter en tun0-grænseflade til VPN-tunnelering.

### 3. Afslut shellen

```bash
exit
```

### 4. Genstart containeren

```bash
/container/stop adguardvpn-cli
/container/start adguardvpn-cli
```

Efter genstarten opretter containeren automatisk forbindelse til VPN.

## Tjek, at VPN fungerer

### 1. Åbn container-shellen

```bash
/container/shell adguardvpn-cli
```

### 2. Tjek VPN-status

```bash
adguardvpn-cli status
```

:::note

For yderligere information om containeropsætning, netværk og alternative installationsmetoder, se den [officielle MikroTik Container-dokumentation](https://help.mikrotik.com/docs/spaces/ROS/pages/84901929/Container)

:::

## Known issue: unable to access local router interface when the VPN is active

When the VPN is enabled, you may be unable to access your local router's web interface using its local IP address (for example, `192.168.88.1`).

This happens because traffic destined for the local network is being routed through the VPN instead of your local gateway.

### Solution

Add a routing rule for your local subnet before the VPN routing rule. This ensures that requests to devices on your local network are handled by the main routing table and bypass the VPN.

For example, if your local network uses the `192.168.88.0/24` subnet, add the following rule before the VPN rule:

```text
Flags: X - DISABLED, I - INACTIVE; * - DEFAULT
 0    dst-address=192.168.88.0/24 action=lookup table=main

 1    ;;; VPN
      src-address=192.168.88.0/24 action=lookup table=via_vpn
```

The same approach applies to other private network ranges, such as `10.x.x.x` or `192.168.x.x`. Make sure that the rule directing local traffic to the `main` routing table is placed before the VPN routing rule.

After applying the change, you should be able to access your router and other devices on your local network while keeping the VPN enabled.

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
