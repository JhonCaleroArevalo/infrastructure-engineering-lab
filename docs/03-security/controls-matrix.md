# Security Control Coverage

[Documentation index](../README.md) · [Security engineering](security-posture.md)

## Current Linux host policies

I confirmed DROP on input, forward, and output for every Linux VM/LXC, including the new infrastructure guests. Explicit permissions are maintained for each workload. The table describes Linux filter policies, not NAT-chain defaults or every Docker-generated chain.

| System | Segment | input | forward | output | Explicit-permission context |
|---|---|---|---|---|---|
| 100 — vm-infra-wireguard | Wireguard_VPN | DROP | DROP | DROP | VPN transport, forwarded client traffic, DuckDNS |
| VM102 — vm-app-nextcloud | Applications | DROP | DROP | DROP | Native web stack and data-service dependencies |
| CT104 — ct-app-jellyfin | Applications | DROP | DROP | DROP | Static Docker service destinations and media-stack ports |
| CT105 — ct-infra-wazuh | Infrastructure | DROP | DROP | DROP | Security-event services and local backend dependencies |
| CT106 — ct-infra-npm | Internal services | DROP | DROP | DROP | Reverse proxy, HTTPS ACLs, static Docker destination |
| CT107 — ct-infra-cloudflared | Public-service segment | DROP | DROP | DROP | Native tunnel connector and service dependencies |
| CT108 — ct-infra-npm-public | Public-service segment | DROP | DROP | DROP | Static public-proxy Docker destination and authorized upstream |
| CT109 — ct-infra-dashboard | Internal services | DROP | DROP | DROP | Static Prometheus, Grafana, and exporter destinations |
| CT110 — ct-infra-urbackup | Infrastructure | DROP | DROP | DROP | Backup service and selected client communication |
| CT111 — ct-app-stirling | Applications | DROP | DROP | DROP | Static Stirling-PDF destination and application service |
| CT112 — ct-infra-teleport | Infrastructure | DROP | DROP | DROP | Remote-access service and agent/proxy communication |
| CT113 — ct-infra-ansible | Infrastructure | DROP | DROP | DROP | Automation and certificate-authenticated Teleport access |
| CT114 — ct-infra-pihole | Infrastructure | DROP | DROP | DROP | Native DNS and individual host-address permissions |

These thirteen guest policies are Verified through my operational confirmation of 30 November 2026. They supersede the earlier chain-policy snapshot. pfSense uses PF, and the Proxmox hypervisor is outside this guest-policy table.

## Application and access controls

| Component | Implemented control | Record |
|---|---|---|
| WireGuard | Dedicated VLAN 30 and client source preservation | Per-client PF and endpoint authorization |
| Pi-hole | Native resolver with individual host-address DNS permissions | Separate DNS LXC and endpoint policy |
| Docker services | Static container addresses and per-service port permissions | Manual review across all five Docker-hosting LXC guests |
| Docker publication | userland-proxy=false and restored NAT rules | Published delivery filtered in forward |
| NPM-local | Three specific VPN client denials before authorized subnet groups | Per-Proxy-Host HTTPS request control |
| Linux server administration | Teleport agents, former OpenSSH service/socket and port 22 inactive | Verified by operational confirmation |
| Teleport MFA | Google Authenticator | Implemented, reported |
| Ansible credentials | Teleport-issued certificate with 12-hour validity | Implemented, reported |

[Docker rules](docker-networking.md) · [Proxy ACLs](npm-access-control.md) · [Administrative access](ssh-access.md).

## Fail2Ban and Wazuh

Fail2Ban service/jail/action/event verification belongs to the pre-Teleport administration baseline. Its status describes that dated deployment phase.

| Recorded systems | Fail2Ban baseline | Wazuh record |
|---|---|---|
| Earlier guest ID 100, VM102, CT104, CT106 | Verified active in earlier baseline | Recorded remote agents |
| CT105 | Verified active in earlier baseline | Manager, Indexer, Dashboard |
| CT107–CT111 | Verified active in earlier baseline | Coverage maintained independently |

Wazuh on vm-infra-wireguard is confirmed working after relocation. The four recorded remote agents and local server entry retain their documented scope. Module enablement, retention, and notification configuration have separate records.

## Administrative and maintenance controls

| Control | Implementation | Scope |
|---|---|---|
| Linux remote access | Teleport with agent-initiated connections | Proxmox and pfSense excluded from agent enrollment |
| Kernel maintenance | Progressive updates, reported | Patch inventories retained privately |
| Proxmox guest firewall flag | Recorded LXC vNIC configuration | Separate from global/node/guest enforcement |
| Proxmox administrative MFA | PIN + MFA, Implemented, reported | Separate hypervisor administration |
| pfSense administrative MFA | PIN + MFA, Implemented, reported | Separate firewall administration |
| Dedicated management segment | Planned | Future administrative network |
| Wazuh–Telegram customization | Implemented, reported | Notification rule and delivery scope documented separately |

[Fail2Ban](fail2ban.md) · [Wazuh](../04-services/security/wazuh.md) · [Status conventions](../07-operations/documentation-scope.md)
