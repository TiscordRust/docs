# Screen sharing on LiveKit

[Join a call](site/join.en.md) · [تنظیم ریجن](site/voice.fa.md) · [Regional setup](site/voice.en.md)

Join a channel, select **Share screen**, choose a quality and frame rate, then select a tab, window or display. Enable shared audio in the picker where available. Other participants select **Watch**. Stop sharing with the in-call button or the system indicator. The microphone stays connected.

The selected LiveKit room carries microphone, camera, screen video and screen audio. Core signs the join grant and handles permissions and webhooks. It does not relay these tracks. Direct calls use the default LiveKit destination. Uploads and recorded messages still use Core.

![Example of a pinned room](screenshots/channel-routing.png)

## Privacy and troubleshooting

- Watch controls playback. Any authorized subscriber in the room can request tracks. Ordinary WebRTC calls require a trusted media operator. Use an end-to-end encrypted room for confidentiality from that operator.
- Hide notifications and check the chosen surface before publishing. Sharing a display grants no keyboard or mouse control.
- On a new Core, use the current web app or a desktop build with [client #50](https://github.com/TiscordRust/client/pull/50). Older servers may use the [legacy gateway](RUSTDESK_SCREEN_SHARE.md).
- If system audio is missing, try sharing a browser tab with audio enabled. OS and browser support vary. For dropped frames, try 720p at 15 fps. Restart the share to increase quality.
- If chat works but calls fail, verify the media hostname, firewall and last signed webhook in the [media guide](site/voice.en.md).

## اشتراک صفحه

وارد کانال شو، اشتراک صفحه را بزن و کیفیت و منبع تصویر را انتخاب کن. اگر مرورگر اجازه می‌دهد صدای تب را هم فعال کن. بیننده با Watch تصویر و صدا را دریافت می‌کند. خاموش کردن اشتراک، میکروفون را قطع نمی‌کند.

تصویر و صدا از همان نود کانال می‌گذرند. Watch ابزار انتخاب پخش است و دسترسی اعضای مجاز را محدود نمی‌کند. برای محرمانگی در برابر اپراتور مدیا از اتاق رمزنگاری سرتاسری استفاده کن. برای عیب‌یابی [راهنمای اتصال](site/join.fa.md) و [تنظیم نود](site/voice.fa.md) را بخوان.
