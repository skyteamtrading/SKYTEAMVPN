<div align="center">
  <img src="assets/skyteamvpn-mark.svg" width="92" height="92" alt="SKYTEAMVPN mark">
  <h1>SKYTEAMVPN</h1>
  <p><strong>پنل مدیریت فروش و عملیات سرویس‌های VPN</strong></p>
  <p>یک پروژه برای مدیریت چرخه فروش اشتراک، پرداخت، کیف پول و عملیات سرویس؛ با تمرکز بر شفافیت وضعیت و کنترل‌های اجرایی.</p>
  <p>
    <a href="https://github.com/skyteamtrading/SKYTEAMVPN/releases/tag/v2.14.7"><img src="https://img.shields.io/badge/source_release-v2.14.7-38bdf8?style=for-the-badge&logo=github" alt="Source release v2.14.7"></a>
    <a href="https://github.com/skyteamtrading/SKYTEAMVPN/releases"><img src="https://img.shields.io/badge/releases-GitHub-8b7cff?style=for-the-badge&logo=github" alt="GitHub releases"></a>
    <img src="https://img.shields.io/badge/protocols-OpenVPN%20%7C%20IKEv2-24c8b5?style=for-the-badge" alt="Supported scope">
  </p>
  <p>
    <a href="https://github.com/skyteamtrading/SKYTEAMVPN/releases/download/v2.14.7/SKYTEAMVPN-v2.14.7-source.zip">دانلود سورس v2.14.7</a>
    · <a href="RELEASE_NOTES_v2.14.7_FA.md">یادداشت انتشار</a>
    · <a href="CHANGELOG.md">تاریخچه تغییرات</a>
  </p>
</div>

---

> **وضعیت مهم:** نسخهٔ 2.14.7 به‌صورت بستهٔ سورس در GitHub منتشر شده است؛ پنل و Agent عملیاتی هنوز روی نسخهٔ **2.14.6** هستند. این انتشار به معنی استقرار یا آماده‌بودن سرویس عمومی VPN نیست.

## معرفی پروژه

SKYTEAMVPN برای مدیریت یکپارچهٔ عملیات تجاری سرویس VPN توسعه داده می‌شود: از فروش اشتراک و ثبت دریافت‌ها تا کیف پول، بازپرداخت و گزارش‌های مدیریتی. دامنهٔ پروتکل‌های پروژه عمداً به **OpenVPN** و **IKEv2/IPsec** محدود است.

## قابلیت‌ها و حوزهٔ آزمون

| حوزه | دامنه |
|---|---|
| فروش اشتراک | ثبت فروش خالص و تفکیک گزارش‌ها |
| پرداخت و حسابداری | ثبت دریافت نقدی خارجی، بدهی شارژ کیف پول و بازپرداخت |
| گزارش‌گیری | نمودار هفت‌روزه و تفکیک بر اساس پروتکل و مشتری |
| پروتکل‌ها | فقط OpenVPN و IKEv2/IPsec |
| مدیریت سرور | استقرار فعلی تک‌سرور؛ توسعهٔ چندسروره در این انتشار انجام نشده است |

موارد فروش، دریافت، کیف پول، بازپرداخت و گزارش‌ها در آزمون‌های محیط توسعه بررسی شده‌اند؛ این موضوع به‌تنهایی تأیید عملیاتی همهٔ قابلیت‌ها در سرور اصلی نیست.

## پروتکل‌ها

- **OpenVPN:** آماده‌سازی مسیر اجرایی EasyRSA و ساختار PKI در نسخهٔ 2.14.7 اصلاح شده است. CA اصلی ساخته نشده و OpenVPN در سرور عملیاتی با این انتشار فعال نشده است.
- **IKEv2/IPsec:** در محدودهٔ رسمی پروژه قرار دارد. آزمون اتصال عمومی تا فراهم‌شدن سرور واقعی با IPv4 عمومی و دسترسی ورودی به تعویق افتاده است.

پروتکل دیگری در محدودهٔ این پروژه قرار ندارد.

## انتشار فعلی — v2.14.7

- نوع انتشار: سورس
- تعداد فایل‌های بسته: 83
- Python: 13/13 مجموعهٔ آزمون موفق
- EasyRSA configuration tests: 9/9 موفق
- Rust: 27/27 تست موفق
- Rust formatting، Clippy، Release build، Python compileall و Shell syntax: موفق

**SHA-256 بستهٔ سورس**

`020aa14bdcfb2c6e043a36349c6d2637657ace3d5699b33fd2ccee778e121567`

- [صفحهٔ رسمی Release](https://github.com/skyteamtrading/SKYTEAMVPN/releases/tag/v2.14.7)
- [دانلود مستقیم ZIP سورس](https://github.com/skyteamtrading/SKYTEAMVPN/releases/download/v2.14.7/SKYTEAMVPN-v2.14.7-source.zip)
- [فایل SHA256SUMS](https://github.com/skyteamtrading/SKYTEAMVPN/releases/download/v2.14.7/SHA256SUMS)

## کنترل‌های عملیاتی و محدودیت‌ها

| مورد | وضعیت ثبت‌شده |
|---|---|
| نسخهٔ پنل و Agent در Production | **2.14.6** |
| نصب نسخهٔ 2.14.7 | انجام نشده |
| تغییر دیتابیس Production | انجام نشده |
| ساخت CA اصلی | انجام نشده |
| فعال‌سازی OpenVPN در Production | انجام نشده |
| آزمون عمومی End-to-End VPN | انجام نشده |
| استقرار Node جدید | انجام نشده |

نسخهٔ 2.14.7 شامل آماده‌سازی محافظه‌کارانهٔ EasyRSA، مسیر PKI خصوصی، مجوز پوشهٔ PKI برابر 0700، بکاپ زمان‌دار تنظیمات هنگام مهاجرت و توقف امن در صورت شناسایی کلیدهای تکراری است.

## صفحهٔ معرفی وب

فایل وب واکنش‌گرا در `index.html` قرار دارد. برای انتشار آن با GitHub Pages:

1. وارد **Settings → Pages** مخزن شوید.
2. در بخش **Build and deployment**، گزینهٔ **Deploy from a branch** را انتخاب کنید.
3. شاخهٔ `main` و پوشهٔ `/(root)` را انتخاب و ذخیره کنید.
4. پس از فعال‌شدن Pages، نشانی سایت:
   `https://skyteamtrading.github.io/SKYTEAMVPN/`

## اصول پروژه

- نسخه‌بندی و ثبت تغییرات در هر مرحله
- تفکیک صریح محیط توسعه از Production
- عدم فعال‌سازی سرویس یا تغییر دیتابیس بدون مجوز و بررسی
- نگهداری اسناد انتشار و هش برای کنترل یکپارچگی
- محدود نگه‌داشتن دامنهٔ پروتکل‌ها به OpenVPN و IKEv2

---

<div align="center">
  <sub>SKYTEAMVPN · Source release v2.14.7 · Website revision 1.0.0</sub>
</div>
