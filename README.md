# تدلّل آبس — حزمة GitHub Pages النهائية

## محتويات الحزمة
- `index.html`: الواجهة الرئيسية للمتجر (تصميم زجاجي، عربي/إنجليزي، داكن/فاتح، فلاتر بحث، نافذة تحميل آمنة داخل الصفحة).
- `apps.json`: قاعدة بيانات التطبيقات (عدّلها لإضافة أي تطبيق أو إصدار جديد بدون لمس كود التصميم).
- `sw.js`: Service Worker خفيف لتسريع الفتح ودعم التصفح عند انقطاع الشبكة.
- `manifest.webmanifest`: دعم إضافة المتجر للشاشة الرئيسية.
- `favicon.svg`: شعار المتجر.
- `privacy.html`: صفحة سياسة الخصوصية والأمان.
- `robots.txt` و `sitemap.xml`: تهيئة محركات البحث (Google Search Console).
- `SECURITY.md`: قائمة فحص الأمان الدورية.

## خطوات الرفع على GitHub Pages
1. أنشئ مستودعاً عاماً (`Public`) جديداً منفصلاً على GitHub (مثلاً: `tdallal-apps`).
2. ارفع جميع الملفات الموجودة داخل هذه الحزمة إلى الجذر الرئيسي للمستودع.
3. من **Settings → Pages** اختر الفرع `main` ثم المجلد `/ (root)` واضغط **Save**.
4. حدّث `USERNAME` و `REPO` في ملفَّي `robots.txt` و `sitemap.xml` برابطك الفعلي، ثم أضف الموقع إلى Google Search Console.

## طريقة إضافة تطبيق جديد
1. ارفع ملف الـ APK في **GitHub Releases** داخل المستودع.
2. احسب بصمة `SHA-256` للملف (اختياري وموصى به):
   - Windows: `certutil -hashfile app.apk SHA256`
   - Linux/macOS: `sha256sum app.apk`
3. عدّل `apps.json`: غيّر `"status"` إلى `"available"`، وضع رابط الـ Release في `"downloadUrl"` وبصمة الملف في `"sha256"`.
