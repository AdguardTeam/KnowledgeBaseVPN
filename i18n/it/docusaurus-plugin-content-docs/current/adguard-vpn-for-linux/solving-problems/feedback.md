---
title: Invio di feedback
sidebar_position: 2
---

## Segnala un problema o suggerisci una funzionalità

Se hai trovato un errore in AdGuard VPN per Linux o desideri suggerire una nuova funzione, ecco come farlo:

- Compila il [modulo di riscontro](https://surveys.adguard.com/en/vpn_linux/form.html).
- [Crea un [problema su GitHub](https://github.com/AdguardTeam/AdGuardVPNCLI/issues/new/choose). Ma prima di farlo, controlla il [dispensario](https://github.com/AdguardTeam/AdGuardVPNCLI/issues?q=is%3Aissue) per problemi simili.

:::note

If you want to support the implementation of a new feature or bugfix, you can vote for it on GitHub. To vote, just react with some emoji.

:::

## Raccogli e invia i registri

1. Enable debug logging by typing:

    `adguardvpn-cli config set-debug-logging on`

2. Reproduce the problem and try to remember the exact time it occurred.

3. Wait a while, then archive the logs in the _Downloads_ or _Home_ folder by typing:

    `adguardvpn-cli export-logs`

    The logs will be downloaded by default to the application folder, the path to the logs will be written in the console.

4. Send the log file to [devteam@adguard.com](mailto:devteam@adguard.com). Includi l'ora dell'errore e allega un link al tuo problema su GitHub o il suo numero (appare come #numero accanto al titolo). Alternatively, you can upload the log file to Google Drive and share it with [devteam@adguard.com](mailto:devteam@adguard.com). Aggiungi il link del file al tuo problema su GitHub.

5. Disable debug logging by typing:

    `adguardvpn-cli config set-debug-logging off`

## Related articles

- [How to report a bug](/community-guides/report-a-bug/)
- [How to take a screenshot](/community-guides/take-screenshot/)
