<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>Client VPN e proxy</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <strong>Italiano</strong> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">Lingua del browser ↗</a> · <a href="https://gfan.io/?lang=it#platforms">Download</a> · <a href="https://gfan.io/support.html?lang=it">Assistenza</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">Collaborazioni e sostegno</a></p>

Importa il tuo abbonamento o un nodo. Il fornitore mette a disposizione i server e stabilisce il traffico incluso e la scadenza.

## Download

| Scegli il dispositivo | Download |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

L’APK richiede Android 8 o successivo e il supporto per app ARM a 64 bit.

### Ripristinare Pro in Litsail Direct per Mac

La versione DMG richiede Pro ed è compatibile con i Mac con processore Intel o chip Apple e macOS 13 o versioni successive.

1. Accedi con l’Apple Account usato per acquistare Pro e attiva il portachiavi iCloud.
2. Nella versione di Litsail scaricata dal Mac App Store, scegli **Impostazioni → Ripristina acquisto** anche se Pro è già attivo.
3. Apri **Litsail Direct**. Se appare la schermata di sblocco, seleziona di nuovo **Ripristina acquisto**.

Apri la versione del Mac App Store almeno una volta ogni 7 giorni per rinnovare la verifica. Il tuo acquisto a vita resta valido.

## Proxy locale · Anteprima 0.1.0

| Scegli il dispositivo | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

Scegli un nodo da un file locale. SOCKS5 ascolta su 127.0.0.1 solo per TCP. Non supporta UDP, instradamento di sistema o LAN, gruppi o regole. I test su hardware OpenWrt e NAS sono ancora da eseguire.

- **Linux** — Estrai i file, elenca i nodi con list e avvia con serve.
- **OpenWrt** — Pacchetto portatile con esempi procd e UCI. Non serve cambiare firmware.
- **NAS** — Carica l’immagine con docker load e monta il file in sola lettura.

[Guida](https://gfan.io/local-clients.html?lang=it) · [Verifica con SHA-256](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## Funzioni

### Importa un abbonamento

Incolla un URL, scansiona un codice QR o apri un file sui dispositivi compatibili. Su Apple TV puoi usare il telefono per inserire i dati.

Il motore Rust supporta Shadowsocks, VMess, VLESS, Trojan, TUIC e Hysteria 2. Le versioni compatibili con Hysteria v1 usano QUIC su una sola porta. Le opzioni variano per piattaforma.

### Mantieni le regole

Importa il profilo completo Clash YAML o sing-box JSON per conservare gruppi e regole compatibili. Controlla gli avvisi di importazione.

Per elenchi di nodi o Base64, scegli le regole integrate se disponibili o il proxy globale. Le destinazioni dirette vedono il tuo IP pubblico.

### Passa da un abbonamento all’altro

Salva più fonti sul dispositivo. Controlla il numero di nodi e, se disponibili, il consumo e la scadenza. Se l’aggiornamento fallisce, verifica URL e scadenza. Mantieni il profilo precedente finché quello nuovo non funziona correttamente.

### Personalizza i nodi

Modifica nome, trasporto, TLS, SNI e ALPN in base alle impostazioni del fornitore.

## Guida

1. Installa Litsail e importa il tuo abbonamento o nodo.
2. iOS richiede il consenso per creare una configurazione VPN.
3. Scegli nodo e modalità, connettiti, autorizza la VPN e apri una pagina per verificare.

**Acquisti e dati**　Un acquisto singolo rimuove la pubblicità su iOS. Consulta i requisiti di connessione nelle app per Mac e Apple TV. L’abbonamento è separato. Ripristina l’acquisto con l’account Apple usato per acquistare Pro. Puoi eliminare fonti, nodi e regole nell’app. Per acquisti, privacy o pubblicità contatta l’assistenza.

## Collaborazioni e sostegno

### Plugin XBoard per i fornitori · 0.2.0

Nel portale del fornitore scegli «Importa in Litsail e autorizza la modalità senza pubblicità». L’app salva l’intero abbonamento senza connettersi. Con un piano attivo, usa uno dei suoi nodi verificati per nascondere gli annunci. Se cambi fornitore, ti disconnetti o l’abbonamento scade, tornano le normali regole pubblicitarie. Pro permanente resta invariato. Puoi revocare l’accesso in qualsiasi momento.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [Guida](https://gfan.io/xboard.html?lang=it) · [XBoard (EN / 中文)](XBoard.md)

Non occorre registrare il dominio. Pannello, API e abbonamento devono usare host e porta HTTPS identici, senza reindirizzamenti. Da Litsail 1.1.10 per iOS o 1.0.21 per Android. Non condividere link privati o token.


**[Contatti](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　Per integrare il tuo servizio, inviaci il sito, il formato di esportazione, i dispositivi e un esempio privo di credenziali.

**[Sostieni Litsail](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　Accettiamo contributi economici, dispositivi di prova, traduzioni e documentazione. Conferma i dettagli via email prima di inviare fondi.

[info@gfan.io](mailto:info@gfan.io)

## Assistenza

[Segnala un problema](https://github.com/capblockinfo/Litsail/issues/new) · Indica dispositivo, sistema, versione ed errore. Non pubblicare link privati, codici QR, token, password o log integrali. Il repository contiene solo documentazione.

[Informativa sulla privacy (EN)](https://gfan.io/privacy-policy-en.html) · [Termini di servizio (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=it)
