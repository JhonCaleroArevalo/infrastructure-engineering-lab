# Case Study — WireGuard and Return Routing

[Documentation index](../README.md)

## Context and requirement

The WireGuard endpoint is a Linux VM in Infrastructure. pfSense is the gateway for application subnets, and the ISP router owns the external network boundary.

This arrangement requires an incoming transport path, inner-packet forwarding, per-peer authorization, and an explicit return route from pfSense to the WireGuard subnet. The [network table](../02-networking/routing-nat.md#network-segments) preserves the real subnet boundaries.

## Implementation record

| Function | Recorded component | Status |
|---|---|---|
| Outer transport reception | ISP destination forwarding and pfSense WAN rdr to vm-infra-core | Verified in consolidation |
| Tunnel termination | WireGuard on vm-infra-core | Verified component |
| Linux routing | IPv4 forwarding and default route to Infrastructure gateway | Verified |
| VPN return route | WireGuard client prefix via vm-infra-core on pfSense | Verified |
| Destination authorization | Ordered endpoint rules and PF on routed paths | Verified rules, per-profile transaction results Not verified |
| Full-tunnel Internet egress | Source NAT at pfSense WAN and ISP router | Recorded configuration |

## Representative Packet Flow — VPN to another VLAN

The diagram traces a connection admitted by the applicable peer and service policies. Operational addresses are represented by functional identifiers.

```mermaid
sequenceDiagram
    participant C as VPN client
    participant I as ISP router
    participant P as pfSense
    participant V as vm-infra-core
    participant A as Application service
    C->>I: Encrypted UDP transport
    I->>P: Destination forwarding to firewall WAN
    P->>V: rdr to WireGuard endpoint
    V->>V: Local transport input and decryption
    V->>P: Inner packet through Linux forward policy
    P->>A: Ingress authorization and destination routing
    A-->>P: Reply through application gateway
    P-->>V: Specific return route for VPN subnet
    V-->>C: Encapsulation and transport return state
```

After decryption, the inner packet uses vm-infra-core's forwarding path. It does not become a locally originated application packet merely because it passed through the VPN endpoint. Outer encrypted transport and inner routed traffic have separate hook contexts.

pfSense receives the inner packet from Infrastructure. Its application delivery decision uses the relevant state, rule, and route context. The application replies through its own /24 gateway.

The specific VPN route then selects vm-infra-core as next hop. Connected /24 routes and the VPN route take precedence over the recorded aggregate discard route.

## Authorization and same-segment traffic

The private rules contain different peer permissions, including earlier accepts followed by internal-network drops. Rule order and the additional PF boundary must be evaluated together.

A service on Infrastructure can use a different layer-2 path from an application in another VLAN. Traffic addressed to vm-infra-core itself uses local input. The [connectivity matrix](../02-networking/connectivity-matrix.md) separates those communication classes.

## Representative Packet Flow — VPN to Internet

For a full-tunnel profile, the client selects WireGuard for an Internet destination. vm-infra-core forwards the inner packet to pfSense. pfSense applies the WAN route and VPN-source translation. The ISP router applies the external source translation.

The return follows established translations, pfSense's route to the VPN subnet, and endpoint encapsulation. Incoming destination forwarding of the VPN transport and outgoing source translation of inner traffic represent different NAT purposes.

## Verification and trade-offs

The supplied evidence establishes the split endpoint/router architecture and its return-route configuration. Client profiles, effective AllowedIPs, packet captures, and completed per-profile authorization tests remain Not verified.

The design keeps VPN termination on the Linux infrastructure VM while making pfSense responsible for routed policy. It requires coordinated endpoint filtering and return routing. [WireGuard access policy](../03-security/vpn-security.md).
