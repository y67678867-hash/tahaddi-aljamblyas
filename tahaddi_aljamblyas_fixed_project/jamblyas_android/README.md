# تحدي الجمبلياص — Android Studio project

This is an Android Studio source project that packages the current HTML game inside an Android WebView. It is source code, **not a built or tested APK**.

## Build
1. Open this folder in Android Studio (recent stable version).
2. Allow Gradle sync and install Android SDK Platform 35 if prompted.
3. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Android Studio will report the APK output path.

## Current scope
- App label: تحدي الجمبلياص
- Minimum Android: API 23
- Updated game UI is bundled at `app/src/main/assets/index.html`.
- Question-photo placeholder was removed because the current question bank has no verified question-specific image assets; no empty image frame is shown.
- The home football artwork remains an online photo and therefore requires internet access.
- Internet permission is enabled for the current remote photo URL.

## Known limitations inherited from the supplied HTML
- The question bank currently contains 35 football questions.
- Some selected topics have fewer questions than the user's chosen match length.
- Ambiguous answers are not yet routed to manual review.
- Special rounds and the upcoming sections are not implemented.

The APK has not been built or device-tested in this environment. This environment has no Android SDK, Gradle installation, or network access to download them.


## إضافات نسخة ديسمبر 2026
- شاشة بداية رئيسية مع دخول لساحة كرة القدم.
- تحدي سريع بإعدادات جاهزة.
- أنظمة كلاسيك وأسئلة ذهبية وسلسلة إجابات.
- تمديد الوقت مرة واحدة لكل لاعب في الماتش.
- إحصائيات محلية وإنجازات محفوظة على الجهاز.
