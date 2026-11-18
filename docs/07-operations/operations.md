# Infrastructure Operations and Recovery Dependencies

[Documentation index](../README.md)

## Operating model

Proxmox manages guest execution and storage attachments. Linux service units and Docker deployments manage the workloads. Network operation depends on VLAN membership, routing, PF, guest filtering, and each service's own delivery path.

The [service catalog](../04-services/service-catalog.md) is the inventory reference. The [control matrix](../03-security/controls-matrix.md) and [DNS matrix](../04-services/dns-pihole.md#resolver-coverage) define coverage across VMs, LXC guests, VPN clients, and ISP-side components.

## Dependency matrix

| Service class | Dependencies | Verification scope |
|---|---|---|
| Guest execution | Physical platform, Proxmox, system/application storage | Recorded platform and attachments |
| Cross-segment traffic | Bridge/VLAN membership, pfSense interfaces/routes, PF, endpoint controls | Configuration records |
| Internal names | Client resolver selection, Pi-hole availability, local records | Client-specific scope in DNS matrix |
| Internal proxy access | Resolver, route to NPM-local, TLS entry, upstream policy, application | Proxy configuration records, end-to-end results Not verified |
| Public Jellyfin access | Public DNS, Cloudflare, connector, configured local origin, application | Reported publication, origin path Not verified |
| Application persistence | Relevant disks, mounts, filesystems, service configuration | Storage recorded and restoration tests Verified, application-consistent database/data recovery Not applicable to the stated scope |
| Security-event handling | Agents, Manager, Indexer, rules, integration filters | Components verified, Telegram rule/delivery Not verified |
| Metrics | Exporters, reachable scrape path, Prometheus, Grafana data source | Components verified, effective collection/alerting Not verified |
| Backup/recovery | UrBackup, vm-app-nextcloud and vm-infra-core coverage, selected data and retained jobs | Scheduling, retention, successful jobs and restore tests Verified |

Pi-hole serves configured VMs, containers, and VPN-origin queries. The eight LXC guests are one verified client group. Nextcloud has an additional resolver, while Core, Proxmox, stopped Odoo, and pfSense forwarding relationships have separate verification scope.

## Service management

Recorded native services include WireGuard, Pi-hole FTL, Step-CA, Node Exporter, cloudflared, UrBackup server/client, Wazuh components/agents, and Fail2Ban. The [Docker inventory](../03-security/docker-networking.md) covers the five Docker guests.

Autostart is recorded for VM100, VM101, VM102, CT104, CT105, CT106, CT107, and CT109. Autostart configuration and dependency-aware recovery sequencing are separate operational records.

## Security operations

| Activity | Operating purpose | Status |
|---|---|---|
| Updates and change management | Track software changes, affected service paths, and rollback/recovery requirements | Progressive updates reported, complete change history Not verified |
| SSH hardening | Govern administrative authentication and source access | Verified across VMs and LXC guests |
| PF and nftables maintenance | Keep routed and endpoint policy aligned with service roles | Configuration records, current behavior tests Not verified |
| Fail2Ban | Log-driven abuse response | Active services, SSH jail/log source, ban action/backend and block/unban events Verified |
| Wazuh and event analysis | Collect and evaluate security events | Components/agents verified, rule coverage and retention Not verified |
| Notifications and monitoring | Surface selected events and infrastructure conditions | Usage reported, effective alerts/delivery Not verified |
| DNS filtering | Resolve local names and apply Pi-hole blocking | Service and enabled blocking verified, lists/upstreams Not verified |
| Administrative MFA | Require an additional factor on applicable interfaces | Proxmox and pfSense Implemented, reported, using PIN + MFA |
| Certificate lifecycle | Maintain trust, expiry, and renewal | Proxy labels/CA service recorded, renewal results Not verified |
| Backup and restoration | Preserve data and validate recoverability | Scheduling/selection/retention, successful jobs and restore tests Verified |

## Logical recovery sequence

**Status — Reference recovery sequence, with restoration tests Verified**

1. Establish controlled administrative access and assess the physical host and storage state.
2. Recover or validate Proxmox, guest definitions, and required storage attachments.
3. Bring up pfSense routing and confirm the required bridge/VLAN paths.
4. Restore Core infrastructure services, especially DNS and any required VPN access.
5. Validate application data mounts and database state before application traffic resumes.
6. Bring up the security and metrics components needed for observation of the recovery.
7. Recover NPM-local entries, certificates, and application upstream reachability.
8. Recover public publication after the local application path is established.
9. Verify backup repositories, retained jobs, and restore-test results before declaring recovery complete.

The sequence describes recovery dependencies. The [backup assurance matrix](../06-backup-recovery/backups.md#backup-assurance) records the confirmed tests and the items classified as Not applicable to the stated scope.

## Administrative resilience

The planned management network separates administrative origins from ordinary traffic. A controlled alternate in-band ISP-LAN path is part of the resilience requirement. Recovery access details remain in private operational records. [Management design](../01-infrastructure/management-network.md).

## Functional dependency view

```mermaid
flowchart TB
    H["Host and storage"] --> V["Guest platform"]
    V --> R["Routing and segment connectivity"]
    R --> D["Configured DNS path"]
    V --> A["Application data and database"]
    D --> P["Internal proxy access"]
    A --> P
    P --> E["Public publication readiness"]
    V --> S["Security and metrics components"]
    V --> B["Backup components"]
```
