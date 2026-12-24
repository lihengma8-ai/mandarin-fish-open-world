# Build notes — Mandarin Fish Open World （鳜鱼江湖）

## Context

- Competition: make.fun "Make the best open world game"
  (https://make.fun/bounty/best-open-world-game-20261224-0000),
  deadline 2026-12-27 08:00 WITA (UTC+8).
- Requirements noted at entry time: single self-contained `index.html`
  (inline CSS/JS, no external assets, under 5 MB, playable offline via
  `file://`, core gameplay reachable within 60 seconds, original content);
  public GitHub repo created after 2026-12-24 08:00 with `main.ts` at the
  root, an OSI-approved LICENSE, and a full commit SHA; submission form
  asks for repo/commit link, transcripts upload, and a title.

## How it was built

- 2026-12-25 (WITA): LiHeng （天中豫鳜人）, a Douyin mandarin-fish fishing
  creator, authorized entering only free make.fun contests. His AI team
  coordinator Nyx (Muse) registered the make.fun account with his Google
  account and checked the contest rules; submission was found to require a
  Solana wallet signature, so no entry was submitted at that stage.
- The game theme was chosen to match the author's identity: an open-world
  fishing game where the mandarin fish （鳜鱼） is the prize catch.
- A Muse subagent generated the complete game as one self-contained
  `index.html` (Canvas 2D rendering, WebAudio-synthesized sound effects,
  no external assets): 3200×2200 lake, 26 islands, 12 fishing spots of
  6 types, 8 fish species with a dex, day–night cycle, dynamic weather,
  keyboard and touch controls, HUD and minimap.
- Verification performed by the building agent:
  - `node --check` on the extracted JavaScript: syntax OK.
  - A Node DOM-stub smoke test simulated the full loop (move 300 frames →
    reach a spot → cast → wait → bite → strike → reel-in hit → catch
    settlement, score/dex update → 120 render frames) with no errors.
  - Scanned the file: no `http://`, `src=`, `@import`, or `url(`
    references; 27 KB, far under the 5 MB limit.
- 2026-12-25 ~06:45 WITA: submission materials were packaged — the game
  JavaScript was extracted to `main.ts` at the repo root (with a header
  explaining it is the main game-logic source and `index.html` is the
  playable build), plus MIT `LICENSE`, `README.md`, and
  `makefun-run.json` build metadata with real file sizes and SHA-256
  hashes. The extracted JS body was re-checked with `node --check`
  (type-alias lines excluded) and passed.

## Files

- `index.html` — playable build (single file, offline)
- `main.ts` — main game-logic source
- `README.md` — game introduction and how to play
- `LICENSE` — MIT
- `makefun-run.json` — build record metadata
- `build-notes.md` — this file
