# PulseEQ — تطبيق إكواليزر ومُعالج صوت شامل لنظام Android

مشروع Android كامل مبني بـ **Kotlin + Jetpack Compose + Material 3** للعمل كمعادل ترددات ومؤثرات صوتية على مستوى النظام بالكامل (Global Output Mix).

## المزايا المنفذة
- **معالج صوت مزدوج الطبقات (`EffectChain`)**:
  - على **Android 9+ (API 28+)**: يستخدم `DynamicsProcessing` بـ **10 نطاقات تردد** (`31Hz .. 16kHz`) مع **Limiter** مدمج لمنع تشويش وتكسير الصوت عند رفع التريبل والبيس.
  - **توافق تلقائي**: يتراجع تلقائياً إلى `Equalizer` القياسي بالاستيفاء اللوغاريتمي للترددات إذا لم يدعم الجهاز `DynamicsProcessing`.
- **تحكم مخصص بالبيس والتريبل**:
  - منزلق `Sub & Low Bass` + `Bass Boost`.
  - منزلق `Crisp Treble` + مفتاح `Limiter` لحماية الترددات العالية من التشويش.
- **صدى الصوت (`Reverb / Echo`)**:
  - يحاول أولاً تشغيل `EnvironmentalReverb` (بأوضاع: غرفة، مسرح، قاعة، استاد، قبة ضخمة مع تحكم بنسبة الصدى).
  - يتراجع إلى `PresetReverb` عند عدم توفر `EnvironmentalReverb`.
- **محيطية 3D وتضخيم الصوت**: `Virtualizer` و `LoudnessEnhancer`.
- **استمرارية على مستوى النظام (`EqualizerForegroundService`)**:
  - يربط المعالج بالمخرج العام `audioSession = 0`.
  - يراقب تشغيل الصوت عبر `AudioPlaybackCallback` لإعادة تفعيل المؤثرات إذا أوقفها تعريف الصوت عند السكون.
  - يستقبل `OPEN_AUDIO_EFFECT_CONTROL_SESSION` لدعم جلسات التطبيقات كخيار احتياطي إذا حظر الهاتف `Session 0`.
- **صوت اختباري مدمج (`TestAudioPlayer`)**: مولّد صوت استيريو عبر `AudioTrack` لتجربة البيس والتريبل والصدى فوراً داخل التطبيق.

## متطلبات وطرق بناء ملف الـ APK

### الطريقة 1: GitHub Actions (بدون تثبيت أي أدوات على جهازك)
المشروع يحتوي على ملف `.github/workflows/build-apk.yml` جاهز:
1. ارفع محتويات مجلد `EqualizerApp` إلى مستودع GitHub.
2. افتح تبويب **Actions** وشغّل Workflow باسم **Build PulseEQ APK**.
3. بعد الانتهاء (حوالي دقيقتين) حمّل ملف `app-debug.apk` من قسم **Artifacts**.

### الطريقة 2: Android Studio (على الكمبيوتر)
1. ثبّت **Android Studio** (مع **JDK 17** و **Android SDK Platform 35**).
2. افتح المجلد `EqualizerApp` وانتظر مزامنة Gradle.
3. من القائمة: `Build -> Build Bundle(s) / APK(s) -> Build APK(s)`.

### الطريقة 3: سطر الأوامر (Gradle CLI)
تأكد من توفر:
- **JDK 17** (`JAVA_HOME`)
- **Android SDK** (`ANDROID_HOME` مع `platforms;android-35` و `build-tools;35.0.0`)
- **Gradle 8.9**

ثم نفّذ داخل مجلد `EqualizerApp`:
```bash
gradle testDebugUnitTest assembleDebug
```
وسيظهر ملف APK الناتج في:
`app/build/outputs/apk/debug/app-debug.apk`
