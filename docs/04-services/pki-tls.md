# PKI, TLS Termination, and Certificate Lifecycle

[Documentation index](../README.md)

## Trust and naming roles

| Component | Responsibility | Verification status |
|---|---|---|
| Pi-hole | Local name resolution | DNS service and local records documented |
| DuckDNS | DNS zone/address management | Implemented, reported |
| NPM-local | Internal HTTPS entry points and upstream selection | Proxy entries and Let's Encrypt labels recorded |
| Let's Encrypt | Certificate authority associated with proxy certificate labels | Label presence Verified, issuance/validity checks Not verified |
| Step-CA | Internal certificate-authority service | Active service and listener Verified |
| NPM-public/Cloudflare path | Public-service TLS and origin configuration | Exact termination/origin settings Not verified |

DuckDNS supplies DNS functionality. Let's Encrypt is the certificate authority. DNS management, certificate issuance, and proxy termination have distinct operational responsibilities.

## Upstream encryption

The recorded internal proxy entries for Nextcloud, Jellyfin, PDF, Grafana, UrBackup, and the proxy panels use HTTP upstreams. Pi-hole and Proxmox entries configure HTTPS upstreams. The Wazuh entry has a private scheme/port discrepancy and its effective upstream behavior is Not verified.

Nextcloud trusts NPM-local as its reverse proxy in the application configuration. Its native web listener is HTTP. The public representation uses the proxy role instead of the operational trusted-proxy address.

## Renewal and ACME

Automated renewal is a certificate-lifecycle requirement. The actual ACME challenge type, client renewal schedule, credentials, recent renewal result, certificate expiry, and chain validation are **Not verified**.

ACME validation can use different challenge mechanisms. A DNS provider association alone does not identify the configured challenge or prove renewal automation. [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/).

## Internal authority

Step-CA runs on vm-infra-core. Certificate issuance, trust distribution, renewal consumers, and revocation/rotation procedures remain Not verified. CA private keys and identity material stay outside the public edition.

[Proxy matrix](reverse-proxy-publication.md) · [Operational dependencies](../07-operations/operations.md)
