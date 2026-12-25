<div dir="rtl" align="center">

# تعريب Dungeon Clawler — العربية

تعريب عربي لِـ Dungeon Clawler (نسخة Steam ونسخة Epic Games): نصوص اللعبة بالعربية، مع خط عربي واتجاه صحيح.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Dungeon-Clawler-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.3**](https://github.com/yumorgan34-netizen/Dungeon-Clawler-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Dungeon-Clawler-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Dungeon-Clawler-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

لعبة أوراق بشبّاك مخالب: تسحب الأسلحة والأغراض من الشبّاك وتبني أوراقك لتقف في وجه أعداء الطوابق. التعريب يغطّي **1,437 نصًا** (منها 1,430 نصًا قابلًا للترجمة): أسماء الأوراق والأغراض والسمات والطوابق وأوصافها، والقوائم والإعدادات والرسائل، بخط عربي واتجاه صحيح.

| | |
|---|---|
| **اللعبة** | Dungeon Clawler |
| **المعرّف على Steam** | [2356780](https://store.steampowered.com/app/2356780) |
| **المنصة** | Steam · Epic Games — Windows |
| **الإصدار** | v1.3 — 2026-12-25 |
| **حجم الحزمة** | 41.5 م.ب لكل نسخة |
| **صيغة التوزيع** | حزمة ZIP — برنامج تثبيت + ملفات ترجمة |

## نسختان في الإصدار

للتعريب حزمتان، اختر حسب مكان شراء اللعبة:

| النسخة | الملف | البرنامج |
|---|---|---|
| **Steam** | `Dungeon_Clawler_Arabic_v1.3_Steam.zip` | `DungeonClawlerArabic.exe` |
| **Epic Games** | `Dungeon_Clawler_Arabic_v1.3_Epic.zip` | `DungeonClawlerEpicArabic.exe` |

حزمة Epic Games تجد تثبيت اللعبة تلقائيًا وتضبط إعداد لغة اللعبة لتظهر النصوص العربية مباشرة. إن كانت لديك نسخة Steam فاستخدم حزمة Steam.

## ما الذي يشمله

- القوائم والإعدادات والرسائل.
- أسماء الأوراق والأغراض والسمات والطوابق وأوصافها.
- خط عربي واتجاه صحيح للنصوص.

## قبل التثبيت

- نسخة أصلية من **Dungeon Clawler** من Steam (رقم اللعبة 2356780) أو من Epic Games — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.

## التثبيت

1. نزّل حزمة نسختك (Steam أو Epic Games).
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `DungeonClawlerArabic.exe` (لنسخة Steam) أو `DungeonClawlerEpicArabic.exe` (لنسخة Epic Games).
4. تأكّد من مجلد اللعبة (المجلد الذي فيه `Dungeon Clawler.exe`). يكتشف البرنامج المجلد تلقائيًا من Steam عادةً؛ إن لم يظهر فاضغط **استعراض**.
5. اضغط **ثبّت التعريب**.
6. افتح اللعبة. اترك لغة اللعبة على **English**؛ النص العربي يظهر مكان النص الإنجليزي.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
DungeonClawlerArabic.exe --install --game "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويأخذ نسخة احتياطية من كل ملف أصلي، ثم يثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `DungeonClawlerArabic.exe` نفسه واضغط **أزل التعريب**، أو نفّذ من موجه الأوامر داخل مجلد الحزمة:

```bat
DungeonClawlerArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**، أو ما يقابله في Epic Games Launcher.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile Dungeon_Clawler_Arabic_v1.3_Steam.zip SHA256
certutil -hashfile Dungeon_Clawler_Arabic_v1.3_Epic.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`.

## تحذير برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تنبّه على البرامج غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- لا توجد خانة لغة عربية منفصلة في اللعبة؛ تُستبدل النصوص الإنجليزية بالعربية. اترك اللغة على **English**.
- الصور والنصوص المطبوعة فيها تبقى كما هي (النص المطبوع في صورة لا يمكن ترجمته).
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.3 — 2026-12-25

- **إصلاح تثبيت نسخة Epic Games بعد تحديث اللعبة (v1.2.2):** أُعيد بناء حزمة Epic على ملفات اللعبة الجديدة، مع اختبار التثبيت والإزالة وتشغيل اللعبة.
- **لانشر أفضل:** إذا حدّثت اللعبة مستقبلًا تظهر رسالة عربية واضحة («نسخة اللعبة أحدث من هذا التعريب — نزّل أحدث إصدار من التعريب») بدل الخطأ الإنجليزي.
- نسخة Steam كما هي (تعمل مع تحديث اللعبة الحالي).

### v1.2 — 2026-12-25

- حزمة جديدة ببرنامج تثبيت محدّث (إصلاحات في البرنامج).
- التعريب نفسه بلا تغيير في النصوص.

### v1.1 — 2026-12-25

- حزمة جديدة (41.5 م.ب) ببرنامج تثبيت بنقرة مزدوجة: يكتشف مجلد اللعبة، وفيه **ثبّت التعريب** و**أزل التعريب**، ولا يحتاج Python ولا اتصالًا بالإنترنت.
- التعريب نفسه (1,437 نصًا) بلا تغيير في النصوص.

### v1.0 — 2026-12-23

- الإصدار الأول: نصوص اللعبة بالعربية (1,437 نصًا) بخط عربي واتجاه صحيح، بحزمتين منفصلتين لنسختَي Steam وEpic Games.

## الاعتمادات والحقوق

- **اللعبة:** Dungeon Clawler — تطوير ونشر Stray Fawn Studio.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Dungeon Clawler (Steam and Epic Games): the game's text in Arabic, with an Arabic font and correct direction.

Install: close the game, unzip the pack for your store (Steam or Epic Games), run `DungeonClawlerArabic.exe` (or `DungeonClawlerEpicArabic.exe` for Epic), check the game folder (found automatically) and press **ثبّت التعريب** (install). No Python needed. Keep the game language on English; the Arabic text replaces the English text. Remove with the same tool; verifying game files in your store client also works. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Dungeon-Clawler-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
