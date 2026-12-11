# Logisync — Architecture Overview

> Documentation only. This repository contains **no source code, configuration, credentials or business data**.

## Purpose
Logisync is an integration service that keeps an **ERP** and a **third-party logistics (3PL) provider** in sync:

- Reads stock movements from the ERP and applies them to the warehouse's inventory records.
- Sends order delivery-date updates back to the order system on a schedule.
- Provides an admin back-office to manage connection settings and monitor sync runs.

## Architecture

```mermaid
flowchart LR
    ERP[(ERP API)] <--> APP[Sync application]
    LOG[3PL provider] <--> APP
    CRON[Scheduler] --> APP
    APP --> DB[(Relational DB)]
    APP --> MQ[[Message queue]]
    MQ --> WORKER[Queue consumer]
    ADMIN[Admin back-office] --> APP
```

| Layer | Role |
|---|---|
| Scheduler | Triggers console commands on fixed daily schedules |
| Application | Business logic: stock-movement processing, delivery-date updates |
| Message queue | Decouples slow or retry-prone external calls from the main flow |
| Database | Stores integration settings, token state and sync history |
| Admin back-office | Authenticated UI for operators |
| Reverse proxy | Single public entry point in front of the application |

## Languages & stack
- **PHP** — Symfony framework, Doctrine ORM
- **SQL** — MariaDB/MySQL-compatible relational database
- **Messaging** — AMQP message broker (Symfony Messenger)
- **Twig** — back-office templates
- **Infrastructure** — Docker / Docker Compose, Nginx, cron

## Security design
- Secrets are supplied through environment variables and never committed to version control.
- OAuth tokens are stored separately from general settings.
- The back-office requires authentication, with access restricted by role.
- Only the reverse proxy is exposed publicly. Database, queue and workers stay on the internal container network.
- Outbound calls use retry and rate-limit middleware and authenticated, TLS-protected connections.
- Dependencies are locked and reviewed regularly.
