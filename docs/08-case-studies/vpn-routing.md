# Case Study — Dedicated WireGuard Segmentation and Return Routing

[Documentation index](../README.md)

## Requirement and architecture

The VPN endpoint occupies VLAN 30, Wireguard_VPN, separately from DNS and the other server workloads. vm-infra-wireguard terminates WireGuard and runs the DuckDNS updater. Pi-hole runs natively in ct-infra-pihole in VLAN 10.

This placement makes pfSense the routed authorization boundary for VPN clients accessing other lab servers. Preserving each VPN client's source address lets PF apply client-specific policy.

## Implementation

| Function | Current implementation | Source |
|---|---|---|
| VPN placement | vm-infra-wireguard in dedicated VLAN 30 | Operational confirmation, 30 November 2026 |
| Incoming encrypted transport | Port forwarding updated for the relocated endpoint | Operational confirmation |
| Return routing | pfSense VPN-subnet route updated to the relocated WireGuard VM | Operational confirmation |
| Client source visibility | Original VPN source addresses reach pfSense without endpoint masquerade | Operational confirmation |
| Destination authorization | Least-privilege pfSense and nftables rules | Operational confirmation |
| DNS | Separate native Pi-hole LXC in VLAN 10 | Operational confirmation |

The VPN client prefix remains the documented 10.1.0.0/24. The address-dependent forwarding and return-route configuration changed with the endpoint relocation. Public diagrams use workload names instead of operational guest addresses.

## Representative Packet Flow — VPN to another VLAN

```mermaid
sequenceDiagram
    participant C as VPN client
    participant I as ISP router
    participant P as pfSense
    participant V as vm-infra-wireguard · VLAN 30
    participant A as Application or DNS service
    C->>I: Encrypted UDP transport
    I->>P: Destination forwarding to firewall WAN
    P->>V: Updated forwarding to VPN endpoint
    V->>V: Transport input and decryption
    V->>P: Inner packet with original VPN client source
    P->>P: VLAN 30 ingress authorization
    P->>A: Route to authorized destination
    A-->>P: Reply through service-subnet gateway
    P-->>V: Updated specific VPN return route
    V-->>C: Encapsulation and transport return state
```

## Why the firewall sees each client

After decryption, the inner packet is forwarded by Linux. Its source remains the VPN client address. PF therefore evaluates the client identity represented by that address rather than a shared source-NAT address on the WireGuard VM.

The new flow reaches pfSense on the VPN VLAN interface, vtnet1.30. A service in Infrastructure is reached through the corresponding routed output interface. Its return to the VPN client uses the specific route via vm-infra-wireguard.

## DNS isolation

A VPN DNS query now targets a separate LXC. It traverses endpoint forwarding, PF policy, and ct-infra-pihole input filtering. Pi-hole's permissions identify authorized hosts individually. DNS service processing no longer shares the VPN endpoint's network namespace.

## Representative Packet Flow — VPN to Internet

For a full-tunnel profile, the WireGuard VM forwards the inner packet to pfSense. The absence of endpoint masquerade preserves the client's source until the applicable WAN boundary. WAN source NAT and ISP-router NAT, where used for Internet egress, are separate from the internal transit policy and incoming VPN port forwarding.

## Design outcome

The VPN service and DNS resolver have independent hosts and endpoint policies. Routed access to the remaining server segments crosses the dedicated VPN ingress boundary on pfSense. Same-endpoint traffic and peer-to-peer tunnel forwarding remain separate packet paths.

[Network and NAT](../02-networking/routing-nat.md) · [VPN policy](../03-security/vpn-security.md) · [Pi-hole](../04-services/dns-pihole.md)
