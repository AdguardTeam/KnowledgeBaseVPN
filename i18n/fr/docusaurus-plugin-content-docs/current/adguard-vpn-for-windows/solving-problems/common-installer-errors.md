---
title: Erreurs d’installation courantes
sidebar_position: 3
---

This article outlines some of the most common errors you may encounter while installing AdGuard VPN for Windows and possible ways to resolve them.

### Erreur 5 : Accès refusé {#error-5}

This error message appears if required permissions are not granted. There may be several different reasons why AdGuard VPN installer does not have the permissions it requires to properly finish the installation process. You can try the following steps:

- Temporarily disable your antiviruses. Some of them may interfere with the installation, depending on the restrictiveness of their settings.

- Choisissez un autre dossier d'installation. C'est possible que le dossier d'installation actuel ait certaines restrictions d'accès. Also make sure you don’t select an external drive, a virtual drive, etc.

- Redémarrez votre PC. Parfois, les problèmes d'autorisation sont temporaires et peuvent être résolus en redémarrant l'ordinateur.

### Erreur 112 : Le disque est plein, Erreur 1632 : Dossier temporaire plein ou inaccessible {#error-112}

These are two different errors with very similar solutions. As their names suggest, AdGuard VPN installer didn’t find enough disk space to complete the installation. There are several things you can attempt to fix the problem:

- Uninstall some programs or delete unnecessary files from the drive you were trying to install AdGuard VPN to.

- Téléchargez, installez et exécutez [AdwCleaner](http://www.bleepingcomputer.com/download/adwcleaner/), un logiciel gratuit de Malwarebytes. It will, among other things, clean your system from all kinds of extra “leftover” files that remain after incorrectly uninstalled programs and such. Cela aidera à libérer de l'espace disque.

- Reboot your computer. Parfois, les fichiers temporaires peuvent occuper une quantité considérable d'espace disque, et redémarrer votre PC est le moyen le plus fiable de s'en débarrasser.

### Erreur 1601 : Le programme d’installation Windows n’est pas accessible {#error-1601}

You could say this is a particular subtype of Error 1603. The possible solutions are similar:

- Démarrez et réenregistrez le service Microsoft Installer. Ceci nécessite du travail.

    1. Press *Win + R* and enter **services.msc**.
    1. Find in the list and double click *Windows Installer*.
    1. Hit *Start* button under *Service status* and hit *OK*. If the service status is **running**, you should click *Stop* first and then hit *Start*.
    1. Press *Win + R*, type **msiexec /unregister** and hit *Enter*.
    1. Press *Win + R* again, type **msiexec /regserver** and hit *Enter*

- Redémarrez le PC et recommencez l'installation depuis le début. Sometimes that’s enough to fix the problem.

### Erreur 1602 : Annulé par l'utilisateur {#error-1602}

If you got this error code, chances are you have interrupted the installation process manually in one way or another. What you can do is:

- Do not close the installer window. Lorsque l'installation est terminée, elle se fermera automatiquement.

- If a dialogue window pops up during the installation, hit *Yes* to grant the installer the required permissions. Clicking *No* will cancel the installation.

- Do not start other processes while the installation is in progress.

### Erreur 1603 : Erreur fatale lors de l’installation {#error-1603}

This error sounds more worrying than it actually is. In reality, this is a rather generic error that can have many different causes, and some of them are easily fixed. Try the following solutions:

- Press the *Win* key, search for *Command Prompt*, and run it. Là, tapez `sfc /scannow` et appuyez sur *Entrée*.

- Choose a different installation folder. It is possible that the current installation folder has some access restrictions. Also make sure you don’t select an external drive, a virtual drive, etc.

- Uninstall AdGuard VPN using our special [uninstall tool](/adguard-vpn-for-windows/installation#advanced) and then repeat the installation.

- Start and re-register Microsoft Installer service. It requires some work.

    1. Press *Win + R* and enter **services.msc**.
    1. Find in the list and double click *Windows Installer*.
    1. Hit *Start* button under *Service status* and hit *OK*. If the service status is **running**, you should click *Stop* first and then hit *Start*.
    1. Press *Win + R*, type **msiexec /unregister** and hit *Enter*.
    1. Press *Win + R* again, type **msiexec /regserver** and hit *Enter*

- Obtenez les autorisations complètes sur le lecteur pour l’installation. Il est possible que l'erreur 1603 se produise parce que vous n'avez pas toutes les autorisations sur l'emplacement du fichier. It’s also not as easy as some of the other solutions:

    1. Open *File Explorer*, right-click the drive containing the installation location, and select *Properties*.
    1. Go to *Security* tab and click *Edit*.
    1. Single-click *SYSTEM* and ensure that the *Allow* box of every item in *Permissions for SYSTEM* is checked (if it is checkable). Do the same check for *Administrators*.
    1. Click *OK* to go back to *Properties* dialog. Then click *Advanced*.
    1. Click *Change Permissions*.
    1. In *Permissions* tab, double-click *Administrators*.
    1. Select *This folder, subfolders and files* for the *Applies to* field and tick all the available *Basic permissions*. After that hit *OK*.
    1. Do the same operation above (from item 7) for *SYSTEM*.
    1. Click *OK* all the way out. Try installing AdGuard again.

### Erreur 1618 : Une autre installation est déjà en cours {#error-1618}

This error appears when trying to run multiple instances of the AdGuard VPN installer simultaneously. What to do if you get this error:

- Redémarrez votre PC et relancez l'installateur. Lorsque vous redémarrez l'ordinateur, tous les processus en cours s'arrêteront, y compris toutes les copies de l'installateur.

- Don’t click the installer multiple times, even if it doesn’t seem to start right away. Parfois, l'affichage de l'interface utilisateur du programme d'installation peut prendre quelques secondes.

### Erreur 1638 : Une autre version de ce produit est déjà installée {#error-1638}

It’s very likely that you’ve already installed AdGuard VPN before.

- Check if AdGuard VPN is already installed on your computer. To do that, press the *Win* key and start typing *adguard vpn*.

- Maybe there are some leftover files from a previous AdGuard VPN installation. Uninstall AdGuard using our special [uninstall tool](/adguard-vpn-for-windows/installation#advanced) and then repeat the installation.

### Autres erreurs {#other}

If you have encountered an error that’s not listed above, it is possible that we can solve it by ourselves. But in order to do that, we need log files from you. Please perform the following steps:

- Find and archive **AdGuard VPN installation logs** in the same way that is described in [this article](https://adguard.com/kb/adguard-for-windows/solving-problems/installation-logs/).

- Recherchez et enregistrez sur le disque les journaux d'**Event Viewer** . [This article](https://adguard.com/kb/adguard-for-windows/solving-problems/system-logs/) explains how to do that.

Please email all these files from the two previous steps at **support@adguard.com** and describe the problem in the message body. Our support team will reply to you as soon as possible.

## Related articles

- [Installation and removal](/adguard-vpn-for-windows/installation/)
- [How to collect and send logs](/adguard-vpn-for-windows/solving-problems/logs/)
