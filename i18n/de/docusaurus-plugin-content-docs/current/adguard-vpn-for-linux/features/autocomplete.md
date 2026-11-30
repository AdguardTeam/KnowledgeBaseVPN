---
title: Befehlszeilenvervollständigung
sidebar_position: 8
---

Um die Navigation durch verschiedene und manchmal recht lange Befehle zu erleichtern, können Sie die Funktion zur Vervollständigung der Befehlszeile verwenden.

Um sie zu aktivieren, lesen Sie den Hinweis zur Bash-Vervollständigung, der nach der Installation oder Aktualisierung von AdGuard VPN für Linux angezeigt wird:

![bash-completion hint](https://cdn.adguard-vpn.com/blog/new/6x3djbash-completion-hint.png)

Wenn das Vervollständigen während der Installation nicht aktiviert wurde und Sie dies später nachholen möchten, bearbeiten Sie Ihre Shell-Konfigurationsdatei, die sich in der Regel in Ihrem Home-Verzeichnis befindet, z. B. `~/.bashrc` oder `~/.zshrc`, und fügen Sie die folgende Zeile hinzu. Sie müssen den Pfad aktualisieren, wenn Sie während der Installation ein anderes Ausgabeverzeichnis ausgewählt haben.

```sh
[ -s "/opt/adguardvpn_cli/bash-completion.sh" ] && \. "/opt/adguardvpn_cli/bash-completion.sh"
```

To use the feature, just start typing the command you want and hit the Tab ↹ key — the command will automatically complete with a necessary word or will show a choice of completion options.

![bash-completion locations command](https://cdn.adguard-vpn.com/blog/new/1g4nhVPN-CLI-autocomplete.png)

## Related articles

- [Installation and removal](/adguard-vpn-for-linux/installation-and-setup/installation/)
