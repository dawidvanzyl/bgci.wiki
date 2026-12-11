# Development

## Prerequisites

To run Box Dragon from source without Docker, you need:

- The [.NET 10 SDK](https://dotnet.microsoft.com/download).
- [Node.js 20+](https://nodejs.org/). The Vite frontend dev server needs it.
- [Docker Desktop](https://www.docker.com/products/docker-desktop/). `dotnet test` needs it running, because the database tests start PostgreSQL through Testcontainers.

## Dev stack

The `dev` profile of the root `docker-compose.yml` builds the database, the API (which serves the web UI), the jobs service and the jobs database from source. It runs them against the real BoardGameGeek. Use a test BGG account.

```bash
cp .env.dev.example .env.dev
# fill in BGG_USERNAME, BGG_PASSWORD and BGG_BEARER_TOKEN in .env.dev
docker compose --env-file .env.dev --profile dev up --build -d
```

- Open `http://localhost:15200` (`DEV_WEB_PORT` changes the port).
- The jobs dashboard is at `http://localhost:15203` (`DEV_JOBS_DASHBOARD_PORT` changes the port). It listens on 127.0.0.1 only.
- The links to the jobs dashboard in the web UI point at port 15003, not at the dev port. To change them, set `window.JOBS_DASHBOARD_URL` as in [Jobs dashboard link](Installation#jobs-dashboard-link), with the service `bgci-dev-api`. A local `frontend/public/config.js` is not copied into the image.
- DbGate is at `http://localhost:15204` (`DEV_DBGATE_PORT` changes the port). It listens on 127.0.0.1 only.
- To run only the database, for running the API from source, name the service: `docker compose --env-file .env.dev --profile dev up -d bgci-dev-db`. It listens on host port `DEV_DB_PORT` (default 15202), on the loopback address 127.0.0.1 only, so other machines on your network cannot reach it.
- The data stays in the `bgci-dev-data` volume until you run `docker compose --env-file .env.dev --profile dev down -v`.
- The dev stack is separate from the QA stack, so both can run at the same time.
- Docker Compose gives variables set in your shell priority over `--env-file`. See [Troubleshooting](Troubleshooting).

[Environment variables](Environment-variables) lists the values of `.env.dev`.

## Run without Docker

### API

```bash
cd src/Api
dotnet run
```

The API starts on `http://localhost:5074` by default. Start the dev database first (see "Dev stack" above; start only `bgci-dev-db`). Keep your settings in your local `src/Api/appsettings.Development.json`. That file is git-ignored, so each developer keeps their own copy. Point the API at the collection database in the `Database` section with `Database:Host=localhost`, `Database:Port=15202` (`DEV_DB_PORT`), `Database:Name=bgci`, `Database:User=bgci` and `Database:Password=bgci`, the values in `.env.dev.example`. The API also needs the jobs database. Set `JobsDatabase:Host`, `JobsDatabase:Port`, `JobsDatabase:Name`, `JobsDatabase:User` and `JobsDatabase:Password` in the same file (the `JOBS_DB_*` values in `.env.dev.example`).

The API queues BGG collection writes and does not send them. The jobs service sends them, and it reads `Bgg:Username`, `Bgg:Password` and `Bgg:BearerToken`. The API reads `Bgg:Username` and `Bgg:BearerToken` for search and to offer the sync. The jobs service runs the sync and the refresh. See [Environment variables](Environment-variables) for the configuration keys.

### Frontend

The frontend is built with [Vite](https://vite.dev/). Run the Vite dev server beside the API. It proxies all `/api` requests to the .NET backend, so you need no other configuration.

```bash
cd frontend
npm install   # first time only
npm run dev
```

The app is available at `http://localhost:5173`.

You need no `config.js` for local development. The built-in proxy of the Vite dev server handles API routing. To change a default, create `frontend/public/config.js` (git-ignored). `frontend/public/config.js.example` lists the values: `window.API_OVERRIDE` sets the address of the API, and `window.JOBS_DASHBOARD_URL` sets the address of the jobs dashboard.

## DbGate in each stack

DbGate is a web database client. Each stack runs its own DbGate. It listens on 127.0.0.1 only and has no login, so only this machine can open it. It opens with the collection database and the jobs database of that stack already connected.

| Stack | Port | Setting |
|---|---|---|
| Prod | 15004 | `BGCI_DBGATE_PORT` |
| QA | 15105 | `QA_DBGATE_PORT` |
| Dev | 15204 | `DEV_DBGATE_PORT` |

## Bruno collection

The folder `bruno/` of the repository is a [Bruno](https://www.usebruno.com/) collection. It documents three APIs. Each top-level folder is one API and works with one environment.

| Folder | API | Environment to pick |
|---|---|---|
| `BGG XML API2` | The public XML API2 of BoardGameGeek. Read only. | `BGG XML API2` |
| `BGG website calls (not a public API)` | The calls the BoardGameGeek website makes to add a game to a collection and to remove one. | `BGG website calls (test account)` |
| `Project API` | The HTTP API of Box Dragon. | `Project API dev`, `Project API QA` or `Project API prod` |

### Set up the collection

1. Copy `bruno/.env.example` to `bruno/.env`.
2. Fill in the values you need. Git ignores `bruno/.env`.
3. In Bruno, open the `bruno` folder as a collection. Pick the environment for the folder you use.

Nothing in the collection holds a secret. Every secret and every per-person value is a reference to a variable of `bruno/.env`. The file has seven variables:

| Variable | Meaning |
|---|---|
| `BGG_BEARER_TOKEN` | Token for the BGG XML API2. The stacks use the same name. |
| `BGG_USERNAME` | BGG username of the collection owner. The XML API2 requests use it. |
| `BGG_OWNER_COOKIE` | Value of the Cookie header of a signed-in BGG browser session. Only the owner needs it, for `showprivate`. |
| `BGG_TEST_USERNAME` | Username of the test account. The website calls use it. |
| `BGG_TEST_PASSWORD` | Password of the test account. The website calls use it. |
| `BGG_TEST_USER_ID` | Numeric BGG user id of the test account. The website call that looks up a collection item uses it. |
| `BGG_COLLECTION_ITEM_ID` | Id of one item of the owner collection. The `collid` parameter of the collection request uses it. |

### Rules for the website calls

- The website calls change the real collection of the signed-in account.
- Use them only with the environment `BGG website calls (test account)`. It signs in as the test account. Never use the owner account.
- Run them in this order: login, add, lookup, remove.
- After the remove, clear the cookies for `boardgamegeek.com` in Bruno. The Bruno cookie jar keeps the session cookies of the test account and sends them to every call to that host, the XML API2 calls included.

### Rules for the XML API2 calls

- The root is `https://boardgamegeek.com/xmlapi2/`. Never use the `www` host. It can break request authorization.
- Wait at least 5 seconds between requests. Faster calls give HTTP 500 or 503.
- Follow the XML API terms of use of BGG.

The [BGG XML API2 findings](https://github.com/dawidvanzyl/bgci/blob/master/docs/bgg-xml-api2-findings.md) document what BGG supports and what it does not.

### Project API

The `Project API` environments point at the dev stack (`http://localhost:15200`), the QA stack (`http://localhost:15100`) and the prod stack (`http://localhost:15000`). The QA stack calls mock BGG and keeps its data in memory. On the dev stack and the prod stack, a request that changes data changes the real collection. The API has no authentication.
