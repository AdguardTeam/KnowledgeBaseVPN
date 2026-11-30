---
title: Senden von Feedback
sidebar_position: 2
---

## Ein Problem melden oder eine Funktion vorschlagen

If you’ve found a bug in AdGuard VPN for Linux or want to suggest a new feature, here’s how to do it:

- Fill out the [feedback form](https://surveys.adguard.com/en/vpn_linux/form.html).
- [Create a GitHub issue](https://github.com/AdguardTeam/AdGuardVPNCLI/issues/new/choose). But before you do, check the [repository](https://github.com/AdguardTeam/AdGuardVPNCLI/issues?q=is%3Aissue) for similar issues.

:::note

If you want to support the implementation of a new feature or bugfix, you can vote for it on GitHub. To vote, just react with some emoji.

:::

## Protokolle sammeln und versenden

1. Enable debug logging by typing:

    `adguardvpn-cli config set-debug-logging on`

2. Reproduce the problem and try to remember the exact time it occurred.

3. Wait a while, then archive the logs in the _Downloads_ or _Home_ folder by typing:

    `adguardvpn-cli export-logs`

    The logs will be downloaded by default to the application folder, the path to the logs will be written in the console.

4. Senden Sie die Protokolldatei an [devteam@adguard.com](mailto:devteam@adguard.com). Geben Sie den Zeitpunkt des Fehlers an und fügen Sie einen Link zu Ihrem GitHub-Problem oder dessen Nummer hinzu (sie erscheint als #Nummer neben dem Titel). Alternativ können Sie die Protokolldatei auf Google Drive hochladen und sie mit [devteam@adguard.com](mailto:devteam@adguard.com) teilen. Hängen Sie den Dateilink an Ihr GitHub-Problem an.

5. Disable debug logging by typing:

    `adguardvpn-cli config set-debug-logging off`

## Related articles

- [How to report a bug](/community-guides/report-a-bug/)
- [How to take a screenshot](/community-guides/take-screenshot/)
