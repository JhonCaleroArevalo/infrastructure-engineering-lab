# Proxmox Platform and Workload Inventory

[Documentation index](../README.md)

## Physical platform

The lab uses a Lenovo ThinkStation P300 with a Xeon E3-1226 v3, four cores and four threads, and approximately 20 GB installed memory. Proxmox VE provides KVM virtualization and LXC containers.

The inventory below incorporates the topology confirmed on 30 November 2026. The established physical and storage baseline comes from 17 November. Operational addresses, device identifiers, patch inventories, and administrative endpoints remain private.

## Virtual machines

| ID | Workload | vCPU | RAM | System disk | Network |
|---|---|---:|---:|---|---|
| 100 | vm-infra-wireguard — WireGuard and DuckDNS | 2 | 1 GiB | 32 GiB | VLAN 30 · Wireguard_VPN |
| 101 | vm-infra-pfsense — pfSense | 2 | 3 GiB | 20 GiB | WAN, native LAN, internal VLANs, recorded third vNIC |
| 102 | vm-app-nextcloud — Nextcloud | 2 | 4 GiB | 32 GiB plus dedicated data disk | Applications |

The current inventory contains three VMs. The VPN workload retains guest ID 100 under its dedicated name and network placement. Legacy guest firmware/agent flags are recorded in the earlier baseline; this update establishes the workload changes and VM100 resource allocation.

The 17 November platform records show pfSense using SeaBIOS and Nextcloud using OVMF/UEFI, with host CPU mode and guest-agent configuration enabled for both.

## LXC containers

Each linked workload record maintains its own resources, platform facts, and integrations. The current inventory contains eleven LXC guests.

| ID | Workload record | Segment |
|---|---|---|
| CT104 | [ct-app-jellyfin](containers/ct-app-jellyfin.md) | Applications |
| CT105 | [ct-infra-wazuh](containers/ct-infra-wazuh.md) | Infrastructure |
| CT106 | [ct-infra-npm](containers/ct-infra-npm.md) | Internal services |
| CT107 | [ct-infra-cloudflared](containers/ct-infra-cloudflared.md) | Public-service segment |
| CT108 | [ct-infra-npm-public](containers/ct-infra-npm-public.md) | Public-service segment |
| CT109 | [ct-infra-dashboard](containers/ct-infra-dashboard.md) | Internal services |
| CT110 | [ct-infra-urbackup](containers/ct-infra-urbackup.md) | Infrastructure |
| CT111 | [ct-app-stirling](containers/ct-app-stirling.md) | Applications |
| CT112 | [ct-infra-teleport](containers/ct-infra-teleport.md) | Infrastructure |
| CT113 | [ct-infra-ansible](containers/ct-infra-ansible.md) | Infrastructure |
| CT114 | [ct-infra-pihole](containers/ct-infra-pihole.md) | Infrastructure |

The CT104–CT111 records retain their dated platform baseline. The new records contain only the confirmed allocations and service relationships. Individual privilege, storage, and startup settings belong in each guest record. A Proxmox vNIC firewall flag and effective firewall enforcement are separate controls.

[Add or update an LXC record](../07-operations/documentation-maintenance.md).

## Storage layout

| Storage role | Recorded technology | Approximate logical capacity |
|---|---|---:|
| Hypervisor local directory | Directory storage on the system SSD | 36.7 GiB |
| Hypervisor thin pool | LVM-thin on the system SSD | 62.8 GiB |
| Application storage | ext4 directory on a separate SSD | 468.4 GiB |
| Media and backup storage | ext4 directory on a separate disk | 1.79 TiB |
| Nextcloud data | Dedicated disk presented to the VM | 931.5 GiB |

Nextcloud data, the media bind mount, and the backup volume have distinct recovery scopes. Media data and the backup volume share a physical storage dependency. New guest storage placement is maintained independently of this historical capacity baseline. [Storage and recovery](../06-backup-recovery/backups.md).

## Capacity and startup

The 17 November snapshot recorded 32 GiB of configured allocations/limits across the guests running at that time, approximately 8.5 GiB available host memory, and zero swap-in/swap-out in four vmstat intervals after the initial average. Those are dated measurements of the earlier topology.

The same snapshot records autostart for guest IDs 100, 101, 102, 104, 105, 106, 107, and 109. Startup configuration and dependency-aware recovery sequencing remain separate records. [Operations](../07-operations/operations.md).
