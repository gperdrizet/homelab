# Secrets management

Current state, re-verified **2026-12-06**.

!!! important "No central secret store — and none planned"
    There is **no** Vaultwarden (or any other central secret manager) running
    anywhere in the fleet, and it is no longer on the roadmap. Earlier versions
    of this page described a two-layer Vaultwarden design; that was aspirational
    and has been removed. On-host `.env` files are the only truth.

## Where secrets actually live (verified 2026-12-06)

| Type | Location today |
|------|----------------|
| Infrastructure credentials (Grafana admin, SMTP, app DBs) | on-host `.env` files, e.g. `/srv/infra/.env` on gatekeeper (`chmod 600`); rendered into `/srv/infra/configs/alertmanager.yml` by `render-alertmanager.sh` |
| Per-project secrets | `.env` / `.env.production` / `.env.staging` next to each deployment (compose dirs, `/srv/infra/`) |
| Committed templates | `.env.template` files in project repos (names + placeholders only — **never values**) |
| CI/CD credentials | GitHub repo/org settings (Actions secrets) |
| Personal logins | outside this repo entirely (owner-managed) |

Repo convention unchanged: **no secret values are ever committed to this or
any repo**; only `.env.template` files.

## Known risk (accepted, explicit)

- **Rebuild = loss risk.** `.env` files are not backed up off-host anywhere.
  A rebuilt host cannot recover its secrets unless the files were manually
  copied. If a central store is ever adopted, this page is where it gets
  documented — until then, treat `/srv/infra/.env` (gatekeeper) and the
  per-project `.env` files as load-bearing and copy them into your
  personal password storage.
