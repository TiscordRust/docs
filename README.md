# Tiscord documentation

[Website](https://tiscordrust.github.io/#/en/home) · [انتخاب روش نصب](https://tiscordrust.github.io/#/fa/host) · [Downloads](https://github.com/TiscordRust/client/releases/latest)

| Goal | English | فارسی |
| --- | --- | --- |
| Join an existing server | [Desktop and browser](site/join.en.md) | [ورود و تماس](site/join.fa.md) |
| One Linux VPS | [EZ Mode](site/install.en.md) | [نصب آسان](site/install.fa.md) |
| Different web and API hosts | [Split deployment](site/split.en.md) | [جداسازی وب](site/split.fa.md) |
| Web and Core together, media elsewhere | [First external LiveKit](site/external.en.md) | [اولین نود مستقل](site/external.fa.md) |
| Grow an EZ deployment | [Staged migration](site/move.en.md) | [مهاجرت تدریجی](site/move.fa.md) |
| One or more countries | [Media nodes](site/voice.en.md) | [نودهای مدیا](site/voice.fa.md) |
| Maintain a deployment | [Backup and updates](site/care.en.md) | [بکاپ و ارتقا](site/care.fa.md) |
| Add playback | [Music bot](site/music.en.md) | [ربات موسیقی](site/music.fa.md) |

![Pin a channel to one region in the owner console](screenshots/channel-routing.png)

New installations use [Deploy](https://github.com/TiscordRust/deploy). For an existing installation under /opt/tiscord keep its original CLI and [migration guide](https://github.com/TiscordRust/server/blob/main/deploy/CORE.md).

## Operations

- [Installation and Docker Compose](https://github.com/TiscordRust/server#quick-start-docker-compose)
- [Primary, edge, replica and hybrid nodes](NODE_ARCHITECTURE.md)
- [Administration, access and recovery](SUPERADMIN_PANEL.md)
- [Standalone music bot](MUSIC_BOT.md)
- [Screen sharing and call privacy](SCREEN_SHARE.md)

## Moving from the original repository

The original repository now hosts the [client](https://github.com/TiscordRust/client). Desktop releases and update metadata moved with it. For servers, back up your deployment and run the [current server installer](https://github.com/TiscordRust/server#install-the-stable-release) against the existing installation directory. The installer recognizes the original HTTPS remote and floating image tags. Custom remotes and pinned images require an explicit choice of version. Keep the existing Compose project name, data volumes and environment file.

## Engineering

See the [shared project roadmap](ROADMAP.md) for milestones and component ownership.

- [Development, testing and releases](DEVELOPMENT.md)
- [Encryption design](T01_E2EE_EVOLUTION.md)
- [Multi-device history](T02_MULTI_DEVICE_HISTORY.md)
- [Storage and scale](T03_STORAGE_AND_SCALE.md)
- [Compression](T04_COMPRESSION.md)
- [Native mobile](T05_NATIVE_MOBILE.md)
- [Windows capture](V04_WINDOWS_CAPTURE.md)
- [Selective capture](V05_SELECTIVE_CAPTURE.md)
- [Screenshots](screenshots)

These design documents include proposals and work in progress. For shipped desktop builds see the [release history](https://github.com/TiscordRust/client/releases).
