<div align="center">

<img src="assets/banner.svg" alt="ملفات صَرح — Sarh Files" width="100%" />

<br />

<h1>ملفات صَرح — Sarh Files</h1>

<p dir="rtl">
  <strong>مدير ملفات عربي/إنجليزي أصلي فائق السرعة لنظام Windows 11 — بواجهة متجهية ثنائية اللغة (RTL/LTR)، موارد PE64 مدمجة لمدير المهام، ومزايا احترافية كاملة، مبني 100% بلغة «صَرح».</strong>
</p>

<p dir="ltr">
  <sub>A sleek, bilingual (Arabic RTL &amp; English LTR) native Windows 11 file manager written 100% in <strong>Sarh</strong> — embedded PE64 icon &amp; Task Manager metadata, Details/Grid/List views, sortable columns, context menu, real Undo stack, ZIP/TAR browsing &amp; extraction, and saved sessions in a single 476 KB executable.</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/الإصدار-1.3.0-E11D48?style=for-the-badge" alt="Version 1.3.0" />
  <img src="https://img.shields.io/badge/اللغة-صَرح_100%25-D97706?style=for-the-badge" alt="100% Sarh" />
  <img src="https://img.shields.io/badge/الحجم_التنفيذي-476_KB-10B981?style=for-the-badge" alt="476 KB Native Binary" />
  <img src="https://img.shields.io/badge/النظام-Windows_11_x64-3B82F6?style=for-the-badge" alt="Windows 11 x64" />
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/الترخيص-MIT_%2F_Apache--2.0-8B5CF6?style=for-the-badge" alt="MIT / Apache-2.0" /></a>
</p>

</div>

---

## 🖼️ لقطات حقيقية من التطبيق

### الواجهة الإنجليزية (English LTR) — وضع الشبكة (Grid View) والبحث العميق
<img src="assets/shot_english_grid.png" alt="English LTR Grid View — Sarh Files" width="100%" />

### الواجهة العربية (Arabic RTL) — وضع التفاصيل القابل للفرز ولوحة المعاينة السريعة
<img src="assets/shot_folder.png" alt="تصفح الملفات والمعاينة السريعة — ملفات صَرح" width="100%" />

### الصفحة الرئيسية — الوصول السريع والأقراص مع شريط استهلاك المساحة
<img src="assets/shot_home.png" alt="الصفحة الرئيسية — ملفات صَرح" width="100%" />

### صفحة الإعدادات السريعة وحفظ الجلسة (TOML)
<img src="assets/shot_settings.png" alt="الإعدادات السريعة — ملفات صَرح" width="100%" />

---

## ✨ المزايا الرئيسية في الإصدار `1.3.0`

- **تضمين موارد Windows PE64 الأصلية (`.rsrc`)**: يظهر التطبيق تلقائياً بشعاره المخصّص واسمه الرسمي **`Sarh Files — ملفات صَرح`** في **مدير المهام (Task Manager)** ومستكشف الملفات وشريط المهام، مع دعم **Per-Monitor DPI v2** كامل لشاشات 1080p و2K و4K دون نافذة كونسول.
- **دعم كامل للغتين العربية والإنجليزية (`العربية RTL` ↔ `English LTR`)**: تبديل فوري حي من الشريط العلوي (`EN / عربي`) أو الإعدادات، مع عكس تلقائي للشريط الجانبي والتخطيط وتنسيق الأحجام.
- **3 أوضاع عرض + أعمدة قابلة للفرز + مسار تفاعلي (`Breadcrumbs`)**: بدّل بين **التفاصيل (`Details`)** و**الشبكة (`Grid`)** و**القائمة (`List`)**، ورتّب حسب الاسم أو **تاريخ التعديل (`YYYY-MM-DD`)** أو النوع أو الحجم (تصاعدياً وتنازلياً)، وتنقّل بنقرة واحدة عبر شريط المسار.
- **قائمة سياق بالزر الأيمن وعمليات ملفات متكاملة مع تراجع حقيقي (`Undo Ctrl+Z`)**: فتح، معاينة سريعة، نسخ (`Ctrl+C`)، قص/نقل (`Ctrl+X`)، لصق (`Ctrl+V`)، إعادة تسمية (`F2`)، **إعادة تسمية جماعية (`Bulk Rename`)**، إنشاء مجلد، نقل آمن لسلة المحذوفات، ومكدس تراجع حقيقي يعكس عمليات النقل والتسمية والنسخ.
- **البحث الفوري والبحث العميق (`Deep Subfolder Search`)**: ابحث لحظياً داخل المجلد الحالي أو فعّل **«فرعي / Deep»** للبحث داخل جميع المجلدات الفرعية.
- **تصفح واستخراج أرشيفات `ZIP` و`TAR`**: تصفّح أرشيفات `.zip` و`.tar` كمجلدات عادية، عاين محتوياتها مباشرة عبر `Space`، أو استخرجها بنقرة واحدة.
- **حفظ واسترجاع الجلسات (`Saved Sessions`)**: يحفظ تلقائياً التبويبات المفتوحة، اللغة، وضع العرض، عمود الفرز، السمة، واللوح المزدوج بصيغة `TOML` ويسترجعها عند الفتح التالي.

---

## ⚡ الأداء المقاس فعلياً (معيار 10,000 ملف حقيقي)

| القياس | النتيجة المقاسة |
|---|---|
| حجم الملف التنفيذي المستقل (`-O2 --واجهة` + موارد `.rsrc`) | **`487,936` بايت (`~476 KiB`)** |
| زمن البناء من المصدر عبر المترجم الذاتي | **`~0.66` ثانية** |
| تعداد `10,000` ملف حقيقي (`FindFirstFileExW LARGE_FETCH`) | **`7` مللي ثانية** |
| الفرز الطبيعي (`Natural Sort`) لـ `10,000` ملف | **`24` مللي ثانية** |
| اختبارات التحقق الشامل الآلية (`--اختبار-شامل`) | **`12 / 12` نجاح** |

---

## ⌨️ اختصارات لوحة المفاتيح

| الاختصار | الوظيفة |
|---|---|
| `↑` / `↓` أو عجلة الفأرة | التنقل والتمرير داخل القائمة |
| `Enter` أو نقر مزدوج | فتح المجلد، أو الدخول إلى ملف `.zip` / `.tar` كمجلد، أو فتح الملف |
| زر الفأرة الأيمن | فتح قائمة السياق (`Context Menu`) |
| `Backspace` | الصعود للمجلد الأب (أو الخروج من الأرشيف) |
| `Space` | إظهار / إخفاء لوحة المعاينة السريعة (`Quick Look`) |
| `F2` | إعادة تسمية العنصر المحدد (`Inline Rename`) |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | نسخ / قص (نقل) / لصق |
| `Ctrl+Z` | التراجع الحقيقي عن آخر عملية (`Undo`) |
| `/` و `Esc` | تفعيل البحث الفوري / إلغاء البحث أو القائمة |
| `F5` / `Delete` | تحديث المجلد / نقل آمن إلى سلة المحذوفات |

---

## 🚀 التحميل والتشغيل

### 1. التشغيل المباشر (بنقرة واحدة — بلا نافذة كونسول)
حمّل الملف التنفيذي الجاهز **`sarh-files-v1.3.0-windows-x64.exe`** من صفحة [الإصدارات (Releases)](../../releases/latest) وشغّله مباشرة على Windows 10 / Windows 11 (x64).

### 2. البناء من المصدر وتضمين موارد `.rsrc` بلغة صَرح (`1.4.0+`)

```powershell
# 1. بناء نسخة الواجهة الرسومية (--واجهة) ونسخة الأدوات السطرية
صرح_ذاتي.exe بناء -O2 --واجهة ملفات_صرح.صرح -o sarh-files.exe
صرح_ذاتي.exe بناء -O2 ملفات_صرح.صرح -o sarh-files-cli.exe

# 2. تضمين موارد PE64 (.rsrc: الشعار + وصف مدير المهام + PerMonitorV2 Manifest)
.\sarh-files-cli.exe --تضمين-موارد sarh-files.exe

# 3. تشغيل الاختبار الشامل (12/12 + معيار 10,000 ملف)
.\sarh-files-cli.exe --اختبار-شامل
```

---

## 📄 الترخيص

مشروع **«ملفات صَرح»** مرخّص بترخيص مزدوج:

- رخصة **MIT License** ([LICENSE-MIT](LICENSE-MIT))
- رخصة **Apache License, Version 2.0** ([LICENSE-APACHE](LICENSE-APACHE))
