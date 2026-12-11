# Environment variables

Each stack reads its own env file. Docker Compose also lets a variable in your shell override the same variable in the file. See [Troubleshooting](Troubleshooting).

| Env file | Stack | Example file in the repository |
|---|---|---|
| `.env` | Release install from the published images | `env.example` on each release (the same file as `.env.prod.example`) |
| `.env.prod` | Prod stack, `docker-compose.prod.yml` | `.env.prod.example` |
| `.env.dev` | Dev stack, `dev` profile of `docker-compose.yml` | `.env.dev.example` |
| `.env.qa` | QA stack, `qa` profile of `docker-compose.yml` | `.env.qa.example` |

## Release and prod env file

Used as `.env` for the release install, and as `.env.prod` for `docker-compose.prod.yml`. `DB_PASSWORD` and `JOBS_DB_PASSWORD` are required. The stack does not start without them. See [Installation](Installation).

| Variable | Meaning | Default |
|---|---|---|
| `DB_NAME` | Name of the collection database. | `bgci` |
| `DB_USER` | User of the collection database. | `bgci` |
| `DB_PASSWORD` | Password of the collection database. Required. | none, the stack does not start without it |
| `JOBS_DB_NAME` | Name of the jobs database. | `bgci_jobs` |
| `JOBS_DB_USER` | User of the jobs database. | `bgci_jobs` |
| `JOBS_DB_PASSWORD` | Password of the jobs database. Required. | none, the stack does not start without it |
| `BGG_BEARER_TOKEN` | BGG API bearer token. Without it, BGG search is disabled. See [BGG setup](BGG-setup). | empty |
| `BGG_USERNAME` | BGG username for collection sync. | empty |
| `BGG_PASSWORD` | BGG password. The jobs service signs in to BGG with it to add and remove games in your BGG collection. | empty |
| `BGG_SYNC_SCHEDULE` | Cron schedule of the daily collection sync, in UTC. | `0 4 * * *` |
| `BGG_REFRESH_SCHEDULE` | Cron schedule of the daily refresh of stored BGG games, in UTC. | `30 4 * * *` |
| `BGCI_WEB_PORT` | Host port of the web UI. Change it if 15000 is in use. | `15000` |
| `BGCI_JOBS_DASHBOARD_PORT` | Host port of the jobs dashboard. It listens on 127.0.0.1 only. | `15003` |
| `BGCI_DBGATE_PORT` | Host port of DbGate, the web database client. It listens on 127.0.0.1 only. | `15004` |
| `BGG_TEST_USERNAME` | Username of the test account. It must be listed in `test-data/bgg-live-test-accounts.json` and must not be your own account. The live test uses it. | empty |
| `BGG_TEST_PASSWORD` | Password of the test account. | empty |
| `BGG_TEST_BEARER_TOKEN` | Bearer token of the test account. It may hold the same value as `BGG_BEARER_TOKEN`. | empty |
| `BGG_LIVE_TEST_SCHEDULE` | Cron schedule of the nightly live test, in UTC. | `0 3 * * *` |

## Dev env file

Copy `.env.dev.example` to `.env.dev`. The BGG values are needed for the API and the jobs service. Use a test account. See [Development](Development). Port 15201 (the API) is reserved and not published.

| Variable | Meaning | Default |
|---|---|---|
| `COMPOSE_PROJECT_NAME` | Docker groups the containers of the stack under this name. | `bgci-dev` |
| `DEV_WEB_PORT` | Host port of the web UI. | `15200` |
| `DEV_DB_PORT` | Host port of the collection database. It listens on 127.0.0.1 only. | `15202` |
| `DEV_JOBS_DASHBOARD_PORT` | Host port of the jobs dashboard. It listens on 127.0.0.1 only. | `15203` |
| `DEV_DBGATE_PORT` | Host port of DbGate. It listens on 127.0.0.1 only. | `15204` |
| `DB_NAME` | Name of the collection database. | `bgci` |
| `DB_USER` | User of the collection database. | `bgci` |
| `DB_PASSWORD` | Password of the collection database. | `bgci` |
| `JOBS_DB_NAME` | Name of the jobs database. | `bgci_jobs` |
| `JOBS_DB_USER` | User of the jobs database. | `bgci_jobs` |
| `JOBS_DB_PASSWORD` | Password of the jobs database. | `bgci_jobs` |
| `BGG_USERNAME` | BGG username. Use a test account. | placeholder `your-bgg-username` in the example file |
| `BGG_PASSWORD` | BGG password. Only the jobs service reads it. | placeholder `your-bgg-password` in the example file |
| `BGG_BEARER_TOKEN` | BGG API bearer token. | placeholder `your-token-here` in the example file |
| `BGG_TEST_USERNAME` | Username of the test account for the live test. It must be in `test-data/bgg-live-test-accounts.json` and must differ from `BGG_USERNAME`. | empty |
| `BGG_TEST_PASSWORD` | Password of the test account. | empty |
| `BGG_TEST_BEARER_TOKEN` | Bearer token of the test account. | empty |

The dev stack also reads `BGG_LIVE_TEST_SCHEDULE` (default `0 3 * * *`). The example file does not list it.

## QA env file

Copy `.env.qa.example` to `.env.qa`. Every value has a default, so the file is optional. Each parallel worktree needs its own port values so the stacks do not collide. Ports 15101 (the API) and 15102 (the database) are reserved and not published. See [Testing](Testing).

| Variable | Meaning | Default |
|---|---|---|
| `COMPOSE_PROJECT_NAME` | Docker groups the containers of the stack under this name. | `bgci-qa` |
| `QA_WEB_PORT` | Host port of the web UI. | `15100` |
| `QA_MOCK_PORT` | Host port of mock BGG. | `15103` |
| `QA_JOBS_DASHBOARD_PORT` | Host port of the jobs dashboard. It listens on 127.0.0.1 only. | `15104` |
| `QA_DBGATE_PORT` | Host port of DbGate. It listens on 127.0.0.1 only. | `15105` |
| `DB_NAME` | Name of the collection database. | `bgci` |
| `DB_USER` | User of the collection database. | `bgci` |
| `DB_PASSWORD` | Password of the collection database. | `bgci` |
| `JOBS_DB_NAME` | Name of the jobs database. | `bgci_jobs` |
| `JOBS_DB_USER` | User of the jobs database. | `bgci_jobs` |
| `JOBS_DB_PASSWORD` | Password of the jobs database. | `bgci_jobs` |

The Bruno collection has its own env file, `bruno/.env`. See [Development](Development).

## Configuration keys

The API and the jobs service read these keys. In Docker, the compose files set them from the variables above. A key marked "QA stack only" is set only by the `qa` profile. The "Read by" column names the service that reads each key.

| Key | Meaning | Default | Read by |
|---|---|---|---|
| `Database:Host` | Host name of the PostgreSQL server of the collection database. | `bgci-db` in Docker | API, jobs service |
| `Database:Port` | Port of that server. | `5432` | API, jobs service |
| `Database:Name` | Collection database name. | `bgci` | API, jobs service |
| `Database:User` | Collection database user. | `bgci` | API, jobs service |
| `Database:Password` | Collection database password. | none, set `DB_PASSWORD` | API, jobs service |
| `JobsDatabase:Host` | Host name of the PostgreSQL server that holds the jobs database. | `bgci-jobs-db` in Docker | API, jobs service |
| `JobsDatabase:Port` | Port of the jobs database server. | `5432` | API, jobs service |
| `JobsDatabase:Name` | Jobs database name. | `bgci_jobs` | API, jobs service |
| `JobsDatabase:User` | Jobs database user. | `bgci_jobs` | API, jobs service |
| `JobsDatabase:Password` | Jobs database password. | none, set `JOBS_DB_PASSWORD` | API, jobs service |
| `Jobs:HangfireSchemaWaitSeconds` | How long the API waits at start for the jobs service to install the Hangfire schema. The API logs a warning and starts when the time ends. | `60` | API |
| `Jobs:QueuePollIntervalSeconds` | How often Hangfire polls the job queue, in seconds. QA stack only. | Hangfire default | API, jobs service |
| `Jobs:SchedulePollingIntervalSeconds` | How often the jobs service polls for scheduled jobs, in seconds. QA stack only. | Hangfire default | jobs service |
| `Jobs:WaitForEarlierRequestSeconds` | How long a BGG job waits after the earlier BGG request, in seconds. QA stack only. | `15` | jobs service |
| `Jobs:RetryDelaysSeconds` | Delay in seconds before each retry of a failed BGG job (an array: `Jobs__RetryDelaysSeconds__0`, `Jobs__RetryDelaysSeconds__1`). A BGG job makes at most 3 attempts. The QA stack sets both delays to 0. | Hangfire default delays | jobs service |
| `Jobs:QaResetEnabled` | Turns on the endpoint that resets the jobs database between tests. QA stack only. | off | jobs service |
| `Bgg:BearerToken` | BGG API bearer token. Without it, BGG search is disabled. Needs approval at [boardgamegeek.com/applications](https://boardgamegeek.com/applications). | empty | API, jobs service |
| `Bgg:Username` | BGG username for collection sync. | empty | API, jobs service |
| `Bgg:Password` | BGG password. The jobs service signs in with it to add and remove games in your BGG collection. Without it, those writes fail. | empty | jobs service |
| `Sync:Schedule` | Cron schedule of the collection sync, in UTC. | `0 4 * * *` | jobs service |
| `Refresh:Schedule` | Cron schedule of the refresh, in UTC. | `30 4 * * *` | jobs service |
| `Bgg:BaseUrl` | Base address of BGG. The QA stack points it at mock BGG. The prod and dev stacks leave it unset. | `https://boardgamegeek.com/` | API, jobs service |
| `BggTestAccount:Username` | Username of the test account. | empty | jobs service |
| `BggTestAccount:Password` | Password of the test account. | empty | jobs service |
| `BggTestAccount:BearerToken` | Bearer token of the test account. | empty | jobs service |
| `LiveTest:Enabled` | Turns the nightly live BGG write test on. The prod and dev stacks set it to `true`. The QA stack leaves it off. | off | jobs service |
| `LiveTest:Schedule` | Cron schedule of the live test, in UTC. | `0 3 * * *` | jobs service |

## Nested keys in Docker

In Docker, set a nested key as an environment variable. Write the double underscore `__` in place of each colon. This is the ASP.NET Core convention for nested configuration keys in environment variables.

```yaml
environment:
  - Database__Host=bgci-db
  - Database__Port=5432
  - Database__Name=bgci
  - Database__User=bgci
  - Database__Password=${DB_PASSWORD}
```

## Web UI settings

The web UI reads optional settings from the file `/config.js`. These are not environment variables. The published images hold no `config.js`, so every setting has its default.

| Setting | Meaning | Default |
|---|---|---|
| `window.JOBS_DASHBOARD_URL` | Address of the jobs dashboard in the links of the web UI. | `http://localhost:15003` |

To set a value in Docker, see [Jobs dashboard link](Installation#jobs-dashboard-link). For local development, see [Development](Development).

## Example settings files

`appsettings.json` (production and Docker):

```json
{
  "Database": {
    "Host": "bgci-db",
    "Port": 5432,
    "Name": "bgci",
    "User": "bgci"
  }
}
```

`appsettings.Development.json` (local development). This file is not in the repository. Create it yourself. The example shows only the `Database` section. The API also needs the `JobsDatabase` keys in the same file (see [Development](Development)):

```json
{
  "Database": {
    "Host": "localhost",
    "Port": 15202,
    "Name": "bgci",
    "User": "bgci",
    "Password": "bgci"
  }
}
```
