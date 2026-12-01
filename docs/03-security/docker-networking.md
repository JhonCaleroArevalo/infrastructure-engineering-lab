# Docker Service Filtering and NAT Publication

[Documentation index](../README.md) · [Security engineering](security-posture.md)

## Deployment coverage

I manually filter each service in every Docker-hosting LXC. The default forward policy is DROP, and explicit permissions admit only the destination and service ports needed for the workload.

| Docker host | Segment | Workloads | Current filtering design |
|---|---|---|---|
| CT104 — ct-app-jellyfin | Applications | Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, FlareSolverr | Static service destinations and explicit TCP/UDP permissions |
| CT106 — ct-infra-npm | Internal services | Nginx Proxy Manager | Static Docker destination and explicit web/TLS/administrative service permissions |
| CT108 — ct-infra-npm-public | Public-service segment | Nginx Proxy Manager | Static Docker destination and explicit public-proxy service permissions |
| CT109 — ct-infra-dashboard | Internal services | Prometheus, Grafana Enterprise, PVE Exporter | Individual metrics/dashboard/exporter permissions with forward DROP |
| CT111 — ct-app-stirling | Applications | Stirling-PDF | Static application destination and explicit service permission |

The same least-privilege review applies to the full Jellyfin media stack and each metrics service. Native cloudflared and Pi-hole deployments have their own host policies.

## Static service addresses

I made each Docker service address static while keeping the address it had previously received dynamically. This provides stable container destinations for precise rules in the LXC host's forward chain.

Static addressing and NAT configuration are independent changes. Static assignment stabilizes the endpoint. DNAT selects that endpoint for a published connection. The forwarding policy decides whether the translated packet may reach it.

Operational container addresses, exact allowlists, bridge configuration, and persistent assignment files remain private.

## Disabling docker-proxy and restoring NAT

Docker's userland proxy is disabled using userland-proxy=false. I restored the NAT rules used for published-port delivery and configured the host filtering around the actual forwarded path.

Nginx Proxy Manager is a separate application hosted in Docker. It continues to provide reverse proxying. The disabled component is Docker's userland proxy, docker-proxy.

A userland proxy uses host-local sockets and a separate connection. NAT publication translates the destination and forwards the packet toward the container network. Host INPUT permissions alone do not describe that forwarded delivery path. [Docker port publication](https://docs.docker.com/engine/network/port-publishing/).

## Packet path and rule matching

```mermaid
flowchart LR
    C["Authorized client or reverse proxy"] --> H["Published Docker host endpoint"]
    H --> N["DNAT<br/>Select static container destination"]
    N --> F["Host forward policy DROP<br/>Explicit destination and port permission"]
    F --> B["Docker bridge"]
    B --> A["Specific application container"]
```

Forward-chain matching must use the address and port visible at the selected hook. After DNAT, the destination is the container endpoint; matching the original published destination requires connection-tracking context where supported. Source policy, connection state, destination, protocol, and port belong to the relevant packet path. [Docker firewall processing](https://docs.docker.com/engine/network/firewall-iptables/).

For a reverse-proxied request, the backend connection originates from NPM. The original VPN client is authorized at the [NPM access list](npm-access-control.md), and the proxy-to-backend connection is separately admitted by the host policy.

## Linux and Docker rule contexts

The confirmed Linux filter policies are DROP on input, forward, and output across the VM/LXC fleet. The exceptions are workload-specific rather than broad forwarding acceptance.

Docker's own rules and the Linux host filter have distinct chain contexts. The iptables backend uses chains such as DOCKER-USER and DOCKER-FORWARD. Docker's native nftables backend has a different structure. An nftables listing can include iptables-nft compatibility rules, so backend choice is documented separately from the manually confirmed service filtering. [Docker iptables backend](https://docs.docker.com/engine/network/firewall-iptables/) · [Docker nftables backend](https://docs.docker.com/engine/network/firewall-nftables/).

The media bridge prefix remains in the [segment table](../02-networking/routing-nat.md). The older media and metrics image inventories contain mutable latest tags; they describe deployment selections rather than immutable build digests.

## Implementation record

The current default-deny filtering, disabled userland proxy, restored NAT publication, and static service assignments are confirmed by my operational report of 30 November 2026. This update supersedes earlier public chain-policy snapshots.

[Host control matrix](controls-matrix.md) · [Packet-flow detail](../02-networking/packet-flows.md#f--representative-packet-flow--docker-port-publication)
