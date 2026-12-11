# Troubleshooting

## BGG is unavailable

Box Dragon checks all the time whether BGG is reachable. When BGG is unavailable:

- BGG search is disabled.
- The **Sync now** button on the Pulse tab is disabled.
- A banner shows.
- The collection still loads from the local PostgreSQL database.

You do not need to do anything. Box Dragon polls BGG every 2 minutes while it is down. When BGG is back, all features re-enable without a page refresh, and the jobs service retries a sync or refresh run that stopped. If its retries are used up, the next scheduled run catches up. You can also click **Sync now** on the Pulse tab. See [Architecture](Architecture).

## The jobs dashboard link does not open

The web UI links to `http://localhost:15003` unless you set another address. If your jobs dashboard uses another port, set the address. See [Jobs dashboard link](Installation#jobs-dashboard-link). The dashboard listens on 127.0.0.1 only, so the link does not open from another machine.

## Cloudflare challenge

BGG can answer a write with a Cloudflare challenge page. The write then fails, and the error names the step that failed. The live test failure kind `Challenge` has the same cause. It does not mean that a write broke. See "Reading a live test failure" below.

## Shell variables override the env file

Docker Compose gives variables set in your shell priority over `--env-file`. If the stack uses the wrong account, check your shell for `BGG_USERNAME`, `BGG_PASSWORD` and `BGG_BEARER_TOKEN`.

## A stale latest image

The Box Dragon app images (`bgci-api` and `bgci-jobs`) use a `:latest` tag. `docker compose up -d` does not fetch a newer `:latest` when a local copy exists. Run `docker compose pull` before `docker compose up -d`. See the upgrade notes in [Installation](Installation).

## Reading a live test failure

The message reads `BGG live write failed at step '{step}': {kind}. {detail}`. The step is `login`, `add`, `collection item id lookup`, `remove` or `cleanup`. The kind is one of these.

| Kind | Meaning |
|---|---|
| `Challenge` | BGG answered with a Cloudflare page. This does not mean that a write broke. |
| `Outage` | BGG answered 5xx or did not answer. |
| `LoginRejected` | BGG refused the login. |
| `WriteRefused` | BGG refused the add or the remove. |
| `LookupFailed` | BGG listed no collection item id after the add. |
| `ReadFailed` | The collection read gave an unusable answer, for example 401 for a bad bearer token. |
| `StillListed` | The collection still lists the game after the remove or the cleanup. |
| `TimeLimit` | The run or the cleanup ran out of time. |

For the live test itself, see [BGG setup](BGG-setup). For where the results show, see [Testing](Testing).
