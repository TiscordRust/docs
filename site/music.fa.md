# اتصال ربات موسیقی

Music bot → HTTPS + WebSocket → Core

## ساخت حساب ربات

در بخش My Bot Accounts حساب ربات را بساز و توکن را محرمانه نگه دار. با دسترسی Manage Server برای ربات خودت Link music only را بزن. بعد از ارتقا یک بار این اتصال را انجام بده. سرور و ربات جست‌وجو، مشخصات درخواست‌کننده، صف و صدای موسیقی را می‌بینند. کلیدهای چت و تماس به ربات داده نمی‌شوند.

```sh
git clone https://github.com/TiscordRust/tiscord-music-bot.git
cd tiscord-music-bot
cp .env.example .env
chmod 600 .env
```

## تنظیم اتصال

در فایل ‎.env برای TISCORD_URL نشانی HTTPS سرور اصلی بدون ‎/api، برای TISCORD_BOT_TOKEN توکن ربات و برای MUSIC_BOT_ADMIN_PASSWORD رمز یکتا وارد کن. پورت مدیریت را عمومی نکن.

```sh
docker compose up -d --build
docker compose ps
```

## پخش آزمایشی

در پنل خصوصی ربات روی پورت 8095 وضعیت اتصال را ببین. وارد کانال صوتی شو و پنل موسیقی را امتحان کن. در صورت قطع، آدرس API، اتصال ربات و توکن را بررسی کن. برای لغو دسترسی از Disconnect player استفاده کن. توکن لو‌رفته را فوراً عوض کن.
