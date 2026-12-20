# Backup and updates

Main VPS → Snapshot + data + .env → Isolated restore

## Back up the main host

On the main VPS schedule downtime. Take a full snapshot, then run the backup. It briefly stops Tiscord and prints a tar.gz path. Keep the archive and /opt/tiscord/deploy/.env separately encrypted off-host. Back up each edge configuration separately.

```sh
sudo tiscord backup
```

## Update one component

On the main VPS choose the first command for web or the second for the server. Check sudo tiscord status, login, uploads and calls after each change. If a service fails inspect sudo tiscord logs tiscord before retrying.

```sh
sudo tiscord update web
sudo tiscord update server
```

## Rehearse recovery

Restore the full snapshot to an isolated machine. Keep it disconnected from production webhooks. Verify old messages, uploads and owner access before switching traffic. Preserve new writes separately before rollback. The data archive alone does not include credentials.
