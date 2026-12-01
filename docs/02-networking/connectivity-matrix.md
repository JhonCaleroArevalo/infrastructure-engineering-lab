# Connectivity and Service Access Matrix

[Documentation index](../README.md) · [Service catalog](../04-services/service-catalog.md)

## Communication classes

The matrices describe documented service relationships and control points. They are role-based abstractions of the supplied records. Representative flows link to this matrix rather than defining an exhaustive allowlist.

| Communication class | Components in the path | Applicable controls | Return dependency |
|---|---|---|---|
| Inter-VLAN guest traffic | Source, vmbr1, pfSense, destination | Source/receiver hooks, PF and state | Destination gateway and source-subnet route |
| Same-VLAN guest traffic | Source, virtual switching, destination | Endpoint controls and applicable bridge processing | Direct layer-2 reachability |
| VPN to internal service | Encrypted transport, vm-infra-wireguard, destination route | Outer input/output, inner forwarding, PF when routed | pfSense VPN route through vm-infra-wireguard |
| VPN to Internet | vm-infra-wireguard, pfSense WAN, ISP router | Forwarding, WAN policy, source NAT | Connection state and VPN return route |
| Internal reverse proxy | Resolver, NPM-local, selected upstream | Client-to-proxy policy, TLS, upstream policy | Two separate connection states |
| Public service | Cloudflare, tunnel connector, selected local origin | Publication policy and applicable zone/endpoint controls | Tunnel and upstream connection state |
| Published Docker port | LXC endpoint, publication rules, Docker bridge, container | DNAT/forwarding or userland proxy path | Reverse translation and routing |
| Native process to local socket | One guest network namespace | Loopback and service-specific policy | Local socket delivery |

## Documented service relationships

| Source role | Destination role | Purpose | Status |
|---|---|---|---|
| Configured guests and VPN clients | Pi-hole | DNS resolution and local records | Verified configuration scope varies by client |
| NPM-local | Nextcloud, Jellyfin, Stirling-PDF | Application upstreams | Verified in proxy records |
| NPM-local | Grafana, UrBackup, Pi-hole, Wazuh Dashboard | Internal service interfaces | Verified entries, Wazuh scheme exception retained privately |
| NPM-local | Proxmox and both NPM panels | Administrative proxy entries | Verified, endpoint names redacted |
| NPM-public | Jellyfin | Authorized media backend connection | Verified PF authorization |
| Wazuh agents on WireGuard, Nextcloud, Media, NPM-local | Wazuh server | Agent communication and registration | Verified components and recorded PF relationships |
| UrBackup server | vm-app-nextcloud | Documented application backup coverage | Retained client/PF baseline |
| cloudflared | Cloudflare | Outbound tunnel transport | Verified running connector, reported service publication |
| Management client | Authorized administrative services | Dedicated routed management | Planned |
| Teleport agents | NPM-local HTTPS entry, then Teleport service | Agent-initiated administration tunnel | Confirmed 30 November 2026 |
| Ansible controller | Teleport-managed servers | Certificate-authenticated playbook execution | 12-hour user certificate confirmed |

The public NPM host's complete Proxy Host configuration and the cloudflared local ingress target are **Not verified**. Jellyfin is the only public tunnel service reported in the supplied material. The role of NPM-public supports authorized backends, with its complete publication inventory remaining Not verified.

## Client access scope

| Application or interface | Internal path | VPN path | Internet publication |
|---|---|---|---|
| Nextcloud | NPM-local | Conditional on profile authorization and name resolution | Not verified |
| Jellyfin | NPM-local | Conditional on profile authorization, also supports documented service-level permission | Reported Cloudflare Tunnel and public NPM access |
| Stirling-PDF | NPM-local | Conditional on profile authorization | Not verified |
| Grafana | NPM-local | Conditional on administrative authorization | Not verified |
| UrBackup web interface | NPM-local | Conditional on administrative authorization | Not verified |
| Pi-hole web interface | NPM-local | Conditional on administrative authorization | Not verified |
| Wazuh Dashboard | Recorded NPM-local entry | Conditional on administrative authorization | Not verified |
| Proxmox, pfSense, NPM panels | Controlled administrative paths | Per-profile administrative scope | Not verified |

An internal proxy entry identifies a configured upstream. End-to-end service transactions remain subject to the recorded host policies and their verification scope. [Status conventions](../07-operations/documentation-scope.md).
