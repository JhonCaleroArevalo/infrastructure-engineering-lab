# WireGuard Access Control

[Documentation index](../README.md)

## Endpoint and transit roles

vm-infra-core terminates the WireGuard transport and provides Linux forwarding. pfSense routes to other segments and maintains the VPN return route. Peer authentication, peer routing/AllowedIPs, Linux filtering, and PF authorization have distinct roles.

The recorded vm-infra-core policies are DROP on input, forward, and output. These policies coexist with ordered exceptions. Some peer-specific accepts precede internal-network drops in the supplied private records. Effective authorization must therefore be evaluated per peer and path.

## Control path

```mermaid
flowchart LR
    C["VPN client"] --> I["ISP destination forwarding"]
    I --> P["pfSense WAN policy and rdr"]
    P --> V["vm-infra-core<br/>WireGuard transport input"]
    V --> F["Decrypted inner packet<br/>Linux forward policy"]
    F --> R["pfSense ingress policy<br/>when crossing VLANs"]
    R --> A["Authorized destination service"]
```

Locally addressed DNS traffic on vm-infra-core uses local input. Inner traffic to another host uses forward. The encrypted return transport uses the endpoint's local packet generation path.

## Authorization scope

The [connectivity matrix](../02-networking/connectivity-matrix.md) identifies documented service relationships. It does not grant uniform access to every VPN peer. Cross-VLAN access reaches PF, while destinations on vm-infra-core's own VLAN can use a local layer-2 path.

Per-peer AllowedIPs, complete source exceptions, same-subnet peer isolation, and end-to-end authorization tests remain Not verified. The public edition summarizes control placement and keeps peer identities and operational allowlists private.

[VPN service](../04-services/connectivity/wireguard.md) · [Routing case study](../08-case-studies/vpn-routing.md)
