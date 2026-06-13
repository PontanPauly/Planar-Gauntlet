# Planar Gauntlet

A Magic: The Gathering tournament manager. One self contained `index.html`, no build step.

Runs four event types from any headcount: Duel (1v1 single elimination), Two-Headed Giant (teams of 2), Commander Pods (3 to 4 per pod), and Draft (Swiss rounds with standings, then a Top 4 or Top 8 cut). A live format advisor shows which formats are playable for the current number of players.

## Run

Open `index.html` in a browser. No server required. State persists in the browser via `localStorage`.

## Deploy

Static site. Import the repo on Vercel, it serves `index.html` directly. No config needed.

## For Claude Code

See `CLAUDE.md` for architecture and conventions, and `ROADMAP.md` for the build plan. `index.html` is the source of truth, read it before editing.
