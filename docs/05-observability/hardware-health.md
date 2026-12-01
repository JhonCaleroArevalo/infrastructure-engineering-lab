# Hardware and Capacity Monitoring

[Documentation index](../README.md)

## Operational purpose

I use the metrics stack to track resource pressure across the hypervisor and workloads. The [monitoring deployment](monitoring.md) identifies all recorded metrics components and their verification scope.

| Resource | Engineering question |
|---|---|
| CPU | How workload demand is distributed across the host's four physical cores |
| Memory | How measured usage relates to guest allocations and limits |
| Storage | How system, application, media, and backup capacity are consumed |
| I/O delay | How storage contention affects workload operation |
| Swap | How occupied swap relates to current swap-in/swap-out activity |

## Recorded capacity baseline

The historical 17 November 2026 snapshot reports approximately 19 GiB usable host memory and 32 GiB in configured allocations/limits across running guests. Approximately 8.5 GiB was available at the sample. The four vmstat intervals after the initial average showed zero swap-in and swap-out.

Allocation totals, available memory, and current swapping describe different measurements. This baseline supports capacity interpretation without establishing sustained performance or alert coverage.

## Metric validity

CPU, memory, storage, and I/O delay are reported monitoring interests. Exported metric names, per-guest availability, query semantics, and panel behavior are Not verified. An unavailable measurement must retain its unknown state in analysis.

Software image tags identify recorded deployment selections. The mutable tags in the source do not identify immutable build digests.

[Platform inventory](../01-infrastructure/proxmox-inventory.md) · [Storage dependencies](../06-backup-recovery/backups.md)
