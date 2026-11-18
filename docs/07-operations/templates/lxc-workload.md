# LXC Workload Record Template

[Maintenance guide](../documentation-maintenance.md) · [LXC inventory](../../01-infrastructure/proxmox-inventory.md#lxc-containers)

Copy the Markdown inside the block into `docs/01-infrastructure/containers/<actual-lxc-name>.md`. Replace every `REPLACE_...` field, remove unused optional sections, and add the service chapter link. The links inside the block resolve from that destination directory.

```markdown
# REPLACE_ACTUAL_LXC_NAME — REPLACE_TECHNOLOGY_OR_STACK

[LXC inventory](../proxmox-inventory.md#lxc-containers) · [Service catalog](../../04-services/service-catalog.md)

## Role

REPLACE_SERVICE_PURPOSE_AND_ENGINEERING_ROLE

## Platform configuration

| Field | Recorded configuration |
|---|---|
| Proxmox ID | REPLACE_CT_ID |
| Operating system | REPLACE_DISTRIBUTION |
| Documented state and date | REPLACE_STATE_AND_OBSERVATION_DATE |
| CPU allocation | REPLACE_CORE_ALLOCATION |
| RAM limit | REPLACE_RAM_GIB_OR_MIB |
| Root filesystem | REPLACE_SIZE_GIB |
| Root storage | REPLACE_STORAGE_ROLE |
| LXC privileges | REPLACE_PRIVILEGED_OR_UNPRIVILEGED |
| LXC features | REPLACE_FEATURES |
| Bridge | REPLACE_BRIDGE |
| VLAN and segment | REPLACE_VLAN_AND_SEGMENT |
| Automatic startup | REPLACE_DOCUMENTED_STARTUP_SETTING |

## Runtime and services

| Technology | Execution model | Purpose | Status |
|---|---|---|---|
| REPLACE_TECHNOLOGY | REPLACE_NATIVE_SYSTEMD_OR_DOCKER_COMPOSE | REPLACE_FUNCTION | REPLACE_IMPLEMENTED_VERIFIED_OR_PLANNED |

Add the link to the service chapter here. Describe application behavior and service-level configuration in that chapter.

## Network relationships

Describe this guest's communication role and link to its entries in the shared [connectivity matrix](../../02-networking/connectivity-matrix.md). Maintain authorized sources, destinations, protocols, and purposes in that matrix. Link DNS, proxy, TLS, or tunnel records when the service uses them.

## Persistence and recovery

Describe additional disks, bind mounts, persistent data, and dependencies by role. Link the applicable [backup and recovery scope](../../06-backup-recovery/backups.md). State backup coverage only when it has been established for this guest.

## Operational integrations

Link the applicable [security control record](../../03-security/controls-matrix.md), [Docker inventory](../../03-security/docker-networking.md), and [monitoring coverage](../../05-observability/monitoring.md). Describe only the integrations that apply to this guest.
```

## Inventory row

Add a completed row to the LXC table in `docs/01-infrastructure/proxmox-inventory.md`.

```markdown
| REPLACE_CT_ID | [REPLACE_ACTUAL_LXC_NAME](containers/REPLACE_ACTUAL_LXC_NAME.md) | REPLACE_SEGMENT |
```

## Service catalog row

Add a completed row to the workload table in `docs/04-services/service-catalog.md`.

```markdown
| REPLACE_CT_ID — [REPLACE_ACTUAL_LXC_NAME](../01-infrastructure/containers/REPLACE_ACTUAL_LXC_NAME.md) | REPLACE_DISTRIBUTION LXC | REPLACE_SEGMENT | REPLACE_TECHNOLOGIES | REPLACE_DEPLOYMENT_STATUS |
```
