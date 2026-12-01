# DuckDNS and Dynamic Address Management

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

**Status — Implemented, reported**

The DuckDNS updater runs on vm-infra-wireguard alongside WireGuard. It maintains the public Movistar address association for `andhomelab.duckdns.org`. Placement is confirmed in the 30 November 2026 topology update. Tokens and effective update configuration remain private.

## Naming responsibilities

| Namespace or service | Role |
|---|---|
| `andhomelab.duckdns.org` | Reported DuckDNS-managed name/address association and internal naming zone |
| Pi-hole local records | Internal answers pointing selected names to internal destinations |
| NPM-local | HTTPS service selection for internal names |
| Let's Encrypt | Certificate authority used by the recorded internal proxy entries |
| `jacnix.lat` | Separate registered public domain in the reported implementation |

Internal and external resolvers can return different destinations for the internal service names. The recorded Pi-hole answers identify the internal proxy path. The exact external DNS contents of all subdomains are Not verified.

## Operational dependencies

The updater depends on its own resolver and Internet access. NPM-local and Pi-hole preserve the internal service path independently of the public Jellyfin hostname's delivery path, while their own components and routing remain available.

API tokens, update URLs containing credentials, and account data remain private.

[Pi-hole](../dns-pihole.md) · [TLS lifecycle](../pki-tls.md) · [Jellyfin access](../media/jellyfin.md)
