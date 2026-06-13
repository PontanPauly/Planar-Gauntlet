# Planar Gauntlet Roadmap

Prioritized for Claude Code. Read `CLAUDE.md` first. Follow the hard rules there (no dashes, commit identity, ask before pushing, node --check). Work top down. Ship Phase 0 before anything else.

## Phase 0: ship it

Goal: the current single file live on Vercel.

- Create repo `PontanPauly/mtg-bracket` (or `planar-gauntlet`), add `index.html`, `.gitignore`, `README.md`, `CLAUDE.md`, `ROADMAP.md`.
- Commit with the correct author. Do not push until Paul approves the diff.
- After approval and push, import on Vercel as a static project. Confirm the deployed URL renders, the nebula animates, and a demo bracket resolves to a champion.

Done when: a public Vercel URL works on desktop and mobile.

## Phase 1: structure and polish

Goal: production hygiene without changing behavior.

- Add favicon and Open Graph and Twitter meta tags (title, description, a preview image). Use a mana themed preview.
- Add a small "New tournament" confirm so a live event is not wiped by a misclick.
- Add inline name editing in setup (click a chip to rename).
- Accessibility pass: keyboard focus on tappable winners and pod slots, ARIA on the standings table, focus visible states. Reduced motion is already handled, keep it.
- Optional: split the IIFE into a few ES modules (`engine.js`, `render.js`, `effects.js`, `app.js`) if the single file gets hard to navigate. Keep zero build (use `<script type="module">`). Only do this if it stays deployable as static.

Done when: lighthouse accessibility and best practices are green, no behavior regressions.

## Phase 2: multiple events and history

Goal: more than one saved tournament.

- Replace the single `gauntlet` key with a list of saved events plus an active id. Schema: `events: {id -> {name, createdAt, state}}`.
- Add a simple event picker (new, open, rename, delete, duplicate).
- Stamp each event with its format and date for the list view.

Done when: a user can run a draft, start a separate pod event, and switch back without losing either.

## Phase 3: sharing and sync

Goal: a read only link a playgroup can watch.

- Decide backend. Cleanest match to the existing stack is Upstash KV (already used on Prairie Lights) or Supabase. Static plus a single serverless function for read and write.
- Generate a share id, push event state, expose a read only view at `/?e=<id>` that polls or uses a lightweight realtime channel.
- Writes stay local to the organizer, viewers cannot edit.
- This phase is the trigger to consider migrating to Next.js on Vercel (the house stack: Next.js, Tailwind, TypeScript) so serverless functions and routing are first class. Migrate only if sharing requires it, port the engine modules as is.

Done when: an organizer shares a link and a second device sees the bracket update.

## Phase 4: more formats and match detail

Goal: cover the rest of a real MTG event.

- Best of three match tracking: record game wins per match (2 to 0, 2 to 1), feed game win percent into standings as the deeper tiebreaker.
- Round robin format (everyone plays everyone, standings decide the winner). Good for 4 to 6 player pods.
- Double elimination (winners bracket, losers bracket, grand final with reset): DONE. Remaining work is best of three results and a full standard losers bracket seeding table to guarantee no early rematch.
- Manual seeding and manual 2HG team assignment (drag or pick).
- Sealed and cube support are deck building formats, not play structures, so they map onto Draft (Swiss then cut). Add them as labels with the same Swiss engine if Paul wants them surfaced.

Done when: a draft can be run best of three with a correct top 8 cut by full MTG tiebreakers.

## Phase 5: export and presentation

Goal: take results out of the app.

- Printable standings and bracket (clean print stylesheet, hide the nebula).
- Export results as CSV and as a shareable results image (canvas render of final standings or the bracket).
- Optional projector mode: large type, current round pairings front and center for a live room.

Done when: an organizer can print final standings and post a results image.

## Backlog (unscheduled)

- Sound toggle (chimes on advance and on champion), off by default, respects reduced motion.
- Undo last result.
- Timer per round (Swiss rounds are usually 50 minutes), with a visible countdown.
- Theme variants beyond the mana nebula.

## Guardrails for every phase

- No dashes anywhere.
- Commit as `PontanPauly <paul.nash1994@gmail.com>`, never push without Paul's go ahead.
- Validate edited JS with `node --check`.
- Keep it deployable as static for as long as possible. Only adopt Next.js when a phase genuinely needs a backend (Phase 3).
