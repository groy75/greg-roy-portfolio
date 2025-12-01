# Cloudflare Tunnel Architecture for Secure Remote Access

## Context

I operate services in a home lab environment behind a consumer ISP connection.
I wanted convenient, secure remote access without:

- Opening inbound ports on my router.
- Exposing raw IPs or managing a full VPN stack for every use case.

## Problem

I needed a way to:

- Access internal services (web UIs, dashboards, lab apps) securely over the internet.
- Leverage DNS and TLS without manually managing certificates.
- Avoid depending on a single, static IP address.

## Constraints & Considerations

- Residential ISP, with typical NAT and changing IPs.
- Desire to keep networking simple on the lab side.
- Preference for centrally managed DNS and certificates.

## Approach

- Used **Cloudflare Argo Tunnel** (cloudflared) to create outbound tunnels from my lab to Cloudflare.
- Terminated TLS at Cloudflare, using my domain in Cloudflare DNS.
- Mapped subdomains to individual internal services (e.g. `service1.gregsplace.cc`).
- Integrated with my existing reverse proxies where appropriate.

Key steps:

1. Register hostname(s) in Cloudflare DNS.
2. Run `cloudflared` in the lab, authenticated to my Cloudflare account.
3. Define ingress rules mapping hostnames to local services.
4. Optionally, front services with additional auth (e.g., Cloudflare Access) for sensitive endpoints.

## Architecture (High Level)

- **Outbound-only connectivity** from home lab to Cloudflare via `cloudflared`.
- Cloudflare acts as:
  - DNS provider.
  - TLS terminator.
  - Tunnel endpoint routing traffic back to my network.
- Individual internal services (OpenNebula, monitoring, web UIs) exposed via distinct hostnames.

## Outcomes

- Secure, encrypted access to internal lab services from anywhere, without opening inbound firewall ports.
- Centralized DNS and certificate management via Cloudflare.
- A good example of using SaaS networking tools to simplify secure remote access.

## Links

- Related IaC and configuration patterns: see [`../iac-examples/terraform/README.md`](../iac-examples/terraform/README.md) (Cloudflare sections, if present) and my other repositories.
