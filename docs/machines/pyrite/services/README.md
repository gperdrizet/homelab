!!! note "Partially superseded"
    Cross-host service pages now live under [services/](../../../services/README.md).
    The llama.cpp section below is **stale** (systemd unit replaced by the
    llama-cuda container + LiteLLM router — see
    [services/inference.md](../../../services/inference.md)). Content here is
    being migrated; treat this page as source only where a service page does
    not yet exist.

# Services on pyrite

This page documents the services running on pyrite that are accessible from
the rest of the homelab. Most services are maintained in separate repos.

The JupyterLab deployment for pyrite is intentionally maintained in this
homelab repo under `services/jupyterlab/` because it is infrastructure wiring
for this specific host and ingress path.

Planned additions and infrastructure follow-up tasks are tracked in
[TODO.md](TODO.md).

Platform-level workstation setup and tuning notes are tracked in
https://github.com/gperdrizet/homelab/tree/main/docs/machines/pyrite/docs.


## Documentation boundary

- Homelab docs are the infrastructure source of truth: host placement, bind
	addresses, ingress paths, backup expectations, dependencies, and incident
	operations.
- Service repos are the application source of truth: implementation details,
	API behavior, migrations, and release/version specifics.

For services that remain independent repos (including llama.cpp and
postgreSQL-server), this page and related machine docs must always document the
current homelab deployment path and operational dependencies.


## llama.cpp inference server

**Repo:** [gperdrizet/llama.cpp](https://github.com/gperdrizet/llama.cpp)  
**Bind:** `0.0.0.0:8502` (consumed by gatekeeper over tailnet at `100.64.0.2:8502`)  
**Model:** `/opt/models/gpt-oss-20b-mxfp4.gguf`  
**GPU:** 2x Tesla P100 (`CUDA_VISIBLE_DEVICES=1,2`)  
**Backend for:** Promptly API on gatekeeper (promptlyapi.com)

Operational references:
- systemd unit: `llamacpp.service` (binary `/opt/llama.cpp/build/bin/llama-server`)
- Waits for the GPU before start (`ExecStartPre` polls `nvidia-smi`)
- Health endpoint: `http://100.64.0.2:8502/health`
- Logs: `journalctl -u llamacpp.service -f`
- Public access is mediated by gatekeeper/Promptly; not directly exposed.


## PostgreSQL server

**Repo:** [gperdrizet/postgreSQL-server](https://github.com/gperdrizet/postgreSQL-server) (deployed at `/opt/postgreSQL-server` on pyrite)  
**Containers:** `postgres` (`pgvector/pgvector:pg16`, PostgreSQL 16), `pgadmin` (`dpage/pgadmin4:9.19`), `postgres-exporter`
**Bind:** `100.64.0.2:5432` (tailnet only) → `:54321` public via gatekeeper nginx TCP stream proxy; pgAdmin on `100.64.0.2:8088` (tailnet only)  
**Used by:** external clients connecting to pyrite's database over the internet; the main multi-tenant DB with per-student databases and roles

Operational references:
- Compose source: `docker-compose.yml` in `/opt/postgreSQL-server` (env from the repo's `.env`, template `.env.template`)
- PGDATA: `/mnt/fast_scratch/postgreSQL-server/data/postgres` (RAID-0 scratch)
- Auth/TLS config: `config/pg_hba.conf`, `config/postgresql.conf` (all network paths scram-sha-256; a `0.0.0.0/0` catch-all exists intentionally so the public proxy's client addresses authenticate with passwords only)
- Admin surface: `make help` in the repo; pgAdmin (`100.64.0.2:8088`)
- Backups: daily cron `0 3 * * *` runs `scripts/backup.sh` (`pg_dumpall | gzip`, 30-day retention) → `/mnt/arkk/postgreSQL-server/backups/`
- Metrics: `postgres-exporter` container on pyrite (`100.64.0.2:9187`), scraped by gatekeeper Prometheus over tailnet (job `pyrite-postgres-exporter`); dashboard `postgres-main-overview` on the central Grafana
- The project's local `prometheus` + `grafana` containers were removed 2026-11-19; all observability lives on gatekeeper
- Gatekeeper owns the public stream proxy (`:54321` → `100.64.0.2:5432`)


## llama.cpp batch throughput instances

**Repo:** [gperdrizet/llama.cpp](https://github.com/gperdrizet/llama.cpp)  
**Bind:** `0.0.0.0:8503` / `0.0.0.0:8504` (consumed by gatekeeper over tailnet at `100.64.0.2:8503`/`:8504`)  
**GPU:** `llamacpp-batch1` on GPU1 (Tesla P100), `llamacpp-batch2` on GPU2 (Tesla P100)  
**Purpose:** overnight/offline batch inference jobs (many short requests), run
instead of the production `llamacpp.service` when both GPUs are needed for a
batch job - production is stopped for the duration.

Operational references:
- systemd units: `llamacpp-batch1.service`, `llamacpp-batch2.service`
- Template: `utils/llamacpp-batch.service`; deploy/redeploy both with
  `utils/deploy_batch_service.sh <1|2|both> [--restart]`
- Health endpoints: `http://100.64.0.2:8503/health`, `http://100.64.0.2:8504/health`
- Logs: `journalctl -u llamacpp-batch1.service -f` (and `-batch2`)
- Metrics: not scraped (the old `llamacpp-pyrite-batch` job was removed 2026-11-19; inference is monitored at the LiteLLM router)


## nixx

**Repo:** [gperdrizet/nixx](https://github.com/gperdrizet/nixx)  
**Ingress:** nixx.perdrizet.org → gatekeeper → `100.64.0.2:8000` over tailnet  
**Status:** enabled but currently **inactive** (not running as of this writing)

nixx runs as a set of systemd units (grouped under `nixx.target`):

| Unit | Role | Port |
|------|------|------|
| `nixx-server` | API server (`nixx serve`) | 8000 |
| `nixx-admin` | admin dashboard | — |
| `nixx-embed` | embedding server (llama.cpp `llama-server`) | 8082 |
| `nixx-pgweb` | pgweb database browser (`0.0.0.0:8081`) | 8081 |
| `nixx-image` | image generation (FLUX.1 Kontext); **disabled** | — |

Working directory `/home/siderealyear/nixx`. Manage with
`systemctl start nixx.target`; check with `systemctl is-active nixx-server`.


## JupyterLab

**Image:** `gperdrizet/datascience-nvidia:6.0.1`  
**Bind:** `100.64.0.2:47302`  
**Ingress:** jupyter.perdrizet.org -> gatekeeper nginx -> `100.64.0.2:47302`  
**GPU:** GTX 1070 only (`nvidia.com/gpu=0`); the two Tesla P100s are reserved for LLM inference  
**Workspace mount:** host home directory mounted at `/workspace`

Operational references:
- Compose source: [jupyterlab/docker-compose.yml](jupyterlab/docker-compose.yml)
- Environment template: [jupyterlab/.env.template](jupyterlab/.env.template)
- Jupyter server config: [jupyterlab/jupyter_server_config.py](jupyterlab/jupyter_server_config.py)
- JupyterLab theme defaults: [jupyterlab/lab/settings/overrides.json](jupyterlab/lab/settings/overrides.json)
- User theme settings: [jupyterlab/lab/user-settings/@jupyterlab/apputils-extension/themes.jupyterlab-settings](jupyterlab/lab/user-settings/@jupyterlab/apputils-extension/themes.jupyterlab-settings)
- systemd unit template: [jupyterlab/jupyterlab.service](jupyterlab/jupyterlab.service)
- Deployment helper script: [../../gatekeeper/tailnet/scripts/setup-dev-server.sh](../../gatekeeper/tailnet/scripts/setup-dev-server.sh)

Authentication note:
- `JUPYTER_PASSWORD_HASH` must be set in `.env` with single quotes preserved,
  e.g. `JUPYTER_PASSWORD_HASH='argon2:...'`.

Availability note:
- JupyterLab binds to pyrite's tailnet IP (`100.64.0.2`), so it is unavailable
	if Tailscale is down on pyrite.


## SearXNG (web search)

Self-hosted SearXNG backing the OpenClaw `web_search` tool (replaces the
IP-blocked DuckDuckGo plugin; deployed 2026-12-06). Tailnet + loopback only
(`127.0.0.1:8888`, `100.64.0.2:8888`), no public ingress.

Operational references:
- Compose source: `/home/siderealyear/searxng/` (local-only, not a git repo)
- Details: [services/searxng.md](../../../services/searxng.md)


## Access and ingress model

- pyrite services are consumed privately over tailnet by gatekeeper.
- Public TLS termination and external domain routing happen on gatekeeper nginx.


## Docker images

**Repo:** [gperdrizet/docker-images](https://github.com/gperdrizet/docker-images)  
Custom Docker base images built and pushed to GHCR, used across projects on
both pyrite and gatekeeper.
