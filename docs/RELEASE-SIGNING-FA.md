# راه‌اندازی امضای مستقل نسخه‌های Pomp VPN

این راهنما فقط برای مالک مخزن است. کلید امضا، رمزها و فایل keystore **نباید** در مخزن، Issue، Pull Request، پیام تلگرام یا چت قرار بگیرند.

## ۱) ساخت کلید مستقل

روی یک محیط خصوصی و مورد اعتماد که Java 17 و ابزار `keytool` دارد اجرا کنید. برای هر محصول یک کلید مستقل بسازید؛ از کلید WayOut یا کلید debug استفاده نکنید.

```bash
keytool -genkeypair -v \
  -keystore pompnet-release.p12 \
  -storetype PKCS12 \
  -alias pompnet-release \
  -keyalg RSA -keysize 4096 -validity 10000 \
  -dname "CN=POMP NET MOHAMMAD, OU=Android, O=POMP NET MOHAMMAD"
```

هنگام درخواست رمز، یک رمز قوی و یکتا وارد کنید و آن را در password manager امن نگه دارید. برای PKCS12 همین رمز را برای store و key استفاده کنید. از فایل `pompnet-release.p12` دو نسخهٔ پشتیبان آفلاین و امن نگه دارید. گم‌شدن کلید یعنی امکان امضای نسخه‌های به‌روزرسانی با همان هویت از دست می‌رود.

## ۲) استخراج مقادیر موردنیاز

در همان محیط:

```bash
keytool -list -v -keystore pompnet-release.p12 -storetype PKCS12 -alias pompnet-release
```

مقدار روبه‌روی `SHA256:` را بردارید و فقط دونقطه‌ها را حذف کنید؛ باید دقیقاً ۶۴ رقم هگزادسیمال باشد.

برای مقدار `KEYSTORE_BASE64` فایل را به یک خط Base64 تبدیل کنید:

```bash
base64 -w0 pompnet-release.p12
```

خروجی این دستور، محتوای خصوصی کلید است. آن را فقط مستقیم در Secret مخزن خودتان وارد کنید؛ در چت یا کد قرار ندهید.

## ۳) ثبت GitHub Actions Secrets

در گوشی وارد مخزن شوید:

1. **Settings**
2. **Secrets and variables**
3. **Actions**
4. **New repository secret**

این پنج Secret را دقیقاً با همین نام‌ها بسازید:

| نام Secret | مقدار |
|---|---|
| `KEYSTORE_BASE64` | خروجی یک‌خطی Base64 فایل PKCS12 |
| `KEYSTORE_PASSWORD` | رمز keystore |
| `KEY_ALIAS` | `pompnet-release` |
| `KEY_PASSWORD` | همان رمز کلید PKCS12 |
| `EXPECTED_SIGNING_CERT_SHA256` | اثرانگشت SHA-256 بدون دونقطه، ۶۴ رقم |

هیچ‌کدام از این مقادیر را در فایل‌های مخزن ثبت نکنید.

## ۴) اجرای انتشار

پس از ثبت هر پنج Secret:

1. به **Releases** مخزن بروید و **Draft a new release** را بزنید.
2. در **Choose a tag** مقدار `v0.9.19-beta` را وارد و گزینهٔ ساخت tag جدید را انتخاب کنید.
3. در **Target** شاخهٔ `pompnet-branding` را انتخاب کنید.
4. نسخه را به‌صورت Pre-release منتشر کنید.

ساخت خودکار فقط پس از اجرای تست‌های واحد، ساخت Release، بررسی محتوا و ABI هر دو APK و تطبیق اثرانگشت گواهی انجام می‌شود. در صورت نبود Secret یا ناهماهنگی کلید، انتشار متوقف می‌شود و APK بدون امضا یا debug منتشر نخواهد شد.

## ۵) وضعیت انتشار

Workflow: [Pomp VPN signed Android release](../actions/workflows/pompnet-release.yml)

این فرایند به‌تنهایی تست روی گوشی واقعی را انجام نمی‌دهد. نصب، اتصال VPN، به‌روزرسانی درون‌برنامه‌ای و سازگاری شبکه باید جداگانه روی دستگاه واقعی تأیید شوند.
