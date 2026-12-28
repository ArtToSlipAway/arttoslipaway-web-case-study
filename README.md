# ArtToSlipAway — Web Platform Case Study

**English** | [Русский](README.ru.md)

[Public project catalog](https://github.com/ArtToSlipAway/ArtToSlipAway/blob/main/case-catalog.en.md)

Public case study for the ArtToSlipAway tattoo and art studio web platform.

The production source code, infrastructure configuration, credentials, customer data and internal integrations are kept in a private repository.

## Stack

- FastAPI
- PostgreSQL
- Nginx
- Docker
- GitHub Actions
- Telegram integration
- AI-assisted client workflows
- CRM and protected client cabinet

## Engineering focus

- backend architecture
- relational data modelling
- authentication and access control
- protected client file delivery
- CRM workflow design
- Telegram ↔ CRM integration
- AI workflow integration
- deployment and Linux administration
- CI and regression testing
- SEO and analytics

## Architecture

```mermaid
flowchart TD
    A[Public Website] --> B[Nginx]
    B --> C[FastAPI Backend]

    C --> D[(PostgreSQL)]
    C --> E[CRM]
    C --> F[Protected Client Cabinet]

    E --> G[Telegram Integration]
    E --> H[AI-assisted Workflows]
    E --> I[Content Workflow]

    F --> D
    E --> D
```

Detailed architecture: [docs/architecture.md](docs/architecture.md).

## Production

Website: https://arttoslipaway.art/

## Source-code policy

This repository intentionally contains no production application source code, database dumps, credentials, client information, deployment configuration or internal API implementation.

The working production repository is private.
