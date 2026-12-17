# Security

This project is intended for **self-hosting**.

## Hardening checklist

- Pin the image version (`ghcr.io/robotnikz/sentinel-dns:0.10.6`). There are no further updates.
- Do not expose DNS (port 53) to the public internet.
- If you must expose the Web UI, put it behind TLS (reverse proxy) and restrict access.
- Use a strong admin password and rotate credentials if you suspect compromise.
- Treat API keys (AI providers, MaxMind license key, Tailscale auth keys) as secrets.
- Prefer LAN/VPN access (e.g. Tailscale) over public exposure.

## Supported versions

None. Sentinel-DNS is no longer maintained and the repository is archived: no version receives security fixes any more, including the final release 0.10.6.

## Reporting a vulnerability

The repository is archived, so vulnerabilities can no longer be reported or fixed here. If you run Sentinel-DNS and find a vulnerability, fix it in your own fork.
