---
title: 如何在 Asuswrt-Merlin 路由器上設定 AdGuard VPN Linux 版
sidebar_position: 4
---

:::info 系統需求

1. 安裝必要的軟體包後，AdGuard VPN CLI 需要路由器磁碟或外部 USB 上至少 22 MB 的可用儲存空間。
2. **Asuswrt-Merlin 韌體**：請確保您的路由器運行的是 Asuswrt-Merlin 韌體。
3. **USB 隨身碟**：以原生 Linux 檔案系統格式化（ext2、ext3 或 ext4）的 USB 隨身碟。我們將在本指南中詳述格式化過程。

:::

## 1. 判斷路由器的 IP 位址

大多數路由器的預設 IP 位址是 `192.168.1.1` 或 `192.168.0.1`。如果您變更了 IP 位址或不確定 IP 位址，可以透過檢查已連接裝置上的 IP 設定來找到它。

### Windows 版

1. 開啟命令提示字元：

    ```bash
    ipconfig
    ```

2. 在您使用中的網路連線下尋找「_預設閘道_」。這是您路由器的 IP 位址。

### Mac/Linux 版

1. 開啟終端機並執行以下指令（適用於Linux）：

    ```bash
    ip route | grep default
    ```

    適用於Mac：

    ```bash
    route -n get default
    ```

2. 尋找 _default_ 項目。旁邊顯示的IP位址就是您路由器的IP位址。

<!-- comment -->

## 2. 請確保路由器上的 SSH 與 JFFS 自訂的 scripts 已啟用

首先，請確認您的路由器已啟用 SSH 存取。此設定通常可在路由器的網頁介面中找到。 JFFS 自訂的 scripts 將用於設定 routing 規則。

1. 登入網頁介面。這通常可透過網路瀏覽器在 [`http://192.168.1.1`](http://192.168.1.1/) 存取。否則，請將 [`192.168.1.1`](http://192.168.1.1/) 替換為您的路由器 IP 位址。

2. 往下滑到 _進階設定_、_管理_ → _系統_。

3. 滑到 _服務_，點擊 _啟用 SSH_ → _LAN_。

4. &#x5728;_&#x9023;接&#x57E0;_&#x4E2D;選取 _22_，並&#x5728;_&#x5141;許 密碼 登&#x5165;_&#x4E2D;選&#x53D6;_&#x662F;_。

5. 移至 _Persistent JFFS2 partition_ 並啟用 _JFFS 自訂腳本與設定_。

6. 按一下頁面底部的「套用」。

<!-- comment -->

## 3. Use an SSH client to connect to the router

You’ll need an SSH client. Most Linux and macOS systems come with an SSH client pre-installed. For Windows, you can use PowerShell, the built-in SSH client in Windows 10/11, or a third-party application like PuTTY.

### Built-in SSH client (Linux, macOS, and Windows 10/11)

1. Open Terminal or PowerShell.
2. Run the SSH command:

    ```bash
    ssh admin@192.168.1.1
    ```

    Replace `192.168.1.1` with your router’s IP address and `admin` with your admin username.

3. If this is your first time connecting to the router via SSH, you’ll see a message like this:

    ```text
    The authenticity of host '192.168.1.1 (192.168.1.1)' can't be established.
    ECDSA key fingerprint is SHA256:...
    Are you sure you want to continue connecting (yes/no/[fingerprint])?
    ```

    Type `yes` and press Enter.

4. Enter the router’s password when prompted. The SSH login username and password are the same as the admin credentials.

<!-- comment -->

### PuTTY (Windows below 10)

1. Download and install PuTTY from [the official website](https://www.putty.org/).
2. Open PuTTY.
3. In the _Host Name (or IP address)_ field, enter your router’s IP address (e.g., `192.168.1.1`).
4. Make sure the _Connection type_ is set to SSH.
5. Click _Open_.
6. When the Terminal window opens, enter the router’s credentials. The SSH login username and password are the same as the admin credentials.

<!-- comment -->

## 4. Install Entware using SSH

Once logged into your SSH client, you can use various commands to interact with your router’s Linux-based operating system. To proceed, you will need to install Entware OPKG Manager. It allows you to install third-party software packages to expand router capabilities. Skip to the next step if you already have it installed.

Note that you cannot use both Optware (outdated alternative) and Entware at the same time.

The Asus DownloadMaster is based on Optware, and therefore is not compatible with Entware. You will have to uninstall DownloadMaster and look at the alternatives provided by Entware.

After uninstalling, make sure that `asusware.arm` or `asusware.*` dir on the mounted disk partition is deleted. Otherwise, Entware won’t work properly. After uninstalling DownloadMaster, make sure the router is rebooted.

You will need to plug a USB disk that’s formatted in a native Linux file system (ext2, ext3 or ext4). To format a disk, use amtm. Plug a USB disk into your router, then start amtm with:

```bash
amtm
```

Use this option to format a disk and mount it to router:

```bash
fd
```

Go through the formatting process and select the recommended options. All files from the USB disk will be deleted. For this setup to work, USB disk should always stay connected.

After mounting your USB, the router will reboot. To start the installation process, first reconnect to your router over SSH.

Then launch the amtm application by simply running:

```bash
amtm
```

The menu will offer you the option `ep` to initiate the Entware installation.

If you are running a firmware version older than 384.15 (or 384.13_4 for the RT-AC87U and RT-AC3200), then you start the installation by running the following command instead.

```bash
entware-setup.sh
```

If the entware-setup.sh script is not found, download and run the following script to install Entware:

```bash
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```

Exit amtm by pressing `e`.

## 5. Install AdGuard VPN CLI

Update the package lists:

```bash
opkg update
```

Install required packages:

```bash
opkg install curl ca-certificates
```

Go to /opt folder by running `cd /opt`  and run the AdGuardVPN CLI installation script:

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

When asked “Would you like to link the binary to `/usr/local/bin?`“, reply `y`. If failed to link the binary, run this line:

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

Import the SSL certificate and the tun module and set an alternative folder for the user directory. By default, it will be stored in /tmp and you’ll lose your settings after a reboot. Run this before each new session.

```bash
export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
export HOME=/opt/home/admin
modprobe tun
```

## 6. Set up AdGuard VPN CLI

1. Log in to your account

    To use AdGuard VPN for Linux, you need an AdGuard account.

    You can sign up on our [website](https://auth.adguardaccount.com/login.html) or in the Terminal.

    To sign up or log in, type:

    ```jsx
    adguardvpn-cli login
    ```

2. Connect to VPN

    Select a VPN server location that best suits your needs.

    In general, the closer the server, the faster the connection.

    To view available locations, type:

    ```jsx
    adguardvpn-cli list-locations
    ```

    To connect to a specific location, type:

    ```jsx
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Replace LOCATION_NAME with the city, country, or ISO code of the location you want to connect to.

    For quick connect, type:

    ```jsx
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the fastest location available and remember it for future quick connections.

    Enter `yes` when asked “Would you like to set default routes in TUN mode?”

    AdGuard VPN CLI will create a tun0 interface for VPN tunneling.

3. Adjust your settings

    Get a list of all available AdGuard VPN commands and customize the VPN client to your needs.

    To view all commands, type:

    ```jsx
    adguardvpn-cli --help-all
    ```

<!-- comment -->

## 7. Set up your firewall rules and auto-launch for AdGuard VPN

This step configures firewall rules on an Asuswrt-Merlin router to route traffic through AdGuard VPN.

1. Create a new script by running the following command:

    ```bash
    cat << 'EOF' > /jffs/scripts/wan-event
    #!/bin/sh

    if [ "$2" = "connected" ]; then
        export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
        export HOME=/opt/home/admin
        modprobe tun
        /opt/adguardvpn_cli/adguardvpn-cli connect &
        for ipt in iptables ip6tables; do
            $ipt -D FORWARD -j ADGUARD_FORWARD || true
            $ipt -F ADGUARD_FORWARD || true
            $ipt -X ADGUARD_FORWARD || true
            $ipt -N ADGUARD_FORWARD
            $ipt -I FORWARD -j ADGUARD_FORWARD
            $ipt -A ADGUARD_FORWARD -i br0 -o tun0 -j ACCEPT
        done
        exit 0
    fi
    EOF
    ```

    And make it executable:

    ```bash
    chmod a+rx /jffs/scripts/wan-event
    ```

    If you have more brX interfaces, make sure to include them in the script as well to route their traffic. Alternatively, make sure to specify a different routing rule for those interfaces.

    This script will ensure that all traffic goes through the VPN tunnel. After rebooting or reconnecting to the Internet, AdGuard VPN will connect automatically to your last used location.

2. Reboot your router to finish setup.

    Congrats! Now you have a router secured with AdGuard VPN.

    If you want to SSH into your router again to send any commands to AdGuard VPN, make sure to run this first:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    modprobe tun
    ```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
