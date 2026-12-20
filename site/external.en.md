# First external LiveKit

A · Web + Core + SQLite → B · LiveKit + TURN

## Prepare two fresh hosts

Point chat.example.org to A and media.example.org to B. Both need public IPv4, Linux, sudo, curl, Docker Compose v2 and TCP 80/443. On B also open TCP 7881 and UDP 3478, 40000–40999 and 50000–50100. Replace example domains everywhere.

## Install Core on A

Choose 2, Local web 1 and Local LiveKit 0. Enter chat.example.org and an owner name. Read the initial login with sudo /opt/tiscord-deploy/manage credentials. Confirm that chat and /admin/ open. The media destination is configured next.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## Install media on B

Run the same installer on B and choose 4. Set the API to https://chat.example.org and the LiveKit hostname to media.example.org. Read the connection details privately with sudo /opt/tiscord-livekit/manage credentials.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## Set the default on A

On A open /admin/#config → Voice & LiveKit. Save LIVEKIT_URL as wss://media.example.org and LIVEKIT_HTTP_URL as https://media.example.org. Copy LIVEKIT_API_KEY and LIVEKIT_API_SECRET from B. Keep a private record of previous values. Restart Core during maintenance. This changes the default for private calls too.

```sh
sudo sh -c 'cd /opt/tiscord-deploy && docker compose restart tiscord'
sudo /opt/tiscord-deploy/manage check
```

## Verify or revert

On two networks join the same channel, speak and test a screen with sound. Check RoomService and the last webhook. If pairing fails, check HTTPS from A to B and from B to A, the key pair and DNS. Restore previous values and restart Core to revert. Register additional countries under Nodes & Voice using separate credentials.
