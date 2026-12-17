<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>Клиент VPN и прокси</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <strong>Русский</strong> · <a href="README.ar.md" lang="ar">العربية</a></p>
<p align="center"><a href="https://gfan.io/">Язык браузера ↗</a> · <a href="https://gfan.io/?lang=ru#platforms">Скачать</a> · <a href="https://gfan.io/support.html?lang=ru">Справка</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">Партнёрство и поддержка</a></p>

Импортируйте свою подписку или узел. Ваш провайдер предоставляет серверы, определяет лимит трафика и срок действия.

## Скачать

| Выберите устройство | Скачать |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

Для APK нужна версия Android от 8 с поддержкой 64-разрядных приложений ARM.

### Как восстановить Pro в Litsail Direct для Mac

Версия из DMG требует Pro и работает на Mac с процессором Intel или чипом Apple под управлением macOS 13 или новее.

1. Войдите в Аккаунт Apple, с которого вы купили Pro, и включите Связку ключей iCloud.
2. В версии Litsail из Mac App Store выберите **Настройки → Восстановить покупку**, даже если Pro уже активирован.
3. Откройте **Litsail Direct**. Если появится экран разблокировки, снова выберите **Восстановить покупку**.

Открывайте версию из Mac App Store хотя бы раз в 7 дней для подтверждения лицензии. Бессрочная покупка остаётся в силе.

## Локальный прокси · Бета 0.1.0

| Выберите устройство | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

Выберите один узел из локального файла. SOCKS5 принимает только TCP на 127.0.0.1. UDP, маршрутизация системы или локальной сети, группы и правила не поддерживаются. Испытания на устройствах OpenWrt и NAS ещё не проводились.

- **Linux** — Распакуйте архив. Команда list выводит узлы, serve запускает прокси.
- **OpenWrt** — Пакет с примерами procd и UCI. Менять прошивку не нужно.
- **NAS** — Загрузите образ через docker load и подключите файл только для чтения.

[Инструкция](https://gfan.io/local-clients.html?lang=ru) · [Проверить SHA-256](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## Функции

### Добавьте подписку

Вставьте ссылку, отсканируйте QR-код или откройте файл, если это позволяет устройство. На Apple TV можно вводить данные с телефона.

Ядро Rust поддерживает Shadowsocks, VMess, VLESS, Trojan, TUIC и Hysteria 2. В совместимых версиях Hysteria v1 работает через QUIC на одном порту. Возможности зависят от платформы.

### Сохраните правила

Импортируйте полный профиль Clash YAML или sing-box JSON, чтобы сохранить поддерживаемые группы и правила. Проверьте предупреждения при импорте.

Для списков узлов и Base64 используйте встроенные правила, если они доступны, или глобальный прокси. При прямом соединении сайту виден ваш публичный IP.

### Меняйте подписки

Сохраните несколько источников на устройстве. Можно увидеть число узлов, а также расход трафика и срок действия, если провайдер их передаёт. При ошибке проверьте ссылку и срок действия. Сохраните старый профиль, пока не заработает новый.

### Настройте узел

Измените имя, транспорт, TLS, SNI и ALPN в соответствии с настройками провайдера.

## Инструкция

1. Установите Litsail и импортируйте подписку или узел.
2. Для создания конфигурации VPN в iOS нужно ваше разрешение.
3. Выберите узел и режим, подключитесь, разрешите VPN и откройте новую страницу для проверки.

**Покупки и данные**　Разовая покупка отключает рекламу в iOS. Условия подключения на Mac и Apple TV указаны в приложении. Подписка приобретается отдельно. Восстановите покупку с аккаунтом Apple, с которого приобретали Pro. В приложении можно удалить источники, узлы и правила. С вопросами о покупках, приватности и рекламе обращайтесь в поддержку.

## Партнёрство и поддержка

### Плагин XBoard для партнёров · 0.2.0

В личном кабинете провайдера выберите «Импортировать в Litsail и разрешить отключение рекламы». Подписка сохранится целиком без автоподключения. Пока тариф активен, при подключении к его проверенным узлам рекламы не будет. При смене провайдера, отключении или истечении подписки возвращаются обычные правила. Бессрочный Pro сохраняется. Доступ можно отозвать в любое время.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [Инструкция](https://gfan.io/xboard.html?lang=ru) · [XBoard (EN / 中文)](XBoard.md)

Регистрировать домен не нужно. Панель, API и подписка должны использовать один хост и порт HTTPS без перенаправлений. Нужен Litsail от 1.1.10 для iOS или от 1.0.21 для Android. Не передавайте личные ссылки и токены.


**[Контакты](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　Для интеграции укажите сайт сервиса, формат экспорта, целевые устройства и приложите пример без учётных данных.

**[Поддержать Litsail](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　Приветствуются финансирование, устройства для тестов, переводы и помощь с документацией. До перевода средств согласуйте детали по почте.

[info@gfan.io](mailto:info@gfan.io)

## Справка

[Сообщить о проблеме](https://github.com/capblockinfo/Litsail/issues/new) · Укажите устройство, ОС, версию и ошибку. Не публикуйте личные ссылки, QR-коды, токены, пароли и исходные журналы. Репозиторий содержит только материалы о продукте.

[Конфиденциальность (EN)](https://gfan.io/privacy-policy-en.html) · [Условия обслуживания (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=ru)
