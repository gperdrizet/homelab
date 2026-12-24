# Patch management

Fleet patch policy: what is automated, what is batched, what is watched.
Config facts verified live 2026-12-04.

## What is automated

`unattended-upgrades` is active on gatekeeper (jammy), pyrite (noble) and
ethics-gradient (resolute). All three use the stock `Allowed-Origins` block:

- `${distro_id}:${distro_codename}`
- `${distro_id}:${distro_codename}-security`
- `${distro_id}ESMApps:${distro_codename}-apps-security`
- `${distro_id}ESM:${distro_codename}-infra-security`

So distro security patches (nginx, openssl, openssh, libssl3, …) install
themselves, roughly a day after release. Gatekeeper is on Ubuntu 22.04 with
ESM; standard support ends May 2027, so a 24.04 migration is planned before
then (see [gatekeeper machine page](../machines/gatekeeper/README.md)).

Deliberate blacklists (kept for controlled reboot windows):

- pyrite: `linux-` and `nvidia-` — kernel and driver updates are applied by
  hand, not unattended.

## What is NOT automated

- **Third-party apt repos** (tailscale, docker, nvidia, chrome, vscode,
  …) are outside `Allowed-Origins`, so they silently go stale. This is the
  gap that produced the 2026-12-04 tailnet outage
  ([incident record](../machines/gatekeeper/docs/incidents.md)):
  gatekeeper's tailscale was on 1.98.8 for five months while the rest of the
  tailnet moved on, and the mixed versions deadlocked the data plane.
- **Headscale** is a hand-installed `.deb` on gatekeeper, not apt-repo
  managed. **Conffile trap (hit 2026-12-05 on the 0.29.8 upgrade):**
  `dpkg -i` replaced the custom `/etc/headscale/config.yaml` (0.0.0.0:8090,
  metrics 0.0.0.0:9099, `server_url: https://headscale.perdrizet.org`)
  with the .deb's stock defaults (127.0.0.1:8080 / 127.0.0.1:9090) — port
  8080 is squatted by the Jitsi JVB container, so headscale crash-looped on
  `bind: address already in use` while nginx kept proxying to a dead 8090.
  Recovery = restore the backup config; the canonical copy is committed at
  [`docs/machines/gatekeeper/tailnet/configs/headscale-config.yaml`](../machines/gatekeeper/tailnet/configs/headscale-config.yaml).
  Every future .deb upgrade: `cp config.yaml{,.dpkg-default}` before
  `dpkg -i`, diff after, restore the custom one, `systemctl restart
  headscale`.
- **hugo** is an audit blind spot: pyrite's SSH key is not on it, so
  nothing there is checked. the-educator is reachable (key verified
  2026-12-05) but the drift job does not probe it yet.

## Drift monitoring

The OpenClaw automation **fleet-patch-drift** (daily 07:00 America/New_York,
model-free bash, script in the ops workspace `scripts/fleet-patch-drift.sh`)
runs from pyrite and DMs the owner on Discord only when something needs
attention. It checks, on every SSH-reachable host:

- Tailscale client version skew across the tailnet (the incident's failure
  mode).
- Pending updates to the watchlist, in two tiers:
  - **FAIL** — packages unattended-upgrades does not cover (tailscale), or
    packages it *should* keep current (nginx, openssh, openssl) that are
    nonetheless pending — a broken-unattended signal.
  - **WARN** — the docker family, deliberately batched (see below).
- Headscale on gatekeeper vs the latest GitHub release.

Exit code 0 with no output = healthy and silent.

## Policy

- **Tailscale clients stay in lockstep.** On a stable release, upgrade every
  node (`sudo apt-get install -y --only-upgrade tailscale`) and verify the
  data plane with `tailscale ping --tsmp <peer>` or a real TCP connection —
  plain `tailscale ping` only proves the disco path. See
  [tailnet conventions](../network/tailnet.md).
- **Docker is batched, never unattended.** Container restarts are disruptive;
  on pyrite a docker restart also takes down the inference stack (`scream-q4e`,
  the active engine; the sunset `llama-cuda` is stopped anyway).
  Apply in a monthly window: gatekeeper first (fewer dependants), pyrite last,
  with a heads-up on the day.
- **Non-security distro updates** (point releases, non-security `jammy`/`noble`
  pocket) are applied in the same monthly window; kernel/driver updates on
  pyrite and ethics-gradient are a separate, deliberately manual step.
- **Headscale** gets a release check each week via the drift job; upgrades
  follow the headscale changelog's migration notes (config schema changes)
  **and** the conffile trap above — the .deb's config.yaml is a conffile and
  `dpkg -i` overwrote the live one on 2026-12-05 (0.29.8). Also: `sudo cmd1
  && cmd2` only runs `cmd1` as root; the headscale CLI socket is 0700
  headscale:headscale, so `sudo headscale nodes list` must be a standalone
  command (or add the user to the `headscale` group — the socket is 0770).
- **Third-party repos**: add `Tailscale:${distro_codename}` to
  `Allowed-Origins` so tailscale auto-patches like distro packages. Entries
  are `origin:archive` pairs, not URIs: origin = the `Origin:` field of the
  repo's Release file (`Tailscale` for pkgs.tailscale.com, verified 2026-12-05),
  archive = the dists codename. The stock block on all three hosts is
  identical, so one command fits all:
  `sudo sed -i '/"${distro_id}ESM:${distro_codename}-infra-security";/a\\t"Tailscale:${distro_codename}";' /etc/apt/apt.conf.d/50unattended-upgrades`
  Owner applying 2026-12-05 — the drift job covers the gap in the meantime.

## Open items (2026-12-04)

- Add `Tailscale:${distro_codename}` to `Allowed-Origins` on gatekeeper,
  pyrite, ethics-gradient (owner runs the `sudo` edits, command above).
- ~~Headscale on gatekeeper: 0.28.0 → 0.29.8.~~ Done 2026-12-05 (with the
  conffile incident above).
- Docker on gatekeeper (29.6.1 → 29.10.1 family) and pyrite (29.10.0 →
  29.10.1): needs the monthly batch window.
- ~~Put pyrite's SSH key on the-educator~~ Verified on host 2026-12-05
  (the "not on either host" note was stale). Hugo still missing; host
  unreachable (no route to 10.1.10.143) as of 2026-12-05 — revisit when it
  is up.
- Gatekeeper 22.04 → 24.04 migration before May 2027.
