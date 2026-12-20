# Migrate from EZ Mode

EZ → Core + Web → Core + Web + Regional media

## Protect the original host

This path is for an existing EZ installation. Keep its hostname, database, Docker project, upload volume and encryption keys. Save the original image tags and DNS records. Back up on Core and keep an encrypted copy off-host.

```sh
sudo /opt/tiscord-deploy/manage backup
```

## Move one call first

Use Media nodes and regions to add one host in each new country. Keep the existing default. Assign only Frankfurt to a test channel and a different node to another. Wait for old calls to end. Join both channels, verify selected regions, traffic samples if available, and room counts.

## Test capacity and isolation

On test nodes only, set capacity to one room and try a second channel on the same node. Check the capacity reason in Route preview. On an isolated test host run sudo /opt/tiscord-livekit/manage stop, verify chat and the other call continue, then run sudo /opt/tiscord-livekit/manage start. Restore the original limit. Never run this drill during live community calls.

```sh
sudo /opt/tiscord-livekit/manage status
```

## Move the browser app

Point app.example.org to the new web host, allow its origin on Core with the command below and install option 3 there. Give it the original Core HTTPS address. On the new web address test sign-in, session renewal, live messages, reconnect, upload and download. Desktop clients keep the existing Core URL.

```sh
sudo /opt/tiscord-deploy/manage web-origin https://app.example.org
```

## Roll back independently

If web fails, direct users to the original address and remove the staged origin on Core. For media, restore Default on the channel, drain the regional node and wait for active rooms to finish. No account import is required.

```sh
sudo /opt/tiscord-deploy/manage web-origin off
```
