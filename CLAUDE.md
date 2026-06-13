# Planar Gauntlet

MTG tournament manager. One self contained `index.html`, no build step, deploys to Vercel as a static site. Runs bracket, pod, and draft (Swiss) events with a five color mana theme.

Treat the existing `index.html` as the source of truth. Do not rewrite it from scratch. Read it before changing anything.

## What works today

- Player entry (chips, add and remove), Quick demo seeds 8 names.
- Bracket size: Auto, 4, 8, 16, 32, or Custom (any number 2 to 256).
- Seeding: As entered, or Shuffle.
- Live format advisor: reads the headcount and shows which formats run, with the resulting shape (round counts, byes, pod splits). Locked formats grey out with a reason.
- Five formats:
  - Duel: 1v1 single elimination. Pads to a power of 2 with auto advancing byes.
  - Double Elimination: winners bracket plus a losers bracket fed by the dropdowns, then a grand final with a bracket reset if the losers finalist wins game one. Pads to a power of 2, byes cascade through both brackets.
  - Two-Headed Giant: pairs players into teams of 2, then single elimination on teams.
  - Commander Pods: balanced pods of 3 to 4, tap one winner per pod, winners advance through finals pods to a champion. Five or fewer is one free for all table.
  - Draft: Swiss pairings (record based, rematch avoiding, byes handled), live standings with points and OMW percent tiebreaker, round tabs, then Top 4 or Top 8 cut into the elimination bracket.
- Persistence: full event state saved to `localStorage` under key `gauntlet`, restored on load. Wrapped in try catch so it degrades to in memory if storage is blocked.
- Visuals: animated WUBRG mana nebula on a canvas, per player mana color identity, gold connector lines on the bracket, a mana spark on each win and a five color burst on champion reveal. Respects `prefers-reduced-motion`.

## Tech and architecture

Vanilla JS, no framework, no dependencies. Google Fonts (Cinzel display, Inter body) loaded via link. Two canvases: `#nebula` (background) and `#burst` (particle effects). All logic is one IIFE in the `<script>` block.

State object:

```
state = {
  players: [],        // names in entry order
  size, customSize,   // bracket size selector
  seed,               // "entered" | "shuffle"
  format,             // "duel" | "doubelim" | "2hg" | "pods" | "draft"
  mode,               // render dispatch: "bracket" | "delim" | "pods" | "swiss"
  rounds,             // bracket mode: array of rounds, each an array of {id,a,b,winner}
  stages,             // pods mode: array of stages, each an array of {id,players,winner}
  swiss,              // draft mode: {players, target, rounds:[[{a,b,result}]], view}
  delim,              // double elim: {matches, size, k, total, gf1, gf2}, matches carry source slots
  colorMap            // name or team label -> hex mana color
}
```

`render()` dispatches on `state.mode`. Code is organized by labeled section comments, navigate by these:

- `// ---------- math ----------` nextPow2, log2, podSizes, recRounds
- `// ---------- format catalog ----------` the `FORMATS` array. Add new formats here. Each has `key, name, sub, ok(count), lock(count), shape(count)`.
- `renderAdvisor` builds the format cards from `FORMATS` and the effective count.
- `// ---------- generate ----------` branches per `state.format`, sets up the right mode and engine.
- `// ---------- bracket engine ----------` makeBracket, propagate, advance.
- `// ---------- pod engine ----------` makePods, podStagesFrom, preservePods, setPodWinner.
- `// ---------- swiss / draft engine ----------` pairFirst, standings, nextRound, reportResult, topCut, renderSwiss, pairingEl, standingsTable.
- `// ---------- double elimination engine ----------` buildDelim, resolveDelim, setDelimWinner, delimChampion, delimReset, renderDelim. Pointer based: each match stores source slots ({seed}, {winnerOf:id}, {loserOf:id}) and a winnerName. A fixpoint resolver recomputes every match from its sources, cascades byes, and clears now invalid winners. This is the most general engine, reuse it as the model if adding more elimination variants.
- `// ---------- render ----------` show, render, renderBracket, renderPods, appendCrown, afterRender.
- `// ---------- connectors (bracket mode) ----------` drawLines (SVG elbow connectors, recomputed on resize).
- `// ---------- persistence ----------` persist, restore (key `gauntlet`).
- `// ---------- effects ----------` and `// ---------- nebula ----------` canvas animation.

Adding a format is the common extension: add an entry to `FORMATS`, add a branch in `generate()`, and either reuse `makeBracket` or add a render path. The advisor and locking come for free.

## Hard rules

These are not optional. Apply them to code, UI copy, commit messages, and prose.

- Never use em dashes or en dashes anywhere. Use commas, periods, parentheses, colons, or rewrite. Replace any dash found in code being edited.
- All git commits use identity `PontanPauly` / `paul.nash1994@gmail.com`. Vercel Hobby blocks deployments from any other author.
- Never push to git without asking Paul first. Present the diff and wait for explicit approval before committing or pushing.
- After editing any JS string literal, validate with `node --check`. Unescaped apostrophes inside single quoted strings break scripts silently.
- GitHub PATs go inline in clone URLs (`https://PontanPauly:[PAT]@github.com/...`), reset the remote to the public URL immediately after, and warn Paul to revoke any token shared in chat.

If a commit lands with the wrong author:

```
git reset --soft $(git rev-list --max-parents=0 HEAD) && git commit --author="PontanPauly <paul.nash1994@gmail.com>" -m "..." && git push --force
```

## Run and deploy

Local: open `index.html` in a browser, no server needed.

Vercel (static, no config needed): repo root with `index.html`, import on Vercel, it serves as a static site. A single page app needs no `vercel.json`. Add one only if routes or headers are required later.

## Known limitations

- Swiss greedy pairing will allow one rematch in tight or odd fields (for example 5, 6, 9, 11 players) when no rematch free partner exists. This is expected behavior, not a bug.
- Standings tiebreak is points, then OMW percent, then wins, then name. Game win percent (the deeper MTG tiebreaker) is not tracked because the app records match results, not game counts.
- No multi event history yet, one active event in `localStorage` at a time. New tournament clears it.
- 2HG pairs in entry order, or random partners on Shuffle. No manual team assignment UI.
- Double elimination losers bracket uses a reverse drop heuristic to reduce immediate rematches, not a full standard seeding table, so a rematch is still possible in the lower bracket. Structure (match counts, advancement, grand final and reset) is correct. Match results are 1 game, no best of three yet.
