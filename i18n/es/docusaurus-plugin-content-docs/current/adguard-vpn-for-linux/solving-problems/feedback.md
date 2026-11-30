---
title: Enviando feedback
sidebar_position: 2
---

## Cómo reportar un problema o sugerir una funcionalidad

Si has encontrado un error en AdGuard VPN para Linux o quieres sugerir una nueva función, aquí te explicamos cómo hacerlo:

- Rellena el [formulario de comentarios](https://surveys.adguard.com/en/vpn_linux/form.html).
- [Crea un GitHub issue](https://github.com/AdguardTeam/AdGuardVPNCLI/issues/new/choose). Pero antes de hacerlo, consulta el [repositorio](https://github.com/AdguardTeam/AdGuardVPNCLI/issues?q=is%3Aissue) para problemas similares.

:::note

If you want to support the implementation of a new feature or bugfix, you can vote for it on GitHub. To vote, just react with some emoji.

:::

## Cómo recopilar y enviar registros

1. Enable debug logging by typing:

    `adguardvpn-cli config set-debug-logging on`

2. Reproduce the problem and try to remember the exact time it occurred.

3. Wait a while, then archive the logs in the _Downloads_ or _Home_ folder by typing:

    `adguardvpn-cli export-logs`

    The logs will be downloaded by default to the application folder, the path to the logs will be written in the console.

4. Send the log file to [devteam@adguard.com](mailto:devteam@adguard.com). Incluye la hora del error y adjunta un enlace a tu issue de GitHub o su número (aparece como #número junto cerca del título). Alternatively, you can upload the log file to Google Drive and share it with [devteam@adguard.com](mailto:devteam@adguard.com). Agrega el enlace del archivo a tu problema de GitHub.

5. Disable debug logging by typing:

    `adguardvpn-cli config set-debug-logging off`

## Related articles

- [How to report a bug](/community-guides/report-a-bug/)
- [How to take a screenshot](/community-guides/take-screenshot/)
