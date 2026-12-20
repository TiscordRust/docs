# Add a voice region

Tiscord API → Room policy → Local LiveKit / Regional LiveKit

## Prepare another machine

Start with a working installation and a test channel. On a second clean Linux VPS use the same firewall rules as the single VPS guide. Keep TCP 7880 private. Point lk.ir.example.com directly at the new host. Allow outbound HTTPS to the main server for webhooks.

## Deploy an edge over SSH

Run on the second host only, substituting both domains. Review the script before running as root. Expect edge, LiveKit and Caddy without another Tiscord database. Installation alone sends no rooms here.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/server/main/install.sh -o install.sh
less install.sh
sudo TISCORD_BRANCH=main TISCORD_ROLE=edge \
  TISCORD_PRIMARY_URL=https://chat.example.com \
  LIVEKIT_DOMAIN=lk.ir.example.com bash
sudo tiscord node
sudo tiscord status
```

## Route one test channel

From a client network test HTTPS below. On the main host follow Backend registry and Room policy in the linked architecture guide. Register a unique ID, region, WSS and control URLs and private credentials. Keep the local default, allow the new backend for one channel and select it in voice routing. Never expose the edge secret to clients.

```sh
curl -fsS https://lk.ir.example.com/
```

## Verify the route

Start a new call from two networks. Check the selected endpoint and two-way audio. If TLS fails check DNS and Caddy. If the route is wrong, empty the room and rejoin. Repeat with another hostname and ID for each additional country. To revert, drain the room and restore the local route. Do not assume automatic failover or that video and DMs follow this route.
