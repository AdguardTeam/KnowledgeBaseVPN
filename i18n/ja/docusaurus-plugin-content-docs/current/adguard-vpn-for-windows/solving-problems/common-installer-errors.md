---
title: Common installer errors
sidebar_position: 3
---

This article outlines some of the most common errors you may encounter while installing AdGuard VPN for Windows and possible ways to resolve them.

### エラー 5: アクセスが拒否されました {#error-5}

This error message appears if required permissions are not granted. There may be several different reasons why AdGuard VPN installer does not have the permissions it requires to properly finish the installation process. You can try the following steps:

- Temporarily disable your antiviruses. Some of them may interfere with the installation, depending on the restrictiveness of their settings.

- Choose a different installation folder. It is possible that the current installation folder has some access restrictions. Also make sure you don’t select an external drive, a virtual drive, etc.

- Reboot your computer. Sometimes the permission issues are temporary and can be solved by restarting the PC.

### エラー112: ディスクの空き容量が足りない　エラー1632: 一時フォルダがいっぱいもしくはアクセス不可能 {#error-112}

These are two different errors with very similar solutions. As their names suggest, AdGuard VPN installer didn’t find enough disk space to complete the installation. There are several things you can attempt to fix the problem:

- Uninstall some programs or delete unnecessary files from the drive you were trying to install AdGuard VPN to.

- Download, install, and run [AdwCleaner](http://www.bleepingcomputer.com/download/adwcleaner/), a free piece of software by Malwarebytes. It will, among other things, clean your system from all kinds of extra “leftover” files that remain after incorrectly uninstalled programs and such. It will help clean up some disk space.

- Reboot your computer. Sometimes temporary files can take up a considerable amount of disk space, and restarting your PC is the most reliable way to get rid of them.

### エラー 1601: Windowsインストーラーにアクセスできません {#error-1601}

You could say this is a particular subtype of Error 1603. The possible solutions are similar:

- Start and re-register Microsoft Installer service. It requires some work.

    1. Press *Win + R* and enter **services.msc**.
    1. Find in the list and double click *Windows Installer*.
    1. Hit *Start* button under *Service status* and hit *OK*. If the service status is **running**, you should click *Stop* first and then hit *Start*.
    1. Press *Win + R*, type **msiexec /unregister** and hit *Enter*.
    1. Press *Win + R* again, type **msiexec /regserver** and hit *Enter*

- Reboot the PC and start the installation all over again. Sometimes that’s enough to fix the problem.

### エラー 1602: ユーザーによってインストールがキャンセルされた時 {#error-1602}

If you got this error code, chances are you have interrupted the installation process manually in one way or another. What you can do is:

- Do not close the installer window. When the installation is complete, it will close automatically.

- If a dialogue window pops up during the installation, hit *Yes* to grant the installer the required permissions. Clicking *No* will cancel the installation.

- Do not start other processes while the installation is in progress.

### エラー 1603: インストール中に致命的なエラーが発生しました {#error-1603}

This error sounds more worrying than it actually is. In reality, this is a rather generic error that can have many different causes, and some of them are easily fixed. Try the following solutions:

- Press the *Win* key, search for *Command Prompt*, and run it. そこで、 `sfc /scannow` と入力し、 *Enter*キーを押してください。

- Choose a different installation folder. It is possible that the current installation folder has some access restrictions. Also make sure you don’t select an external drive, a virtual drive, etc.

- Uninstall AdGuard VPN using our special [uninstall tool](/adguard-vpn-for-windows/installation#advanced) and then repeat the installation.

- Start and re-register Microsoft Installer service. It requires some work.

    1. Press *Win + R* and enter **services.msc**.
    1. Find in the list and double click *Windows Installer*.
    1. Hit *Start* button under *Service status* and hit *OK*. If the service status is **running**, you should click *Stop* first and then hit *Start*.
    1. Press *Win + R*, type **msiexec /unregister** and hit *Enter*.
    1. Press *Win + R* again, type **msiexec /regserver** and hit *Enter*

- インストールのためにドライブのフル権限を取得してください。 1603エラーが発生する原因は、ファイルの保存先に対してフルアクセス権限がないことの可能性があります。 It’s also not as easy as some of the other solutions:

    1. Open *File Explorer*, right-click the drive containing the installation location, and select *Properties*.
    1. Go to *Security* tab and click *Edit*.
    1. Single-click *SYSTEM* and ensure that the *Allow* box of every item in *Permissions for SYSTEM* is checked (if it is checkable). Do the same check for *Administrators*.
    1. Click *OK* to go back to *Properties* dialog. Then click *Advanced*.
    1. Click *Change Permissions*.
    1. In *Permissions* tab, double-click *Administrators*.
    1. Select *This folder, subfolders and files* for the *Applies to* field and tick all the available *Basic permissions*. After that hit *OK*.
    1. Do the same operation above (from item 7) for *SYSTEM*.
    1. Click *OK* all the way out. Try installing AdGuard again.

### エラー 1618: 他のインストールがすでに進行中です {#error-1618}

This error appears when trying to run multiple instances of the AdGuard VPN installer simultaneously. What to do if you get this error:

- PC を再起動し、インストーラーを再び起動してください。コンピュータを再起動すると、インストーラーのすべてのコピーを含め、進行中プロセスがすべて停止します。

- Don’t click the installer multiple times, even if it doesn’t seem to start right away. インストーラーのUIが表示されるまで数秒かかることがあります。

### エラー 1638: この製品の別バージョンがすでにインストールされています {#error-1638}

It’s very likely that you’ve already installed AdGuard VPN before.

- Check if AdGuard VPN is already installed on your computer. To do that, press the *Win* key and start typing *adguard vpn*.

- Maybe there are some leftover files from a previous AdGuard VPN installation. Uninstall AdGuard using our special [uninstall tool](/adguard-vpn-for-windows/installation#advanced) and then repeat the installation.

### その他のエラー {#other}

If you have encountered an error that’s not listed above, it is possible that we can solve it by ourselves. But in order to do that, we need log files from you. Please perform the following steps:

- Find and archive **AdGuard VPN installation logs** in the same way that is described in [this article](https://adguard.com/kb/adguard-for-windows/solving-problems/installation-logs/).

- **イベント ビューアー**のログを見つけてディスクに保存します。 [This article](https://adguard.com/kb/adguard-for-windows/solving-problems/system-logs/) explains how to do that.

Please email all these files from the two previous steps at **support@adguard.com** and describe the problem in the message body. Our support team will reply to you as soon as possible.

## Related articles

- [Installation and removal](/adguard-vpn-for-windows/installation/)
- [How to collect and send logs](/adguard-vpn-for-windows/solving-problems/logs/)
