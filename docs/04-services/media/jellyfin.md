# Jellyfin and the Media Stack

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

## Deployment

[ct-app-jellyfin, CT104](../../01-infrastructure/containers/ct-app-jellyfin.md) is an Ubuntu LXC running Docker Compose in Applications. Its workload record maintains resource allocation, LXC features, and storage attachments.

Media data is presented through a host bind mount. The Docker workloads share the recorded media bridge. Patch levels, individual container addresses, and operational filesystem paths remain in the private inventory.

## Complete stack inventory

| Workload | Recorded connectivity | Access role |
|---|---|---|
| Jellyfin | Published HTTP service port | Media backend used by proxy access |
| Sonarr | Published application endpoint | Internal media-stack service |
| Radarr | Published application endpoint | Internal media-stack service |
| Bazarr | Published application endpoint | Internal media-stack service |
| Prowlarr | Published application endpoint | Internal media-stack service |
| qBittorrent | Published TCP and UDP endpoints | Internal media-stack service |
| FlareSolverr | Published application endpoint | Internal media-stack service |

All seven containers are recorded in the shared media network. Their image inventory uses mutable `latest` tags. Exact immutable image versions are Not verified.

## Internal and public access

| Path | Name and proxy | Evidence status |
|---|---|---|
| Internal | `stream.andhomelab.duckdns.org` through NPM-local | Local DNS mapping and internal Proxy Host recorded |
| Public | `play.jacnix.lat` under the registered `jacnix.lat` domain | Implemented, reported Cloudflare Tunnel publication |
| Public proxy backend | NPM-public toward the Jellyfin service port | PF permission Verified, complete origin/proxy configuration Not verified |

The public access path allows authorized users to reach Jellyfin without installing a VPN client. The internal name preserves an internal-proxy route if Internet publication fails or is suspended, provided local DNS, routing, proxy, backend, and storage remain available.

The exact tunnel ingress selection remains Not verified. The public hostname is documented as a Cloudflare Tunnel publication.

## Service-by-service filtering

I manually filtered Jellyfin and each companion service: Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, and FlareSolverr. Each Docker service has a static address retaining its former dynamic value. Restored NAT publication and explicit destination/port rules operate under forward DROP, with DROP also on host input and output. [Docker security design](../../03-security/docker-networking.md).

## Security and persistence

Fail2Ban and Wazuh Agent are recorded active on ct-app-jellyfin. Host nftables, Docker publication, and routed zone policy have separate scopes. The media bind mount and the backup volume share a physical storage dependency.

[Publication case study](../../08-case-studies/service-publication.md) · [Docker inventory](../../03-security/docker-networking.md) · [Storage](../../06-backup-recovery/backups.md)
