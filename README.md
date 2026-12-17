<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>VPN &amp; proxy client</strong></p>
<p align="center"><strong>English</strong> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">Browser default ↗</a> · <a href="https://gfan.io/?lang=en#platforms">Downloads</a> · <a href="https://gfan.io/support.html?lang=en">Help</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">Partnerships & sponsorships</a></p>

[Downloads](#downloads) · [Local proxy tools](#local-proxy-tools) · [Features](#features) · [Partnerships and sponsorships](#partnerships-and-sponsorships)

Manage multiple subscription sources, select a node and route traffic using your provider’s rules. **Bring your own subscription URL, configuration file or node.** Your provider supplies the servers and sets traffic limits and expiry dates.

## Downloads

| Device | Official download | Requirements and tips |
| --- | --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) | Import a subscription on your phone or tablet |
| Android phones / tablets | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) | The APK requires Android 8+ and ARM64 |
| Windows | [EXE 2.1.3](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) | x64 installer |
| Mac | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) | macOS 13+ · Intel / Apple silicon · Pro |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) | Search for Litsail on your TV and use a phone to help with import |
| Android TV | [APK 1.0.19](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) | Same APK as mobile. Requires Android 8+ with 64-bit ARM app support |

[Latest downloads](https://gfan.io/?lang=en#platforms) · [SHA-256 for the 20261215 downloads](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

A 64-bit TV processor can run a 32-bit OS. Check app support on the device before installing. Store availability, purchases and features vary by region, platform and release.

### Restore Pro in Litsail Direct for Mac

The DMG requires Pro and runs on Intel and Apple silicon Macs with macOS 13 or later.

1. Sign in with the Apple Account you used to buy Pro and enable iCloud Keychain.
2. In the Mac App Store version of Litsail, choose **Settings → Restore Purchase**, even if Pro is already active.
3. Open **Litsail Direct**. If the unlock screen appears, choose **Restore Purchase** there too.

Open the Mac App Store version at least once every 7 days to refresh verification. Your lifetime purchase stays valid.

## Local proxy tools

**Preview 0.1.0** lets an application on the same device use a local SOCKS5 proxy. Pick the archive for your CPU.

| Platform | Package | Intel / AMD | 64-bit ARM |
| --- | --- | --- | --- |
| Linux | Command line | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | Portable archive · procd + UCI | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | Docker image | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

Select one node from a local file, then point the application at the proxy. These tools listen on `127.0.0.1` and support TCP only. They do not route system or LAN traffic or apply subscription groups or rules. OpenWrt and NAS hardware testing is pending.

[Installation, node selection and startup guide →](https://gfan.io/local-clients.html?lang=en)

## Features

- **Flexible import.** Paste a URL, scan a QR code, open a file or add a node where supported. On Apple TV, scan the on-screen code with your phone to avoid typing lengthy settings with a remote.
- **Multiple sources.** Manage subscriptions and node selections locally. See usage and expiration dates when the provider supplies that information.
- **Refresh protection.** Versions with cache protection keep the last valid configuration if a refresh fails. If a temporary URL expires, request a new link before removing your saved subscription.
- **Node settings.** Review aliases, transports, TLS, SNI and ALPN options according to the selected protocol.

### Choosing a routing mode

| Your input | What to do |
| --- | --- |
| Clash YAML with groups and rules | Import the complete profile and select rule mode to keep supported groups and rules. |
| sing-box JSON with routing | Review the imported outbounds and routes. Advanced option support varies by release. |
| A single node, a Base64 list or a node-only feed | Choose a built-in routing preset where available, or use global proxy mode. Ask your provider for a complete profile if you need their specific rules. |

A regional preset can send local services directly and other traffic through your selected node. Direct destinations see your network’s public IP. With a complete profile, check which group handles the destination.

Native clients use a Rust core. Common node types include Shadowsocks, VMess, VLESS, Trojan, TUIC and Hysteria 2. Releases with Hysteria v1 support accept standard single-port QUIC configurations. Check import warnings for unsupported protocol or transport combinations.

## First connection

1. Install the client and add your subscription.
2. Check the imported nodes, groups and rules. A node-only feed may contain zero rules. Choose a node and routing mode.
3. Connect, approve the system VPN prompt if shown and open a new page to test the connection.
4. If traffic stalls after a network change, check network access, node status and subscription expiry.

On iOS, a one-time Pro purchase removes ads. Use the original Apple Account to restore it. For the standalone Mac edition, follow the Litsail Direct steps above. Pro does not include third-party subscriptions or data.

## Partnerships and sponsorships

### XBoard partner plugin · 0.2.0

In your provider’s account page, choose “Import into Litsail and authorize ad-free access”. Litsail saves the full subscription without connecting. Use a verified node from that active plan to hide ads. Switching providers, disconnecting or reaching expiry restores the normal ad policy. Permanent Pro is unchanged. You can unlink at any time.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [Guide](https://gfan.io/xboard.html?lang=en) · [XBoard (EN / 中文)](XBoard.md)

No domain registration is required. The panel, API and subscription must use the same HTTPS host and port without redirects. Requires iOS app 1.1.10 or Android app 1.0.21 or later. Never share private links or tokens.


We welcome subscription providers, control panel developers, community maintainers and sponsors.

| Contact | What to include |
| --- | --- |
| [Subscription partnerships](mailto:info@gfan.io?subject=Litsail%20%7C%20Subscription%20partnership) | Service name, website, export format, target devices, expected routing behavior and a minimal sample with credentials removed |
| [Project sponsorships](mailto:info@gfan.io?subject=Litsail%20%7C%20Sponsorship) | Your name or organization, preferred form of support and contact details. We welcome funding, test devices, translations and documentation support. |

Email **[info@gfan.io](mailto:info@gfan.io)** with the subject “Subscription partnership” or “Sponsorship”. Confirm arrangements through this address before sending funds.

## Feedback and privacy

[Open an issue](https://github.com/capblockinfo/Litsail/issues/new) with your device, OS, app version, import method, expected result and error message. **Keep live subscription URLs, QR codes, tokens, passwords and unredacted logs out of public issues.** For account, purchase or privacy questions, contact [support](https://gfan.io/support.html?lang=en).

[Privacy policy](https://gfan.io/privacy-policy-en.html) · [Terms of service](https://gfan.io/service-terms-en.html) · [Website](https://gfan.io/)

This repository hosts product information, download links and feedback. The Litsail client and core are closed source.
