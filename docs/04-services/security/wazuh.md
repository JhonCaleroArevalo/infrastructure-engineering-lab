# Wazuh Detection and Telegram Notifications

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

## Verified deployment

[ct-infra-wazuh, CT105](../../01-infrastructure/containers/ct-infra-wazuh.md) hosts Wazuh Manager, Indexer, Dashboard, and Filebeat on an Ubuntu LXC in Infrastructure. Its workload record maintains platform resources and placement.

Agent, registration, dashboard, and API listeners are recorded. Indexer listeners are bound to guest loopback. Operational addresses, agent IDs, exact versions, and administrative endpoints remain private.

| Agent location | Role |
|---|---|
| vm-infra-wireguard — guest ID 100 | Dedicated VPN endpoint in VLAN 30 |
| vm-app-nextcloud — VM102 | Application guest |
| ct-app-jellyfin — CT104 | Media and Docker host |
| ct-infra-npm — CT106 | Internal reverse proxy |
| Local server | Wazuh central components |

These are the four recorded remote agents plus the local server. SCA/FIM configuration, retention, custom rule deployment, and event-delivery results have their own verification scope.

## Telegram integration

**Status — Implemented, reported. Effective configuration and delivery Not verified.**

The reported integration sends selected Wazuh events through a Telegram bot. The reported customization raises a successful SSH-authentication event from level 3 to level 5 to make it eligible for notification.

| Part of the workflow | Verification status |
|---|---|
| Successful-login event and intended level 3 to 5 change | Reported |
| Effective rule identifier, parent match, level, conditions, and override/child relationship | Not verified |
| Notification filtering by level, rule, or event group | Not verified |
| Effective integration script and manager configuration | Not verified |
| Receipt of the selected event in Telegram | Not verified |
| Host/event coverage and duplicate suppression | Not verified |

Rule matching and integration filtering are distinct decisions. A severity change can affect which alerts qualify, while successful delivery also depends on the configured integration and its execution. [Wazuh custom rules](https://documentation.wazuh.com/current/user-manual/ruleset/rules/custom.html), [integration filters](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/integration.html).

## Notification model

```mermaid
flowchart LR
    A["Collected authentication event"] --> R["Wazuh rule evaluation"]
    R -. "Reported customization" .-> L["Selected event severity"]
    L -. "Filtering and delivery Not verified" .-> T["Telegram notification"]
```

The diagram is the reported workflow model. Bot tokens, private chat IDs, credential-bearing URLs, and real authentication messages are excluded from this edition.

[Security operations](../../03-security/security-posture.md) · [Coverage matrix](../../03-security/controls-matrix.md)
