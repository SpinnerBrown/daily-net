# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

Daily Net: a single-file, phone-first web app (`index.html`) for calories, workouts, family time and a Gaming Time Bank. Hosted on GitHub Pages. No build step, no framework, no runtime dependencies. Keep it that way unless the owner asks otherwise.

## Layout

- `index.html` — the whole app: CSS in `<head>`, one IIFE script at the end of `<body>`.
- `tests/bank.test.js` — Node unit tests for the bank engine. Run with `npm test`.
- `tests/e2e.py` — optional Playwright browser test of the main flows.
- `docs/gaming-time-bank-spec.md` — the original feature spec.
- `.github/workflows/` — `ci.yml` runs tests on pushes and PRs; `pages.yml` tests then deploys to Pages from `main`.

## Code conventions

- ES5-style JavaScript (`var`, `function`), so it runs in older iOS Safari. Async/await is already used and fine.
- Rendering is string templates set via `innerHTML`; every user-supplied value goes through `esc()`.
- Clicks route through one delegated listener: elements carry `data-act="..."` and `act()` handles them in a `switch`.
- Bottom sheets: `openSheet(html)`, `closeSheet()`; the current sheet's state is in `sh`.
- Dates are local `YYYY-MM-DD` keys from `dkey()`. Never use `toISOString()` for day keys.
- After changing data, call `touch(key)` (`'core'` for settings and libraries, `mkey(day)` for a day's log), then `render()`.
- New log entries get `at: Date.now()`; the bank replays a day in `at` order.
- Calorie stats (`dayStats`) only count `food` and `ex` entries. `fam` and `game` entries carry `kcal:0, qty:1` for safety.

## Bank engine

Pure functions between `/* BANK-ENGINE-START */` and `/* BANK-ENGINE-END */`: `calculateDailyGamingBank`, `bankReplayDay`, `bankLedger`, `bankCapOn`, `isLegitWorkout`. The tests extract this block by those markers, so keep them and keep the block free of DOM or app state. Add a test for any rule change.

## Storage compatibility

Users' data is in `localStorage` (`dailynet:v1`) and in backups made with Settings → Backup. Any change to the data shape must still load existing data and existing backups: keep keys and ids, or migrate them in `loadLocal()` / `ensureBank()` / `restoreBackup()`.

## Claude-only features

`window.claude` (account sync via `db`/`user`, and Claude lookups via `sample`) exists only when the page runs as a Claude artifact. On GitHub Pages it is absent; `initRemote()` and `initSample()` no-op and lookup buttons hide. Don't remove these paths without asking, and don't assume they run.

## Before finishing a change

1. `npm test`
2. `node --check` on the extracted script, or run `python3 tests/e2e.py` if Playwright is installed.
3. Check the page at a 390px-wide viewport.
