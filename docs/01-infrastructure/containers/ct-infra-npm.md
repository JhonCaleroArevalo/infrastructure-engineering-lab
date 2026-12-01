# ct-infra-npm — Internal Nginx Proxy Manager

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

Internal Nginx Proxy Manager instance serving application and administrative HTTPS entry points.

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | CT106 |
| Operating system | Ubuntu |
| Documented state and date | Running · 17 November 2026 |
| CPU allocation | 1 core |
| RAM limit | 1 GiB |
| Root filesystem | 8 GiB |
| Root storage | Application storage |
| LXC privileges | Unprivileged |
| LXC features | nesting |
| Proxmox vNIC firewall flag | Enabled in configuration |
| Bridge | vmbr1 |
| VLAN and segment | VLAN 40 · Internal services |
| Automatic startup | Enabled in the recorded baseline |

## Runtime and services

Nginx Proxy Manager runs in Docker. The [reverse-proxy chapter](../../04-services/reverse-proxy-publication.md) contains the internal Proxy Host inventory, TLS labels, and upstream connection model.

## Persistence and recovery

The root filesystem uses application storage. Proxy configuration and certificates are dependencies in the [logical recovery sequence](../../07-operations/operations.md#logical-recovery-sequence).

## Operational integrations

Pi-hole records direct configured clients to the internal proxy. Cross-zone upstreams use pfSense routing and policy. Wazuh Agent is recorded on this guest. See [DNS](../../04-services/dns-pihole.md), [connectivity](../../02-networking/connectivity-matrix.md), and [host controls](../../03-security/controls-matrix.md).

## Service filtering

Current input, forward, and output policies are DROP with explicit workload permissions. Docker services use static addresses retaining their earlier dynamic values. Docker userland proxy is disabled; restored NAT rules deliver published traffic through the service-specific forwarding policy. [Docker hardening](../../03-security/docker-networking.md) · [Control matrix](../../03-security/controls-matrix.md).
