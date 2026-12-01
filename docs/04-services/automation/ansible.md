# Ansible Configuration Management

[Service catalog](../service-catalog.md) · [LXC record](../../01-infrastructure/containers/ct-infra-ansible.md)

## Controller and purpose

ct-infra-ansible, CT113, is the configuration-management controller in VLAN 10. I use Ansible to repeat administrative changes consistently across servers and to report the resulting actions.

## Deployment sequence

1. Use the existing OpenSSH access to deploy Teleport agents to the managed servers.
2. Establish the agents' remote-access path through Teleport and NPM-local.
3. Authenticate the Ansible user with a Teleport-issued certificate valid for 12 hours.
4. Execute subsequent playbooks through the Teleport integration.
5. Check the OpenSSH service state, disable it when running, and report the change.

Both ssh.service and ssh.socket are confirmed inactive on the agent-managed servers, and their former port 22 listeners are inactive.

## Transport and authentication

Ansible uses the Teleport remote-access integration after the initial enrollment. This removes the dependency on an exposed OpenSSH server daemon on each managed guest. The server-access session still uses the protocols provided by Teleport; HTTPS/TLS is the proxy transport entry point.

The documented workflow uses user certificates with a 12-hour lifetime. The certificate must be valid for the administrative execution. [Official Ansible integration](https://goteleport.com/docs/connect-your-client/third-party/ansible/).

## Engineering outcome

The workflow replaces repeated manual service changes with a repeatable state check, conditional action, and clear execution reporting. It separates initial enrollment from ongoing certificate-authenticated administration.

[Teleport](../security/teleport.md) · [Administrative access](../../03-security/ssh-access.md)

This chapter describes the implemented workflow confirmed on 30 November 2026. Private inventory, credentials, certificates, and operational command output remain excluded.
