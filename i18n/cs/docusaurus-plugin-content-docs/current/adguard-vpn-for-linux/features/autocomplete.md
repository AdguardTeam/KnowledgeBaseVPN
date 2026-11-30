---
title: Doplňování příkazového řádku
sidebar_position: 8
---

Chcete-li si usnadnit orientaci v různých a někdy docela dlouhých příkazech, můžete použít funkci doplňování příkazového řádku.

Chcete-li to povolit, podívejte se na nápovědu bash-completion, která se zobrazí po instalaci nebo aktualizaci AdGuard VPN pro Linux:

![bash-completion hint](https://cdn.adguard-vpn.com/blog/new/6x3djbash-completion-hint.png)

Pokud jste během instalace neaktivovali doplňování a chcete tak učinit později, upravte konfigurační soubor shell, který se obvykle nachází ve vašem domovském adresáři, například `~/.bashrc` nebo `~/.zshrc`, a přidejte následující řádek. Pokud jste během instalace zvolili jiný výstupní adresář, budete muset aktualizovat cestu.

```sh
[ -s "/opt/adguardvpn_cli/bash-completion.sh" ] && \. "/opt/adguardvpn_cli/bash-completion.sh"
```

To use the feature, just start typing the command you want and hit the Tab ↹ key — the command will automatically complete with a necessary word or will show a choice of completion options.

![bash-completion locations command](https://cdn.adguard-vpn.com/blog/new/1g4nhVPN-CLI-autocomplete.png)

## Related articles

- [Installation and removal](/adguard-vpn-for-linux/installation-and-setup/installation/)
