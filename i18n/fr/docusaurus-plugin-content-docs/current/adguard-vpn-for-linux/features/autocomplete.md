---
title: Complétion en ligne de commande
sidebar_position: 8
---

Pour faciliter la navigation parmi les différentes commandes, parfois assez longues, vous pouvez utiliser la fonctionnalité de complétion en ligne de commande.

Pour l'activer, consultez l'indication de bash-completion qui s'affiche après l'installation ou la mise à jour d'AdGuard VPN pour Linux :

![indication de bash-completion](https://cdn.adguard-vpn.com/blog/new/6x3djbash-completion-hint.png)

Si vous n'avez pas activé la complétion lors de l'installation et que vous souhaitez le faire ultérieurement, modifiez le fichier de configuration de votre shell, généralement situé dans votre répertoire personnel, comme `~/.bashrc` ou `~/.zshrc`, et ajoutez la ligne suivante. Vous devrez mettre à jour le chemin si vous avez choisi un répertoire de sortie différent lors de l'installation.

```sh
[ -s "/opt/adguardvpn_cli/bash-completion.sh" ] && \. "/opt/adguardvpn_cli/bash-completion.sh"
```

Pour utiliser cette fonctionnalité, commencez simplement à taper la commande souhaitée et appuyez sur la touche Tab ↹ : la commande se complétera automatiquement avec le mot nécessaire ou affichera un choix d'options de complétion.

![commande locations avec bash-completion](https://cdn.adguard-vpn.com/blog/new/1g4nhVPN-CLI-autocomplete.png)

## Related articles

- [Installation and removal](/adguard-vpn-for-linux/installation-and-setup/installation/)
