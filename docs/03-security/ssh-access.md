# Administrative Access through Teleport

[Documentation index](../README.md) · [Teleport](../04-services/security/teleport.md) · [Ansible](../04-services/automation/ansible.md)

## Current access model

I administer the Linux servers through Teleport agents. Proxmox and pfSense are outside this agent deployment and retain their own administrative interfaces. The agents initiate connections toward the Teleport service through NPM-local using its HTTPS hostname.

| Control | Current implementation | Status |
|---|---|---|
| Linux server enrollment | Teleport agent on every server except Proxmox and pfSense | Verified by operational confirmation, 30 November 2026 |
| OpenSSH service | ssh.service disabled and inactive on agent-managed servers | Verified by operational confirmation |
| Socket activation | ssh.socket disabled and inactive on agent-managed servers | Verified by operational confirmation |
| OpenSSH listener | Former port 22 listeners inactive | Verified by operational confirmation |
| Interactive Teleport authentication | MFA using Google Authenticator | Implemented, reported |
| Ansible authentication | Teleport-issued user certificate with a 12-hour lifetime | Implemented, reported |
| Administrative deployment | Single-operator Teleport deployment | Implemented, reported |

## Protocol and service boundaries

Stopping OpenSSH removes that daemon's inbound access path. Teleport supplies its own server-access service. SSH sessions can be carried through the agent-initiated tunnel and the HTTPS/TLS proxy entry point. Ansible therefore operates without a directly reachable OpenSSH daemon on each managed server.

The integration uses Teleport-backed authentication and transport. Certificate authentication, tunnel transport, and operating-system account authorization have distinct responsibilities. [Teleport Ansible integration](https://goteleport.com/docs/connect-your-client/third-party/ansible/) · [TLS routing](https://goteleport.com/docs/reference/architecture/tls-routing/).

## Automation sequence

Ansible first deployed the Teleport agents using the available OpenSSH connections. Subsequent playbook execution uses the Teleport integration. The service-management playbook checks the service state, disables the applicable OpenSSH service when running, and reports the action taken.

Service/socket state and listening endpoints provide the operational record of the OpenSSH access withdrawal.

## Hypervisor and firewall administration

| Interface | Authentication | Scope |
|---|---|---|
| Proxmox | PIN + MFA, Implemented, reported | Outside Teleport agent enrollment |
| pfSense | PIN + MFA, Implemented, reported | Outside Teleport agent enrollment |

The dedicated management network remains [Planned](../01-infrastructure/management-network.md). Administrative identities, endpoint names, certificate material, and recovery procedures remain private.
