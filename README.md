# SimpleCal

**TL;DR:** A single-file, mobile-first meal and kcal checklist (PWA) for a young football player (default goal 4000 kcal/day, green band 3500–4500). Tap what was eaten, see the day total, the week average and the days the goal was reached. No backend, no build step. Data lives in `localStorage` with JSON export/import.

**Live app:** https://nobody174.github.io/simplecal/ (GitHub Pages)

**Status:** v2 is live. Open items are checks on a real iPhone, verifying the kcal values and tuning the menu from real use, see [BACKLOG.md](BACKLOG.md).

## Design principles

- **Under 10 seconds per day.** One tap per food; no typing unless adding a custom "Annet" kcal entry.
- **Big targets.** Full-width cards with 48px chips, thumb-reach bottom nav.
- **Zone, not perfection.** Goal ±500 kcal is shown as a green band. The status text and the week count use the goal itself (Mål nådd at or above it).
- **Dad edits the menu, son only ticks.** All meals and kcal values live in the `CONFIG` block at the top of the script in `index.html`.

## Features

| Area | What it does |
|---|---|
| Day view | Date navigation, total vs. goal bar, 5 collapsible meal blocks in day order (Frokost, Skolelunsj, Etter skole, Middag, Kveldsmat) + Annet |
| Portions | Chips on each card: numbers (`2 3 4 5`) for countable foods (some stop at 3), `Liten / Vanlig / Stor` for plate meals, `Liten / Stor` for bowls. Tap again to remove |
| Shortcuts | Most-logged foods float to the top of each meal; "↻ Som i går" copies yesterday's choices for a meal; "Annet" adds any kcal |
| Status | Mer! / Nesten / Mål nådd, plus "Mangler ca X kcal" |
| Week view | Avg kcal/day, days with goal reached, bar per day (tap to open), avg per meal |
| Portion guide | Size hints (grams of dry oats etc.) under the chips and a collapsible guide in the Meg tab |
| First run | One-time welcome page (name, goal, theme), then straight into the day view. No entry page on later visits |
| Profile | Name, daily goal (green band = goal ±500) and theme (Mørk, Lys, Matchday, Slate, Rød, Auto) |
| Backup | Export / import JSON (merge by date), wipe all data |
| Offline | Service worker + manifest + iPhone home-screen icon |

## Data model

```json
{ "profile": { "name": "", "goal": 4000, "theme": "dark", "welcomed": true },
  "days": { "2026-11-23": { "items": { "b_brod": "4", "d_kyl": "Stor" }, "extra": [300] } } }
```

Item ids map to the `SECTIONS` config; the value is the chip label that was picked. kcal is computed at read time, so changing a kcal value in the config also changes history. Data stays in the browser's `localStorage` (key `simplecal.v2`) — no account, no server.

## Run, test, deploy

- **Run:** open `index.html` in a browser. The service worker (offline support) only registers over http/https, for example `python3 -m http.server`.
- **Test:** there are no automated tests; check changes in the browser and on a phone.
- **Deploy:** push to `main`; GitHub Pages serves the repository root at https://nobody174.github.io/simplecal/ . The service worker shows the cached copy first, so an update appears on the second load.
- **Install:** open the live app on the phone → Share → **Add to Home Screen**.

## Docs

- [BACKLOG.md](BACKLOG.md): active todo
- [ROADMAP.md](ROADMAP.md): someday ideas and locked decisions
- [CHANGELOG.md](CHANGELOG.md): shipped history
- [CLAUDE.md](CLAUDE.md): project instructions for Claude
- [docs/doc-audit-2026-12.md](docs/doc-audit-2026-12.md): documentation audit

## License

All rights reserved © 2026 nobody174. Free to use the app; please don't copy, modify or redistribute the code without asking.
