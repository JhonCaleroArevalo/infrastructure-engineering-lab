# ct-app-stirling — Stirling-PDF

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Stirling-PDF application host using Docker Compose.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT111 |
| Operating system | Ubuntu |
| Documented state and date | Running · 17 November 2026 |
| CPU allocation | 2 cores |
| RAM limit | 4 GiB |
| Root filesystem | 30 GiB |
| Root storage | Application storage |
| LXC privileges | Unprivileged |
| LXC features | nesting |
| Proxmox vNIC firewall flag | Enabled in configuration |
| Bridge | vmbr1 |
| VLAN and segment | VLAN 20 · Applications |

## Runtime and services

The [Stirling-PDF chapter](../../04-services/applications/stirling-pdf.md) describes internal service access and the Docker publication context.

## Persistence and recovery

The root filesystem uses application storage. Application persistence and any backup selection are maintained with the [service chapter](../../04-services/applications/stirling-pdf.md) and [backup scope](../../06-backup-recovery/backups.md).

## Operational integrations

The internal proxy selects the PDF application's HTTP upstream, with PF authorizing the cross-zone relationship. The current filter policies are DROP with explicit service permissions. See [proxy access](../../04-services/reverse-proxy-publication.md#internal-proxy-access-matrix), [Docker networking](../../03-security/docker-networking.md), and [control coverage](../../03-security/controls-matrix.md).

## Service filtering

Current input, forward, and output policies are DROP with explicit workload permissions. Docker services use static addresses retaining their earlier dynamic values. Docker userland proxy is disabled; restored NAT rules deliver published traffic through the service-specific forwarding policy. [Docker hardening](../../03-security/docker-networking.md) · [Control matrix](../../03-security/controls-matrix.md).
