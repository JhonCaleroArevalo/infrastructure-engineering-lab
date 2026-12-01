# Layered Network Security

[Documentation index](../README.md)

## Control placement

The network design uses PF for routed boundaries, nftables for Linux endpoints and forwarding, Docker-managed networking for container publication, and application-level authorization. The [coverage matrix](controls-matrix.md) covers every recorded running Linux guest.

| Layer | Decision context | Lab implementation |
|---|---|---|
| Virtual switching | VLAN membership and layer-2 delivery | VLAN-aware internal bridge and guest tags |
| pfSense/PF | Routed ingress policy, connection state, NAT | WAN, native LAN, and five operational VLAN interfaces |
| Linux nftables | Local input/output or forwarded traffic | DROP on input, forward, and output with explicit workload permissions |
| Docker networking | DNAT, static container destinations, forward filtering | Five Docker-hosting LXC guests with manual per-service permissions |
| Reverse proxy | Requested host, source ACL, TLS termination, selected upstream | Separate NPM instances and source-based HTTPS access lists |
| Administrative access | Agent-initiated Teleport connections, MFA, short-lived certificates | OpenSSH service/socket inactive on managed servers |
| Application | User/session authorization and service behavior | Per-service configuration, verification scope varies |
| Detection | Events, agents, notifications | Wazuh and active Fail2Ban services |

## Hooks and namespaces

A locally originated packet uses output in its originating network namespace. Transit through a Linux router uses forward. Delivery to a local service uses input. Reverse-proxy containers and their LXC host occupy different network namespaces.

An accept verdict ends evaluation of that base chain. Later base chains at the same hook can still drop the packet. This matters when host filtering and Docker-managed rules coexist. [nftables reference](https://www.netfilter.org/projects/nftables/manpage.html).

## Docker-specific processing

Published-port traffic uses the restored NAT and forwarding path with docker-proxy disabled. Static Docker service addresses support explicit destination/port permissions under forward DROP on each Docker-hosting LXC. Host filter policy and Docker-generated rule contexts remain distinct. [Deployment inventory](docker-networking.md).

## Routed and switched access

East-west traffic across VLANs reaches pfSense. East-west traffic inside one broadcast domain can be switched locally. North-south service delivery additionally depends on the applicable ISP/NAT or tunnel ingress path.

The [connectivity matrix](../02-networking/connectivity-matrix.md) identifies the control points for each communication class. Profile-specific VPN permissions are preserved in the private evidence record and summarized by role publicly.

## Operational defense in depth

Preventive controls include segmentation, firewall rules, service authorization, and reported SSH hardening. Detective controls include Wazuh and Fail2Ban event processing within their verified configuration scope. Backup infrastructure provides recovery components, with restoration success tracked separately.

[Security architecture](security-posture.md) · [Packet traces](../02-networking/packet-flows.md)
