---
title: Indsendelse af feedback
sidebar_position: 2
---

## Anmeld et problem eller foreslå en funktionalitet

If you’ve found a bug in AdGuard VPN for Linux or want to suggest a new feature, here’s how to do it:

- Fill out the [feedback form](https://surveys.adguard.com/en/vpn_linux/form.html).
- [Create a GitHub issue](https://github.com/AdguardTeam/AdGuardVPNCLI/issues/new/choose). But before you do, check the [repository](https://github.com/AdguardTeam/AdGuardVPNCLI/issues?q=is%3Aissue) for similar issues.

:::note

Vil man støtte implementeringen af en ny funktion eller fejlrettelse, kan der stemme på den på GitHub. For at stemme, reagér blot med en emoji.

:::

## Indsamling og indsendelse af logger

1. Enable debug logging by typing:

    `adguardvpn-cli config set-debug-logging on`

2. Reproduce the problem and try to remember the exact time it occurred.

3. Wait a while, then archive the logs in the _Downloads_ or _Home_ folder by typing:

    `adguardvpn-cli export-logs`

    The logs will be downloaded by default to the application folder, the path to the logs will be written in the console.

4. Indsend logfilen til <devteam@adguard.com>. Angiv tidspunktet for fejlen, og vedhæft et link til GitHub-problematikken eller dens nummer (angivet som #number ved siden af titlen). Alternativt kan logfilen uploades til Google Drev og deles med <devteam@adguard.com>. Føj fillinket til GitHub-problematikken.

5. Disable debug logging by typing:

    `adguardvpn-cli config set-debug-logging off`

## Related articles

- [How to report a bug](/community-guides/report-a-bug/)
- [How to take a screenshot](/community-guides/take-screenshot/)
