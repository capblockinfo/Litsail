<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>VPN・プロキシクライアント</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <strong>日本語</strong> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">ブラウザに合わせる ↗</a> · <a href="https://gfan.io/?lang=ja#platforms">ダウンロード</a> · <a href="https://gfan.io/support.html?lang=ja">ヘルプ</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">提携とご支援</a></p>

お手持ちのサブスクリプションやノードを読み込んでください。サーバー、通信量、有効期限は契約先が管理します。

## ダウンロード

| 端末を選択 | ダウンロード |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

APK には Android 8 以降と 64 ビット ARM アプリに対応する OS が必要です。

### Mac 版 Litsail Direct で Pro の購入を復元する

DMG 版には Pro が必要です。macOS 13 以降を搭載した Intel Mac と Apple シリコン搭載 Mac に対応しています。

1. Pro の購入に使った Apple Account でサインインし、iCloud キーチェーンを有効にします。
2. Mac App Store 版の Litsail で「設定」から「購入を復元」を選びます。すでに Pro が有効な場合も、この操作を行ってください。
3. **Litsail Direct** を開きます。ロック解除画面が表示されたら、ここでも「購入を復元」を選びます。

認証を更新するには、7 日に 1 回以上 Mac App Store 版を開いてください。買い切りの Pro を再購入する必要はありません。

## ローカルプロキシ · プレビュー 0.1.0

| 端末を選択 | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

ローカルファイルからノードを 1 つ選びます。SOCKS5 は 127.0.0.1 で TCP のみを受け付けます。UDP、端末全体や LAN の経路制御、グループ、ルールには対応しません。 OpenWrt と NAS は実機未検証です。

- **Linux** — 展開後に list で一覧を表示し、serve で起動します。
- **OpenWrt** — procd と UCI の設定例付き。ファームウェアの変更は不要です。
- **NAS** — docker load でイメージを読み込み、設定を読み取り専用でマウントします。

[使い方](https://gfan.io/local-clients.html?lang=ja) · [SHA-256 で照合](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## 機能

### サブスクリプションを追加

端末に応じて URL の貼り付け、QR コードの読み取り、ファイルの読み込みが可能です。Apple TV ではスマートフォンから入力できます。

Rust コアは Shadowsocks、VMess、VLESS、Trojan、TUIC、Hysteria 2 などに対応します。Hysteria v1 は対応版で単一ポートの QUIC を利用できます。対応範囲は端末によって異なります。

### 既存のルールを活用

Clash YAML または sing-box JSON を設定全体として読み込むと、対応するグループとルールが保持されます。未対応の項目は読み込み結果で確認できます。

ノードのみの一覧や Base64 では、対応版の組み込みルールかグローバルプロキシを選べます。直接接続先には自分の公開 IP が見えます。

### 複数の契約を切り替え

複数の配信元を端末に保存できます。ノード数のほか、提供されていれば通信量や有効期限も確認できます。 更新失敗時は URL と有効期限を確認し、新しい設定が使えるまで前の設定を残してください。

### ノードを調整

プロバイダーの指定に合わせて別名、トランスポート、TLS、SNI、ALPN などを設定できます。

## 使い方

1. インストール後に契約中のサービスの設定を読み込みます。
2. iOS で VPN 構成を作成するには許可が必要です。
3. ノードとモードを選んで接続し、VPN を許可して新しいページで確認します。

**購入とデータ**　iOS では一度の購入で広告を非表示にできます。Mac と Apple TV の接続条件はアプリでご確認ください。通信サービスは別途必要です。 購入時の Apple Account で「購入を復元」を選択します。 配信元、ノード、ルールはアプリから削除できます。購入、広告、プライバシーに関するご質問はサポートまで。

## 提携とご支援

### XBoard 事業者向けプラグイン · 0.2.0

事業者の会員ページで「Litsail にインポートして広告非表示を許可」を選びます。接続せずにサブスクリプション全体を保存します。プランの有効期間中にその契約の確認済みノードに接続すると広告が非表示になります。 他社への切り替え、切断、期限切れで通常の広告設定に戻ります。買い切りの Pro に影響はなく、いつでも連携を解除できます。

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [使い方](https://gfan.io/xboard.html?lang=ja) · [XBoard (EN / 中文)](XBoard.md)

ドメインの事前登録は不要です。管理画面、API、購読先は同一の HTTPS ホストとポートを使い、リダイレクトしないでください。Litsail の iOS 版 1.1.10 または Android 版 1.0.21 以降が必要です。個人用リンクやトークンは共有しないでください。


**[お問い合わせ](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　サービス事業者の方はサイト、配信形式、対象端末、認証情報を削除した例を添えてご連絡ください。

**[Litsail を支援](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　資金、テスト端末、翻訳、文書作成のご支援を歓迎します。送金前にメールでご確認ください。

[info@gfan.io](mailto:info@gfan.io)

## ヘルプ

[問題を報告](https://github.com/capblockinfo/Litsail/issues/new) · 端末、OS、アプリのバージョン、エラーを記載してください。私用 URL、QR コード、トークン、パスワード、生ログは公開しないでください。このリポジトリは資料専用です。

[プライバシーポリシー (EN)](https://gfan.io/privacy-policy-en.html) · [サービス規約 (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=ja)
