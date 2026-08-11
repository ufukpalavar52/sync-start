# sync-start

Docker Compose orchestration for the IMAP Sync platform. This repository contains **no application source code** — every service image is built directly from its own GitHub repository at build time. Cloning this repo and running `docker compose up` is enough to get the whole stack running.

## Table of Contents

- [Architecture](#architecture)
- [Repository Layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Infrastructure: Bundled or Bring Your Own](#infrastructure-bundled-or-bring-your-own)
  - [Option A — Use the bundled images (default)](#option-a--use-the-bundled-images-default)
  - [Option B — Use your own PostgreSQL / RabbitMQ](#option-b--use-your-own-postgresql--rabbitmq)
- [Database Migrations](#database-migrations)
- [Common Commands](#common-commands)
- [Ports](#ports)
- [Troubleshooting](#troubleshooting)

## Architecture

| Service | Container / Name | Stack | Role |
| --- | --- | --- | --- |
| `sync-panel` | `sync-panel` | Next.js (Node 22) | Web UI. Talks to the gateway over HTTP. |
| `sync-gw` | `imap.sync-gw` | Java 21 / Spring Boot | REST API gateway. Publishes sync jobs to RabbitMQ, calls the gRPC service, uses Redis and PostgreSQL. |
| `sync-grpc` | `sync-grpc` | Go 1.25 | gRPC service that manages sync operations and writes `imapsync` logs. |
| `sync-handler` | `sync-handler` | Go 1.25 on `gilleslamiral/imapsync` | Queue consumer that actually executes `imapsync` runs. |
| `sync-db` | `sync-db` | PostgreSQL 17 (alpine) | Primary datastore. **Optional — replaceable with your own instance.** |
| `rabbitmq` | `rabbitmq_server` | RabbitMQ 3 (management, alpine) | Job queue. **Optional — replaceable with your own instance.** |
| `redis` | `redis_server` | Redis 7 (alpine) | Cache / session store. |
| `liquibase` | `liquibase` | Liquibase + PostgreSQL JDBC | One-shot migration runner; creates the schema and exits. |

Two Docker networks are used:

- `frontend` — `sync-panel` ↔ `sync-gw`
- `backend` — all backend services and infrastructure

Source repositories pulled during the image builds:

- <https://github.com/ufukpalavar52/sync-panel>
- <https://github.com/ufukpalavar52/sync-gw>
- <https://github.com/ufukpalavar52/sync-grpc>
- <https://github.com/ufukpalavar52/sync-handler>
- <https://github.com/ufukpalavar52/sync-proto> (shared protobuf definitions)

## Repository Layout

```
.
├── docker-compose.yaml        # Root file; includes every service compose file
├── env.example                # Template for .env
├── gateway/                   # sync-gw   → Dockerfile + gateway.yaml
├── grpc/                      # sync-grpc → Dockerfile + grpc.yaml
├── handler/                   # sync-handler → Dockerfile + handler.yaml
├── panel/                     # sync-panel → Dockerfile + panel.yaml
└── infra/
    ├── postgre.yaml           # PostgreSQL service   (optional)
    ├── rabbitmq.yaml          # RabbitMQ service     (optional)
    ├── redis.yaml             # Redis service
    ├── liquibase.yaml         # Migration runner
    └── liquibase/             # Dockerfile + changelog + change sets
```

The root `docker-compose.yaml` only wires things together via `include:`, so a service can be added or removed by editing a single line.

## Prerequisites

- Docker Engine 24+ with Compose v2 (the `include:` directive requires Compose **v2.20+**)
- Git
- Outbound internet access — the builds clone the source repositories and download Maven/npm/Go dependencies
- ~4 GB free disk space for images and build caches

> **Apple Silicon note:** `sync-handler` is pinned to `linux/amd64` because the upstream `imapsync` image is amd64-only. It runs under emulation on arm64 Macs, which makes its first build noticeably slower.

## Quick Start

```bash
git clone <this-repo> sync-start
cd sync-start

# 1. Create your environment file
cp env.example .env

# 2. Edit .env — at minimum change the passwords and JWT_SECRET_KEY
$EDITOR .env

# 3. Build and start everything
docker compose up -d --build

# 4. Follow the logs
docker compose logs -f
```

When the stack is up:

- Panel (UI): <http://localhost:3000>
- Gateway (API): <http://localhost:8080>
- RabbitMQ management console: <http://localhost:15672>

The `liquibase` container runs once, applies the schema and exits with code `0` — that is expected behaviour, not a crash.

## Configuration

All services read the same `.env` file at the repository root (it is `.gitignore`d). Copy `env.example` and adjust it.

### Gateway / application

| Variable | Default | Description |
| --- | --- | --- |
| `API_GW_HOST` | `sync-gw` | Gateway hostname on the internal network |
| `API_GW_PORT` | `8080` | Gateway port inside the container |
| `API_GW_SCHEME` | `http` | Scheme used to build gateway URLs |
| `API_GW_BASE_URL` | `http://host.docker.internal:8080` | Base URL the **browser** uses to reach the API; must be reachable from outside Docker |
| `IMAPSYNC_GW_PORT` | `8080` | Host port published for the gateway |
| `IMAP_SYNC_PANEL_PORT` | `3000` | Host port published for the panel |
| `JWT_SECRET_KEY` | `jWTSecretKey` | **Change this.** Signing key for JWTs |

### gRPC and sync engine

| Variable | Default | Description |
| --- | --- | --- |
| `APP_GRPC_PORT` | `50051` | gRPC listen port |
| `APP_PORT` | `${APP_GRPC_PORT}` | Alias used by the gRPC service |
| `SYNC_GRPC_SERVER` | `static://sync-grpc:50051` | gRPC target used by the gateway and handler |
| `IMAPSYNC_PATH` | `imapsync` | Path to the `imapsync` binary inside the handler image |
| `SYNC_LOG_PATH` | `/log/imapsync` | Log directory, backed by the shared `imapsync_log` volume |

### PostgreSQL

| Variable | Default | Description |
| --- | --- | --- |
| `DB_HOST` | `sync-db` | Database host — point this at your own server to use an external database |
| `DB_PORT` | `5432` | Host port published by the bundled database |
| `DB_DATABASE` | `imapsync` | Database name |
| `DB_USER` | `dbuser` | Username |
| `DB_PASSWORD` | `dbpassword` | Password — **change this** |

### RabbitMQ

| Variable | Default | Description |
| --- | --- | --- |
| `QUEUE_HOST` | `rabbitmq` | Broker host — point this at your own broker to use an external one |
| `QUEUE_PORT` | `5672` | Broker port |
| `QUEUE_USER` | `queueUser` | Username |
| `QUEUE_PASSWORD` | `queuePassword` | Password — **change this** |

### Redis

| Variable | Default | Description |
| --- | --- | --- |
| `REDIS_HOST` | `redis` | Redis host |
| `REDIS_PORT` | `6379` | Redis port inside the container |
| `REDIS_EXT_PORT` | `16379` | Host port published for Redis |
| `REDIS_PASSWORD` | `redispassword` | Password — **change this** |

### E-mail verification (optional)

| Variable | Default | Description |
| --- | --- | --- |
| `EMAIL_VERIFICATION_ENABLE` | `false` | Enables the e-mail verification flow |
| `EMAIL_VERIFICATION_MAIL_FROM` | `no-reply@localhost` | Sender address |
| `EMAIL_VERIFICATION_SUBJECT` | `Email Verification` | Mail subject |
| `EMAIL_VERIFICATION_URL` | `verification-url` | Link target included in the mail |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` | empty | Required only when verification is enabled |

## Infrastructure: Bundled or Bring Your Own

**RabbitMQ and PostgreSQL are optional components of this stack.** You can either let Compose start the images shipped here, or skip them entirely and connect the application services to infrastructure you already run (a managed database, an existing broker, a shared cluster). Both paths are fully supported — the choice is made in `.env` and in the root `docker-compose.yaml`.

### Option A — Use the bundled images (default)

Do nothing special. `infra/postgre.yaml` (`postgres:17-alpine`) and `infra/rabbitmq.yaml` (`rabbitmq:3-management-alpine`) are already included from the root compose file and start automatically:

```bash
docker compose up -d --build
```

Data is persisted in the named volumes `pg_data`, `rabbitmq_data` and `redis_data`, so it survives `docker compose down`.

### Option B — Use your own PostgreSQL / RabbitMQ

To use services you already operate, remove the bundled ones and point the configuration at your own endpoints.

**1. Drop the include(s) you do not need** in `docker-compose.yaml`:

```yaml
include:
    - gateway/gateway.yaml
    - grpc/grpc.yaml
    - handler/handler.yaml
    - panel/panel.yaml
    # - infra/rabbitmq.yaml     # using an external broker
    - infra/redis.yaml
    # - infra/postgre.yaml      # using an external database
    - infra/liquibase.yaml      # keep it if you want migrations applied automatically
```

**2. Remove the matching `depends_on` entries.** Compose fails to start if a `depends_on` refers to a service that no longer exists. When RabbitMQ is removed, delete the `- rabbitmq` line from:

- `gateway/gateway.yaml`
- `handler/handler.yaml`

**3. Point `.env` at your own hosts:**

```dotenv
# External PostgreSQL
DB_HOST=db.internal.example.com
DB_PORT=5432
DB_DATABASE=imapsync
DB_USER=my_user
DB_PASSWORD=my_password

# External RabbitMQ
QUEUE_HOST=mq.internal.example.com
QUEUE_PORT=5672
QUEUE_USER=my_user
QUEUE_PASSWORD=my_password
```

**4. Make sure the containers can reach your services.**

- Running on the **same Docker host**: use `host.docker.internal` (macOS/Windows, and Linux with `extra_hosts: ["host.docker.internal:host-gateway"]`).
- Running on **another machine**: use the DNS name or IP address, and make sure the firewall allows traffic from the Docker host.
- Running in **another Compose project or Docker network**: attach the `backend` network as external, or add the existing network to the services that need it.

**5. Prepare the database.** The database named in `DB_DATABASE` must exist and the user must have permission to create tables. Keeping `infra/liquibase.yaml` included is the easiest path — it connects over JDBC to `DB_HOST` and applies the schema. If your policy forbids automated DDL, exclude it and apply the change sets in `infra/liquibase/changes/` manually.

Mixed setups work exactly the same way: keeping the bundled PostgreSQL while using an external RabbitMQ (or vice versa) only requires changing the lines that concern that one component.

## Database Migrations

Migrations are managed by Liquibase. The master changelog is `infra/liquibase/changelog.yaml` and the change sets live in `infra/liquibase/changes/`:

| File | Creates |
| --- | --- |
| `001-create-encryption-keys-table-postgres.yaml` | `encryption_keys` |
| `002-create-users-table.yaml` | `users` |
| `003-create-imap-syncs-table-postgres.yaml` | `imap_syncs` |

Run them on demand:

```bash
docker compose run --rm liquibase
```

To add a migration, drop a new file into `infra/liquibase/changes/` and reference it from `changelog.yaml`. The directory is bind-mounted into the container, so a rebuild is not required.

## Common Commands

```bash
# Start everything (build on first run)
docker compose up -d --build

# Rebuild a single service, pulling the latest upstream code
docker compose build --no-cache sync-gw
docker compose up -d sync-gw

# Logs for a single service
docker compose logs -f sync-handler

# Service status
docker compose ps

# Stop (volumes are kept)
docker compose down

# Stop and delete all data (destructive)
docker compose down -v
```

> The Dockerfiles `git clone` their sources during the build, so Docker's layer cache may serve stale code. Use `--no-cache` when you want to pick up the newest upstream commits.

## Ports

| Host port | Service | Notes |
| --- | --- | --- |
| `3000` | `sync-panel` | Override with `IMAP_SYNC_PANEL_PORT` |
| `8080` | `sync-gw` | Override with `IMAPSYNC_GW_PORT` |
| `50051` | `sync-grpc` | Override with `APP_GRPC_PORT` |
| `5432` | `sync-db` | Only when the bundled PostgreSQL is used; override with `DB_PORT` |
| `5672` | `rabbitmq` | Only when the bundled RabbitMQ is used (AMQP) |
| `15672` | `rabbitmq` | Only when the bundled RabbitMQ is used (management UI) |
| `16379` | `redis` | Override with `REDIS_EXT_PORT` |

## Troubleshooting

**The panel loads but every API call fails.**
`API_GW_BASE_URL` is resolved by the browser, not by the container. It must be an address reachable from your machine (e.g. `http://localhost:8080` or a public hostname) — an internal name such as `sync-gw` will not work.

**`service "…" depends on undefined service "rabbitmq"`.**
The RabbitMQ include was removed but a `depends_on: rabbitmq` entry is still present. See step 2 of [Option B](#option-b--use-your-own-postgresql--rabbitmq).

**Liquibase cannot connect to the database.**
Check `DB_HOST`, `DB_USER`, `DB_PASSWORD` and that the database exists. With the bundled PostgreSQL, wait for its health check to pass (`docker compose ps` shows `healthy`) and re-run `docker compose run --rm liquibase`.

**`include` is reported as an unknown key.**
Compose is older than v2.20. Upgrade Docker Compose.

**The `sync-handler` build is very slow on Apple Silicon.**
Expected — the image is amd64-only and runs through emulation.

**Services start before their dependencies are ready.**
`depends_on` waits for the container to start, not for the process to be ready. All services are configured to restart, so the stack converges after a few seconds; check the logs if it does not.
