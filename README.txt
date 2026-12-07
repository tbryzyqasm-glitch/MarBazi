مار بازی - پروژه اندروید با ساخت خودکار APK در GitHub

این پروژه نسخه اندرویدی بازی مار است. بازی داخل WebView و به‌صورت تمام‌صفحه اجرا می‌شود.
چهار دکمه جهت‌دار بالا، پایین، چپ و راست داخل خود بازی قرار دارند.

ساخت APK با GitHub Actions:
1) فایل ZIP را از حالت فشرده خارج کنید.
2) وارد پوشه MarBaziAndroid شوید؛ باید پوشه‌های app و .github و فایل‌های Gradle را ببینید.
3) تمام محتویات داخل MarBaziAndroid را در ریشه یک مخزن جدید GitHub آپلود کنید.
   مهم: پوشه .github/workflows/build-apk.yml هم باید در مخزن قرار بگیرد.
4) بعد از آپلود، وارد تب Actions مخزن شوید.
5) اجرای کاری با نام Build Snake Game APK را باز کنید و منتظر بمانید تا سبز و موفق شود.
6) وارد همان اجرای موفق شوید؛ پایین صفحه بخش Artifacts را پیدا کنید.
7) فایل MarBazi-APK را دانلود و ZIP آن را باز کنید. فایل app-debug.apk داخل آن است.

اجرای دستی:
از تب Actions می‌توانید گزینه Run workflow را هم بزنید.

نکته:
این ZIP سورس پروژه و تنظیمات ساخت خودکار است، نه APK آماده نصب.
برای ساخت، GitHub Actions از Java 17، Gradle 8.7 و Android SDK 35 استفاده می‌کند.

Build workflow updated to use the current Android SDK package setup.
