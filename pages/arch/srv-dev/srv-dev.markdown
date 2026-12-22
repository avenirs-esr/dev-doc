---
layout: page
title: Development Environment
permalink: /srv-dev/
---

## Introduction

[srv-dev](https://github.com/avenirs-esr/srv-dev){:target="_blank"} holds the **configuration** of the platform: one [Docker Compose](https://docs.docker.com/compose/){:target="_blank"} file per service and the documentation. It contains no application code and builds nothing: every component is an image published on GHCR by its own repository. The same repository runs a developer machine, `dev`, `qualif` and `recette`.

Application architecture: [Overview](../arch-overview/). Why it is organized this way: [srv-dev simplification (2026)](../srv-dev-simplification/).

## Organization

| Path | Content |
|---|---|
| `docker-compose.yml` | Compose project `srv-dev`: includes (`include:`) the compose file of each service, all reading `.env` and `.secrets.env` |
| `services/<service>/docker-compose.yml` | apisix, cas, avenirs-portfolio (Java services and fronts), postgresql, valkey, opensearch, minio |
| `services/avenirs-portfolio/certs/cacerts` | Truststore mounted in the Java services |
| `services/postgresql/` | PostgreSQL image with pgBackRest, init script of the databases, backup documentation |
| `docker-compose.zero-downtime.yml` | Override used only by the [zero-downtime deployment](../deployment/#deployment-strategies) |
| `.env.example`, `.secrets.env.example` | Templates of the two files of each machine |

All containers share the network of the Compose project (`srv-dev_default`).

## Images

| Component | Repository | Tag variable (default `develop`) |
|---|---|---|
| api, back-office, platform, interoperability, statistics, security | `avenirs-portfolio-<service>` | `AVENIRS_PORTFOLIO_<SERVICE>_IMAGE_TAG` |
| Fronts (`/cofolio/`, `/back-office/`) | avenirs-cofolio-client | `AVENIRS_COFOLIO_CLIENT_IMAGE_TAG`, `AVENIRS_COFOLIO_BACKOFFICE_CLIENT_IMAGE_TAG` |
| CAS | [avenirs-cas](https://github.com/avenirs-esr/avenirs-cas){:target="_blank"} | `AVENIRS_CAS_IMAGE_TAG` |
| Gateway (APISIX) | [avenirs-gateway](https://github.com/avenirs-esr/avenirs-gateway){:target="_blank"} | `AVENIRS_GATEWAY_IMAGE_TAG` |

Images are multi-architecture (linux/amd64, linux/arm64). A tag is a branch (`develop`), a git tag (`1.2.0`) or `sha-<commit>`. To try a local build of a component, build its image with the tag `local` in its repository, set the tag to `local` in `.env`, then `docker compose up -d <service>`.

## Configuration

Two files at the root, written once per machine and kept out of git. Compose reads both for every service; a value in `.secrets.env` wins.

| File | Content | Template |
|---|---|---|
| `.env` | Settings of the machine: CAS public name and SAML label (`AVENIRS_CAS_SERVER_NAME`, `AVENIRS_CAS_ENV_LABEL`), test routes of the gateway (`AVENIRS_APISIX_MOCK_ENABLED`), storage backend (`COMPOSE_PROFILES`), public host (`AVENIRS_PUBLIC_HOST`), seeders (`AVENIRS_PORTFOLIO_SEEDER_ENABLED`), image tags | `.env.example`, ready for a developer machine |
| `.secrets.env` | Database passwords, API keys, CAS keys, OIDC client, HMAC secret, S3 credentials | `.secrets.env.example` |

- What is the same everywhere is written in the `environment:` of the Compose files, with the Spring property names. `docker compose config avenirs-portfolio-api` shows what a container receives.
- Compose refuses to start when a required secret is missing.
- The security context is signed with `AVENIRS_PORTFOLIO_HMAC_SECRET`, shared by the gateway and the services.
- On the servers, both files are stored in Vaultwarden (one entry per server) and copied by [avenirs-deployment](../deployment/).

## Startup

```bash
git clone git@github.com:avenirs-esr/srv-dev.git && cd srv-dev
cp .env.example .env
cp .secrets.env.example .secrets.env   # then fill in the values
docker compose up -d
```

Prerequisites: Git and Docker with Compose v2, on Linux, macOS or Windows (clone with LF line endings, enforced by `.gitattributes`). Node.js is only needed to commit in srv-dev (Husky and commitlint).

| Need | Command |
|---|---|
| Start or update | `git pull`, then `docker compose pull && docker compose up -d --remove-orphans` |
| Restart one service on a new image | `docker compose pull <service> && docker compose up -d <service>` |
| Logs, state | `docker compose logs -f <service>`, `docker compose ps` |
| Stop | `docker compose down` |
| Start from scratch (deletes every volume: databases, files, CAS keys) | `docker compose down -v`, then start |

Main end-points: `/cofolio/` and `/back-office/` (fronts), `/apim/v1/` (API), `/cas/login`, `/avenirs-portfolio-api/swagger-ui/index.html`, `/api-specs/openapi-merged.json` (merged specification, served by the gateway image).

## Gateway

APISIX runs in **standalone** mode and is the only entry point, on ports 80 and 443 (self-signed certificate of the image). Its configuration, its routes and its Lua plugins are built into the [avenirs-gateway](https://github.com/avenirs-esr/avenirs-gateway){:target="_blank"} image:

- the routes (`apisix.yaml`) are generated in that repository from the OpenAPI specifications of the services and the roles and permissions of common, then committed: a route change is a reviewed pull request;
- test routes are enabled only when `AVENIRS_APISIX_MOCK_ENABLED=true` (developer machines).

## Databases

PostgreSQL creates one role and one database per service on its first start, with `services/postgresql/init/10-avenirs-databases.sh` (mounted in `/docker-entrypoint-initdb.d`, passwords from `.secrets.env`). The role of each service owns its database and has no other right.

- **Migrations**: each service applies its Liquibase changelogs at startup.
- **Demo data**: api, back-office and security load their [dataset](../demo-dataset/) into an empty database when `AVENIRS_PORTFOLIO_SEEDER_ENABLED` is true (developer machines and dev; false on qualif and recette). The api writes its sample documents into the active storage.
- **Connections**: without a password only from inside the container; any network connection, including the published port 65432, needs the password of the role.

`<service>` is one of `api`, `back-office`, `platform`, `interoperability`, `statistics`, `security`:

| Need | Command |
|---|---|
| Create the missing roles and databases | `docker compose exec postgresql-primary /docker-entrypoint-initdb.d/10-avenirs-databases.sh` |
| Empty the database of a service, then refill it | `... 10-avenirs-databases.sh drop <service>`, `... create <service>`, then `docker compose restart avenirs-portfolio-<service>` |
| Write a changelog from a service repository | `mvn liquibase:diff -Dliquibase.password=…` |

## Database backup and restore

PostgreSQL is backed up with **pgBackRest**: physical backups plus continuous WAL archiving, which allows **point-in-time recovery (PITR)**. Everything lives in `services/postgresql` (`README-backup.md`, `avenirs-postgresql-overlay/backup/`). Only the primary is backed up.

```mermaid
flowchart LR
    P[(PostgreSQL primary)] -->|archive_command<br/>WAL, async| R[(volume postgres_primary_backup<br/>/var/lib/pgbackrest, stanza avenirs)]
    S[pg-backup-scheduler.sh<br/>every 5 min] -->|full / diff + expire| R
    H[pg-backup-check.sh<br/>Docker healthcheck] -.monitors.-> P
    H -.monitors.-> R
```

### How it works

| Aspect | Behavior |
|---|---|
| Image | `backup/Dockerfile` adds `pgbackrest` to `postgres:${POSTGRES_VERSION}` (`avenirs-postgres-pgbackrest`); `entrypoint-backup.sh` fixes permissions, starts the scheduler in the background, then hands over to the official entrypoint |
| WAL archiving | `archive_mode = on`, `archive_command = 'pgbackrest --stanza=avenirs archive-push %p \|\| exit 1'`, `archive_timeout = 15min` (a WAL is forced at least every 15 min), `archive-async=y` |
| Safeguard | `max_slot_wal_keep_size = 5GB`: an inactive replication slot cannot fill the disk |
| Startup | The scheduler waits for PostgreSQL, creates the stanza if missing, runs `check`, then an initial **full** backup if none exists |
| Schedule | Checked every 5 min. At `BACKUP_HOUR=02` (UTC): **full** on Sunday (`BACKUP_FULL_DAY=7`), **diff** the other days. `expire` runs after each successful backup |
| Retention | `repo1-retention-full=7` and `repo1-retention-diff=7`, `type=time`: 7 rolling days, with the WAL they need. Compression `zst` |
| Logs | `/var/log/pgbackrest/scheduler.log` (errors and backups only). Inactive replication slots are reported there |

### Monitoring

`pg-backup-check.sh` is the container healthcheck. The container becomes `unhealthy` when:

- PostgreSQL does not answer;
- WAL archiving fails (`last_failed_time > last_archived_time` in `pg_stat_archiver`);
- the last backup is older than 36 h (`MAX_BACKUP_AGE_H`);
- the repository disk is above 85 %.

The container has `restart: always`.

### Restore a previous version

```bash
docker compose stop postgresql-primary
docker compose run --rm --no-deps --entrypoint '' postgresql-primary pg-restore.sh "2026-10-13 14:15:00+02"   # no argument: latest archived state
docker compose up -d postgresql-primary
```

`pg-restore.sh` runs `pgbackrest --delta restore`; with a time it adds `--type=time --target=<time> --target-action=promote`. It runs in a one-off container on the data volume, with no scheduler and no server.

Before restoring:

1. **The restore overwrites the current database**: everything after the chosen time is lost. Stop the applications first, restart them afterwards.
2. Give the time **with its UTC offset** (`+02` in summer, `+01` in winter). Logs are in UTC.
3. The time must be after the oldest backup and before the last archived WAL (check with `pgbackrest info`, see below).
4. To target "now", force the archiving first with `SELECT pg_switch_wal();`, otherwise the error is `recovery ended before configured recovery target`.

Check after restoring:

```bash
docker logs --tail 60 avenirs-pgsql-primary 2>&1 | grep -Ei 'recovery|timeline|ready to accept|fatal'
docker compose exec -u postgres postgresql-primary pgbackrest --stanza=avenirs --type=full backup   # new full backup on the new timeline
docker compose exec -u postgres postgresql-primary pgbackrest --stanza=avenirs info                 # status: ok
```

A new timeline after a restore is normal.

### Commands

| Command | Effect |
|---|---|
| `docker compose exec -u postgres postgresql-primary pgbackrest --stanza=avenirs info` | Backups and WAL range available |
| `docker compose exec -u postgres postgresql-primary pgbackrest --stanza=avenirs --type=full backup` | Immediate full backup |
| `docker compose exec -u postgres postgresql-primary pg-backup-check.sh` | Run the healthcheck by hand (no output = OK) |
| `docker compose exec postgresql-primary sh -c 'psql -U "$POSTGRES_USER" -d postgres -c CHECKPOINT'` | Force a checkpoint: recycles archived WAL |

More in `services/postgresql/README-backup.md`.

## Deployment on the VMs

On the servers, this repository is not run by hand: it is driven by [avenirs-deployment](../deployment/), itself called by the [GitHub workflows](../workflows/).

## Containers architecture

```mermaid
flowchart LR
    U[Browser] -->|80 / 443| G[avenirs-apisix<br/>gateway image]
    G --> F1[avenirs-cofolio-client]
    G --> F2[avenirs-cofolio-backoffice-client]
    G --> CAS[avenirs-cas]
    G --> SEC[avenirs-portfolio-security]
    G --> API[avenirs-portfolio-api]
    G --> BO[avenirs-portfolio-back-office]
    G --> PF[avenirs-portfolio-platform]
    G --> INT[avenirs-portfolio-interoperability]
    G --> ST[avenirs-portfolio-statistics]
    subgraph Data
      PG[(postgresql-primary<br/>+ pgBackRest)]
      VK[(valkey)]
      OS[(opensearch<br/>+ dashboards)]
      MN[(minio<br/>profile minio)]
    end
    API & BO & PF & INT & ST & SEC --> PG
    API & PF -.->|files| MN
```

Valkey and OpenSearch run next to them as shared services. One-off containers: `avenirs-cas-saml-init` (SAML keys of CAS) and `avenirs-minio-init` (bucket, with the `minio` profile). File storage is a local volume, MinIO or an external S3, chosen in `.env`.
