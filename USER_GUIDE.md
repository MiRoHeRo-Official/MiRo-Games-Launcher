# 📖 MiRo Games Launcher (v1.2.1) — User Guide / دليل الاستخدام العملي

---

## 🇪🇬 دليل الاستخدام العملي (العربية)

### 1. التشغيل لأول مرة (بدون تثبيت - Portable)
1. فك ضغط ملف `MiRoGamesLauncher-v1.2.1-win-x64.zip` في أي مجلد على جهازك (مثل `D:\MiRoGamesLauncher`).
   > **نصيحة مهمة:** تجنب وضع البرنامج داخل `C:\Program Files` حتى يتمكن من حفظ مكتبتك وإعداداتك بجانبه مباشرة بدون قيود صلاحيات ويندوز.
2. افتح ملف **`MiRoGamesLauncher.exe`** مباشرة.
3. في حال ظهور شاشة **Windows SmartScreen** الزرقاء (لأن التطبيق مستقل ومجاني)، اضغط **More info** ثم **Run anyway**.

### 2. التشغيل كـ Administrator وقراءة درجات الحرارة (`PawnIO`)
- البرنامج يعمل بشكل طبيعي وآمن تماماً **بدون Administrator** (لكن حرارة المعالج قد تظهر `N/A`).
- **لعرض درجات حرارة المعالج وكارت الشاشة بدقة وتفعيل أقصى كفاءة لـ `Game Boost`:**
  1. اضغط كليك يمين على `MiRoGamesLauncher.exe` ← **Properties** ← تبويب **Compatibility** ← فعّل **Run this program as an administrator**.
  2. إذا ظهرت لك رسالة تقترح تثبيت تعريف **`PawnIO`** (أو من خلال `pawnio.eu`)، يمكنك تثبيته اختيارياً لقراءة حساسات الحرارة بأمان تام وتوافق مع أنظمة الحماية (Anti-Cheat).

### 3. كيف تضيف ألعابك؟
- **الطريقة الأولى — الفحص الذكي (`Smart Scan`):**
  1. اضغط على زر **`Smart Scan`** من الشريط العلوي.
  2. اختر الأقراص أو المجلدات التي تضع فيها ألعابك (حتى لو كانت مقسّمة داخل مجلدات تصنيفات أو سلاسل).
  3. اضغط **Start Scan** — سيقوم اللانشر باكتشاف ألعاب المتاجر الرسمية (Steam, Epic, GOG, Ubisoft, EA, Battle.net, Xbox) والألعاب المستقلة تلقائياً، ثم تحميل أغلفتها وبياناتها.
- **الطريقة الثانية — الإضافة اليدوية (`Add Game Manually`):**
  - اضغط على زر الإضافة اليدوية واختر ملف التشغيل `.exe` الخاص باللعبة مباشرة، وستظهر فوراً في مكتبتك.

### 4. تصحيح غلاف أو اسم لعبة لم تتطابق بدقة
- إذا ظهر غلاف غير صحيح للعبة ما:
  1. اضغط **كليك يمين** على كارت اللعبة.
  2. اختر **تعديل اللعبة (Edit Game)** وتأكد أن الاسم مطابق للاسم الرسمي للعبة.
  3. اضغط **`Match Online Metadata`** لإعادة جلب الغلاف والبيانات الصحيحة فوراً.

### 5. التعامل مع الهاردات الخارجية (`Relink Drives`)
- إذا كانت ألعابك على هارد خارجي وتغيّر حرفه في ويندوز (مثلاً من `F:` إلى `G:`):
  1. لا تحذف الألعاب ولا تعيد الفحص.
  2. افتح إعدادات المكتبة واستخدم ميزة **`Relink Drives`** لتحويل مسارات كل الألعاب من الحرف القديم للحرف الجديد بضغطة واحدة.

### 6. استخدام `Game Boost` وفحص التوافق
- **فحص التوافق:** عند فتح صفحة تفاصيل أي لعبة، ستجد مقارنة تلقائية بين مواصفات جهازك ومتطلبات اللعبة (`Ok` / `Warn` / `Bad`) مع فحص المساحة وحزم التشغيل (`Pre-Launch Health`).
- **تعزيز الأداء (`Game Boost`):** يتيح لك تعليق أو إغلاق البرامج الخلفية غير الضرورية مؤقتاً وتبديل خطة الطاقة قبل اللعب، ويعيد كل شيء لوضعه الطبيعي تلقائياً بعد إغلاق اللعبة.

### 7. تخصيص الشكل والتحكم بالذراع وتصدير المكتبة
- **تغيير شكل العرض والثيم:** يمكنك التبديل بين 6 أوضاع عرض (`Grid`, `List`, `Glass 1`, `Glass 2`, `PS4`, `PS5`)، والاختيار بين ثيمي **`Games Fiction`** و **`Hardware Fiction`** (داكن / فاتح / زجاجي)، وتغيير اللغة بين العربية والإنجليزية لحظياً من الإعدادات.
- **ذراع اللعب (`Gamepad`):** وصّل أي ذراع (XInput أو HID) وتنقل بين ألعابك وشغّلها مباشرة بدون ماوس.
- **تصدير إلى Excel:** من قائمة المكتبة يمكنك تصدير قائمة ألعابك الكاملة (بالأغلفة والأحجام) إلى ملف `.xlsx` منسّق بضغطة واحدة.

### 8. كيف تحدّث البرنامج مستقبلاً بدون فقدان مكتبتك؟
- عند صدور تحديث جديد، سيظهر لك تنبيه داخل اللانشر.
- حمّل ملف الـ ZIP الجديد وفك ضغطه فوق المجلد القديم (وافق على الاستبدال).
- **بياناتك آمنة 100%:** ملفات مكتبتك وإعداداتك (`games.json`, `launcher.json`) وصورك لن تُمسح أو تُستبدل أبداً.

### 9. حل المشاكل الشائعة (Troubleshooting)
- **المكتبة لا تحفظ التغييرات:** انقل مجلد اللانشر خارج `C:\Program Files` إلى قرص مثل `D:\`.
- **حرارة المعالج تظهر `N/A`:** شغّل اللانشر كـ Administrator وتأكد من تثبيت `PawnIO` الاختياري.
- **الإنترنت والخصوصية:** إدارة مكتبتك وتشغيل ألعابك محليان على جهازك بدون حسابات إجبارية؛ ويُستخدم الإنترنت لجلب الأغلفة والميتا داتا وفحص التحديثات وبيانات الحسابات/المصادر المتاحة.

---

## 🇬🇧 Practical User Guide (English)

### 1. First-Time Setup (Portable — No Installation)
1. Extract `MiRoGamesLauncher-v1.2.1-win-x64.zip` to any folder (e.g., `D:\MiRoGamesLauncher`).
   > **Tip:** Avoid `C:\Program Files` so the launcher can save your library and settings locally without Windows permission restrictions.
2. Run **`MiRoGamesLauncher.exe`**.
3. If Windows SmartScreen appears (common for independent freeware), click **More info** → **Run anyway**.

### 2. Running as Administrator & Temperature Sensors (`PawnIO`)
- The launcher works safely **without Administrator privileges** (CPU temperature may display `N/A`).
- **For accurate CPU/GPU temperatures and full `Game Boost` functionality:**
  1. Right-click `MiRoGamesLauncher.exe` → **Properties** → **Compatibility** → check **Run this program as an administrator**.
  2. Optionally install **`PawnIO`** (from `pawnio.eu`) when prompted for safe, Anti-Cheat-friendly hardware sensor readings.

### 3. Adding Your Games
- **Smart Scan (Automatic):** Click **`Smart Scan`**, select your drives or game folders (supports Steam, Epic, GOG, Ubisoft, EA, Battle.net, Xbox, and nested standalone folders), and click **Start Scan**.
- **Add Game Manually:** Click **Add Game Manually** and select the game's `.exe` file directly.

### 4. Fixing Incorrect Covers or Metadata
1. Right-click the game card → **Edit Game** and verify the official title.
2. Right-click → **`Match Online Metadata`** to re-fetch the correct cover art and details.

### 5. External Drives (`Relink Drives`)
- If Windows assigns a new drive letter to your external HDD/SSD (e.g., `F:` → `G:`), open Library Settings and use **`Relink Drives`** to update all game paths in one click without rescanning.

### 6. Game Boost, Compatibility & Extras
- **Compatibility Check:** Open any game's details page to view automatic hardware compatibility (`Ok` / `Warn` / `Bad`) and pre-launch health checks.
- **Game Boost:** Temporarily suspends/closes selected background apps and switches power plans during gameplay, automatically restoring everything when you exit.
- **Views, Themes, Gamepad & Export:** Switch between 6 view modes (`Grid`, `List`, `Glass 1/2`, `PS4`, `PS5`), `Games Fiction` / `Hardware Fiction` themes (Dark/Light/Glass), EN/AR languages, navigate with any XInput/HID controller, or export your library to a formatted `.xlsx` file.

### 7. Updating Safely
- Download the latest ZIP release and extract it over your existing folder.
- Your library (`games.json`), settings (`launcher.json`), and cached covers are completely preserved.
