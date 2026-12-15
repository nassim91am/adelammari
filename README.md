# معدلاتي (Maadalati)

تطبيق أندرويد لحساب معدلات التلاميذ: Kotlin + Jetpack Compose + Material 3 + MVVM + Room، يعمل دون إنترنت، واجهة عربية RTL.

## الفتح والتشغيل
1. ثبّت Android Studio (إصدار Ladybug 2024.2 أو أحدث) مع JDK 17.
2. `File > Open` ثم اختر مجلد `Maadalati` وانتظر انتهاء Gradle Sync (يحتاج إنترنت أول مرة فقط لتنزيل المكتبات).
3. اختر محاكيا أو هاتفا ثم اضغط Run.

## بناء الـ APK
- من Android Studio: `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
- من سطر الأوامر: نفّذ مرة واحدة `gradle wrapper --gradle-version 8.9` (لتوليد ملف gradlew)، ثم:
  `./gradlew assembleDebug`
  الملف الناتج: `app/build/outputs/apk/debug/app-debug.apk` (قابل للتثبيت مباشرة على الهاتف).
- نسخة موقّعة للنشر: `Build > Generate Signed Bundle / APK` ثم اختر APK.

## خط Cairo
ضع الملفين `cairo_regular.ttf` و`cairo_bold.ttf` (من fonts.google.com/specimen/Cairo) داخل `app/src/main/res/font/`
(أنشئ المجلد إن لم يوجد). يلتقطهما التطبيق تلقائيا. بدونهما يعمل التطبيق بخط النظام.

## الاختبارات
`./gradlew testDebugUnitTest` أو من Android Studio: كليك يمين على `app/src/test` ثم `Run Tests`.
تغطي: دالة الحساب، دالة الاقتراحات (منها: 12 و11 وفارغ مع هدف 14 تعطي 16.5، وهدف مستحيل، وهدف محقق مسبقا،
وثلاث خانات فارغة مع هدف 14 تعطي 14/14/14 أولا)، تنسيق الأرقام، وتطبيع النص العربي للبحث.

## ملاحظات
- لا يوجد أي تصدير (Excel أو CSV أو PDF) بحسب الطلب.
- النسخ الاحتياطي والاستعادة (ملف JSON) من شاشة الإعدادات.
