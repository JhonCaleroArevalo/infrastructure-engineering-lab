# Security Architecture and Operations

[Documentation index](../README.md)

## Segmentation across the lab

| Zone | Workloads and services | Policy purpose | State |
|---|---|---|---|
| Native LAN | pfSense native interface | Separate native routing context | Verified |
| Infrastructure | Pi-hole, Teleport, Ansible, Wazuh server, UrBackup server | Shared infrastructure service access | Verified |
| Applications | Nextcloud, complete media stack, Stirling-PDF | Workload isolation and selected dependencies | Verified |
| Wireguard_VPN | vm-infra-wireguard and DuckDNS | Dedicated VPN ingress with preserved client sources | Confirmed 30 November 2026 |
| Internal services | NPM-local, Prometheus, Grafana, PVE Exporter | Internal upstream access and telemetry | Verified |
| Public-service segment | cloudflared and NPM-public | Controlled north-south publication and backend access | Verified components |
| Management | Dedicated administrative computer and routed management origin | Separate management plane | Planned |

The [service catalog](../04-services/service-catalog.md) and [control matrix](controls-matrix.md) provide complete recorded coverage. Same-zone switching and cross-zone routing have different enforcement points.

## DMZ and public service delivery

The tunnel connector and public reverse proxy are distinct guests. Their shared VLAN separates them from Infrastructure, Applications, and Internal services. PF supplies routed boundaries and specific backend permissions.

The design uses least privilege as its policy objective. The recorded CT108-to-Jellyfin permission is verified. CT107-specific backend and outbound restrictions remain Not verified. Its recorded host chains use ACCEPT. These facts define the control scope without treating zone placement as a complete security verdict.

## Preventive, detective, and recovery controls

| Control class | Components | Implementation and verification |
|---|---|---|
| Preventive | PF, VLAN membership, host nftables | Verified recorded configuration across their documented scope |
| Preventive | Teleport agents and OpenSSH withdrawal | OpenSSH service/socket and former port 22 listeners inactive; Teleport MFA and 12-hour Ansible certificates confirmed |
| Preventive | MFA for administrative interfaces | Proxmox and pfSense Implemented, reported, using PIN + MFA |
| Detective | Fail2Ban | Service and SSH jail/action/event verification belong to the pre-Teleport baseline |
| Detective | Wazuh | Central components and four remote agents verified, Telegram workflow reported |
| Operational monitoring | Prometheus, Grafana, exporters | Components verified, targets/alerts Not verified |
| Recovery | UrBackup, storage layouts, administrative resilience | Backup jobs and restore tests verified in the 18 November scope, dedicated management Planned |

## Security operations

Maintenance combines reported progressive kernel updates and SSH hardening with documented firewall policies, DNS filtering, agent-based event collection, and service monitoring. Change review must relate each modification to the affected service path and its rollback or recovery dependencies.

The operations model covers event review, certificate lifecycle, access policy, patch management, backup results, and restoration testing. Verified deployment and execution results are recorded independently. [Operations and recovery dependencies](../07-operations/operations.md).

[SSH access](ssh-access.md) · [Fail2Ban](fail2ban.md) · [Wazuh and Telegram](../04-services/security/wazuh.md)
