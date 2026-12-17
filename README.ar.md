<p align="center"><img src="litsail.svg" width="92" alt="Litsail"></p>
<h1 align="center">Litsail</h1>
<p align="center"><strong>تطبيق VPN ووكيل الشبكة</strong></p>
<p align="center"><a href="README.md" lang="en">English</a> · <a href="README.zh-Hans.md" lang="zh-Hans">简体中文</a> · <a href="README.zh-Hant.md" lang="zh-Hant">繁體中文</a> · <a href="README.ja.md" lang="ja">日本語</a> · <a href="README.ko.md" lang="ko">한국어</a> · <a href="README.de.md" lang="de">Deutsch</a><br><a href="README.es.md" lang="es">Español</a> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.it.md" lang="it">Italiano</a> · <a href="README.pt.md" lang="pt">Português</a> · <a href="README.ru.md" lang="ru">Русский</a> · <strong>العربية</strong></p>
<p align="center"><a href="https://gfan.io/">لغة المتصفح ↗</a> · <a href="https://gfan.io/?lang=ar#platforms">التنزيلات</a> · <a href="https://gfan.io/support.html?lang=ar">المساعدة</a> · <a href="mailto:info@gfan.io?subject=Litsail%20Partnership">الشراكات والدعم</a></p>

‏استورد اشتراكك أو خادمك. يوفر مزوّد الخدمة الخوادم ويحدد حجم البيانات وتاريخ الانتهاء.

## ‏التنزيلات

| اختر جهازك | التنزيلات |
| --- | --- |
| iPhone / iPad | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=iphone) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.capblocksl.litsail) · [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |
| Windows | [EXE 2.1.3 · x64](https://downloads.gfan.io/releases/20261215/LitsailVPN-2.1.3-win-x64.exe) |
| macOS | [Mac App Store](https://apps.apple.com/app/litsail/id6782580284?platform=mac) · [DMG 1.0.5](https://downloads.gfan.io/releases/20261217/Litsail-Direct-1.0.5.dmg) · [SHA-256](https://downloads.gfan.io/releases/20261217/SHA256SUMS-23.txt) |
| Apple TV | [App Store](https://apps.apple.com/app/litsail/id6782580284?platform=tv) |
| Android TV | [APK 1.0.19 · ARM64](https://downloads.gfan.io/releases/20261215/Litsail-1.0.19-arm64-v8a.apk) |

‏يتطلب ملف APK نظام Android 8 أو أحدث مع دعم تطبيقات ARM بمعمارية 64 بت.

### ‏استعادة شراء Pro في Litsail Direct على Mac

‏تتطلب نسخة DMG ترخيص Pro وتعمل على أجهزة Mac المزودة بمعالج Intel أو شريحة Apple بنظام macOS 13 أو أحدث.

1. ‏سجّل الدخول بحساب Apple الذي استخدمته لشراء Pro وفعّل سلسلة مفاتيح iCloud.
2. ‏افتح نسخة Litsail التي نزّلتها من Mac App Store واختر **الإعدادات ← استعادة الشراء** حتى لو كان Pro مفعّلًا بالفعل.
3. ‏افتح **Litsail Direct**. إذا ظهرت شاشة إلغاء القفل، فاختر **استعادة الشراء** مرة أخرى.

‏افتح نسخة Mac App Store مرة واحدة على الأقل كل 7 أيام لتجديد التحقق. يظل الشراء الدائم ساريًا ولا يلزم الدفع مجددًا.

## ‏وكيل محلي · تجريبي 0.1.0

| اختر جهازك | Intel / AMD | ARM |
| --- | --- | --- |
| Linux | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-Linux-0.1.0-aarch64.tar.gz) |
| OpenWrt | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-OpenWrt-0.1.0-aarch64.tar.gz) |
| NAS | [x86_64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-x86_64.tar.gz) | [ARM64](https://downloads.gfan.io/releases/20261215/Litsail-NAS-0.1.0-aarch64.tar.gz) |

‏اختر خادمًا واحدًا من ملف محلي. يستمع SOCKS5 على 127.0.0.1 ويدعم TCP فقط. لا يشمل UDP أو توجيه النظام أو الشبكة المحلية أو المجموعات أو القواعد. لم يكتمل الاختبار على أجهزة OpenWrt وNAS الفعلية.

- **Linux** — فك الضغط واعرض الخوادم باستخدام list ثم شغّل الخدمة باستخدام serve.
- **OpenWrt** — حزمة محمولة تتضمن أمثلة procd وUCI دون تغيير البرنامج الثابت.
- **NAS** — حمّل الصورة باستخدام docker load واربط ملف الاشتراك للقراءة فقط.

[الدليل](https://gfan.io/local-clients.html?lang=ar) · [التحقق باستخدام SHA-256](https://downloads.gfan.io/releases/20261215/SHA256SUMS.txt)

## ‏المزايا

### ‏استيراد الاشتراك

‏الصق الرابط أو امسح رمز QR أو افتح ملفًا حسب جهازك. على Apple TV يمكنك إدخال البيانات باستخدام هاتفك.

‏يدعم محرك Rust بروتوكولات منها Shadowsocks وVMess وVLESS وTrojan وTUIC وHysteria 2. تستخدم الإصدارات المتوافقة مع Hysteria v1 بروتوكول QUIC بمنفذ واحد. تختلف المزايا حسب المنصة.

### ‏الاحتفاظ بقواعد التوجيه

‏استورد ملف Clash YAML أو sing-box JSON كاملًا للاحتفاظ بالمجموعات والقواعد المدعومة. راجع تنبيهات الاستيراد للخيارات غير المدعومة.

‏لقوائم الخوادم أو Base64 اختر القواعد المدمجة عند توفرها أو الوكيل الشامل. ترى الوجهات المباشرة عنوان IP العام الخاص بك.

### ‏التبديل بين الاشتراكات

‏احفظ مصادر متعددة على جهازك. يمكنك عرض عدد الخوادم والاستهلاك وتاريخ الانتهاء إذا وفرها مزوّد الخدمة. عند تعذر التحديث تحقق من الرابط وتاريخ الانتهاء. احتفظ بالملف السابق حتى يعمل الجديد.

### ‏ضبط الخادم

‏عدّل الاسم والنقل وإعدادات TLS وSNI وALPN وفق تعليمات مزوّد الخدمة.

## ‏الدليل

1. ثبّت Litsail ثم استورد اشتراكك أو خادمك.
2. يتطلب إنشاء إعداد VPN على iOS موافقتك.
3. اختر الخادم والوضع واتصل واسمح بإعداد VPN ثم افتح صفحة جديدة للاختبار.

**المشتريات والبيانات**　يمكنك إزالة الإعلانات في iOS بعملية شراء واحدة. راجع شروط الاتصال داخل التطبيق على Mac وApple TV. يلزم اشتراك منفصل. استعد عملية الشراء بحساب Apple الذي استخدمته لشراء Pro. يمكنك حذف المصادر والخوادم والقواعد داخل التطبيق. تواصل مع الدعم بشأن المشتريات أو الخصوصية أو الإعلانات.

## ‏الشراكات والدعم

### إضافة XBoard لمقدمي الخدمة · 0.2.0

من حسابك لدى المزوّد اختر «الاستيراد إلى Litsail والسماح بإخفاء الإعلانات». يحفظ التطبيق الاشتراك كاملًا دون اتصال تلقائي. تختفي الإعلانات عند الاتصال بعقدة موثّقة من الاشتراك ما دامت الباقة سارية. تعود سياسة الإعلانات العادية عند تغيير مقدم الخدمة أو قطع الاتصال أو انتهاء الاشتراك. لا يتأثر Pro الدائم ويمكن إلغاء التفويض في أي وقت.

[**LitsailPartner.zip ↓**](https://github.com/capblockinfo/Litsail/raw/refs/heads/main/LitsailPartner.zip) · [gfan.io](https://gfan.io/LitsailPartner.zip) · [الدليل](https://gfan.io/xboard.html?lang=ar) · [XBoard (EN / 中文)](XBoard.md)

لا يلزم تسجيل النطاق. يجب أن تشترك اللوحة وواجهة API والاشتراك في مضيف HTTPS والمنفذ نفسيهما دون إعادة توجيه. يلزم Litsail بإصدار 1.1.10 لنظام iOS أو 1.0.21 لنظام Android أو أحدث. لا تشارك الروابط الخاصة أو الرموز.


**[تواصل معنا](mailto:info@gfan.io?subject=Litsail%20Subscription%20Partnership)**　يمكن لمزوّدي الاشتراك إرسال رابط الموقع وصيغة التصدير والأجهزة المستهدفة ومثال خالٍ من بيانات الدخول لمناقشة التكامل.

**[ادعم Litsail](mailto:info@gfan.io?subject=Litsail%20Sponsorship)**　نرحب بالدعم المالي وأجهزة الاختبار والمساعدة في الترجمة والتوثيق. أكّد التفاصيل عبر البريد الإلكتروني قبل إرسال الأموال.

[info@gfan.io](mailto:info@gfan.io)

## ‏المساعدة

[الإبلاغ عن مشكلة](https://github.com/capblockinfo/Litsail/issues/new) · اذكر الجهاز والنظام وإصدار التطبيق والخطأ. لا تنشر الروابط الخاصة أو رموز QR أو الرموز السرية أو كلمات المرور أو السجلات الأصلية. يقتصر هذا المستودع على وثائق المنتج.

[سياسة الخصوصية (EN)](https://gfan.io/privacy-policy-en.html) · [شروط الخدمة (EN)](https://gfan.io/service-terms-en.html) · [gfan.io](https://gfan.io/?lang=ar)
