# ethics-gradient

Daily-driver desktop workstation. Joined the fleet in 2026; audited live
2026-11-18.

## Hardware

**CPU:** Intel i5-12600KF (10c/16t)
**RAM:** 16 GB
**GPU:** NVIDIA GTX 1070 8 GB
**Storage:** ~240 GB SSD (`/dev/sda`, ext4)
**OS:** Ubuntu 26.04 LTS

## Network

- Home LAN: **10.1.10.51** (DHCP lease — pin a router reservation; this is
  the address pyrite's LiteLLM router uses to reach `llama-cuda`)
- Tailscale: **100.64.0.5** — the stable address; use this for service access.

## Role

- Primary interactive desktop: browser, VS Code, occasional Zoom + OBS.
- Hosts the **utility/embedding inference container** for the fleet:
  `llama-cuda` on `:8080`, serving Qwen3.5-4B and BGE-M3 via the
  [LiteLLM router on pyrite](../../services/inference.md).

## Services

| Service | Bind | Notes |
|---------|------|-------|
| llama-cuda (llama.cpp container) | `0.0.0.0:8080` | `--models-preset /config/presets.ini --models-max 2` |
| obs-node-exporter | `100.64.0.5:9100` | host metrics, scraped by central Prometheus (job `node-exporter-lan`) |
| obs-cadvisor | `100.64.0.5:8180` | container metrics, scraped centrally (job `cadvisor-lan`) |

Both `obs-*` exporters joined 2026-11-19 with the single-plane monitoring
build-out — see [monitoring](../../services/monitoring.md). There is no local
Prometheus/Grafana here.

## GPU and inference stack

- **GPU:** GTX 1070 8 GB (PCIe `01:00.0`, the only GPU; display card).
- **Driver:** `nvidia-driver-580` / `nvidia-utils-580` (580.178.04,
  Ubuntu 26.04 repo); driver exposes CUDA 13.0. Persistence mode off; idle
  P0 at ~29 W.
- **Container:** `llama-cuda` runs `ghcr.io/ggml-org/llama.cpp:server-cuda-v1.1.0`
  with the GPU passed through via the NVIDIA CDI driver (docker
  `DeviceRequests: driver=nvidia, count=-1` → all NVIDIA GPUs). No CUDA
  libraries are installed in the image — the host driver is the only stack
  piece.
- **Config:** `/opt/llama/config` → `/config` (presets.ini) and
  `/mnt/fast_scratch/llama-models` → `/models`, both bind-mounted; deployed
  by ansible from the [llama.cpp-server](https://github.com/gperdrizet/llama.cpp-server)
  repo — same as pyrite, cluster-uniform image pin.
- **Access:** inference is reached only via the LiteLLM router on pyrite
  (`:8502`) or promptlyapi.com — the router routes Qwen3.5-4B and BGE-M3 to
  this host over the LAN (`10.1.10.51:8080`). Do not probe `:8080` directly
  outside emergency troubleshooting.
- **VRAM:** 8 GB total; ~7.2 GB in use with the current loadout. This box is
  the fleet's utility/embedding tier; the 2× P100 (32 GB) main tier is on
  pyrite.

## Operational notes

- Root disk at 93 % (17 GB free, 2026-12-01). The bulk is the ~111 G
  `.steam` library (leave it alone); the rest is normal desktop footprint
  (home ex-steam ~22 G, /usr ~22 G, /var ~5 G). `llama-cuda` model weights
  live on `/mnt/fast_scratch/llama-models`, not on root.
- No backups configured (desktop; personal data policy TBD).

## TODO

- Bind llama-cuda to the LAN interface (`10.1.10.51`) instead of `0.0.0.0`;
  the LiteLLM route is LAN. (Supersedes the old tailnet-only idea —
  router↔inference traffic was moved to the LAN 2026-12-01.)
