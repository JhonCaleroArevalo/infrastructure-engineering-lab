# Network Segments, Static Routing, and NAT

[Documentation index](../README.md) · [Connectivity matrix](connectivity-matrix.md)

## Network segments

Network prefixes and pfSense interface gateways below are architectural data retained from the supplied records. Operational host addresses and administrative mappings are represented by functional labels.

| Network | Prefix | Mask | Gateway or routing relationship | Role and status |
|---|---|---|---|---|
| Internal address block | `10.0.0.0/8` | `255.0.0.0` | Aggregate address space and recorded pfSense discard route | Verified in records |
| ISP-side LAN | `192.168.1.0/24` | `255.255.255.0` | ISP_ROUTER, pfSense WAN, and Proxmox ISP-side attachment | Verified |
| Native LAN | `10.0.0.0/24` | `255.255.255.0` | `vtnet1=10.0.0.1/24` | Verified |
| WireGuard clients | `10.1.0.0/24` | `255.255.255.0` | Terminates on vm-infra-wireguard, return next hop from pfSense | Verified |
| VLAN 10 | `10.10.0.0/24` | `255.255.255.0` | `vtnet1.10=10.10.0.1` | Infrastructure services, Verified |
| VLAN 20 | `10.20.0.0/24` | `255.255.255.0` | `vtnet1.20=10.20.0.1` | Applications, Verified |
| VLAN 30 | `10.30.0.0/24` | `255.255.255.0` | `vtnet1.30=10.30.0.1` | Wireguard_VPN, dedicated endpoint placement confirmed 30 November 2026 |
| VLAN 40 | `10.40.0.0/24` | `255.255.255.0` | `vtnet1.40=10.40.0.1` | Internal proxy and metrics, Verified |
| VLAN 50 | `10.50.0.0/24` | `255.255.255.0` | `vtnet1.50=10.50.0.1` | Public-service segment, Verified |
| Management | `10.99.0.0/24` | `255.255.255.0` | MGMT_GATEWAY, assignment pending | Planned |
| Media Docker bridge | `172.18.0.0/16` | `255.255.0.0` | Bridge inside ct-app-jellyfin, outside pfSense interface assignment | Verified for CT104 |

The native LAN remains a /24. The broader /8 route is recorded against loopback with blackhole behavior. More-specific connected routes and the VPN return route take precedence. Other Docker deployments have their own network contexts, documented in the [Docker inventory](../03-security/docker-networking.md).

## ISP-router static routing

The reported initial routing approach used a single `10.0.0.0/8` route through pfSense. Its observed behavior was unsuitable for the intended connectivity, so specific routes were used for internal networks.

| Observation | Applied approach | Verification scope |
|---|---|---|
| Aggregate-route connectivity did not work satisfactorily | Specific routes toward pfSense | Reported behavior and remediation |
| Earlier router capture includes an aggregate and specific entries | Treat the capture as configuration history | It establishes entries present at capture time |
| Firmware defect or exact forwarding failure | Cause Not verified | No firmware-level diagnosis or packet capture supplied |

Specific routes for infrastructure, applications, VPN, and a historical management entry appear in the records. A complete current set for every intended reachable VLAN is Not verified. Each reachable subnet needs a valid next hop and a matching return path.

## Routing relationships

| Router | Destination class | Next hop or action |
|---|---|---|
| ISP router | Configured specific internal prefixes | FIREWALL_WAN |
| pfSense | Default route | ISP_ROUTER |
| pfSense | Connected native LAN and operational VLANs | Corresponding interface |
| pfSense | WireGuard client subnet | vm-infra-wireguard on Wireguard_VPN |
| pfSense | Unmatched destinations inside the aggregate | Recorded blackhole route |
| vm-infra-wireguard | Remote service networks and Internet | Wireguard_VPN pfSense gateway |

The 30 November update relocates the WireGuard endpoint to VLAN 30 and updates port forwarding and the specific VPN return route. Client source addresses are preserved from the endpoint to pfSense, enabling per-client filtering.

## NAT boundaries

The WireGuard transport reaches vm-infra-wireguard through destination forwarding at the ISP router and pfSense. Full-tunnel client Internet traffic subsequently traverses source NAT at the pfSense WAN and the ISP router. These are separate outer-transport and inner-traffic relationships.

The documented inter-VLAN paths retain their source and destination addressing. The recorded NAT evidence concerns the WAN boundary. NAT translates addresses while routing determines the outgoing path. [Netgate outbound NAT](https://docs.netgate.com/pfsense/en/latest/nat/outbound.html).

## Forward and return routing

An application uses its own /24 gateway for a destination in another subnet. pfSense resolves the destination using the longest matching route and the relevant policy context. VPN return traffic requires the specific route through vm-infra-wireguard. Traffic to a peer in the same VLAN can use direct layer-2 delivery.

[Packet processing traces](packet-flows.md) · [VPN case study](../08-case-studies/vpn-routing.md)
