# راهنمای راه‌اندازی مخزن و انتشار اولین بسته

## ۱. ساخت مخزن

در GitHub یک مخزن عمومی با این مشخصات بسازید:

- نام مخزن: `SonicHotspot-Persian-Patches`
- مالک: `YasinHorizon`
- آدرس نهایی: `https://github.com/YasinHorizon/SonicHotspot-Persian-Patches`
- هنگام ساخت مخزن، README، .gitignore و License را از GitHub اضافه نکنید؛ فایل‌های پایه در همین بسته هستند.

## ۲. بارگذاری فایل‌های پایه

محتویات این ZIP را در ریشه مخزن بارگذاری کنید:

- `README.md`
- `RELEASE_NOTES.md`
- `PUBLISHING.md`
- `patches.json`
- `sonic-frontiers-persian-1.0.1.zip`

فایل ZIP فارسی‌ساز را از حالت فشرده خارج نکنید.

## ۳. ساخت انتشار آزمایشی

برای آزمایش اتصال آنلاین، یک GitHub Release از نوع Pre-release بسازید:

- Tag: `v1.0.1-test`
- Title: `Sonic Frontiers Persian 1.0.1 - Test`
- گزینه Pre-release: فعال

این دو فایل را به Release assets اضافه کنید:

- `patches.json`
- `sonic-frontiers-persian-1.0.1.zip`

فایل `patches.json` باید در همان Release باشد؛ وجود آن فقط در ریشه مخزن کافی نیست.

## ۴. اتصال نرم‌افزار

در Sonic Hotspot Persian Manager به تنظیمات بروید و مقدار زیر را در قسمت «مخزن انتشار فارسی‌سازها» وارد کنید:

`YasinHorizon/SonicHotspot-Persian-Patches`

تنظیم «نسخه‌های آزمایشی (Pre-release) هم نمایش داده شوند» را فعال و تنظیمات را ذخیره کنید. سپس در صفحه «فارسی‌سازهای موجود» روی «دریافت فهرست از GitHub» بزنید.

## ۵. وضعیت بسته

نسخه اولیه هش فایل‌های اصلی بازی را ندارد و از wildcard عمومی `*` استفاده می‌کند. در نسخه فعلی Manager این وضعیت باید پیام تأیید سازگاری نشان دهد. تا زمان تأیید نسخه بازی، این Release را آزمایشی نگه دارید.

بعد از آزمایش موفق نصب، اجرای بازی، حذف فارسی‌ساز و بازگردانی فایل‌های اصلی، نسخه‌های سازگار و هش فایل‌های اصلی را به Manifest اضافه کنید و Release پایدار منتشر کنید.
