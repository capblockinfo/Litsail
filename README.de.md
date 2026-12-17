<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>VPN- und Proxy-Client</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <strong>Deutsch</strong><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">Browsersprache ↗</a> · <a href="https://gfan.io/?lang=de#platforms">Downloads</a> · <a href="https://gfan.io/support.html?lang=de">Hilfe</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">Kooperation & Förderung</a></p>

Importiere dein eigenes Abo oder einen Server. Dein Anbieter stellt die Server bereit und legt Datenvolumen und Laufzeit fest.

## Downloads

| Gerät wählen | Downloads |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

Die APK erfordert Android 8 oder neuer und ein System für 64-Bit-ARM-Apps.

### Pro in Litsail Direct für Mac wiederherstellen

Die DMG-Version erfordert Pro und läuft ab macOS 13 auf Macs mit Intel-Prozessor oder Apple Chip.

1. Melde dich mit dem Apple Account an, mit dem du Pro gekauft hast, und aktiviere den iCloud-Schlüsselbund.
2. Öffne Litsail aus dem Mac App Store und wähle **Einstellungen → Kauf wiederherstellen**, auch wenn Pro bereits aktiv ist.
3. Öffne **Litsail Direct**. Wenn der Bildschirm zum Freischalten erscheint, wähle dort erneut **Kauf wiederherstellen**.

Öffne die Version aus dem Mac App Store mindestens alle 7 Tage, um die Berechtigung zu bestätigen. Dein einmaliger Kauf bleibt gültig.

## Lokale Proxys · Vorschau 0.1.0

| Gerät wählen | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

Wähle einen Server aus einer lokalen Datei. SOCKS5 lauscht auf 127.0.0.1 und unterstützt nur TCP. Kein UDP, System- oder LAN-Routing, keine Gruppen oder Regeln. Tests auf OpenWrt- und NAS-Geräten stehen noch aus.

- **Linux** — Entpacken, Server mit list anzeigen und mit serve starten.
- **OpenWrt** — Portables Paket mit procd- und UCI-Beispielen. Keine neue Firmware nötig.
- **NAS** — Image mit docker load laden und die Abo-Datei schreibgeschützt einbinden.

[Anleitung](https://gfan.io/local-clients.html?lang=de) · [SHA-256-Prüfsummen](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## Funktionen

### Abo importieren

Je nach Gerät kannst du eine URL einfügen, einen QR-Code scannen oder eine Datei öffnen. Auf Apple TV hilft das Smartphone bei der Eingabe.

Der Rust-Kern unterstützt unter anderem Shadowsocks, VMess, VLESS, Trojan, TUIC und Hysteria 2. Kompatible Versionen unterstützen Hysteria v1 mit QUIC auf einem Port. Der Umfang variiert je nach Plattform.

### Regeln übernehmen

Importiere ein vollständiges Clash-YAML- oder sing-box-JSON-Profil, um unterstützte Gruppen und Regeln zu behalten. Prüfe die Importhinweise.

Für reine Serverlisten oder Base64 nutze bei Verfügbarkeit integrierte Regeln oder den globalen Proxy. Bei Direktverbindungen sehen Ziele deine öffentliche IP.

### Zwischen Abos wechseln

Speichere mehrere Quellen auf deinem Gerät. Neben der Serveranzahl siehst du Verbrauch und Ablaufdatum, sofern der Anbieter diese Daten liefert. Prüfe bei Fehlern URL und Ablaufdatum. Behalte das bisherige Profil, bis das neue funktioniert.

### Server anpassen

Passe Namen, Transport, TLS, SNI und ALPN nach den Vorgaben deines Anbieters an.

## Anleitung

1. Installiere Litsail und importiere dein Abo oder einen Server.
2. iOS benötigt deine Zustimmung zum Einrichten eines VPN.
3. Wähle Server und Modus, verbinde dich, erlaube das VPN und öffne zum Test eine neue Seite.

**Käufe & Daten**　Ein einmaliger Kauf entfernt Werbung auf iOS. Die Voraussetzungen für Mac und Apple TV stehen in der App. Ein Abo ist separat erforderlich. Stelle den Kauf mit dem ursprünglichen Apple Account wieder her. Quellen, Server und Regeln kannst du in der App löschen. Bei Fragen zu Käufen, Datenschutz oder Werbung hilft der Support.

## Kooperation & Förderung

### XBoard-Plugin für Anbieter · 0.2.0

Wählen Sie im Kundenportal „In Litsail importieren und Werbefreiheit erlauben“. Die App speichert das vollständige Abo ohne automatische Verbindung. Solange das Abo läuft, bleiben Verbindungen über dessen bestätigte Knoten werbefrei. Bei Anbieterwechsel, Trennung oder Ablauf gelten die üblichen Werbeeinstellungen. Dauerhaftes Pro bleibt erhalten. Die Freigabe ist jederzeit widerrufbar.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [Anleitung](https://gfan.io/xboard.html?lang=de) · [XBoard (EN / 中文)](XBoard.md)

Keine Domainregistrierung nötig. Portal, API und Abo müssen denselben HTTPS-Host und Port ohne Weiterleitung nutzen. Ab Litsail 1.1.10 für iOS oder 1.0.21 für Android. Teilen Sie keine privaten Links oder Tokens.


**[Kontakt](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　Anbieter können uns ihre Website, das Exportformat, Zielgeräte und ein anonymisiertes Beispiel schicken, um eine Integration zu besprechen.

**[Litsail fördern](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　Wir freuen uns über finanzielle Unterstützung, Testgeräte, Übersetzungen und Dokumentation. Bitte kläre die Details vor einer Zahlung per E-Mail.

[info@gfan.io](mailto:info@gfan.io)

## Hilfe

[Problem melden](https://github.com/capblockinfo/Litsail/issues/new) · Nenne Gerät, Betriebssystem, App-Version und Fehler. Veröffentliche keine privaten Links, QR-Codes, Token, Passwörter oder Rohprotokolle. Dieses Repository enthält nur Produktinformationen.

[Datenschutz (EN)](https://gfan.io/privacy-policy-en.html) · [Dienstbedingungen (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=de)
