---
title: How to set up AdGuard VPN for Linux on a Keenetic router
sidebar_position: 2
---

:::info System requirements

AdGuard VPN for Linux, also known as AdGuard VPN CLI, requires at least 22 MB of free storage space on your router’s built-in memory or external USB after other necessary packages are installed.

:::

## 1. Make sure that SSH is enabled on your router

The SSH client is used to send commands to your router from your computer.

To run the SSH server, the _SSH server_ system component must be installed in the Keenetic. You can do this on the _General system settings_ page in the _Component options_ section by clicking the _Component options_ button. Search for SSH server and install it. This will update your Keenetic OS.

Once the component is installed, the SSH server will be turned on automatically.

To see how to set up SSH server to have optimal security settings, visit [the Keenetic Wiki](https://help.keenetic.com/hc/en-us/articles/360000387189-SSH-remote-access-to-the-Keenetic-command-line).

## 2. Determine your router’s IP address

The default IP address for most routers is `192.168.1.1` or `192.168.0.1`. If you’ve changed the IP address or if you’re unsure, you can find it by checking the IP configuration on a connected device.

### Windows 版

1. Open Command Prompt:

    ```bash
    ipconfig
    ```

2. Look for the _Default Gateway_ under your active network connection. This is your router’s IP address.

### On macOS and Linux

1. On Linux, open Terminal and run this command:

    ```bash
    ip route | grep default
    ```

    Or this on Mac:

    ```text
    route -n get default
    ```

2. Look for the _default_ entry. The IP address next to it is your router’s IP address.

<!-- comment -->

## 3. 使用 SSH 客户端连接到路由器

您需要一个 SSH 客户端。大多数 Linux 和 macOS 系统都预装了 SSH 客户端。对于 Windows，您可以使用 PowerShell、Windows 10/11 中的内置 SSH 客户端或 PuTTY 等第三方应用程序。

### 内置 SSH 客户端（Linux、macOS 和 Windows 10/11）

1. 打开终端或 PowerShell。

2. 运行 SSH 命令：

    ```bash
    ssh admin@192.168.1.1
    ```

    用您的路由器的 IP 地址替换 `192.168.1.1`。

3. 如果这是您第一次通过 SSH 连接到路由器，您将看到如下消息：

    ```text
    无法确定主机“192.168.1.1 (192.168.1.1)”的真实性。
    ECDSA 密钥指纹为 SHA256：...
    您确定要继续连接吗（是/否/[指纹]）？
    ```

    输入“yes”并按 Enter。

4. 出现提示时输入路由器的密码。默认用户名是“root”，默认密码是“keenetic”。

<!-- comment -->

### PuTTY（Windows 8 及更早版本）

1. Download and install PuTTY from [the official website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

2. 打开PuTTY。

3. 在 _主机名（或 IP 地址）_ 字段中，输入路由器的 IP 地址（例如，`192.168.1.1`）

4. 确&#x4FDD;_&#x8FDE;接类&#x578B;_&#x8BBE;置为 SSH。

5. 单击“_打开_”。

6. 当终端窗口打开时，登录。默认用户名是“root”，默认密码是“keenetic”。

登录后，您可以使用各种命令与路由器的基于 Linux 的操作系统进行交互。

## 4. 安装 OPKG Entware

在配备 USB 端口的 Keenetic 型号中（Keenetic 4G 除外），您可以使用 OPKG 包管理器。它允许您安装第三方软件包来扩展路由器功能。

从 3.7 版本开始，对于某些 Keenetic 型号，可以将 OPKG Entware 写入路由器 NAND 闪存的 [UBIFS](https://en.wikipedia.org/wiki/UBIFS) 分区，即路由器的内置内存中。按照以下步骤在 USB 驱动器或路由器的内部存储器上安装 Entware 存储库包系统。

### 如何在 USB 驱动器上安装 OPKG Entware

可以在具有支持 USB 闪存驱动器的 USB 端口的 Keenetic 型号上安装 OPKG 包。这些是：KN-1010/1011、KN-1410、KN-1710/1711、KN-1810、KN-1910、KN-2010、KN-2110、KN-2310、KN-2410、KN-2510、KN-2610、KN-2710。

有关详细说明，请访问 [官方 Keenetic Wiki](https://help.keenetic.com/hc/en-us/articles/360021214160-Installing-the-Entware-repository-package-system-on-a-USB-drive)。

### 如何在路由器内存中安装 OPKG Entware

此方法适用于以下型号：KN-1010/1011、KN-1810/1811、KN-1910、KN-2010、KN-2110、KN-2310、KN-2410、KN-2510、KN-2610、KN-2710、KN-3810、KN-3610，以及 KeeneticOS 版本 3.7 及更高版本。

有关详细说明，请访问 [官方 Keenetic Wiki](https://help.keenetic.com/hc/en-us/articles/360021888880-Installing-OPKG-Entware-in-the-router-s-internal-memory)。

如果您的路由器不支持在其内部存储器上安装软件包，请按照在 USB 驱动器上安装软件包的说明进行操作。

## 5. 安装 AdGuard VPN CLI

在您的 SSH 客户端中，执行以下代码来安装 AdGuard VPN CLI 所需的软件包：

```bash
opkg 安装 curl sudo ca-证书
```

通过输入“cd /opt”转到“/opt”文件夹并运行 AdGuard VPN CLI 安装脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

当询问“您想将二进制文件链接到 `/usr/local/bin` 吗？“时，回复 `n` 并运行此行：

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

## 6. 设置 AdGuard VPN CLI

1. 登录您的账户

    要使用适用于 Linux 的 AdGuard VPN，您需要一个 AdGuard 帐户。您可以在我们的[网站](https://auth.adguardaccount.com/login.html)或终端上注册或登录。

    登录之前，请转到终端并确保您处于正确的 shell 界面。如果你能看到如下文字：

    ```text
    KeeneticOS 版本 4.01.C.7.0-1，版权所有 (c) 2010-2024 Keenetic Ltd.

    本软件受 KEENETIC LIMITED 最终用户许可协议的约束。使用本软件即表示您同意本协议的条款和条件。更多信息请访问 https://keenetic.com/legal
    ```

    运行此命令退出到下一步所需的 shell：

    ```bash
    执行 sh
    ```

    如果看到以下文字，则可以继续设置：

    ```bash
    BusyBox v1.36.1 (2024-08-08 16:11:23 UTC) 内置 shell (ash)

    / #
    ```

    For Keenetic routers, import the SSL certificate and set a folder for the user directory. By default, it may be stored in a temporary directory, and you may lose your settings after a reboot. Run the following commands before each new session and before using AdGuard VPN CLI:

    ```bash
    export SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    export HOME=/opt/home/admin
    ```

    To sign up or log in, type:

    ```bash
    adguardvpn-cli login
    ```

2. 连接到 VPN

    Select a VPN server location that best suits your needs.

    In general, the closer the server is to you, the faster the connection.

    To view available locations, type:

    ```bash
    adguardvpn-cli list-locations
    ```

    To connect to a specific location, type:

    ```bash
    adguardvpn-cli connect -l LOCATION_NAME
    ```

    Replace `LOCATION_NAME` with the city, country, or ISO code of the location you want to connect to.

    For quick connect, type:

    ```bash
    adguardvpn-cli connect
    ```

    AdGuard VPN will choose the location with the lowest ping and remember it for future quick connections.

3. 调整设置

    获取所有可用的 AdGuard VPN 命令的列表并根据您的需要自定义 VPN 客户端。

    要查看所有命令，请输入：

    ```bash
    adguardvpn-cli --help-all
    ```

4. 当询问“您是否要以 TUN 模式设置默认路由？”时输入“yes”。

AdGuard VPN CLI 将为 VPN 隧道创建一个 tun0 接口。

## 7. 自定义防火墙规则

此步骤旨在在 Keenetic 路由器上配置防火墙规则，以通过 AdGuard VPN 路由流量。

1. **通过 SSH 运行此命令来安装 `iptables`：**

    ```bash
    opkg安装iptables
    ```

    此行安装“iptables”包，它是用于管理 Linux 系统上的网络包过滤规则的工具。

2. **通过运行以下命令创建一个新的 shell 脚本：**

    ```bash

    cat << 'EOF' > /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    #!/opt/bin/sh
    for ipt in iptables ip6tables; do
        $ipt -D FORWARD -j ADGUARD_FORWARD || true
        $ipt -F ADGUARD_FORWARD || true
        $ipt -X ADGUARD_FORWARD ||真
        $ipt -N ADGUARD_FORWARD
        $ipt -I FORWARD -j ADGUARD_FORWARD
        $ipt -A ADGUARD_FORWARD -i br0 -o tun0 -j ACCEPT
    done
    EOF
    ```

    并使其可执行：

    ```bash
    chmod +x /opt/etc/ndm/netfilter.d/001-adguardvpn.sh
    ```

    如果您有更多 brX 接口，请确保在脚本中也包含它们，以便分流它们的流量。或者，确保为这些接口指定不同的路由规则。

这将在“/opt/etc/ndm/netfilter.d/”目录中创建一个名为“001-adguardvpn.sh”的新 shell 脚本，该目录通常存储 Keenetic 路由器上与网络相关的脚本。

该脚本创建自定义防火墙规则，以确保来自您的 LAN（“br0”）的流量通过 AdGuard VPN 接口（“tun0”）进行路由。它首先清理与此配置相关的任何先前的规则，然后设置新规则来适当地引导流量。

## 8. 为 AdGuard VPN CLI 设置自动启动

以下脚本旨在当 WAN 接口可用时（例如，重新启动或重新连接到 Internet 后），使用 Keenetic 路由器上的 AdGuard VPN 自动建立 VPN 连接。

运行以下命令：

```bash
猫<<E0F> /opt/etc/ndm/wan.d/001-adguardvpn.sh
#!/opt/bin/sh
导出 SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
导出 HOME=/opt/home/admin
/opt/adguardvpn_cli/adguardvpn-cli 连接 &
退出 0
E0F
```

并使其可执行：

```bash
chmod +x /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

名为“001-adguardvpn.sh”的脚本将保存到“/opt/etc/ndm/wan.d/”。

当互联网连接时，它将启动 AdGuard VPN。

重新启动路由器以完成设置。

恭喜！现在您拥有一个通过 AdGuard VPN 保护的路由器。

如果您想禁用 AdGuard VPN 的自动启动，您需要删除激活它的脚本。为此，请运行以下命令：

```bash
rm /opt/etc/ndm/wan.d/001-adguardvpn.sh
```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
