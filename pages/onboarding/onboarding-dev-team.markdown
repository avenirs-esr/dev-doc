---
layout: page
title: Onboarding Development Team
permalink: /onboarding-dev-team/
up: ../onboarding/
position: left
order: 3000
---

## Table of Contents  

- [Introduction](#introduction)  
- [Services to Open](#services-to-open)  
- [APC](#apc)  
- [Team Organization & Project Management](#team-organization--project-management)  
- [Rocket Chat](#rocketchat)
- [Repositories](#repositories)
- [Set up your machine](#set-up-your-machine)
- [Developer Resources](#developer-resources)

## Introduction[⇧](#table-of-contents)

This section is designed to guide you through your first steps on the project.
You'll find key information and useful resources to help you get started in the best possible conditions.

See the presentation given at the [ESUP Days in April 2025.](https://videos.esup-portail.org/esup-days/esupdays39/video/1776-esupdays39-01042025-apres-midi/){:target="_blank"}

Feel free to let us know if anything is missing or unclear.

## Services to Open[⇧](#table-of-contents)

Note: these services need to be opened by our team (manual labor required!).

- Create account in RECIA LDAP
- add to group for RENATER services
- add to group for Nextcloud RECIA
  - for freelancers creating personal folder
  - giving access to folders required
- Send email to explain/provide:
  - RECIA login + password
  - activating RECIA account
  - checking access on [RENATER account attributes](https://test-sp.federation.renater.fr/) using the rigth IDP.
  - first access [RocketChat](https://chat.esup-portail.org)
- RocketChat ESUP channels (development and functional).
- BBB ESUP.
- VPN RECIA: required to access the development server via ssh with a key ED25519. >> ask to Julien
- Team's Password manager: VaultWarden (invitation sent by email) - Organization + collection access
- GitHub: add the account to the organization and its team. It gives access to the repositories, including dev-doc and srv-dev, and to the GHCR images and the GitHub Packages of the organization.
- Vaultwarden: access to the collection holding the `.secrets.env` of a developer machine (srv-dev).

## APC[⇧](#table-of-contents)

- In French, APC: Approche Par Compétences.
- In English, CBA: Competency-Based Approach.

- [Avenirs-ESR Official site](https://avenirs-esr.fr/){:target="_blank"}
- [ESUP-ORA (CBA Modeling Tool for Teachers)](https://avenirs-esr.fr/ora/){:target="_blank"}
- [CBA Glossary](https://avenirs-esr.fr/reperes-apc/glossaire/){:target="_blank"}
- [FAQ](https://avenirs-esr.fr/reperes-apc/faq/){:target="_blank"}

## Team Organization & Project Management[⇧](#table-of-contents)

- [Project roadmap](../#roadmap){:target="_blank"}

**[TODO]:** *This section needs to be finalized, and some details need to be clarified.*

- Sprint duration: 3 weeks.
- AMOA Backlog management: [AMOA project board on GitHub](https://github.com/orgs/avenirs-esr/projects/3){:target="_blank"}
- Backlog management: [project board on GitHub](https://github.com/orgs/avenirs-esr/projects/3){:target="_blank"}
- Validation phase: [process description](../onboarding-testing/)
- Weekly Meetings: [ESUP BBB](https://greenlight.esup-portail.org/rooms/tic-lgh-n9r-wkf/join){:target="_blank"}
- Daily: [ESUP BBB](https://greenlight.esup-portail.org/rooms/tic-lgh-n9r-wkf/join){:target="_blank"}
- Chat:
  - [Development Channel on RocketChat](https://chat.esup-portail.org/group/Avenirs_developpement){:target="_blank"}
  - [Functional Channel on RocketChat](https://chat.esup-portail.org/group/Avenirs_fonctionnel){:target="_blank"}

## RocketChat[⇧](#table-of-contents)

When you log on to RocketChat, we strongly advise you to add a `front_team` or `back_team` tag (depending on your preference) and add at least `team` tag to your user settings. That way, you'll be notified along with the whole team whenever you need to be.

To achieve this, click on your avatar on top left corner > under `Account`, select `Preferences` > go to `En vedette` and add the tags you want.

If you need to tag either team, simply write `front_team` or `back_team` in your message.

⚠️ Be careful not to put `@` before it, as this will prevent the tag from working.

<br>
{% include img.html
        src="assets/images/rocket_chat_onboarding_tags.png"
        alt="Rocket Chat user preferences"
        width="50%"
%}
<br/>

## Repositories[⇧](#table-of-contents)

Every component has its own repository, which builds and publishes its Docker image on GHCR. [srv-dev](../srv-dev/) runs these images, on developer machines and on the servers.

**Project and documentation**

- [AVENIRS-Project](https://github.com/avenirs-esr/AVENIRS-Project/projects?query=is%3Aopen){:target="_blank"}: GitHub projects for project management (no code).
- [dev-doc](https://github.com/avenirs-esr/dev-doc){:target="_blank"}: this documentation (GitHub Pages).

**Backend (Java, Spring Boot)**

- [avenirs-portfolio-api](https://github.com/avenirs-esr/avenirs-portfolio-api){:target="_blank"}: portfolio domain API.
- [avenirs-portfolio-security](https://github.com/avenirs-esr/avenirs-portfolio-security){:target="_blank"}: security module (authentication, RBAC).
- [avenirs-portfolio-back-office](https://github.com/avenirs-esr/avenirs-portfolio-back-office){:target="_blank"}: back-office module (users, institutions, groups).
- [avenirs-portfolio-platform](https://github.com/avenirs-esr/avenirs-portfolio-platform){:target="_blank"}: settings and contents of the application (tools, terms of use, configurations).
- [avenirs-portfolio-interoperability](https://github.com/avenirs-esr/avenirs-portfolio-interoperability){:target="_blank"}: connectors and integrations with external systems and APIs.
- [avenirs-portfolio-statistics](https://github.com/avenirs-esr/avenirs-portfolio-statistics){:target="_blank"}: statistics module.
- [avenirs-portfolio-common](https://github.com/avenirs-esr/avenirs-portfolio-common){:target="_blank"}: library shared by the services, published on GitHub Packages (see [GitHub Packages access](../dev-handbook/#github-packages-access)).

**Frontend (Vue)**

- [avenirs-cofolio-client](https://github.com/avenirs-esr/avenirs-cofolio-client){:target="_blank"}: monorepo of the Cofolio application and the Backoffice application.
- [avenirs-dsav](https://github.com/avenirs-esr/avenirs-dsav){:target="_blank"}: design system Avenir(s), published on npm.

**Platform**

- [srv-dev](https://github.com/avenirs-esr/srv-dev){:target="_blank"}: configuration of the platform (Docker Compose), the same on developer machines and on the servers. See [Development Environment](../srv-dev/).
- [avenirs-gateway](https://github.com/avenirs-esr/avenirs-gateway){:target="_blank"}: API gateway (Apache APISIX, Lua plugins and routes).
- [avenirs-cas](https://github.com/avenirs-esr/avenirs-cas){:target="_blank"}: CAS server (Apereo CAS overlay, FER/WAYF).
- [avenirs-deployment](https://github.com/avenirs-esr/avenirs-deployment){:target="_blank"} (private): deployment of srv-dev on the servers. See [Deployment](../deployment/).
- [avenirs-workflows](https://github.com/avenirs-esr/avenirs-workflows){:target="_blank"}: reusable GitHub Actions workflows and actions. See [CI/CD workflows](../workflows/).

## Set up your machine[⇧](#table-of-contents)

Once the accesses above are open:

1. Install Git, Docker (Docker Desktop on macOS and Windows) and, depending on your work, SDKMAN (Java, Maven) and nvm (Node): see [Tools](../dev-handbook/#tools).
2. Backend: create a GitHub token for the common library: see [GitHub Packages access](../dev-handbook/#github-packages-access).
3. Start the whole platform locally with srv-dev: see [Development environment](../dev-handbook/#development-environment).
4. Clone the repository you work on and run it against the local platform.

## Developer resources[⇧](#table-of-contents)

- [Dev Handbook](../dev-handbook/){:target="_blank"}: versions, tools, local environment, git workflow, etc.
- [Development Environment](../srv-dev/){:target="_blank"}: how srv-dev is organized (images, configuration, gateway, databases).
- [srv-dev simplification (2026)](../srv-dev-simplification/){:target="_blank"}: why the platform runs from images, and what changed in December 2026.
- [Architecture](../arch/#simplified-architecture-overview){:target="_blank"}: see the simplified architecture overview diagram.
- [Progress report](../pages/03_2025_rapport_avancement){:target="_blank"}: an opinionated overview of the current status as of April 2025.
