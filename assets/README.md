# Assets

Artwork used by the game. File names use the city `id` from `data/game_data.json` (e.g. `yangon.webp`).

| Folder | Contents |
|---|---|
| `city/portrait/` | Portrait city scenes, 756×1344 WebP — shown on phones |
| `city/landscape/` | Landscape city scenes, 1792×1008 WebP — shown on PC; each keeps the original portrait artwork at center with scenery extended on both sides, so building positions match the portrait version |
| `intro/` | Entry-screen artwork (portrait for phones, landscape for PC) |

Building cutouts, labels, and tap areas in the game are positioned as fractions of the portrait scene; the landscape versions preserve the same center composition, so the same fractions map onto them.
