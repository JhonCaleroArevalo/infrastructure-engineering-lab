# NPM-local HTTPS Access Control

[Security engineering](security-posture.md) · [Proxy inventory](../04-services/reverse-proxy-publication.md) · [VPN policy](vpn-security.md)

## Service-level authorization

I configured source-address access lists in NPM-local and assign them to the protected Proxy Hosts. The lists add an HTTPS request decision to the existing WireGuard, pfSense, and endpoint policies.

Three VPN clients are explicitly denied. The remaining clients in the authorized VPN source group and the ISP-side private LAN are permitted by the applicable list. Public documentation uses anonymized client identifiers.

| Priority relationship | Source representation | Request policy |
|---|---|---|
| Specific exception before the VPN subnet permission | VPN_RESTRICTED_A | Deny |
| Specific exception before the VPN subnet permission | VPN_RESTRICTED_B | Deny |
| Specific exception before the VPN subnet permission | VPN_RESTRICTED_C | Deny |
| Broader authorized source group | 10.1.0.0/24 | Allow, subject to the preceding client exceptions |
| Authorized ISP-side private LAN | 192.168.1.0/24 | Allow |

This table describes the confirmed policy, not an exported Nginx configuration. The identifiers represent three individual client addresses whose real mappings remain private.

## Matching and destination selection

An access list is associated with a Proxy Host. This lets me restrict requests to the services protected by that list. Lists and their host assignments are part of the service's authorization configuration.

Specific client denials take precedence over a broader permission containing those same clients. Nginx address rules are evaluated in sequence until a match is found. [Nginx access module](https://nginx.org/en/docs/http/ngx_http_access_module.html). NPM supports assigning an access list to one or more Proxy Hosts. [NPM access-list documentation](https://github.com/NginxProxyManager/nginx-proxy-manager/blob/develop/frontend/src/locale/src/HelpDoc/en/AccessLists.md).

## DNS, HTTPS, and backend traffic

A client can resolve a service's DNS name and still be denied when it sends an HTTPS request to the proxy. These access lists authorize HTTP requests on the HTTPS service path; they do not change Pi-hole's DNS answers or replace transport-layer firewall policy.

The request policy uses the client address evaluated by NPM. The internal VPN route retains the client's source address rather than masquerading all clients behind the WireGuard VM.

Once admitted, the proxy opens a separate upstream connection. Backend firewall rules evaluate that upstream connection's source and destination, including the static Docker container address where applicable. The original client's proxy ACL and the backend forward-chain permission are independent checks.

## Operational scope

The ACL applies to requests reaching the Proxy Host to which it is assigned. Direct backend access remains governed by pfSense and host/Docker rules. Existing segmentation, native DNS host-address permissions, and per-service Docker filtering remain separate security layers.

The implementation and three-client exception policy were confirmed on 30 November 2026. Operational client addresses, administrative DNS names, and access-list exports remain private.
