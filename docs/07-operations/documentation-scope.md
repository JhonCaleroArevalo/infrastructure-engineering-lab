# Documentation Scope and Disclosure Conventions

[Documentation index](../README.md)

## Evidence status

The baseline is the earlier technical consolidation dated 17 November 2026. It describes Proxmox inventory, guest service states, PF/nftables output, router screenshots, DNS entries, and internal Proxy Hosts. Raw configuration exports remain outside the public edition.

| Label | Meaning in this edition |
|---|---|
| Implemented | Deployment or practice reported by the project or represented in the supplied records. Verification is stated separately |
| Verified | Configuration, runtime observation, or completed check recorded in the consolidation or explicitly confirmed through my operational checks |
| Planned | Intended architecture awaiting implementation evidence |
| Not verified | Effective settings, runtime behavior, or results unsupported by the available material |

The review dated 18 November 2026 adds project statements about management restoration, ISP routing behavior, domains, proxy access, and Telegram notifications. Logical traces describe routing and filtering under their stated conditions. They do not constitute new packet captures or availability measurements.

My operational confirmations supplement the baseline for SSH hardening, the specified Fail2Ban controls, backup scheduling/retention, successful jobs, and restoration tests. I currently access Proxmox and pfSense using PIN + MFA, recorded as Implemented, reported.

The topology update of 30 November 2026 supersedes the earlier consolidated service placement. It establishes dedicated WireGuard/DuckDNS, native Pi-hole, Teleport/Ansible, and the OpenSSH service/socket withdrawal. The new LXC records preserve supplied disk units and resource values without inheriting unreported OS, storage, privilege, or startup settings.

The additional security confirmations on 30 November establish DROP policies on every Linux guest's input/forward/output chains, manual service-by-service Docker filtering, static container assignments, disabled userland proxy with restored NAT publication, and NPM-local source ACLs. These operational confirmations supersede earlier chain-policy defaults. The three restricted VPN client addresses remain anonymized.

## Public representations

Actual VM/LXC names such as vm-infra-wireguard, ct-app-jellyfin, ct-infra-npm, ct-infra-npm-public, and ct-infra-cloudflared are retained alongside technology names. Functional endpoint labels such as FIREWALL_WAN and MGMT_GATEWAY protect operational addresses or identify planned endpoints.

The subnet table preserves architectural prefixes and verified pfSense interface gateways. It separates them from guest addresses. Inventory IDs and workload names support cross-document consistency. Software patch inventories, peer identities, administrative DNS endpoints, recovery entry details, and full firewall rules remain private.

The project name is jaclab. Existing DNS zones and service domains retain their infrastructure meaning, including andhomelab.duckdns.org.

`internal-service.example` and other explicitly identified `.example` names are anonymized administrative-name representations. They are documentation names. Public examples use `stream.andhomelab.duckdns.org` and `play.jacnix.lat` where authorized for this edition.

## Domains and service paths

| Domain | Documented role |
|---|---|
| `andhomelab.duckdns.org` | Reported internal naming zone and DuckDNS-managed public-address association |
| `stream.andhomelab.duckdns.org` | Internal Jellyfin name, with its internal proxy destination represented functionally |
| `jacnix.lat` | Reported registered public domain |
| `play.jacnix.lat` | Reported public Jellyfin hostname |

An administrative interface reachable from the ISP-side private LAN has LAN reachability. Internet exposure depends on the actual ingress, forwarding, filtering, and service configuration.

## Publication scope

This repository presents architecture, implementation records, and representative engineering cases for a personal lab. Security findings, per-file correction reports, the disclosure audit, and detailed verification actions are maintained in excluded internal records.
