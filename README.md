# Work Power — Android Security Analyzer

تطبيق أندرويد للتحليل الأمني الثابت (Static Security Auditing) لحزم `.apk` و `.apks` و `.xapk` و `.apkm` يعمل كلياً على الجهاز، ومجهز للبناء التلقائي عبر **GitHub Actions**.

## البناء عبر GitHub Actions
1. ارفع محتويات هذا المجلد إلى مستودع GitHub (على فرع `main` أو `master`).
2. سينطلق مسار العمل `.github/workflows/android.yml` تلقائياً (أو يمكنك تشغيله يدوياً من تبويب **Actions**).
3. بعد اكتمال البناء، نزّل ملف `WorkPower-Debug-APK` من قسم **Artifacts**.

## المميزات المدمجة (17+ ميزة تحليل وأمن سيبراني)
1. **التحليل التلقائي الفوري** عند رفع الملف مع شريط تقدم وسجل عمليات حي.
2. **لوحة التطبيقات المكتملة** مع حفظ السجلات والبحث السريع.
3. **فحص واستخراج حزم APKS/XAPK/APKM** واستخراج `base.apk`.
4. **حساب البصمات التشفيرية (SHA-256 & SHA-1)** الفعلية للملف.
5. **فحص التوقيع الرقمي (META-INF / RSA / DSA / EC / v2/v3 hints)**.
6. **تدقيق AndroidManifest.xml** (`debuggable`, `allowBackup`, `usesCleartextTraffic`).
7. **تصنيف الصلاحيات الخطرة والحساسة** وفق مستويات الخطورة.
8. **تدقيق TLS / Certificate Pinning** (`TrustManagerImpl`, `CertificatePinner`, `HostnameVerifier`, `network_security_config`).
9. **تدقيق سياسة الشبكة** (`TRANSPORT_VPN`, `NetworkInterface`, `ProxySelector`, `getprop`).
10. **كاشف الأسرار والمفاتيح الصلبة (Hardcoded Secrets)** (`AKIA...`, `AIza...`, JWT, Firebase URLs, Private Key headers).
11. **تدقيق التشفير الضعيف (Weak Crypto)** (`DES`, `RC4`, `AES/ECB`, `MD5`, `SHA-1`, `java.util.Random`).
12. **تدقيق أمان WebView** (`setJavaScriptEnabled`, `addJavascriptInterface`, `setAllowFileAccess`, `setAllowUniversalAccessFromFileURLs`).
13. **تدقيق التخزين والسجلات غير الآمنة** (`MODE_WORLD_READABLE`, `MODE_WORLD_WRITABLE`, `Log.d/v`).
14. **تحليل المكتبات الأصلية (.so) والمعماريات** (`arm64-v8a`, `armeabi-v7a`, `x86_64`).
15. **كاشف أطر العمل وأدوات التتبع (SDK & Tracker Detector)** (Firebase, Facebook, AppsFlyer, Adjust, Flutter, React Native, Unity).
16. **مستخرج العناوين والنطاقات (HTTP/HTTPS/IPv4)** مع تصنيف اختياري عبر DeepSeek API.
17. **تقييم الوضع الأمني (0-100) + مستكشف الحزمة + تصدير تقارير (MD / JSON / PDF) ومشاركتها عبر أندرويد**.
