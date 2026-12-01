# Case Study — Internal Names and Public Service Delivery

[Documentation index](../README.md)

## Context and design

jaclab uses Pi-hole for internal resolution, NPM-local for internal HTTPS entry points, pfSense for cross-zone routing, and separate cloudflared/NPM-public components for public-service delivery.

The application/interface scope is in the [proxy matrix](../04-services/reverse-proxy-publication.md#internal-proxy-access-matrix). It includes Nextcloud, Jellyfin, Stirling-PDF, Grafana, UrBackup, Pi-hole, Wazuh Dashboard, Proxmox, both proxy panels, and the added Teleport entry. The [access matrix](../02-networking/connectivity-matrix.md#client-access-scope) distinguishes internal, authorized VPN, and public paths.

## Representative Packet Flow — Internal Resolution and Access to Jellyfin

The example selects `stream.andhomelab.duckdns.org`. The recorded local DNS destination is NPM-local, represented by ct-infra-npm in the public edition. The matching internal Proxy Host selects an HTTP Jellyfin upstream.

1. The client queries its configured resolver. This path uses Pi-hole. A client selecting another resolver requires that resolver's corresponding answer.
2. Pi-hole returns the local proxy destination.
3. The client selects its route to NPM-local. A same-segment client can switch locally. A client in another subnet uses its configured gateway. A VPN client additionally uses its tunnel routes and vm-infra-wireguard forwarding.
4. Any crossed pfSense boundary evaluates the relevant ingress policy and state. Receiver-side rules and Docker publication apply at the proxy guest.
5. NPM-local selects the requested host and evaluates its assigned source-address access list. A denied client request stops here. The proxy's HTTPS entry has its own TLS certificate.
6. TLS terminates on the client-facing proxy connection. The configured upstream uses HTTP toward Jellyfin's service port.
7. The upstream crosses from Internal services to Applications through pfSense, where the recorded proxy-to-media authorization applies.
8. ct-app-jellyfin processes restored NAT publication and its explicit forward-chain permission for Jellyfin's static container destination and service port.
9. The application reply returns through its network/translation state to the proxy. NPM-local sends the response through the independent client TLS connection.

```mermaid
sequenceDiagram
    participant C as Internal or authorized VPN client
    participant D as Pi-hole
    participant N as NPM-local
    participant P as pfSense
    participant J as Jellyfin
    C->>D: Resolve stream.andhomelab.duckdns.org
    D-->>C: Internal proxy destination
    Note over C,N: Client route and applicable policy boundaries
    C->>N: Client TLS connection
    N->>N: TLS, host selection, and source ACL
    N->>P: Separate HTTP upstream connection
    P->>J: Recorded cross-zone media permission
    J-->>N: Upstream response through return state
    N-->>C: Response over client TLS connection
```

This is a logical trace for an authorized connection. The records verify the configured DNS/proxy relationship and backend permission. A new end-to-end client transaction is Not verified by this documentary review.

## Public Jellyfin publication

The public Jellyfin access path uses `play.jacnix.lat` under the registered domain `jacnix.lat`, according to the reported implementation. Cloudflare Tunnel is the reported publication method, supporting authorized access without a client VPN installation.

```mermaid
flowchart LR
    U["Authorized Internet user"] -->|"play.jacnix.lat"| C["Cloudflare"]
    T["cloudflared<br/>Public-service segment"] -->|"Outbound tunnel"| C
    N["NPM-public<br/>Separate public-proxy guest"] -->|"Recorded PF authorization"| J["Jellyfin upstream role"]
```

The two local guests occupy the public-service zone. The source-specific NPM-public permission authorizes the media upstream. Its service port is recorded as TCP/8096, while the operational backend address is redacted.

The effective cloudflared ingress origin and public Proxy Host entry are Not verified. The diagram therefore shows the tunnel and verified permission as distinct relationships. It does not identify the public hostname as a direct connection to the origin host.

## Internal-path resilience

The internal name selects NPM-local and the internal backend route. If public publication fails or is suspended, this path can remain available while local DNS, routing, the proxy, application, and storage remain operational.

The separate entry used to administer the NPM-public panel also uses NPM-local. It is one administrative proxy relationship in the complete inventory.

## TLS and verification

The records show certificate labels and upstream schemes. Certificate validity, automatic renewal, configured ACME challenge, external TLS/origin settings, and end-to-end public delivery tests are Not verified.

[Pi-hole](../04-services/dns-pihole.md) · [Reverse proxies](../04-services/reverse-proxy-publication.md) · [TLS lifecycle](../04-services/pki-tls.md)
