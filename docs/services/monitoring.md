# Monitoring

Full observability audit, 2026-11-19 (live-checked: Prometheus target API,
container inventory on both hosts). Updated 2026-11-19 evening after the
centralization pass. Re-verified 2026-11-20: scrape jobs/targets still match
this page; the dashboard table below reflects the LogKeep merge and the new
"Gatekeeper: system resources" dashboard.

!!! warning "2026-12-06 re-audit: Prometheus had been down ~22 h unalerted"
    Found `monitoring-prometheus` cleanly stopped (exit 0) since
    2026-12-05 20:43 UTC — a manual/compose stop whose `unless-stopped` policy
    persisted through the 2026-12-06 host reboot. Started it; **28/28 targets
    up** afterward. On the same pass, ethics-gradient `obs-cadvisor` was found
    exited since the Dec 4 reboot (`exit 128`, no auto-restart) and was
    started. Structural gap: **nothing watches Prometheus itself** — when it
    is down, no alerts fire and Grafana panels silently go flat. An external
    watchdog (e.g. blackbox `InstanceUp` from a second plane, or a cron
    `curl :9090/-/healthy` + Alertmanager push from the host) is the obvious
    fix; not yet built.

## Architecture

**Single plane — gatekeeper** (compose:
[docker-compose.monitoring.yml](../machines/gatekeeper/docker-compose.monitoring.yml),
live configs in `/srv/infra/configs/`, repo mirror:
[configs/monitoring/](../machines/gatekeeper/configs/monitoring/) — the mirror
is authoritative; edit repo → scp → `curl -X POST :9090/-/reload`).

| Component | Bind | Notes |
|-----------|------|-------|
| Prometheus (30 d retention) | `127.0.0.1:9090` | 15 s scrape (60 s on blackbox probe + nginx jobs since 2026-12-19); `--web.enable-lifecycle` on |
| Grafana | `127.0.0.1:3000` | public via grafana.perdrizet.org; SMTP notifications; dashboards file-provisioned from `/srv/infra/configs/grafana-dashboards/` |
| Alertmanager | `127.0.0.1:9093` | email routing (critical 4 h repeat / warning 12 h); config rendered from the [repo template](../machines/gatekeeper/configs/alertmanager.yml.template) by [render-alertmanager.sh](../machines/gatekeeper/scripts/render-alertmanager.sh) — SMTP credential values live only in host `/srv/infra/.env` |
| Loki + Promtail | `127.0.0.1:3100` | tails `/var/log` + docker container logs **on gatekeeper only** |
| exporters | internal | node, cadvisor, nginx, blackbox — **all gatekeeper-local** |

**pyrite / ethics-gradient** run exporters only (compose files:
[pyrite/monitoring/](../machines/pyrite/monitoring/),
[ethics-gradient/monitoring/](../machines/ethics-gradient/monitoring/)) —
everything is scraped by the gatekeeper Prometheus; there is no local
collection or display. The postgreSQL-server project's local `prometheus` +
`grafana` pair was removed 2026-11-19 (its `postgres-exporter` was already
scraped centrally; its dashboard migrated to the central Grafana as
`postgres-main-overview`).

## What Prometheus scrapes (live target API, 2026-11-19 evening — all targets up)

| Job | Target | Covers |
|-----|--------|--------|
| prometheus / node-exporter / cadvisor / nginx | gatekeeper | host, containers, Caddy request rates |
| headscale | gatekeeper:9099 | tailnet control |
| logkeep-production | logkeep:8000 | app metrics |
| logkeep/bench-postgres-exporter | gatekeeper | app DBs |
| **pyrite-postgres-exporter** | `100.64.0.2:9187` | main multi-tenant PostgreSQL |
| **litellm-router** | `100.64.0.2:8505` (`/metrics/`) | **all Promptly inference**: per-model requests, tokens in/out, TTFT, latency, failures |
| **scream-q4e** | `100.64.0.2:8081` (`/metrics/prometheus`) | **Scream/Strata engine internals** (added 2026-12-23): `llamacpp:*` throughput/queue names + `strata:model_loaded`, `strata:requests_total`, MTP `drafts_accepted/offered_total`. Tailnet-only publish of the container's `:8080` |
| **node-exporter-lan** | `100.64.0.2:9100`, `100.64.0.5:9100` | pyrite + ethics host CPU/RAM, per-device disk I/O, filesystem capacity, mdadm (RAID) counters, bcache (pyrite, `--collector.bcache`) |
| **cadvisor-lan** | `100.64.0.2:8180`, `100.64.0.5:8180` | pyrite + ethics containers |
| **dcgm-gpu-pyrite** | `100.64.0.2:9400` | 2× P100 util/temps/memory |
| **smartctl-pyrite** | `100.64.0.2:9633` | S.M.A.R.T. on all pyrite disks incl. the 15 TB array |
| **blackbox-tailnet** | 5 TCP probes | pyrite:8502 (LiteLLM), :5432 (postgres), :47302; ethics:8080 (model server); the-educator:25565 (Minecraft) |
| ssl-certs / ssl-certs-reachable | blackbox ×7 | 7 public HTTPS endpoints + cert expiry |

Policy: inference is monitored **at the gateway** (the LiteLLM router) — no
per-node llama.cpp scrapers or proxies. The ethics model server gets a TCP
liveness probe only. The one engine-level addition is `scream-q4e` (2026-12-23):
Strata's own metrics endpoint, published tailnet-only, covering engine internals
the router can't see (model loaded, MTP draft acceptance, queue depth).

Traffic-noise pass (2026-12-19): blackbox probe + nginx exporter jobs moved to
`scrape_interval: 60s` and the blackbox HTTP modules set `no_follow_redirects:
true` (`http_2xx` now accepts 3xx at the root hop) — the 15 s probes were
following redirect chains and generating ~80 k internal requests/day, most of
what the Gatekeeper traffic dashboard counted. The traffic dashboard's nginx
panels exclude the monitoring sources (`remote_addr!~"172.22.0.4|172.22.0.5"`)
so they show user traffic only.

## Alerts (alert-rules.yml)

Live groups: `logkeep_alerts` (app down, CPU/RAM/disk thresholds, pg
connections), `container_health_alerts` (**gatekeeper names only**:
logkeep/bench/headplane), `postgresql_alerts` (down/connections),
`ssl_certificate_alerts` (expiry + probe failures), `traffic_alerts`,
`pyrite_storage_alerts` (added 2026-11-19, deliberately minimal),
`rasdaemon_alerts` (added 2026-12-02 — pyrite MCE/EDAC hardware errors via
rasdaemon → node_exporter textfile), and `inference_alerts` (added 2026-12-23
— the Promptly inference path + pyrite GPU temps):

| Alert | Severity | Fires when | For |
|-------|----------|-----------|-----|
| `InferenceRouterDown` | critical | `up{job="litellm-router"} == 0` — the Promptly front door is unreachable | 2 m |
| `ScreamEngineDown` | critical | `up{job="scream-q4e"} == 0` — the Strata/q4e engine metrics endpoint is gone | 3 m |
| `ScreamModelUnloaded` | warning | `strata:model_loaded == 0` — engine up but model not loaded (cold load is ~3 min, so 5 m means failed/stuck load) | 5 m |
| `PyriteGPUTempHigh` | warning | `DCGM_FI_DEV_GPU_TEMP_CELSIUS > 85` — P100s throttle near 83–92 °C | 10 m |
| `StorageVolumeNearlyFull` | warning | `/mnt/arkk` or `/mnt/fast_scratch` < 10 % free | 30 m |
| `StorageVolumeCritical` | critical | same, < 5 % free | 10 m |
| `RaidArrayDegraded` | critical | `node_md_degraded > 0` (member disk down) | 5 m |
| `RaidArrayNotActive` | critical | array not in `active` state (covers the RAID-0 scratch array, which has no redundancy to "degrade") | 5 m |
| `DiskSmartFailed` | critical | `smartctl_device_smart_status != 1` (6 h scan cadence) | 10 m |
| `RasdaemonDown` | warning | rasdaemon service down (hardware-error reporting blind) | 15 m |
| `PyriteMemoryUncorrected` | critical | any uncorrectable MCE recorded (DB persists across reboots) | 1 m |
| `PyriteMemoryCorrectableSpike` | warning | > 30 corrected MCE/h sustained | 1 h |
| `RasdaemonExporterStale` | warning | textfile export > 30 min old (metrics timer broken) | 15 m |

Anti-spam by design: only hard failure / almost-full conditions, long `for`
windows on slow-moving metrics, and the alertmanager repeat intervals
(warning 12 h, critical 4 h). No resync-progress, per-attribute SMART, or
I/O-rate alerts. The 2026-12-23 `inference_alerts` group closes the
"nothing fires for promptly inference / GPU temps" gap (router down, engine
down, model unloaded, GPU over-temp). Still no rules for: ethics host down,
backup freshness — those metrics exist, the rules don't.

Note: the pre-existing generic `LowDiskSpace`/`CriticalDiskSpace` rules cover
`/` on every node-exporter host; they have been **firing on pyrite (root ~93 %
full) and ethics-gradient** since before this change.

## Dashboards (live Grafana, 2026-11-20)

| Dashboard | Source of truth | Notes |
|-----------|----------------|-------|
| Homelab Monitoring Overview | repo-provisioned | |
| **Gatekeeper: system resources** | [repo](../machines/gatekeeper/configs/monitoring/grafana-dashboards/gatekeeper-traffic-overview.json) | renamed from "Gatekeeper Traffic Overview" 2026-11-20; keeps the 7 Loki nginx-traffic panels and adds 12 node-exporter host panels (CPU/RAM/disk/net/swap/load). No per-container panels: gatekeeper's cadvisor only exposes host systemd cgroups |
| **LogKeep Production Monitoring** | [repo](../machines/gatekeeper/configs/monitoring/grafana-dashboards/logkeep-dashboard.json) | 11 panels; absorbed "LogKeep Traffic Monitoring" 2026-11-20 (all of that dashboard's panels were duplicates) — old uid `logkeep-traffic` removed |
| **Promptly: gateway traffic** | [repo](../machines/gatekeeper/configs/monitoring/grafana-dashboards/promptly-traffic-dashboard.json) | 5 SQL panels (gateway usage DB) + 4 **live** litellm panels: requests/h, tokens/h, avg TTFT, failures (all by model) |
| **Scream engine (q4e)** (uid `scream-q4e-engine`) | [repo](../machines/gatekeeper/configs/monitoring/grafana-dashboards/scream-q4e-engine.json) | added 2026-12-23. 8 panels off the `scream-q4e` scrape: model-loaded / decode tok/s / MTP draft-acceptance / requests-in-flight stats, throughput (decode + prompt read + cache hit), MTP acceptance over time, request rate + queue, GPU temp context. Every query pinned to `job="scream-q4e"` (or `dcgm-gpu-pyrite` for the temp panel) |
| **PostgreSQL: main database (pyrite)** | [repo](../machines/gatekeeper/configs/monitoring/grafana-dashboards/postgres-main-overview.json) | migrated from the removed pyrite-local Grafana; every query pinned to `job="pyrite-postgres-exporter"` |
| **Pyrite: System Resources** (uid `pyrite-system-resources`) | [repo](../machines/gatekeeper/configs/monitoring/grafana-dashboards/pyrite-system-resources-dashboard.json) | 35 panels: CPU (usage by mode, load avg, RAM, swap), GPU (util/memory/temp/power, 2x P100 via DCGM 4.x metric names), storage (fs usage/capacity, per-device read/write rates, I/O utilization, bcache hit/free/dirty/bypass, mdadm state, S.M.A.R.T. temp + disk age), and a rasdaemon section (added 2026-12-02: service/DB stat, uncorrectable MCE total stat, MCE cumulative, per-table event totals, corrected MCE/h). Renamed from the storage-only `pyrite-storage` dashboard 2026-11-19 |

Datasources: Prometheus, Loki, PostgreSQL (→ logkeep db; the Promptly dashboard
uses a second PG datasource pointing at the model-gateway usage db).

Note: the working Grafana admin credential is `GRAFANA_ADMIN_PASSWORD` in
`/srv/infra/.env` (confirmed 2026-11-20 against the live API). The
container's `GF_SECURITY_ADMIN_PASSWORD` env is a stale leftover that 401s —
don't chase it.

## Open holes

| Gap | Detail |
|-----|--------|
| **Alert rules** | Storage alerts live (2026-11-19), rasdaemon/memory-error alerts live (2026-12-02), inference + GPU-temp alerts live (2026-12-23), see above. Still no rules for: ethics host down, backup freshness. (Root disk on pyrite/ethics IS covered — and firing, now actually delivered: SMTP credential fixed 2026-11-19.) SMART was actually broken until the `user: root` fix, 2026-11-19. |
| **Logs beyond gatekeeper** | Loki collects gatekeeper only; nothing ships from pyrite/ethics. |
| **Minecraft (the-educator)** | TCP liveness only; host not on tailnet, no node metrics. |
| **Backups** | No freshness check anywhere. |

## Planned (2026-11-27)

| Item | Detail |
|------|--------|
| **Jitsi Meet metrics** | Not a scrape target yet. No first-party exporter — evaluate the prosody-metrics plugin or JVB stats, plus a blackbox probe of `meet.perdrizet.org`. See [jitsi-meet](jitsi-meet.md) (also has the planned TURN/TCP media fallback) |
| **Forgejo metrics** | Not a scrape target yet. Plan: scrape `/api/v1/metrics` (admin-token auth) + blackbox probe of `git.perdrizet.org`. See [forgejo](forgejo.md) |

