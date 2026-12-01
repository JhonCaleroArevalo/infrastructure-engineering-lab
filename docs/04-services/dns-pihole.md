# Pi-hole and DNS Resolution

[Documentation index](../README.md) · [LXC record](../01-infrastructure/containers/ct-infra-pihole.md)

## Dedicated native resolver

ct-infra-pihole, CT114, runs Pi-hole directly in an LXC in VLAN 10. It is separate from the VPN endpoint and does not use Docker. Its allocation is one vCPU, 512 MiB RAM, and an 8 GiB disk.

The nftables policy admits DNS resolution from individually authorized host addresses. I use explicit hosts rather than broad network-address permissions for this resolver policy. Administrative access follows the separate Teleport model.

## Resolver coverage

| Client/component | Documented relationship |
|---|---|
| Authorized hosts and servers | Host-specific DNS permissions on ct-infra-pihole |
| VPN clients | Forwarded from vm-infra-wireguard across pfSense to the DNS LXC |
| CT104–CT111 | Pi-hole nameserver configuration recorded in the earlier baseline |
| Nextcloud | Pi-hole and an additional public resolver recorded in the earlier baseline |
| pfSense | Unbound listener recorded; forwarding behavior has its own configuration |
| Proxmox and ISP-side clients | Separate resolver configuration and DHCP advertisement |

The 30 November update establishes the dedicated resolver and new endpoint policy. A configured nameserver, permission to query it, and a client's actual resolver selection are separate properties.

## Local DNS inventory

The internal naming zone remains andhomelab.duckdns.org. The following eleven records are retained from the naming baseline. Administrative names are anonymized.

| Record role | Public representation | Internal DNS destination |
|---|---|---|
| Jellyfin | `stream.andhomelab.duckdns.org` | ct-infra-npm |
| Nextcloud | `cloud.internal-service.example` | ct-infra-npm |
| Grafana | `metrics.internal-service.example` | ct-infra-npm |
| UrBackup | `backup.internal-service.example` | ct-infra-npm |
| Stirling-PDF | `pdf.internal-service.example` | ct-infra-npm |
| Pi-hole interface | `dns-admin.internal-service.example` | ct-infra-npm |
| Wazuh Dashboard | `security.internal-service.example` | ct-infra-npm |
| Proxmox interface | `hypervisor.internal-service.example` | ct-infra-npm |
| Internal proxy panel | `proxy-local.internal-service.example` | ct-infra-npm |
| Public proxy panel | `proxy-public.internal-service.example` | ct-infra-npm |
| Firewall interface | `firewall.internal-service.example` | FIREWALL_WAN |

Internal DNS selection and the reverse proxy's requested-host selection are separate stages. [Proxy access matrix](reverse-proxy-publication.md#internal-proxy-access-matrix).

## Routed queries

A query from Wireguard_VPN or Applications reaches pfSense on its source VLAN interface. PF admits the authorized DNS relationship and routes toward VLAN 10. The Pi-hole LXC applies local input filtering before its native service receives the query. The reply uses its local output path and the applicable return route.

```mermaid
flowchart LR
    V["VPN client via WireGuard · VLAN 30"] --> P["pfSense"]
    A["Application guest · VLAN 20"] --> P
    P --> H["ct-infra-pihole<br/>Host-address nftables permissions"]
    H --> D["Native Pi-hole FTL"]
```

Same-VLAN queries can use local layer-2 switching and endpoint filtering. The service's HTTPS administrative entry and DNS listener have separate authorization requirements.

[DuckDNS](connectivity/duckdns.md) runs with WireGuard and maintains the public-address association. Local Pi-hole resolution and dynamic public DNS have distinct roles.
