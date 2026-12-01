# pfSense Segmentation and Stateful Policy

[Documentation index](../README.md)

## Interface policy model

pfSense provides routing between the native LAN and five operational VLANs. The 17 November PF baseline records 215 compiled user expressions representing 167 rule identifiers. The 30 November topology update changes VPN and DNS policy; these counts describe the earlier export. Exact rule order, source exceptions, and administrative allowlists remain private.

| Boundary | Documented policy role |
|---|---|
| WAN | Selected ISP-side access and WireGuard transport admission |
| Native LAN | Native-interface ingress filtering |
| Infrastructure | DNS, Teleport, Ansible, Wazuh, and backup service policy |
| Applications | Service dependencies, DNS, Wazuh, and outbound traffic |
| Wireguard_VPN | Dedicated VPN ingress, per-client source and destination authorization |
| Internal services | NPM-local upstream access and metrics-host traffic |
| Public-service segment | Zone isolation and selected backend communication |

A new flow must satisfy the applicable rule and routing context. State entries govern established return traffic. Interface rules use the receiving interface, including VLAN 30 ingress for VPN traffic forwarded by vm-infra-wireguard. [Netgate rule methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html).

VPN endpoint forwarding retains each client's source address. The current pfSense and endpoint nftables policies follow least privilege. The dedicated Pi-hole LXC uses individual host-address permissions for DNS resolution.

## Role-based service policy

The [connectivity matrix](../02-networking/connectivity-matrix.md) collects the documented relationships for DNS, proxy upstreams, agents, and backup components. The internal proxy has multiple application and administrative upstreams. A source-specific NPM-public permission toward Jellyfin's service port is recorded.

NAT processing and PF rule evaluation interact at the router boundary. Packet matching must use the address state appropriate to that processing stage. [Netgate NAT and firewall processing](https://docs.netgate.com/pfsense/en/latest/nat/process-order.html).

## Public-service segment and CT107

CT107 is the tunnel connector. CT108 is NPM-public. They occupy the same public-service VLAN but have different roles and rule subjects.

| Observation | Status | Policy implication |
|---|---|---|
| Separate public-service VLAN | Verified | Routed access to other zones crosses PF |
| NPM-public to Jellyfin service permission | Verified in PF records | Applies to CT108's source role |
| CT107 cloudflared service | Verified active | Establishes the connector component |
| CT107 source-specific backend/egress restrictions | Not verified | Zone membership alone does not establish an exact per-source allowlist |
| CT107 local input/output policies | Verified ACCEPT in recorded inet filter | Local restrictive policy cannot be inferred from the zone's role |
| Complete CT108 Proxy Hosts and tunnel ingress | Not verified | Publication path requires additional configuration records |

The DMZ design follows least privilege through service-specific upstream access and restricted cross-zone reachability. The verification table identifies the implemented evidence and the remaining rule scope.

## Administrative plane

The dedicated management network is Planned. Its future interface policy should centralize authorized administrative origins. The public design retains an alternate in-band recovery principle while keeping operational recovery access details private. [Management design](../01-infrastructure/management-network.md).
