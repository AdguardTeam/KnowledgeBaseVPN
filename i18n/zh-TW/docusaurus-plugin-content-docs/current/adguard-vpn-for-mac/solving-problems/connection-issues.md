---
title: 疑難排解 AdGuard VPN 連線問題
sidebar_position: 2
---

AdGuard VPN 連線問題通常與網路有關 (影響特定 Wi-Fi 網路) 或與裝置有關 (發生於所有連線)。以下各節將協助您找出並解決這些問題。在繼續之前，請確保您使用的是最新版本的 AdGuard VPN，並已嘗試重新啟動您的裝置和路由器。

## 特定 Wi-Fi 網路上的連線問題

當 AdGuard VPN 在特定 Wi-Fi 網路上無法正常運作時：

1. 檢查路由器設定和作用中的服務。其中一些可能會干擾 AdGuard VPN：

   - 其他 VPN（同時執行）
   - 防火牆（阻擋 VPN 流量）
   - 網路過濾器 (例如 Keenetic 路由器內建的網際網路過濾器，詳情請參閱 [製造商指南](https://help.keenetic.com/hc/en-us/articles/4415711575698-Content-filtering-and-ad-blocking-options))

2. 停用衝突的服務和設定

3. 重新啟動路由器並重新啟動 AdGuard VPN

如果問題仍然存在，請聯絡 AdGuard VPN 支援團隊 support@adguard-vpn.com。

## 一台裝置上的連線問題

檢查系統時間設定 - 日期和時間不正確可能會阻止應用程式連線至伺服器。

- 啟用自動時間同步
- 必要時手動設定正確時間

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
