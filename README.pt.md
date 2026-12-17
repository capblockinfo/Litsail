<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>Cliente VPN e proxy</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <strong>Português</strong> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">Idioma do navegador ↗</a> · <a href="https://gfan.io/?lang=pt#platforms">Downloads</a> · <a href="https://gfan.io/support.html?lang=pt">Ajuda</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">Parcerias e patrocínio</a></p>

Importe sua assinatura ou um nó. Seu provedor oferece os servidores e define o limite de dados e a validade.

## Downloads

| Escolha o dispositivo | Downloads |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

O APK exige Android 8 ou superior e suporte a apps ARM de 64 bits.

### Restaurar o Pro no Litsail Direct para Mac

A versão DMG requer o Pro e funciona em Macs com processador Intel ou chip da Apple e macOS 13 ou posterior.

1. Inicie sessão com a Conta Apple usada para comprar o Pro e ative as Chaves do iCloud.
2. Na versão do Litsail baixada da Mac App Store, selecione **Configurações → Restaurar compra**, mesmo que o Pro já esteja ativo.
3. Abra o **Litsail Direct**. Se aparecer a tela de desbloqueio, selecione **Restaurar compra** novamente.

Abra a versão da Mac App Store pelo menos uma vez a cada 7 dias para renovar a verificação. Sua compra vitalícia continua válida.

## Proxy local · Prévia 0.1.0

| Escolha o dispositivo | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

Escolha um nó de um arquivo local. O SOCKS5 escuta em 127.0.0.1 somente via TCP. Não há suporte a UDP, roteamento do sistema ou da rede local, grupos ou regras. Os testes em equipamentos OpenWrt e NAS ainda estão pendentes.

- **Linux** — Extraia os arquivos, veja os nós com list e inicie com serve.
- **OpenWrt** — Pacote portátil com exemplos de procd e UCI. Não exige troca de firmware.
- **NAS** — Use docker load para carregar a imagem e monte o arquivo somente para leitura.

[Guia](https://gfan.io/local-clients.html?lang=pt) · [Verificar com SHA-256](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## Recursos

### Importe uma assinatura

Conforme o dispositivo, cole a URL, leia um código QR ou abra um arquivo. Na Apple TV, use o celular para inserir os dados.

O núcleo Rust oferece suporte a Shadowsocks, VMess, VLESS, Trojan, TUIC e Hysteria 2. Versões com Hysteria v1 usam QUIC em uma só porta. Os recursos variam por plataforma.

### Mantenha suas regras

Importe o perfil completo do Clash YAML ou sing-box JSON para preservar regras e grupos compatíveis. Confira os avisos da importação.

Para listas de nós ou Base64, use as regras integradas quando disponíveis ou o proxy global. Os destinos diretos veem seu IP público.

### Alterne entre assinaturas

Salve várias fontes no dispositivo. Confira o número de nós, o consumo e a validade quando informados pelo provedor. Se a atualização falhar, confira a URL e a validade. Mantenha o perfil anterior até que o novo funcione.

### Ajuste cada nó

Edite nome, transporte, TLS, SNI e ALPN conforme a configuração do provedor.

## Guia

1. Instale o Litsail e importe sua assinatura ou nó.
2. O iOS pede autorização para criar uma configuração VPN.
3. Escolha o nó e o modo, conecte, autorize a VPN e abra uma nova página para testar.

**Compras e dados**　Uma compra única remove os anúncios no iOS. Confira os requisitos de conexão no app para Mac e Apple TV. A assinatura é contratada à parte. Restaure a compra com a mesma conta Apple usada para comprar o Pro. Exclua fontes, nós e regras no app. Para dúvidas sobre compras, privacidade ou anúncios, fale com o suporte.

## Parcerias e patrocínio

### Plugin XBoard para provedores · 0.2.0

Na área do cliente, escolha «Importar para o Litsail e autorizar o uso sem anúncios». A assinatura completa é salva sem conexão automática. Com o plano ativo, use um dos nós verificados da assinatura para ocultar os anúncios. Ao trocar de provedor, desconectar ou atingir a validade, volta a política habitual. O Pro permanente é mantido. Você pode revogar a autorização a qualquer momento.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [Guia](https://gfan.io/xboard.html?lang=pt) · [XBoard (EN / 中文)](XBoard.md)

Não é preciso registrar o domínio. Painel, API e assinatura devem usar o mesmo host e porta HTTPS, sem redirecionamentos. Requer Litsail 1.1.10 para iOS ou 1.0.21 para Android ou superior. Não compartilhe links privados nem tokens.


**[Contato](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　Provedores podem enviar site, formato de exportação, dispositivos de destino e um exemplo sem credenciais para discutir a integração.

**[Apoie o Litsail](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　Aceitamos apoio financeiro, equipamentos de teste, traduções e documentação. Confirme os detalhes por e-mail antes de enviar fundos.

[info@gfan.io](mailto:info@gfan.io)

## Ajuda

[Relatar problema](https://github.com/capblockinfo/Litsail/issues/new) · Informe dispositivo, sistema, versão do app e erro. Nunca publique links privados, códigos QR, tokens, senhas ou logs brutos. Este repositório contém apenas documentação.

[Privacidade (EN)](https://gfan.io/privacy-policy-en.html) · [Termos de serviço (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=pt)
