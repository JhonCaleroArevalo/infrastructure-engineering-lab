# ct-app-jellyfin — Jellyfin and Media Stack

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Docker Compose host for Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, and FlareSolverr.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT104 |
| Operating system | Ubuntu |
| Documented state and date | Running · 17 November 2026 |
| CPU allocation | 2 cores |
| RAM limit | 8 GiB |
| Root filesystem | 25 GiB |
| Root storage | System SSD LVM-thin (local-lvm) |
| LXC privileges | Unprivileged |
| LXC features | nesting, keyctl |
| Proxmox vNIC firewall flag | Enabled in configuration |
| Bridge | vmbr1 |
| VLAN and segment | VLAN 20 · Applications |
| Automatic startup | Enabled in the recorded baseline |

## Runtime and services

The seven Docker workloads use a shared media bridge. Their published endpoints and application roles are documented in the [media stack](../../04-services/media/jellyfin.md) and [Docker inventory](../../03-security/docker-networking.md).

## Persistence and recovery

Media data is supplied through a Proxmox host bind mount. The media data and the UrBackup repository volume share a physical storage dependency. [Storage and recovery](../../06-backup-recovery/backups.md).

## Operational integrations

Internal and public Jellyfin access are described in the [publication case study](../../08-case-studies/service-publication.md). Wazuh Agent is recorded on this guest. The [control matrix](../../03-security/controls-matrix.md) and [Docker inventory](../../03-security/docker-networking.md) retain the separate host and Docker filtering contexts.

## Service filtering

Current input, forward, and output policies are DROP with explicit workload permissions. Docker services use static addresses retaining their earlier dynamic values. Docker userland proxy is disabled; restored NAT rules deliver published traffic through the service-specific forwarding policy. [Docker hardening](../../03-security/docker-networking.md) · [Control matrix](../../03-security/controls-matrix.md).
