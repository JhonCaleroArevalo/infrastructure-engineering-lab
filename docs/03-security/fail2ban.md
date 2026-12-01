# Fail2Ban Service Protection

[Documentation index](../README.md)

## Recorded service-protection baseline

The 17 November consolidation and subsequent confirmations record active Fail2Ban services on the earlier VPN guest, Nextcloud, and CT104–CT111. The SSH jail, log source, ban action/backend, and block/unban events were confirmed during the 18 November review.

| Aspect | Verification at the earlier baseline |
|---|---|
| Running services | Verified |
| Enabled SSH jail and monitored log source | Verified |
| Ban action and firewall backend | Verified |
| Actual block and unban events | Verified |
| General/per-host overrides and timing policy | Separate private configuration scope |

These records describe the OpenSSH-based administration phase. In the 30 November model, Teleport agents provide Linux server access and the former OpenSSH service/socket listeners are inactive. The historical SSH jail results are not presented as tests of the Teleport service.

## Current administrative boundary

[Teleport](../04-services/security/teleport.md) supplies agent-based access and MFA. [Ansible](../04-services/automation/ansible.md) manages the service-state transition. Current service protection is documented by workload and access path in the [control matrix](controls-matrix.md).

Detailed timings, source exceptions, blocking rules, and security-event records remain private.

[Administrative access](ssh-access.md) · [Security operations](security-posture.md) · [Wazuh](../04-services/security/wazuh.md)
