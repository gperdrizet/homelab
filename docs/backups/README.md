# Backups

Backup **current state** for all homelab machines and data, re-verified
**2026-12-06**.

!!! important "No unified backup tool"
    There is no restic anywhere in the fleet (verified 2026-12-06: no `restic`
    binary on pyrite; never installed on the other hosts either). Earlier
    versions of this page described a restic design that was never implemented
    — it has been removed. Real coverage today is a handful of `pg_dump` cron
    jobs and nothing else.

## What is actually running

| Job | Where | Detail |
|-----|-------|--------|
| `0 2 * * * /srv/backups/backup-databases.sh` | gatekeeper cron | `docker exec … pg_dump \| gzip` for **logkeep + logkeep_staging** DBs; daily dumps retained on gatekeeper itself, no offsite copy, bench/feedback/bug-hunter DBs **not** covered |
| `0 3 * * * /srv/infra/scripts/backup-healthcheck.sh` | gatekeeper cron | checks the above; log at `/var/log/backup-healthcheck.log` |
| `0 3 * * * /opt/postgreSQL-server/scripts/backup.sh` | pyrite cron | `pg_dumpall \| gzip` of the multi-tenant postgres DB (30-day retention) → `/mnt/arkk/postgreSQL-server/backups/`; log at `/mnt/arkk/postgreSQL-server/backups/backup.log`. Fresh dumps confirmed 2026-12-05 and 2026-12-06 |
| — | ethics-gradient / the-educator | nothing; Minecraft world unprotected |

All three cron entries verified live in `crontab -l` on 2026-12-06.

## Targets

- **Primary:** the 15 TB local RAID array on pyrite (`/mnt/arkk`) — which is
  also the host being backed up for the postgres dumps (same-host copies).
- **Offsite (repo-class only):** every code/config repo is pushed to
  `gperdrizet/*` on GitHub, so repo-class data has an offsite copy (owner
  agreement 2026-12-01).

!!! warning "Backup topology"
    With the array now local to pyrite, backups of **pyrite host data** have
    no independent target — a disk/fire event on pyrite takes both.
    Offsite for non-repo data remains the priority gap.

## Gaps (explicit, current)

- **pyrite host data + the 15 TB array**: zero backups (only the postgres
  dumps land there, not the array itself).
- `~/Documents`, `~/Photos`, llama.cpp model weights: no backup.
- gatekeeper `/opt/` app data and `/srv/infra/data/` (Prometheus, Grafana,
  Loki): no backup.
- gatekeeper DB dumps: gatekeeper-only retention, no offsite copy.
- ethics-gradient and the-educator (incl. the Minecraft world): nothing.
- `.env` secret files: no off-host copy anywhere — see
  [secrets/README.md](../secrets/README.md).
