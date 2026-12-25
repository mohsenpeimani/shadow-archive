# 🕵️‍♂️ آرشیو سایه

بازی کارآگاهی تخصصی فارسی برای بزرگسالان: ۱۰ سطح × ۱۰ پرونده، قابل نصب (PWA) و کارکرد آفلاین.
فایل‌ها: `index.html` (بازی)، `manifest.webmanifest`، `sw.js` (حالت آفلاین)، و آیکون‌ها (icon.svg، چند PNG و apple-touch-icon.png).
همه‌ی فایل‌ها باید کنار هم، در ریشه‌ی سایت قرار بگیرند.

## انتشار روی GitHub Pages
1. مخزن تازه‌ای با نام پیشنهادی `shadow-archive` بساز و همه‌ی فایل‌ها را در ریشه آپلود کن.
2. Settings ← Pages ← Source: `Deploy from a branch` ← `main` و `/ (root)`.
3. آدرس `https://USERNAME.github.io/shadow-archive/` فعال می‌شود (HTTPS خودکار است).

## انتشار روی Cloudflare Pages
1. Workers & Pages ← Create ← Pages ← Connect to Git (یا Upload assets).
2. Framework preset: `None`، Build command: خالی، Output directory: `/`.
3. بعد از Deploy آدرس `https://NAME.pages.dev` ساخته می‌شود.

## نصب روی دستگاه
- **اندروید (Chrome):** دکمه‌ی «📲 نصب بازی» در صفحه‌ی اصلی ظاهر می‌شود و بعد از نصب با انیمیشن محو می‌شود؛ یا منوی مرورگر ← Install app.
- **کامپیوتر و لپ‌تاپ (Chrome/Edge):** آیکون نصب کنار نوار آدرس یا همان دکمه‌ی داخل بازی.
- **آیفون (Safari):** Share ← Add to Home Screen (آیفون دکمه‌ی خودکار ندارد).
- نصب فقط روی HTTPS یا localhost کار می‌کند، نه با باز کردن مستقیم فایل.

## نکات
- بعد از هر تغییر در فایل‌ها، عدد `CACHE` در `sw.js` را بالا ببر تا کاربران نسخه‌ی جدید بگیرند.
- پیشرفت در `localStorage` همان دستگاه ذخیره می‌شود.
- پرونده‌ها با مولدی ساخته می‌شوند که یکتایی جواب هر پرونده را خودکار راستی‌آزمایی می‌کند.
