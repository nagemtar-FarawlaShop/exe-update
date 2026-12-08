# تحديثات وإصدارات تطبيق Windows — Syria 360

هذا المستودع العام مخصص لملفات إصدارات Windows وبيانات التحديث. سورس التطبيق في المستودع الخاص [exe](https://github.com/nagemtar-FarawlaShop/exe). الخريطة المشتركة وتعليمات الوكلاء في [PROJECT_MAP_AR.md](PROJECT_MAP_AR.md) و[AGENTS.md](AGENTS.md) و[AI_AGENT_PROMPT_AR.md](AI_AGENT_PROMPT_AR.md).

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

هذا هو مستودع إصدارات وتحديث Windows المقصود، لكن `v0.1.0` تنزيل يدوي فقط. `release.json` يحدد `downloadMode: manual` و`inAppUpdatesEnabled: false`. فاحص التحديث داخل تطبيق Windows، وطلب الموافقة قبل التنزيل والتثبيت، والتحقق الآمن من الحزمة لم تُنفذ بعد.

لا تذكر أن التطبيق يحدّث نفسه من هذا المستودع حتى يُنفذ المسار ويُختبر فعليًا على Windows. لا ترفع سورس التطبيق أو أسرارًا هنا. تحديث Android منفصل: Expo EAS عبر المستودع الخاص `apk`.
