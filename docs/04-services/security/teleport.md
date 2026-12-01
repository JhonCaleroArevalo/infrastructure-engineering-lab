# Teleport Remote Administration

[Service catalog](../service-catalog.md) · [LXC record](../../01-infrastructure/containers/ct-infra-teleport.md)

## Service role

ct-infra-teleport, CT112, centralizes remote server administration in VLAN 10. Teleport agents are deployed on the servers except Proxmox and pfSense. Agents initiate their connections toward the Teleport service through the internal Nginx Proxy Manager HTTPS entry point.

I use Google Authenticator for Teleport MFA in a single-operator deployment. Administrative hostnames, identities, enrollment material, and certificate keys remain private.

## Connection model

```mermaid
flowchart LR
    U["Administrator or Ansible controller"] -->|"HTTPS entry point"| N["NPM-local"]
    A["Managed Linux servers<br/>Teleport agents"] -->|"Agent-initiated connection"| N
    N --> T["ct-infra-teleport<br/>Remote-access service"]
```

The diagram records the confirmed proxy relationship and connection initiation direction. Teleport carries server-access sessions over its tunnel. The exact proxy-to-Teleport scheme and port are configuration-specific. [Teleport TLS routing](https://goteleport.com/docs/reference/architecture/tls-routing/).

## Authentication and automation

| Consumer | Authentication and operation |
|---|---|
| Interactive administrator | Teleport login with Google Authenticator MFA |
| Ansible user | Teleport-issued certificate valid for 12 hours |
| Managed server | Enrolled Teleport agent with an outbound connection to the service entry point |

The deployment serves one administrator. Teleport enrollment, authorization, certificate authentication, and proxy reachability have distinct responsibilities.

## OpenSSH withdrawal

The agent-managed servers have ssh.service and ssh.socket disabled and inactive, with the former port 22 listeners inactive. Teleport provides the remote administration path. Proxmox and pfSense retain their separate administrative controls.

[Access model](../../03-security/ssh-access.md) · [Ansible workflow](../automation/ansible.md) · [Connectivity matrix](../../02-networking/connectivity-matrix.md)

Deployment, agent scope, MFA, and operational behavior are documented from my confirmations of 30 November 2026.
