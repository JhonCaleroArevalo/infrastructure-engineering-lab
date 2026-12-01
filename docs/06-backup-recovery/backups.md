# Storage, Backup Components, and Recovery Scope

[Documentation index](../README.md)

## Persistence model

| Data class | Recorded persistence | Recovery boundary |
|---|---|---|
| Hypervisor configuration and guest system storage | System SSD directory storage and thin pool | Host and guest definitions plus virtual system disks |
| LXC root filesystems | Application SSD storage or system LVM-thin, as recorded in each [LXC record](../01-infrastructure/proxmox-inventory.md#lxc-containers) | Guest root filesystems and application configuration |
| Nextcloud data | Dedicated disk presented to the VM, guest-mounted ext4 | File data plus application/database consistency |
| Media data | Hypervisor storage bind-mounted into ct-app-jellyfin | Bind-mounted data and container configuration |
| Backup repository | Additional 750 GiB volume on media/backup storage | Repository data and backup-server configuration |

The media bind mount and the backup-repository volume share a physical storage dependency. The documented backup scope includes the relevant guest data and configuration. Encryption and independent repository copies are classified as Not applicable for this portfolio's stated backup scope.

## UrBackup deployment

[ct-infra-urbackup, CT110](../01-infrastructure/containers/ct-infra-urbackup.md) runs UrBackup Server on Ubuntu. The retained application-client record covers vm-app-nextcloud, its mounted backup volume, and its PF communication permission. Backup membership is maintained independently for the revised topology.

The internal proxy has an UrBackup web-interface entry. Its operational hostname and backend address are redacted. [Proxy access matrix](../04-services/reverse-proxy-publication.md#internal-proxy-access-matrix).

## Backup assurance

The job and restoration confirmations below refer to the 18 November 2026 backup scope. New workloads receive their own backup selection and recovery scope.

| Subject | Status |
|---|---|
| Server and Nextcloud client active | Verified |
| Backup volume mounted with service ownership | Verified |
| Server-to-client authorization in PF | Verified |
| Job schedule, selection, and backup retention | Verified |
| Encryption and independent repository copies | Not applicable |
| Successful backup jobs | Verified |
| Application-consistent database/data recovery | Not applicable |
| File, guest, and full-infrastructure restore tests | Verified |
| Recovery-point and recovery-time objectives | Not applicable |

I have verified the job configuration, successful backup execution, and restoration tests listed above. Detailed job settings and test records remain private.

## Recovery dependencies

The recovery design accounts for host storage, guest definitions, virtual routing, DNS, application data, proxy configuration, and certificates. The backup assurance table defines the applicable scope. Restoring an application uses its matching data and service configuration.

The [operations recovery sequence](../07-operations/operations.md#logical-recovery-sequence) is a planning model. Detailed restore commands, repository access, keys, and administrative recovery entry points remain private.
