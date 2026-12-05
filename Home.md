# Box Dragon

## What Box Dragon is

Box Dragon is a personal board game collection tracker. You search [BoardGameGeek](https://boardgamegeek.com) (BGG) to fill in game details, or you add games by hand. It runs on your own machine in Docker. It has the API (which also serves the web UI), the jobs service and two PostgreSQL databases.

The repository, the images, the containers, the volumes and the commands keep the name `bgci`. So the commands in this wiki use `bgci`.

## Features

Box Dragon lets you:

- **Search BGG.** Type a game name, pick from the live BGG search results, and import the full details in one click. The details are the cover art, player count, play time, rating, categories and mechanics.
- **Add manually.** Fill in a form yourself if you prefer not to use BGG.
- **Manage your collection.** View all your games as a card grid, edit any detail, or remove games.
- **Filter.** Search and filter your collection by name, category or mechanic.
- **Switch view modes.** Choose from five display modes (large, medium, small, list, details). The choice persists across sessions.
- **Sort your collection.** Sort on many levels by name, year, rating, player count or play time. The sort persists across sessions.
- **Sync with BGG.** BGG is the source of truth for your owned games. Box Dragon syncs your collection once a day, including owned expansions, and refreshes the stored details of your BGG games. When you add or remove a game in the web UI, Box Dragon writes the change back to BGG. When a BGG username is configured, a manual **Sync BGG** button is in the header.
- **Track expansions.** Each game has an Expansions tab. There you add owned expansions from a BGG list of known expansions, from a BGG search, or by hand. Expansion count badges show on the game cards. The main grid hides expansions, and they show only inside their parent game.
- **Detect BGG availability.** Box Dragon checks all the time whether BGG is reachable. If BGG is unavailable, Box Dragon disables the BGG features and shows a status banner. Your collection continues to load from the local database. When BGG is back, all features return without a page refresh.

### Info button and manual sync

A game that came from BGG shows an **Info** button in place of Edit. The button opens a read-only modal with all game details and a direct link to the BGG page of the game.

When `BGG_USERNAME` is configured, a **Sync BGG** button shows in the header. The button queues a differential sync against your BGG collection. It is the same job that runs daily in the jobs service.

### Sync status and history

A status button in the header shows the last collection sync. It opens a panel with the last sync, the last refresh and the recent errors. A game that came from BGG shows its rating count, and its Info view has a **History** tab with the changes of its rating, weight, rating count and rank.

## Pages

- [Installation](Installation): install Box Dragon from the published images, run the prod stack, ports, data and upgrade notes.
- [Environment variables](Environment-variables): the variables of each env file and the configuration keys.
- [BGG setup](BGG-setup): the BGG bearer token, the BGG account, the test account and the live BGG write test.
- [Architecture](Architecture): bounded contexts, services, databases, tech stack and BGG integration.
- [Development](Development): the dev stack, running without Docker, DbGate and the Bruno collection.
- [Testing](Testing): unit tests, the QA stack, the Playwright suite and live test results.
- [Troubleshooting](Troubleshooting): BGG unavailable, the Cloudflare challenge, stale images and live test failures.
