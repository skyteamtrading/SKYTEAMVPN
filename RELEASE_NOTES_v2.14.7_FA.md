# انتشار SKYTEAMVPN نسخه 2.14.7

## وضعیت انتشار
این نسخه به‌صورت Source Release در GitHub منتشر شده و فایل ZIP سورس به‌همراه فایل‌های کنترل یکپارچگی در صفحهٔ انتشار قرار دارد.

نسخهٔ 2.14.7 به‌عنوان **Source Release** در GitHub منتشر شده و آرشیو 83 فایلی سورس به Release رسمی با تگ `v2.14.7` پیوست شده است.

- صفحهٔ انتشار: https://github.com/skyteamtrading/SKYTEAMVPN/releases/tag/v2.14.7
- نسخه: 2.14.7
- نوع بسته: سورس
- تعداد فایل‌های سورس: 83
- نام آرشیو: `SKYTEAMVPN-v2.14.7-source.zip`
- SHA256 آرشیو سورس: `020aa14bdcfb2c6e043a36349c6d2637657ace3d5699b33fd2ccee778e121567`

## تغییرات اصلی
- اصلاح مسیر اجرایی EasyRSA به `/usr/share/easy-rsa/easyrsa`.
- استفاده از مسیر PKI خصوصی `/etc/openvpn/easy-rsa/pki`.
- ایجاد پوشه PKI با مالکیت root و مجوز 0700 بدون ساخت CA.
- مهاجرت محافظه‌کارانه تنظیمات EasyRSA همراه با بکاپ زمان‌دار و حفظ مجوزها.
- توقف امن در صورت شناسایی کلیدهای تکراری.
- افزودن EasyRSA به پیش‌نیازهای Ubuntu.

## اعتبارسنجی ثبت‌شده
- Python: 13/13 مجموعه موفق
- EasyRSA configuration tests: 9/9 موفق
- Rust: 27/27 تست موفق
- Rust fmt: PASS
- Clippy: PASS
- Release build: PASS
- Python compileall: PASS
- Shell syntax: PASS

## وضعیت عملیاتی و محدودیت‌ها
- پنل و Agent عملیاتی همچنان نسخه 2.14.6 هستند.
- نسخه 2.14.7 نصب عملیاتی نشده است.
- CA اصلی ساخته نشده و OpenVPN در Production فعال نشده است.
- دیتابیس و تنظیمات IKEv2 عملیاتی تغییر نکرده‌اند.
- آزمون اتصال عمومی VPN انجام نشده است.
- انتشار GitHub به معنی استقرار روی سرور یا تأیید سرویس عمومی نیست.

## فایل‌های Release
- `SKYTEAMVPN-v2.14.7-source.zip`
- `SHA256SUMS`
- `SOURCE_FILES_SHA256.txt`
- `RELEASE_INFO_FA.txt`

برای جزئیات و دانلود، به صفحهٔ رسمی Release مراجعه کنید:
https://github.com/skyteamtrading/SKYTEAMVPN/releases/tag/v2.14.7
