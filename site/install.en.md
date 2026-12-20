# One server with EZ Mode

One VPS  ·  Web + Core + SQLite + LiveKit + TURN

## Prepare a fresh machine

Use a fresh Linux VPS with public IPv4, sudo, Bash, curl and Docker Compose v2. On apt systems the installer can install Docker. If you already have /opt/tiscord, keep its existing CLI and back up before migrating.

## Set DNS and open ports

Point two DNS-only A records at your IP, for example chat.example.org and lk.chat.example.org. Alternatively leave the hostname blank for sslip.io. Allow TCP 80, 443, 7881 and UDP 3478, 40000–40999, 50000–50100 on both host and provider firewalls.

## Choose 1 in the installer

Run this on the VPS. Accept EZ Mode with Enter, enter the chat hostname without https:// and choose an owner username. Wait for the HTTPS and service checks to finish.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## Sign in as owner

Read the generated login in a private terminal. Open the printed HTTPS address for chat and add /admin/ for administration. Store the password privately.

```sh
sudo /opt/tiscord-deploy/manage credentials
```

## Verify the first call

Run the check, then use Copy Invite Link to invite a second device on another network. Test two-way speech, camera and Watch with shared audio. A successful health check alone cannot verify UDP through your firewall.

```sh
sudo /opt/tiscord-deploy/manage check
```
