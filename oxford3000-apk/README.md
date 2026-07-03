# أكسفورد 3000 - مغامرة الكلمات (APK عبر GitHub Actions)

هذا المجلد جاهز لرفعه على GitHub ليقوم بتحويل صفحة `index.html` إلى تطبيق أندرويد (APK) تلقائيًا باستخدام **Cordova** و**GitHub Actions** — دون الحاجة لتثبيت أي أدوات على جهازك.

## هيكل المشروع
```
oxford3000-apk/
├── config.xml                  ← إعدادات التطبيق (الاسم، الحزمة، الأذونات)
├── package.json
├── www/
│   └── index.html               ← لعبتك (تم نسخها كما هي)
└── .github/workflows/build.yml  ← يبني APK تلقائيًا عند كل رفع (push)
```

## خطوات الاستخدام

### 1. أنشئ مستودع (Repository) جديد على GitHub
- اسمه مثلاً `oxford3000-apk`
- اجعله عام (Public) أو خاص (Private) — كلاهما يعمل مع GitHub Actions مجانًا.

### 2. ارفع محتويات هذا المجلد
```bash
cd oxford3000-apk
git init
git add .
git commit -m "إعداد مشروع APK"
git branch -M main
git remote add origin https://github.com/USERNAME/oxford3000-apk.git
git push -u origin main
```

### 3. انتظر البناء التلقائي
بمجرد الرفع (push)، سيبدأ GitHub تلقائيًا بتشغيل ملف `.github/workflows/build.yml` الذي:
1. يثبّت Java وNode.js وAndroid SDK.
2. يثبّت Cordova ويضيف منصة أندرويد.
3. يبني ملف APK (نسخة debug جاهزة للتجربة والتثبيت).

### 4. تحميل ملف APK
- اذهب إلى تبويب **Actions** في المستودع على GitHub.
- افتح آخر عملية تشغيل (workflow run) الناجحة (علامة ✅ خضراء).
- في الأسفل ستجد قسم **Artifacts** واسمه `oxford3000-apk` — حمّله، وستجد بداخله ملف الـ APK.

> ملاحظة: هذا الـ APK هو نسخة **debug** (للتجربة). يمكنك تثبيته مباشرة على جهاز أندرويد بعد السماح بـ"التثبيت من مصادر غير معروفة". إذا أردت نشره على متجر Google Play لاحقًا، تحتاج لبناء نسخة **release** موقّعة (signed) — أخبرني وسأجهز لك ذلك أيضًا.

## تعديل معلومات التطبيق
- **الاسم**: عدّل `<name>` داخل `config.xml`.
- **معرّف الحزمة (Package ID)**: عدّل `id="com.oxford3000.wordadventure"` في أول سطر بـ `config.xml`.
- **أيقونة التطبيق**: أضف صورًا داخل مجلد `res/icon/` واربطها في `config.xml` (اطلب مني إن أردت أن أجهزها تلقائيًا).

## تشغيله محليًا (اختياري، إن كان لديك أدوات أندرويد مثبتة)
```bash
npm install -g cordova
cordova platform add android
cordova build android
```
