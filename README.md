# أنو — متجر أنو (standalone store)

هذا المستودع فيه موقع أنو ومتجر أنو وقائمة التطبيقات اللي المتجر بيقراها.

## اللي في المستودع
- `catalog.json` — قائمة المتجر الحقيقية اللي التطبيق بيحمّلها وقت التشغيل.
- `store.html` — صفحة متجر أنو على الموقع.
- `index.html` — صفحة أنو (اللانشر).
- Releases — ملفات التثبيت.

## المصدر الكامل
سورس متجر أنو كامل في أصل الإصدار:
https://github.com/Ahmouuuy/anoo/releases/download/store-1.1.0/anoo-store-source-1.1.0.zip
sha256: 05fb6455056a6c70bf6b8ed66abbc583c488bd9b0af09f70e55f6dffc38489ff (62,872 بايت، 54 ملف)
فيه `src/` و`res/` و`assets/` و`AndroidManifest.xml` و`build.sh`.

## البناء
محتاج JDK 17 وAndroid SDK (build-tools 36.0.0، platform android-36). مفيش Gradle.
```
unzip anoo-store-source-1.1.0.zip -d store-app
cd store-app && ./build.sh
# الناتج: build/anoo-store-1.1.0.apk
```
التوقيع بمفتاح أنو: `~/keys/anoo-launcher.jks`، وكلمة السر في `~/keys/ks-pass.txt`. نفس المفتاح لكل الإصدارات، وإلا التحديث مش هيثبت فوق القديم.

## هوية التطبيق
- package: `com.anoo.store` (منفصل عن اللانشر `com.anoo.launcher`، الاتنين بيتثبتوا مع بعض)
- versionName 1.1.0 / versionCode 2 / minSdk 26 / targetSdk 36

## النشر
1. ابنِ الـAPK، وتأكد من التوقيع: `apksigner verify --print-certs`.
2. اعمل Release جديد بوسم `store-x.y.z` وارفع الـAPK، وسمّي الملف `anoo-store-x.y.z.apk`.
3. نزّل الملف تاني من لينك الإصدار واتأكد إن الـsha256 زي اللي عندك.
4. حدّث لينك التحميل في `store.html`.
5. لو نسخة المتجر نفسها اتغيرت في `catalog.json` (لو أضفناها كتطبيق)، حدّث `versionCode` و`sizeBytes` و`sha256` و`apk`.

## قائمة المتجر (catalog.json)
كل تطبيق مستضاف عندنا محتاج: `id`, `name`, `summary`, `package`, `source: hosted`, `versionCode`, `versionName`, `sizeBytes`, `sha256`, `apk`.
التطبيقات اللي من المصدر الرسمي: `source: official` مع `officialUrl`.
المتجر بيرفض أي ملف مش مطابق للـsha256. لما تعيد بناء أي تطبيق، حدّث القائمة في نفس الخطوة وإلا النسخة عند الناس تفضل قديمة.

## كلمة السر
بتتعمل على التليفون أول مرة يفتح «إضافة»، ومفيش كلمة سر في الكود ولا في القائمة. بيتحفظ هاش PBKDF2 بـsalt بس، على الجهاز.
قفل داخل التطبيق مش قفل سيرفر: اللي يمسح بيانات التطبيق أو يبني نسخة معدّلة بيعديه. القفل الحقيقي على القائمة هو حساب جيت هاب بتاع صاحب المشروع.

## ملاحظات مفتوحة
- زرار التحميل في `store.html` لسه على `store-1.0.0`؛ محتاج يتحدّث لـ`store-1.1.0`.
- لسه مفيش `sitemap.xml` ولا `robots.txt` ولا بيانات منظمة في صفحة المتجر، ولا لينك من `index.html`.
