# Golden Routes — မြန်မာ ကုန်သွယ်ခရီး (Myanmar Tradewinds)

Tradewinds-style Myanmar trading game. Travel between 27 Myanmar cities by car, ship, and plane; buy and sell 15 goods, run warehouses and businesses, complete missions, survive pirates, and grow your net worth through a five-chapter campaign.

## ▶ Play now

**https://yanlinnaung98.github.io/GoldenRoutes/**

Works on phone and PC browsers. Solo Mode plays offline as a guest — no account needed. Myanmar / English language switch is in Settings.

## Game features

- 27 cities with level-based unlocking, city stories, and a 60-day festival calendar with predictable price rises
- 15 goods, dynamic prices, market filter and price arrows
- Car / ship / plane travel with vehicle rules (island and inland restrictions), repairs and upgrades
- Turn-based pirate battles (road pirates by car, sea pirates by ship, none by plane)
- Bank savings interest and loans, warehouses in every city, 54 share-style businesses with dividends
- Always-available missions, 11 trader ranks, crew hiring, travel log
- Hand-drawn city scenes with tappable buildings; PC uses wide 16:9 landscape scenes, phones use portrait scenes

## Repository structure

| Path | Contents |
|---|---|
| `index.html` | The playable game (single-file build, served by GitHub Pages) |
| `data/game_data.json` | Single source of truth for game data — cities, goods, businesses, festivals, ranks, chapters, vehicles. The future Android app, admin panel, and server all read this data. See `data/README.md`. |
| `assets/city/portrait/` | Portrait city scene images (756×1344, used on phones) |
| `assets/city/landscape/` | Landscape city scene images (1792×1008, used on PC) |
| `assets/intro/` | Entry-screen artwork |
| `docs/APP_PLAN.md` | Roadmap: native Android app, in-app updates, admin panel, chat, multiplayer |
| `docs/HANDOVER.md` | Original design invariants the game is built on |
| `docs/CHANGELOG.md` | Version history |

## Roadmap

1. **Server + accounts** — cloud saves so progress survives device changes
2. **Admin panel** — events, announcements, player and chat moderation, version control
3. **Native Android app** — a real app (not WebView) with in-app updates, no reinstall needed
4. **Chat** — public room and private messages between players
5. **Multiplayer** — shared market, player trading, leaderboards, admin-run events

Details and the decisions still to make: [`docs/APP_PLAN.md`](docs/APP_PLAN.md).

## Updating the game

The web build is a single self-contained `index.html`. Replace it on the `main` branch and GitHub Pages redeploys automatically. Game data changes belong in `data/game_data.json` first, then in the build.
