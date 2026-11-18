# Odoo ERP Workload

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

## Recorded allocation

vm-app-odoo, VM103, has two vCPUs, 2 GiB RAM, a 50 GiB disk, OVMF/UEFI, and host CPU mode. Its vNIC attaches to the ERP VLAN through the internal bridge.

The VM is **Verified stopped** at the recorded snapshot. Odoo is the assigned application role. Guest OS details, application version, active service configuration, resolver settings, and runtime availability are **Not verified**.

## Network role

The ERP /24 has its own pfSense interface. Recorded network policy includes DNS, outbound connectivity, and cross-segment filtering. This documents the allocated network and policy context without presenting the stopped workload as an active service.

[Platform inventory](../../01-infrastructure/proxmox-inventory.md) · [Segment table](../../02-networking/routing-nat.md#network-segments)
