---
title: Installazione e rimozione
sidebar_position: 2
---

## Installazione AdGuard VPN per Linux

Per installare AdGuard VPN, digita:

Versione

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v

Beta

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/beta/install.sh | sh -s -- -v

Nightly

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/nightly/install.sh | sh -s -- -v

Se necessario, inserisci la password di amministratore.

Accetta il link del binario a '/usr/local/bin' premendo 'y' e aspetta che l'installazione sia completa.

:::note
Puoi verificare la firma per verificare che sia una versione ufficiale di AdGuard VPN utilizzando lo strumento 'gpg'. [Approfondisci su GitHub](https://github.com/AdguardTeam/AdGuardVPNCLI?tab=readme-ov-file#verify-releases)
:::

:::note
Puoi anche installare ed eseguire il container Docker AdGuard VPN per Linux sui router MikroTik con RouterOS. For more information and detailed instructions, refer to [our dedicated guide](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/mikrotik/).
:::

## Disinstallare AdGuard VPN per Linux

Per disinstallare AdGuard VPN, digita:

Release

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v -u

Beta

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/beta/install.sh | sh -s -- -v -u

Nightly

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/nightly/install.sh | sh -s -- -v -u

Se necessario, inserisci la password dell'amministratore.

## Related articles

- [Login, connection, and update](/adguard-vpn-for-linux/installation-and-setup/login/)
- [Setting up on a router](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/)
