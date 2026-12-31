# Rummy Royale — Indian Rummy Score Tracker

A premium, mobile-friendly score tracker for Indian Rummy nights. Single-file,
framework-free, offline-capable, and hosted with GitHub Pages.

**Live app:** https://srini2992.github.io/rummy-royale/

## Features

- **2–6 players** with unique names, colour avatars, live totals and round-win counts.
- **Round scoring** with individual penalty inputs, validation, and cumulative totals. A round score
  is capped at 80 points per player.
- **Zero means a win** — green winner cells, trophy indicators and confetti on save.
- **Edit any past round** (prefilled, recalculates everything, never duplicates a round).
- **Undo last round**, guarded by a confirmation dialog.
- **Leaderboard** ranked by lowest total, with crown, progress bars, medals and target flags.
- **Target rules** — a player who reaches the target is struck through, sits out new rounds, and can
  re-join at one point above the second-highest score once there are two safe drops (40 points) of room.
- **Full-screen scoreboard** — player tiles fill the screen, colour-coded by rank (gold leader,
  silver, bronze, red when over target), each showing safe 20-point drops left before the target.
- **Read scores aloud** — a speaker button on the dashboard and inside the full-screen scoreboard
  reads each player's name and score in rank order with a short pause between players ("Bhavna, 30."
  ... "Chetan, 50.") using the browser's built-in voice. Every leaderboard row also has its own small
  play icon that reads just that player. No external service, works offline.
- **Target score** presets (101 / 201 / 301) or a custom value, saved locally. The target is a
  threshold only — the game continues until you finish it.
- **Multiple game archive** — finishing a game archives players, every round, final totals,
  rankings, target and completion date. View, resume, export or delete individual games.
- **Safe resuming** — if an active game has data, it is archived before another game loads.
- **Balance sheet** — a separate money ledger for the whole device. Type each player's net amount per
  game (positive won, negative lost), record payments made outside the app, and see a running balance
  per player. "Clear balances" records offsetting payments so every total returns to zero. The app never
  moves money.
- **Parallax ace card** — a large ace of spades sitting behind the page, tilted 20 degrees, drifting
  gently as you scroll (still when the system asks for reduced motion).
- **CSV export** for the current game and for all archived games.
- **Local Storage persistence** with corruption recovery and a backup of unreadable data.
- Responsive layout: two-column dashboard on desktop, single column with scrollable tables
  on mobile. No horizontal page overflow.

## Tech

Plain HTML5, CSS3 and vanilla JavaScript in a single `index.html`. No build step, no backend,
no frameworks. Data stays in the browser.

## Run locally

Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

The `main` branch root is published directly through GitHub Pages. Push changes to `main`
and the site republishes automatically.
