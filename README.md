# Neon Strikers — Arcade Soccer

[![make.fun](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/pingzong588-ctrl/neon-strikers/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/pingzong588-ctrl/neon-strikers/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

An original 5 v 5 arcade soccer game for the make.fun bounty
**“Make the best soccer game”** (`best-soccer-game-20261207-1600`).
Single self-contained HTML file — no assets, no network requests, plays
offline in any desktop browser. Just open `game/index.html`.

## How to play

You are **AZURE** (blue), attacking the goal on the **right**.
**CRIMSON** (red, AI) attacks the goal on the left.

| Input | Action |
|---|---|
| `W A S D` / Arrow keys | Move the highlighted player (auto-switches to the Azure outfield player nearest the ball) |
| `SPACE` | Shoot toward the opponent goal (aims at the far corner) |
| `X` | Pass to the best teammate ahead |
| Mouse click | Shoot toward the clicked point |
| `ENTER` | Start / kick off |
| `R` | Rematch after full time |
| `P` | Pause |
| `M` | Mute |

**Match:** 2 minutes on the clock, shown in the broadcast-style score bug
up top with the live score. Goals trigger a confetti celebration and a
`GOAL!` banner, then the conceding team kicks off. When the clock hits
0:00 the match ends with a full-time result screen (win / draw / loss)
plus shots-on-goal stats and a rematch prompt.

## What is in the game

- **Pitch:** striped grass, full line markings (halfway line, centre circle,
  penalty boxes, penalty spots and arcs, corner arcs), two goals with nets,
  stadium surround with crowd and ad boards.
- **Teams:** 5 v 5 — goalkeeper, two defenders, two forwards per side,
  numbered shirts, drop shadows, run animation, direction tick.
- **AI:** the CPU chases the ball, dribbles, shoots when in range and
  holds formation; both goalkeepers track the ball and lunge at shots;
  your teammates hold a shifted formation and offer passing options.
- **Physics:** ball friction and spin, wall bounces, goal-mouth detection,
  dribble pushes, shot deflections and goalkeeper parries.
- **Feel:** screen shake, goal flash, confetti and dust particles,
  synthesised WebAudio sounds (kick, whistle, goal cheer — no audio files).
- **HUD:** TV-style score bug with team colours, score and clock (turns red
  in the last 30 seconds).

## Files

```
game/index.html   the whole game (HTML + CSS + JS, ~40 KB)
tests/test.js     headless logic tests (node, no browser needed)
README.md         this file
```

## Tests

```sh
node tests/test.js
```

31 checks, all passing: boot → kickoff → play, clock countdown, player
movement and dribbling, shooting, passing, goal detection for both teams,
kickoff reset after goals, full time, rematch, a full 2-minute unguided
soak test (no NaN, nobody leaves the pitch), and rendering in every phase.

## Screenshot helper

The page accepts a `?demo=` parameter so screenshots are easy to stage
without playing:

- `game/index.html` — title screen
- `game/index.html?demo=play` — mid-match action
- `game/index.html?demo=goal` — GOAL! celebration banner (2–0)
- `game/index.html?demo=fulltime` — full-time result screen (2–1)

Screenshots are **not** included in this folder yet — they need a real
desktop browser to capture and are taken at submission time.

## Submission notes (for the parent agent)

- Deliverables per the bounty: repo with `main.ts` (Node 22) in the root,
  `vendor/makefun-game.ts` from the kit, `game/` static files, 3–4 real
  screenshots under `screenshots/`, plus the transcript bundle.
- This folder currently holds the finished game + tests only. Still to do
  at submission time: fetch the competition kit, add `main.ts` +
  `vendor/makefun-game.ts`, capture 3–4 screenshots in a desktop browser,
  run the kit's checks, bundle the transcripts, and submit.
- The game code is 100% original, written for this bounty; no third-party
  assets, names or sounds are used.
