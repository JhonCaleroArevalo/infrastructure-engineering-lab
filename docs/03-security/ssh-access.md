# Administrative SSH Access and MFA

[Documentation index](../README.md)

## Implementation status

I have verified SSH hardening across the VM/LXC fleet. The table covers authentication methods, source access, and Fail2Ban integration.

| Setting or control | Verification subject | Current status |
|---|---|---|
| Root access | Effective PermitRootLogin and applicable Match blocks | Verified |
| Public-key authentication | Enabled methods, accepted identity and authorization policy | Verified |
| Password method | Effective PasswordAuthentication for each host and context | Verified |
| Interactive authentication | KbdInteractiveAuthentication and AuthenticationMethods | Verified |
| PAM | UsePAM plus account, session, and authentication stack | Verified |
| Administrative source control | Relevant PF/host policies for each administrative origin | Verified |
| Fail2Ban integration | Enabled SSH jail, log source, action, and events | Verified |

## Authentication-method interaction

`UsePAM yes` can coexist with `PasswordAuthentication no`. PAM can provide account and session processing for key-authenticated connections. Keyboard-interactive authentication may still invoke PAM authentication. A password-free-access claim requires the effective interactive methods, authentication chains, and context-specific overrides to be checked together. [Debian OpenSSH manual](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html).

The table records confirmed control coverage. Host-specific values and administrative source addresses remain private.

## MFA and reachability

| Interface | Deployment status | Exposure distinction |
|---|---|---|
| Proxmox administration | Implemented, reported — PIN + MFA | Recorded ISP-side private-LAN attachment |
| pfSense administration | Implemented, reported — PIN + MFA | Recorded private-LAN/interface reachability |
| Other administrative services | MFA Not verified | Access depends on each service and ingress path |

Private ISP-LAN reachability and Internet publication require separate access evaluations. Dedicated management access is [Planned](../01-infrastructure/management-network.md).

[Coverage matrix](controls-matrix.md) · [Fail2Ban](fail2ban.md)
