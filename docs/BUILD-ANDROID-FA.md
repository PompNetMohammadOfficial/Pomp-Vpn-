# راهنمای ساخت اندروید Pomp VPN

این راهنما برای توسعه‌دهندگان است؛ ساخت APK با انتشار نسخهٔ رسمی یکی نیست.

## پیش‌نیازها
- JDK 17
- Android SDK Platform 35 و Build Tools 35.0.0
- دسترسی اینترنت برای دریافت وابستگی‌های ثابت‌شده
- فضای کافی برای Gradle و فایل‌های بومی Android

## دریافت سورس
```sh
git clone --branch pompnet-branding https://github.com/PompNetMohammadOfficial/Pomp-Vpn-.git
cd Pomp-Vpn-
```

## دریافت هسته‌های بومی و بررسی هش
```sh
bash scripts/fetch-cores.sh
```

این اسکریپت نسخه‌های pin شده را دریافت و SHA-256 آن‌ها را بررسی می‌کند. فایل‌های تولیدشده و هسته‌های دانلودی نباید به‌صورت دستی با نسخه‌های ناشناس جایگزین شوند.

## اجرای تست و ساخت Debug
```sh
./gradlew :app:testDebugUnitTest --no-daemon
./gradlew :app:assembleDebug --no-daemon
bash scripts/verify-apk.sh app/build/outputs/apk/debug/app-arm64-v8a-debug.apk
bash scripts/verify-apk.sh app/build/outputs/apk/debug/app-armeabi-v7a-debug.apk
```

خروجی Debug در مسیر `app/build/outputs/apk/debug/` قرار می‌گیرد. این خروجی برای توسعه و آزمایش است و نباید به‌عنوان نسخهٔ رسمی منتشر شود.

## انتشار Release امضاشده
Workflow فایل `.github/workflows/pompnet-release.yml` فقط در صورت وجود پنج GitHub Actions Secret زیر ادامه می‌دهد:
- `KEYSTORE_BASE64`
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS` (نام مورد انتظار: `pompnet-release`)
- `KEY_PASSWORD`
- `EXPECTED_SIGNING_CERT_SHA256` (اثر انگشت SHA-256 گواهی، ۶۴ رقم hex)

راهنمای فارسی: [RELEASE-SIGNING-FA.md](RELEASE-SIGNING-FA.md)

**هشدار:** keystore و رمز آن را در مخزن، Issue، Pull Request یا گفتگو ارسال نکنید. آن‌ها را فقط مستقیم در GitHub Secrets ثبت کنید. نسخهٔ Release باید با `apksigner` بررسی شود و fingerprint واقعی با مقدار مورد انتظار برابر باشد.

## آزمون دستگاه واقعی
پس از نصب APK امضاشده، دست‌کم این موارد را بررسی کنید:
1. نصب تمیز و بازشدن برنامه.
2. اجازهٔ VPN اندروید و اتصال/قطع اتصال.
3. عبور واقعی ترافیک و نمایش IP خروجی.
4. تعویض شبکهٔ Wi-Fi و دیتای موبایل.
5. افزودن اشتراک/کانفیگ و QR.
6. بررسی اعلان، کاشی تنظیمات سریع و گزارش لاگ.
7. نصب نسخهٔ بعدی با همان کلید امضا.

تا انجام این آزمون‌ها، ادعای اتصال سالم یا سازگاری کامل منتشر نکنید.
