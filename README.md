# server-setup

Personal server configuration and setup scripts for Linux VPS instances.

## What's included
- **setup.sh** â€” Base server hardening (SSH, firewall, fail2ban, swap)
- **mail/** â€” Postfix + Dovecot mail server with SPF/DKIM/DMARC
- **nginx/** â€” Reverse proxy configs with SSL (Let's Encrypt)
- **monitoring/** â€” Lightweight monitoring with alerts
- **docker/** â€” Docker Compose templates for common services

## Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/lapouez3-eng/server-setup/main/setup.sh | bash
```

## Tested On
- Ubuntu 22.04 / 24.04
- Debian 12

## License
MIT
