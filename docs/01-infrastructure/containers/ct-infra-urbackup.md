# ct-infra-urbackup — UrBackup Server

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

UrBackup Server with documented Nextcloud client coverage. Backup membership follows the current selection and recovery scope.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT110 |
| Operating system | Ubuntu |
| Documented state and date | Running · 17 November 2026 |
| CPU allocation | 2 cores |
| RAM limit | 2 GiB |
| Root filesystem | 24 GiB |
| Root storage | Application storage |
| LXC privileges | Unprivileged |
| LXC features | nesting |
| Proxmox vNIC firewall flag | Enabled in configuration |
| Bridge | vmbr1 |
| VLAN and segment | VLAN 10 · Infrastructure |

## Runtime and services

UrBackup Server is recorded active. The [backup chapter](../../06-backup-recovery/backups.md) maintains backup selection, job and restoration statuses, and the stated recovery scope.

## Persistence and recovery

The root filesystem uses application storage. An additional 750 GiB repository volume uses media/backup storage and is recorded mounted with service ownership. That storage shares a physical dependency with the media bind mount.

## Operational integrations

The internal Nginx Proxy Manager inventory includes the UrBackup web interface. The [connectivity matrix](../../02-networking/connectivity-matrix.md) tracks client relationships, and the [control matrix](../../03-security/controls-matrix.md) tracks host security.
