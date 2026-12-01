# Service and Workload Catalog

[Documentation index](../README.md)

## Workload inventory

The current inventory contains three VMs and eleven LXC guests. The 30 November update establishes dedicated VPN, DNS, remote-access, and automation roles. Other component entries retain their earlier dated deployment records.

| ID or role | Platform | Segment | Services | Deployment status |
|---|---|---|---|---|
| 100 — vm-infra-wireguard | Linux VM | Wireguard_VPN | WireGuard, DuckDNS, Wazuh Agent, Teleport Agent | Confirmed 30 November 2026 |
| VM101 — vm-infra-pfsense | pfSense / FreeBSD VM | WAN, native LAN, routed VLANs | PF, NAT, Unbound, DHCP, NTP, ntopng | Verified components |
| VM102 — vm-app-nextcloud | Debian VM | Applications | Nextcloud, Nginx, PostgreSQL, Redis, PHP-FPM, UrBackup Client, Wazuh Agent, Fail2Ban | Verified components |
| CT104 — [ct-app-jellyfin](../01-infrastructure/containers/ct-app-jellyfin.md) | Ubuntu LXC | Applications | Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, FlareSolverr, Wazuh Agent, Fail2Ban | Verified components |
| CT105 — [ct-infra-wazuh](../01-infrastructure/containers/ct-infra-wazuh.md) | Ubuntu LXC | Infrastructure | Wazuh Manager, Indexer, Dashboard, Filebeat, Fail2Ban | Verified components |
| CT106 — [ct-infra-npm](../01-infrastructure/containers/ct-infra-npm.md) | Ubuntu LXC | Internal services | Nginx Proxy Manager, Wazuh Agent, Fail2Ban | Verified components |
| CT107 — [ct-infra-cloudflared](../01-infrastructure/containers/ct-infra-cloudflared.md) | Debian LXC | Public-service segment | cloudflared, Fail2Ban | Verified components |
| CT108 — [ct-infra-npm-public](../01-infrastructure/containers/ct-infra-npm-public.md) | Ubuntu LXC | Public-service segment | Nginx Proxy Manager, Fail2Ban | Verified components |
| CT109 — [ct-infra-dashboard](../01-infrastructure/containers/ct-infra-dashboard.md) | Debian LXC | Internal services | Prometheus, Grafana Enterprise, PVE Exporter, Fail2Ban | Verified components |
| CT110 — [ct-infra-urbackup](../01-infrastructure/containers/ct-infra-urbackup.md) | Ubuntu LXC | Infrastructure | UrBackup Server, Fail2Ban | Verified components |
| CT111 — [ct-app-stirling](../01-infrastructure/containers/ct-app-stirling.md) | Ubuntu LXC | Applications | Stirling-PDF, Fail2Ban | Verified components |
| CT112 — [ct-infra-teleport](../01-infrastructure/containers/ct-infra-teleport.md) | LXC | Infrastructure | Teleport remote administration, Google Authenticator MFA | Implemented, reported |
| CT113 — [ct-infra-ansible](../01-infrastructure/containers/ct-infra-ansible.md) | LXC | Infrastructure | Ansible controller, Teleport integration | Implemented, reported |
| CT114 — [ct-infra-pihole](../01-infrastructure/containers/ct-infra-pihole.md) | LXC | Infrastructure | Native Pi-hole DNS, host-address nftables policy | Implemented, reported |

An additional Python listener is recorded on the metrics guest. Its application role is Not verified and is outside the catalog of identified application functions.

Teleport agents cover the Linux servers, including the new infrastructure LXC guests. Proxmox and pfSense are excluded from enrollment. OpenSSH service/socket and former port 22 listeners are inactive on the agent-managed servers.

## Service documentation

| Area | Documents |
|---|---|
| Connectivity | [WireGuard](connectivity/wireguard.md), [DuckDNS](connectivity/duckdns.md), [Pi-hole](dns-pihole.md) |
| Applications | [Nextcloud](applications/nextcloud.md), [Stirling-PDF](applications/stirling-pdf.md) |
| Media | [Jellyfin and all related containers](media/jellyfin.md) |
| Proxies and publication | [NPM-local and NPM-public](reverse-proxy-publication.md), [Cloudflare Tunnel](cloudflare-tunnel.md) |
| Administration and automation | [Teleport](security/teleport.md), [Ansible](automation/ansible.md) |
| Security | [Wazuh and Telegram](security/wazuh.md), [Fail2Ban](../03-security/fail2ban.md), [SSH](../03-security/ssh-access.md) |
| Monitoring | [Prometheus, Grafana, and exporters](../05-observability/monitoring.md) |
| PKI and recovery | [TLS and administrative certificates](pki-tls.md), [UrBackup and storage](../06-backup-recovery/backups.md) |

## Access and dependency references

The [proxy matrix](reverse-proxy-publication.md#internal-proxy-access-matrix) covers the baseline internal Proxy Hosts and the added Teleport entry. The [connectivity matrix](../02-networking/connectivity-matrix.md) distinguishes internal, authorized VPN, and public-service paths.

The [DNS resolver matrix](dns-pihole.md#resolver-coverage) covers VM, LXC, VPN, and ISP-side resolver scope. The [Docker inventory](../03-security/docker-networking.md) covers all five Docker guests. Source examples are selections from those inventories.

## Publication status

`play.jacnix.lat` is the reported public Jellyfin hostname. Cloudflare Tunnel is the reported external publication method. NPM-public's complete publication inventory and the connector's effective ingress origin remain Not verified. Other services' Internet exposure is Not verified.

Internal administrative names and operational address mappings are anonymized in this edition. [Disclosure conventions](../07-operations/documentation-scope.md).
