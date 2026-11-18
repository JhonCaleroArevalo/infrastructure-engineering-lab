# Stirling-PDF

[Service catalog](../service-catalog.md) · [Documentation index](../../README.md)

[ct-app-stirling, CT111](../../01-infrastructure/containers/ct-app-stirling.md) runs Stirling-PDF through Docker Compose in Applications. Its workload record maintains platform resources, LXC features, and storage placement.

## Service access

The recorded NPM-local entry selects the PDF application's HTTP upstream. PF provides the cross-zone authorization from the internal proxy. The published application endpoint is part of Docker's guest networking context.

## Security scope

Fail2Ban is recorded active. The guest's `inet filter` input and output policies are ACCEPT, and an additional output DROP chain is recorded. The combined packet verdict depends on hook priorities and matching rules. [Control coverage](../../03-security/controls-matrix.md).

[Docker deployment inventory](../../03-security/docker-networking.md) · [Proxy access matrix](../reverse-proxy-publication.md#internal-proxy-access-matrix)
