# راه‌اندازی امضای مستقل نسخه‌های Pomp VPN

این راهنما برای مالک مخزن است. کلید امضا، رمزها و فایل keystore **نباید** در مخزن، Issue، Pull Request، پیام تلگرام یا چت قرار بگیرند. کلید خصوصی را فقط روی گوشی خودت بساز و Secretها را مستقیماً در GitHub ثبت کن.

## ۱) آماده‌سازی روی گوشی اندروید

از نسخه رسمی Termux (ترجیحاً F-Droid) استفاده کن. داخل Termux اجرا کن:

```bash
pkg update -y
pkg install openjdk-17 coreutils -y
termux-setup-storage
```

یک پوشه خصوصی برای کلید بساز و کلید مستقل Pomp VPN را تولید کن:

```bash
mkdir -p ~/pompnet-signing
cd ~/pompnet-signing
keytool -genkeypair -v \
  -keystore pompnet-release.p12 \
  -storetype PKCS12 \
  -alias pompnet-release \
  -keyalg RSA -keysize 4096 -validity 10000 \
  -dname "CN=POMP NET MOHAMMAD, OU=Android, O=POMP NET MOHAMMAD"
```

هنگام درخواست رمز، یک رمز قوی و یکتا وارد کن و آن را در password manager امن نگه دار. برای PKCS12 همین رمز را برای store و key استفاده کن. رمز را در چت نفرست.

**فایل `pompnet-release.p12` کلید خصوصی دائمی برنامه است.** دو نسخه پشتیبان آفلاین و امن از آن نگه دار. گم‌شدن کلید یعنی امکان امضای به‌روزرسانی با همان هویت از دست می‌رود. فایل را به GitHub مخزن آپلود نکن.

## ۲) استخراج اثرانگشت و Base64

اثر انگشت گواهی را نمایش بده:

```bash
keytool -list -v -keystore pompnet-release.p12 -storetype PKCS12 -alias pompnet-release
```

مقدار روبه‌روی `SHA256:` را بردار و فقط دونقطه‌ها را حذف کن؛ باید دقیقاً ۶۴ رقم هگزادسیمال باشد.

برای ساخت مقدار Secret اول:

```bash
base64 -w0 pompnet-release.p12
```

خروجی یک‌خطی، محتوای خصوصی کلید است. آن را فقط در فرم Secret خود GitHub وارد کن؛ در چت، Issue، PR یا فایل مخزن قرار نده.

## ۳) ثبت پنج GitHub Actions Secret

در مرورگر گوشی وارد مخزن شو:

[تنظیمات Actions Secrets](https://github.com/PompNetMohammadOfficial/Pomp-Vpn-/settings/secrets/actions)

سپس **New repository secret** را بزن و این پنج مورد را دقیقاً با همین نام‌ها بساز:

| نام Secret | مقدار |
|---|---|
| `KEYSTORE_BASE64` | خروجی یک‌خطی Base64 فایل PKCS12 |
| `KEYSTORE_PASSWORD` | رمز keystore |
| `KEY_ALIAS` | دقیقاً `pompnet-release` |
| `KEY_PASSWORD` | همان رمز کلید PKCS12 |
| `EXPECTED_SIGNING_CERT_SHA256` | اثرانگشت SHA-256 بدون دونقطه، ۶۴ رقم |

هر پنج مورد باید ثبت شوند. مقادیر Secret بعد از ذخیره قابل مشاهده مجدد نیستند؛ قبل از ذخیره، نام و مقدار هرکدام را کنترل کن.

## ۴) اجرای انتشار رسمی

پس از ثبت هر پنج Secret، از صفحه [انتشارهای مخزن](https://github.com/PompNetMohammadOfficial/Pomp-Vpn-/releases) گزینه **Draft a new release** را انتخاب کن:

1. در **Choose a tag** مقدار `v0.9.19-beta` را وارد کن و ساخت tag جدید را انتخاب کن.
2. در **Target** شاخه `main` را انتخاب کن.
3. عنوان انتشار را `Pomp VPN 0.9.19-beta` بگذار و آن را به‌صورت **Pre-release** منتشر کن.

Workflow امضا باید تست‌های واحد، ساخت APKهای Release، بررسی معماری‌ها و تطبیق اثرانگشت گواهی را با موفقیت انجام دهد. اگر Secret ناقص باشد یا گواهی با اثرانگشت هماهنگ نباشد، انتشار باید متوقف شود؛ APK آزمایشی یا بدون امضا جای نسخه رسمی منتشر نمی‌شود.

## ۵) بررسی نهایی

[اجرای Workflow انتشار امضاشده](https://github.com/PompNetMohammadOfficial/Pomp-Vpn-/actions/workflows/pompnet-release.yml)

انتشار موفق GitHub به‌تنهایی تست روی گوشی واقعی نیست. نصب APK، اتصال VPN، به‌روزرسانی روی نسخه قبلی و کارکرد شبکه باید جداگانه روی دستگاه واقعی تأیید شوند.
