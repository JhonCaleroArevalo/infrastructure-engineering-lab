# Security Engineering and Hardening

[Documentation index](../README.md) · [Control coverage](controls-matrix.md) · [Docker filtering](docker-networking.md) · [HTTPS access lists](npm-access-control.md)

## Security design

I configure security at the routing boundary, the Linux host, the Docker forwarding path, the reverse proxy, and the administrative access layer. Each layer has a defined role. Network segmentation determines where traffic travels; explicit permissions determine which services it can reach.

The current implementation combines default-deny host filtering with service-specific exceptions. I manually reviewed the Docker workloads and admitted the ports needed for each service instead of leaving forwarding broadly permitted.

## Implemented controls

| Method or technology | Implementation in jaclab | Engineering purpose |
|---|---|---|
| Network segmentation | Dedicated VLANs for Infrastructure, Applications, Wireguard_VPN, Internal services, and public-service delivery | Separate workload roles and routed trust boundaries |
| pfSense/PF | Stateful inter-VLAN policy with authorized sources, destinations, and services | Control routed access and return traffic |
| Dedicated VPN endpoint | WireGuard in VLAN 30, separate from DNS and application servers | Route VPN access to the other server segments through pfSense |
| VPN source preservation | Client addresses retained from the WireGuard endpoint to PF | Apply client-specific firewall policy |
| Linux nftables | DROP policies on input, forward, and output across the Linux VM/LXC fleet | Require explicit host and transit permissions |
| Docker service filtering | Manually defined permissions for individual container IPs and required ports | Restrict each published workload and its forwarding path |
| Static Docker addressing | Existing dynamically assigned container addresses pinned as static assignments | Keep precise forwarding rules aligned with stable endpoints |
| NAT-based Docker publication | Docker userland proxy disabled; port delivery uses restored NAT rules | Filter container delivery in the forwarding path |
| NPM-local ACLs | Three restricted VPN client identities denied before broader authorized source groups | Add per-service HTTPS request authorization |
| Pi-hole isolation | Native DNS resolver in its own LXC with individual host-address permissions | Separate name resolution from VPN termination and limit DNS access |
| Teleport | Agent-initiated remote administration through the internal HTTPS proxy | Centralize server access without exposed OpenSSH daemons |
| MFA | Google Authenticator for Teleport; PIN + MFA for Proxmox and pfSense | Require an additional authentication factor |
| Short-lived administrative credentials | Teleport-issued Ansible user certificate valid for 12 hours | Bound the validity of automation credentials |
| OpenSSH withdrawal | ssh.service and ssh.socket inactive; former port 22 listeners inactive on agent-managed servers | Remove the former direct OpenSSH access path |
| Ansible | Agent deployment and repeatable service-state checks, conditional disabling, and action reporting | Apply administrative changes consistently |
| Wazuh | Central security components and recorded agents, including the relocated WireGuard agent | Collect and analyze security events |
| Fail2Ban | Recorded service/jail/action/event verification from the pre-Teleport administration phase | Retain the documented authentication-abuse response history |
| Maintenance | Reported progressive Linux/kernel updates and review of affected service paths | Maintain the operating platform and its control dependencies |

Current default-deny, Docker addressing/NAT, service filtering, and proxy ACL measures are documented from my operational confirmations of 30 November 2026. Earlier detection, maintenance, and recovery records retain their individual dates and scope.

## Manual Docker hardening

For each Docker-hosting LXC, I reviewed the services, their container destinations, and the ports needed for their operation. The policy is specific to the workload rather than a blanket permission for the entire bridge or host.

The work covers Prometheus, Grafana Enterprise, and PVE Exporter on ct-infra-dashboard; Jellyfin and Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, and FlareSolverr on ct-app-jellyfin; both Nginx Proxy Manager instances; and Stirling-PDF.

I disabled Docker's userland proxy using userland-proxy=false and restored NAT-based publication. Independently, I made each Docker service's existing address static, retaining its former dynamically assigned address. The static assignment stabilizes the destination used in explicit forward-chain permissions. NAT selects the container destination; filtering authorizes the packet.

[Docker implementation and packet path](docker-networking.md).

## Layered service authorization

```mermaid
flowchart LR
    C["VPN client"] --> W["WireGuard<br/>Dedicated VLAN 30"]
    W --> P["pfSense<br/>Original client source and service policy"]
    P --> N["NPM-local<br/>HTTPS access list"]
    N --> U["Separate upstream connection<br/>pfSense when crossing VLANs"]
    U --> D["Docker host<br/>DNAT and forward DROP with explicit permits"]
    D --> A["Static container destination<br/>Authorized application port"]
```

This is the proxied Docker service path. Direct service access has its own PF and endpoint permissions. A rejected HTTPS request is stopped at NPM before the corresponding upstream request. Backend forwarding policy independently governs the connection originated by NPM.

DNS determines an address. NPM ACLs decide whether a source can request a protected Proxy Host. These are separate authorization stages. [HTTPS ACL policy](npm-access-control.md).

## Host and segment boundaries

DROP applies to the Linux filter policies on input, forward, and output. Explicit permissions account for the traffic required by each workload. The [control matrix](controls-matrix.md) lists the Linux guests and separates this host policy from pfSense's PF processing.

VLAN boundaries constrain cross-segment access. Same-VLAN switching can remain local to the bridge, where endpoint filtering supplies another control. Docker bridge communication, published ports, and host-local traffic have their own processing contexts.

## Administrative access and automation

Teleport agents initiate their connection to the internal HTTPS entry point. I authenticate with MFA, and Ansible uses a 12-hour user certificate for its Teleport-backed execution. Proxmox and pfSense retain separate administrative interfaces with MFA.

Ansible first deployed the agents through the former OpenSSH path. Subsequent administration uses Teleport, and the OpenSSH service/socket and former port 22 listeners are inactive on managed Linux servers. [Administrative access](ssh-access.md) · [Teleport](../04-services/security/teleport.md) · [Ansible](../04-services/automation/ansible.md).

## Detection, monitoring, and recovery

Wazuh provides security-event collection and analysis within its documented agent and rule scope. Prometheus and Grafana provide operational visibility into hardware and services. These functions complement preventive filtering.

UrBackup, application persistence, and the recovery dependency model provide the documented recovery layer. Backup job and restoration assurances retain the dated scope in the [backup chapter](../06-backup-recovery/backups.md).

## Planned management separation

The dedicated management network remains Planned. Its design separates administrative origins and preserves a controlled alternate recovery principle. [Management design](../01-infrastructure/management-network.md).

[pfSense policy](pfsense-policies.md) · [Packet traces](../02-networking/packet-flows.md) · [Wazuh](../04-services/security/wazuh.md)
