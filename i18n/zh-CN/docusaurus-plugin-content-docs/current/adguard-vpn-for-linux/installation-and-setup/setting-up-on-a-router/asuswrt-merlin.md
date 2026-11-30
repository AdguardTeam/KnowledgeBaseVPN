---
title: How to set up AdGuard VPN for Linux on an Asuswrt-Merlin router
sidebar_position: 4
---

:::info System requirements

1. AdGuard VPN CLI requires at least 22 MB of free storage space on your router’s disk or external USB after installing necessary packages.
2. **Asuswrt-Merlin firmware**: Make sure your router is running the Asuswrt-Merlin firmware.
3. **USB drive**: A USB drive formatted in a native Linux file system (ext2, ext3, or ext4). We will go through the formatting process in this guide.

:::

## 1. Determine your router’s IP address

The default IP address for most routers is `192.168.1.1` or `192.168.0.1`. If you’ve changed the IP address or if you’re unsure, you can find it by checking the IP configuration on a connected device.

### On Windows

1. Open Command Prompt:

    ```bash
    ipconfig
    ```

2. Look for the _Default Gateway_ under your active network connection. This is your router’s IP address.

### On Mac/Linux

1. Open Terminal and run this command for Linux:

    ```bash
    ip route | grep default
    ```

    Or this one for Mac:

    ```bash
    route -n get default
    ```

2. Look for the _default_ entry. The IP address next to it is your router’s IP address.

<!-- comment -->

## 2. 确保路由器上启用了 SSH 和 JFFS 自定义脚本

首先，确保您的路由器上启用了 SSH 访问。此设置通常位于路由器的 Web 界面中。 JFFS 自定义脚本将用于设置路由规则。

1. 登录到Web界面。通常可以通过网络浏览器访问 [`http://192.168.1.1`](http://192.168.1.1/)。否则，将 [`192.168.1.1`](http://192.168.1.1/) 替换为路由器的 IP 地址。

2. 向下滚动&#x5230;_&#x9AD8;级设置_、_管理_→_系统_。

3. 滚动&#x5230;_&#x670D;务_，单&#x51FB;_&#x542F;用 SSH_ → _LAN_。

4. &#x5728;_&#x7AEF;&#x53E3;_&#x4E2D;选&#x62E9;_&#x32;2_，&#x5728;_&#x5141;许密码登&#x5F55;_&#x4E2D;选&#x62E9;_&#x662F;_。

5. 转&#x5230;_&#x6301;久 JFFS2 分&#x533A;_&#x5E76;启&#x7528;_&#x4A;FFS 自定义脚本和配置_。

6. 单击页面底部的“_应用_”。

<!-- comment -->

## 3. 使用 SSH 客户端连接到路由器

您需要一个 SSH 客户端。大多数 Linux 和 macOS 系统都预装了 SSH 客户端。对于 Windows，您可以使用 PowerShell、Windows 10/11 中的内置 SSH 客户端或 PuTTY 等第三方应用程序。

### 内置 SSH 客户端（Linux、macOS 和 Windows 10/11）

1. 打开终端或 PowerShell。
2. 运行 SSH 命令：

    ```bash
    ssh admin@192.168.1.1
    ```

    将“192.168.1.1”替换为您的路由器的 IP 地址，将“admin”替换为您的管理员用户名。

3. 如果这是您第一次通过 SSH 连接到路由器，您将看到如下消息：

    ```text
    无法确定主机“192.168.1.1 (192.168.1.1)”的真实性。
    ECDSA 密钥指纹为 SHA256：...
    您确定要继续连接吗（是/否/[指纹]）？
    ```

    输入“yes”并按 Enter。

4. 出现提示时输入路由器的密码。 SSH 登录用户名和密码与管理员凭据相同。

<!-- comment -->

### PuTTY（Windows 10 以下版本）

1. 从[官方网站](https://www.putty.org/)下载并安装PuTTY。
2. 打开PuTTY。
3. 在\*主机名（或 IP 地址）\*字段中，输入路由器的 IP 地址（例如，`192.168.1.1`）。
4. 确&#x4FDD;_&#x8FDE;接类&#x578B;_&#x8BBE;置为 SSH。
5. 单击“_打开_”。
6. 当终端窗口打开时，输入路由器的凭据。 SSH 登录用户名和密码与管理员凭据相同。

<!-- comment -->

## 4. 使用 SSH 安装 Entware

一旦登录到您的 SSH 客户端，您可以使用各种命令与路由器的基于 Linux 的操作系统进行交互。要继续，您需要安装 Entware OPKG Manager。它允许您安装第三方软件包来扩展路由器功能。如果您已经安装，请跳至下一步。

请注意，您不能同时使用 Optware（过时的替代品）和 Entware。

Asus DownloadMaster 基于 Optware，因此与 Entware 不兼容。您必须卸载 DownloadMaster 并查看 Entware 提供的替代方案。

卸载后，请确保挂载的磁盘分区上的“asusware.arm”或“asusware.\*”目录已被删除。否则，Entware 将无法正常工作。卸载 DownloadMaster 后，请确保路由器已重新启动。

您需要插入以本机 Linux 文件系统（ext2、ext3 或 ext4）格式化的 USB 磁盘。要格式化磁盘，请使用 amtm。将 USB 磁盘插入路由器，然后使用以下命令启动 amtm：

```bash
上午
```

使用此选项格式化磁盘并将其安装到路由器：

```bash
FD
```

完成格式化过程并选择推荐的选项。 USB 磁盘中的所有文件都将被删除。为了使此设置正常工作，USB 磁盘应始终保持连接。

安装 USB 后，路由器将重新启动。要开始安装过程，首先通过 SSH 重新连接到您的路由器。

然后通过运行以下命令启动 amtm 应用程序：

```bash
上午
```

菜单将为您提供选项“ep”来启动 Entware 安装。

如果您运行的固件版本早于 384.15（或 RT-AC87U 和 RT-AC3200 的 384.13_4），则可以通过运行以下命令来开始安装。

```bash
entware-setup.sh
```

如果未找到 entware-setup.sh 脚本，请下载并运行以下脚本来安装 Entware：

```bash
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```

按“e”退出 amtm。

## 5. 安装 AdGuard VPN CLI

更新软件包列表：

```bash
opkg更新
```

安装所需的软件包。

```bash
opkg 安装 curl ca 证书
```

通过运行“cd /opt”转到/opt文件夹并运行AdGuardVPN CLI安装脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/AdguardTeam/AdGuardVPNCLI/master/scripts/release/install.sh | sh -s -- -v
```

当询问“您想将二进制文件链接到 `/usr/local/bin` 吗？“时，回答 `y`。如果链接二进制文件失败，请运行此行：

```bash
ln -s /opt/adguardvpn_cli/adguardvpn-cli /opt/bin
```

导入SSL证书和tun模块，并为用户目录设置备用文件夹。默认情况下，它将存储在 /tmp 中，重新启动后您将丢失您的设置。在每个新会话之前运行此操作。

```bash
导出 SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
导出 HOME=/opt/home/admin
modprobe tun
```

## 6. 设置 AdGuard VPN CLI

1. 登录您的账户

    要使用适用于 Linux 的 AdGuard VPN，您需要一个 AdGuard 帐户。

    您可以在我们的[网站](https://auth.adguardaccount.com/login.html)或在终端上注册。

    要注册或登录，请输入：

    ```jsx
    adguardvpn-cli 登录
    ```

2. 连接到 VPN

    选择最适合您需求的 VPN 服务器位置。

    一般来说，服务器越近，连接越快。

    要查看可用位置，请输入：

    ```jsx
    adguardvpn-cli 列出位置
    ```

    要连接到特定位置，请输入：

    ```jsx
    adguardvpn-cli 连接-l LOCATION_NAME
    ```

    将LOCATION_NAME替换为您要连接的城市、国家或ISO代码。

    要快速连接，请输入：

    ```jsx
    adguardvpn-cli 连接
    ```

    AdGuard VPN 将选择最快的可用位置并记住它以便将来快速连接。

    当被问到“您想在 TUN 模式中设置默认路由吗？”时输入 `yes`。

    AdGuard VPN CLI 将为 VPN 隧道创建一个 tun0 接口。

3. 调整设置

    获取所有可用的 AdGuard VPN 命令的列表并根据您的需要自定义 VPN 客户端。

    要查看所有命令，请输入：

    ```jsx
    adguardvpn-cli --help-all
    ```

<!-- comment -->

## 7. 设置防火墙规则并自动启动 AdGuard VPN

此步骤在 Asuswrt-Merlin 路由器上配置防火墙规则，以通过 AdGuard VPN 路由流量。

1. 通过运行以下命令创建一个新脚本：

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

    并使其可执行：

    ```bash
    chmod a+rx /jffs/scripts/wan-event
    ```

    如果您有更多 brX 界面，请确保在脚本中也包含它们，以便路由它们的流量。或者，确保为这些接口指定不同的路由规则。

    该脚本将确保所有流量都通过 VPN 隧道。重新启动或重新连接到互联网后，AdGuard VPN 将自动连接到您上次使用的位置。

2. 重新启动路由器以完成设置。

    恭喜！现在您拥有一个通过 AdGuard VPN 保护的路由器。

    如果您想再次通过 SSH 进入路由器并向 AdGuard VPN 发送任何命令，请确保先运行以下命令：

    ```bash
    导出 SSL_CERT_FILE=/opt/etc/ssl/certs/ca-certificates.crt
    导出 HOME=/opt/home/admin
    modprobe tun
    ```

## Related articles

- [AdGuard VPN for routers](/adguard-vpn-for-routers/)
