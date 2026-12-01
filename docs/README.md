# jaclab Technical Documentation

[Portfolio overview](../README.md) · [Service catalog](04-services/service-catalog.md) · [Status and disclosure conventions](07-operations/documentation-scope.md)

## Infrastructure

- [Proxmox platform and workload inventory](01-infrastructure/proxmox-inventory.md)
- [Individual LXC records](01-infrastructure/proxmox-inventory.md#lxc-containers)
- [Virtual network architecture](01-infrastructure/proxmox-network.md)
- [Planned dedicated management network](01-infrastructure/management-network.md)

## Networking

- [Segments, static routing, and NAT](02-networking/routing-nat.md)
- [Infrastructure connectivity matrix](02-networking/connectivity-matrix.md)
- [Representative packet-processing traces](02-networking/packet-flows.md)

## Security

- [pfSense segmentation policy](03-security/pfsense-policies.md)
- [Security engineering and hardening](03-security/security-posture.md)
- [NPM-local HTTPS access lists](03-security/npm-access-control.md)
- [Complete recorded control coverage](03-security/controls-matrix.md)
- [Layered network security](03-security/security-layers.md)
- [WireGuard authorization](03-security/vpn-security.md)
- [Docker deployment and publication inventory](03-security/docker-networking.md)
- [SSH access and administrative MFA](03-security/ssh-access.md)
- [Fail2Ban coverage and verification](03-security/fail2ban.md)

## Services

| Group | Documents |
|---|---|
| Connectivity | [WireGuard](04-services/connectivity/wireguard.md), [DuckDNS](04-services/connectivity/duckdns.md), [Pi-hole](04-services/dns-pihole.md) |
| Applications | [Nextcloud](04-services/applications/nextcloud.md), [Stirling-PDF](04-services/applications/stirling-pdf.md) |
| Media | [Jellyfin and the complete related stack](04-services/media/jellyfin.md) |
| Administration and automation | [Teleport](04-services/security/teleport.md), [Ansible](04-services/automation/ansible.md) |
| Security platform | [Wazuh and Telegram notifications](04-services/security/wazuh.md) |
| Publication | [NPM-local and NPM-public](04-services/reverse-proxy-publication.md), [Cloudflare Tunnel](04-services/cloudflare-tunnel.md) |
| Trust | [TLS and administrative certificates](04-services/pki-tls.md) |

## Monitoring, Recovery, and Operations

- [Prometheus, Grafana, and exporters](05-observability/monitoring.md)
- [Hardware and capacity interpretation](05-observability/hardware-health.md)
- [Storage, backup components, and recovery scope](06-backup-recovery/backups.md)
- [Operating dependencies and logical recovery sequence](07-operations/operations.md)
- [Adding and maintaining workload documentation](07-operations/documentation-maintenance.md)
- [Reusable LXC workload template](07-operations/templates/lxc-workload.md)

## Case Studies

- [WireGuard and return routing](08-case-studies/vpn-routing.md)
- [Internal resolution and public service delivery](08-case-studies/service-publication.md)
