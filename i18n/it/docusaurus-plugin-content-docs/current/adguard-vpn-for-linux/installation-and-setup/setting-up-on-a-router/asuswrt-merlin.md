---
title: Come impostare AdGuard VPN per Linux su un router Asuswrt-Merlin
sidebar_position: 4
---

:::info Requisiti di sistema

1. AdGuard VPN CLI richiede almeno 22 MB di spazio di archiviazione gratuito sul disco del router o su un'unità USB esterna dopo aver installato i pacchetti necessari.
2. **Firmware Asuswrt-Merlin**: Assicurati che il tuo router stia eseguendo il firmware Asuswrt-Merlin.
3. **Unità USB**: un'unità USB formattata in un file system nativo di Linux (ext2, ext3 o ext4). Seguiremo il processo di formattazione in questa guida.

:::

## 1. Determina l'indirizzo IP del tuo router

L'indirizzo IP predefinito per la maggior parte dei router è `192.168.1.1` o `192.168.0.1`. Se hai cambiato l'indirizzo IP o se non sei sicuro, puoi trovarlo controllando la configurazione IP su un dispositivo connesso.

### Per Windows

1. Apri il prompt dei comandi:

    ```bash
    ipconfig
    ```

2. Cerca _Ingresso predefinito_ sotto la tua connessione di rete attiva. Questo è l'indirizzo IP del tuo router.

### Su Mac/Linux

1. Apri il Terminale e esegui questo comando per Linux:

    ```bash
    ip route | grep default
    ```

    Oppure questo per Mac:

    ```bash
    route -n get default
    ```

2. Cerca la voce _default_. L'indirizzo IP accanto a essa è l'indirizzo IP del router.

<!-- comment -->

## 2. Assicurati che gli script SSH e JFFS personali siano abilitati sul router

Prima di tutto, assicurati che l'accesso SSH sia abilitato sul tuo router. Questa impostazione si trova di solito nell'interfaccia web del router. Saranno usati codici personalizzati JFFS per impostare le regole di routing.

1. Accedi all'interfaccia web. Di solito è accessibile tramite un browser web a [`http://192.168.1.1`](http://192.168.1.1/). Altrimenti, sostituisci [`192.168.1.1`](http://192.168.1.1/) con l'indirizzo IP del tuo router.

2. Scorri verso il basso per _Impostazioni avanzate_, _Amministrazione_ → _Sistema_.

3. Scorri su _Servizio_, clicca _Abilita SSH_ → _LAN_.

4. Seleziona _22_ in _Porta_ e _Sì_ in _Consenti accesso con parola d'accesso_.

5. Vai fino a _partizione JFFS2 persistente_ e abilita _codice e configurazioni personalizzati JFFS_.

6. Clicca _Applica_ in fondo alla pagina.

<!-- comment -->

## 3. Usa un client SSH per connetterti al router

Avrai bisogno di un client SSH. La maggior parte dei sistemi Linux e macOS è dotata di un client SSH preinstallato. Per Windows, puoi usare PowerShell, il client SSH integrato in Windows 10/11, o un'applicazione di terze parti come PuTTY.

### Client SSH integrato (Linux, macOS e Windows 10/11)

1. Apri Terminale o PowerShell.
2. Esegui il comando SSH:

    ```bash
    ssh admin@192.168.1.1
    ```

    Sostituisci `192.168.1.1` con l'indirizzo IP del tuo router e `admin` con il tuo nome utente di amministratore.

3. Se questa è la tua prima volta che ti connetti al router tramite SSH, vedrai un messaggio come questo:

    ```text
    L'autenticità dell'host '192.168.1.1 (192.168.1.1)' non può essere stabilita.
    L'impronta della chiave ECDSA è SHA256:…
    Sei sicuro di voler continuare a connetterti (sì/no/[impronta])?
    ```

    Digita `yes` e premi Invio.

4. Inserisci la parola d'accesso del router quando richiesto. Il nome utente e la parola d'accesso per il login SSH sono gli stessi delle credenziali dell'amministratore.

<!-- comment -->

### PuTTY (Windows antecedente la versione 10)

1. Scarica e installa PuTTY da [sito web ufficiale](https://www.putty.org/).
2. Apri PuTTY.
3. Nel campo _Nome host (o indirizzo IP)_, inserisci l'indirizzo IP del tuo router (ad es., `192.168.1.1`).
4. Assicurati che il _tipo di connessione_ sia impostato su SSH.
5. Clicca Apri\*.
6. Quando si apre la finestra del Terminale, inserisci le credenziali del router. Il nome utente e la parola d'accesso per il login SSH sono gli stessi delle credenziali dell'amministratore.

<!-- comment -->

## 4. Installa Entware usando SSH

Una volta acceduto al tuo client SSH, puoi usare vari comandi per interagire con il sistema operativo basato su Linux del router. Per procedere, sarà necessario installare il gestore OPKG Entware. Consente di installare pacchetti software di terze parti per espandere le capacità del router. Salta al passaggio successivo se lo hai già installato.

Nota che non puoi usare sia Optware (un'alternativa obsoleta) che Entware allo stesso tempo.

Il DownloadMaster di Asus è basato su Optware e quindi non è compatibile con Entware. Dovrai disinstallare DownloadMaster e guardare le alternative fornite da Entware.

Dopo la disinstallazione, assicurati che la directory `asusware.arm` o `asusware.*` sulla partizione del disco montato sia eliminata. Altrimenti, Entware non funzionerà correttamente. Dopo aver disinstallato DownloadMaster, assicurati che il router sia riavviato.

Dovrai collegare un'unità USB formattata in un file system nativo di Linux (ext2, ext3 o ext4). Per formattare un disco, usare amtm. Collega un disco USB al tuo router, poi avvia amtm con:

```bash
amtm
```

Usa questa opzione per formattare un disco e montarlo sul router:

```bash
fd
```

Segui il processo di formattazione e seleziona le opzioni raccomandate. Tutti i file saranno eliminati dal disco USB. Affinché questo approntamento funzioni, il disco USB deve rimanere sempre connesso.

Dopo aver montato l'USB, il router si riavvierà. Per avviare il processo di installazione, ricollegati prima al tuo router tramite SSH.

Lancia quindi l'app amtm semplicemente eseguendo:

```bash
amtm
```

Il menu' ti offrirà l'opzione `ep` per avviare l'installazione di Entware.

Se stai usando una versione del firmware precedente alla 384,15 (o 384.13_4 per il RT-AC87U e RT-AC3200), allora avvia l'installazione eseguendo invece il seguente comando.

```bash
entware-setup.sh
```

Se il codice entware-setup.sh non viene trovato, scarica ed esegui il seguente codice per installare Entware:

```bash
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```

Esci da amtm premendo `e`.

## 5. Installa AdGuard VPN CLI

Aggiorna le liste dei pacchetti:

```bash
opkg update
```

Installa i pacchetti necessari:

```bash
opkg install curl ca-certificates
```

Vai alla cartella /opt eseguendo `cd /opt` e avvia il codice di installazione di AdGuardVPN CLI:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

Alla domanda "Vuoi collegare il binario a `/usr/local/bin?`", rispondi `y`. Se non riuscito a collegare il binario, esegui questa riga:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

Importa il certificato SSL e il modulo tun e imposta una cartella alternativa per la directory dell'utente. Per impostazione predefinita, sarà memorizzato in /tmp e perderai le tue impostazioni dopo un riavvio. Esegui questo prima di ogni nuova sessione.

```bash
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
modprobe tun
```

## 6. Appronta AdGuard VPN CLI

1. Accedi al tuo profilo

    Per usare AdGuard VPN per Linux, devi avere un profilo AdGuard.

    You can sign up on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    Per iscriversi o accedere, digita:

    ```jsx
    adguardvpn-cli login
    ```

2. Connettiti alla VPN

    Seleziona un luogo del server VPN che soddisfi al meglio le tue esigenze.

    In generale, più il server è vicino, più è veloce la connessione.

    Per vedere i luoghi disponibili, digita:

    ```jsx
    adguardvpn-cli list-locations
    ```

    Per connettersi a un luogo specifico, digita:

    ```jsx
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Sostituisci **LOCATION_NAME** con la città, il paese o il codice ISO del luogo al quale vuoi connetterti.

    Per la connessione rapida digita:

    ```jsx
    adguardvpn-cli connect
    ```

    AdGuard VPN sceglierà il luogo più veloce disponibile e lo ricorderà per future connessioni rapide.

    Inserire "yes" quando richiesto: “Would you like to set default routes in TUN mode?”

    AdGuard VPN CLI creerà un'interfaccia tun0 per il tunneling VPN.

3. Modifica le tue impostazioni

    Ottieni una lista di tutti i comandi AdGuard VPN disponibili e personalizza AdGuard in base alle tue esigenze.

    Per visualizzare tutti i comandi, digitare:

    ```jsx
    adguard-cli --help-all
    ```

<!-- comment -->

## 7. Configura le regole del firewall e l'avvio automatico per AdGuard VPN

Questo passaggio configura le regole del firewall su un router Asuswrt-Merlin per instradare il traffico attraverso AdGuard VPN.

1. Crea un nuovo script eseguendo il seguente comando:

    ```bash
    cat << 'EOF' > /jffs/scripts/wan-event
    #!/bin/sh

    if [ "$2" = "connesso" ]; then
        export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
        export HOME=/opt/home/admin
        modprobe tun
        /opt/adguardvpn_cli/adguardvpn-cli connetti &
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

    E rendilo eseguibile:

    ```bash
    chmod a+rx /jffs/codici/wan-event
    ```

    Se hai più interfacce brX, assicurati di includerle anche nello script per instradare il loro traffico. In alternativa, assicurati di specificare una regola di routing diversa per tali interfacce.

    Questo script garantirà che tutto il traffico passi attraverso il tunnel VPN. Dopo il riavvio o la riconnessione a Internet, AdGuard VPN si connetterà automaticamente all'ultima posizione utilizzata.

2. Riavvia il tuo router per completare l'approntamento.

    Congratulazioni! Ora hai un router protetto con AdGuard VPN.

    Se vuoi accedere nuovamente al router tramite SSH per inviare comandi ad AdGuard VPN, assicurati prima di eseguire quanto segue:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    modprobe tun
    ```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
