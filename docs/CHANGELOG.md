## fix83–84 (2026-12-12)
- Map: golden route arcs hidden (cleaner map).
- Departure videos now HD 1280px, streamed from assets/ with embedded fallback.
- Yangon city scene redesigned: golden pagoda, colonial bank, teak shophouse, red-roof market, warehouse, boat shed — six clear tappable buildings.
- Profile fits one screen without scrolling; Ranking and Log moved to trophy/scroll icons in the top bar.
- Character traits now work: Merchant sell +3%, Gem Trader gem sell +5%, Market Trader food buy −3%, Adventurer mission rewards +15%, Captain repairs −20% and fewer sea pirates, Pilot plane travel −15%.

## fix65–82 (2026-12-12)
- Shipyard one-screen fit completed on PC (10/10): details tiles, all actions incl. Crew −/+ side by side, skin gallery readable; shipyard footer buttons removed (New Game moved to the Player Layer).
- Cinematic vehicle selection: full-screen scene per vehicle, large animated vehicle left-of-center, vertical card rail on the right.
- Departure transition: buttons slide away, then a video of the vehicle traveling into the city (car and ship), fading into the game.
- Phone fixes: resume goes straight into the game, city scene fills the screen with aligned building taps, phone shipyard fits one screen.

## 2026-12-11 — Shipyard true no-scroll (fix42)

- Shipyard now fits one viewport without scrolling on phone and PC (fixed-height flex layout; podium stage flexes, gallery and choose cards always visible, sprite clipped to the podium).

## 2026-12-11 — Shipyard no-scroll fix + professional SFX (fix41)

- Fixed the Shipyard layout so the whole screen fits one viewport without scrolling on phone and PC (skin gallery is a proper 5-thumbnail row; sprite stays on the podium).
- Professional sound effects: layered synthesized SFX (coin clinks, cash register, upgrade/skin sparkle chimes, cannon boom, pirate sting, ship horn, arrival bell, mission/level fanfares, UI ticks and whooshes) with reverb and compression, following the game's sound on/off and volume settings. All synthesized in code — the game stays a single offline file.

## 2026-12-11 — Podium vehicle layer (fix40)

- Vehicle layer redesigned to Yan's chosen "Podium" design: vehicles stand on a glowing golden podium stage (navy backdrop with golden rings) on both the vehicle-selection screen and the Shipyard.
- Skin gallery: five thumbnails with names and prices; tap to buy any tier directly or equip an owned skin. The selection screen previews skins on the vehicle before starting.
- No-scroll layouts: both screens fit one viewport on phone and PC (flex layouts with dvh sizing; PC shipyard uses a stage + control-panel grid).

## 2026-12-11 — Vehicle skins

- Every vehicle now has 5 skins: the standard look plus four purchasable designs, from teak-and-gold trim up to a fully gilded Golden Royal edition.
- Buy skins in the Shipyard (ship 15,000–180,000 kyat, car 8,000–90,000, plane 60,000–600,000); owned skins are saved per vehicle and can be swapped any time with Change skin.
- Cannons, crates, crew and hull trim still show on top of your chosen skin.

## 2026-12-11 — UI Phase 3: battle scenes

- Pirate battles now open with a painted battle scene: a sea battle for ship voyages and a road ambush for car voyages, framed in gold at the top of the battle screen.
- The scene shakes briefly when a hit lands; Fire / Flee / Pay buttons are larger and easier to tap.

## 2026-12-11 — UI Phase 2: goods icons, city framing, map route arcs

- Market: every goods row now shows a round golden icon medallion (rice sack, jade, ruby, gold bars, and 11 more).
- City scenes get an elegant gold frame with a thin inner gold line; building taps and labels unchanged.
- Map: golden curved route arcs connect your current city to every unlocked city, following the pins as you zoom and pan, clipped neatly at the map edge.

## 2026-12-11 — UI Phase 1: market filters + glass screens

- Market: new floating category filter (All / Food / Gems / Luxury / Materials) and price badges showing how far each price sits from its base price (green = cheaper, red = dearer).
- Bank, Missions, Profile and Shipyard screens restyled in navy glass with gold accents, matching the floating top HUD and bottom navigation.

## 2026-12-11 — Half-price refunds, natural crew, design polish

- New "Cannon −1" action: selling a cannon refunds half of its purchase price (refund shown on the button). Dismissing crew refunds 1,500 kyat (half the hire cost).
- Crew figures redrawn in the ship's painterly style and placed naturally on deck / on the ground; cannons sit on the deck rail.
- Whole-game design polish: unified navy/gold panels, buttons and cards with soft shadows, plus theme-aware text contrast fixes.

## 2026-12-11 — Bigger vehicles + upgrade visuals

- Shipyard vehicles are bigger and centered in their scenes with natural grounding (shadow, warm halo, water reflection).
- Upgrades now change the vehicle's look: Cannon +1 adds a visible cannon with a golden ring-and-sparkle animation, Hull +25 adds a bronze/silver/gold trim band, Hold +10 adds crate stacks, Crew +1 adds crew figures; damaged hulls smoke until repaired.

## 2026-12-11 — Map scroll fix + vehicle entrance animations

- Map: scrolling the city list no longer scrolls the whole screen; city names are bright and readable; wider list column on PC.
- Vehicles now arrive with motion: the truck drives in and idles with exhaust smoke, the ship sails in and bobs on the water with reflection and ripples, the plane flies in nose-first and hovers — in both the shipyard and the vehicle selection screen, grounded in their scenes.

## 2026-12-11 — Shipyard preview fix + whole-game bug hunt

- Shipyard scene now follows the selected/previewed vehicle (Car → truck scene, Plane → plane scene, Ship → ship scene) in both Myanmar and English; the CURRENT VEHICLE pill shows only for the current vehicle and sits fully inside the scene.
- Fixed English vehicle detection (concatenated card text), market duplicate product names, warehouse/business heading contrast, holdings sentence, map city-list readability, travel panel visibility and "1 day" grammar, settings dialog layout, card label wrapping, and funds-message overlap/contrast.
- Full-game screenshot bug hunt across all screens; final checks pass live on PC.

## 2026-12-11 — Vehicle hero fix and business bottom sheet

- Vehicle selection: selecting the Car no longer shows a second vehicle image over the scene; the scene and info chip always match the selected vehicle (Car / Ship / Plane).
- Business and Warehouse sheets on phones are now proper bottom sheets: anchored to the bottom, full width, with a sticky header and safe-area padding.

## 2026-12-11 — Professional phone polish

- Top bar: avatar shield and pill icons restored to clean sizes; compact bar kept, stat labels fully readable.
- City scene now fills the screen height down to the bottom navigation; festival banner wraps fully and is never overlapped by building labels.
- Market: filter chips fully readable (2×2 on phones); sheet fills 88% of screen height; first goods row fully visible with controls.
- Map on phones: map on top at a fixed height with the city list full-width below; terrain, pins, and zoom render correctly.
- Business sheet header no longer clipped; card subtitles wrap instead of truncating.
- Vehicle panel corners cleaned; RECOMMENDED ribbon sits inside the ship card.

# Changelog

## fix31 — 2026-12-11
- Top HUD redesigned to Yan's chosen Design 4 (Minimal Slim) matching the floating-glass bottom nav: floating translucent navy glass bar with gold border, gold-ring avatar, glass pills, five slim glass stat chips, thin gold goal-progress line with ship marker. Plus Design 1's cash-glow: when cash increases (e.g. selling goods), the CASH chip flashes gold with a pop and a gold "+N" amount floats up from it.

## fix30 — 2026-12-11
- Bottom navigation redesigned to Yan's chosen Design 3 (Modern Floating Glass): floating rounded translucent navy glass bar with gold border and soft shadow, active tab as a horizontal gold gradient pill, raised glowing gold compass center button (stronger glow when Map is active), gold line icons for inactive tabs.

## 2026-12-10

- Vehicle selection screen rebuilt to the reference design: the full background scene changes with the selected vehicle (river ship, road truck, sky plane; portrait scenes on phones, landscape on PC), painted vehicle card illustrations, SELECTED badge, RECOMMENDED ribbon on the ship, lock on the unaffordable plane, and a selected-vehicle info chip with cargo/speed/cost and the 1,000,000 kyat goal. Vehicle assets in `assets/intro/veh-*.webp`.
- Vehicle management (shipyard) screen rebuilt to the reference design: current-vehicle scene card with gold ribbon and cash chip, vehicle details panel with icons and a hull bar, actions & upgrades panel with icon buttons, and horizontal vehicle cards with a NOW badge; three-column layout on PC.
- Design-system v2 polish across all screens: ornate gold corner framing on cards, sheet header ornaments, gold-ring market icons, battle screen styling (red Fire, blue Flee, gold Pay action buttons), and readability fixes (contrast on bank/business/shipyard/profile screens, English label corrections).
- Full quality pass: automated playthroughs in Myanmar and English (entry, vehicle select, market, bank, warehouse, business, missions, shipyard, map travel, pirate battle, profile, settings) with zero script errors.
- Animated intro with subtle layered motion over the original artwork (people and painting unchanged): vehicle sprites cut from the original art drift/fly (ship, cars, plane), hair and longyi/dress hem patches sway gently, river shimmer and arc sparkles; layer assets in `assets/intro/layers/`. Full-game UI design system: gold gradient primary buttons with shine, glass secondary buttons, premium glass cards, styled market rows with buy/sell pills and steppers, segmented sheet tabs, summary chips, sheet drag handle, styled inputs and gold range sliders, map city rows and controls, building label pills, gold scrollbars, reduced-motion support.
- Vehicle selection screen redesigned in international game style: new painterly river-harbor backdrop (`assets/intro/vehicle-backdrop.webp`), large hero vehicle with gold glow, glass panel with premium vehicle cards and gold selected state, styled name input and start button, PC-centered panel. English text fixes on that screen (cost/day, name label, continue-journey button, cash messages, subtitle spacing) and a Repair label fix in the shipyard.
- New Golden Routes intro: original key art in portrait (phones) and landscape (PC), gold logo, real HTML menu buttons with bilingual labels (Solo Mode, locked Multiplayer, Option, Credit, Exit), full-bleed on both phone and PC. Game-wide design polish in international game style (HUD/nav gold detailing, refined cards and panels, button feedback, panel animations, PC hover states).
- PC: removed the side panel beside the city; city scenes now fill the full PC width with new 16:9 landscape artwork for all 27 cities (original portrait artwork preserved at center). Phones keep portrait scenes.
- Repository organized for the future Android app / admin panel / multiplayer plan: `data/game_data.json` as the single source of truth, `assets/` for artwork, `docs/` for the plan and design invariants.
- Settings: removed duplicated Profile / Level / Log rows (they live in the Profile tab); fixed Myanmar/English spelling and language mixing across all screens; widened the PC layout (large map, centered panels).
- Warehouse and Business separated into their own panels over the city scene; stat cards (NET WORTH / CASH / REPUTATION / DEBT / CARGO) made compact; Myanmar/English language switch added in Settings.
- Removed in-game download buttons and texts; city scenes and the intro fill the PC screen.
- PC layout: full intro artwork on desktop, wider game screens, readable bottom-nav labels.
- Published on GitHub Pages.

## 2026-12-09 – 2026-12-10 (entry & HUD)

- Golden Routes entry screen with Solo Mode (offline guest play), locked Multiplayer, Option (account login/register), Credit, Exit. Account login lives in Option and in-game Settings; guest progress transfers on registration.
- Intro artwork displays edge-to-edge (`object-fit: cover`) on all mobile sizes with immersive fullscreen; stat cards fixed to a single compact row.

## 2026-12-09

- Synced the final navy/gold top bar (avatar shield, level + title, VIP progress, hull/savings/DAY pills, NET WORTH / CASH / REPUTATION / DEBT / CARGO cards with real values).
- Removed city-scene water motion (scenes are still, per design invariants); Myeik made car-inaccessible (island rule); removed web-font links so the downloadable build is fully offline.
