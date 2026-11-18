# Fail2Ban Service Protection

[Documentation index](../README.md)

## Recorded coverage

Fail2Ban is **Verified active** on VM100, VM102, and CT104–CT111, covering all ten running Linux guests in the supplied baseline. This includes core infrastructure, applications, both reverse proxies, the tunnel connector, metrics, security management, and backup services.

The [per-host control matrix](controls-matrix.md) is the exhaustive coverage reference.

## Operational integration

Fail2Ban integrates SSH log monitoring with the configured blocking action and firewall backend. I have verified the enabled SSH jail, monitored source, ban action/backend, and actual block and unban events.

| Aspect | Evidence scope |
|---|---|
| Running service | Verified |
| Enabled SSH jail and monitored log source | Verified |
| General versus per-host overrides | Not verified |
| Ban action and firewall backend | Verified |
| Failure windows and retry/ban policy | Not verified |
| Tightening relative to defaults | Not verified |
| Actual block and unban events | Verified |

Exact defensive timings, source exceptions, and detailed blocking rules remain private.

## Event handling

Block and unban events provide an operational record of Fail2Ban decisions alongside SSH authentication logs. Retention and event-forwarding configuration remain separate verification subjects.

[SSH access](ssh-access.md) · [Security operations](security-posture.md) · [Wazuh](../04-services/security/wazuh.md)
