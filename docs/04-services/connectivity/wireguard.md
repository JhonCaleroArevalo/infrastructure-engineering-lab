# WireGuard Remote Access

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

vm-infra-wireguard, guest ID 100, runs WireGuard and DuckDNS in VLAN 30, Wireguard_VPN. Its allocation is two vCPUs, 1 GiB RAM, and a 32 GiB system disk. The former consolidated infrastructure role has been replaced by a dedicated VPN role.

## Deployment roles

| Role | Implementation |
|---|---|
| Encrypted transport endpoint | vm-infra-wireguard |
| VPN client subnet | 10.1.0.0/24 retained from the existing configuration |
| Server-side segment | VLAN 30 · Wireguard_VPN |
| Routed service gateway | pfSense VLAN 30 gateway |
| Return next hop from pfSense | Relocated WireGuard endpoint |
| Dynamic public-address updater | DuckDNS on vm-infra-wireguard |
| Admission controls | Least-privilege endpoint nftables and PF rules |
| Security monitoring | Wazuh Agent working with the new address |

## Traffic behavior

Port forwarding and the pfSense static return route were updated for the endpoint's relocation. Linux forwards client packets toward pfSense without masquerading their source addresses. PF can therefore authorize traffic by VPN client address.

Access to the other lab servers crosses pfSense because the VPN endpoint occupies its own VLAN. Locally addressed traffic and tunnel-peer forwarding have separate endpoint processing paths.

My operational confirmations of 30 November 2026 establish this placement and behavior. Peer keys, endpoints, identities, AllowedIPs inventories, and exact allowlists remain private.

[VPN case study](../../08-case-studies/vpn-routing.md) · [VPN policy](../../03-security/vpn-security.md) · [DuckDNS](duckdns.md)
