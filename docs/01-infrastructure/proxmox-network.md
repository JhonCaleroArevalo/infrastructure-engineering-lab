# Proxmox Virtual Network Architecture

[Documentation index](../README.md)

## Interface and bridge distribution

The ISP link attaches to `vmbr0`. The pfSense WAN vNIC shares that bridge with the Proxmox host's ISP-side interface. The host's recorded default gateway is the ISP router.

The pfSense LAN vNIC attaches to `vmbr1`. It carries the untagged native LAN and the internal 802.1Q VLANs. The native interface is `vtnet1` with `10.0.0.1/24`. Its VLAN subinterfaces provide separate gateways for five `/24` networks.

| Component | Recorded attachment | Status |
|---|---|---|
| Physical ISP link | Intel NIC `eno1` to `vmbr0` | Verified |
| pfSense WAN | First vNIC, `net0 / vtnet0`, on `vmbr0` | Verified |
| Internal LAN/trunk | Second vNIC, `net1 / vtnet1`, on `vmbr1` | Verified |
| Native LAN | Untagged `vtnet1`, `10.0.0.1/24` | Verified |
| Internal bridge | VLAN-aware `vmbr1`, recorded VID range 2–4094, virtual-only bridge | Verified |
| Additional bridge | `vmbr2` and third pfSense vNIC, with tag 99 recorded in Proxmox | Configuration recorded |
| Dedicated management access | Second physical NIC, `vmbr2`, management subnet | Planned |

## Logical topology

```mermaid
flowchart TB
    ISP["ISP router"] --- B0["vmbr0 · ISP-side bridge"]
    B0 --- H["Proxmox host"]
    B0 --- W["pfSense · vtnet0 WAN"]
    W --- R["pfSense routing and PF"]
    R --- T["vtnet1 · LAN/trunk vNIC"]
    T --- B1["vmbr1 · VLAN-aware bridge"]
    B1 --- N["Native LAN<br/>vtnet1 gateway /24"]
    B1 --- V10["vtnet1.10 · Infrastructure /24"]
    B1 --- V20["vtnet1.20 · Applications /24"]
    B1 --- V30["vtnet1.30 · Wireguard_VPN /24"]
    B1 --- V40["vtnet1.40 · Internal proxy and metrics /24"]
    B1 --- V50["vtnet1.50 · Public-service segment /24"]
    R -. "Planned management attachment" .-> B2["vmbr2 · second physical link"]
```

The pfSense VLAN interfaces perform inter-VLAN routing. Traffic between members of one broadcast domain can remain on `vmbr1`. Each guest vNIC's VLAN assignment determines its layer-2 membership.

The aggregate `10.0.0.0/8` describes the internal address space and a recorded discard route. Interface addressing remains per-subnet. [Network segments and routes](../02-networking/routing-nat.md).

## Management attachment

The recorded third vNIC attachment and the restored management network have different status. The older snapshot shows an incomplete physical bridge relationship. Restoring a dedicated administrative link requires an explicit, consistent mapping between the physical NIC, `vmbr2`, guest tagging, and the pfSense interface. [Planned management network](management-network.md).

The Proxmox VLAN-aware bridge handles a guest vNIC's configured VLAN tag at the virtual switching boundary. The physical access link's tagging mode must be documented separately. [Proxmox network documentation](https://github.com/proxmox/pve-docs/blob/master/pve-network.adoc).
