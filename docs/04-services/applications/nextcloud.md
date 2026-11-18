# Nextcloud

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

## Implementation

vm-app-nextcloud, VM102, runs a native Nginx, PHP-FPM, PostgreSQL, and Redis stack on Debian in Applications. The recorded allocation is two vCPUs, 4 GiB RAM, and a 32 GiB system disk plus a dedicated data disk.

| Component | Recorded connection scope |
|---|---|
| Nginx | HTTP backend for NPM-local |
| PostgreSQL | Guest loopback |
| Redis | Guest loopback |
| PHP-FPM | Application runtime |
| UrBackup Client | Guest backup-client service |
| Wazuh Agent and Fail2Ban | Recorded active security components |

## Proxy and resolver integration

The application trusts NPM-local as a reverse proxy. The internal Proxy Host uses an HTTP upstream to Nginx, while the client-facing proxy entry carries a Let's Encrypt certificate label.

The resolver configuration contains Pi-hole and an additional public resolver. This gives the VM a different DNS dependency from the Pi-hole-only LXC configuration.

A direct HTTPS application permission appears in the private firewall records, while the native listener recorded here is HTTP. Direct guest HTTPS operation is Not verified.

## Persistence

The dedicated data disk is mounted inside the VM and hosts the application data directory. The backup client service and associated PF communication permission are Verified. Backup selection, scheduling, retention, successful jobs, and restoration tests are Verified. Application-consistent database/data recovery is Not applicable to the stated backup scope.

[Backup scope](../../06-backup-recovery/backups.md) · [Proxy matrix](../reverse-proxy-publication.md#internal-proxy-access-matrix)
