# Internal and Public Reverse Proxies

[Documentation index](../README.md)

## Role separation

NPM-local runs on [ct-infra-npm, CT106](../01-infrastructure/containers/ct-infra-npm.md) in Internal services. NPM-public runs on [ct-infra-npm-public, CT108](../01-infrastructure/containers/ct-infra-npm-public.md) in the Public-service segment. They have separate guest addresses, publication bindings, and policy contexts.

| Property | NPM-local | NPM-public |
|---|---|---|
| Deployment | Verified Docker component | Verified Docker component |
| Guest bindings in baseline | Web, TLS, and panel publication on guest IPv4 bindings | Publication bound to its designated guest address |
| Intended clients | Authorized internal and VPN clients | Authorized public-service ingress |
| Proxy Host evidence | Ten baseline entries plus confirmed Teleport entry | Complete configuration Not verified |
| Upstream authorization | Multiple application and administrative backends | Jellyfin service permission verified in PF |
| Wazuh agent | Verified | Not verified |

## Internal proxy access matrix

The names ending in `.example` are explicitly anonymized representations of administrative or nonessential operational names. The real naming zone is `andhomelab.duckdns.org`. The following table retains the ten baseline entries and adds the confirmed Teleport administrative entry. Operational names stay anonymized.

| Application or interface | Public documentation name | Upstream role/protocol | Entry status |
|---|---|---|---|
| Jellyfin | `stream.andhomelab.duckdns.org` | Media service, HTTP | Verified in internal Proxy Hosts |
| Nextcloud | `cloud.internal-service.example` | Nextcloud web service, HTTP | Verified |
| Stirling-PDF | `pdf.internal-service.example` | PDF application, HTTP | Verified |
| Grafana | `metrics.internal-service.example` | Metrics dashboard, HTTP | Verified |
| UrBackup | `backup.internal-service.example` | Backup web interface, HTTP | Verified |
| Pi-hole | `dns-admin.internal-service.example` | Native resolver web interface, HTTPS administrative entry | Dedicated LXC placement confirmed 30 November 2026 |
| Wazuh Dashboard | `security.internal-service.example` | Security dashboard, effective upstream scheme Not verified | Entry recorded |
| Proxmox | `hypervisor.internal-service.example` | Hypervisor administration, HTTPS configured | Verified entry |
| NPM-local panel | `proxy-local.internal-service.example` | Internal proxy panel, HTTP | Verified |
| NPM-public panel | `proxy-public.internal-service.example` | Public proxy panel, HTTP | Verified |
| Teleport | teleport.internal-service.example | Remote-access service behind internal HTTPS entry | Confirmed 30 November 2026 |

The direct pfSense DNS record is outside the baseline proxy entries. The source interface displays Let's Encrypt labels on all ten entries. Access `Public` and status `Online` are fields displayed by NPM. End-to-end reachability results remain Not verified.

The Teleport entry carries connections initiated by enrolled agents and the Ansible controller. It is an administrative access path, not an additional public Jellyfin publication. [Teleport](security/teleport.md).

## HTTPS source access lists

NPM-local has source-address ACLs assigned to protected Proxy Hosts. Three individual VPN clients are denied before the broader authorized VPN and ISP-LAN source groups. This adds per-service HTTPS request authorization to routed and endpoint filtering. [Access-list policy and scope](../03-security/npm-access-control.md).

## Connection processing

NPM-local terminates a client TLS session and opens an upstream session using the selected entry's protocol. Each session has its own routing, filtering, and return state. Docker publication determines the guest-side path into the proxy container.

For upstreams in other VLANs, pfSense processes routed traffic from Internal services. An upstream co-located in the same segment can use layer-2 switching. [Representative proxy flow](../02-networking/packet-flows.md#e--representative-packet-flow--internal-reverse-proxy).

## Public proxy and tunnel relationship

The reported public reverse-proxy path for Jellyfin uses NPM-public. Its backend permission is recorded. The cloudflared ingress target and the complete public Proxy Host configuration are Not verified, so the effective tunnel-origin connection is represented separately from the verified PF permission.

The internal entry for the NPM-public panel is an administrative connection to that panel. It establishes no additional publication relationship.

[Cloudflare Tunnel](cloudflare-tunnel.md) · [TLS lifecycle](pki-tls.md) · [Publication case study](../08-case-studies/service-publication.md)
