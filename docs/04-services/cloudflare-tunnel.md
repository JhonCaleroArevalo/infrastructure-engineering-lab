# Cloudflare Tunnel and Public Service Delivery

[Documentation index](../README.md)

## Connector deployment

[ct-infra-cloudflared, CT107](../01-infrastructure/containers/ct-infra-cloudflared.md) runs cloudflared as an active, enabled systemd service on Debian in the Public-service segment. A local loopback listener and an update timer are recorded. Its credential material and tunnel identity remain private.

CT108 is the separate NPM-public Docker guest in the same zone.

## Publication status

| Relationship | Status |
|---|---|
| Running cloudflared connector | Verified |
| Jellyfin published as `play.jacnix.lat` | Implemented, reported |
| Public NPM access to Jellyfin | Reported, PF backend permission Verified |
| Connector's exact ingress service/origin | Not verified |
| NPM-public Proxy Host configuration | Not verified |
| Additional tunnel-published applications | Not verified |
| Cloudflare Access policy and origin TLS settings | Not verified |

The supplied material reports Jellyfin as the current public tunnel service. The public proxy's broader publication inventory requires its own configuration record.

## Connection model

```mermaid
flowchart LR
    U["Authorized Internet user"] -->|"play.jacnix.lat"| C["Cloudflare service edge"]
    T["CT107 · cloudflared<br/>Public-service segment"] -->|"Outbound tunnel transport"| C
```

The tunnel connection is initiated from the lab. The existing ISP/pfSense destination forwarding described elsewhere serves WireGuard transport. The Jellyfin publication case uses the tunnel model. The selected local origin is left Not verified rather than drawn as an established direct connector-to-proxy path.

## Zone controls

The public-service VLAN provides a routed boundary toward other segments. A source-specific NPM-public-to-Jellyfin permission is recorded. CT107's current input, forward, and output policies are DROP with explicit service exceptions. Operational allowlists remain private.

[Jellyfin service](media/jellyfin.md) · [Public-segment policy](../03-security/pfsense-policies.md#public-service-segment-and-ct107)
