مشروع Dorms Android Native - API 35

هذا المشروع بديل حديث للمشروع القديم React Native.

المواصفات:
- applicationId: com.dorms
- versionCode: 6
- versionName: 1.0.5
- targetSdk: 35
- compileSdk: 35
- minSdk: 23
- يفتح https://dorms.ps داخل WebView
- شاشة بداية بنفس لوجو المشروع القديم
- دعم اختيار الصور داخل WebView
- دعم التحميلات
- دعم روابط tel/mail/whatsapp
- شاشة لا يوجد إنترنت
- Progress bar

طريقة إنشاء ملف AAB/APK بدون Android Studio:
1) أنشئ repository جديد على GitHub.
2) ارفع محتويات هذا المجلد كما هي.
3) افتح تبويب Actions.
4) شغل workflow باسم: Build Android AAB and APK.
5) بعد انتهاء البناء ستجد Artifacts:
   - dorms-release-aab وفي داخله app-release.aab
   - dorms-release-apk وفي داخله app-release.apk

مهم جداً:
- Google Play غالباً يحتاج AAB وليس APK.
- إذا التطبيق مرفوع سابقاً، يجب أن يكون الملف الجديد موقع بنفس المفتاح القديم.
- أنا وضعت نفس debug.keystore الموجود في مشروعك القديم لأن مشروعك القديم كان يستخدمه لتوقيع release.
- إذا رفض Google Play التوقيع، ستحتاج طلب Reset upload key من Play Console.

لم أستطع بناء AAB داخل هذه البيئة لأنها لا تحتوي Android SDK ولا إنترنت لتنزيل Gradle.
