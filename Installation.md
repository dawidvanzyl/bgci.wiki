# Installation

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/).
- A BGG account. It is optional. You need it only for collection sync and write-back. See [BGG setup](BGG-setup).

You do not need the source code, the .NET SDK or Node.js to run the published images.

## Install from the published images

### Step 1: Download the deployment files

From the [latest GitHub Release](https://github.com/dawidvanzyl/bgci/releases/latest), download these files:

- `docker-compose.yml`
- `env.example` (GitHub hides the leading dot on release files)

Put both files in the same folder.

### Step 2: Configure your environment

```bash
cp env.example .env
```

Open `.env` and fill in your values:

```
DB_PASSWORD=choose-a-password       # required, password of the PostgreSQL database
JOBS_DB_PASSWORD=choose-a-password  # required, password of the jobs database
BGG_BEARER_TOKEN=your-token-here    # required for BGG search
BGG_USERNAME=your-bgg-username      # required for collection sync
BGG_PASSWORD=your-bgg-password      # used by the jobs service for collection write-back
```

`DB_PASSWORD` and `JOBS_DB_PASSWORD` are required. The stack does not start without them. `DB_NAME` and `DB_USER` default to `bgci`. `JOBS_DB_NAME` and `JOBS_DB_USER` default to `bgci_jobs`. The BGG values are optional. See [BGG setup](BGG-setup) for the BGG values.

[Environment variables](Environment-variables) lists every variable of the file.

### Step 3: Start the application

```bash
docker compose up -d
```

### Step 4: Find the port and open the app

The web UI listens on host port 15000. Set `BGCI_WEB_PORT` in `.env` to use another port. To check that the stack is up, run:

```bash
docker compose ps
```

Look for `0.0.0.0:15000->8080/tcp` under `bgci-api`. Then open `http://localhost:15000` in your browser.

### Step 5: Stop the application

```bash
docker compose down
```

## Ports

| Port | Service | Setting | Notes |
|---|---|---|---|
| 15000 | Web UI and API | `BGCI_WEB_PORT` | Open to your network. |
| 15003 | Jobs dashboard | `BGCI_JOBS_DASHBOARD_PORT` | Listens on 127.0.0.1 only. The dashboard has no login, so only this machine can open it. |
| 15004 | DbGate, a web database client | `BGCI_DBGATE_PORT` | Listens on 127.0.0.1 only. DbGate has no login, so only this machine can open it. It opens with the collection database and the jobs database already connected. |

## Run the prod stack from the repository

The repository has the file `docker-compose.prod.yml`. It runs the same stack from the published images, with its own env file. Copy `.env.prod.example` to `.env.prod`. Set `DB_PASSWORD`, `JOBS_DB_PASSWORD` and your BGG credentials. Then run:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
```

To fetch newer `:latest` images, run the pull with the same flags:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod pull
```

Do not run a plain `docker compose pull` in the repository. It reads `docker-compose.yml`, which is the dev and QA stack, and does not pull the prod API and jobs images.

Each release attaches `docker-compose.prod.yml` as `docker-compose.yml` and `.env.prod.example` as `env.example`.

## Data persistence

Box Dragon keeps the game data in PostgreSQL, in a Docker volume named `bgci-pgdata`. The jobs service keeps its jobs in a second PostgreSQL database, in a Docker volume named `bgci-jobs-pgdata`. Your collection persists across container restarts. To wipe all data, run:

```bash
docker compose down -v
```

## Upgrade notes

The steps below use the release files, where the prod compose file is `docker-compose.yml` and the env file is `.env`. If you run the prod stack from the repository, add `-f docker-compose.prod.yml --env-file .env.prod` to every `docker compose` command, and edit `.env.prod` in place of `.env`. See [Run the prod stack from the repository](#run-the-prod-stack-from-the-repository).

### Upgrading from 1.x

Version 2.0.0 stores the collection in PostgreSQL in place of SQLite. This is a breaking change:

- Existing SQLite data is not migrated.
- Games from BoardGameGeek return through sync.
- Games you added manually are not carried over.
- The old `bgci-data` volume is no longer used. Remove it with `docker volume rm bgci-data`.

### Upgrading to 2.1.1

Version 2.1.1 removes the `bgg-writer` container. The API now writes to BGG itself.

1. Keep or set `BGG_PASSWORD` in `.env`. The API now reads it.
2. Replace `docker-compose.yml` with the file from the new release.
3. Run `docker compose pull`. Every image in the compose file uses a `:latest` tag, and `docker compose up -d` does not fetch a newer `:latest` when a local copy exists. Without the pull, the old API image stays and still sends writes to the removed writer, so every BGG write fails.
4. Run `docker compose up -d --remove-orphans`. This removes the old `bgg-writer` container.
5. No data is lost. The `bgci-pgdata` volume is not changed.
6. Optional: run `docker image rm ghcr.io/dawidvanzyl/bgci-writer` to free disk space.

### Upgrading from 2.1.1 to 2.2.0

Version 2.2.0 adds the jobs service and the jobs database. It also removes the `bgci-web` container. The API now serves the web UI on the same port, so `BGCI_WEB_PORT` and the address do not change.

1. Set `JOBS_DB_PASSWORD` in `.env`. Compare `.env` with the new `env.example` for the other new values.
2. Keep `BGG_PASSWORD` in `.env`. The jobs service now reads it, and the API no longer does. A game you add from BoardGameGeek shows as pending until the jobs service adds it to your BGG collection. A game you remove leaves your collection at once, and the jobs service removes it from your BGG collection afterwards.
3. To enable the nightly live test, set `BGG_TEST_USERNAME`, `BGG_TEST_PASSWORD` and `BGG_TEST_BEARER_TOKEN` in `.env`. Without them, each run refuses and makes no BGG call.
4. Replace `docker-compose.yml` with the file from the new release.
5. Run `docker compose pull`. Every image in the compose file uses a `:latest` tag, and `docker compose up -d` does not fetch a newer `:latest` when a local copy exists. Without the pull, the jobs image is fetched, but the other images stay on their old versions. The old API image has no web UI.
6. Run `docker compose up -d --remove-orphans`. This removes the old `bgci-web` container. Without it, the old container keeps host port `BGCI_WEB_PORT`, and the new API cannot use that port.
7. No data is lost. The `bgci-pgdata` volume is not changed. Docker creates a new `bgci-jobs-pgdata` volume for the jobs database.
8. Optional: run `docker image rm ghcr.io/dawidvanzyl/bgci-web` to free disk space.

### Upgrading to 2.3.0

Version 2.3.0 adds DbGate, a web database client, as a new `bgci-dbgate` container.

1. Replace `docker-compose.yml` with the file from the new release.
2. Optional: set `BGCI_DBGATE_PORT` in `.env` to use a port other than 15004. Compare `.env` with the new `env.example`.
3. Run `docker compose pull`. It fetches the DbGate image and the newer `:latest` app images. `docker compose up -d` does not fetch a newer `:latest` when a local copy exists.
4. Run `docker compose up -d`. This starts the new `bgci-dbgate` container.
5. No data is lost. The `bgci-pgdata` and `bgci-jobs-pgdata` volumes are not changed.

### Upgrading to 2.4.0

Version 2.4.0 keeps BoardGameGeek data up to date. The jobs service now runs the collection sync, and a new daily job refreshes the stored games. Each game from BGG shows its rating count and keeps a history of its BGG values. The header shows the status of both jobs.

1. Replace `docker-compose.yml` with the file from the new release.
2. Optional: set `BGG_SYNC_SCHEDULE` (default `0 4 * * *`) and `BGG_REFRESH_SCHEDULE` (default `30 4 * * *`) in `.env`. Both are cron schedules in UTC. Compare `.env` with the new `env.example`.
3. Run `docker compose pull`. Every Box Dragon image in the compose file uses a `:latest` tag, and `docker compose up -d` does not fetch a newer `:latest` when a local copy exists.
4. Run `docker compose up -d`. The database changes apply on start.
5. No data is lost. The `bgci-pgdata` and `bgci-jobs-pgdata` volumes are kept.

What changes after the upgrade:

- The collection sync no longer runs on start, every 6 hours, or when BGG comes back. It runs once a day on `BGG_SYNC_SCHEDULE`, and when you click **Sync BGG**. The setting `Bgg:SyncIntervalHours` is removed.
- The refresh reads your BGG games again from BGG. A game published in the current year or the two years before is due every 7 days. An older game is due every 30 days. On the first run, every BGG game is due.
- The refresh overwrites the stored BGG values of a game, such as rating, weight, play time and description. Games that came from BGG cannot be edited.
- A game that you added before 2.4.0 shows its rating count only after the first refresh. A game whose values the refresh changes then reads `Updated from BGG` with the date.
- The history of a game that you added before 2.4.0 starts at the first refresh that changes its rating, weight, rating count or rank. Earlier values are not filled in.
- The collection sync needs `BGG_USERNAME`. The refresh needs `BGG_BEARER_TOKEN`. Without the value, that job is not scheduled.

To run the first refresh without waiting for the schedule, open the jobs dashboard, go to Recurring Jobs, select `bgg-refresh`, and choose Trigger now.
