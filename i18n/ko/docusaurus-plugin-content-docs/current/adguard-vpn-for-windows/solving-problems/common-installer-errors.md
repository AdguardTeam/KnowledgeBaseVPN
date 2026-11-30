---
title: Common installer errors
sidebar_position: 3
---

This article outlines some of the most common errors you may encounter while installing AdGuard VPN for Windows and possible ways to resolve them.

### Error 5: Access Denied {#error-5}

This error message appears if required permissions are not granted. There may be several different reasons why AdGuard VPN installer does not have the permissions it requires to properly finish the installation process. You can try the following steps:

- Temporarily disable your antiviruses. Some of them may interfere with the installation, depending on the restrictiveness of their settings.

- Choose a different installation folder. It is possible that the current installation folder has some access restrictions. Also make sure you don’t select an external drive, a virtual drive, etc.

- Reboot your computer. Sometimes the permission issues are temporary and can be solved by restarting the PC.

### Error 112: Disk is full, Error 1632: Temporary folder full or inaccessible {#error-112}

These are two different errors with very similar solutions. As their names suggest, AdGuard VPN installer didn’t find enough disk space to complete the installation. There are several things you can attempt to fix the problem:

- Uninstall some programs or delete unnecessary files from the drive you were trying to install AdGuard VPN to.

- Download, install, and run [AdwCleaner](http://www.bleepingcomputer.com/download/adwcleaner/), a free piece of software by Malwarebytes. It will, among other things, clean your system from all kinds of extra “leftover” files that remain after incorrectly uninstalled programs and such. 디스크 공간을 정리하는 데 도움이 됩니다.

- Reboot your computer. 임시 파일은 디스크 공간을 상당히 많이 차지할 수 있으므로 PC를 재시작하는 것이 가장 안정적인 방법으로 임시 파일을 제거할 수 있습니다.

### 오류 1601: Windows 설치 프로그램에 액세스할 수 없습니다. {#error-1601}

You could say this is a particular subtype of Error 1603. The possible solutions are similar:

- Microsoft 설치 관리자 서비스를 시작하고 다시 등록합니다. 다음 단계를 따르세요.

    1. Press *Win + R* and enter **services.msc**.
    1. Find in the list and double click *Windows Installer*.
    1. Hit *Start* button under *Service status* and hit *OK*. If the service status is **running**, you should click *Stop* first and then hit *Start*.
    1. Press *Win + R*, type **msiexec /unregister** and hit *Enter*.
    1. Press *Win + R* again, type **msiexec /regserver** and hit *Enter*

- PC를 재부팅하고 설치를 처음부터 다시 시작하세요. Sometimes that’s enough to fix the problem.

### 오류 1602: 사용자에 의해 취소됨 {#error-1602}

If you got this error code, chances are you have interrupted the installation process manually in one way or another. What you can do is:

- Do not close the installer window. 설치가 완료되면 자동으로 닫힙니다.

- If a dialogue window pops up during the installation, hit *Yes* to grant the installer the required permissions. Clicking *No* will cancel the installation.

- Do not start other processes while the installation is in progress.

### 오류 1603: 설치 중 치명적인 오류 {#error-1603}

This error sounds more worrying than it actually is. In reality, this is a rather generic error that can have many different causes, and some of them are easily fixed. Try the following solutions:

- Press the *Win* key, search for *Command Prompt*, and run it. 거기에서 `sfc /scannow를` 입력하고 *Enter* 키를 누릅니다.

- Choose a different installation folder. It is possible that the current installation folder has some access restrictions. Also make sure you don’t select an external drive, a virtual drive, etc.

- Uninstall AdGuard VPN using our special [uninstall tool](/adguard-vpn-for-windows/installation#advanced) and then repeat the installation.

- Start and re-register Microsoft Installer service. It requires some work.

    1. Press *Win + R* and enter **services.msc**.
    1. Find in the list and double click *Windows Installer*.
    1. Hit *Start* button under *Service status* and hit *OK*. If the service status is **running**, you should click *Stop* first and then hit *Start*.
    1. Press *Win + R*, type **msiexec /unregister** and hit *Enter*.
    1. Press *Win + R* again, type **msiexec /regserver** and hit *Enter*

- 설치를 위해 드라이브에 대한 전체 권한을 획득합니다. 파일 위치에 대한 전체 권한이 없기 때문에 오류 1603이 발생할 수 있습니다. It’s also not as easy as some of the other solutions:

    1. Open *File Explorer*, right-click the drive containing the installation location, and select *Properties*.
    1. Go to *Security* tab and click *Edit*.
    1. Single-click *SYSTEM* and ensure that the *Allow* box of every item in *Permissions for SYSTEM* is checked (if it is checkable). Do the same check for *Administrators*.
    1. Click *OK* to go back to *Properties* dialog. Then click *Advanced*.
    1. Click *Change Permissions*.
    1. In *Permissions* tab, double-click *Administrators*.
    1. Select *This folder, subfolders and files* for the *Applies to* field and tick all the available *Basic permissions*. After that hit *OK*.
    1. Do the same operation above (from item 7) for *SYSTEM*.
    1. Click *OK* all the way out. Try installing AdGuard again.

### 오류 1618: 다른 설치가 이미 진행 중입니다. {#error-1618}

This error appears when trying to run multiple instances of the AdGuard VPN installer simultaneously. What to do if you get this error:

- PC를 재부팅하고 설치 프로그램을 다시 시작합니다. 컴퓨터를 다시 시작하면 설치 프로그램의 모든 복사본을 포함하여 진행 중인 모든 프로세스가 중지됩니다.

- Don’t click the installer multiple times, even if it doesn’t seem to start right away. 설치 프로그램 UI를 표시하는 데 몇 초가 걸릴 수 있습니다.

### 오류 1638: 이 제품의 다른 버전이 이미 설치되어 있습니다. {#error-1638}

It’s very likely that you’ve already installed AdGuard VPN before.

- Check if AdGuard VPN is already installed on your computer. To do that, press the *Win* key and start typing *adguard vpn*.

- Maybe there are some leftover files from a previous AdGuard VPN installation. Uninstall AdGuard using our special [uninstall tool](/adguard-vpn-for-windows/installation#advanced) and then repeat the installation.

### 기타 오류 {#other}

If you have encountered an error that’s not listed above, it is possible that we can solve it by ourselves. But in order to do that, we need log files from you. Please perform the following steps:

- Find and archive **AdGuard VPN installation logs** in the same way that is described in [this article](https://adguard.com/kb/adguard-for-windows/solving-problems/installation-logs/).

- **이벤트 뷰어** 로그를 찾아 디스크에 저장합니다. [This article](https://adguard.com/kb/adguard-for-windows/solving-problems/system-logs/) explains how to do that.

Please email all these files from the two previous steps at **support@adguard.com** and describe the problem in the message body. Our support team will reply to you as soon as possible.

## Related articles

- [Installation and removal](/adguard-vpn-for-windows/installation/)
- [How to collect and send logs](/adguard-vpn-for-windows/solving-problems/logs/)
