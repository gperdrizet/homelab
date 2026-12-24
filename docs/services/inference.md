# LLM inference stack

One LiteLLM router on pyrite fronts two engines: the **Scream/Strata (q4e)**
engine on pyrite's two P100s (active, since 2026-12-23) and the llama.cpp
server on ethics-gradient (utility/embeddings). The pyrite llama.cpp server
(`llama-cuda`) is **sunset** — kept as a stopped artifact, no longer running or
monitored. Verified live 2026-12-23.

## Topology

```
promptlyapi.com ─▶ gatekeeper nginx ─▶ model-gateway-api (:8503)
                                          │ tailnet
                                          ▼
                              pyrite LiteLLM router (:8502)
                              │                        │
              docker llm-network                   LAN 10.1.10.51
                              ▼                        ▼
         scream-q4e (pyrite, ACTIVE)        llama-cuda (ethics-gradient)
           Strata/q4e :8080 (bridge)           :8080 (host)
           [llama-cuda: SUNSET, stopped]
```

The two P100s on pyrite are held exclusively by whichever engine is active.
As of 2026-12-23 that is `scream-q4e` (Strata serving the q4e engine); the
`llama-cuda` container is stopped and stays that way unless the engine is
flipped back (see the **Scream/Strata — pyrite** and **llama.cpp — pyrite
(SUNSET)** sections below).

## LiteLLM router (pyrite)

- **Container:** `litellm-router` (`ghcr.io/berriai/litellm:main-latest`)
- **Bind:** `0.0.0.0:8502` → container `:8506`
- **Config:** `/opt/litellm/config.json` (mounted read-only at `/app/config.json`)
- **Models currently routed:**

| Model name | Upstream | State |
|------------|----------|-------|
| Qwen4-35B-A3B | `http://scream-q4e:8080/v1` (pyrite, Strata/q4e) | **active** |
| Qwen3.5-4B | `http://10.1.10.51:8080/v1` (ethics-gradient, LAN) | active |
| BGE-M3 (embeddings) | `http://10.1.10.51:8080/v1` (ethics-gradient, LAN) | active |
| Qwen3.8-27B | `http://llama-cuda:8080/v1` (pyrite) | **sunset** — route inert, container stopped |
| Dark-Qwen3.8-27B | `http://llama-cuda:8080/v1` (pyrite) | **sunset** — route inert, container stopped |
| Qwen3.8-Flash-Next | `http://llama-cuda:8080/v1` (pyrite) | **sunset** — route inert, container stopped |
| Qwen3-Coder-Next | `http://llama-cuda:8080/v1` (pyrite) | **sunset** — route inert, container stopped |

Remote upstreams route over the **LAN**, not the tailnet (owner decision
2026-12-01). `10.1.10.51` is ethics-gradient's current DHCP lease — pin a
router reservation so the address is permanent.

!!! note "Sunset llama.cpp routes are kept, not removed"
    The four `llama-cuda` routes remain in `/opt/litellm/config.json` as
    artifacts (owner decision 2026-12-23: keep the artifacts, don't run them).
    They are **inert** — `llama-cuda` is stopped, so any request to one of those
    model names fails at connection time rather than serving. They are left in
    place deliberately; removing them is a separate routing change if ever
    wanted. The `openclaw.json` model catalog still lists these names.

## Scream/Strata — pyrite (active engine)

The active inference engine on pyrite since 2026-12-23: the **q4e** engine
served by **Strata** (the Scream-P100 serving layer), running Qwen4-35B-A3B.

- **Container:** `scream-q4e` (image `scream-q4e:a12ca01`, pinned commit
  `a12ca01`; Strata pinned `c62d5e3`)
- **Network:** `llm-network` bridge; LiteLLM reaches it as
  `http://scream-q4e:8080/v1`
- **Metrics:** Strata serves `/metrics/prometheus` (llama.cpp-compatible
  `llamacpp:*` names plus `strata:*` — MTP draft accept rate, `model_loaded`,
  `requests_total`). Published **tailnet-only** as `100.64.0.2:8081` →
  container `:8080` (same policy as the LiteLLM metrics port: no auth, never
  `0.0.0.0`). Scraped by the central Prometheus job `scream-q4e`
  ([monitoring](monitoring.md)).
- **Model:** `/mnt/fast_scratch/llama-models/UD-Q4_K_XL` (Qwen4-35B-A3B
  UD-Q4_K_XL, sharded), read-only mount
- **Config / logs:** profile `/opt/scream/data/profile.json`, logs
  `/opt/scream/data/logs/q4e.log`
- **GPU:** 2× Tesla P100 16 GB (exclusive — holds ~31 GB of the 32 GB total)
- **Repo:** [gperdrizet/llama.cpp-server](https://github.com/gperdrizet/llama.cpp-server)
  (ansible deploy via `playbooks/deploy_llm_stack.yml`, single source of truth).
  Engine switch is `inference_engine: scream` in
  `inventory/host_vars/pyrite.yml`; the manual cutover SOP is §9 of
  `tests/scream-q4e-trial/DEPLOY.md` in that repo.

## llama.cpp — pyrite (SUNSET)

!!! warning "Sunset 2026-12-23"
    `llama-cuda` on pyrite is retired. The container is **stopped** and stays
    stopped (owner decision: keep the artifact, don't run it). It is no longer
    monitored, no longer the active engine, and the four LiteLLM routes that
    pointed at it are inert (see the routing table above). The ansible stack
    keeps the container definition so it can be revived by flipping
    `inference_engine` back to `llama` and re-running the playbook — but that
    would contend with `scream-q4e` for the same two P100s, so the two engines
    remain mutually exclusive.

- **Container:** `llama-cuda` (`ghcr.io/ggml-org/llama.cpp:server-cuda-v1.1.0`)
  — **stopped**, kept as an artifact
- **Network:** `llm-network` bridge; no published host port
- **Was:** `--models-preset /config/presets.ini --models-max 1`, no `--metrics`
  (monitored at the LiteLLM router level by design)
- **Config:** `/opt/llama/config` (presets.ini)
- **Models:** `/mnt/fast_scratch/llama-models`
- **Repo:** [gperdrizet/llama.cpp-server](https://github.com/gperdrizet/llama.cpp-server)

## llama.cpp — ethics-gradient (utility/embeddings)

- **Container:** `llama-cuda` (same image)
- **Bind:** `0.0.0.0:8080` (LAN + tailnet; see note)
- **Launch:** `--models-preset /config/presets.ini --models-max 2` — also no
  `--metrics`
- Serves the light models LiteLLM splits off from pyrite (Qwen3.5-4B, BGE-M3).

!!! warning "Bind scope"
    ethics-gradient publishes `:8080` on all interfaces. The LiteLLM route is
    LAN (`10.1.10.51`), so a tighter bind would target the LAN interface,
    not the tailnet.

