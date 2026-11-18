# Pi-hole and DNS Resolution

[Documentation index](../README.md)

## Deployment and naming role

Pi-hole FTL runs on vm-infra-core in Infrastructure. DNS listeners, the web interface, and enabled blocking are Verified in the supplied records. nftables on the guest processes queries according to source and interface.

The internal naming zone is `andhomelab.duckdns.org`. Pi-hole's local records direct configured clients to NPM-local or the firewall's direct administrative destination. DNS resolution and proxy selection are separate steps.

## Resolver coverage

| Client/component | Recorded resolver behavior | Status |
|---|---|---|
| CT104–CT111, all eight LXC guests | Pi-hole configured as nameserver | Verified |
| VM102 — Nextcloud | Pi-hole plus a public resolver entry | Verified |
| WireGuard clients | DNS access through wg0 allowed by the recorded endpoint rules | Permission recorded, per-client DNS profile Not verified |
| VM100 — Core | Runs Pi-hole, own upstream resolver configuration incomplete in records | Not verified |
| VM101 — pfSense | Unbound listener recorded | Forwarder/recursive relationship with Pi-hole Not verified |
| VM103 — Odoo | VM stopped in supplied snapshot | Guest DNS Not verified |
| Proxmox host | ISP-side networking recorded | Host resolver configuration Not verified |
| ISP-side DHCP clients | ISP-provided DNS advertised by router DHCP | Verified advertisement |
| DDNS updater | Reported deployment | Resolver configuration Not verified |

Some guests expose a local systemd-resolved stub. A local stub and its upstream resolver are separate configuration layers. The matrix defines the infrastructure-wide scope and its documented exceptions.

## Local DNS inventory

Eleven local records are represented in the source consolidation. Ten target NPM-local. One targets the firewall's private WAN-side administrative endpoint. Operational addresses are redacted.

| Record role | Public representation | Internal DNS destination |
|---|---|---|
| Jellyfin | `stream.andhomelab.duckdns.org` | ct-infra-npm |
| Nextcloud | `cloud.internal-service.example` | ct-infra-npm |
| Grafana | `metrics.internal-service.example` | ct-infra-npm |
| UrBackup | `backup.internal-service.example` | ct-infra-npm |
| Stirling-PDF | `pdf.internal-service.example` | ct-infra-npm |
| Pi-hole interface | `dns-admin.internal-service.example` | ct-infra-npm |
| Wazuh Dashboard | `security.internal-service.example` | ct-infra-npm |
| Proxmox interface | `hypervisor.internal-service.example` | ct-infra-npm |
| Internal proxy panel | `proxy-local.internal-service.example` | ct-infra-npm |
| Public proxy panel | `proxy-public.internal-service.example` | ct-infra-npm |
| Firewall interface | `firewall.internal-service.example` | FIREWALL_WAN |

The `.example` entries are anonymized names. The stream record is reported in the DNS inventory and has a matching documented Proxy Host. A fresh DNS query result remains Not verified.

## Routed queries

Applications, ERP, Internal services, and Public-service VLAN policies contain selected Pi-hole DNS permissions. vm-infra-core input rules also apply. Same-Infrastructure queries can be switched within that VLAN.

```mermaid
flowchart LR
    C["Configured resolver client"] --> R["pfSense<br/>when crossing VLANs"]
    R --> H["vm-infra-core input policy"]
    H --> D["Pi-hole FTL"]
```

The [DDNS updater](connectivity/duckdns.md) manages the public-address association. Pi-hole handles local responses for clients that select it.
