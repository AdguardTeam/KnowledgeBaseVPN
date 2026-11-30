---
title: Résolution des problèmes de connexion VPN AdGuard
sidebar_position: 2
---

Les problèmes de connexion d’AdGuard VPN sont généralement liés soit au réseau (affectant des réseaux Wi-Fi spécifiques), soit à l’appareil (se produisant sur toutes les connexions). Les sections suivantes vous aideront à identifier et à résoudre ces problèmes. Avant de continuer, assurez-vous d'utiliser la dernière version d'AdGuard VPN et d'avoir redémarré votre appareil et votre routeur.

## Problèmes de connexion sur certains réseaux Wi-Fi

Lorsque le VPN AdGuard ne fonctionne pas correctement sur un réseau Wi-Fi particulier :

1. Vérifiez les paramètres du routeur et les services actifs. Certains d'entre eux peuvent interférer avec AdGuard VPN :

   - Autres VPN (fonctionnant simultanément)
   - Pare-feu (bloquant le trafic VPN)
   - Filtres réseau (par exemple, les filtres Internet intégrés aux routeurs Keenetic, consultez le [guide du fabricant](https://help.keenetic.com/hc/en-us/articles/4415711575698-Content-filtering-and-ad-blocking-options) pour plus de détails)

2. Désactiver les services et paramètres conflictuels

3. Redémarrez votre routeur et relancez AdGuard VPN

Si le problème persiste, veuillez contacter l'équipe d'assistance d'AdGuard VPN à l'adresse support@adguard-vpn.com.

## Problèmes de connexion sur un appareil

Vérifiez les paramètres de date et d'heure du système : une date et une heure incorrectes peuvent empêcher l'application de se connecter au serveur.

- Activer la synchronisation automatique du temps
- Réglez manuellement l'heure si nécessaire

If the problem persists, there might be two solutions:

1. Disable _Screen time_. Follow [Apple’s official guide](https://support.apple.com/ru-ru/guide/mac-help/mchl7a0a2743/15.0/mac/15.0) for details.

2. Temporarily disable other software. Common conflicts include:

- Antivirus programs
- Proxy tools
- Firewalls and third-party DNS services

Restart your PC and check if the issue is resolved. If the problem persists, please contact the AdGuard VPN support team at support@adguard-vpn.com.

## Related articles

- [How to collect and send logs](/adguard-vpn-for-mac/solving-problems/logs/)
- [Advanced settings](/adguard-vpn-for-mac/features/advanced-settings/)
