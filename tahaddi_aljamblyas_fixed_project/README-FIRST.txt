تحدي الجمبلياص - نسخة مشروع مرتبة للبناء على GitHub

مهم: هذا ملف مشروع Android ومصدر اللعبة، وليس APK جاهزًا.

محتويات الحزمة:
- .github/workflows/build-apk.yml: ملف GitHub Actions الصحيح في جذر المستودع.
- jamblyas_android/: مشروع Android الذي يحتوي على التطبيق وملف اللعبة.

طريقة الاستخدام:
1) ارفع محتويات هذه الحزمة إلى جذر مستودع GitHub، بحيث يظهر .github بجانب jamblyas_android مباشرة.
2) افتح Actions ثم Build Android APK ثم Run workflow.
3) بعد نجاح التشغيل، نزّل Artifact باسم tahaddi-aljamblyas-apk.
4) فك ضغط ملف Artifact لتحصل على app-debug.apk.

مراجعة الملفات:
- ملف اللعبة داخل Android مطابق بايتًا ببايت لملف HTML الأصلي.
- AndroidManifest يحتوي على Activity رئيسية قابلة للتشغيل وإذن الإنترنت.
- إعدادات Gradle: Android Gradle Plugin 8.7.3، Kotlin 2.0.21، compileSdk 35، minSdk 23.
- Workflow لا يستدعي android-actions/setup-android@v3، ويستخدم gradle/actions/setup-gradle@v5.
- مسار البناء والـArtifact مضبوطين على وجود المشروع داخل jamblyas_android.

ملاحظة: لم يتم إنتاج APK أو اختباره على هاتف في هذه البيئة؛ يلزم تشغيل GitHub Actions لإنتاجه.
