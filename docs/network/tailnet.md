# Tailscale / Headscale

The homelab runs a self-hosted [Headscale](https://github.com/juanfont/headscale)
control server (systemd on gatekeeper) in place of the Tailscale cloud. See
also the [Headscale service page](../services/headscale.md).

- **Public endpoint:** headscale.perdrizet.org
- **UI (Headplane):** headplane.perdrizet.org
- **MagicDNS domain:** ts.perdrizet.org
- **Subnet:** 100.64.0.0/24

## Devices

From `tailscale status` on pyrite, 2026-11-18:

| Device | Tailnet IP | OS | Role |
|--------|-----------|----|------|
| gatekeeper | 100.64.0.1 | Ubuntu | Control server, **exit node** |
| pyrite | 100.64.0.2 | Ubuntu | Core services host |
| laptop | 100.64.0.3 | — | offline (200+ days) — candidate for removal |
| ethics-gradient | 100.64.0.5 | Ubuntu | Desktop client |
| voxxel | 100.64.0.6 | Android | Mobile client |

**Not enrolled:** the-educator, hugo.

> Old docs listed voxxel at 100.64.0.4 — current allocation is 100.64.0.6.

All enrolled nodes were on Tailscale `1.106.4` as of 2026-12-04. Keep versions
in lockstep — see the [version-skew incident](../machines/gatekeeper/docs/incidents.md).

## Conventions

- Services bind tailnet or localhost addresses; consumers use `100.64.0.x` or
  MagicDNS names.
- gatekeeper is the only machine with meaningful public exposure.
- Keep every node on the same stable Tailscale version. 1.106.3 added hybrid
  ML-KEM-768 handshakes; a mixed 1.104.7 ↔ 1.106.4 tailnet failed to establish
  any tunnel on 2026-12-04 (see
  [gatekeeper incidents](../machines/gatekeeper/docs/incidents.md)). Upgrade
  stragglers with `sudo apt-get install -y --only-upgrade tailscale`.
- Test the data plane with `tailscale ping --tsmp <peer>` or a real TCP
  connection. Plain `tailscale ping` only proves the disco path and can succeed
  while the tunnel is dead.

## TODO

- Remove stale `laptop` node from Headscale (or document why it's kept).
- Decide whether the-educator and hugo should enroll (enables admin without
  LAN-only access).
- pyrite's `laptop` IP `100.64.0.4` may be free now — don't assume, check
  `headscale nodes list`.
