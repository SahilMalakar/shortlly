# Shortly — Project Overview

> Project overview, architecture, runtime components, and deployment model for the Shortly application. For installation and operational commands, see [SETUP.md](./SETUP.md).

## 1. Project overview

Shortly is a URL management and redirection application. Users can submit a destination URL and create a shorter link, then visitors use that short link to reach the original destination. The application also records link views so that analytics can be persisted and queried.

The project is structured as a **Yarn workspaces monorepo**. The frontend, shared frontend components, shared API/domain types, styles, and backend are maintained in one repository while remaining separate packages.

The deployment material describes three ways to run the project:

1. Docker / Docker Compose.
2. Native production deployment on the host.
3. Native development on the host.

The current deployment work focuses on Docker and native production deployment on an Ubuntu EC2 instance.

## 2. Product capabilities

The application walkthrough demonstrates the following capabilities:

- Create short links from destination URLs.
- Support different link/code types, including digit-based codes, longer permanent codes, and very short ultra codes.
- Apply routing and handling based on the selected link type.
- Support Google OAuth when the corresponding credentials are configured.
- Redirect visitors from a short link to its destination.
- Record views and associated request information for analytics.

Some account functionality was still being developed in the supplied walkthrough. Check the current application and repository before assuming every sign-in option is enabled.

## 3. High-level architecture

```mermaid
flowchart TD
    Browser[Browser / Client]
    Web[React application]
    Server[Node.js + TypeScript server]
    PG[(PostgreSQL)]
    Redis[(Redis Streams)]
    Janitor[Janitor process]

    Browser --> Web
    Web -->|HTTP requests| Server
    Server -->|Create links, users, sessions, codes| PG
    Browser -->|Open short link| Server
    Server -->|Resolve destination| PG
    Server -->|Append view event when Redis is enabled| Redis
    Redis -->|Consume view events in batches| Janitor
    Janitor -->|Insert views and acknowledge events| PG
    Server -->|Direct view insert when Redis is disabled| PG
```

### 3.1 Backend server

The backend is a Node.js application written in TypeScript. It handles application routes, link creation, short-link redirects, and the server-side operations needed by the frontend. TypeScript is compiled to JavaScript before Node.js runs the production build.

The server listens on port **2080** in the deployment configuration discussed so far.

### 3.2 Janitor process

The Janitor is a separate backend process responsible for processing view events when Redis is enabled. It reads events from the Redis stream, writes them to PostgreSQL in batches, and acknowledges processed messages to Redis.

The walkthrough demonstrates a PM2 setup with multiple server workers and a separate Janitor process. The exact worker count is determined by the PM2 configuration and deployment environment.

### 3.3 PostgreSQL

PostgreSQL is the persistent relational data store. The application setup/seed process creates the database (when it does not already exist), creates the required tables and triggers, and inserts initial data such as the ultra-code records.

The project logs show tables for users, sessions, URLs, digit codes, ultra codes, views, and usernames, along with a link-type enum. The exact schema should be treated as the source of truth in the repository's database code.

### 3.4 Redis and asynchronous view processing

Redis is used as an in-memory stream for view events when `REDIS=true`.

The intended flow is:

1. A visitor opens a short link.
2. The server resolves the destination and appends a view event to the Redis stream.
3. The Janitor consumes the stream independently of the redirect request.
4. The Janitor inserts view records into PostgreSQL in batches.
5. Processed stream entries are acknowledged. The walkthrough describes a stream maximum length of approximately 100,000 entries.

When Redis is disabled, the application writes view records directly to PostgreSQL instead. This provides a simpler mode for testing, while Redis Streams decouples the redirect path from the analytics database writes.

## 4. Monorepo structure

The package names below are based on the project walkthrough and build sequence.

```text
Shortly/
├── packages/
│   ├── server/       # Node.js + TypeScript backend and Janitor runtime
│   ├── web/          # React frontend
│   ├── styles/       # Sass styles compiled to CSS
│   ├── reusable/     # Reusable frontend components/utilities
│   └── common/       # Shared API types and domain models
├── docker-compose.yml
├── Dockerfile
├── docker-entrypoint.sh
├── docker-run.sh
└── package.json      # Yarn workspace scripts
```

The tree is representative; consult the actual repository for the current file and directory layout.

### Package responsibilities

| Package / component | Responsibility                                                                               |
| ------------------- | -------------------------------------------------------------------------------------------- |
| `server`            | HTTP routes, backend logic, database access, redirect handling, and the Janitor entry point. |
| `web`               | React application and browser-side UI.                                                       |
| `styles`            | Sass source compiled into browser-ready CSS.                                                 |
| `reusable`          | Shared frontend components and reusable UI logic.                                            |
| `common`            | Shared API types and domain types used by frontend and backend.                              |
| `janitor` runtime   | Separate process that drains view events from Redis and persists them to PostgreSQL.         |

Yarn workspaces share dependency installation at the repository level. The build sequence compiles the reusable/common packages, the React application, styles, and the server. The resulting browser assets are placed where the server can serve them.

## 5. Technology stack

| Area                          | Technology                                          |
| ----------------------------- | --------------------------------------------------- |
| Backend                       | Node.js, TypeScript                                 |
| Frontend                      | React, TypeScript                                   |
| Styling                       | Sass (SCSS) compiled to CSS                         |
| Monorepo / package management | Yarn workspaces                                     |
| Persistent database           | PostgreSQL                                          |
| In-memory stream              | Redis Streams                                       |
| Process management            | PM2 for native production / optional container mode |
| Container deployment          | Docker, Docker Compose                              |
| Host environment              | Ubuntu on AWS EC2 in the current deployment lab     |

The Docker image observed in the deployment uses `node:22-alpine`. The native installation walkthrough used NVM and Node.js 24. Keep the runtime major version aligned with the repository's supported version when consistency between Docker and native deployments is important.

## 6. Important runtime configuration

The backend environment file is located at:

```text
packages/server/.env
```

Keep real credentials in this file or in the deployment environment. Do not commit secrets.

| Variable                  | Purpose / deployment note                                                                                                                 |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `PORT`                    | Backend listening port; the current deployment uses `2080`.                                                                               |
| `COOKIE_KEY`              | Secret used for cookie/session-related signing; use a random value of at least 32 characters as instructed in the deployment walkthrough. |
| `GOOGLE_CLIENT_ID`        | Optional Google OAuth client ID.                                                                                                          |
| `GOOGLE_CLIENT_SECRET`    | Optional Google OAuth client secret. Keep it private and rotate it if it has been exposed.                                                |
| `DB_HOST`                 | Docker: `postgres`. Native host deployment: `127.0.0.1`.                                                                                  |
| `DB_PORT`                 | PostgreSQL port, normally `5432`.                                                                                                         |
| `DB_USER` / `DB_PASSWORD` | PostgreSQL credentials. Use restricted application credentials in production.                                                             |
| `DB_DATABASE`             | Application database name; the deployment uses `Shortly`.                                                                                 |
| `REDIS`                   | Enables/disables Redis-based view processing.                                                                                             |
| `REDIS_URL`               | Docker: `redis://redis:6379`. Native host deployment: `redis://127.0.0.1:6379`.                                                           |
| `SEED_DB`                 | Container entrypoint flag that runs the database seed/reset operation when set to `true`. Do not leave it enabled for routine restarts.   |
| `START_MODE`              | Container startup selection: `node` or `pm2`.                                                                                             |
| `DOCKER`                  | Set to `true` in the container environment.                                                                                               |

The exact environment variable names and defaults should be verified against `packages/server/.env.example` and the current source code before deploying a changed revision.

## 7. Deployment models

### Docker / Docker Compose

The Docker Compose deployment runs four logical services:

- `app`: builds and runs the backend application and publishes port `2080`.
- `janitor`: runs `dist/janitor.js` as a separate service when the `node` Compose profile is enabled.
- `postgres`: PostgreSQL database service with a persistent named volume.
- `redis`: Redis service used for stream-based view processing.

The application and Janitor connect to the Compose services using the service names `postgres` and `redis`. PostgreSQL and Redis are not intended to be exposed directly to the public internet.

### Native production

The native production model installs Node.js, Yarn, PostgreSQL, Redis, and PM2 directly on Ubuntu. `yarn setup` installs dependencies, builds the packages, and seeds the database. `yarn start` launches the application through PM2. PM2 logs and status are used to verify the running processes.

### Native development

Native development uses the same core runtime dependencies, but runs the project's development scripts instead of relying on the production PM2 deployment. The exact development scripts should be taken from the current root and package-level `package.json` files.

## 8. Performance and scaling direction

The design aims to keep the short-link redirect path efficient and avoid a synchronous PostgreSQL write for every view when Redis is enabled. Redis Streams acts as a buffer between redirect handling and the analytics persistence process.

The walkthrough mentions a longer-term ambition of handling approximately one million reads per second and potentially rewriting selected backend components in a native language such as Rust or C/C++. This is a **design goal**, not a performance result established by the deployment work documented here. Capacity claims require repeatable load tests on a defined instance size and workload.

## 9. Operational notes

- The application is currently exposed on port `2080` for the EC2 lab deployment.
- Use `http://<EC2-PUBLIC-DNS>:2080` unless TLS has been configured separately. Direct HTTPS on port `2080` will not work without an HTTPS listener or reverse proxy.
- Allow inbound TCP `2080` in the EC2 Security Group for testing. Restrict the source to trusted IPs where possible. Keep SSH (`22`) similarly restricted.
- Do not expose PostgreSQL (`5432`) or Redis (`6379`) publicly. Use an SSH tunnel for local database/Redis GUI tools.
- The seed operation drops and recreates application tables, adds initial data, and flushes Redis. It is a first-time setup/reset operation, not a normal restart step.
- The current EC2 size used in the lab has roughly 2 GiB RAM and no swap. Native TypeScript builds can run out of memory; see [SETUP.md](./SETUP.md#native-build-memory-limit-on-small-ec2-instances).

## 10. Setup and deployment guide

See **[SETUP.md](./SETUP.md)** for:

- EC2 and network preparation.
- Docker installation and Compose deployment.
- Docker diagnostics and safe/destructive cleanup.
- Native Ubuntu prerequisites and production deployment.
- Native development notes.
- Database seeding, PM2, Redis Streams, and memory troubleshooting.
