# Infrastructure and Network Engineering — jaclab

A professional infrastructure engineering portfolio documenting the architecture, virtualization, network segmentation, service delivery, and security operations of a personal lab.

[Documentation](docs/README.md) · [Service catalog](docs/04-services/service-catalog.md) · [VPN routing case study](docs/08-case-studies/vpn-routing.md) · [Service publication case study](docs/08-case-studies/service-publication.md)

## Project

I run jaclab on a Lenovo ThinkStation P300 using Proxmox VE, a virtualized pfSense router, Linux virtual machines, and unprivileged LXC containers. The design separates infrastructure services, applications, ERP, internal reverse proxying, and public service delivery into dedicated network segments.

The documentation follows traffic across bridges, routing tables, stateful filtering, Linux network namespaces, and application upstream connections. Representative packet flows reference complete service and control matrices.

## Engineering areas

| Area | Implementation | Documentation |
|---|---|---|
| Network architecture | Native LAN, five operational VLANs, static routes, aggregate discard route, and WAN NAT | [Virtual network](docs/01-infrastructure/proxmox-network.md) · [Routing](docs/02-networking/routing-nat.md) |
| Virtualization | Four KVM VMs and eight unprivileged LXC containers with workload-specific resources and storage | [Proxmox inventory](docs/01-infrastructure/proxmox-inventory.md) |
| Segmentation | pfSense interface policies and role-based service access | [Connectivity matrix](docs/02-networking/connectivity-matrix.md) |
| Remote access | WireGuard on a Linux VM, routed client traffic, and an explicit return path through pfSense | [VPN case study](docs/08-case-studies/vpn-routing.md) |
| Host security | nftables across the ten running Linux guests, Fail2Ban, and selected Wazuh agents | [Control coverage](docs/03-security/controls-matrix.md) |
| Container networking | Five Docker deployments with distinct publication and filtering contexts | [Docker networking](docs/03-security/docker-networking.md) |
| Service delivery | Pi-hole, DuckDNS, Nginx Proxy Manager (internal and public), TLS, Step-CA, and Cloudflare Tunnel | [Service catalog](docs/04-services/service-catalog.md) |
| Observability and recovery | Prometheus, Grafana, exporters, application persistence, and UrBackup components | [Operations](docs/07-operations/operations.md) · [Storage](docs/06-backup-recovery/backups.md) |

## Architecture

```mermaid
flowchart TB
    ISP["Movistar ISP router"] --- WAN["vmbr0 · physical ISP link"]
    subgraph PVE["Proxmox VE · Lenovo ThinkStation P300"]
        WAN --- PF["pfSense · vm-infra-pfsense<br/>WAN and LAN/VLAN routing"]
        PF --- LAN["vtnet1 · LAN/trunk vNIC"]
        LAN --- B["vmbr1 · VLAN-aware internal bridge"]
        B --- NATIVE["Native LAN<br/>10.0.0.1/24 gateway"]
        B --- I["VLAN 10 · Infrastructure<br/>WireGuard · Pi-hole · Step-CA<br/>Wazuh · UrBackup"]
        B --- A["VLAN 20 · Applications<br/>Nextcloud · Jellyfin · Stirling-PDF"]
        B --- E["VLAN 30 · ERP<br/>Odoo VM"]
        B --- L["VLAN 40 · Internal services<br/>NPM-local · Prometheus · Grafana"]
        B --- D["VLAN 50 · Public-service segment<br/>cloudflared · NPM-public"]
        PF -. "Planned third vNIC path" .-> M["vmbr2 · dedicated management link"]
    end
    V["WireGuard client subnet"] --- I
    C["Administrative computer"] -. "Planned · untagged physical link" .-> M
```

The WAN, native LAN, and VLAN interfaces have separate routing roles. The internal address block is `10.0.0.0/8`, while the native LAN and each VLAN use individual `/24` networks. The management network is **Planned**. Its physical and virtual attachment is covered in the [management design](docs/01-infrastructure/management-network.md).

## Platform

| Component | Recorded configuration |
|---|---|
| Host | Lenovo ThinkStation P300, Xeon E3-1226 v3, four cores and four threads, approximately 20 GB RAM |
| Virtualization | Proxmox VE with QEMU/KVM and LXC |
| Guests | Four VMs, three running, and eight running LXC containers at the recorded snapshot |
| Routing | Virtualized pfSense, PF, static routing, and WAN NAT |
| Storage | Hypervisor system storage, application storage, dedicated Nextcloud data disk, and backup volume |
| Management | Current shared ISP-side administrative connectivity and a planned dedicated management segment |

## Services

| Function | Services |
|---|---|
| Connectivity | [WireGuard](docs/04-services/connectivity/wireguard.md), [DuckDNS](docs/04-services/connectivity/duckdns.md), and [Pi-hole](docs/04-services/dns-pihole.md) |
| Applications | [Nextcloud](docs/04-services/applications/nextcloud.md), [Odoo ERP](docs/04-services/applications/odoo.md), and [Stirling-PDF](docs/04-services/applications/stirling-pdf.md) |
| Media | [Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, and FlareSolverr](docs/04-services/media/jellyfin.md) |
| Security | [Wazuh and Telegram notification design](docs/04-services/security/wazuh.md), [SSH](docs/03-security/ssh-access.md), and [Fail2Ban](docs/03-security/fail2ban.md) |
| Monitoring | [Prometheus, Grafana, PVE Exporter, and Node Exporter](docs/05-observability/monitoring.md) |
| Publication and PKI | [NPM-local and NPM-public](docs/04-services/reverse-proxy-publication.md), [Cloudflare Tunnel](docs/04-services/cloudflare-tunnel.md), and [Step-CA](docs/04-services/pki-tls.md) |
| Backup | [UrBackup Server and Client](docs/06-backup-recovery/backups.md) |

## Engineering case studies

### WireGuard routing and return traffic

The VPN endpoint and inter-VLAN router run on separate guests. The case study follows the encrypted transport, Linux forwarding, PF policy, return routing, and the additional NAT boundaries used by full-tunnel Internet traffic. [Read the case study](docs/08-case-studies/vpn-routing.md).

### Internal access and public service delivery

The publication case separates DNS resolution, TLS termination, upstream connections, and routed backend access. It covers internal Jellyfin access through `stream.andhomelab.duckdns.org` and the reported public service at `play.jacnix.lat`. [Read the case study](docs/08-case-studies/service-publication.md).

## Extending the lab

Each LXC has an [individual workload record](docs/01-infrastructure/proxmox-inventory.md#lxc-containers) linked to its service documentation. The [maintenance guide](docs/07-operations/documentation-maintenance.md) and [reusable LXC template](docs/07-operations/templates/lxc-workload.md) define how to add containers and keep network, security, monitoring, and recovery records aligned.

## Documentation status

The technical baseline was consolidated on **17 November 2026** and reviewed on **18 November 2026**, with subsequent operational confirmations. **Verified** includes recorded observations and checks I have confirmed in operation. **Implemented** identifies reported deployment with its verification scope. **Planned** identifies future architecture. **Not verified** identifies claims requiring additional records.

This public edition uses functional labels for operational host addresses and anonymizes administrative hostnames. The [documentation scope](docs/07-operations/documentation-scope.md) defines the status model and disclosure conventions.
