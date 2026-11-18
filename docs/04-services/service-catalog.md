# Service and Workload Catalog

[Documentation index](../README.md)

## Workload inventory

This table covers every VM and LXC in the supplied inventory. The DDNS updater is a separately reported system whose equivalence to an inventory ID is Not verified.

| ID or role | Platform | Segment | Services | Deployment status |
|---|---|---|---|---|
| VM100 — vm-infra-core | Debian VM | Infrastructure | WireGuard, Pi-hole, Step-CA, Node Exporter, Wazuh Agent, Fail2Ban, UrBackup backup coverage | Recorded components and Verified backup coverage |
| VM101 — vm-infra-pfsense | pfSense / FreeBSD VM | WAN, native LAN, routed VLANs | PF, NAT, Unbound, DHCP, NTP, ntopng | Verified components |
| VM102 — vm-app-nextcloud | Debian VM | Applications | Nextcloud, Nginx, PostgreSQL, Redis, PHP-FPM, UrBackup Client, Wazuh Agent, Fail2Ban | Verified components |
| VM103 — vm-app-odoo | KVM allocation | ERP | Odoo role | VM verified stopped, application runtime Not verified |
| CT104 — [ct-app-jellyfin](../01-infrastructure/containers/ct-app-jellyfin.md) | Ubuntu LXC | Applications | Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, FlareSolverr, Wazuh Agent, Fail2Ban | Verified components |
| CT105 — [ct-infra-wazuh](../01-infrastructure/containers/ct-infra-wazuh.md) | Ubuntu LXC | Infrastructure | Wazuh Manager, Indexer, Dashboard, Filebeat, Fail2Ban | Verified components |
| CT106 — [ct-infra-npm](../01-infrastructure/containers/ct-infra-npm.md) | Ubuntu LXC | Internal services | Nginx Proxy Manager, Wazuh Agent, Fail2Ban | Verified components |
| CT107 — [ct-infra-cloudflared](../01-infrastructure/containers/ct-infra-cloudflared.md) | Debian LXC | Public-service segment | cloudflared, Fail2Ban | Verified components |
| CT108 — [ct-infra-npm-public](../01-infrastructure/containers/ct-infra-npm-public.md) | Ubuntu LXC | Public-service segment | Nginx Proxy Manager, Fail2Ban | Verified components |
| CT109 — [ct-infra-dashboard](../01-infrastructure/containers/ct-infra-dashboard.md) | Debian LXC | Internal services | Prometheus, Grafana Enterprise, PVE Exporter, Fail2Ban | Verified components |
| CT110 — [ct-infra-urbackup](../01-infrastructure/containers/ct-infra-urbackup.md) | Ubuntu LXC | Infrastructure | UrBackup Server, Fail2Ban | Verified components |
| CT111 — [ct-app-stirling](../01-infrastructure/containers/ct-app-stirling.md) | Ubuntu LXC | Applications | Stirling-PDF, Fail2Ban | Verified components |
| debian1 | Reported Debian system | Placement Not verified | DuckDNS address updater | Implemented, reported |

An additional Python listener is recorded on the metrics guest. Its application role is Not verified and is outside the catalog of identified application functions.

## Service documentation

| Area | Documents |
|---|---|
| Connectivity | [WireGuard](connectivity/wireguard.md), [DuckDNS](connectivity/duckdns.md), [Pi-hole](dns-pihole.md) |
| Applications | [Nextcloud](applications/nextcloud.md), [Odoo](applications/odoo.md), [Stirling-PDF](applications/stirling-pdf.md) |
| Media | [Jellyfin and all related containers](media/jellyfin.md) |
| Proxies and publication | [NPM-local and NPM-public](reverse-proxy-publication.md), [Cloudflare Tunnel](cloudflare-tunnel.md) |
| Security | [Wazuh and Telegram](security/wazuh.md), [Fail2Ban](../03-security/fail2ban.md), [SSH](../03-security/ssh-access.md) |
| Monitoring | [Prometheus, Grafana, and exporters](../05-observability/monitoring.md) |
| PKI and recovery | [Step-CA and TLS](pki-tls.md), [UrBackup and storage](../06-backup-recovery/backups.md) |

## Access and dependency references

The [proxy matrix](reverse-proxy-publication.md#internal-proxy-access-matrix) covers all ten recorded internal Proxy Hosts. The [connectivity matrix](../02-networking/connectivity-matrix.md) distinguishes internal, authorized VPN, and public-service paths.

The [DNS resolver matrix](dns-pihole.md#resolver-coverage) covers VM, LXC, VPN, and ISP-side resolver scope. The [Docker inventory](../03-security/docker-networking.md) covers all five Docker guests. Source examples are selections from those inventories.

## Publication status

`play.jacnix.lat` is the reported public Jellyfin hostname. Cloudflare Tunnel is the reported external publication method. NPM-public's complete publication inventory and the connector's effective ingress origin remain Not verified. Other services' Internet exposure is Not verified.

Internal administrative names and operational address mappings are anonymized in this edition. [Disclosure conventions](../07-operations/documentation-scope.md).
