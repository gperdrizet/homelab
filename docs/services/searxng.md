# SearXNG (web search)

Self-hosted meta-search instance backing the OpenClaw `web_search` tool.
Verified live 2026-12-06.

## Purpose and history

- The OpenClaw gateway on pyrite needs a key-free web search provider.
- The previous provider was OpenClaw's experimental **DuckDuckGo** HTML
  scraper. DuckDuckGo has been IP-blocking the gateway host's egress
  (`73.238.241.70`) with an HTTP 202 bot-challenge page — verified 2026-12-04,
  persistent, and unresolvable from our side. That plugin is now disabled.
- SearXNG aggregates Google, Bing, and other engines behind a native JSON
  API. No API key; queries can be kept on the tailnet.
- A `searxng/searxng:latest` image previously sat orphaned on pyrite
  (pulled 2026-03-20, its container removed at some point). The current
  compose deployment is a proper redeploy (2026-12-06).

## Request path

```
OpenClaw gateway (pyrite) ─▶ 127.0.0.1:8888 ─▶ searxng container (:8080) ─▶ upstream engines (Google, Bing, …)
tailnet clients           ─▶ 100.64.0.2:8888 ─┘
```

- **No public ingress, no vhost, no DNS name.**
- **Binds:** `127.0.0.1:8888` (OpenClaw gateway, same host) and
  `100.64.0.2:8888` (tailnet). Tailnet reachability verified from both
  gatekeeper and ethics-gradient on 2026-12-06 (`nc` connect OK).

## Deployment

- **Host:** pyrite
- **Compose dir:** `/home/siderealyear/searxng/` (local-only, not a git repo)
- **Container:** `searxng`, image `searxng/searxng:latest` (deployed digest
  `searxng/searxng@sha256:14f88ab9eea04b0ac5466d9b55bb6d8bb0cc513b016e24cc126fc095636ed583`,
  verified 2026-12-06)
- **Config:** `searxng/settings.yml` mounted read-only at `/etc/searxng`
- **Healthcheck:** compose-level, HTTP GET `/` every 30 s

### Key settings (live file verified 2026-12-06)

| Setting | Value | Why |
|---|---|---|
| `use_default_settings` | `true` | stock defaults |
| `search.formats` | `html`, `json` | `json` is required by the OpenClaw plugin |
| `server.limiter` | `false` | tailnet + loopback bind only; no redis/valkey needed |
| `server.public_instance` | `false` | not a public search endpoint |
| `server.image_proxy` | `false` | not needed |
| `search.safe_search` | `1` | |
| engine `duckduckgo` | `disabled: true` | DDG bot-challenges our egress IP (verified 2026-12-04) |

!!! note "Secret"
    `server.secret_key` lives in the live `settings.yml` (kept out of git per
    repo convention). Single-host, non-public instance — no rotation pressure.
    There is no central secret store (see
    [secrets](../secrets/README.md)).

## OpenClaw integration

- **Plugin:** `@openclaw/searxng-plugin` (manifest id `searxng`,
  contracts `webSearchProviders: ["searxng"]`), installed at
  `~/.openclaw/extensions/searxng/` on pyrite.
- **Config** (`~/.openclaw/openclaw.json`, verified 2026-12-06):
  - `tools.web.search = { "provider": "searxng", "maxResults": 5 }`
  - `plugins.entries.searxng = { "enabled": true, "config": { "webSearch": { "baseUrl": "http://127.0.0.1:8888" } } }`
  - `plugins.entries.duckduckgo = { "enabled": false }`
- **Operational note:** a new or changed search provider is only registered
  when the gateway's plugin registry is rebuilt — a full gateway restart
  (owner action: `/restart` or `systemctl --user restart openclaw-gateway`).
  On 2026-12-06, the config hot-reload committed the plugin lifecycle but the
  running process kept a stale provider registry, so `web_search` reported
  "no provider selected" until the restart.
- Verified end-to-end 2026-12-06: live `web_search` query returned 5 results
  in ~1 s, `provider: searxng`.

## Operations

- **Status:** `docker inspect --format '{{.State.Health.Status}}' searxng`
  (expect `healthy`)
- **JSON smoke test:**
  `curl -s "http://127.0.0.1:8888/search?q=test&format=json"` — expect a
  `results` array and empty `unresponsive_engines` (verified 2026-12-06:
  21 results, zero unresponsive engines)
- **Restart:** `cd /home/siderealyear/searxng && docker compose restart`
- **Upgrade:** `docker compose pull && docker compose up -d` — the image uses
  the mutable `:latest` tag; check the SearXNG changelog before upgrading
  (pinning to a digest is an open item).

## Monitoring

- No SearXNG-specific exporter or Prometheus job. The compose healthcheck is
  the primary signal; container-level metrics come from pyrite's
  `obs-cadvisor`. Upstream engine failures surface in the JSON API's
  `unresponsive_engines` field and in OpenClaw search results, not in a
  dashboard.
