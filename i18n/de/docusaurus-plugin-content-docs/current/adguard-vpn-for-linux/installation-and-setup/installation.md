---
title: Installation and removal
sidebar_position: 2
---

## Install AdGuard VPN for Linux

To install AdGuard VPN, type:

Release

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v

Beta-Version

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/beta/install.sh | sh -s -- -v

Nightly-Version

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/nightly/install.sh | sh -s -- -v

Geben Sie bei Bedarf Ihr Admin-Passwort ein.

Stimmen Sie der Verknüpfung zu `/usr/local/bin` durch Drücken der Taste 'Y' zu und warten Sie bis die Installation abgeschlossen ist.

:::note
You can verify the signature to prove it’s an official version of AdGuard VPN by using the `gpg` tool. [Read more on GitHub](https://github.com/AdguardTeam/AdGuardVPNCLI?tab=readme-ov-file#verify-releases)
:::

:::note
Sie können den AdGuard VPN für Linux-Docker-Container auch auf MikroTik-Routern mit RouterOS installieren und ausführen. For more information and detailed instructions, refer to [our dedicated guide](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/mikrotik/).
:::

## Uninstall AdGuard VPN for Linux

To uninstall AdGuard VPN, type:

Release

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v -u

Beta

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/beta/install.sh | sh -s -- -v -u

Nightly

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/nightly/install.sh | sh -s -- -v -u

If required, enter your admin password.

## Related articles

- [Login, connection, and update](/adguard-vpn-for-linux/installation-and-setup/login/)
- [Setting up on a router](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/)
