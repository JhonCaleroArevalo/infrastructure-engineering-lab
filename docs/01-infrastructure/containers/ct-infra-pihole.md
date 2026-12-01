# ct-infra-pihole — Pi-hole

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Dedicated native DNS resolver in Infrastructure, with nftables permissions expressed using individual authorized host addresses.

## Platform configuration

| Field | Confirmed configuration |
|---|---|
| Proxmox ID | CT114 |
| Platform | Proxmox LXC |
| CPU allocation | 1 vCPU |
| RAM allocation | 512 MiB |
| Disk allocation | 8 GiB |
| Network | VLAN 10 · Infrastructure |
| Update date | 30 November 2026 |

## Runtime and integrations

[Pi-hole service documentation](../../04-services/dns-pihole.md) describes the deployment and its dependencies. This workload is part of the confirmed Linux server Teleport enrollment, with the former OpenSSH service and socket inactive.

[Administrative access](../../03-security/ssh-access.md) · [Connectivity matrix](../../02-networking/connectivity-matrix.md) · [Backup scope](../../06-backup-recovery/backups.md)
