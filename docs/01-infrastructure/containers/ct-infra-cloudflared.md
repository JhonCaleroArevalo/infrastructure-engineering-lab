# ct-infra-cloudflared — Cloudflare Tunnel Connector

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Dedicated cloudflared connector for the reported public Jellyfin publication.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT107 |
| Operating system | Debian |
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
| Automatic startup | Enabled in the recorded baseline |

## Runtime and services

cloudflared runs as an active, enabled systemd service. The recorded deployment also includes a loopback listener and an update timer. The [Cloudflare Tunnel chapter](../../04-services/cloudflare-tunnel.md) defines the connector and publication scope.

## Persistence and recovery

The root filesystem uses application storage. Tunnel credentials and identity remain private. Publication recovery depends on the connector and its configured origin, as described in [operations](../../07-operations/operations.md).

## Operational integrations

The connector initiates outbound tunnel transport to Cloudflare. It shares VLAN 50 with the separate public Nginx Proxy Manager guest. The documented model preserves their distinct roles. See [public-service policy](../../03-security/pfsense-policies.md#public-service-segment-and-ct107) and [control coverage](../../03-security/controls-matrix.md).
