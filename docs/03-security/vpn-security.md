# WireGuard Access Control

[Documentation index](../README.md)

## Dedicated VPN boundary

vm-infra-wireguard terminates the VPN in VLAN 30, Wireguard_VPN. Pi-hole runs separately in VLAN 10. Traffic from VPN clients to other lab servers crosses the WireGuard VM's forwarding policy and the VLAN 30 ingress policy in pfSense.

The WireGuard VM preserves the inner client's source address when forwarding to pfSense. No endpoint masquerade hides individual VPN clients from PF. I configured least-privilege rules in pfSense and nftables for this topology.

## Control path

```mermaid
flowchart LR
    C["VPN client"] --> I["ISP destination forwarding"]
    I --> P["pfSense WAN policy and rdr"]
    P --> V["vm-infra-wireguard<br/>VLAN 30 · Wireguard_VPN"]
    V --> F["Linux forward policy<br/>Original VPN source address"]
    F --> R["pfSense VLAN 30 ingress policy"]
    R --> A["Authorized service in another VLAN"]
```

The public description covers routed access to other lab servers. Traffic addressed to the VPN endpoint itself uses local input; peer-to-peer tunnel traffic has its own endpoint forwarding context.

## HTTPS destination authorization

NPM-local access lists add a service-level decision after VPN and PF admission. Three VPN clients have explicit denials before broader VPN/private-LAN source permissions. The public edition anonymizes these client identities. A client may resolve a name while being denied its HTTPS service. [Proxy ACLs](npm-access-control.md).

## Policy composition

Peer authentication, AllowedIPs, Linux forwarding, PF authorization, and destination-host controls have separate responsibilities. A valid tunnel does not itself authorize every destination.

Pi-hole's nftables policy uses individual host-address permissions for DNS resolution. Requests from the VPN zone reach its separate LXC through pfSense. Endpoint policies and routing preserve the response path through the WireGuard VM.

Operational peer identities, address allowlists, and rule details remain private. The dedicated placement, preserved client addresses, and least-privilege policy changes are confirmed in the 30 November 2026 update.

[VPN service](../04-services/connectivity/wireguard.md) · [Routing case study](../08-case-studies/vpn-routing.md)
