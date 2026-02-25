# VPS StarDock

Single-VPS staging orchestrator for multiple Docker Compose projects.

## What this gives you

- One DigitalOcean VPS running many app stacks.
- One config file (`stardock.json`) that defines all sites.
- One script (`bin/stardock`) to bootstrap, deploy, and reconfigure as sites are added.
- Automatic TLS via Caddy (Let's Encrypt).
- Isolated app stacks with one shared public Docker network for reverse proxying.

## Architecture

- Every site deploys as its own Docker Compose project (`sd-<site-id>`).
- A generated compose override attaches only the public app service to the shared network (`stardock_public`) with a unique alias (`site-id`).
- Caddy runs once, on ports 80/443, and routes domains to `<site-id>:<app_port>` on that network.
- Databases and internal services remain private inside each site's own compose network(s).

## Prerequisites

1. Ubuntu-based VPS (DigitalOcean droplet).
2. DNS A records pointing each staging domain/subdomain to the VPS IP.
3. SSH access to VPS.
4. Repo access from VPS (deploy key or machine user for private repos).

## Initial setup

1. Clone this repository on the VPS.
2. Create config:

```bash
cp stardock.json.example stardock.json
```

3. Edit `stardock.json` with real repo URLs, domains, and app service/port.
4. Bootstrap once:

```bash
sudo ./bin/stardock bootstrap
```

This installs Docker + Compose plugin, `jq`, firewall baseline (`ufw`), fail2ban, creates runtime directories, creates the shared Docker network, and starts Caddy.

## Deploy/Reconfigure

Deploy all configured sites:

```bash
sudo ./bin/stardock apply
```

Deploy one site only:

```bash
sudo ./bin/stardock apply selectstock-staging
```

Check config validity:

```bash
./bin/stardock check
```

Inspect running status:

```bash
sudo ./bin/stardock status
```

## `stardock.json` schema

- `global.root_dir`: Runtime root on VPS (`/opt/stardock` default).
- `global.public_network`: Shared proxy network (`stardock_public` default).
- `global.acme_email`: Email used by Let's Encrypt account.
- `global.timezone`: Proxy timezone.
- `sites[]`:
  - `id`: Lowercase `a-z0-9-`, unique. Used as network alias and compose project suffix.
  - `enabled`: Optional, default `true`.
  - `domains`: Array of domains/subdomains for this site.
  - `repo`: Git URL.
  - `branch`: Optional (`main` default).
  - `compose_dir`: Optional path under repo containing compose files (`.` default).
  - `compose_files`: Optional list (`["docker-compose.yml"]` default).
  - `app_service`: The public-facing service name in compose.
  - `app_port`: Container port for `app_service`.
  - `env_file`: Optional absolute path to environment file on VPS.

## Requirements for each project repo

- Must include Docker Compose file(s).
- The configured `app_service` must listen on `app_port` inside the container.
- Do not rely on host port exposure for public traffic; Caddy handles ingress.
- Keep DB/cache services internal to the compose stack.

## CI/CD trigger pattern

From each app repo pipeline, trigger deploy on VPS via SSH:

```yaml
name: Deploy Staging
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy on VPS
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            set -e
            cd /opt/stardock/VPS_StarDock
            git pull --ff-only
            sudo ./bin/stardock apply selectstock-staging
```

## Security baseline included

- UFW enabled with only SSH/80/443 allowed.
- fail2ban enabled.
- unattended-upgrades enabled.
- Public ingress is centralized through Caddy with automatic TLS.

## Notes

- Use fully qualified public DNS names for TLS (for example `staging.selectstock.reactivepixel.com`).
- To add a new site later, append one object in `stardock.json`, then rerun `sudo ./bin/stardock apply`.
