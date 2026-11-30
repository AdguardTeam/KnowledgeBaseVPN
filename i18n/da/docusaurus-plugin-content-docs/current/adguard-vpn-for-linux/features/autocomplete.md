---
title: Kommandolinjefærdiggørelse
sidebar_position: 8
---

For at gøre navigering gennem forskellige, og nogle gange ret lange kommandoer, nemmere, kan funktionen kommandolinjefærdigørelse bruges.

For at aktivere den, se bash-completion tipset, der vises efter installation/opdatering af AdGuard VPN til Linux:

![bash-completion hint](https://cdn.adguard-vpn.com/blog/new/6x3djbash-completion-hint.png)

Aktiverede man ikke færdiggørelser under installationen og ønsker at gøre det senere, redigér da shell-opsætningsfilen, der typisk findes i hjemmemappen, f.eks. `~/.bashrc` eller `~/.zshrc`, og tilføj flg. linje. Stien skal dog opdatere, såfrem en anden outputmappe blev valgt under installationen.

```sh
[ -s "/opt/adguardvpn_cli/bash-completion.sh" ] && \. "/opt/adguardvpn_cli/bash-completion.sh"
```

To use the feature, just start typing the command you want and hit the Tab ↹ key — the command will automatically complete with a necessary word or will show a choice of completion options.

![bash-completion locations command](https://cdn.adguard-vpn.com/blog/new/1g4nhVPN-CLI-autocomplete.png)

## Related articles

- [Installation and removal](/adguard-vpn-for-linux/installation-and-setup/installation/)
