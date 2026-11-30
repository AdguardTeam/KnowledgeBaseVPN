---
title: Low-level settings
sidebar_position: 6
---

## Come trovare le impostazioni di basso livello

:::caution

Modificare le _Impostazioni di basso livello_ può causare problemi con le prestazioni di AdGuard VPN, interrompere la connessione alla rete globale o compromettere sicurezza e riservatezza. Questa sezione dovrebbe essere aperta soltanto se sai cosa stai facendo, o se ti è stato richiesto di farlo dal nostro gruppo di assistenza.

:::

Per accedere alle _Impostazioni di Basso Livello_, apri l'app di AdGuard VPN e tocca sull'icona dell'ingranaggio nell'angolo inferiore destro dello schermo. Quindi, scegli _Generale_ → _Avanzate_ → _Impostazioni di Basso Livello_.

## Impostazioni di basso livello

Di seguito elenchiamo tutte le impostazioni di basso livello disponibili in AdGuard VPN per Android e spieghiamo cosa fanno. Ti esortiamo ancora una volta a non manomettere queste impostazioni alla cieca, anche se hai letto questa guida. Trattala come un promemoria per quando sai cosa stai facendo ma vuoi ripassare le specifiche.

### Protocollo AdGuard VPN

AdGuard VPN utilizza TrustTunnel — un protocollo VPN attuale e open-source sviluppato da noi e disponibile per chiunque da usare, controllare e implementare. [Visita il sito web](https://trusttunnel.org/) per scoprire come funziona e perché è diverso dai protocolli VPN tradizionali.

### Include Wi-Fi gateway in VPN routes

If this setting is enabled, the gateway IP addresses will be added to VPN routes when on Wi-Fi.

Se la disabiliti, allora la configurazione del percorso (intervalli IP che sono filtrati) sarà modificata. L'ingresso Wi-Fi della rete dedicata a cui l'utente è connesso sarà escluso e, pertanto, non sarà soggetto a filtraggio.

Questa impostazione è abilitata per impostazione predefinita.

### Cattura pacchetti (PCAP)

Se quest'impostazione è abilitata, AdGuard VPN creerà un file `.pcap` con un timestamp per il suo nome (ad esempio, `1682599851461.pcap`) nella cartella della cache dell'app. Questo file elenca tutti i pacchetti di rete trasferiti tramite la VPN ed è analizzabile con il [programma Wireshark](https://www.wireshark.org/).

### Controllore

Il controllore monitora lo stato del processo VPN per verificare se ci sono problemi a esso correlati. Quando abilitato, AdGuard VPN si proteggerà da app aggressive di risparmio batteria che altrimenti potrebbero interromperlo.

### Versione IP preferita

Qui puoi impostare gli indirizzi del punto finale. There are three options: IPv4, IPv6, or IPv4 and IPv6 (if your device supports both).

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
