# BGG setup

Box Dragon works with BoardGameGeek (BGG) in two ways. The API reads game data and your collection. The jobs service writes the games you add and remove back to your BGG collection. Each way needs its own BGG values in the env file. See [Environment variables](Environment-variables).

## Bearer token

`BGG_BEARER_TOKEN` is the BGG API bearer token. It needs a formal application at [boardgamegeek.com/applications](https://boardgamegeek.com/applications). BGG may take several weeks to approve the application. **Without the token, BGG search is disabled in the web UI.**

An add to your BGG collection also needs the token. With a blank token, the add fails before any request to BGG.

## BGG username and password

`BGG_USERNAME` and `BGG_PASSWORD` are optional. They turn on collection sync and write-back.

- The API reads `Bgg:Username` and `Bgg:BearerToken` for search and to offer the sync.
- The jobs service reads `Bgg:Username`, `Bgg:Password` and `Bgg:BearerToken`. It runs the sync and the refresh, and signs in to BGG with the password to add and remove games.
- The API holds no BGG password and never calls BGG to write.

## Without BGG

Without `BGG_USERNAME` and `BGG_PASSWORD`, Box Dragon works as a standalone manual collection tracker, with no BGG sync. Without the bearer token, you add games by hand.

## Test account

The live BGG write test uses a BGG test account. It must be a different BGG account from your own (the owner account). Set these values in `.env`:

| Variable | Configuration key |
|---|---|
| `BGG_TEST_USERNAME` | `BggTestAccount:Username` |
| `BGG_TEST_PASSWORD` | `BggTestAccount:Password` |
| `BGG_TEST_BEARER_TOKEN` | `BggTestAccount:BearerToken` |

The bearer token may hold the same value as `BGG_BEARER_TOKEN`. Only the jobs service reads these values. The API never holds test account values.

The file [`test-data/bgg-live-test-accounts.json`](https://github.com/dawidvanzyl/bgci/blob/master/test-data/bgg-live-test-accounts.json) lists the usernames that the jobs service accepts as the test account. A write request for the test account is refused, before any BGG call, unless its username is in that file. The file must hold only the test account and never your own account.

## Live BGG write test

A mock of BGG serves every normal test. The live BGG write test is the one check against the real BGG. It is a recurring job, `bgg-live-test`, in the jobs service.

Each run uses the test account to do these steps:

1. Queue a real add of Action Test (BGG id 3179).
2. Check that the collection lists it.
3. Queue a real remove.
4. Check that the collection no longer lists it.

The add and remove run as normal jobs on the BGG queue, so every BGG write still goes through the one BGG worker. The run itself only reads the collection of the test account. It needs no API process or frontend. For the results and for how to read a failure, see [Testing](Testing) and [Troubleshooting](Troubleshooting).

### Where it runs

- It is on in the prod and dev stacks. These stacks set `LiveTest__Enabled=true` on the jobs service.
- It is off in the QA stack. The QA stack has no test account and registers no live test job.
- It runs every night at `LiveTest:Schedule` (`BGG_LIVE_TEST_SCHEDULE` in Docker, default `0 3 * * *`, in UTC).
- If the jobs service was off at the scheduled time, the test runs once when the service starts. It does not run once for each missed night.

### Start on demand

Open the jobs dashboard, go to Recurring Jobs, select `bgg-live-test`, and choose Trigger now.

### Safety rules

- The live test refuses to run, before any BGG call, when the test username, password or bearer token is missing. A missing value is a failed run with a message that names the setting.
- It also refuses when the username is not in `test-data/bgg-live-test-accounts.json`, or when it is the same as `BGG_USERNAME`.
- The test account is a different BGG account from your own. A write request for the test account has no game in your collection, and the live test never changes your game data.
- The live test writes only games that `test-data/bgg-games.json` marks `liveWritable`.
- The test account must not own Action Test outside the test, because the cleanup removes it. The run removes a leftover before the add and removes the game again after the run, passed or failed.
- Only one run at a time uses the test account.
