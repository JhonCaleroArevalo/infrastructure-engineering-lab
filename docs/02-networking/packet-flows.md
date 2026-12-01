# Packet Processing and Representative Flows

[Documentation index](../README.md)

## Infrastructure-wide traffic behavior

The [connectivity matrix](connectivity-matrix.md) covers communication classes and service relationships. The [service catalog](../04-services/service-catalog.md) covers the deployed inventory. The examples below select specific paths from that broader design.

| Traffic context | Source processing | Routed transit | Destination processing |
|---|---|---|---|
| Locally generated Linux traffic | Local routing and output hook in the originating namespace | pfSense when crossing VLANs | Input hook for local delivery |
| Traffic forwarded by a Linux router | Prerouting, route lookup, forward, postrouting | vm-infra-wireguard for VPN transit, then pfSense for other server segments | Input at the final endpoint |
| Same-VLAN guest traffic | Endpoint networking | Virtual layer-2 switching | Endpoint controls |
| Docker-published service | Publication mode and namespace determine the host path | DNAT/forwarding or a userland proxy | Container endpoint and its own namespace |
| Reverse-proxy request | Client connection to proxy, then a separate upstream connection | Routing on each connection independently | Application upstream |

Linux local delivery uses input, local generation uses output, and transit uses forward. The namespace containing the originating process determines which local output hook applies. [Netfilter hooks](https://wiki.nftables.org/wiki-nftables/index.php/Netfilter_hooks).

## A — Representative Packet Flow — Inter-VLAN DNS

A Nextcloud process querying Pi-hole illustrates native-process communication between two routed segments.

1. The process uses a configured resolver. This trace selects Pi-hole from the recorded resolver configuration.
2. The source VM routes the DNS destination outside its application /24 through its pfSense gateway.
3. The source namespace applies its output hook and outgoing-route processing.
4. The packet leaves the VM's network interface.
5. `vmbr1` switches the frame within the Applications VLAN to the corresponding pfSense interface.
6. pfSense receives the packet on the application VLAN interface.
7. PF processes the applicable state and policy context. For a new connection, the matching interface policy must admit the destination service. Routing selects Infrastructure.
8. pfSense transmits on the infrastructure VLAN and the bridge delivers the frame to ct-infra-pihole.
9. ct-infra-pihole applies its input policy before Pi-hole receives the query.
10. Pi-hole generates a reply through local output. The destination gateway and PF state provide the routed return to Applications.

This representative trace uses the documented application-to-DNS relationship. The complete DNS-client scope is in the [resolver matrix](../04-services/dns-pihole.md#resolver-coverage).

## B — Representative Packet Flow — Linux Forwarding

For a decrypted WireGuard packet addressed to another host, vm-infra-wireguard routes the inner packet through its forward path. The outer UDP transport is delivered locally to the VPN endpoint. A query addressed to Pi-hole follows this routed path to ct-infra-pihole, whose input hook handles delivery to the native DNS service.

A forwarded inner packet and a locally generated encrypted transport packet have distinct hook paths. The WireGuard VM's output policy therefore cannot stand in for its forward policy. The [control matrix](../03-security/controls-matrix.md) records the applicable chain policies.

## C — Representative Packet Flow — VPN to an Internal Service

```mermaid
sequenceDiagram
    participant C as Authorized VPN client
    participant I as ISP router
    participant P as pfSense
    participant V as vm-infra-wireguard
    participant S as Service in another VLAN
    C->>I: Encrypted WireGuard transport
    I->>P: Forward to firewall WAN
    P->>V: Recorded destination forwarding
    V->>V: Local transport input and decryption
    V->>P: Inner packet through forward policy
    P->>S: VLAN 30 ingress policy and destination routing
    S-->>P: Reply via service-subnet gateway
    P-->>V: Specific VPN return route
    V-->>C: Encrypted return through transport state
```

The diagram is a logical authorized-flow trace. Per-peer rules and destination service availability determine actual admission. The source VPN address is retained in the inner routed path described by the supplied records. The [VPN case study](../08-case-studies/vpn-routing.md) develops the return-routing requirement.

## D — Representative Packet Flow — VPN to Internet

For a full-tunnel profile, the client sends Internet destinations through WireGuard. vm-infra-wireguard forwards the decrypted packet to pfSense. pfSense uses its WAN route and recorded VPN-source NAT. The ISP router then performs its external NAT.

The reply follows translation state back to pfSense, the route to the VPN subnet through vm-infra-wireguard, and the encrypted transport to the client. The two incoming destination-forwarding steps for the outer tunnel and the two outgoing source-NAT boundaries for inner Internet traffic serve different paths.

## E — Representative Packet Flow — Internal Reverse Proxy

An internal client resolving `stream.andhomelab.duckdns.org` through Pi-hole receives NPM-local's internal destination. Its route depends on the client's subnet and configured gateway.

1. Applicable source, PF, and proxy-endpoint policy admit the client connection.
2. NPM-local terminates the client TLS connection and selects the matching Proxy Host.
3. It creates an upstream HTTP connection to the Jellyfin service port.
4. The upstream crosses from the internal-proxy zone to Applications through pfSense.
5. The media host processes its publication path and delivers the request to Jellyfin.
6. Jellyfin's reply returns to the proxy's upstream socket. The proxy delivers the response over the client's separate TLS connection.

Nextcloud, Stirling-PDF, Grafana, UrBackup, and administrative interfaces have their own upstream entries. See the [full proxy-access matrix](../04-services/reverse-proxy-publication.md#internal-proxy-access-matrix).

## F — Representative Packet Flow — Docker Port Publication

The current Docker design publishes services through restored NAT rules with docker-proxy disabled. That path enters the host namespace, is translated toward a static container destination, traverses forward DROP with explicit service permissions, and crosses the Docker bridge. Return translation restores the published endpoint.

The disabled userland-proxy mode would use a local host socket and a second connection. Direct communication within one Docker bridge has a separate path. These distinctions explain why local INPUT permissions alone do not define the current published-service forwarding policy. [Docker publication behavior](https://docs.docker.com/engine/network/firewall-iptables/).

Five Docker hosts are represented in the [deployment inventory](../03-security/docker-networking.md). CT104's chain names and forwarding observations apply to its recorded configuration.

## Same-VLAN paths

Two hosts in the same broadcast domain can resolve each other at layer 2 and exchange frames through the bridge. pfSense participates when routing conditions select it. This applies to all co-located services in a segment, including the media and PDF example in Applications.

The source and receiver namespace, bridge configuration, and any additional endpoint policy determine the remaining processing.
