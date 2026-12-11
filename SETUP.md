# Shortly — Setup and Deployment

This guide documents the Docker and native deployment workflows used for the Shortly project on Ubuntu / AWS EC2. It covers first-time setup, routine operation, cleanup, and issues encountered during deployment.

> **Scope:** This guide is for the Shortly project described in the project architecture walkthrough. It does not use the separate `URL Shortener Service` README or its Express/MongoDB configuration.

## 1. Deployment choices

The project walkthrough describes three setup modes:

| Mode               | Runtime model                                               | Main use                                           |
| ------------------ | ----------------------------------------------------------- | -------------------------------------------------- |
| Docker             | Docker Compose services                                     | Reproducible deployment and isolated dependencies. |
| Native production  | Host-installed Node.js, PostgreSQL, Redis, and PM2          | Run the production build directly on Ubuntu.       |
| Native development | Host-installed dependencies and package development scripts | Local development and watch-mode workflows.        |

The commands below distinguish commands confirmed by the project walkthrough from checks added during the EC2 troubleshooting work.

## 2. EC2 and network preparation

### 2.1 Instance and SSH access

The walkthrough used an Ubuntu ARM EC2 instance with approximately 2 GiB RAM and a 25 GiB root disk. The actual instance can differ, but check available resources before building the project:

```bash
free -h
df -h /
nproc
```

Connect using the SSH alias configured on your workstation (the alias used during this deployment was `sky`):

```bash
ssh sky
```

Keep the private key on the client machine and ensure its file permissions are restricted. Do not copy private keys into the repository or the EC2 application directory.

### 2.2 Security Group

For the current direct-to-application test deployment, configure the EC2 Security Group with:

|   Port | Protocol | Purpose             | Recommended source                                                                      |
| -----: | -------- | ------------------- | --------------------------------------------------------------------------------------- |
|   `22` | TCP      | SSH administration  | Your current public IP/CIDR only.                                                       |
| `2080` | TCP      | Shortly application | Your IP for private testing; broader access only when intentionally publishing the app. |

Do **not** add public inbound rules for PostgreSQL `5432` or Redis `6379`. Use an SSH tunnel when connecting from local GUI clients.

### 2.3 Application URL and HTTP/HTTPS

The app listens on port `2080`. Until a TLS reverse proxy or HTTPS listener is configured, access it using:

```text
http://<EC2-PUBLIC-DNS>:2080
```

Using `https://` directly against the plain HTTP application can fail. The deployment test became reachable after using the HTTP URL and ensuring the EC2 network path allowed port `2080`.

## 3. Docker deployment

### 3.1 Install Docker and Docker Compose

Install Docker Engine and the Compose plugin using the official Docker instructions for the Ubuntu release running on the instance. The deployment walkthrough installs Docker and Compose before running the project wrapper.

Verify the installation:

```bash
docker --version
docker compose version
sudo systemctl status docker --no-pager
```

If the current user cannot access the Docker daemon, use `sudo` for Docker commands. To allow the Ubuntu user to run Docker without `sudo`:

```bash
sudo usermod -aG docker "$USER"
```

Then log out and log back in (or start a new login session) so the group membership is refreshed. A `newgrp docker` shell can also refresh the group for the current terminal session.

> Membership in the `docker` group is effectively privileged access to the host. Only add trusted users.

### 3.2 Clone the project

Clone the project repository and use the deployment branch intended for the walkthrough. The supplied deployment lecture refers to a maintained branch named `udcc`; check that it still exists and is current before using it.

```bash
git clone --branch udcc <REPOSITORY-URL> Shortly
cd Shortly
```

If the branch has changed, use the branch maintained by the project instead of blindly copying an old branch name.

### 3.3 Configure the environment

The backend environment file is:

```text
packages/server/.env
```

Create it from the example file if it does not exist:

```bash
cp packages/server/.env.example packages/server/.env
nano packages/server/.env
```

Configure the required database, Redis, port, cookie, and optional OAuth values. For Docker Compose, the application uses the Compose service names for its dependencies:

```dotenv
PORT=2080
COOKIE_KEY=<random-secret-at-least-32-characters>

DB_HOST=postgres
DB_PORT=5432
DB_USER=Shortly
DB_PASSWORD=<database-password>
DB_DATABASE=Shortly

REDIS=true
REDIS_URL=redis://redis:6379
```

The Compose file also supplies container-specific values such as `DOCKER=true`, and passes `SEED_DB` and `START_MODE` from the shell environment. The actual `.env.example` may contain additional required fields. Configure Google OAuth values only if Google sign-in is required; they are optional for basic application testing.

Never commit `.env` or real credentials. Use a fresh, high-entropy cookie secret. If an OAuth client secret or database password has been exposed, rotate it.

### 3.4 Compose services

The Compose setup used in this deployment contains four services:

| Service    | Role                | Important configuration                                                                                             |
| ---------- | ------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `postgres` | PostgreSQL          | `postgres:16-alpine`, health check using `pg_isready`, persistent `postgres_data` volume.                           |
| `redis`    | Redis               | `redis:7-alpine`, health check using `redis-cli ping`.                                                              |
| `app`      | Main application    | Builds from the repository, publishes `2080:2080`, waits for healthy PostgreSQL and Redis, mounts application logs. |
| `janitor`  | View-event consumer | Runs `node dist/janitor.js`, uses the same app image, and is enabled through the `node` Compose profile.            |

Within the Compose network, use `postgres` and `redis` as hostnames. Do not replace these with `localhost` inside the containers: `localhost` would refer to the current container, not the database or Redis service.

The Janitor service in the `node` profile is used with the single-Node-process mode. In PM2 mode, the PM2 ecosystem configuration is responsible for managing the application processes; do not also start a second Janitor instance unless the process configuration explicitly requires it.

### 3.5 First-time Docker startup

The repository includes an interactive helper:

```bash
sudo ./docker-run.sh
```

The script asks whether to seed the database, whether to use PM2 cluster mode or a single Node process, and whether to rebuild the image.

For a clean first-time deployment:

1. Choose **Yes** for database seeding.
2. Choose the intended process mode. The single-Node option uses the separate Compose Janitor service in the `node` profile. The PM2 option starts through the PM2 ecosystem configuration.
3. Rebuild the application image if needed (for the first deployment, build it).
4. Wait for the build, database initialization, and service startup to finish.

The equivalent Compose operations depend on the selected mode. For example, the single-Node + separate-Janitor mode uses the `node` profile:

```bash
sudo env SEED_DB=true START_MODE=node \
  docker compose --profile node up -d --build
```

The PM2 mode does not enable the separate `janitor` profile:

```bash
sudo env SEED_DB=true START_MODE=pm2 \
  docker compose up -d --build
```

Use the repository's interactive wrapper where possible because it keeps the project-specific choices aligned with its scripts.

### 3.6 Important database-seeding behavior

The first Docker attempt encountered:

```text
error: database "Shortly" does not exist
```

The cause was that the database-seed prompt had been answered with its default **No**. The application and Janitor then tried to connect before the `Shortly` database existed. Re-running the setup and explicitly choosing **Yes** created the database and tables; the logs then confirmed successful PostgreSQL and Redis connections.

The seed operation is destructive. The observed seed logs showed it:

- Creates the `Shortly` database if it does not exist.
- Drops and recreates the application tables and related enum objects.
- Recreates triggers.
- Inserts the initial ultra-code records (the observed run added 1,190 records).
- Flushes Redis.
- Removes a generated `codes.txt` file as part of the seed process.

**Do not set `SEED_DB=true` for routine restarts or ordinary container recreation.** Use it only for first-time initialization or when you intentionally want to reset/reseed the application data.

### 3.7 Verify Docker deployment

Check service state:

```bash
sudo docker compose ps
```

For the Node + separate-Janitor mode:

```bash
sudo docker compose --profile node ps
```

Follow application and Janitor logs:

```bash
sudo docker compose logs -f app janitor
```

Check the server from inside EC2:

```bash
curl -v --max-time 5 http://127.0.0.1:2080
```

Check the listening socket:

```bash
sudo ss -lntp | grep ':2080'
```

The deployment is healthy when the application reports port `2080`, PostgreSQL and Redis connections succeed, and the browser can reach `http://<EC2-PUBLIC-DNS>:2080`.

### 3.8 Restart policies

During troubleshooting, inspection of the previously created containers showed that some containers had no restart policy and the Janitor had `on-failure`. The Compose configuration was subsequently updated and checked so the services use:

```yaml
restart: unless-stopped
```

After changing a Compose restart policy, recreate the containers so the new policy is applied:

```bash
sudo docker compose --profile node up -d --force-recreate
```

Omit `--profile node` when using the PM2 mode. Do not set `SEED_DB=true` on this routine recreation command.

Inspect the configured policies with:

```bash
sudo docker compose config | grep -n -A2 'restart:'
```

## 4. Docker inspection and cleanup

### 4.1 Understand what consumes Docker storage

Docker stores several different kinds of resources:

| Resource    | What it contains                                              | Typical storage behavior                                                       |
| ----------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Containers  | Running/stopped container instances                           | Usually small unless data is written inside the container layer.               |
| Images      | Application and dependency layers                             | Often large; the Shortly application image was a significant part of disk use. |
| Volumes     | Persistent data such as PostgreSQL files and application logs | Must be preserved when data is needed.                                         |
| Build cache | Cached intermediate image-build layers                        | Can be large and can speed up subsequent builds.                               |

Useful inspection commands:

```bash
sudo docker ps -a
sudo docker images -a
sudo docker volume ls
sudo docker system df
sudo docker system df -v
```

The Compose file uses a named volume for PostgreSQL data and a volume for application logs. These exist so data/logs are not lost every time a container is recreated.

### 4.2 Stop the project but preserve its data

To stop and remove the project's containers and Compose network without deleting named volumes:

```bash
sudo docker compose --profile node down
```

This does not remove the database volume. Omit the `node` profile if the deployment was run in PM2 mode.

### 4.3 Remove project containers, images, and volumes (destructive)

The cleanup walkthrough used the equivalent of:

```bash
sudo docker compose --profile node down --rmi all --volumes
```

This stops and removes the project containers, removes the images used by the project, and deletes the Compose-managed volumes. **The PostgreSQL data and application logs stored in those volumes will be lost.** Use this only when a full reset is intentional.

If running in PM2 mode, omit `--profile node`:

```bash
sudo docker compose down --rmi all --volumes
```

### 4.4 Remove unused Docker resources globally

After the project has been removed, the walkthrough used:

```bash
sudo docker system prune -a
```

This is a host-wide cleanup, not a project-only command. It removes unused containers, networks, images not referenced by containers, and build cache. It can remove resources belonging to other projects on the same EC2 instance. Review the confirmation prompt and use it only when that is acceptable.

To remove only unused build cache, use:

```bash
sudo docker builder prune -a
```

This targets build cache rather than removing all unused Docker resources. Do not append `--volumes` casually; volume cleanup can destroy persistent data.

### 4.5 Confirm cleanup

```bash
sudo docker ps -a
sudo docker images -a
sudo docker volume ls
sudo docker system df
```

A project-specific cleanup should be followed by checking the volume list and disk usage. Remember that `docker system prune -a` affects the entire Docker host.

## 5. Native Ubuntu setup

Native deployment runs PostgreSQL, Redis, Node.js, and PM2 directly on Ubuntu rather than inside containers.

### 5.1 Install Node.js using NVM

The walkthrough uses NVM so the Node.js version can be selected independently of the Ubuntu package repository. The lecture installed Node.js 24. The Docker image used Node.js 22, so verify the repository's expected runtime and align the major version where practical.

After installing NVM using its official installation instructions, reload the shell and install the chosen supported LTS version. For example:

```bash
nvm install 24
nvm use 24
node --version
npm --version
```

Avoid assuming that `sudo apt install nodejs` provides the same major version as NVM. Check the package candidate with `apt-cache policy nodejs` before using the distro package.

### 5.2 Install Yarn

The walkthrough uses Corepack to enable Yarn. The repository uses Yarn workspaces and includes a `yarn.lock` file, so retain the Yarn generation expected by the project rather than switching package managers during deployment.

```bash
corepack enable
corepack prepare yarn@1.22.22 --activate
yarn --version
```

If the repository specifies a different Yarn version, follow its `packageManager` field or project instructions.

### 5.3 Install PostgreSQL

Install PostgreSQL using the official PostgreSQL Ubuntu repository instructions when the Ubuntu package candidate is not the version required by the project. The native deployment work used PostgreSQL 18.x; the Docker Compose service used PostgreSQL 16 Alpine, so the two modes do not currently use the same major version.

Start and verify the service:

```bash
sudo systemctl enable --now postgresql
sudo systemctl status postgresql --no-pager
```

Set a password for the PostgreSQL role used by the application. The walkthrough modified the built-in `postgres` role for the lab. In production, prefer a dedicated application role with only the permissions it needs.

```bash
sudo -u postgres psql
```

Inside `psql`:

```sql
ALTER USER postgres WITH PASSWORD '<strong-password>';
\q
```

Check whether the application database exists:

```bash
sudo -u postgres psql -c '\l'
```

Create it only if it does not already exist:

```bash
sudo -u postgres createdb Shortly
```

For a restricted production role, create a dedicated role and make it the database owner instead of using the PostgreSQL superuser. Keep the chosen username and password consistent with `packages/server/.env`.

### 5.4 Install Redis

Install Redis using the official Redis Ubuntu instructions and check the system service:

```bash
sudo systemctl enable --now redis-server
sudo systemctl status redis-server --no-pager
redis-cli ping
```

The expected health response from `redis-cli ping` is `PONG`.

### 5.5 Install PM2

Install PM2 globally using npm:

```bash
npm install -g pm2
pm2 --version
```

PM2 runs and supervises the native production application processes. The project walkthrough uses PM2 to run the server in cluster mode and to manage the Janitor process.

## 6. Native environment configuration

Edit:

```bash
nano packages/server/.env
```

Use host-local service addresses for native deployment:

```dotenv
PORT=2080
COOKIE_KEY=<random-secret-at-least-32-characters>

DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=<the-password-configured-in-PostgreSQL>
DB_DATABASE=Shortly

REDIS=true
REDIS_URL=redis://127.0.0.1:6379
```

These are the connection settings discussed for the native EC2 lab. If you create a dedicated PostgreSQL application role, replace `DB_USER` and `DB_PASSWORD` accordingly. Set `REDIS=false` only when intentionally testing the direct-to-PostgreSQL view-writing path.

For native mode, `DB_HOST=127.0.0.1` and `REDIS_URL=redis://127.0.0.1:6379` are correct because the application and data services are on the same host. Do not copy the Docker hostnames `postgres` and `redis` into the native `.env` file.

## 7. Native production deployment

### 7.1 Install dependencies, build, and seed

From the repository root:

```bash
yarn setup
```

The project walkthrough describes this script as performing the following sequence:

1. Install dependencies (`yarn install`).
2. Build the workspace packages (`yarn build`).
3. Build the reusable/common packages, React frontend, Sass styles, and TypeScript server as defined by the package scripts.
4. Run the server database seed script (`yarn seed` from `packages/server`).

**Important:** `yarn setup` is not just a build command. The seed phase drops/recreates application tables, inserts initial records, and flushes Redis. Run it for initial setup or an intentional reset, not for every release or restart.

The setup command does **not** start the application. Start it separately after the setup has completed:

```bash
yarn start
```

The walkthrough states that `yarn start` launches the production processes through PM2.

### 7.2 Verify PM2 and application logs

PM2 can start successfully while the application itself still reports runtime errors. Check the processes and logs:

```bash
pm2 status
pm2 logs
```

Look for the server listening on port `2080` and successful PostgreSQL and Redis connection messages. The walkthrough showed two server workers and one Janitor process on its two-core example instance. Check the repository's PM2 ecosystem configuration for the actual process count and names.

For production reboot persistence, use PM2's startup integration for the current user and save the process list after confirming that the expected processes are running:

```bash
pm2 startup
pm2 save
```

Follow the additional command printed by `pm2 startup`; it is specific to the host environment.

### 7.3 Redis Streams and Janitor verification

With Redis enabled:

- The server appends view events to the Redis stream during short-link redirects.
- The Janitor reads the events through its consumer group.
- The Janitor inserts view records into PostgreSQL in batches.
- The Janitor acknowledges processed messages.
- The walkthrough describes a stream maximum length of approximately 100,000 entries.

Use Redis Insight and pgAdmin/DataGrip to inspect the stream and database if needed. Connect through an SSH tunnel instead of opening Redis/PostgreSQL ports to the public internet.

## 8. Native development

The project introduction confirms that native development is another supported setup mode and that it uses the same general toolchain: Node.js, Yarn, PostgreSQL, and optionally Redis. The supplied walkthroughs do not document a definitive root-level development command, so do not assume that a command such as `yarn dev` exists at the repository root.

For native development:

1. Install the same host dependencies described in [Section 5](#5-native-ubuntu-setup).
2. Configure `packages/server/.env` with host-local PostgreSQL and Redis URLs.
3. Install the repository's dependencies with the Yarn version expected by the repository.
4. Inspect the available scripts before starting individual packages:

   ```bash
   yarn run
   cat package.json
   cat packages/server/package.json
   cat packages/web/package.json
   ```

5. Run the package-specific development scripts documented by the current repository.

Use the production build and PM2 sequence in [Section 7](#7-native-production-deployment) for production, rather than leaving development/watch processes running as the production service.

## 9. Native build memory limit on small EC2 instances

### 9.1 Observed failure

On the approximately 2 GiB EC2 instance, `yarn setup` failed while compiling TypeScript:

```text
$ tsc
Killed
error Command failed with exit code 137.
```

The kernel log confirmed an out-of-memory kill. This was a system memory-pressure issue, not evidence of a TypeScript source error. The instance had approximately 1.8 GiB visible RAM and no swap configured.

### 9.2 Reduce background memory use

VS Code Remote-SSH processes were using a substantial amount of RAM. Removing `~/.vscode-server` while the remote VS Code connection was still open did not stop the already-running processes and could allow VS Code to recreate the directory.

To release that memory:

1. Save work and close all VS Code windows connected to the EC2 host (`Remote-SSH: Close Remote Connection`).
2. Open a separate PowerShell/terminal SSH session, not a terminal inside the still-connected VS Code remote window.
3. Stop the remote VS Code processes and remove the server installation:

   ```bash
   pkill -u ubuntu -f '/.vscode-server/'
   rm -rf ~/.vscode-server
   free -h
   ```

In the recorded session, used RAM fell from roughly 1.6 GiB to 712 MiB, and available memory increased to about 1.1 GiB. These values depend on what else is running on the instance.

Also stop unused Docker containers/services while performing a native build if they are not needed:

```bash
sudo docker ps
sudo docker compose ps
```

Stop the relevant stack with `docker compose down` only after confirming that switching away from Docker is intended. This stops its containers but preserves volumes unless `--volumes` is specified.

### 9.3 Check swap and disk before adding it

The instance had no swap. Check available disk space before creating a swap file:

```bash
free -h
swapon --show
df -h /
```

If the root filesystem has enough free space and a swap file is appropriate for this lab, a 2 GiB swap file can provide a safety buffer:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show
free -h
```

To enable it after reboot:

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Swap is slower than RAM and does not replace a larger instance. For repeated builds or production workloads, upgrading the instance memory is the more durable solution. Do not create the swap file if there is insufficient disk space.

## 10. Troubleshooting checklist

### Database does not exist

**Symptom:** `error: database "Shortly" does not exist`.

**Cause observed:** Docker setup was started without accepting the initial seed prompt.

**Resolution:** Run the setup again and explicitly choose the seed option, understanding that it resets the application tables and flushes Redis. For native deployment, verify the database exists before running the application or its seed script.

### Server is not reachable from a browser

Check these in order:

```bash
sudo ss -lntp | grep ':2080'
curl -v --max-time 5 http://127.0.0.1:2080
```

Then confirm:

- The app is running (`docker compose ps` / `pm2 status`).
- The server listens on an externally reachable interface (`0.0.0.0:2080` or the appropriate container port mapping), not only loopback.
- EC2 Security Group allows inbound TCP `2080` from the intended client.
- The browser URL uses `http://` unless TLS has been configured.

### Docker command permission denied

Use `sudo` or add the trusted Ubuntu user to the `docker` group, then start a new login session so the group change takes effect.

### Janitor repeatedly exits

Check Janitor logs and confirm that the `Shortly` database exists and that PostgreSQL/Redis health checks pass. The observed first-run failure was caused by the missing database while seeding had been skipped. Confirm that only one Janitor runtime is active for the selected mode (Compose separate service or PM2-managed process).

### Docker containers do not restart after reboot

Verify `restart: unless-stopped` in the Compose configuration and recreate containers after changing it. Check the Docker service itself with:

```bash
sudo systemctl status docker --no-pager
sudo docker compose ps
```

### Native dependencies are not running

```bash
sudo systemctl status postgresql --no-pager
sudo systemctl status redis-server --no-pager
redis-cli ping
```

### App works locally but not from the internet

A successful `curl http://127.0.0.1:2080` proves the local service responds; it does not prove that the EC2 Security Group or public network path is open. Check inbound TCP `2080`, the listen address, and the public DNS. Do not expose database ports to solve an application-port problem.

## 11. SSH tunnels for database and Redis tools

The deployment walkthrough demonstrates using SSH tunnels from local GUI clients such as Redis Insight and pgAdmin. With an SSH alias named `sky`, run this on the local workstation:

```bash
ssh -L 5432:127.0.0.1:5432 \
    -L 6379:127.0.0.1:6379 \
    sky
```

Then configure the local GUI clients to connect to `127.0.0.1:5432` (PostgreSQL) or `127.0.0.1:6379` (Redis). The SSH connection forwards traffic to the host-local services on EC2. Keep the EC2 Security Group closed to public database/Redis traffic.

## 12. Operational command reference

| Task                            | Command                                                       |
| ------------------------------- | ------------------------------------------------------------- |
| Docker services                 | `sudo docker compose ps`                                      |
| Docker logs                     | `sudo docker compose logs -f app janitor`                     |
| Docker resource usage           | `sudo docker system df -v`                                    |
| Stop Docker stack, keep volumes | `sudo docker compose --profile node down`                     |
| Full project Docker cleanup     | `sudo docker compose --profile node down --rmi all --volumes` |
| Global unused Docker cleanup    | `sudo docker system prune -a`                                 |
| Native processes                | `pm2 status`                                                  |
| Native logs                     | `pm2 logs`                                                    |
| PostgreSQL service              | `sudo systemctl status postgresql --no-pager`                 |
| Redis service                   | `sudo systemctl status redis-server --no-pager`               |
| Redis health                    | `redis-cli ping`                                              |
| App listening socket            | `sudo ss -lntp` (filter for `:2080`)                          |
| App local request               | `curl -v --max-time 5 http://127.0.0.1:2080`                  |
| RAM and swap                    | `free -h && swapon --show`                                    |
| Root disk                       | `df -h /`                                                     |
