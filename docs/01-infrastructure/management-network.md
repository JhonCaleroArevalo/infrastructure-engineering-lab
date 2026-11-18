# Dedicated Management Network

[Documentation index](../README.md) · [Virtual network](proxmox-network.md)

**Status — Planned**

## Requirement and design decision

The planned management plane uses the P300's second Ethernet interface for a direct administrative-computer connection. The first physical interface retains the ISP-router connection. The management subnet is `10.99.0.0/24`, identified as `MGMT_VLAN` in logical diagrams.

The requirement is to centralize the source of administrative traffic and route access to other segments through pfSense policy. Existing references to tag 99 and `vmbr2` are configuration history. Operational restoration remains Planned.

## Layer-2 attachment

The physical computer-facing link carries one untagged access segment. An untagged dedicated-bridge design can present that segment directly to the third pfSense base interface. A VLAN-aware access design instead requires consistent management VLAN membership and PVID handling on the physical and guest-facing ports.

With tag 99 assigned at the Proxmox guest boundary in the VLAN-aware model, the guest-facing interface can carry untagged frames while the virtual switch maintains membership. The physical port must belong to the same management segment. Only one pfSense layer-3 attachment should terminate the management subnet.

The alternative of terminating tagged frames in a pfSense VLAN subinterface requires a corresponding tagged virtual attachment. The implementation choice remains Not verified. This design record establishes the intended access-link behavior without publishing a production configuration.

## Routed administrative traffic

```mermaid
flowchart LR
    C["Administrative computer<br/>MGMT_CLIENT"] -. "Planned · untagged access link" .-> N["Second physical NIC"]
    N -.-> B["vmbr2"]
    B -.-> P["Third pfSense vNIC<br/>MGMT_GATEWAY"]
    P -. "Role-specific administrative policy" .-> S["Authorized services in other segments"]
```

A client reaching another subnet selects `MGMT_GATEWAY`. pfSense evaluates the management-interface policy, selects the destination route, and forwards the packet to the target segment. The destination returns traffic through its own gateway. The established state and management-network route govern the return path.

## Addressing and separation

The management interface requires its own non-overlapping subnet. Assigning the aggregate `10.0.0.0/8` to another interface would conflict with the intended separation of more-specific internal networks.

The ISP-attached Proxmox host has a different default-gateway path from guests behind pfSense. Its management replies require a return route through the firewall or an explicitly reviewed translation policy. That part of the restored management path is Planned and must be validated together with the other routed destinations.

Ordinary application traffic remains in its service segments. Administrative access originates from the dedicated management segment, subject to the configured authorization policy. Enforcement, source restrictions, and recovery behavior remain Planned until implementation records exist.

## Administrative resilience

The design retains a controlled recovery path through the ISP-side LAN for management-link failures. This path shares infrastructure dependencies and is classified as an alternate in-band administrative path. Operational entry points and recovery instructions remain private.

The validation gates are link connectivity, unambiguous VLAN membership, gateway assignment, non-overlapping routes, role-scoped filtering, return connectivity, and a privately tested recovery procedure.
