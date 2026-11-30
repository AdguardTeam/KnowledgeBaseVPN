---
title: AdGuard VPN 的 GitHub 存放庫
sidebar_position: 2
---

在 AdGuard，我們的目標是讓網際網路更安全、更舒適且更透明。這項承諾不僅體現在我們的產品功能與嚴格的隱私權政策中，也體現在我們盡可能讓工作成果保持公開透明。這也包括積極與我們的社群進行互動。

這就是為什麼所有 AdGuard VPN 產品都擁有公開的 GitHub 存放庫——一個任何人都能查看我們的工作進度、直接向 AdGuard 開發人員回報問題，甚至為我們的開源專案做出貢獻的線上空間。

本文列出了主要的 AdGuard VPN 相關存放庫、概述各自的用途，並簡要說明使用者可以在其中進行哪些操作。您也可以查看 [所有 AdGuard 核心 GitHub 存放庫清單以及使用指南。](https://adguard.com/kb/general/github-repos/)

:::note

在 GitHub 上建立 Issue（問題回報）是讓 AdGuard VPN 開發人員注意到問題最有效的方式。請務必先確認是否尚未存在類似的 Issue，並以完整且簡明扼要的方式描述問題。如果已經存在，您可以為其點選贊成票

:::

## 法律文件

### [LegalDocs](https://github.com/AdguardTeam/LegalDocs)

作為我們維持透明度承諾的一環，我們將所有法律文件（例如《最終使用者授權合約》、《隱私權政策》與《條款與條件》）託管於 GitHub 上我們 _LegalDocs_ 存放庫中的 [adguard-vpn.com 資料夾](https://github.com/AdguardTeam/LegalDocs/tree/master/adguard-vpn.com) 讓所有人都能查看 AdGuard VPN 相關文件的完整變更歷程。

## AdGuard VPN 產品

在這些存放庫中，使用者可以：

- 透過 GitHub Issue 查看與回報問題或功能需求
- 查看變更日誌、追蹤版本發布歷程、掌握更新動態
- 下載最新、過往與 Beta 測試版組建（iOS 除外）

### [AdGuardVPNForiOS](https://github.com/AdguardTeam/AdGuardVPNForiOS)

AdGuard VPN for iOS 的存放庫。作為公開漏洞的追蹤器。

### [AdGuardVPNForAndroid](https://github.com/AdguardTeam/AdGuardVPNForAndroid)

AdGuard VPN for Android 的存放庫。作為公開漏洞的追蹤器。

### [AdGuardVPNForWindows](https://github.com/AdguardTeam/AdGuardVPNForWindows)

AdGuard VPN for Windows 的存放庫。作為公開漏洞的追蹤器。

### [AdGuardVPNForMac](https://github.com/AdguardTeam/AdGuardVPNForMac)

AdGuard VPN for Mac 的存放庫—專為 macOS 設計的應用程式。

### [AdGuardVPNExtension](https://github.com/AdguardTeam/AdGuardVPNExtension)

AdGuard VPN 瀏覽器擴充功能的存放庫。

### [AdGuardVPNCLI](https://github.com/AdguardTeam/AdGuardVPNCLI)

AdGuard VPN for Linux 的存放庫——用於管理 VPN 連線的命令列介面。此存放庫作為錯誤追蹤系統（Bug tracker）使用。

## 知識庫與說明文件

### [KnowledgeBaseVPN](https://github.com/AdguardTeam/KnowledgeBaseVPN)

AdGuard VPN 知識庫旨在協助使用者更深入了解並使用 AdGuard VPN。其詳細說明了各項 AdGuard VPN 產品：從功能概覽、問題排解指南，到進階設定手冊與 API 文件。在此存放庫中，使用者可以：

- 針對知識庫文章提出修正或編輯建議
- 提議撰寫新文章
- 在本地端測試或執行該版本

## 核心函式庫

### [VPNLibs](https://github.com/AdguardTeam/VPNLibs)

跨平台 AdGuard VPN 產品用於實作 AdGuard VPN 通訊協定的共用程式碼庫。使用者可以：

- 為 VPN 堆疊行為做出貢獻
- 回報或查看效能問題與程式錯誤

## DNS 相關存放庫

可以在 AdGuard VPN 應用程式的「_DNS 伺服器_」區段中啟用 AdGuard DNS，以獲得額外保護。

### [AdGuardDNS](https://github.com/AdguardTeam/AdGuardDNS)

這是一個開源存放庫，同時也用於追蹤與 AdGuard DNS 服務相關的程式錯誤和問題。使用者可以：

- 查看與回報 DNS 問題
- 提出改善建議

### [AdGuardSDNSFilter](https://github.com/AdguardTeam/AdGuardSDNSFilter)

AdGuard DNS 過濾器的存放庫——用於 AdGuard DNS 與 DNS 篩選功能的主要 DNS 層級封鎖清單。使用者可以：

- 檢視目前的規則集
- 提議變更或新增內容

## 何處可找到所有 AdGuard 存放庫

上方我們列出了主要的 AdGuard VPN 相關存放庫，而 AdGuard 總計擁有 96 個存放庫。您可以 [在 AdGuardTeam GitHub 頁面上找到所有的存放庫。](https://github.com/orgs/AdguardTeam/repositories?type=all&q=visibility%3Apublic+archived%3Afalse)

## Related articles

- [How to contribute to the Knowledge Base](/community-guides/contribute/)
