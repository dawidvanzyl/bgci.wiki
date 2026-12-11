# Box Dragon

## What Box Dragon is

Box Dragon is a personal board game collection tracker. You search [BoardGameGeek](https://boardgamegeek.com) (BGG) to fill in game details, or you add games by hand. It runs on your own machine in Docker. It has the API (which also serves the web UI), the jobs service and two PostgreSQL databases.

The repository, the images, the containers, the volumes and the commands keep the name `bgci`. So the commands in this wiki use `bgci`.

## Features

The web UI uses a design named Shelf. It has four tabs: **Shelf**, **Find**, **Pulse** and **Charts**. Each game also has its own page, with its own address. On a screen 600 px wide or less, the web UI uses a phone layout with the tabs at the bottom.

### Shelf tab

The Shelf shows your collection as covers or as a list.

- A base game shows how many expansions it has and flags the ones with a problem. You can open its family in place.
- You can show base games, opened families or expansions. The expansions are grouped by base game. The phone layout has **Games** and **Expansions** tabs.
- You can search by name, and filter by players, play time, source and weight level.
- You can sort by name, highest rating, heaviest, recently added or problems first.
- A flag or a dot marks a game that failed to reach BGG, waits to be sent or has old BGG values. The desktop layout also flags a game added by hand.

The browser keeps your view, sort and filter choices.

### Game page

A game page shows the cover, year, designers, rating, weight, players, play time and BGG status of the game.

- A game from BGG has a **History** section for its rating, weight, rating count and rank. **All** shows the metrics together on one time axis. You can also show one metric at a time, with a table. An expansion has no rank history.
- A base game from BGG lists its known BGG expansions. You add the ones you own from this list.
- You can edit a game that you added by hand. A game from BGG is read-only.
- You can remove a game. When you remove a base game, its expansions are removed too.

### Find tab

- Search [BoardGameGeek](https://boardgamegeek.com) and add a game in one tap. Box Dragon imports the details of the game, such as cover art, player count, play time, rating and weight.
- Add a game by hand, with its name, year, play time, player count and weight.

### Pulse tab

The Pulse tab shows the health of the [sync and refresh jobs](Architecture#sync-and-refresh-jobs):

- The state, last run and next run of each job.
- A **Sync now** button, when a BGG bearer token and a BGG username are configured. It queues the same differential sync that the jobs service runs daily.
- A list of what needs attention: games that failed to reach BGG, wait to be sent or have old BGG values, and jobs with a problem.
- A link to the jobs dashboard.

The tab shows the number of open problems.

### Charts tab

The Charts tab shows the latest rating and rank changes of up to 10 games, and the number of games at each weight level.

### BoardGameGeek

- **Sync with BGG.** BGG is the source of truth for your owned games. Box Dragon syncs your collection once a day, including owned expansions, and refreshes the stored details of your BGG games. When you add or remove a game in the web UI, Box Dragon writes the change back to BGG.
- **Detect BGG availability.** Box Dragon checks whether BGG is reachable. If BGG is unavailable, Box Dragon turns off BGG search and sync and shows a banner. Your collection continues to load from the local database. When BGG is back, these features return without a page refresh.

## Pages

- [Installation](Installation): install Box Dragon from the published images, run the prod stack, ports, data and upgrade notes.
- [Environment variables](Environment-variables): the variables of each env file and the configuration keys.
- [BGG setup](BGG-setup): the BGG bearer token, the BGG account, the test account and the live BGG write test.
- [Architecture](Architecture): bounded contexts, services, databases, tech stack and BGG integration.
- [Development](Development): the dev stack, running without Docker, DbGate and the Bruno collection.
- [Testing](Testing): unit tests, the QA stack, the Playwright suite and live test results.
- [Troubleshooting](Troubleshooting): BGG unavailable, the Cloudflare challenge, stale images and live test failures.
