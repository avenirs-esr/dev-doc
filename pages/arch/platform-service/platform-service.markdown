---
layout: page
title: Back-office split - the platform service (2026)
permalink: /platform-service/
---

In December 2026, the back-office was split in two. The settings and contents of the application moved to a new service, **avenirs-portfolio-platform**. The back-office keeps the **directory**: users, institutions, groups and access. This page explains why, what goes where, and what changes when you develop or deploy.

## Table of contents

- [In short](#in-short)
- [Why](#why)
- [What goes where](#what-goes-where)
- [How the two services work together](#how-the-two-services-work-together)
- [Where to put new code](#where-to-put-new-code)
- [Running it locally](#running-it-locally)
- [Deploying it on a server](#deploying-it-on-a-server)
- [Pull requests](#pull-requests)
- [What remains](#what-remains)

## In short

| | Before | After |
|---|---|---|
| Services | back-office | back-office (directory) and platform |
| Endpoints | `/back-office/...` | the same: **nothing to change in the fronts** |
| Database | `avenirs_back_office` | `avenirs_back_office` and `avenirs_platform` |
| Institution of a tool | foreign key | identifier, resolved by calling the back-office |
| Configurations and terms of use read by the api | from the back-office | from platform |
| Demo data | users, institutions, groups | unchanged: platform has none |

## Why

The back-office had become the place for everything an administrator can do. That is a screen, not a domain. Behind it were two blocks with little in common:

- **The directory** says who the users are, where they belong and what they can access. Every service depends on it, at almost every request.
- **The platform** holds the settings and contents of the application: tools, terms of use, alert message, rules on the traces. They change rarely, and from an administration page.

Keeping them together meant that a change to the alert message redeployed the service on which every access check depends. The code already showed the border: a single dependency linked the two blocks, the institution of a local tool.

## What goes where

| Domain | Service | Paths |
|---|---|---|
| Users and affiliations | back-office | `/back-office/external-users`, `/back-office/admin/external-users` |
| Institutions, their administrators and configuration | back-office | `/back-office/institutions`, `/back-office/admin/institutions`, `/back-office/config/institution` |
| Groups | back-office | `/back-office/groups`, `/back-office/admin/groups` |
| Access scopes and statistics | back-office | `/back-office/access` |
| Tools and their banners | **platform** | `/back-office/tools` |
| Terms of use | **platform** | `/back-office/cgu` |
| Website contents: alert, "build my life project" page | **platform** | `/back-office/config/website-content` |
| Rules on the traces | **platform** | `/back-office/config/traces` |
| Levels of the additional skills | **platform** | `/back-office/config/additional-skills` |
| Files of the tools and of the terms of use | **platform** | `/back-office/files`, `/back-office/storage` |

Platform keeps the `/back-office` prefix on purpose. The gateway sends each path to the right service, so the fronts and their generated client stay as they are.

## How the two services work together

```mermaid
flowchart LR
    F[Fronts] --> G[Gateway]
    G -->|tools, cgu, config, files| P[platform]
    G -->|users, institutions, groups| B[back-office]
    API[api] -->|trace rules, terms of use| P
    API -->|users, groups, access| B
    P -->|institutions of a user| B
    P --> PD[(avenirs_platform)]
    B --> BD[(avenirs_back_office)]
```

**The calls go one way.** Platform calls the back-office, never the opposite.

A local tool belongs to an institution, and a learner only sees the tools of their own institutions. Platform stores the identifier of the institution, and asks the back-office for the rest:

| Internal endpoint of the back-office | Answer |
|---|---|
| `GET /back-office/internal/institutions?ids=` | the institutions which exist among these |
| `GET /back-office/internal/institutions/scope?eppn=&scope=` | the institutions of a user as `LEARNER`, `STAFF` or `ADMINISTRATOR` |
| `GET /back-office/internal/users/id?eppn=` | the identifier of a user, recorded as the author of a file |

They require the internal API key. They are not in the OpenAPI specification, from which the gateway generates its routes, so they cannot be reached from outside.

**When the back-office does not answer**, local tools, the tools available to a learner and uploads fail. National tools in administration, the terms of use, the website contents and the configurations still work. A failure is never read as "no institution".

**When an institution is deleted**, its tools are no longer returned. Their rows stay in the platform database.

## Where to put new code

Ask one question: **is it about who someone is or where they belong?**

- Yes: back-office.
- No, it is a setting or a content of the application: platform.

Some rules follow:

- In platform, a feature which needs an institution goes through the `InstitutionDirectory` port. Do not copy names or types of institutions in the platform database: they would become wrong.
- An endpoint of the back-office meant for other services goes under `/back-office/internal`, with `@Hidden`.
- A path belongs to one service. If both document it, the gateway sends it to platform.
- A default value needed in every environment is a `ReferenceData` component (see [Demo data](../demo-dataset/#data-needed-in-every-environment)).

## Running it locally

Update srv-dev, add the password of the new database to your `.secrets.env`, then create the database and start the service:

```bash
# .secrets.env: SEC_AVENIRS_PORTFOLIO_PLATFORM_DB_PASSWORD=<any value>
docker compose pull
docker compose up -d postgresql-primary
docker compose exec postgresql-primary /docker-entrypoint-initdb.d/10-avenirs-databases.sh create platform
docker compose up -d
```

If you had created tools or terms of use you want to keep, run `services/postgresql/import-platform-data.sh`.

| | |
|---|---|
| Port | 10012 (10040 in the container) |
| Swagger | `http://localhost:10012/avenirs-portfolio-platform/swagger-ui/index.html` |
| Image tag | `AVENIRS_PORTFOLIO_PLATFORM_IMAGE_TAG` |

## Deploying it on a server

The order matters: the gateway must only send requests to platform once platform holds the data.

```mermaid
flowchart LR
    A[1. Add the password<br/>to .secrets.env] --> B[2. Deploy srv-dev:<br/>platform starts]
    B --> C[3. Create the database,<br/>copy the data]
    C --> D[4. Deploy the gateway<br/>and the api]
    D --> E[5. Deploy the back-office<br/>without the platform]
```

1. Add `SEC_AVENIRS_PORTFOLIO_PLATFORM_DB_PASSWORD` to the `.secrets.env` of the server and to Vaultwarden. PostgreSQL restarts at the next deployment, because its environment changes.
2. Deploy srv-dev. Platform restarts in a loop until its database exists: this is expected. The back-office still serves everything.
3. Create the database, then copy the data:

   ```bash
   docker compose exec postgresql-primary /docker-entrypoint-initdb.d/10-avenirs-databases.sh create platform
   services/postgresql/import-platform-data.sh
   ```

   The script reads the back-office and writes platform in one transaction. It refuses to overwrite tools, terms of use or files already there.
4. Deploy the gateway and the api. If someone changed a tool or a setting since step 3, run the copy again **just before**, with `--replace`. Never use `--replace` after this step: it would delete what was entered in platform.
5. Once platform is validated, deploy the back-office without these modules.

**Going back.** Until step 5, going back to the previous image of the gateway and of the api is enough: the back-office still has its code and its tables. What was entered in platform in the meantime is not copied back.

The files do not move. Platform reads the same S3 bucket as the back-office, or the same Docker volume with local storage.

## Pull requests

They come after those of the [demo data](../demo-dataset/#pull-requests), in this order:

| Step | Pull request | Content |
|---|---|---|
| 1 | [back-office#121](https://github.com/avenirs-esr/avenirs-portfolio-back-office/pull/121){:target="_blank"} | the two blocks separated in the code, internal endpoints |
| 2 | [platform#1](https://github.com/avenirs-esr/avenirs-portfolio-platform/pull/1){:target="_blank"} | the new service |
| 3 | [avenirs-workflows#133](https://github.com/avenirs-esr/avenirs-workflows/pull/133){:target="_blank"}, [avenirs-deployment#18](https://github.com/avenirs-esr/avenirs-deployment/pull/18){:target="_blank"}, [srv-dev#170](https://github.com/avenirs-esr/srv-dev/pull/170){:target="_blank"} | image tag, deployment scripts, container, database, copy of the data |
| 4 | [common#157](https://github.com/avenirs-esr/avenirs-portfolio-common/pull/157){:target="_blank"} | the CI of common also tests platform |
| 5 | [avenirs-gateway#3](https://github.com/avenirs-esr/avenirs-gateway/pull/3){:target="_blank"}, [api#650](https://github.com/avenirs-esr/avenirs-portfolio-api/pull/650){:target="_blank"} | the requests go to platform |
| 6 | [back-office#122](https://github.com/avenirs-esr/avenirs-portfolio-back-office/pull/122){:target="_blank"} | removal of the code which moved |

Steps 1 to 4 change nothing for the users. Step 5 is the switch, and needs the data to be copied first.

## What remains

- **The old tables** (`tool`, `cgu`, `file`, `configuration`, `configuration_translation`) stay in the back-office database, unused. A later migration will drop them, once platform is validated in every environment.
- **The levels of the additional skills** are in platform by default. They could join the skills of the api.
