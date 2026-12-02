!!! note
    Reviewed during the 2026-11 docs restructure; verify each item still
    applies before working it.

# Pyrite platform TODO

Open platform-level tasks after consolidation. Pyrite is headless
(2026-12) — desktop app verification items no longer apply.

## Networking and cleanup

- [ ] Remove one-off helper scripts no longer used after tailnet migration.

## Hardware and observability

- [ ] Install rasdaemon and enable persistent MCE capture.
- [ ] Check Supermicro X9SRA-3 BIOS updates and compatibility notes.

## Startup optimization

- [ ] Decide on nvidia-cdi-refresh.service disablement based on current container GPU passthrough needs.
