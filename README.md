# تحديثات وإصدارات تطبيق Windows — Syria 360

هذا المستودع العام مخصص لملفات إصدارات Windows وبيانات التحديث. سورس التطبيق في المستودع الخاص [exe](https://github.com/nagemtar-FarawlaShop/exe). الخريطة المشتركة وتعليمات الوكلاء في [PROJECT_MAP_AR.md](PROJECT_MAP_AR.md) و[AGENTS.md](AGENTS.md) و[AI_AGENT_PROMPT_AR.md](AI_AGENT_PROMPT_AR.md).

Syria 360 منتج واحد له عميل Android في `apk` وعميل Windows في `exe`. نفّذ كل ميزة جديدة في مصدري التطبيقين؛ هذا المستودع مخصص لنشر إصدار Windows وبيانات توزيعه، ولا يحتوي منطق ميزات التطبيق.

## الإصدار v0.1.0

النسخة الأولية لإدارة المخزون. اختر `win-x64` لأجهزة Intel وAMD، أو `win-arm64` لأجهزة Windows بمعالج ARM.

### حزم ZIP — الخيار الموصى به للتنزيل من Android

قد يحفظ Android ملف EXE المباشر بامتداد `.bin`. نزّل ZIP المطابق لمعمارية جهاز Windows، ثم فكّه على الكمبيوتر لتحصل على EXE بالاسم والامتداد الصحيحين.

- [ZIP x64](https://github.com/nagemtar-FarawlaShop/exe-update/releases/download/v0.1.0/Syria360-Windows-v0.1.0-win-x64.zip)
- [ZIP ARM64](https://github.com/nagemtar-FarawlaShop/exe-update/releases/download/v0.1.0/Syria360-Windows-v0.1.0-win-arm64.zip)

### ملفات EXE للتنزيل المباشر

- [EXE x64](https://github.com/nagemtar-FarawlaShop/exe-update/releases/download/v0.1.0/Syria360-Windows-v0.1.0-win-x64.exe)
- [EXE ARM64](https://github.com/nagemtar-FarawlaShop/exe-update/releases/download/v0.1.0/Syria360-Windows-v0.1.0-win-arm64.exe)

- [release.json](https://github.com/nagemtar-FarawlaShop/exe-update/releases/download/v0.1.0/release.json)
- [SHA256SUMS.txt](https://github.com/nagemtar-FarawlaShop/exe-update/releases/download/v0.1.0/SHA256SUMS.txt)

## حالة OTA

الإصدار المنشور `v0.1.0` تنزيل يدوي؛ بيانه يحدد `downloadMode: manual` و`inAppUpdatesEnabled: false` لأن ملفه التنفيذي لا يحتوي فاحصًا. أُضيف في سورس `exe` زر فحص التحديث مع موافقة المستخدم والتحقق من المعمارية والحجم وSHA-256 ومساعد تبديل الملف.

عند تشغيل `publish-windows-ota.yml` في `exe` بنجاح، يرفع workflow EXE وZIP لكل من `win-x64` و`win-arm64` إلى GitHub Release، ثم يحدّث `release.json` و`channels/preview.json` أو `channels/production.json` في هذا الفرع. يحتاج `exe` إلى `EXE_UPDATE_TOKEN` بصلاحية `Contents: write` على هذا المستودع. أنشئ بيئة GitHub `production` في `exe` وحدد مراجعين مطلوبين؛ workflow يطلب هذه البيئة لقناة الإنتاج قبل نشر الأصول والبيان.

أول إصدار يحوي الفاحص يجب تنزيله يدويًا وتثبيته مرة واحدة لأن `v0.1.0` لا يستطيع اكتساب الفاحص من نفسه. لم يُشغّل workflow الجديد ولم تُختبر الواجهة أو عملية الاستبدال على Windows فعليًا؛ لا تصف OTA بأنه منشور أو مختبر قبل ذلك. SHA-256 يكشف تلف التنزيل لكنه ليس توقيعًا مستقلًا للناشر. لا ترفع سورس التطبيق أو أسرارًا هنا.

تحديث Android منفصل: `apk-update` يوجّه نشر JavaScript إلى Expo EAS في المستودع الخاص `apk`؛ ملف Windows EXE لا يعمل على Android.
