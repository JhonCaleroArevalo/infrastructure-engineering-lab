# ct-infra-wazuh — Wazuh Security Platform

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Central Wazuh Manager, Indexer, Dashboard, and Filebeat deployment.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT105 |
| Operating system | Ubuntu |
| Documented state and date | Running · 17 November 2026 |
| CPU allocation | 2 cores |
| RAM limit | 4 GiB |
| Root filesystem | 100 GiB |
| Root storage | Application storage |
| LXC privileges | Unprivileged |
| LXC features | nesting |
| Proxmox vNIC firewall flag | Enabled in configuration |
| Bridge | vmbr1 |
| VLAN and segment | VLAN 10 · Infrastructure |
| Automatic startup | Enabled in the recorded baseline |

## Runtime and services

The [Wazuh chapter](../../04-services/security/wazuh.md) documents central components, four recorded remote agents, the local server entry, and the reported Telegram notification workflow.

## Persistence and recovery

The root filesystem uses application storage. Component retention and recovery details belong to the [Wazuh chapter](../../04-services/security/wazuh.md) and the applicable [backup scope](../../06-backup-recovery/backups.md).

## Operational integrations

Agent communication and the internal dashboard proxy entry are covered by the [connectivity matrix](../../02-networking/connectivity-matrix.md) and [proxy matrix](../../04-services/reverse-proxy-publication.md#internal-proxy-access-matrix). Host-control coverage is tracked in the [control matrix](../../03-security/controls-matrix.md).
