<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>VPN 및 프록시 클라이언트</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <strong>한국어</strong> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">브라우저 설정 ↗</a> · <a href="https://gfan.io/?lang=ko#platforms">다운로드</a> · <a href="https://gfan.io/support.html?lang=ko">도움말</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">제휴 및 후원</a></p>

사용 중인 구독이나 노드를 가져오세요. 서버, 데이터 한도, 만료일은 서비스 제공업체가 관리합니다.

## 다운로드

| 기기 선택 | 다운로드 |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

APK를 설치하려면 Android 8 이상과 64비트 ARM 앱 지원이 필요합니다.

### Mac용 Litsail Direct에서 Pro 구매 복원하기

DMG 버전은 Pro가 필요하며 macOS 13 이상을 실행하는 Intel 및 Apple Silicon Mac을 지원합니다.

1. Pro를 구입한 Apple 계정으로 로그인하고 iCloud 키체인을 켭니다.
2. Mac App Store에서 설치한 Litsail에서 **설정 → 구매 복원**을 선택합니다. 이미 Pro가 활성화되어 있어도 이 단계를 진행하세요.
3. **Litsail Direct**를 엽니다. 잠금 해제 화면이 나타나면 **구매 복원**을 다시 선택합니다.

인증을 갱신하려면 7일에 한 번 이상 Mac App Store 버전을 여세요. 평생 이용권을 다시 구입할 필요는 없습니다.

## 로컬 프록시 도구 · 미리 보기 0.1.0

| 기기 선택 | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

로컬 파일에서 노드 하나를 선택합니다. SOCKS5는 127.0.0.1에서 TCP만 지원합니다. UDP, 시스템 또는 LAN 라우팅, 정책 그룹, 규칙은 지원하지 않습니다. OpenWrt와 NAS는 실기기에서 아직 검증하지 않았습니다.

- **Linux** — 압축을 풀고 list로 목록을 확인한 뒤 serve로 시작합니다.
- **OpenWrt** — procd 및 UCI 예제가 포함됩니다. 펌웨어 변경이 필요 없습니다.
- **NAS** — docker load로 이미지를 불러오고 구독 파일을 읽기 전용으로 마운트하세요.

[사용 안내](https://gfan.io/local-clients.html?lang=ko) · [SHA-256으로 확인](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## 기능

### 구독 가져오기

기기에 따라 URL을 붙여 넣거나 QR 코드를 스캔하거나 파일을 열 수 있습니다. Apple TV에서는 휴대폰으로 입력할 수 있습니다.

Rust 코어는 Shadowsocks, VMess, VLESS, Trojan, TUIC, Hysteria 2 등을 지원합니다. 지원 버전에서는 Hysteria v1 단일 포트 QUIC를 사용할 수 있습니다. 플랫폼마다 차이가 있습니다.

### 기존 규칙 유지

Clash YAML 또는 sing-box JSON 전체 설정을 가져오면 지원되는 그룹과 규칙이 유지됩니다. 지원하지 않는 항목은 가져오기 결과에서 확인하세요.

노드 목록이나 Base64만 있다면 지원 버전의 내장 규칙이나 전체 프록시를 선택하세요. 직접 연결한 대상에는 사용자의 공인 IP가 표시됩니다.

### 여러 구독 전환

여러 구독 출처를 기기에 저장하고 노드 수와 업체가 제공하는 데이터 사용량 및 만료일을 확인하세요. 갱신에 실패하면 URL과 만료일을 확인하세요. 새 설정이 작동할 때까지 기존 설정을 유지하세요.

### 노드 세부 설정

제공업체의 안내에 따라 별칭, 전송 방식, TLS, SNI, ALPN 등을 조정하세요.

## 사용 안내

1. 설치 후 구독 또는 노드를 가져오세요.
2. iOS에서 VPN을 구성하려면 사용자 승인이 필요합니다.
3. 노드와 모드를 선택해 연결하고 VPN을 허용한 뒤 새 웹페이지를 열어 확인하세요.

**구매 및 데이터**　iOS에서는 한 번 구매하면 광고가 제거됩니다. Mac과 Apple TV의 연결 조건은 앱에서 확인하세요. Pro에 구독 서비스는 포함되지 않습니다. 구매할 때 사용한 Apple 계정으로 구매 복원을 선택하세요. 구독 출처, 노드, 규칙은 앱에서 삭제할 수 있습니다. 구매, 광고, 개인정보 관련 사항은 고객 지원에 문의하세요.

## 제휴 및 후원

### XBoard 제휴사 플러그인 · 0.2.0

제공업체 회원 페이지에서 ‘Litsail로 가져오기 및 광고 제거 승인’을 선택하세요. 전체 구독을 저장하며 자동 연결하지 않습니다. 요금제가 유효한 동안 해당 구독의 인증된 노드에 연결하면 광고가 표시되지 않습니다. 업체 변경, 연결 해제 또는 만료 시 원래 광고 정책으로 돌아갑니다. 영구 Pro에는 영향이 없으며 언제든지 연동을 해제할 수 있습니다.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [사용 안내](https://gfan.io/xboard.html?lang=ko) · [XBoard (EN / 中文)](XBoard.md)

도메인 등록은 필요 없습니다. 패널, API, 구독은 리디렉션 없이 같은 HTTPS 호스트와 포트를 사용해야 합니다. Litsail iOS 1.1.10 또는 Android 1.0.21 이상이 필요합니다. 개인 링크나 토큰을 공유하지 마세요.


**[문의](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　구독 서비스 제공업체는 홈페이지, 내보내기 형식, 대상 기기, 인증 정보를 제거한 예제를 보내 주세요.

**[Litsail 후원](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　후원금, 테스트 기기, 번역 및 문서 지원을 환영합니다. 송금 전 이메일로 확인해 주세요.

[info@gfan.io](mailto:info@gfan.io)

## 도움말

[문제 신고](https://github.com/capblockinfo/Litsail/issues/new) · 기기, OS, 앱 버전, 오류를 알려 주세요. 개인 링크, QR 코드, 토큰, 암호, 원본 로그는 공개하지 마세요. 이 저장소는 자료만 제공합니다.

[개인정보 처리방침 (EN)](https://gfan.io/privacy-policy-en.html) · [서비스 약관 (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=ko)
