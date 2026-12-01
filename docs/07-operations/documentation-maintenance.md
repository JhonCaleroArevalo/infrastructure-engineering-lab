# Adding and Maintaining Workload Documentation

[Documentation index](../README.md) · [LXC inventory](../01-infrastructure/proxmox-inventory.md#lxc-containers) · [LXC template](templates/lxc-workload.md)

## Documentation layout

Each Proxmox LXC has a workload record under `docs/01-infrastructure/containers/`, named after the actual guest. A workload record contains its platform configuration, placement, runtime, and storage attachments. Service chapters explain application behavior and engineering decisions. Shared matrices describe communication paths and control coverage.

```text
docs/
├── 01-infrastructure/
│   ├── proxmox-inventory.md
│   └── containers/
│       ├── ct-app-jellyfin.md
│       ├── ct-app-stirling.md
│       └── ct-infra-*.md
├── 02-networking/
├── 03-security/
├── 04-services/
│   ├── service-catalog.md
│   ├── applications/
│   ├── connectivity/
│   ├── media/
│   └── security/
├── 05-observability/
├── 06-backup-recovery/
├── 07-operations/
│   ├── documentation-maintenance.md
│   └── templates/lxc-workload.md
└── 08-case-studies/
```

## Where each fact belongs

| Information | Primary document | Other documents use |
|---|---|---|
| CT ID, OS, CPU, RAM, root filesystem, LXC flags, bridge/VLAN attachment, startup, additional mounts | Individual LXC record | Links to the record |
| Platform overview and workload discovery | [Proxmox inventory](../01-infrastructure/proxmox-inventory.md) | Short overview and navigation |
| Workload-to-service mapping | [Service catalog](../04-services/service-catalog.md) | Service names and links |
| Application architecture, dependencies, and service behavior | Relevant service chapter | Short description and links |
| Authorized source, destination, protocol, and purpose | [Connectivity matrix](../02-networking/connectivity-matrix.md) | References to the affected relationship |
| Host filtering, Fail2Ban, Wazuh coverage, and Docker publication context | [Control matrix](../03-security/controls-matrix.md) and [Docker inventory](../03-security/docker-networking.md) | References to those control records |
| DNS and reverse-proxy entries | [DNS coverage](../04-services/dns-pihole.md) and [proxy matrix](../04-services/reverse-proxy-publication.md) | References to the relevant access path |
| Scrape targets, dashboards, and exporters | [Monitoring](../05-observability/monitoring.md) | Links from the workload or service |
| Backup selection, retention, and restoration scope | [Backup and recovery](../06-backup-recovery/backups.md) | Links from the workload or service |

CPU, RAM, disk sizes, and individual LXC flags are maintained in the workload record. Service chapters link to those values. This keeps resource changes in one place.

## Add an LXC

1. Copy the [LXC template](templates/lxc-workload.md) to `docs/01-infrastructure/containers/<actual-lxc-name>.md`. Use the name configured in Proxmox, such as the existing `ct-app-jellyfin` or `ct-infra-wazuh` naming patterns. A Docker container inside an existing LXC belongs in that guest's runtime section and service chapter.
2. Replace each `REPLACE_...` field with the documented value. Record the CT ID, observation date, OS, resources, bridge, VLAN, LXC flags, startup behavior, and persistence. Remove unused optional sections. A template is a starting point and carries no deployment or verification status.
3. Add one linked row to the [LXC inventory](../01-infrastructure/proxmox-inventory.md#lxc-containers) and one workload-to-service row to the [catalog](../04-services/service-catalog.md#workload-inventory). Link the new record to the relevant service chapter. Add a service chapter only when a new application or distinct stack needs its own explanation.
4. Update the applicable shared records in the table below. Establish each new guest's control coverage and backup selection individually.
5. Add the service chapter to the [documentation index](../README.md) when it introduces a new service. Update the main README's overview or topology when the addition changes the architecture or capabilities presented there.
6. Review the change in the local repository preview and check the changed links, tables, diagrams, status labels, and public content before preparing it for GitHub.

## Update related records when applicable

| Change introduced by the LXC | Update |
|---|---|
| Every new LXC | Linked inventory row, workload record, catalog row, documented host-control coverage |
| New authorized communication | Connectivity matrix and affected pfSense/VPN policy description |
| Docker workloads or changed port publication | Static container assignment, explicit destination/port permissions under DROP, NAT delivery, Docker inventory, and service chapter |
| DNS record, internal HTTPS entry, or public service | DNS/proxy matrices, assigned NPM access list and client exceptions, TLS or Cloudflare Tunnel chapter as applicable |
| Exporter, scrape target, dashboard, or alert | Monitoring chapter |
| Backup selection or restoration dependency | Backup chapter and recovery dependencies |
| New VLAN, bridge, route, storage class, or shared dependency | Corresponding infrastructure/network chapter and affected diagram |

Existing counts describe a dated baseline. When incorporating a new observation, update affected totals together and retain any historical comparison with its date. Check the README, Proxmox inventory, catalog, control coverage, Docker inventory, resolver coverage, and operations chapter for affected counts or statements such as “all guests.” New guests receive their own status using the [documentation conventions](documentation-scope.md).

## Service files and review

Use lowercase, hyphenated filenames and actual technology names. Place a new application under `04-services/applications/`, a connectivity service under `connectivity/`, a media stack under `media/`, and a security service under `security/`. Create a new service group when a distinct category needs one. Monitoring and backup services remain in their established chapters.

The template's links are written for a file in `01-infrastructure/containers/`. Adjust relative links when a document moves elsewhere. Keep workload links bidirectional between the LXC record and its service chapter.

Before publication, check that each assertion matches its configuration record or operational confirmation. Keep credentials, keys, tokens, operational guest addresses, administrative DNS endpoints, and detailed recovery commands in the excluded internal records. Publish only the sanitized engineering description and links that are useful to the portfolio.
