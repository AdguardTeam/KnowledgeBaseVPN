---
title: 排除项
sidebar_position: 5
---

_排除&#x9879;_&#x529F;能允许您决定哪些域名的流量应从VPN路由中排除。当您不需要 VPN 来访问某些网站时，这非常方便，因为它可以省去您不断打开和关闭 VPN 的麻烦。

与其他平台的 AdGuard VPN 一样，在 Linux 版 AdGuard VPN 中，您可以在两种模式下使用排除：常规（除排除列表中的域外，所有域均启用 VPN）和选择性（仅为排除列表中的域启用 VPN）。

:::note

每种模式都有自己的排除列表。

:::

![排除](https://cdn.adguard-vpn.com/blog/new/m6pkdVPN-CLI-exclusions.png)

## 使用方式

要查看所有与排除相关的命令，请输入：

    adguardvpn-cli 站点排除 -h

要将域添加到当前模式的排除列表，请输入：

    adguardvpn-cli 站点排除添加 %domain_name%

:::tip

支持的输入格式：`domain.com`、`sub.domain.com`、`www.domain.com`。要一次添加两个或多个排除项，请列出它们并用空格分隔。使用双引号作为通配符：`“*.domain.com”`

命令示例：`adguardvpn-cli site-exclusions add www.google.com`

:::

要从排除列表中删除域，请输入：

    adguardvpn-cli 站点排除删除 %domain_name%

要查看当前排除列表，请输入：

    adguardvpn-cli 站点排除显示

要删除所有排除，请输入：

    adguardvpn-cli 站点排除清除

要更改排除模式，请输入：

    adguardvpn-cli 站点排除模式 %mode_name%

（或者您可以使用“adguardvpn-cli site-exclusions mode”检查当前模式）

其中 %mode_name% 是“一般”或“选择性”的。

:::note

上面列出的命令（`add`、`remove`、`show`、`clear`）应用于当前模式的排除列表。要执行特定模式的命令，请添加 `--for-mode %mode_name% type`，例如：

    adguardvpn-cli 站点排除添加 %domain_name% --for-mode %mode_name%

:::

## Related articles

- [VPN modes: TUN and SOCKS5](/adguard-vpn-for-linux/features/vpn-modes/)
- [VPN modes and Exclusion lists](/general/vpn-modes-exclusions/)
