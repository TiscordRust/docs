# اتصال ربات موسیقی

Music bot → HTTPS + WebSocket → Core

## ساخت حساب ربات

در Bots & Apps بخش My Bot Accounts حساب بساز، توکن را خصوصی نگه دار و ربات را به یک انجمن بدون رمزنگاری سرتاسری دعوت کن. روی میزبان Docker در پوشه‌ای جدا شروع کن.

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

در پنل خصوصی ربات روی پورت 8095 وضعیت اتصال را ببین. وارد کانال صوتی شو و پنل موسیقی را امتحان کن. در صورت قطع، آدرس API، دعوت و توکن را بررسی کن. توکن لو‌رفته را فوراً عوض کن.
