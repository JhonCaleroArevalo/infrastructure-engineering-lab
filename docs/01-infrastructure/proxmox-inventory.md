# Proxmox Platform and Workload Inventory

[Documentation index](../README.md)

## Physical platform

The lab uses a Lenovo ThinkStation P300 with a Xeon E3-1226 v3, four cores and four threads, and approximately 20 GB of installed memory. The supplied inventory identifies two Ethernet controllers and separate system, application, media, and Nextcloud data disks.

Proxmox VE provides KVM virtualization and unprivileged LXC containers. The running LXC guests share the host kernel. Software patch levels, host addresses, device identifiers, and administrative endpoints remain in the private inventory.

## Virtual machines

Source IDs and VM/LXC names identify the supplied inventory entries. Technology names and workload names are retained for the professional portfolio. Operational host addresses remain redacted.

| ID | Role | Snapshot state | vCPU | RAM | System disk | Network |
|---|---|---|---:|---:|---:|---|
| VM100 | vm-infra-core — WireGuard, Pi-hole, Step-CA | Running | 2 | 2 GiB | 32 GiB | Infrastructure |
| VM101 | vm-infra-pfsense — pfSense | Running | 2 | 3 GiB | 20 GiB | WAN, native LAN, internal VLANs, recorded third vNIC |
| VM102 | vm-app-nextcloud | Running | 2 | 4 GiB | 32 GiB plus dedicated data disk | Applications |
| VM103 | vm-app-odoo — Odoo allocation | Stopped | 2 | 2 GiB | 50 GiB | ERP |

All four VM configurations use host CPU mode and enable the guest-agent option. The firewall VM uses SeaBIOS. The remaining VMs use OVMF/UEFI. Odoo's guest software state is Not verified because the supplied snapshot records a stopped VM.

## LXC containers

Each linked workload record maintains its resources, OS, LXC flags, network placement, runtime, and storage attachments. This index provides the platform view.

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

The eight records describe the 17 November 2026 inventory baseline. The recorded guest firewall flag is a Proxmox interface setting. Effective Proxmox firewall policy is Not verified. [Add or update an LXC record](../07-operations/documentation-maintenance.md).

## Storage layout

| Storage role | Recorded technology | Approximate logical capacity |
|---|---|---:|
| Hypervisor local directory | Directory storage on the system SSD | 36.7 GiB |
| Hypervisor thin pool | LVM-thin on the system SSD | 62.8 GiB |
| Application storage | ext4 directory on a separate SSD | 468.4 GiB |
| Media and backup storage | ext4 directory on a separate disk | 1.79 TiB |
| Nextcloud data | Dedicated disk presented to the VM | 931.5 GiB |

Nextcloud data storage, the media bind mount, and the backup-volume image have distinct recovery scopes. Media data and the backup volume share a physical storage dependency. [Storage and recovery](../06-backup-recovery/backups.md).

## Capacity and startup

The running guests' configured allocations and limits sum to 32 GiB. The baseline host measurement reports approximately 8.5 GiB available. The short vmstat sample records zero swap-in and swap-out in the four intervals after the initial average.

Autostart is recorded for VM100, VM101, VM102, CT104, CT105, CT106, CT107, and CT109. Recovery sequencing is addressed separately from that setting. [Operations](../07-operations/operations.md).
