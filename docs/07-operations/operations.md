# Infrastructure Operations and Recovery Dependencies

[Documentation index](../README.md)

## Operating model

Proxmox manages guest execution and storage attachments. Native service units and Docker deployments manage workloads. Network operation depends on VLAN membership, routing, PF, guest filtering, and each service's delivery path.

The 30 November 2026 topology separates VPN termination, DNS resolution, remote administration, and configuration management into dedicated workloads. The [catalog](../04-services/service-catalog.md), [control matrix](../03-security/controls-matrix.md), and [DNS chapter](../04-services/dns-pihole.md) maintain their respective scope.

## Dependency matrix

| Service class | Dependencies | Operating relationship |
|---|---|---|
| Guest execution | Physical platform, Proxmox, system/application storage | Guest configuration and storage attachments |
| VPN access to servers | WireGuard VLAN 30, Linux forwarding, PF ingress, return route | Original VPN client source retained at pfSense |
| DNS | ct-infra-pihole, resolver selection, host-address permissions | Native Pi-hole in VLAN 10 |
| Administrative access | Agent, DNS, NPM-local HTTPS entry, Teleport | Agent initiates remote-access connection; OpenSSH service/socket inactive |
| Automation | Ansible controller, Teleport transport, 12-hour user certificate | Playbooks run over Teleport after initial SSH enrollment |
| Internal applications | Resolver, proxy, TLS, upstream policy, application/data | Independent client and upstream connections |
| Public Jellyfin | Public DNS, Cloudflare, connector, selected origin, application | Retained publication model |
| Security events | Wazuh agents and central components | WireGuard agent confirmed operating with relocated address |
| Metrics | Prometheus, Grafana, PVE Exporter | Monitoring deployment and target scope tracked separately |
| Backup/recovery | UrBackup, selected client data and retained jobs | Confirmed jobs/restores belong to the dated backup scope |

## Service management and automation

WireGuard and DuckDNS run on vm-infra-wireguard in Wireguard_VPN. Pi-hole runs natively on ct-infra-pihole. Other retained native services include cloudflared, UrBackup, Wazuh components, and Fail2Ban within their documented coverage. The [Docker inventory](../03-security/docker-networking.md) retains five recorded Docker hosts.

[Ansible](../04-services/automation/ansible.md) deployed Teleport agents over the initial OpenSSH path. Subsequent execution authenticates through Teleport with a 12-hour certificate. The service-management playbook checks the current state, disables OpenSSH when running, and clearly reports the action.

I confirmed that ssh.service and ssh.socket are inactive and their port 22 listeners are inactive on the agent-managed servers. Proxmox and pfSense are outside this agent deployment.

## Security operations

| Activity | Operating purpose | Current record |
|---|---|---|
| Docker service policy | Restrict published workloads individually | Static container IPs, NAT publication, forward DROP and required ports only |
| Proxy access lists | Authorize HTTPS requests by source and destination host | Specific VPN client denials before authorized subnet groups |
| VPN policy | Authorize individual clients and destination services | Dedicated VLAN, original sources, least-privilege PF/nftables |
| DNS policy | Admit authorized resolver clients | Host-address permissions on native Pi-hole LXC |
| Administrative authentication | Centralize Linux server access | Teleport MFA with Google Authenticator |
| Configuration management | Apply consistent service-state changes | Ansible via Teleport with 12-hour user certificate |
| Event analysis | Collect and evaluate security events | Wazuh, with the relocated WireGuard agent operating |
| Fail2Ban | Preserve the recorded service-protection history | Pre-Teleport service/jail/action/event baseline |
| Monitoring | Observe hardware and service behavior | Prometheus, Grafana, PVE Exporter |
| Hypervisor/firewall MFA | Protect separate administration | PIN + MFA, Implemented, reported |
| Certificate lifecycle | Separate web TLS and administrative certificates | NPM HTTPS and Teleport user certificates |
| Backup and restoration | Preserve selected data and validate recovery | Dated verification scope in the backup chapter |

## Logical recovery sequence

1. Establish controlled administrative access and assess host/storage state.
2. Restore Proxmox guest definitions and required storage attachments.
3. Restore pfSense routing, bridge/VLAN relationships, and the VPN return route.
4. Restore Pi-hole DNS and the WireGuard/DuckDNS endpoint as required.
5. Restore NPM-local and Teleport, then confirm the agents' administration path.
6. Restore the Ansible controller and a valid operational certificate for automation.
7. Validate application mounts and data before application traffic resumes.
8. Restore Wazuh and monitoring components for operational observation.
9. Recover public publication after its application and local dependencies.
10. Verify selected backup repositories, jobs, and applicable restore results.

This is a dependency model. It identifies that Teleport administration requires its DNS/proxy/service path to be available. Detailed recovery entry points and commands remain private. [Backup assurance](../06-backup-recovery/backups.md#backup-assurance).

## Administrative resilience

The dedicated management network remains [Planned](../01-infrastructure/management-network.md). Proxmox and pfSense retain separate administrative access. Controlled alternate in-band ISP-LAN recovery is a design requirement whose operational details remain private.

## Functional dependency view

```mermaid
flowchart TB
    H["Host and storage"] --> V["Guest platform"]
    V --> R["pfSense and segment connectivity"]
    R --> D["Pi-hole DNS"]
    R --> W["Dedicated WireGuard endpoint"]
    D --> N["NPM-local"]
    N --> T["Teleport remote administration"]
    T --> A["Ansible controller"]
    V --> S["Application data and services"]
    N --> S
    S --> E["Public publication readiness"]
    V --> O["Security, metrics, and backup components"]
```
