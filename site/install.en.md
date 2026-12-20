# Install on one VPS

HTTPS → Caddy → Web + API + SQLite + LiveKit

## Prepare a clean Linux VPS

Use x86_64 or arm64, a public IPv4, SSH, sudo, Bash and curl. Take a snapshot first. Allow TCP 80, 443, 7881 and UDP 50000–50100 on both host and provider firewalls. Keep SSH available. For your own domain point chat.example.com and lk.chat.example.com to the same IP with DNS-only A records. Replace all examples with your own names.

## Inspect the installer over SSH

On the VPS in an empty directory, review the stable script, press q to leave the viewer and preview the deployment. Expect a plan without changes to services.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/server/main/install.sh -o install.sh
less install.sh
bash install.sh --plan
```

## Install the full stack

On the same VPS run the command below. Press Enter for Standalone Server and Enter again for automatic HTTPS via sslip.io, or choose 2 for your own domains. Set the owner username. Leave the password blank to generate one and store it privately. Docker Compose starts the services.

```sh
sudo TISCORD_BRANCH=main bash install.sh
```

## Verify HTTPS and sign in

On the VPS substitute the printed URL below. Expect running services and JSON. Open that HTTPS URL in your browser and sign in as owner. Append /admin/ for administration. If needed, sudo tiscord info displays initial credentials in a private terminal. Never share its output.

```sh
sudo tiscord status
curl -fsS https://chat.example.com/api/node/info
```

## Invite a second person

Create a community via Create or Join Server. Right-click its icon and select Copy Invite Link. Send it privately. Ask someone on another network to join with a separate account. Exchange a live message and a small upload, then join the same voice channel, grant microphone permission and verify speech in both directions.

## Diagnose or roll back

On the VPS inspect logs. For TLS errors check both DNS records and ports 80/443. If messages need a refresh, check WebSocket forwarding on /ws. For silent calls verify the LiveKit hostname, UDP range and TCP 7881. To undo a fresh install restore the pre-install snapshot before accepting user data.

```sh
sudo tiscord logs tiscord
sudo tiscord logs livekit
sudo tiscord logs caddy
```
