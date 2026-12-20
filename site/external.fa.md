# اولین LiveKit مستقل

A · Web + Core + SQLite → B · LiveKit + TURN

## آماده‌سازی دو ماشین

دامنهٔ chat.example.org را به ماشین A و media.example.org را به B وصل کن. هر دو باید IPv4 عمومی، لینوکس، sudo، ابزار curl، Docker Compose نسخهٔ ۲ و TCP روی 80 و 443 داشته باشند. روی B پورت TCP شمارهٔ 7881 و UDP شمارهٔ 3478 و بازه‌های 40000 تا 40999 و 50000 تا 50100 را هم باز کن. دامنه‌ها را جایگزین کن.

## نصب سرور اصلی روی A

گزینهٔ ۲، وب محلی ۱ و LiveKit محلی ۰ را انتخاب کن. chat.example.org و نام مالک را وارد کن. اطلاعات ورود اولیه را با sudo /opt/tiscord-deploy/manage credentials ببین. چت و ‎/admin/ باید باز شوند. مقصد تماس را در مرحلهٔ بعد تنظیم می‌کنی.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## نصب مدیا روی B

روی B گزینهٔ ۴ را بزن. آدرس API را https://chat.example.org و دامنهٔ LiveKit را media.example.org بگذار. در ترمینال خصوصی با sudo /opt/tiscord-livekit/manage credentials اطلاعات اتصال را بگیر.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## اتصال مقصد پیش‌فرض به A

روی A در ‎/admin/#config بخش Voice & LiveKit را باز کن. LIVEKIT_URL را wss://media.example.org و LIVEKIT_HTTP_URL را https://media.example.org بگذار. مقادیر LIVEKIT_API_KEY و LIVEKIT_API_SECRET را از B وارد کن. مقادیر قبلی را خصوصی نگه دار، ذخیره کن و در زمان نگهداری Core را دوباره راه‌اندازی کن. این مقصد برای تماس خصوصی هم استفاده می‌شود.

```sh
sudo sh -c 'cd /opt/tiscord-deploy && docker compose restart tiscord'
sudo /opt/tiscord-deploy/manage check
```

## بررسی و بازگشت

از دو شبکه وارد یک کانال شو. صدا و تصویر صفحه را تست کن. RoomService و آخرین وب‌هوک را ببین. در صورت خطا HTTPS در هر دو جهت، کلیدها و DNS را بررسی کن. برای بازگشت مقادیر قبلی را برگردان و Core را دوباره اجرا کن. کشورهای بعدی را در Nodes & Voice با کلیدهای مجزا اضافه کن.
