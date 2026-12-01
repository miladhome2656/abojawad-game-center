# MILAD GAME CENTER — بسته آماده انتشار Netlify

## محتویات بسته
- `public/index.html`: صفحه ثبت درخواست رزرو
- `public/admin.html`: پنل مدیر، مناسب موبایل و رایانه
- `public/_redirects`: مسیر کوتاه `/admin` به صفحه مدیریت
- `netlify/functions/orders.mts`: ایجاد، مشاهده و تغییر وضعیت سفارش‌ها
- `netlify/functions/prices.mts`: خواندن و تغییر تعرفه ساعتی
- `netlify/functions/receipt.mts`: نمایش رسید فقط برای مدیر
- `netlify/functions/health.mts`: بررسی فعال بودن توابع و ثبت بودن رمز، بدون افشای خود رمز
- `netlify.toml` و `package.json`: تنظیمات انتشار و وابستگی‌ها

## نکتهٔ امنیتی رمز مدیر
رمز مدیریت در فایل خصوصی جداگانهٔ `ADMIN_PASSWORD_PRIVATE.txt` نگهداری می‌شود. این فایل را داخل ZIP، GitHub، Claude یا پوشهٔ عمومی سایت قرار نده. مقدار آن فقط باید در Netlify در متغیر محیطی زیر ذخیره شود:

- **Key:** `ADMIN_PASSWORD`
- **Value:** مقدار موجود در فایل خصوصی رمز
- **Scope:** Functions یا All
- **Context:** Production (یا همهٔ contextهای موردنیاز)

## انتشار روی همان پروژه Netlify
1. ZIP را استخراج کن؛ ساختار پوشه‌ها را تغییر نده. فایل‌های `netlify.toml`، `package.json`، پوشه‌های `public` و `netlify` باید در ریشهٔ مخزن باشند.
2. محتوای پروژه را در مخزن Git متصل به همان سایت Netlify جایگزین کن. مخزن را خصوصی نگه دار. فایل رمز خصوصی را وارد مخزن نکن.
3. در Netlify از **Project configuration → Environment variables**، متغیر `ADMIN_PASSWORD` را با مقدار فایل خصوصی ایجاد یا اصلاح کن. مطمئن شو برای Functions و محیط Production فعال است.
4. یک Deploy تازه از شاخهٔ Production انجام بده؛ تغییر متغیر محیطی بدون Deploy تازه روی توابع فعال نمی‌شود.
5. پس از Deploy، این مسیرها را آزمایش کن:
   - `/api/health` باید JSON شامل `ok: true` و `functions: "online"` نشان بدهد.
   - `/api/prices` باید JSON تعرفه را برگرداند.
   - `/admin` یا `/admin.html` صفحه ورود مدیر را باز می‌کند.
   - `/api/orders` بدون رمز باید پاسخ 401 بدهد؛ این رفتار طبیعی است و یعنی حفاظت فعال است.
6. در `/admin` رمز را وارد کن. اگر اشتباه باشد پیام رمز نادرست می‌بینی؛ اگر در Netlify ثبت نشده باشد پیام جداگانهٔ `ADMIN_PASSWORD` می‌بینی؛ اگر توابع منتشر نشده باشند، خطای مسیر API نمایش داده می‌شود.

## روش انتشار مهم است
این پروژه فقط HTML نیست؛ توابع Netlify و Netlify Blobs دارد. Drag & Drop سادهٔ فایل HTML برای راه‌اندازی کامل کافی نیست. پروژه را از Git متصل به Netlify منتشر کن یا از Netlify CLI با وابستگی‌های نصب‌شده استفاده کن.

## کنترل سریع بعد از انتشار
در صورت نمایش خطا، ابتدا `/api/health` را باز کن. اگر 404 بود یعنی توابع همراه Deploy منتشر نشده‌اند. اگر `adminConfigured` برابر `false` بود، متغیر `ADMIN_PASSWORD` در Netlify تنظیم نشده یا برای Functions در دسترس نیست. اگر این مقدار `true` بود ولی ورود 401 داد، رمز واردشده با مقدار ذخیره‌شده یکسان نیست.
