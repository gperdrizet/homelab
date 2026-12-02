# gatekeeper

VPS running public-facing services, nginx reverse proxy, Tailscale exit node, and monitoring stack.

---

## Hardware

**Provider:** Ionos VPS  
**CPU:** 4 vCPU (AMD EPYC-Milan)  
**RAM:** 8 GB  
**Disk:** 240 GB (provider-managed)  
**OS:** Ubuntu 22.04 LTS  
**Public IP:** 74.208.107.78  
**SSH port:** 44441  

---

## Role

- Public reverse proxy (nginx): terminates TLS for all services
- Hosts multiple web applications in Docker (logkeep, bench, bug-hunter, feedback, model-gateway)
- Monitoring stack (Prometheus, Grafana, Loki, Alertmanager)
- Tailscale exit node and Headscale control server
- TCP proxy to pyrite's PostgreSQL (port 54321)

Cross-host service view: [services inventory](../../services/README.md).

---

## Contents

See [docs/services.md](docs/services.md) for the full service/port/domain inventory and
[docs/infrastructure-layout.md](docs/infrastructure-layout.md) for the directory layout.

## Repository layout

All gatekeeper operational assets live in this repo:

| Asset | Location |
|-------|----------|
| Core + monitoring compose files | `docker-compose.core.yml`, `docker-compose.monitoring.yml` |
| App compose files (logkeep, bench) | `compose/` |
| nginx, monitoring, alertmanager configs | `configs/` — see [nginx README](configs/nginx/README.md) |
| Setup, deploy, health-check scripts | `scripts/` |
| Headscale/Tailscale setup | [tailnet/README.md](tailnet/README.md) |
| Runbooks and reference docs | [docs/services.md](docs/services.md), [docs/infrastructure-layout.md](docs/infrastructure-layout.md) |

## Runbooks

- Service and domain inventory: [docs/services.md](docs/services.md)
- Runtime layout and container placement: [docs/infrastructure-layout.md](docs/infrastructure-layout.md)
- Backup operations: [docs/backup-improvements.md](docs/backup-improvements.md)
- nginx configuration model: [configs/nginx/README.md](configs/nginx/README.md)
- Tailnet setup: [tailnet/README.md](tailnet/README.md)
- Incidents and resilience: [docs/incidents.md](docs/incidents.md)

## Operational conventions

- Routing model: gatekeeper proxies to pyrite over Tailscale where required.
- Developer endpoint:
  `jupyter.perdrizet.org` -> `100.64.0.2:47302`.
- Inactive endpoint retained in nginx config:
  `code.perdrizet.org` -> `100.64.0.2:47301` (nothing listens on the backend;
  not part of the active pyrite service model).
- Public PostgreSQL path:
  nginx TCP stream `:54321` -> `100.64.0.2:5432`
  (pyrite `postgres` container; deployment at `/opt/postgreSQL-server`).
- Secrets policy:
  no secret values in git; follow [../../secrets/README.md](../../secrets/README.md).
