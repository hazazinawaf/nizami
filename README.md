# نظامي

نظام شخصي يتابع: المويه، الصحة، حالتك اليومية، رسائلك، وفلوسك. كل رسالة بنك توصل، يسألك: «وش شريت؟».

- **التطبيق** (هذا الريبو): صفحة HTML وحدة على GitHub Pages. مجاني.
- **البيانات**: في ريبو ثاني **خاص** (`nizami-data`). الشورت كت يرسل له، والتطبيق يقرأ منه.

```
الشورت كت  ──►  nizami-data/inbox/*.txt  ──►  التطبيق يسحبها ويرتبها في data/db.json
```

---

## أولاً: الرفع على GitHub (مرة وحدة)

1. **ريبو التطبيق**: سو ريبو اسمه `nizami` (Public)، وارفع فيه كل ملفات هالمجلد.
2. Settings ← Pages ← Source: `Deploy from a branch` ← Branch: `main` / `root` ← Save.
3. بعد دقيقة يصير الرابط: `https://اسمك.github.io/nizami/`
4. **ريبو البيانات**: سو ريبو ثاني اسمه `nizami-data` — **لازم Private** — وعلّم على «Add a README» عشان ما يكون فاضي.
5. **التوكن**: Settings (حسابك) ← Developer settings ← Personal access tokens ← **Fine-grained tokens** ← Generate new token
   - Repository access: **Only select repositories** ← `nizami-data` بس
   - Permissions ← Repository ← **Contents: Read and write**
   - المدة: أطول مدة يسمح فيها، وحط تذكير تجدده قبل ينتهي.
6. افتح الرابط في **Safari** بالجوال ← زر المشاركة ← **إضافة إلى الشاشة الرئيسية**.
7. داخل التطبيق: الإعدادات ← اكتب اسم حسابك، `nizami-data`، والتوكن ← **حفظ واختبار**.

> التطبيق اللي على الشاشة الرئيسية و Safari لهم تخزين منفصل. الربط مع GitHub هو اللي يوحّدهم، فلا تتركه.

---

## ثانياً: الشورت كت

### ١) المساعد «نظامي – إرسال» (الوحيد اللي فيه التوكن)

| # | الأكشن | الإعداد |
|---|---|---|
| 1 | Get Dictionary Value | Key: `type` ← من Shortcut Input |
| 2 | Get Dictionary Value | Key: `body` ← من Shortcut Input |
| 3 | Format Date | Current Date ← Custom: `yyyyMMdd-HHmmss` |
| 4 | Random Number | من 100 إلى 999 |
| 5 | Base64 Encode | المدخل: `body` ← **Line Breaks: None** |
| 6 | Text | `https://api.github.com/repos/اسمك/nizami-data/contents/inbox/[type]-[Formatted Date]-[Random Number].txt` |
| 7 | Get Contents of URL | الرابط: ناتج 6 ← Method: **PUT** |
|   | Headers | `Authorization` = `Bearer التوكن` ، `Accept` = `application/vnd.github+json` |
|   | Request Body: JSON | `message` = `inbox` ، `content` = ناتج Base64 |

خلّه **ما يطلع في Share Sheet** وما يحتاج تشغله بنفسك — الباقي ينادونه.

### ٢) المويه

1. Dictionary: `type` = `water` ، `body` = `250`
2. Run Shortcut ← «نظامي – إرسال» (Input = Dictionary)
3. (اختياري) Log Health Sample ← Water ← 250 mL

حطه على الشاشة الرئيسية، أو زر الأكشن، أو الساعة (Show on Apple Watch).

### ٣) رسائل البنك — الأهم

الأتمتة: Automation ← **Message** ← **Message Contains**: `SAR` ← Sender: أي أحد ← **Run Immediately**.

**النسخة الفورية (يسألك وقت توصل الرسالة):**
1. Ask for Input ← النص: «وش شريت؟» ← Allow empty
2. Text:
   ```
   [Shortcut Input ← Content]
   ##
   [Provided Input]
   ```
3. Dictionary: `type` = `sms` ، `body` = Text
4. Run Shortcut ← «نظامي – إرسال»

**النسخة الهادية (بدون سؤال وقتها):** احذف الخطوة 1 وسطر `##`. التطبيق يسألك أول ما تفتحه.

ملاحظات:
- إذا بنكك يكتب `ر.س` أو `ريال` بدل `SAR`، سو أتمتة ثانية بنفس الخطوات بالكلمة هذي.
- رسائل رمز التحقق (OTP) والعمليات المرفوضة يتجاهلها التطبيق لحاله.
- الحوالات الواردة تنحسب دخل وما يسألك عنها. التحويل بين حساباتك يُستثنى تلقائياً.
- المتجر اللي تصنّفه مرة، المرة الجاية يتصنف لحاله (تقدر تغيّر هذا من الإعدادات).

### ٤) تقرير الصحة (كل ليلة)

الأتمتة: Time of Day ← 11:30 م ← Daily ← Run Immediately.

| القيمة | الأكشن |
|---|---|
| steps | Find Health Samples: Steps، Start Date is Today ← Calculate Statistics: Sum |
| kcal | Find Health Samples: Active Energy، Today ← Sum |
| water | Find Health Samples: Dietary Water، Today ← Sum (إذا تسجل مويه في Health) |
| rhr | Find Health Samples: Resting Heart Rate ← Sort: Start Date Latest First ← Limit 1 |
| weight | Find Health Samples: Weight ← Latest First ← Limit 1 |
| sleep | Find Health Samples: Sleep Analysis، Start Date in the last 1 day ← Get Details: Duration ← Sum |

بعدها:
1. Text:
   ```
   date=[Current Date بصيغة yyyy-MM-dd]
   steps=[...]
   kcal=[...]
   water=[...]
   rhr=[...]
   weight=[...]
   sleep=[...]
   ```
2. Dictionary: `type` = `health` ، `body` = Text ← Run Shortcut ← «نظامي – إرسال»

التطبيق يتحمّل الوحدات (`kg`, `count`) ويحوّل النوم من ثواني أو دقايق أو «6 hr 20 min» إلى ساعات.

### ٥) أي رسالة (من المشاركة)

1. شورت كت جديد ← Show in Share Sheet ← يستقبل Text
2. Dictionary: `type` = `msg` ، `body` = Shortcut Input ← Run Shortcut

تقدر تشارك أي نص من واتساب أو الإيميل أو الرسائل. إذا أول سطر `من: فلان` ياخذه كاسم المرسل.

---

## روابط مباشرة (بدون GitHub — للتجربة)

```
.../nizami/?water=250
.../nizami/?sms=نص الرسالة
.../nizami/?msg=نص&from=فلان
```

## النقل لموقع ثاني لاحقاً
نفس الملفات تشتغل على Netlify أو Cloudflare Pages أو Vercel بدون أي تعديل. البيانات تبقى في `nizami-data`.

## الخط
إذا تبي Sakkal Majalla على الآيفون، سو مجلد `fonts` وحط فيه `MAJALLA.TTF` و `MAJALLAB.TTF`. الخط من مايكروسوفت، فرفعه على ريبو عام يعني توزيعه — الأسلم تتركه.
