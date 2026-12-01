# ct-infra-teleport — Teleport

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Central remote administration service with Google Authenticator MFA and agent-initiated connections through NPM-local.

## Platform configuration

| Field | Confirmed configuration |
|---|---|
| Proxmox ID | CT112 |
| Platform | Proxmox LXC |
| CPU allocation | 2 vCPUs |
| RAM allocation | 1 GiB |
| Disk allocation | 16 GB |
| Network | VLAN 10 · Infrastructure |
| Update date | 30 November 2026 |

## Runtime and integrations

[Teleport service documentation](../../04-services/security/teleport.md) describes the deployment and its dependencies. This workload is part of the confirmed Linux server Teleport enrollment, with the former OpenSSH service and socket inactive.

[Administrative access](../../03-security/ssh-access.md) · [Connectivity matrix](../../02-networking/connectivity-matrix.md) · [Backup scope](../../06-backup-recovery/backups.md)
