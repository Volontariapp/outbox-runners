# outbox-runners

Relay processes of the transactional outbox pattern: each runner polls the outbox tables of one service database and publishes the pending rows to Redis, as BullMQ jobs or as Redis Streams events.

## Overview

- Solves the dual write problem: a service writes its business change and its outbox row in the same PostgreSQL transaction, and a runner publishes the row afterwards. Delivery is eventually consistent and never blocks the synchronous gRPC or HTTP path.
- One runner per service database, so each one fails, restarts and scales on its own.
- Plain Node.js processes (no NestJS), started from `src/index.ts`. The polling, dispatch and push logic lives in the shared packages [`@volontariapp/outbox`](https://github.com/Volontariapp/npm-packages/tree/main/packages/outbox) and [`@volontariapp/database`](https://github.com/Volontariapp/npm-packages/tree/main/packages/database) (`OutboxRunner`).
- Each runner starts two loops on the same database:
  - **Jobs loop**: reads `jobs_outbox` and adds each row as a BullMQ job to the queue named by the row's `target` (consumed by [workers-runners](https://github.com/Volontariapp/workers-runners)).
  - **Events loop**: reads `event_queue` and appends each row to the Redis Stream `stream:<target service>` of every entry of `target_services` (consumed by [post-processors-runner](https://github.com/Volontariapp/post-processors-runner) and ws-service).
- Exposes `GET /health` (PostgreSQL and Redis checks through `@volontariapp/health-check`), and exits if the database connection is lost so that Kubernetes restarts the pod.
- Traces are exported through `@volontariapp/monitoring` (`src/tracing.ts`).

## Runners

| Runner | Database (default) | Health port (default) |
| :--- | :--- | :---: |
| `outbox-user` | `ms_user` | 4101 |
| `outbox-social` | `ms_social` | 4102 |
| `outbox-post` | `ms_post` | 4103 |
| `outbox-event` | `ms_event` | 4104 |
| `outbox-ws` | `ms_ws` | 4105 |
| `outbox-storage` | `ms_storage` | 4106 |
| `outbox-ranking` | `ms_ranking` | 4107 |

All seven runners share the same code shape: `src/runners/<domain>-jobs-outbox.runner.ts` and `src/runners/<domain>-event-queue.runner.ts`. The defaults come from each runner's `config/default.config.json`.

## Flow

```mermaid
flowchart LR
  MS[ms-* service] -- same transaction --> DB[(PostgreSQL<br/>jobs_outbox / event_queue)]
  R[outbox-&lt;domain&gt;] -- poll --> DB
  R -- BullMQ job --> Q[Redis queue]
  R -- XADD --> S[Redis Stream stream:&lt;service&gt;]
  Q --> W[workers-runners]
  S --> P[post-processors-runner / ws-service]
```

## Getting started

### Prerequisites

- Node.js 24 (the Docker images use `node:24-alpine`)
- Yarn 4 (`corepack enable`)
- PostgreSQL and Redis, provided locally by the `ci-tools` docker-compose stack (the `ci-tools` folder is a Git submodule)

### Command center

There is no root `package.json`: each runner is its own Yarn project. The interactive `command.sh` script runs a command in every `outbox-*` folder.

```bash
git submodule update --init
./command.sh
```

| Option | Action |
| :---: | :--- |
| 1 | `yarn install` in every runner |
| 2 | `yarn build` in every runner |
| 3 | `yarn lint` in every runner |
| 4 | `yarn test` in every runner |
| 5 | Remove `node_modules`, `dist`, `.yarn/cache` and `yarn.lock` |
| 6 | Bump the internal `@volontariapp/*` dependencies |
| 7 | Add or update a package in every runner |
| 8 | Run every runner locally (`yarn start:local`, through `concurrently`) |
| 9 | Update the `ci-tools` submodule |
| 10 | Scaffold a new runner (`scripts/create-outbox.sh`) |
| 11 | Safe rebase (stash, rebase, pop) |

### One runner

```bash
cd outbox-user
yarn install
yarn start:local   # NODE_ENV=local, runs src/index.ts with tsx
yarn build && yarn start
yarn test
yarn lint
```

## Configuration

Configuration is loaded by `@volontariapp/config` from `config/<NODE_ENV>.config.json`, then overridden by the environment variables mapped in `config/custom-env-vars.json`. The schema is `src/config/custom-config.ts`.

| Variable | Config key | Description |
| :--- | :--- | :--- |
| `PORT` | `port` | Port of the health server |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | `db.*` | PostgreSQL database of the service the runner relays |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_USERNAME`, `REDIS_PASSWORD`, `REDIS_DB_NAME` | `redis.*` | Redis that holds the BullMQ queues and the streams |
| `OUTBOX_BATCH_INTERVAL_MS` | `outbox.batchIntervalMs` | Polling interval (default 500) |
| `OUTBOX_MAX_IDLE_INTERVAL_MS` | `outbox.maxIdleIntervalMs` | Cap of the exponential backoff while the outbox is idle (optional) |
| `OUTBOX_BATCH_SIZE` | `outbox.batchSize` | Rows read per batch (default 50) |

## Project structure

```text
outbox-runners/
├── outbox-<domain>/
│   ├── config/            # <env>.config.json and custom-env-vars.json
│   ├── src/
│   │   ├── index.ts       # bootstrap: database, Redis, health server, both runners
│   │   ├── tracing.ts
│   │   ├── config/
│   │   ├── providers/     # database, Redis and health server
│   │   ├── repositories/  # jobs_outbox and event_queue repositories
│   │   └── runners/       # jobs runner and event queue runner
│   └── Dockerfile
├── scripts/create-outbox.sh
├── command.sh
├── ci-tools/              # submodule
└── ARCHITECTURE.md
```

## CI/CD

The workflow `.github/workflows/ci.yml` calls the shared `runner-pipeline.yml` of [ci-tools](https://github.com/Volontariapp/ci-tools) for the changed runners:

- lint, build, integration tests when a runner defines `test:integration`, and package version validation;
- on `main`, a Docker image per changed runner pushed to `ghcr.io/volontariapp/<runner>`, then an update of the [deploy](https://github.com/Volontariapp/deploy) repository, which ArgoCD syncs to the cluster;
- on pull requests labelled `docker-and-e2e`, branch images and the end-to-end suite.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the design notes (in French).

## Related repositories

- [npm-packages](https://github.com/Volontariapp/npm-packages): `@volontariapp/outbox`, `@volontariapp/database`, `@volontariapp/messaging`
- [workers-runners](https://github.com/Volontariapp/workers-runners): consumes the BullMQ jobs
- [post-processors-runner](https://github.com/Volontariapp/post-processors-runner): consumes the Redis Streams events
- [ci-tools](https://github.com/Volontariapp/ci-tools), [deploy](https://github.com/Volontariapp/deploy)
- Organization: https://github.com/Volontariapp
