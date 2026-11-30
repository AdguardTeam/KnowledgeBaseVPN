---
title: Installation et désinstallation
sidebar_position: 2
---

## Installer AdGuard VPN pour Linux

Pour installer AdGuard VPN, saisissez :

Version

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v

Bêta

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/beta/install.sh | sh -s -- -v

Nightly

    curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/nightly/install.sh | sh -s -- -v

Si nécessaire, saisissez votre mot de passe administrateur.

Acceptez de lier le binaire à `/usr/local/bin` en appuyant sur `y` et attendez la fin de l'installation.

:::note
Vous pouvez vérifier la signature pour prouver qu'il s’agit d’une version officielle d’AdGuard VPN en utilisant l’outil `gpg`. [En savoir plus sur GitHub](https://github.com/AdguardTeam/AdGuardVPNCLI?tab=readme-ov-file#verify-releases)
:::

:::note
Vous pouvez également installer et exécuter le conteneur Docker d'AdGuard VPN pour Linux sur les routeurs MikroTik équipés de RouterOS. For more information and detailed instructions, refer to [our dedicated guide](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/mikrotik/).
:::

## Désinstaller AdGuard VPN pour Linux

Pour désinstaller AdGuard VPN, saisissez :

Stable

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v -u

Bêta

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/beta/install.sh | sh -s -- -v -u

Nightly

    curl -SsL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/nightly/install.sh | sh -s -- -v -u

Si nécessaire, saisissez votre mot de passe administrateur.

## Related articles

- [Login, connection, and update](/adguard-vpn-for-linux/installation-and-setup/login/)
- [Setting up on a router](/adguard-vpn-for-linux/installation-and-setup/setting-up-on-a-router/)
