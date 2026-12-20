# وب و سرور جدا

app.example.org  →  api.example.org  →  SQLite

## انتخاب میزبان‌ها

برای سرور اصلی رکوردهای api.example.org و lk.api.example.org را بساز و app.example.org را به میزبان وب وصل کن. دامنه‌های نمونه را عوض کن. هر دو ماشین TCP روی 80 و 443 می‌خواهند. پورت‌های اضافهٔ مدیا فقط روی میزبان مدیا لازم‌اند.

## روی سرور اصلی تازه

گزینهٔ ۲، وب محلی ۰ و LiveKit محلی ۱ را انتخاب کن. نام api.example.org و نشانی دقیق وب https://app.example.org را وارد کن و دامنهٔ پیشنهادی مدیا را بپذیر. برای ماشین سوم LiveKit محلی را ۰ بگذار و مقصد پیش‌فرض را طبق راهنمای مدیا ثبت کن. برای نصب EZ موجود این مرحله را رد کن.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## انتقال وب از نصب EZ موجود

فقط برای نصب قبلی EZ، ابتدا بکاپ بگیر و در زمان نگهداری آدرس وب جدید را مجاز کن. API دوباره اجرا می‌شود. دامنهٔ قبلی API، فضای داده و کلیدها را نگه دار.

```sh
sudo /opt/tiscord-deploy/manage web-origin https://app.example.org
```

## روی ماشین وب

گزینهٔ ۳ را بزن. آدرس HTTPS سرور اصلی و نام دامنهٔ وب app.example.org را وارد کن. نصاب دسترسی مرورگر (CORS) را بررسی می‌کند. دیتابیس، توکن ربات و کلید LiveKit روی این ماشین لازم نیست.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## آزمایش اتصال

فرمان را روی میزبان وب اجرا کن. در وب جدید وارد شو، فایل کوچکی بفرست و صفحه را تازه کن. برای دسکتاپ آدرس API را بده. برای بازگشت به EZ، وب قبلی را باز کن و روی سرور اصلی sudo /opt/tiscord-deploy/manage web-origin off را اجرا کن.

```sh
sudo /opt/tiscord-deploy/manage check
```
