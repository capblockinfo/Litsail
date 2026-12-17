<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>VPN 與代理訂閱用戶端</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <strong>繁體中文</strong> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">跟隨瀏覽器 ↗</a> · <a href="https://gfan.io/?lang=zh-Hant#platforms">下載</a> · <a href="https://gfan.io/support.html?lang=zh-Hant">說明中心</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">合作與資助</a></p>

匯入自己的訂閱或節點。伺服器、流量和有效期由你選擇的服務商提供。

## 下載

| 選擇裝置 | 下載 |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

APK 需要 Android 8 或更高版本，系統須支援 64 位 ARM 應用程式。

### 在 macOS 獨立版回復 Pro 購買項目

DMG 版需要 Pro，支援搭載 Intel 或 Apple 晶片且執行 macOS 13 或以上版本的 Mac。

1. 使用購買 Pro 時的 Apple 帳號登入，並開啟「iCloud 鑰匙圈」。
2. 開啟從 Mac App Store 安裝的 Litsail，選取**設定 → 回復購買**。即使已啟用永久 Pro，也請執行此步驟。
3. 開啟 **Litsail Direct**。如果仍顯示解鎖畫面，請再按一次**回復購買**。

每 7 天至少開啟一次 Mac App Store 版以更新授權。永久 Pro 仍然有效，無須重新購買。

## 本機代理工具 · 預覽版 0.1.0

| 選擇裝置 | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

從本機檔案選擇一個節點。SOCKS5 僅監聽 127.0.0.1，僅支援 TCP，不支援 UDP，不接管系統或區域網路流量，也不執行策略群組和分流規則。 OpenWrt 和 NAS 尚未完成硬體實測。

- **Linux** — 解壓後用 list 查看節點，再用 serve 啟動。
- **OpenWrt** — 便攜包，內含 procd 和 UCI 示例，無需刷機。
- **NAS** — 用 docker load 匯入 Docker 映像檔，唯讀掛載訂閱檔案。

[使用指南](https://gfan.io/local-clients.html?lang=zh-Hant) · [核對直接下載檔案的 SHA-256](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## 功能特性

### 匯入訂閱，快速連線

根據裝置選擇貼上連結、掃描 QR 碼或匯入檔案。Apple TV 可用手機輔助輸入訂閱。

Rust 核心支援 Shadowsocks、VMess、VLESS、Trojan、TUIC 和 Hysteria 2 等協議。支援 Hysteria v1 的版本可用單連接埠 QUIC。具體以平台和版本為準。

### 保留訂閱的分流規則

匯入完整的 Clash YAML 或 sing-box JSON，保留受支援的策略群組和規則。請在匯入摘要中查看未支援的選項。

純節點或 Base64 清單可按版本選用內建分流或全域代理。直連目標能看到本機網路的公用 IP。

### 多訂閱管理

在本機保存並切換多個來源。可查看節點數量，以及服務商提供的流量資訊和到期時間。 如果重新整理失敗，請檢查連結和有效期。在新設定可用前保留上次的有效設定。

### 調整節點設定

按協議修改節點別名、傳輸方式、TLS、SNI 和 ALPN 等參數。請以服務商提供的設定為準。

## 使用指南

1. 安裝 Litsail 後，匯入自己的訂閱或節點即可使用。
2. iOS 建立 VPN 設定前需獲得你的授權。
3. 選擇節點和模式，點選連線，按系統提示允許建立 VPN，再打開新網頁驗證。

**購買與資料**　iOS 版可一次性購買 Pro 移除廣告。Mac 和 Apple TV 的連線資格請查看應用程式內說明。Pro 不含第三方訂閱。 使用原購買 Pro 的 Apple 帳號，在應用程式內選擇回復購買。 可在應用程式內刪除訂閱來源、節點和本機規則。購買、隱私權和廣告問題請聯絡支援團隊。

## 合作與資助

### XBoard 合作廠商外掛 · 0.2.0

登入廠商會員中心，點選「匯入 Litsail 並授權免廣告」。App 會儲存完整訂閱，不會自動連線。方案有效期間，連線至該訂閱已驗證的節點即可免廣告。 切換廠商、斷線或到期後恢復原有廣告政策。永久 Pro 不受影響，可隨時解除授權。

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [使用指南](https://gfan.io/xboard.html?lang=zh-Hant) · [XBoard (EN / 中文)](XBoard.md)

無須登記網域。面板、API 與訂閱須使用相同的 HTTPS 網域及連接埠，不可重新導向。需要 Litsail iOS 版 1.1.10 或 Android 版 1.0.21 以上。請勿分享私人訂閱連結或權杖。


**[聯絡我們](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　歡迎訂閱服務商提供公開主頁、匯出格式、目標裝置和移除個資的範例，洽談訂閱連結整合與相容測試。

**[資助 Litsail](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　歡迎資金、測試裝置、翻譯和文件支援。資助前請透過電子郵件確認方式。

[info@gfan.io](mailto:info@gfan.io)

## 說明中心

[提交問題](https://github.com/capblockinfo/Litsail/issues/new) · 請註明裝置、系統、應用程式版本和錯誤提示。切勿公開真實連結、QR 碼、權杖、密碼或原始記錄。本倉庫僅提供產品資料。

[隱私權政策 (简体中文)](https://gfan.io/privacy-policy.html) · [服務條款 (简体中文)](https://gfan.io/service-terms.html) · [gfan.io](https://gfan.io/?lang=zh-Hant)
