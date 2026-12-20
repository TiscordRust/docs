# Standalone Music Bot

[English](site/music.en.md) · [فارسی](site/music.fa.md)

![Local test bot connected to one community](screenshots/music-console.png)

Tiscord hosts the player panel and checks membership, roles and app permissions. The [standalone Rust music bot](https://github.com/TiscordRust/tiscord-music-bot) owns its database, search, playlists, queue and audio cache. It can run on a separate machine with outbound HTTPS and WebSocket access.

1. Deploy a Tiscord build with the music bridge. Open **Bot Apps / Bots & Apps / My Bot Accounts**, create a dedicated account, save the one-time token and click **Link music only**. You must own the bot and have Manage Server permission.
2. In the bot repository copy `.env.example` to `.env`. Set `TISCORD_URL` to the server origin without `/api`, set `TISCORD_BOT_TOKEN` and choose a strong `MUSIC_BOT_ADMIN_PASSWORD`.
3. Run `docker compose up -d --build` from the bot repository. For the optional YouTube sidecar set `TISCORD_YTDLP_SIDECAR_URL=http://ytdlp-sidecar:8096` and run `docker compose --profile youtube up -d --build`.
4. Check the bridge in the bot console at `http://localhost:8095` and launch Music Player in Tiscord. Reverse proxies must support upgrades at `/api/bots/music-bridge` and streaming POST bodies at `/api/bots/music-bridge/streams/*`.

Each community can link one player. After upgrading, explicitly link the player even if it was previously invited. Use **Disconnect player** to revoke access before replacing it. The service receives music searches, queue, requester details and audio. It does not need chat membership, key admission or a LiveKit token. Music uses HTTPS and WSS separately from end-to-end encrypted chat. Rotating a token disconnects its bridge. Update the bot environment and recreate its container to reconnect.

Back up the node before upgrading. Existing queues, playlists, cache files and resolver secrets stay on the old installation. The external service starts with its own data and requires separate provider configuration. Tiscord retains the DJ role.

To run the integration test, set `TISCORD_MUSIC_BOT_BIN` to the absolute path of the compiled bot and run `cargo test -p tiscord-server music_bot_dj -- --ignored`. It starts a temporary local server and bot and checks playback with a local cache fixture.
