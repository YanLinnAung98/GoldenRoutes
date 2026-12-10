# Game data

`game_data.json` is the single source of truth for Golden Routes game data. The web build, the future Android app, the admin panel, and the server should all read from this data instead of hard-coding values.

## Contents

| Key | Count | Notes |
|---|---|---|
| `cities` | 27 | `id`, Myanmar/English names, region, lat/lng, note, arrival story, `road`/`water`/`airport` access, `island`, `unlock_level` |
| `goods` | 15 | Rice, beans, onion, tea leaves, coffee, teak, thanaka, betel nut, longyi, lacquerware, seafood, rubber, jade, ruby, gold |
| `businesses` | 54 | Two per city: `city_id`, name, `good_id`, `base_price`, `risk` (1 stable, 2 balanced, 3 volatile) |
| `festivals` | 13 | 60-day cycle (`cycle_days`), each tied to a city and a good whose price rises |
| `ranks` | 11 | Trader titles by minimum net worth |
| `chapters` | 5 | Campaign chapters with net-worth goals |
| `vehicles` | 3 | Car 20,000 / hold 25, ship 45,000 / hold 60, plane 500,000 / hold 40; pirate chances ship 0.20, car 0.16, plane 0 |

Top-level constants: `starting_funds` 60,000 kyat, `starting_debt` 40,000 kyat.

## Rules for changes

- City and good `id`s are stable keys used by saves and assets — never rename an existing id.
- Vehicle access rules (e.g. Myeik is car-inaccessible) live in the game logic and `docs/HANDOVER.md`; keep them in sync when data changes.
- Bump `schema_version` when the structure changes, not when values change.
