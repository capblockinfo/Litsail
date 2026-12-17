<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>Cliente VPN y proxy</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><strong>Español</strong> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">Idioma del navegador ↗</a> · <a href="https://gfan.io/?lang=es#platforms">Descargas</a> · <a href="https://gfan.io/support.html?lang=es">Ayuda</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">Colaboración y patrocinio</a></p>

Importa tu suscripción o nodo. Tu proveedor ofrece los servidores y fija la cuota de datos y la fecha de vencimiento.

## Descargas

| Elige tu dispositivo | Descargas |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

El APK requiere Android 8 o posterior y un sistema compatible con apps ARM de 64 bits.

### Restaurar Pro en Litsail Direct para Mac

La versión DMG requiere Pro y funciona en equipos Mac con procesador Intel o chip de Apple y macOS 13 o posterior.

1. Inicia sesión con la cuenta de Apple que usaste para comprar Pro y activa el llavero de iCloud.
2. Abre la versión de Litsail que descargaste del Mac App Store y selecciona **Ajustes → Restaurar compra**, aunque Pro ya esté activo.
3. Abre **Litsail Direct**. Si ves la pantalla de desbloqueo, vuelve a seleccionar **Restaurar compra**.

Abre la versión del Mac App Store al menos una vez cada 7 días para renovar la verificación. Tu compra de por vida sigue vigente.

## Proxy local · Prueba 0.1.0

| Elige tu dispositivo | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

Elige un nodo de un archivo local. SOCKS5 solo escucha en 127.0.0.1 y admite TCP. No admite UDP, enrutamiento del sistema o la LAN, grupos ni reglas. Faltan pruebas en equipos físicos con OpenWrt y NAS.

- **Linux** — Descomprime, consulta los nodos con list e inicia con serve.
- **OpenWrt** — Paquete portátil con ejemplos de procd y UCI. No requiere cambiar el firmware.
- **NAS** — Carga la imagen con docker load y monta la suscripción en modo de solo lectura.

[Guía](https://gfan.io/local-clients.html?lang=es) · [Verificar con SHA-256](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## Funciones

### Importa tu suscripción

Según el dispositivo, pega la URL, escanea un código QR o abre un archivo. En Apple TV puedes introducir los datos con el móvil.

El núcleo en Rust admite Shadowsocks, VMess, VLESS, Trojan, TUIC y Hysteria 2, entre otros. Las versiones compatibles con Hysteria v1 usan QUIC de un solo puerto. Las opciones dependen de la plataforma.

### Conserva tus reglas

Importa el perfil completo de Clash YAML o sing-box JSON para conservar los grupos y reglas compatibles. Revisa los avisos de importación.

Para listas de nodos o Base64, usa las reglas integradas si están disponibles o el proxy global. Los destinos directos ven tu IP pública.

### Cambia de suscripción

Guarda varias fuentes en tu dispositivo. Consulta el número de nodos y, si el proveedor los indica, el consumo y la fecha de vencimiento. Si falla la actualización, comprueba la URL y la fecha de vencimiento. Conserva el perfil anterior hasta que el nuevo funcione.

### Ajusta cada nodo

Edita el alias, el transporte, TLS, SNI y ALPN según la configuración de tu proveedor.

## Guía

1. Instala Litsail e importa tu suscripción o nodo.
2. iOS necesita permiso para crear la configuración VPN.
3. Elige nodo y modo, conecta, autoriza la VPN y abre una página nueva para comprobar la conexión.

**Compras y datos**　Un pago único elimina los anuncios en iOS. Consulta los requisitos de conexión en la app para Mac y Apple TV. La suscripción se contrata por separado. Restaura la compra con la cuenta de Apple que usaste al adquirir Pro. Puedes eliminar fuentes, nodos y reglas desde la app. Para consultas sobre compras, privacidad o publicidad, contacta con soporte.

## Colaboración y patrocinio

### Complemento de XBoard para proveedores · 0.2.0

En el portal de tu proveedor, elige «Importar en Litsail y autorizar el uso sin anuncios». Se guarda la suscripción completa sin conectar la VPN. Mientras el plan esté activo, conéctate a uno de sus nodos verificados para evitar anuncios. Al cambiar de proveedor, desconectarse o vencer la suscripción se restaura la política habitual. Pro permanente se mantiene. Puede revocar el acceso en cualquier momento.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [Guía](https://gfan.io/xboard.html?lang=es) · [XBoard (EN / 中文)](XBoard.md)

No hace falta registrar el dominio. El panel, la API y la suscripción deben usar el mismo host y puerto HTTPS sin redirecciones. Requiere Litsail 1.1.10 para iOS o 1.0.21 para Android, o posterior. No compartas enlaces privados ni tokens.


**[Contacto](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　Para integrar tu servicio, envíanos la web, el formato de exportación, los dispositivos de destino y un ejemplo sin credenciales.

**[Patrocinar Litsail](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　Agradecemos financiación, equipos de prueba, traducciones y documentación. Confirma los detalles por correo antes de enviar fondos.

[info@gfan.io](mailto:info@gfan.io)

## Ayuda

[Informar de un problema](https://github.com/capblockinfo/Litsail/issues/new) · Indica dispositivo, sistema, versión de la app y error. No publiques enlaces privados, códigos QR, tokens, contraseñas ni registros sin filtrar. Este repositorio solo contiene documentación.

[Privacidad (EN)](https://gfan.io/privacy-policy-en.html) · [Condiciones del servicio (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=es)
