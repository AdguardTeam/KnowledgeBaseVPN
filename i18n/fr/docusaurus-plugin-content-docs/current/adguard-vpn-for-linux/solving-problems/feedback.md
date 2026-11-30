---
title: Envoi de commentaires
sidebar_position: 2
---

## Signalisation de problèmes ou suggestion d'une fonctionnalité

Si vous avez trouvé un bug dans AdGuard VPN pour Linux ou souhaitez suggérer une nouvelle fonctionnalité, voici comment procéder :

- Remplissez le [formulaire de commentaires](https://surveys.adguard.com/en/vpn_linux/form.html).
- [Créer un ticket GitHub](https://github.com/AdguardTeam/AdGuardVPNCLI/issues/new/choose). Mais avant cela, consultez le [dépôt](https://github.com/AdguardTeam/AdGuardVPNCLI/issues?q=is%3Aissue) pour voir s'il existe des problèmes similaires.

:::note

If you want to support the implementation of a new feature or bugfix, you can vote for it on GitHub. To vote, just react with some emoji.

:::

## Comment collecter et envoyer les journaux

1. Enable debug logging by typing:

    `adguardvpn-cli config set-debug-logging on`

2. Reproduisez le problème et essayez de vous souvenir du moment exact où il s’est produit.

3. Wait a while, then archive the logs in the _Downloads_ or _Home_ folder by typing:

    `adguardvpn-cli export-logs`

    The logs will be downloaded by default to the application folder, the path to the logs will be written in the console.

4. Send the log file to [devteam@adguard.com](mailto:devteam@adguard.com). Indiquez la date de l'erreur et joignez un lien vers votre problème GitHub ou son numéro (il apparaît sous la forme #numéro à côté du titre). Alternatively, you can upload the log file to Google Drive and share it with [devteam@adguard.com](mailto:devteam@adguard.com). Ajoutez le lien du fichier à votre problème GitHub.

5. Disable debug logging by typing:

    `adguardvpn-cli config set-debug-logging off`

## Related articles

- [How to report a bug](/community-guides/report-a-bug/)
- [How to take a screenshot](/community-guides/take-screenshot/)
