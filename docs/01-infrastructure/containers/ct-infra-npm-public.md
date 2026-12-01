# ct-infra-npm-public — Public Nginx Proxy Manager

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Separate Nginx Proxy Manager instance for public-service delivery.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT108 |
| Operating system | Ubuntu |
| Documented state and date | Running · 17 November 2026 |
| CPU allocation | 1 core |
| RAM limit | 512 MiB |
| Root filesystem | 8 GiB |
| Root storage | Application storage |
| LXC privileges | Unprivileged |
| LXC features | nesting |
| Proxmox vNIC firewall flag | Enabled in configuration |
| Bridge | vmbr1 |
| VLAN and segment | VLAN 50 · Public-service segment |

## Runtime and services

Nginx Proxy Manager runs in Docker with publication bound to its designated guest address. The [reverse-proxy chapter](../../04-services/reverse-proxy-publication.md) describes the public and internal instances separately.

## Persistence and recovery

The root filesystem uses application storage. Proxy configuration and certificates form part of service recovery dependencies in [operations](../../07-operations/operations.md).

## Operational integrations

PF records a source-specific permission toward Jellyfin on TCP/8096. The internal proxy also has an entry for this guest's administrative panel. The panel relationship and the public publication path have separate roles. See [proxy access](../../04-services/reverse-proxy-publication.md), [Cloudflare Tunnel](../../04-services/cloudflare-tunnel.md), and [host controls](../../03-security/controls-matrix.md).

## Service filtering

Current input, forward, and output policies are DROP with explicit workload permissions. Docker services use static addresses retaining their earlier dynamic values. Docker userland proxy is disabled; restored NAT rules deliver published traffic through the service-specific forwarding policy. [Docker hardening](../../03-security/docker-networking.md) · [Control matrix](../../03-security/controls-matrix.md).
