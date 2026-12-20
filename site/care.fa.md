# بکاپ و به‌روزرسانی

Check → Backup → Update → Verify

## تشخیص محل نصب

این فرمان‌ها برای ‎/opt/tiscord-deploy روی سرور اصلی و وب هستند. برای ‎/opt/tiscord از ابزار قبلی tiscord و برای نود مستقل از ‎/opt/tiscord-livekit/manage استفاده کن. اول سرویس‌های فعلی را ببین.

```sh
sudo /opt/tiscord-deploy/manage status
```

## بکاپ خصوصی

در زمان روشن‌بودن API روی سرور اصلی اجرا کن. API کوتاه‌مدت متوقف می‌شود. پوشهٔ خروجی شامل data.tar.gz، تنظیمات و کلیدهاست. کل پوشه را پیش از انتقال رمزگذاری کن. تنظیمات وب و نودهای جدا را هم جداگانه نگه دار.

```sh
sudo /opt/tiscord-deploy/manage backup
```

## تمرین بازیابی

روی ماشین آزمایشی ایزوله با Docker و همان نسخه‌های ایمیج، وارد کپی خصوصی پوشهٔ بکاپ شو. آرشیو را بررسی و در فضای آزمایشی خالی باز کن. وجود tiscord.db و فایل‌ها را ببین. این فضا را به ‎/data سرور آزمایشی با کلیدهای قبلی وصل کن. ورود، پیام‌ها و دانلود را پیش از جابه‌جایی بیازمای. دو سرور هم‌زمان در یک دیتابیس ننویسند.

```sh
sudo bash -eu -c '
tar -tzf data.tar.gz >/dev/null
vol=$(docker volume create)
echo "$vol"
docker run --rm -i --network none -v "$vol:/data" alpine:3.22 tar xzf - -C /data < data.tar.gz
docker run --rm --network none -v "$vol:/data:ro" alpine:3.22 test -s /data/tiscord.db
'
```

## اول کلاینت‌ها را به‌روز کن

نسخه‌های فعلی ایمیج‌ها را ثبت کن. برنامه‌های دسکتاپ را به‌روز کن و این فرمان را فقط روی میزبان وب بزن. کلاینت‌های قدیمی برای اشتراک صفحه با سرور جدید نیاز به ارتقا دارند.

```sh
sudo /opt/tiscord-deploy/manage update web
```

## ارتقای سرور و بررسی

هنگام نگهداری سرور را ارتقا بده. برای مدیای محلی پس از پایان تماس‌ها جداگانه manage update livekit را بزن. روی نود مستقل sudo /opt/tiscord-livekit/manage update را اجرا کن. ورود و تماس را بیازمای. در صورت خطا manage logs را بررسی کن. اگر ساختار دیتابیس تغییر کرده، برای بازگشت از بکاپ سازگار استفاده کن.

```sh
sudo /opt/tiscord-deploy/manage update server
sudo /opt/tiscord-deploy/manage check
```
