# Separate web and Core

app.example.org  →  api.example.org  →  SQLite

## Choose the hosts

Create DNS records for api.example.org and lk.api.example.org on the Core host and app.example.org on the web host. Replace the examples throughout. Both need TCP 80 and 443. Only the media host needs the additional media ports.

## On a fresh Core host

Choose 2, set Local web to 0 and Local LiveKit to 1. Enter api.example.org and the exact web origin https://app.example.org. Accept the proposed media hostname. For a third machine choose Local LiveKit 0 and follow the media guide to register a default node. Skip this step for an existing EZ installation.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## Moving an existing EZ installation

Only on an existing EZ host, back up first and allow the new web origin during a maintenance window. This restarts the API. Keep the existing API hostname, data volume and keys.

```sh
sudo /opt/tiscord-deploy/manage web-origin https://app.example.org
```

## On the web machine

Choose 3, supply the existing HTTPS API address and app.example.org as the web hostname. The installer checks browser permissions (CORS). No database, bot token or LiveKit secret belongs here.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## Check the connection

Run the check on the web host. Sign in at the app URL, upload a small file and reload. Desktop uses the API address. For an EZ rollback, return to the original web address and run sudo /opt/tiscord-deploy/manage web-origin off on Core.

```sh
sudo /opt/tiscord-deploy/manage check
```
