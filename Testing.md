# Testing

## Unit tests

- Backend: run `dotnet test` on the whole solution. Docker must run, because the database tests start PostgreSQL through Testcontainers.
- Frontend: run `npm test` in the `frontend/` folder. It runs Vitest.

## QA stack

Docker Desktop is required. The `qa` profile of the root `docker-compose.yml` builds the API (which serves the web UI) and the jobs service from source. It replaces BoardGameGeek with a mock server, mock BGG (`e2e/mock-bgg`). It also runs two PostgreSQL services, one for the collection and one for the jobs service. Both keep their data in memory, so the databases start empty on every run. The Playwright suite runs against this stack.

Start the QA stack:

```bash
docker compose --env-file .env.qa --profile qa up --build -d
```

- Open `http://localhost:15100`.
- The jobs dashboard is at `http://localhost:15104` (`QA_JOBS_DASHBOARD_PORT` changes the port).
- DbGate is at `http://localhost:15105` (`QA_DBGATE_PORT` changes the port).
- Mock BGG is on host port 15103 (`QA_MOCK_PORT` changes the port).

To change ports, copy `.env.qa.example` to `.env.qa` and edit it. Every value has a default, so `--env-file .env.qa` is optional. See [Environment variables](Environment-variables).

Stop the QA stack:

```bash
docker compose --env-file .env.qa --profile qa down -v
```

## Playwright suite

Run `npm run test:e2e` in the `e2e/` folder, against a running QA stack. The suite uses mock BGG. The [E2E coding standards](https://github.com/dawidvanzyl/bgci/blob/master/docs/coding-standards-e2e.md) give the detail.

## Live test results

The live BGG write test is the one check against the real BGG. See [BGG setup](BGG-setup). Each run leaves these results:

- The Succeeded or Failed list of the jobs dashboard shows each run. A failed run shows the message.
- The `bgg_job_log` table of the jobs database holds one record for each run, with the job type `BGG live test`. The record holds no password, cookie or bearer token.
- A failed run is not retried. The next run is the next scheduled one.

To read a failure message, see [Troubleshooting](Troubleshooting).
