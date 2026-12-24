# AI EXECUTIVE PRO — مساعد تنفيذي متعدد الوكلاء

مشروع حقيقي (ليس عرضاً تجريبياً): خادم Node/Express + قاعدة بيانات + واجهة React/TypeScript عربية + تطبيق أندرويد.
هذا الملف يشرح ما يعمل فعلاً، وما يحتاج خطوة لتفعيله.

## الحالة الحقيقية (24 ديسمبر 2026)

يعمل ومُختبَر:
- تسجيل حساب ودخول بجلسات (scrypt لكلمات المرور، توكنات مخزّنة كـ hash).
- محادثات محفوظة في قاعدة البيانات، وسجل عمليات (audit log).
- محرك مهام: تحليل الطلب → خطة خطوات → تنفيذ → ملفات نهائية → تقرير.
- ملفات ناتجة حقيقية: مشروع ZIP (HTML/CSS/JS) ومستندات DOCX وXLSX، وتنزيلها.
- ربط Gemini (أو أي API متوافق مع OpenAI) بمفتاح يضيفه المستخدم، مع تحقق فعلي من المفتاح قبل حفظه، وتشفير AES-256-GCM.
- 13 اختباراً آلياً (`npm test`) كلها ناجحة.

يعمل بدون مفتاح (بشكل صريح ومحدود): الأوامر التنفيذية (موقع/مستند/جدول) تنتج ملفات حقيقية، لكن نص الذكاء الاصطناعي لا يُولَّد، والتطبيق يقول ذلك بوضوح بدل تلفيق ردود.

منشور ويعمل:
- الخادم والواجهة على Render: https://ai-executive-pro.onrender.com (قاعدة بيانات Postgres مستضافة).
- تطبيق أندرويد 1.0.2 على GitHub Releases، بيفتح على شاشة الدخول مباشرة.
- المصدر على GitHub: https://github.com/zecom8783-coder/ai-executive-pro

لم يُنجَز بعد:
- إنشاء PDF بالعربية (DOCX وXLSX يعملان).
- الوكلاء الثمانية معرّفون ويُختارون بالأوامر، لكن التخطيط متعدد الوكلاء المتوازي ما زال بسيطاً (خطوات متتابعة).
- شاشة تنبيهات/مواعيد.

## التشغيل

```bash
cd server
npm install
SECRET_KEY="غيّر-هذا-السر" PORT=8080 npm start
```
- الواجهة تُخدم من نفس الخادم إذا كان `web/dist` موجوداً.
- قاعدة البيانات: SQLite افتراضياً (`data/aiep.db`). للإنتاج استخدم Postgres:
  `DATABASE_URL=postgres://user:pass@host/db npm start`
  (مهم: لا تعتمد على قرص الخادم، خدمة Render المجانية تُفقد القرص عند إعادة التشغيل.)
- مفتاح النموذج: يُدخل من داخل التطبيق (الإعدادات ← مفتاح النموذج)، ولا يُوضع في الكود أو الـ APK.

### متغيرات البيئة
| المتغير | الوظيفة |
|---|---|
| `PORT` | منفذ الخادم (افتراضي 8080) |
| `SECRET_KEY` | مفتاح تشفير مفاتيح النماذج — **غيّره في الإنتاج** |
| `DATABASE_URL` | رابط Postgres؛ إن غاب يُستخدم SQLite |
| `SQLITE_PATH`, `DATA_DIR` | مسارات محلية |
| `GEMINI_MODEL`, `OPENAI_MODEL`, `OPENAI_BASE_URL` | اختيار النموذج |

## بناء الواجهة
```bash
cd web && npm install && npm run build   # الناتج في web/dist ويخدمه الخادم
```

## الاختبارات
```bash
cd server && npm test
```
تغطي: الصحة، التسجيل، رفض التكرار وكلمة المرور الضعيفة، الدخول، الحماية بالتوكن، رفض مفتاح غير صالح، محادثة تُنشئ مهمة، خطوات تُنفَّذ، تنزيل الملف الناتج، لوحة التحكم.

## واجهة الـ API (مختصر)
- `POST /api/auth/register` `{email,password,name}` → `{token,user}`
- `POST /api/auth/login` `{email,password}` → `{token,user}`
- `GET /api/me` · `PATCH /api/me`
- `PUT /api/me/key` `{provider,apiKey}` · `DELETE /api/me/key`
- `GET/POST /api/conversations` · `GET /api/conversations/:id` · `POST /api/conversations/:id/messages`
- `GET/POST /api/tasks` · `GET /api/tasks/:id`
- `GET /api/artifacts/:id/download?token=…`
- `GET /api/dashboard` · `GET /api/audit` · `GET /health`

## تطبيق أندرويد
```bash
cd android
ANDROID_JAR=<path>/android.jar ./build.sh 1.0.2 3 https://ai-executive-pro.onrender.com
```
- `build.sh` يبني ويوقّع APK بدون Gradle (aapt2 + javac + d8 + apksigner).
- أول تشغيل بيفتح على العنوان المدمج في البناء (`ServerConfig.resolve`)؛ شاشة العنوان تظهر فقط لو فشل التحميل أو من داخل التطبيق.
- اختبار منطق العنوان: `javac -d /tmp/unit src/com/zeko/aiexecutivepro/ServerConfig.java test/ServerConfigTest.java && java -cp /tmp/unit ServerConfigTest`

## ملاحظات Render
- الخطة المجانية تُنيم الخدمة بعد ~15 دقيقة خمول؛ أول طلب بعدها يأخذ وقتاً. هذا سلوك الاستضافة لا خلل في التطبيق.
- القرص غير دائم: استخدم Postgres خارجي (`DATABASE_URL`) وإلا تُفقد البيانات عند إعادة التشغيل.

## الأمان
- كلمات المرور scrypt، توكنات الجلسة hash، مفاتيح النماذج مشفّرة، رؤوس حماية أساسية، حد لمحاولات الدخول.
- كل عملية تُسجَّل في `audit_log`.
