# Connect a music bot

Music bot → HTTPS + WebSocket → Core

## Create the bot account

Open Bots & Apps → My Bot Accounts. Create a bot, copy its token privately and invite it to a non-encrypted community. Use a separate working directory on a Docker host.

```sh
git clone https://github.com/TiscordRust/tiscord-music-bot.git
cd tiscord-music-bot
cp .env.example .env
chmod 600 .env
```

## Configure the connection

Edit .env and set TISCORD_URL to the HTTPS API origin without /api, TISCORD_BOT_TOKEN to the bot token and MUSIC_BOT_ADMIN_PASSWORD to a unique password. Keep the admin port private.

```sh
docker compose up -d --build
docker compose ps
```

## Play a test track

Check bridge status in the private bot console on port 8095. Join a voice channel and try the music panel. If disconnected, verify the API address, invitation and token. Rotate exposed tokens immediately.
