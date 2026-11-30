---
title: Exclusions
sidebar_position: 5
---

La fonctionnalité _Exclusions_ vous permet de décider quels domaines doivent être exclus du routage VPN. Cette fonctionnalité est pratique lorsque vous n'avez pas besoin que le VPN fonctionne pour certains sites web, car elle vous évite d'avoir à activer et désactiver constamment le VPN.

Tout comme dans AdGuard VPN pour les autres plateformes, dans AdGuard VPN pour Linux vous pouvez utiliser les Exclusions selon deux modes : Général (le VPN est activé pour tous les domaines, sauf ceux figurant dans la liste des exclusions) et Sélectif (le VPN est activé uniquement pour les domaines figurant dans la liste des exclusions).

:::note

Chaque mode a sa propre liste d'exclusions.

:::

![Exclusions](https://cdn.adguard-vpn.com/blog/new/m6pkdVPN-CLI-exclusions.png)

## Comment utiliser

Pour voir toutes les commandes liées aux exclusions, saisissez :

    adguardvpn-cli site-exclusions -h

Pour ajouter un domaine à la liste d'exclusions du mode actuel, saisissez :

    adguardvpn-cli site-exclusions add %domain_name%

:::tip

Formats d'entrée pris en charge : `domain.com`, `sub.domain.com`, `www.domain.com`. Pour ajouter deux exclusions ou plus à la fois, listez-les en les séparant par des espaces. Utilisez des guillemets doubles pour les caractères génériques : `"*.domain.com"`

Exemple de commande : `adguardvpn-cli site-exclusions add www.google.com`

:::

Pour supprimer un domaine de la liste des exclusions, tapez :

    adguardvpn-cli site-exclusions remove %domain_name%

Pour afficher la liste d’exclusion actuelle, saisissez :

    adguardvpn-cli site-exclusions show

Pour supprimer toutes les exclusions, saisissez :

    adguardvpn-cli site-exclusions clear

Pour changer de mode d'Exclusions, saisissez :

    adguardvpn-cli site-exclusions mode %mode_name%

(Ou vous pouvez simplement vérifier le mode actuel à l'aide de `adguardvpn-cli site-exclusions mode`)

où %mode_name% est `general` ou `selective`.

:::note

Les commandes listées ci-dessus (`add`, `remove`, `show`, `clear`) s'appliquent à la liste d'exclusions du mode actuel. Pour exécuter une commande pour un mode spécifique, ajoutez `--for-mode %mode_name% type`, par exemple :

    adguardvpn-cli site-exclusions add %domain_name% --for-mode %mode_name%

:::

## Related articles

- [VPN modes: TUN and SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
