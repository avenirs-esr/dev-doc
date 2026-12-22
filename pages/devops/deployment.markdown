---
layout: page
title: Devops - Deployment (avenirs-deployment)
permalink: /deployment/
---

[`avenirs-deployment`](https://github.com/avenirs-esr/avenirs-deployment){:target="_blank"} is a small **Bash** orchestrator with no application code. On each VM it lives next to `srv-dev` in `/opt/avenirs-dev/` and: updates srv-dev, puts it on the right branch or tag, copies the settings and secrets of the server, pulls the images and (re)starts the containers with Docker Compose. **It builds nothing**: every component is an image published by the CI of its repository (see [srv-dev](../srv-dev/) and [srv-dev simplification (2026)](../srv-dev-simplification/)).

## Table of contents

- [How it works](#how-it-works)
- [Configuration](#configuration)
- [Deployment strategies](#deployment-strategies)
- [GitHub authentication](#github-authentication)
- [Contract with srv-dev](#contract-with-srv-dev)
- [Commands](#commands)
- [Troubleshooting](#troubleshooting)

## How it works

```mermaid
flowchart LR
    W[GitHub workflow<br/>self-hosted runner] -->|writes AVENIRS_*_IMAGE_TAG| S[secrets/.secrets.env]
    W --> U[update_avenirs-deployment.sh]
    U --> D[deploy_srv-dev*.sh]
    D --> P[pull srv-dev<br/>+ checkout of the ref]
    P --> E[copy .env and .secrets.env<br/>into srv-dev]
    S --> E
    E --> R[docker compose pull<br/>docker compose up -d]
    R --> M[each service applies<br/>its Liquibase migrations]
```

| File | Role |
|---|---|
| `conf/deployment.conf` | Per-VM configuration, **gitignored** (template: `deployment.conf.sample`) |
| `conf/tags.conf` | Version manifest of qualif and recette (`<env>.<repository> = <tag>`): a deployment to these environments is a pull request on this file |
| `secrets/` | `.env` and `.secrets.env` of the server, GitHub App private key, all gitignored and stored in Vaultwarden |
| `scripts/deploy_srv-dev.sh` | Classic deployment |
| `scripts/deploy_srv-dev_zero-downtime.sh` | Rolling update per replica with health checks and rollback |
| `scripts/srv-dev_env.sh` | Functions shared by both scripts: copy of the `.env` files, reset of a database |
| `scripts/set_target_branches.sh` | Puts srv-dev on the ref from `deployment.conf` |
| `scripts/clone_srv-dev.sh`, `pull_srv-dev.sh` | First clone, srv-dev update |
| `scripts/cleanup_docker.sh` | Purges images older than 168 h, build cache beyond 5 GB, orphan volumes (`--dry-run` available) |
| `scripts/get_jwt.sh`, `get_installation_*.sh` | GitHub App authentication |

## Configuration

### deployment.conf

Format `KEY = value`; empty lines and `#` comments are ignored.

| Key | Values | Default if missing | Effect |
|---|---|---|---|
| `RESET_DB` | true, false | **true** | true: the databases of the services are dropped and recreated, then seeded again by the services at startup. false: kept as is |
| `srv-dev` | branch or tag | current branch | Ref of srv-dev. A tag is checked out as is, a branch is pulled |

> A missing `RESET_DB` key defaults to `true` and **wipes the databases**. Make sure it is present in the `deployment.conf` of every VM.

### Versions of the components

The services are not submodules anymore: their version is the **tag of their image**, one variable per component (`AVENIRS_PORTFOLIO_API_IMAGE_TAG`, `AVENIRS_CAS_IMAGE_TAG`, `AVENIRS_GATEWAY_IMAGE_TAG`…, `develop` by default). The deploy workflow of [avenirs-workflows](../workflows/) writes them in `secrets/.secrets.env` of the server, from `tags.conf` for qualif and recette. Images are built once by the CI of each repository at its tag and never rebuilt: promoting a version means copying the same tag to the next environment. Versions: `X.Y.Z-qa` for qualif, `X.Y.Z-rc` for recette, `develop` for dev ([tagging strategy](../devops/#tagging-strategy)).

### Settings and secrets of the server

| File in `secrets/` | Content | Template (srv-dev) |
|---|---|---|
| `.env` | Settings of the server: CAS public name and SAML label, storage backend, public host, seeders (false on qualif and recette), test routes off | `.env.example` |
| `.secrets.env` | Passwords, keys, HMAC secret, image tags | `.secrets.env.example` |

Both are copied to the root of srv-dev at each deployment. On the first deployment after the srv-dev bootstrap was removed, `secrets/.env` is created from the files the bootstrap had generated (the CAS settings are derived from the existing SAML volume): store it in Vaultwarden afterwards.

## Deployment strategies

```mermaid
flowchart TB
    subgraph Classic
      direction LR
      c1[pull images] --> c2[docker compose up -d] --> c3[RESET_DB: recreate databases]
    end
    subgraph Zero-downtime
      direction LR
      z1[pull images<br/>stack still up] --> z2[new replica + health check] --> z3[gateway reload, drain, remove old<br/>rollback on failure]
    end
```

| | Classic | Zero-downtime |
|---|---|---|
| Downtime | restart of the changed containers | ~0 on api, back-office, platform, statistics, security and cofolio-client |
| `RESET_DB=true` | yes | refused |
| Automatic rollback | no | yes, per service |
| Unchanged services | left running by Compose | skipped (same image and same configuration) |
| srv-dev dependency | `docker-compose.yml` | `docker-compose.yml` + `docker-compose.zero-downtime.yml` |

- With zero-downtime, **the new replica applies its Liquibase migrations while the old version is serving**: migrations must be backward compatible (add first, remove in a later release).
- The zero-downtime script takes a `flock` lock and falls back to the classic script when there is no installation. The classic script does not take the lock.
- Zero-downtime requires Docker Compose ≥ 2.24.4.
- A merge on `develop` starts the deployment of dev right away, possibly before the CI has published the new `develop` image: if so, the previous image is deployed. Run the deployment again once the image is published.

## GitHub authentication

GitHub access goes through the `avenirs-deploy-app` GitHub App. The token is given to git by a temporary `GIT_ASKPASS` script (never in the URL or `.git/config`).

```mermaid
flowchart LR
    K[private key<br/>secrets/] --> J[get_jwt.sh<br/>JWT RS256, 10 min]
    J --> I[get_installation_id.sh]
    J --> T[get_installation_token.sh]
    I --> T
    T --> G[git, user x-access-token]
```

## Contract with srv-dev

This repository depends on files, service names and volumes defined in srv-dev. **Any rename on the srv-dev side breaks the deployment.**

| Used by avenirs-deployment | Defined in srv-dev |
|---|---|
| `.env`, `.secrets.env` at the root | Read by every compose file (`include:` of `docker-compose.yml`) |
| `docker compose pull`, `up -d --remove-orphans` | Compose project `srv-dev` |
| `docker-compose.zero-downtime.yml` | Removes `container_name` and `ports`, adds healthchecks and Spring graceful shutdown (45 s) |
| Service names | `avenirs-portfolio-<service>`, `avenirs-cofolio-client`, `postgresql-primary` |
| Container `avenirs-apisix` | `apisix reload` after each swap (zero-downtime) |
| `/docker-entrypoint-initdb.d/10-avenirs-databases.sh drop <service>`, then `create <service>` | Reset of a database (`RESET_DB=true`) |
| Volume `srv-dev_file-storage` | Recreated with the database of the api, which writes its sample documents again at startup |

Host prerequisites: git, jq, openssl, curl, flock, Docker with Compose v2 (≥ 2.24.4 for zero-downtime), user in the `docker` group. Node, Java and Maven are not needed anymore.

## Commands

On a VM, from `/opt/avenirs-dev` as user `srvdev`:

```bash
# Developer setup (git hooks: no direct commit on main / develop)
bash setup-git-hooks.sh

# Update this repository
./avenirs-deployment/scripts/update_avenirs-deployment.sh

# First time: create the configuration, then put .env, .secrets.env and the GitHub App key in secrets/
cp avenirs-deployment/conf/deployment.conf.sample avenirs-deployment/conf/deployment.conf

# Classic deployment
./avenirs-deployment/scripts/deploy_srv-dev.sh

# Rolling update (RESET_DB=false)
bash avenirs-deployment/scripts/deploy_srv-dev_zero-downtime.sh

# Docker cleanup
bash avenirs-deployment/scripts/cleanup_docker.sh --dry-run
```

## Troubleshooting

- **The deployment runs an old version of the scripts.** `update_avenirs-deployment.sh` and `pull_srv-dev.sh` ignore a failed `git pull` (`--ff-only`): with local modifications in a clone on the server, the pull is refused and the deployment silently continues on the previous version. Keep both clones clean (`git status`), and stash or commit any local change.
- **A secret is missing.** Docker Compose refuses to start and names the variable: add it to `secrets/.secrets.env` (and to Vaultwarden).
- **What does a container receive?** `docker compose config <service>` in srv-dev.
