---
title: Troubleshooting AdGuard VPN connection issues
sidebar_position: 2
---

AdGuard VPNの接続の問題は通常、ネットワーク関連（特定のWi-Fiネットワークに影響）またはデバイス関連（すべての接続で発生）のいずれかです。以下のセクションは、これらの問題を特定し、解決する手助けをします。トラブルシューティングを始める前に、最新バージョンのAdGuard VPNを使用していることを確認し、お使いのデバイスとルーターの両方を再起動してみてください。

## 特定のWi-Fiネットワークにおける接続の問題

AdGuard VPNが特定のWi-Fiネットワークで正しく動作しない場合：

1. ルーターの設定とアクティブなサービスを確認してください。これらのうち一部はAdGuard VPNに干渉する可能性があります：

   - 他のVPN（同時稼働）
   - ファイアーウォール（VPNトラフィックをブロック）
   - ネットワークのフィルタリング（例：Keeneticルーターに内蔵されているインターネットフィルター 詳細は[メーカーガイド](https://help.keenetic.com/hc/en-us/articles/4415711575698-Content-filtering-and-ad-blocking-options)を参照してください。）

2. 競合するサービスと設定を無効にする

3. ルーターを再起動し、AdGuard VPNを再起動してください

問題が解決しない場合は、AdGuard VPNサポートチーム（support@adguard-vpn.com）までお問い合わせください。

## １台のデバイスでの接続の問題

システムの時刻設定を確認してください。日付と時刻が正しくない場合、アプリがサーバーに接続できなくなる可能性があります。

- 自動時刻同期を有効にする
- 必要に応じて手動で正しい時刻を設定する

問題が解決しない場合は、AdGuard VPNサポートチーム（support@adguard-vpn.com）までお問い合わせください。

## Related articles

- [How to collect and send logs](/adguard-vpn-for-android/solving-problems/logs/)
