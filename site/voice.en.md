# Media nodes and regions

Core → grants   ·   Clients ↔ LiveKit + TURN

## Prepare one host per location

Point a DNS-only A record at each public IPv4. Allow TCP 80, 443, 7881 and UDP 3478, 40000–40999, 50000–50100 on both firewalls. Keep 7880 private. Allow outbound HTTPS to Core for signed webhooks.

## Install on the media host

Choose 4. Enter the existing Core origin, for example https://api.example.org, and a distinct hostname such as frankfurt.example.org. Each node gets unique credentials.

```sh
curl -fsSL https://raw.githubusercontent.com/TiscordRust/deploy/main/install.sh | sudo bash
```

## Register the destination

Read the credentials privately. For a first default destination open /admin/#config on Core, set Voice & LiveKit and restart the API. EZ already has a default. For an additional region use /admin/#nodes → Add a LiveKit region. Set a unique ID, country, capacity, WSS and HTTPS endpoints, key and secret. Save and run Check connection.

```sh
sudo /opt/tiscord-livekit/manage credentials
```

## Assign a channel

In Voice routing select the node and clear Default for a fixed region. Select several allowed nodes to let the first participant decide. Save routing. An active call stays on its current node until everyone leaves. Direct and group calls use the default.

## Check media and failure behavior

Join from two networks and verify the region, two-way audio, camera and screen with sound. Check the last signed webhook and room count. If chat works but media fails, inspect DNS, UDP and NAT. TURN here uses UDP. Drain calls before maintenance. There is no automatic migration of active calls.

```sh
sudo /opt/tiscord-livekit/manage status
```
