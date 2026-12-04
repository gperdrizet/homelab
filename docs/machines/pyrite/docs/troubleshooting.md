# Troubleshooting

Issue-focused troubleshooting notes for pyrite platform operations.

## Black screen on Wayland login (multi-GPU)

Symptom:
- GDM greeter works, but after login displays flicker then go black with a
  movable cursor indefinitely.
- Xorg sessions still log in but are slow.
- Desktop apps (Zoom, browsers) lag badly, worsening over time.

Cause:
- The two Tesla P100s are compute-only and have no display connectors, but
  logind tagged them onto `seat0`, so mutter opened all three GPUs as DRM
  master and built a GBM renderer on each:
  `Created gbm renderer for '/dev/dri/card1'` (P100).
- llama.cpp saturates both P100s, so mutter stalls on GBM/DRM operations
  against them. The cursor keeps moving because it is a hardware plane on the
  GTX 1070.

Fix:
- `/etc/udev/rules.d/74-drm-skip-compute-gpus.rules` strips the `seat` and
  `master-of-seat` tags from the P100 DRM card nodes.
- The rule must sort **after** `/usr/lib/udev/rules.d/71-seat.rules`, which
  applies the tags. A lower number (e.g. `61-`) silently does nothing.

Apply:
- `sudo udevadm control --reload`
- `sudo udevadm trigger --subsystem-match=drm --action=change`

Verify:
- `loginctl seat-status seat0 | grep drm:card` shows only `card0`.
- `udevadm info -q property /sys/class/drm/card1 | grep CURRENT_TAGS` has no
  `seat` tag. Use `CURRENT_TAGS`, not `TAGS`; `TAGS` is cumulative history and
  keeps showing removed tags.
- After login: only one `Created gbm renderer` line in the journal.

Note:
- Display-layer only. CUDA uses `/dev/nvidia*`, so llama.cpp and the
  JupyterLab container are unaffected.
- The udev rule only governs logind/mutter. Xorg ignores seats and binds GPUs
  via `AutoAddGPU` — see the next section.

## Xorg and GDM bind the compute GPUs

Symptom:
- `nvidia-smi` shows `/usr/lib/xorg/Xorg` holding a few MiB on each P100.
- GDM greeter is slow to appear.
- Journal shows Xorg probing every GPU, for the greeter and the user session:
  `(II) xfree86: Adding drm device (/dev/dri/card1)`

Cause:
- `/etc/X11/xorg.conf.d/` was empty, so `AutoAddGPU` defaulted on and Xorg
  attached every DRM device it could enumerate. Seat tags do not affect this.

Fix:
- `/etc/X11/xorg.conf.d/10-nvidia-display-gpu.conf` sets
  `Option "AutoAddGPU" "false"` and pins a single `Device` section to the
  GTX 1070 at `BusID "PCI:2:0:0"`.
- BusID is decimal bus:device:function, so PCI address `0000:02:00.0` becomes
  `PCI:2:0:0`.

Verify:
- `journalctl -b 0 | grep "Adding drm device"` lists only `card0`.
- `nvidia-smi` shows no Xorg process on GPU 1 or 2.

Recovery:
- If X fails to start, drop to a TTY (Ctrl+Alt+F3) and delete the file. An
  incorrect BusID is the usual cause.

## Do not delete monitors.xml casually

`~/.config/monitors.xml` holds layouts for **both** X11 and Wayland sessions in
one file, and the two use different connector names for the same physical port:

| Session | Connector names |
|---------|-----------------|
| Wayland (kernel DRM) | `DP-2`, `DP-3`, `HDMI-A-1` |
| X11 (NVIDIA driver)  | `DP-4`, `HDMI-0`, `HDMI-1` |

Entries naming connectors absent from `/sys/class/drm/card0-*` are therefore
not necessarily stale — they are probably the X11 layout. Deleting the file to
fix a Wayland problem will destroy a working X11 layout and fix nothing.

## Warm reboot hang

Symptom:
- systemctl reboot hangs at black screen.

Current fix:
- reboot=efi nvidia.NVreg_PreserveVideoMemoryAllocations=0 in grub cmdline.

If issue returns:
- install rasdaemon and capture machine check events.
- review previous boot logs:
  - journalctl -b -1 -p err --no-pager
  - dmesg | grep -iE "mce|machine check"

## Firefox startup crash after snap to apt migration

Symptom:
- stale parentlock and Firefox crash on launch.

Cause:
- AppArmor profile missing ~/.config/mozilla access.

Fix location:
- /etc/apparmor.d/usr.bin.firefox

Reload profile:
- sudo apparmor_parser -r /etc/apparmor.d/usr.bin.firefox

Note:
- Firefox package updates may overwrite profile changes.

## Wayland app launch regressions

VS Code blank or fails to open:
- remove ~/.config/code-flags.conf

Chrome startup regression:
- remove ~/.config/chrome-flags.conf
- reset experimental chrome flags to defaults

OBS no screen capture devices:
- replace XSHM sources with PipeWire sources

Zoom second-share black screen:
- run Zoom in XWayland mode via QT_QPA_PLATFORM=xcb

## Tailnet peers show online but no traffic (Tailscale version skew)

Symptom:
- `tailscale status` lists peers online and `tailscale ping` (disco) succeeds,
  but plain `ping`, TCP, and `tailscale ping --tsmp` to tailnet IPs fail.
- `tailscale status --json` shows every peer `LastHandshake` as zero/never.
- Remote scrapes/SSH to pyrite time out while pyrite-initiated disco works.

Cause:
- Mixed Tailscale versions across the tailnet. 1.106.3+ adds hybrid ML-KEM-768
  (post-quantum) WireGuard handshakes; a 1.104.7 node did not complete a
  handshake with 1.106.4 peers. Classic and hybrid frames are exchanged, but no
  WireGuard session is established. Disco is version-independent, so status
  still looks healthy. Seen 2026-12-04 — see
  [gatekeeper incidents](../../gatekeeper/docs/incidents.md).

Diagnose:
- `tailscale debug metrics | grep -E 'wireguard_handshake.*completed'` — all
  zero means no tunnel, even if disco works.
- Compare `tailscale version` on both ends; `apt-cache policy tailscale` shows
  the available stable version.
- `tcpdump -ni any 'udp port 41641'` showing traffic both ways rules out a
  firewall/NAT problem (UFW's `ts-input` chain normally accepts `tailscale0`).

Fix:
- `sudo apt-get install -y --only-upgrade tailscale`, then compare versions and
  retest. Back up `/var/lib/tailscale/tailscaled.state` first if convenient.

Verify:
- `tailscale ping --tsmp <peer>` returns a pong.
- Plain `ping -c 2 <tailnet-ip>` succeeds.
- A real TCP connect works, e.g. `bash -c 'echo > /dev/tcp/100.64.0.1/443'`.
- `tailscale status --json` shows a recent `LastHandshake` for each peer.

Keep all nodes on the same stable Tailscale version; upgrade stragglers in the
same window as the rest of the tailnet.
