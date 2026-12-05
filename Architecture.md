# Architecture

## Bounded contexts

The backend follows **Domain-Driven Design** with two bounded contexts:

```
┌─────────────────────────────┐   ┌──────────────────────────────┐
│     GameCollection BC       │   │      BggIntegration BC       │
│                             │   │                              │
│  Domain / Application /     │   │  Domain / Application /      │
│  Infrastructure             │   │  Infrastructure              │
│                             │   │                              │
│  Owns the collection of     │   │  Owns communication with BGG │
│  games and all mutations    │   │  (XML API2 reads, web writes)│
└─────────────────────────────┘   └──────────────────────────────┘
                    ▲                            │
                    │     Anti-Corruption Layer  │
                    └────────────────────────────┘
                         BGG → GameCollection
                         translation happens here
```

## Services

- **API.** An ASP.NET Core Web API. It also serves the built web UI. It reads from BGG for search. It queues the BGG collection writes and the manual sync, and does not run them.
- **Jobs service.** A second .NET host. It runs Hangfire, runs the BGG collection writes, the collection sync and the refresh, and serves the jobs dashboard. The jobs service reads `Bgg:Username`, `Bgg:Password` and `Bgg:BearerToken`. The API reads `Bgg:Username` and `Bgg:BearerToken`.

## Databases

- **Collection database.** PostgreSQL. It holds your games.
- **Jobs database.** A second PostgreSQL database. The jobs service keeps its jobs there, separate from the collection database.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla JS ES modules, HTML, CSS, bundled by Vite |
| API | ASP.NET Core Web API (.NET 10) |
| CQRS | MediatR |
| Database | PostgreSQL via Dapper (stored functions) |
| Background jobs | Hangfire, with PostgreSQL storage, in the jobs service |
| Web UI hosting | ASP.NET Core static files (the API serves the built frontend) |
| Container | Docker / Docker Compose |

## BGG integration

Box Dragon fetches game data from the [BoardGameGeek XML API2](https://boardgamegeek.com/wiki/page/BGG_XML_API2). This is the official BGG API. No HTML scraping is involved. BGG is the source of truth for your owned game collection. The repository holds these references:

- [BGG XML API2 reference](https://github.com/dawidvanzyl/bgci/blob/master/docs/bgg-xml-api2-reference.md)
- [BGG XML API2 findings](https://github.com/dawidvanzyl/bgci/blob/master/docs/bgg-xml-api2-findings.md)
- [BGG website calls reference](https://github.com/dawidvanzyl/bgci/blob/master/docs/bgg-website-calls-reference.md)

### Availability detection

A dedicated lightweight background service monitors BGG reachability at runtime:

- It probes BGG at once on start, before the API serves the first request.
- It polls every **2 minutes** while BGG is unavailable. This finds a recovery fast.
- It polls every **15 minutes** while BGG is available. This keeps the load low.
- When BGG becomes unavailable, BGG search is disabled, the sync button is disabled, the "View on BGG" badge links are deactivated, and a status banner shows.
- When BGG is restored, all features re-enable without a page refresh. A sync or refresh run that stopped because BGG was unavailable is retried by the jobs service.
- The collection always loads from the local PostgreSQL database, whether BGG is available or not.

### Sync and refresh jobs

The jobs service runs two recurring jobs. Both run on the BGG queue, one BGG job at a time.

- `bgg-sync` compares your collection with your BGG collection. It runs on `Sync:Schedule` (default `0 4 * * *` UTC), and when you click **Sync BGG**. It is scheduled only when `Bgg:Username` is set.
- `bgg-refresh` reads the stored BGG games again, 20 games in each BGG call. It runs on `Refresh:Schedule` (default `30 4 * * *` UTC). A game published in the current year or the two years before is due every 7 days, and an older game every 30 days. It stores a history snapshot when the rating, weight, rating count or rank changes. It is scheduled only when `Bgg:BearerToken` is set.

A run missed while the jobs service was off starts once when the service starts. A run stops when BGG is unavailable and is retried later. Each run writes a record to the `bgg_job_log` table, and the status panel in the web UI reads these records.

### Collection writes

BGG has no public API for writing to a collection. The BGG website writes through its own calls, and the jobs service sends the same calls. The jobs service holds the BGG password (`Bgg:Password`, or `BGG_PASSWORD` in Docker). The API holds no BGG password and never calls BGG to write. The [BGG website calls reference](https://github.com/dawidvanzyl/bgci/blob/master/docs/bgg-website-calls-reference.md) records the calls.

How it works:

- When you add a game from BGG, the API saves it at once with the BGG status `pending` and queues an add job. When you remove a game, the API deletes it at once and queues a remove job. The jobs service runs one job at a time, in order. A failed job retries twice (see the test account rule below). After the third failed attempt the game shows the `Failed` mark, or the remove job stays in the Failed list of the jobs dashboard, where you can requeue it.
- Every finished job writes one record to the `bgg_job_log` table of the jobs database.
- The jobs service signs in with `POST /login/api/v1`, using `Bgg:Username` and `Bgg:Password`. It keeps the session cookies in memory, so a restart needs a new login.
- It adds a game with `POST /api/collectionitem` and removes one with `DELETE /api/collectionitem/{collId}`.
- An add needs `Bgg:BearerToken`. With a blank token, the add fails before any request to BGG.
- After an add, the jobs service finds the `collId` with the BGG XML API and the bearer token. It retries while BGG answers 202.
- If BGG answers 401 or 403, the jobs service signs in again once and repeats the write.
- If BGG answers with a Cloudflare challenge page, the write fails and the error names the step. See [Troubleshooting](Troubleshooting).
- One write has a limit of 60 seconds.
- If a write fails, the local change stays. A failed add shows the `Failed` mark on the game.
- With no username or password, the job fails.
- The jobs service serves two accounts. Your own account is `owner`, and the API always queues its writes for it. The `test` account is only for the live BGG write test. A write request for the test account is refused, before any BGG call, unless its username is in `test-data/bgg-live-test-accounts.json`. See [BGG setup](BGG-setup).
- A job for the test account whose login BGG rejects is not retried, because repeated rejected logins can lock the account. Every other failed job retries twice.
