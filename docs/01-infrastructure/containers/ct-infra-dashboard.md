# ct-infra-dashboard — Prometheus and Grafana

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Docker host for Prometheus, Grafana Enterprise, and PVE Exporter.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT109 |
| Operating system | Debian |
| Documented state and date | Running · 17 November 2026 |
| CPU allocation | 2 cores |
| RAM limit | 3 GiB |
| Root filesystem | 16 GiB |
| Root storage | Application storage |
| LXC privileges | Unprivileged |
| LXC features | nesting |
| Proxmox vNIC firewall flag | Enabled in configuration |
| Bridge | vmbr1 |
| VLAN and segment | VLAN 40 · Internal services |
| Automatic startup | Enabled in the recorded baseline |

## Runtime and services

Prometheus and Grafana have recorded guest listeners. PVE Exporter is bound to guest loopback. The [monitoring chapter](../../05-observability/monitoring.md) describes component scope, namespace considerations, and reported monitoring use.

## Persistence and recovery

The root filesystem uses application storage. Metrics retention and application persistence are documented with the [monitoring stack](../../05-observability/monitoring.md) and applicable [backup scope](../../06-backup-recovery/backups.md).

## Operational integrations

Grafana has a recorded internal Nginx Proxy Manager entry. See [proxy access](../../04-services/reverse-proxy-publication.md#internal-proxy-access-matrix), [Docker networking](../../03-security/docker-networking.md), and [control coverage](../../03-security/controls-matrix.md).

## Service filtering

Current input, forward, and output policies are DROP with explicit workload permissions. Docker services use static addresses retaining their earlier dynamic values. Docker userland proxy is disabled; restored NAT rules deliver published traffic through the service-specific forwarding policy. [Docker hardening](../../03-security/docker-networking.md) · [Control matrix](../../03-security/controls-matrix.md).
