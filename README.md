# Daily Net

A personal, phone-first tracker for calories, workouts and family time, with a **Gaming Time Bank** that turns healthy habits into earned gaming minutes.

It's one self-contained web page (`index.html`): no build step, no server, no dependencies. Open it in Safari and use **Share → Add to Home Screen** to get an app icon.

## Features

- **Today:** net calories against a daily goal (eaten − exercise − goal), animal-protein tracking, and the day's food, exercise, family time and gaming entries.
- **Meals and Workouts:** saved items with your own "rules and assumptions", ingredients, label paste, and one-tap logging.
- **Trends:** weekly and monthly charts, a calendar heat map, and weekly totals.
- **Gaming Time Bank:** earn gaming minutes from healthy meals, real workouts and family time; cash them in with a log or a countdown timer. See [the spec](docs/gaming-time-bank-spec.md).
- **Backup:** Settings → Backup copies everything as text and restores it on another device or copy of the app.

## Gaming Time Bank rules

```
Earned minutes = [(M × 10) + (W × 30) + (F × 1)] × C
```

| Pillar | Counts when | Rate | Daily cap |
|---|---|---|---|
| M: healthy meals | food entry ticked "Healthy meal" | 10 min each | 3 meals |
| W: workouts | ≥ 30 min at moderate or vigorous intensity | 30 min each | 2 workouts |
| F: family time | minutes of active, device-free time | 1 min per min | none |
| C: balanced day | M ≥ 2, W ≥ 1 and F ≥ 30 on the same day | × 1.25 | — |

- Unused minutes roll over up to a cap (default 180, adjustable 60–300). Minutes earned while the bank is full are lost.
- Within a day, events replay in the order they were logged (`entry.at`), so the cap clamps earnings as it would have in real time. Editing or deleting any entry recalculates that day and every day after it.
- The balance never goes below 0. Playing more than the balance is still logged, and the day is flagged as overdrawn.
- A gentle warning appears when cashing in or playing within `curfew` minutes of the target bedtime (default 60 minutes before 10:30 PM).
- Days are grouped by the device's **local** calendar date, never UTC.

## Data and storage

All data lives in the browser's `localStorage` under the key `dailynet:v1` (the running timer uses `dailynet:timer`). That means data is **per device and per browser**: clearing Safari website data deletes it. Use Settings → Backup regularly.

When the page runs inside Claude as an artifact, it also syncs to the Claude account and can use Claude for calorie lookups and nutrition-label photo scanning. Outside Claude those features hide themselves and everything else works the same.

### Data model

```text
S = {
  goal, pgoal, weight, wunit,          // settings
  meals:    [{id, name, kcal, protein, note, healthy, ingredients?}],
  workouts: [{id, name, kcal, note, mins, intensity}],
  bank:     {on, start, cap, capLog:[{from, cap}], bed: "HH:MM", curfew},
  log: { "YYYY-MM-DD": [entry, ...] },
  stamps: { core | "m-YYYY-MM": updatedMs }
}
entry kinds:
  food  {id, kind:'food', name, kcal, qty, protein, note, healthy, at}
  ex    {id, kind:'ex',   name, kcal, qty, note, mins, intensity, at}
  fam   {id, kind:'fam',  name:'Family time', mins, note, kcal:0, qty:1, at}
  game  {id, kind:'game', name:<game title>, mins, note, kcal:0, qty:1, at}
```

## Development

```bash
npm test                  # unit tests for the bank engine (Node 18+, no installs)
python3 tests/e2e.py      # optional browser test (pip install playwright && playwright install chromium)
```

The bank engine is a set of pure functions between the `BANK-ENGINE-START` / `BANK-ENGINE-END` markers in `index.html`. The unit tests extract that block and run it directly, so keep those markers in place.

To preview locally, open `index.html` in a browser or run `python3 -m http.server` and visit http://localhost:8000.

## Hosting

`.github/workflows/pages.yml` publishes the site to GitHub Pages on every push to `main` after the tests pass. Turn it on once in **Settings → Pages → Build and deployment → Source: GitHub Actions**. The site will be at `https://<user>.github.io/<repo>/`.

GitHub Pages is free for public repositories. A private repository needs a paid GitHub plan for Pages. Your logged data is never in the repository either way, only the app's code.
