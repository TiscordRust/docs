# Backup and updates

Check → Backup → Update → Verify

## Identify your installation

These commands apply to /opt/tiscord-deploy on Core and web hosts. For /opt/tiscord use the older tiscord CLI. For a dedicated media host use /opt/tiscord-livekit/manage. Check current services before changes.

```sh
sudo /opt/tiscord-deploy/manage status
```

## Make a private backup

Run this on Core while the API is running. It briefly stops the API and saves data.tar.gz, configuration and secrets. Encrypt the whole printed folder before copying it off the host. Back up separate web and media settings independently.

```sh
sudo /opt/tiscord-deploy/manage backup
```

## Rehearse recovery

Use an isolated test machine with Docker and the same image versions. In a private copy of the backup directory, inspect the archive and unpack it into an empty test volume. Verify tiscord.db and uploads. Mount it at /data in an isolated copy of Core with the saved keys. Check login, messages and downloads before any cutover. Never attach two writers to one database.

```sh
sudo bash -eu -c '
tar -tzf data.tar.gz >/dev/null
vol=$(docker volume create)
echo "$vol"
docker run --rm -i --network none -v "$vol:/data" alpine:3.22 tar xzf - -C /data < data.tar.gz
docker run --rm --network none -v "$vol:/data:ro" alpine:3.22 test -s /data/tiscord.db
'
```

## Update the clients first

Record working image versions. Update desktop clients and run the web command only where web is installed. Older clients need an update to share screens on the new server.

```sh
sudo /opt/tiscord-deploy/manage update web
```

## Update Core and verify

During maintenance update Core. For local media run manage update livekit separately after calls finish. On a dedicated node use sudo /opt/tiscord-livekit/manage update. Test login and a call. If a check fails, inspect manage logs and restore a matching backup if a database migration prevents rollback.

```sh
sudo /opt/tiscord-deploy/manage update server
sudo /opt/tiscord-deploy/manage check
```
