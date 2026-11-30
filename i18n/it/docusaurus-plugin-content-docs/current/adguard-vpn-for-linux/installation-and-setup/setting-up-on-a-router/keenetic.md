---
title: Come impostare AdGuard VPN per Linux su un router Keenetic
sidebar_position: 2
---

:::info Requisiti di sistema

AdGuard VPN per Linux, conosciuto anche come AdGuard VPN CLI, richiede almeno 22MB di spazio libero sulla memoria integrata del router o su una chiavetta USB esterna dopo che sono stati installati i pacchetti necessari.

:::

## 1. Assicurati che SSH sia abilitato nel tuo router

Il client SSH è utilizzato per inviare i comandi al tuo router dal tuo computer.

Per eseguire il server SSH, Il componente di sistema _SSH server_ deve essere installato sul Keenetic. Puoi aggiungerlo dalla pagina _General system settings_ nella sezione _Component options_ cliccanto sul bottone _Compoent options_. Cerca per il server SSH e installalo. Questo aggiornerà il tuo sistema operativo Keenetic.

Una volta che il componente è stato installato, il server SSH sarà attivato in automatico.

Per vedere come impostare il server SSH per avere le migliori impostazioni di sicurezza, visita [la Wiki di Keenetic](https://help.keenetic.com/hc/en-us/articles/360000387189-SSH-remote-access-to-the-Keenetic-command-line).

## 2. Determinare l'indirizzo IP del tuo router

L'indirizzo IP di default per la maggior parte dei router è '192.168.1.1' oppure '192.168.0.1'. Se hai cambiato l'indirizzo IP o non sei sicuro, puoi trovarlo controllando la configurazione IP di un dispositivo connesso.

### Su Windows

1. Apri il Prompt dei comandi:

    ```bash
    ipconfig
    ```

2. Cerca la voce _Default Gateway_ sotto la tua connessione di rete attiva. Questo è l'indirizzo IP del tuo router.

### Su macOS e Linux

1. Su Linux, apri il Terminale ed esegui questo comando:

    ```bash
    ip route | grep default
    ```

    O questo su Mac:

    ```text
    route -n get default
    ```

2. Cerca la voce _Default_. L'indirizzo IP che vedi è l'indirizzo IP del tuo router.

<!-- comment -->

## 3. Usa un client SSH per connetterti al router

Ti servirà un client SSH. La maggior parte dei sistemi Linux e macOS vengono forniti con un client SSH pre-installato. Su Windows, puoi usare PowerShell, il client SSH integrato in Windows 10/11, o un'applicazione di terze parti come PuTTY.

### Client SSH integrato (Linux, macOS, Windows 10/11)

1. Apri il Terminale o PowerShell.

2. Esegui il comando SSH:

    ```bash
    ssh admin@192.168.1.1
    ```

    Sostituisci '192.168.1.1' con l'indirizzo IP del tuo router.

3. Se è la prima volta che ti connetti al router tramite SSH, vedrai un messaggio come questo:

    ```text
    L'autenticità dell'host '192.168.1.1 (192.168.1.1)' non può essere stabilita.
    La ECDSA key fingerprint è SHA256:...
    Sei sicuro di voler continuare la connessione (si/no/[fingerprint])?
    ```

    Digita 'si' e premi Invio.

4. Inserisci la password del tuo router quando richiesto. Il nome utente di default è 'root' e la password è 'keenetic'.

<!-- comment -->

### PuTTY (Windows 8 e precedenti)

1. Scarica ed installa PuTTY dal [sito ufficiale](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

2. Apri PuTTY.

3. Nel campo _Host name (o indirizzo IP)_, digita l'indirizzo IP del tuo router (ad es., '192.168.1.1')

4. Assicurati che _Connection type_ è impostati su SSH.

5. Premi _Open_.

6. Quando si apre il terminale, accedi. L'username di base è 'root' e la password di base è 'keenetic'.

Una volta acceduto, potrai usare una varietà di comandi per interagire con il tuo router basato su un sistema operativo Linux.

## 4. Installare OPKG Entware

Nei modelli Keenetic dotati di una porta USB(Escluso il Keenetic 4G), potrai utilizzare il gestore di pacchetti OPKG. Questo ti permette d'installare software di terze parti per ampliare le capacità del tuo router.

A partire dalla versione 3.7, alcuni modelli Keenetic, danno la possibilità di scrivere OPKG Entware alla partizione della memoria NAND [UBIFS](https://en.wikipedia.org/wiki/UBIFS) del router, cioè alla memoria interna del router. Segui i passaggi qui sotto per installare il pacchetto di sistema dalla repository Entware sulla chiavetta USB o sulla memoria interna del router.

### Come installare OPKG Entware su una chiavetta USB

È possibile installare i pacchetti OPKG sui modelli Keenetic con una porta USB che supportano le chiavette USB. Questi sono: KN-1010/1011, KN-1410, KN-1710/1711, KN-1810, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710.

Per istruzioni dettagliate visita [la Wiki ufficiale Keenetic](https://help.keenetic.com/hc/en-us/articles/360021214160-Installing-the-Entware-repository-package-system-on-a-USB-drive).

### Come installare OPKG Entware sulla memoria interna del router

Questo metodo funziona sui seguenti modelli: KN-1010/1011, KN-1810/1811, KN-1910, KN-2010, KN-2110, KN-2310, KN-2410, KN-2510, KN-2610, KN-2710, KN-3810, KN-3610 con la versione del KeeneticOS al 3.7 o successive.

Per istruzioni dettagliate visita [la Wiki ufficiale Keenetic](https://help.keenetic.com/hc/en-us/articles/360021888880-Installing-OPKG-Entware-in-the-router-s-internal-memory).

Se il tuo router non supporta l'installazione di pacchetti sulla memoria interna, segui le istruzioni sul come farlo tramite chiavetta USB.

## 5. Installare AdGuard VPN CLI

Nel tuo client SSH, esegui il seguente codice per installare i pacchetti richiesti per AdGuard VPN CLI:

```bash
opkg install curl sudo ca-certificates
```

Vai a alla cartella '/opt' scrivendo 'cd /opt' ed esegui il comando d'installazione di AdGuard VPN CLI:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

Quanto ti viene chiesto "Would you like to link the binary to '/usr/local/bin?", rispondi con 'n' ed esegui questo comando:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

## 6. Impostare AdGuard VPN CLI

1. Accedi al tuo account

    Per utilizzare AdGuard VPN per Linux, ti serve un account AdGuard. Puoi registrarti o accedere tramite il nostro [sito web](https://auth.adguardaccount.com/login.html) oppure all'interno del terminale.

    Prima di accedere, vai al Terminale e controlla che sei all'interno dell'interfaccia shell corretta. Se riesci a vedere il seguente testo:

    ```text
    KeeneticOS version 4.01.C.7.0-1, copyright (c) 2010-2024 Keenetic Ltd.

    THIS SOFTWARE IS A SUBJECT OF KEENETIC LIMITED END-USER LICENCE AGREEMENT. BY USING IT YOU AGREE ON TERMS AND CONDITIONS HEREOF. FOR MORE INFORMATION PLEASE CHECK https://keenetic.com/legal
    ```

    Esegui il seguento comando per uscire ed accedere alla shell necesaria per i seguenti passaggi:

    ```bash
    exec sh
    ```

    Se vedi il seguente testo, puoi conitnuare con il setup:

    ```bash
    BusyBox v1.36.1 (2024-08-08 16:11:23 UTC) built-in shell (ash)

    / #
    ```

    Per i router Keenetic, importa il certificato SSL e crea una cartella per la directory utente. Di base, potrebbe essere salvato in una cartella temporanea, e potresti perdere le impostazioni dopo un riavvio. Esegui come comando prima di ogni nuova sessione e prima di tutilizzare AdGuard VPN CLI:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    ```

    Per registrarti o accedere, scrivi:

    ```bash
    adguardvpn-cli login
    ```

2. Connessione alla VPN

    Seleziona la posizione del server VPN più adatta alle tue esigenze.

    In generale, il server più vicino a te, è quello con la connessione più veloce.

    Per vedere tutte le posizioni disponibili, scrivi:

    ```bash
    adguardvpn-cli list-locations
    ```

    Per connetterti ad una posizione specifica, scrivi:

    ```bash
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Rimpiazza  `LOCATION_NAME` con la città, nazione, o codice ISO del posto a cui vuoi connetterti.

    Per la connessione veloce, scrivere:

    ```bash
    adguardvpn-cli connect
    ```

    AdGuard VPN sceglierà il posto con il minor ping e lo memorizzerà per tutte le future connessioni veloci.

3. Regolare le impostazioni

    Ottieni una lista di tutti i comandi disponibili per AdGuard VPN e personalizza il client VPN alle tue necessità.

    Per vedere tutti i comandi, scrivi:

    ```bash
    adguardvpn-cli --help-all
    ```

4. Inserire "yes" quando richiesto: “Would you like to set default routes in TUN mode?”

AdGuard VPN CLI creerà un'interfaccia tun0 per il tunneling VPN.

## 7. Creare regole di firewall

Questa procedura serve a configurare le regole del firewall su un router Keenetic per instradare il traffico attraverso la VPN di AdGuard.

1. **Installa `iptables` eseguendo questo comando tramite SSH:**

    ```bash
    opkg install iptables
    ```

    Questa riga installa il pacchetto `iptables`, uno strumento per la gestione delle regole di filtraggio dei pacchetti di rete sui sistemi Linux.

2. **Crea un nuovo script di shell eseguendo il seguente comando:**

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

    E rendilo eseguibile:

    ```bash
    chmod +x /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    ```

    Se disponi di altre interfacce brX, assicurati d'includere anch’esse nello script per instradare il loro traffico. In alternativa, assicurati di specificare una regola d'instradamento diversa per quelle interfacce.

In questo modo verrà creato un nuovo script di shell denominato `001-adguardvpn.sh` nella directory `/opt/etc/ndm/netfilter.d/`, dove solitamente vengono memorizzati gli script relativi alla rete su un router Keenetic.

Lo script crea una regola personalizzata del firewall per garantire che il traffico proveniente dalla LAN (`br0`) venga instradato attraverso l'interfaccia VPN di AdGuard (`tun0`). Per prima cosa elimina eventuali regole precedenti relative a questa configurazione, quindi imposta nuove regole per indirizzare il traffico in modo appropriato.

## 8. Configurare l’avvio automatico di AdGuard VPN CLI

Lo script riportato di seguito è progettato per stabilire automaticamente una connessione VPN tramite AdGuard VPN sul router Keenetic non appena l'interfaccia WAN diventa disponibile (ad esempio, dopo un riavvio o una riconnessione a Internet).

Esegui il seguente comando:

```bash
cat << E0F > /opt/etc/ndm/wan.d/001-adguardvpn.sh
#!/opt/bin/sh
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
/opt/adguardvpn_cli/adguardvpn-cli connect &
exit 0
E0F
```

E rendilo eseguibile:

```bash
chmod +x /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

Lo script denominato `001-adguardvpn.sh` verrà salvato nella directory `/opt/etc/ndm/wan.d/`.

Avvierà AdGuard VPN non appena si stabilirà una connessione a Internet.

Riavvia il router per completare la configurazione.

Congratulazioni! Ora disponi di un router protetto con AdGuard VPN.

Se desideri disattivare l'avvio automatico di AdGuard VPN, devi eliminare lo script che lo attiva. Per farlo, esegui il seguente comando:

```bash
rm /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
