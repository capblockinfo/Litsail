<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>Client VPN et proxy</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <strong>Français</strong> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">Langue du navigateur ↗</a> · <a href="https://gfan.io/?lang=fr#platforms">Téléchargements</a> · <a href="https://gfan.io/support.html?lang=fr">Aide</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">Partenariats et soutien</a></p>

Importez votre abonnement ou votre serveur. Votre fournisseur définit le quota de données et la date d’expiration.

## Téléchargements

| Choisissez un appareil | Téléchargements |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

L’APK nécessite Android 8 ou une version ultérieure et la prise en charge des applications ARM 64 bits.

### Restaurer Pro dans Litsail Direct pour Mac

La version DMG nécessite Pro et fonctionne sur les Mac à processeur Intel ou à puce Apple sous macOS 13 ou version ultérieure.

1. Connectez-vous avec le compte Apple utilisé pour acheter Pro et activez le trousseau iCloud.
2. Dans la version de Litsail téléchargée sur le Mac App Store, choisissez **Réglages → Restaurer l’achat**, même si Pro est déjà actif.
3. Ouvrez **Litsail Direct**. Si l’écran de déverrouillage apparaît, choisissez à nouveau **Restaurer l’achat**.

Ouvrez la version du Mac App Store au moins une fois tous les 7 jours pour renouveler la vérification. Votre achat à vie reste valable.

## Proxy local · Aperçu 0.1.0

| Choisissez un appareil | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

Choisissez un serveur dans un fichier local. SOCKS5 écoute sur 127.0.0.1 en TCP uniquement. UDP, routage du système ou du réseau local, groupes et règles ne sont pas pris en charge. Les essais sur du matériel OpenWrt et NAS restent à faire.

- **Linux** — Décompressez, affichez les serveurs avec list et démarrez avec serve.
- **OpenWrt** — Archive portable avec exemples procd et UCI. Aucun changement de micrologiciel requis.
- **NAS** — Chargez l’image avec docker load et montez l’abonnement en lecture seule.

[Guide](https://gfan.io/local-clients.html?lang=fr) · [Vérifier les sommes SHA-256](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## Fonctions

### Importez un abonnement

Selon votre appareil, collez une URL, scannez un code QR ou ouvrez un fichier. Sur Apple TV, utilisez votre téléphone pour la saisie.

Le moteur Rust gère notamment Shadowsocks, VMess, VLESS, Trojan, TUIC et Hysteria 2. Les versions compatibles avec Hysteria v1 utilisent QUIC sur un seul port. La disponibilité dépend de la plateforme.

### Gardez vos règles

Importez un profil Clash YAML ou sing-box JSON complet pour conserver les groupes et les règles compatibles. Vérifiez les avertissements à l’importation.

Pour les listes de serveurs ou Base64, choisissez les règles intégrées si disponibles ou le proxy global. Les destinations directes voient votre IP publique.

### Passez d’un abonnement à l’autre

Enregistrez plusieurs sources sur votre appareil. Consultez le nombre de serveurs, la consommation et la date d’expiration si elles sont fournies. En cas d’échec, vérifiez l’URL et la date d’expiration. Conservez le profil précédent jusqu’à ce que le nouveau fonctionne.

### Réglez chaque serveur

Modifiez le nom, le transport, TLS, SNI et ALPN selon les paramètres de votre fournisseur.

## Guide

1. Installez Litsail et importez votre abonnement ou un serveur.
2. iOS demande votre accord pour créer une configuration VPN.
3. Choisissez le serveur et le mode, connectez-vous, autorisez le VPN et ouvrez une nouvelle page pour tester.

**Achats et données**　Un achat unique supprime la publicité sur iOS. Consultez les conditions de connexion dans les apps Mac et Apple TV. L’abonnement est vendu séparément. Restaurez l’achat avec le compte Apple utilisé pour acheter Pro. Vous pouvez supprimer sources, serveurs et règles dans l’app. Contactez l’assistance pour les achats, la confidentialité ou la publicité.

## Partenariats et soutien

### Extension XBoard pour les fournisseurs · 0.2.0

Dans votre espace client, choisissez « Importer dans Litsail et autoriser le mode sans publicité ». L’abonnement complet est enregistré sans connexion automatique. Utilisez un de ses nœuds vérifiés pendant sa validité pour masquer les publicités. Changer de fournisseur, se déconnecter ou arriver à échéance rétablit les règles habituelles. Pro à vie reste inchangé. L’autorisation est révocable à tout moment.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [Guide](https://gfan.io/xboard.html?lang=fr) · [XBoard (EN / 中文)](XBoard.md)

Aucun enregistrement du domaine requis. Le portail, l’API et l’abonnement doivent utiliser le même hôte et le même port HTTPS sans redirection. Dès Litsail 1.1.10 pour iOS ou 1.0.21 pour Android. Ne partagez ni liens privés ni jetons.


**[Contact](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　Pour intégrer votre service, indiquez votre site, le format d’export, les appareils ciblés et un exemple sans identifiants.

**[Soutenir Litsail](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　Financement, appareils de test, traductions et documentation sont les bienvenus. Confirmez les modalités par e-mail avant tout versement.

[info@gfan.io](mailto:info@gfan.io)

## Aide

[Signaler un problème](https://github.com/capblockinfo/Litsail/issues/new) · Précisez l’appareil, le système, la version et l’erreur. Ne publiez aucun lien privé, code QR, jeton, mot de passe ni journal brut. Ce dépôt contient uniquement de la documentation.

[Confidentialité (EN)](https://gfan.io/privacy-policy-en.html) · [Conditions de service (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=fr)
