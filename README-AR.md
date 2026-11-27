# تحويل أطلس جنوب سيناء إلى تطبيق أندرويد (APK)

## المطلوب على جهازك (مرة واحدة)
1. Node.js (نسخة LTS) من nodejs.org
2. Android Studio من developer.android.com/studio (بيثبّت Android SDK معاه)
3. اتصال بالإنترنت وقت البناء

## الخطوات
افتح الـ Terminal داخل مجلد المشروع ده ونفّذ:

    npm install
    npx cap add android
    npx cap sync android
    npx cap open android

هيفتح Android Studio. استنى لحد ما يخلّص Gradle Sync، ثم:

**لتجربة سريعة (Debug APK):**
Build ← Build Bundle(s) / APK(s) ← Build APK(s)
الملف بيطلع في:
`android/app/build/outputs/apk/debug/app-debug.apk`

**للنشر على Google Play أو للتوزيع النهائي (Release):**
Build ← Generate Signed Bundle / APK ← اختار APK (أو AAB للمتجر) ← أنشئ Keystore واحفظه في مكان آمن (لو ضاع مش هتقدر تحدّث التطبيق).

## أذونات الموقع (لزر «موقعي الحالي»)
افتح `android/app/src/main/AndroidManifest.xml` وأضف قبل وسم `<application>`:

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

## الأيقونة واسم التطبيق
- الاسم: غيّره من `capacitor.config.json` (appName) ثم نفّذ `npx cap sync android`.
- الأيقونة: في Android Studio كليك يمين على `res` ← New ← Image Asset.

## تحديث التطبيق بعد أي تعديل على الأطلس
استبدل `www/index.html` بالنسخة الجديدة ثم:

    npx cap sync android

وابنِ الـ APK من جديد.

## ملاحظات مهمة
- التطبيق محتاج إنترنت: الأطلس بيحمّل Leaflet والخطوط وبلاطات الخريطة من الإنترنت.
- أزرار التصدير (CSV وصورة JPG/PNG) ممكن ما تشتغلش جوه التطبيق لأن WebView بتمنع التنزيل المباشر. جرّبوها، ولو ما اشتغلتش نضيف لها إضافة Filesystem/Share من Capacitor.
- لو هتنشروه على Google Play، راجعوا تراخيص البيانات وشعارات الجامعة.
