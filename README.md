# JARVIS — تطبيق أندرويد (مشروع جاهز للرفع على GitHub)

مشروع أندرويد كامل (Java) بواجهة JARVIS / Iron Man HUD، مع مساعد صوتي وأوامر أوفلاين
وتعرّف على الوجه وشبكة عصبية مكتوبة بالكامل داخل التطبيق.

الريبو ده جاهز يبني APK أوتوماتيك على GitHub Actions من غير أي تعديل.

---

## 1) محتويات الريبو

```
.github/workflows/build.yml   ← الـ workflow (Build APK) جاهز زي ما هو
project.zip                   ← المشروع كامل (محتوياته في جذر الـ zip)
README.md                     ← الملف ده
.gitignore
```

> **مهم:** `project.zip` محتوياته مباشرة في الجذر (يعني `app/`, `build.gradle`,
> `settings.gradle`, `gradlew` ...). عشان كده الأمر `unzip -o project.zip -d proj`
> بيطلّع المشروع في `proj/` وبعدها `gradle assembleDebug` بيشتغل من جوه `proj`.

---

## 2) خطوات الرفع على GitHub

### الطريقة الأولى: من الموقع (بدون أوامر)

1. اعمل ريبو جديد على GitHub (Public أو Private — الاتنين شغالين).
2. اضغط **Add file → Upload files**.
3. اسحب الملفات دي من فولدر الريبو:
   - `.github/workflows/build.yml` (لازم تحافظ على نفس المسار — لو الموقع مش بيقبل
     الفولدرات المخفية، استخدم الطريقة الثانية بالأوامر)
   - `project.zip`
   - `README.md`
   - `.gitignore`
4. اضغط **Commit changes**.

### الطريقة الثانية: من الطرفية (الأضمن)

```bash
cd repo
git init
git add .
git commit -m "JARVIS Android project"
git branch -M main
git remote add origin https://github.com/<USERNAME>/<REPO>.git
git push -u origin main
```

---

## 3) الـ Workflow بيعمل إيه

الملف `.github/workflows/build.yml` بيشتغل تلقائيًا مع كل `push` (وكمان يدوي من
تبويب **Actions → Build APK → Run workflow**):

1. `actions/checkout@v4` — يسحب الريبو.
2. `actions/setup-java@v4` — يثبّت **Java 17 (Temurin)**.
3. `gradle/actions/setup-gradle@v3` — يثبّت **Gradle 8.7**.
4. `unzip -o project.zip -d proj` — يفك المشروع في مجلد `proj`.
5. `gradle assembleDebug --no-daemon` — يبني الـ APK.
6. `gh release create "v<رقم التشغيل>" ...` — ينشر الـ APK في **Releases**.

### فين الـ APK؟

- في تبويب **Releases** في الريبو: `v1`, `v2`, ... ومعه ملف `app-debug.apk`.
- وكمان كـ Artifact جوه صفحة الـ Actions run.

> ملاحظة: الـ workflow محتاج صلاحية `contents: write` — وهي موجودة بالفعل في الملف.
> لو الريبو في Organization ويمنع الـ workflow من إنشاء Releases، فعّل
> **Settings → Actions → General → Workflow permissions → Read and write permissions**.

---

## 4) البناء محليًا (اختياري)

المتطلبات: **JDK 17** + **Android SDK (compileSdk 35)**.

```bash
unzip -o project.zip -d proj
cd proj
gradle assembleDebug --no-daemon
# أو باستخدام الـ wrapper:
./gradlew assembleDebug
```

النتيجة:

```
proj/app/build/outputs/apk/debug/app-debug.apk
```

أو افتح مجلد `proj` في **Android Studio** واضغط **Build → Build APK(s)**.

---

## 5) الشاشات والوظائف

| الشاشة | الوظيفة |
|---|---|
| `MainActivity` | شاشة HUD الرئيسية: Arc Reactor متحرك، ساعة، أزرار (ابدأ محادثة / البحث في الويب / اختيار ملف / المساعد الكامل / الإعدادات)، ولوحة STATUS |
| `AssistantActivity` | المساعد الكامل: إدخال صوتي (SpeechRecognizer) أو نصي، ردود بصوت JARVIS (TTS pitch 0.78)، أوامر أوفلاين، تعليم أوامر جديدة، تعرّف على الوجه |
| `ChatActivity` | محادثة مع JARVIS عبر أي خدمة متوافقة مع OpenAI (`/chat/completions`) + رد محلي بدون مفتاح |
| `SettingsActivity` | مفتاح API، Base URL، اسم الموديل، تشغيل/إيقاف النطق الصوتي |
| `FaceEnrollActivity` | تسجيل الوجه (3 عينات) |
| `FaceLockActivity` | قفل/تحقق بالوجه |

### الأوامر المدعومة (أوفلاين)

**عربي:** ارفع الصوت • اخفض الصوت • اكتم الصوت • شغّل الكشاف • اقفل الكشاف •
افتح الكاميرا • افتح واتساب • ابحث عن … • وريني الملفات • سجّل وجهي •
تحقق من وجهي • تعلّم • مساعدة

**إنجليزي:** volume up • volume down • mute • torch on • torch off • open camera •
open whatsapp • search for … • open files • enroll my face • verify my face • help

### تعليم أمر جديد

اكتب: `تعلّم: العبارة = الأمر`
مثال: `تعلّم: نور عليا = ارفع الصوت`

---

## 6) الذكاء الاصطناعي

- **بدون مفتاح API:** التطبيق يشتغل محليًا بردود جاهزة (بدون إنترنت).
- **مع مفتاح API متوافق مع OpenAI:** يرسل المحادثة إلى `{Base URL}/chat/completions`
  (الافتراضي `https://api.openai.com/v1`، الموديل `gpt-4o-mini`).
- **الشبكة العصبية:** `NeuralNetwork.java` — MLP كامل (ReLU + Softmax + Backprop + Adam)
  بدون أي مكتبات خارجية، ومصنّف النوايا `IntentClassifier.java` (256 → 32 → 15).

---

## 7) الأذونات

`INTERNET` • `ACCESS_NETWORK_STATE` • `CAMERA` • `RECORD_AUDIO` •
`READ_MEDIA_IMAGES/VIDEO/AUDIO` • `READ_EXTERNAL_STORAGE` (حتى Android 12) •
`MANAGE_EXTERNAL_STORAGE` • `ACCESS_FINE_LOCATION` • `BLUETOOTH_CONNECT` •
`POST_NOTIFICATIONS` • `QUERY_ALL_PACKAGES`

كلها تُطلب من المستخدم عند أول استخدام.

---

## 8) ملاحظات تقنية

- `compileSdk 35` / `targetSdk 35` / `minSdk 26`
- AGP **8.6.1** + Gradle **8.7** + Java **17**
- مفيش أي اعتماديات خارجية (لا AndroidX ولا مكتبات) — كله Android SDK + Java قياسي،
  فمفيش أي مشاكل تحميل مكتبات أثناء البناء.
- الأيقونة: adaptive icon (`mipmap-anydpi-v26` + كل الكثافات mdpi → xxxhdpi).
