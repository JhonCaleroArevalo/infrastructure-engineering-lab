# Security Control Coverage

[Documentation index](../README.md)

## Recorded host coverage

nftables rulesets and active Fail2Ban services are documented across all ten running Linux guests. The policies below refer specifically to the recorded `inet filter` chains. They describe one part of each host's network processing.

| System | Segment | nftables record | input | forward | output | Filtering context |
|---|---|---|---|---|---|---|
| VM100 — vm-infra-core | Infrastructure | Verified | DROP | DROP | DROP | VPN transit, DNS, CA, and local services |
| VM102 — vm-app-nextcloud | Applications | Verified | DROP | Not verified | ACCEPT | Native web stack and local data services |
| CT104 — ct-app-jellyfin | Applications | Verified | DROP | ACCEPT | DROP | Docker also has recorded iptables forwarding policy and chains |
| CT105 — ct-infra-wazuh | Infrastructure | Verified | DROP | Not verified | DROP | Wazuh service and local backend processing |
| CT106 — ct-infra-npm | Internal services | Verified | ACCEPT | Not verified | ACCEPT | Proxy publication and Docker rules |
| CT107 — ct-infra-cloudflared | Public-service segment | Verified | ACCEPT | Not verified | ACCEPT | Running cloudflared and zone policy |
| CT108 — ct-infra-npm-public | Public-service segment | Verified | ACCEPT | Not verified | ACCEPT | Public proxy and role-specific backend policy |
| CT109 — ct-infra-dashboard | Internal services | Verified | ACCEPT | Not verified | ACCEPT | Metrics publication and loopback exporter |
| CT110 — ct-infra-urbackup | Infrastructure | Verified | ACCEPT | Not verified | ACCEPT | Backup-server communication |
| CT111 — ct-app-stirling | Applications | Verified | ACCEPT | Not verified | ACCEPT | Additional output DROP chain recorded outside this table scope |

CT104's recorded iptables FORWARD policy is DROP with Docker jumps. CT111 has an additional output chain with DROP policy. Combined results depend on hook ordering and matching rules. The public matrix preserves these distinctions without publishing the operational rulesets.

VM101 uses PF on FreeBSD. VM103 was stopped in the inventory snapshot. SSH hardening is Verified across the VM/LXC fleet. Other guest controls on VM103 and the DDNS updater's security configuration retain their separate verification scope.

## Fail2Ban and Wazuh

| System group | Fail2Ban service | Wazuh role |
|---|---|---|
| VM100, VM102, CT104, CT106 | Verified active | Verified remote agents |
| CT105 | Verified active | Verified local Manager, Indexer, Dashboard |
| CT107, CT108, CT109, CT110, CT111 | Verified active | Agent coverage Not verified |

Wazuh records four remote agents and a local server entry. Module enablement, event retention, custom detections, and alert delivery are separate verification subjects.

## Administrative controls

| Control | Implementation status | Verification status |
|---|---|---|
| SSH hardening | Implemented | Verified across VMs and LXC guests |
| Kernel maintenance | Implemented, reported progressive updates | Snapshot versions recorded privately, present patch completeness Not verified |
| Proxmox guest firewall flag | Configured on LXC vNICs | Global, node, and guest enforcement Not verified |
| Proxmox administrative MFA | Implemented, reported | Current access uses PIN + MFA |
| pfSense administrative MFA | Implemented, reported | Current access uses PIN + MFA |
| Dedicated management access | Planned | Operational restoration Not verified |
| Wazuh–Telegram notification customization | Implemented, reported | Effective rule, integration filters, and delivery Not verified |

[SSH access](ssh-access.md) · [Fail2Ban](fail2ban.md) · [Docker networking](docker-networking.md) · [Status conventions](../07-operations/documentation-scope.md)
