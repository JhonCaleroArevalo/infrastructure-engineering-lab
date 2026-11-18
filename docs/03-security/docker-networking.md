# Docker Deployment and Publication Inventory

[Documentation index](../README.md)

## Deployment coverage

These five LXC guests have recorded Docker workloads. CT107 runs cloudflared as a systemd service.

| Host | Segment | Workloads | Recorded connectivity | Backend/chain verification |
|---|---|---|---|---|
| CT104 — ct-app-jellyfin | Applications | Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, FlareSolverr | Shared Docker bridge, published TCP/UDP endpoints, media bind mount | DNAT and iptables Docker jumps recorded |
| CT106 — ct-infra-npm | Internal services | Nginx Proxy Manager | Published web/TLS/admin endpoints on guest IPv4 bindings | Effective daemon firewall backend Not verified |
| CT108 — ct-infra-npm-public | Public-service segment | Nginx Proxy Manager | Published endpoints bound to its designated guest address | Effective daemon firewall backend Not verified |
| CT109 — ct-infra-dashboard | Internal services | Prometheus, Grafana Enterprise, PVE Exporter | Prometheus/Grafana publication, exporter bound to guest loopback | Network topology and complete rule paths Not verified |
| CT111 — ct-app-stirling | Applications | Stirling-PDF | Published application endpoint | Additional host output chain recorded, combined processing Not verified |

The media bridge prefix is documented in the [segment table](../02-networking/routing-nat.md). Other bridge CIDRs, runtime versions, and immutable image digests are Not verified. The media and metrics inventories contain mutable `latest` tags.

## Firewall backend scope

The iptables backend uses chains including DOCKER-USER and DOCKER-FORWARD. Docker's native nftables backend has a different rule structure and does not create the same DOCKER-USER jump. Rules displayed through nftables can also be iptables-nft compatibility rules. Seeing nft output alone cannot identify the daemon's selected backend. [Docker iptables](https://docs.docker.com/engine/network/firewall-iptables/), [Docker nftables](https://docs.docker.com/engine/network/firewall-nftables/).

CT104 has a recorded iptables FORWARD DROP policy with jumps to DOCKER-USER and DOCKER-FORWARD. Its `inet filter` forward policy is recorded separately as ACCEPT. These observations apply to CT104.

## Publication modes

Published-port DNAT sends traffic into forwarding and container delivery. A userland proxy uses local sockets and a second connection. Direct bridge communication uses container destinations. Host INPUT policy covers local delivery, while published-container traffic must be evaluated in its actual path.

```mermaid
flowchart LR
    C["Routed client or reverse proxy"] --> H["Docker host endpoint"]
    H --> N["Recorded DNAT path"]
    N --> F["Host forwarding policies"]
    F --> B["Docker bridge"]
    B --> A["Application container"]
```

This is a representative DNAT path for the media case. [Packet-flow detail](../02-networking/packet-flows.md#f--representative-packet-flow--docker-port-publication).
