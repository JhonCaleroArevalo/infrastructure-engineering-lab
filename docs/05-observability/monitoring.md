# Prometheus, Grafana, and Monitoring

[Documentation index](../README.md)

## Deployment and scope

[ct-infra-dashboard, CT109](../01-infrastructure/containers/ct-infra-dashboard.md) runs Prometheus, Grafana Enterprise, and PVE Exporter in Docker on Debian. vm-infra-core runs Node Exporter as a systemd service. These components are Verified in the supplied records.

I use the stack for CPU, memory, storage utilization, and Proxmox I/O delay. Exact targets, scrape configuration, Grafana data sources, queries, collection intervals, retention, and alert rules are Not verified.

| Component | Recorded connection scope | Function |
|---|---|---|
| Prometheus | Guest service listener | Time-series collection component |
| Grafana Enterprise | Guest dashboard listener, internal proxy entry | Metrics visualization component |
| PVE Exporter | Guest-loopback listener | Proxmox exporter component |
| Node Exporter | vm-infra-core service listener | System exporter component |

## Functional monitoring model

```mermaid
flowchart LR
    X["Exporter components"] -. "Targets Not verified" .-> P["Prometheus"]
    P -. "Data source configuration Not verified" .-> G["Grafana"]
    G -. "Reported use" .-> O["CPU · RAM · Storage · I/O delay"]
```

The loopback binding of PVE Exporter must be reconciled with the actual scrape network namespace. A local listener alone does not establish which container can reach it. That reachability remains Not verified.

## Service access and operations

Grafana is one of the ten recorded NPM-local Proxy Hosts. Its administrative name is anonymized in the public [proxy matrix](../04-services/reverse-proxy-publication.md#internal-proxy-access-matrix).

Monitoring operations distinguish service uptime, reachable targets, query results, and notification delivery. Wazuh provides the separately documented security-event collection components. [Wazuh](../04-services/security/wazuh.md).

[Hardware interpretation](hardware-health.md) · [Operations](../07-operations/operations.md)
