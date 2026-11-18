# WireGuard Remote Access

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

WireGuard runs on vm-infra-core in Infrastructure and terminates the recorded `10.1.0.0/24` client subnet. The endpoint, listener, enabled IPv4 forwarding, and routing relationship with pfSense are Verified in the supplied consolidation.

## Deployment roles

| Role | Recorded implementation |
|---|---|
| Encrypted transport endpoint | vm-infra-core |
| Internal transit interface | Infrastructure interface on vm-infra-core |
| Routed service gateway | pfSense Infrastructure gateway |
| Return next hop from pfSense | vm-infra-core for the WireGuard client prefix |
| Admission controls | Endpoint nftables and applicable PF rules |

The public edition redacts peer keys, endpoints, identities, and source exceptions. Client-specific AllowedIPs, DNS profiles, and effective permissions remain Not verified as a complete fleet inventory.

## Traffic behavior

Traffic addressed to vm-infra-core is delivered locally. Traffic for another destination follows Linux forwarding and the selected route. Cross-VLAN transit then reaches pfSense.

Full-tunnel profiles additionally use pfSense WAN NAT and ISP-router NAT for Internet destinations. The [VPN case study](../../08-case-studies/vpn-routing.md) follows both directions.

[VPN policy](../../03-security/vpn-security.md) · [DDNS](duckdns.md)
