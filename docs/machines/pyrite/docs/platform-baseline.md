# Pyrite platform baseline

Canonical platform baseline for pyrite (headless inference/compute server
since 2026-12).

System profile:
- Host: pyrite
- OS: Ubuntu 24.04 LTS
- Desktop: GNOME installed (gdm3 still active) but the host is headless —
  no display, no GUI sessions; all access is SSH
- GPU: NVIDIA (2x Tesla P100, compute-only)
- Tailnet IP: 100.64.0.2

## Current architecture decisions

1. Networking and ingress:
- Tailscale is the only tunnel fabric for pyrite service access.
- Public ingress terminates on gatekeeper; gatekeeper proxies to pyrite over tailnet.
- Legacy WireGuard and autossh tunnels are retired.

2. Service bind posture:
- JupyterLab binds to 100.64.0.2.
- pyrite core services are consumed through gatekeeper proxying where applicable.

3. GPU/seat posture (headless):
- No display attached; the P100s are the only GPUs on this box (the GTX 1070
  was moved to ethics-gradient).
- The P100s are excluded from the display path via
  `/etc/udev/rules.d/74-drm-skip-compute-gpus.rules` so no compositor ever
  renders on inference GPUs.

4. Performance defaults:
- vm.swappiness=10
- kernel.numa_balancing=1
- GNOME Mutter check-alive-timeout=15000

## Baseline settings and verification

Kernel and scheduler tuning:
- Config file: /etc/sysctl.d/99-perf.conf
- Values:
  - vm.swappiness=10
  - kernel.numa_balancing=1

Apply:
- sudo sysctl -p /etc/sysctl.d/99-perf.conf

Verify:
- sysctl vm.swappiness kernel.numa_balancing

GNOME Mutter timeout:
- gsettings set org.gnome.mutter check-alive-timeout 15000

Verify:
- gsettings get org.gnome.mutter check-alive-timeout

GDM greeter on X11 while preserving Wayland sessions:
- Flag file: /etc/tmpfiles.d/gdm-greeter-x11.conf
- Expected content:
  - f /run/gdm/disable-wayland 0644 root root -

Apply immediately:
- sudo systemd-tmpfiles --create /etc/tmpfiles.d/gdm-greeter-x11.conf

## Core pyrite services

See https://github.com/gperdrizet/homelab/blob/main/docs/machines/pyrite/services/README.md for full service inventory and external repo links.
