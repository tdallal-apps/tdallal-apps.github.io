# سياسة الأمان — تدلّل آبس (Tdallal Apps)

- فعّل التحقق بخطوتين (2FA) على حساب GitHub.
- احتفظ بمستودعات كود التطبيقات كـ `Private` منفصلة عن مستودع المتجر العام.
- انشر ملفات APK داخل **GitHub Releases** فقط، وأضف بصمة `SHA-256` لكل ملف داخل `apps.json`.
- قبل كل نشر، تأكد أن `downloadUrl` يبدأ بـ `https://` ومن نطاق موثوق (`github.com` أو `objects.githubusercontent.com`).
- عند استضافة الموقع على رابط مخصّص، حدّث `ALLOWED_HOSTS` داخل `index.html` وروابط `robots.txt` و `sitemap.xml`.
