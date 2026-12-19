# Tiscord documentation

Start with the [desktop downloads](https://github.com/TiscordRust/client/releases/latest) or [install a server](https://github.com/TiscordRust/server#install-the-stable-release).

## Operations

- [Installation and Docker Compose](https://github.com/TiscordRust/server#quick-start-docker-compose)
- [Primary, edge, replica and hybrid nodes](NODE_ARCHITECTURE.md)
- [Administration, access and recovery](SUPERADMIN_PANEL.md)
- [Standalone music bot](MUSIC_BOT.md)
- [Screen sharing and RustDesk](RUSTDESK_SCREEN_SHARE.md)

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
