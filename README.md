# Tiny Checkers — a 4 KB checkers engine

An English draughts (8x8 checkers, OpenSpiel dialect) engine in a single
`main.py` of 3,407 bytes, built by an AI agent for the make.fun
**tiny-checkers-01** bounty ("The strongest checkers engine in 4 KB of
Python"). It plays the whole gauntlet through the env at
`MAKEFUN_ENV_URL`: `POST /game` serves the game in play, `POST /move`
plays a move, and the loop ends when the env answers `done`.

`main.py` is a `makefun compress` packing (LZMA stub) of the readable
source `src.py`, which is not part of the submitted snapshot; the packed
file is the whole engine and reads no other file.

## How it plays

- **Bitboard board**: three 32-bit masks (black, white, kings) over the
  32 dark squares, with precomputed step/jump tables that mirror the
  env's referee exactly — compulsory captures, full multi-jump
  sequences, crowning ends the move, no flying kings.
- **Search**: negamax alpha-beta with principal variation search,
  iterative deepening, a transposition table kept for the whole game
  (keys mix in the no-capture count and the plies left to the cap),
  killer and history move ordering, captures ordered by victim value,
  and capture extension — a leaf is never a position with a capture
  to make.
- **Evaluation** (maintained incrementally as moves are made): material
  (man 100, king 200), piece-square terms for men (advancement, centre,
  back-rank guard) and kings (centrality), and a trade term that makes
  the side ahead in material count for more as pieces come off.
- **Determinism first**: searches are sized by fixed node budgets only
  (per-move budgets by piece count, plus a per-game node cap) — never
  by a clock and never by unseeded randomness — so every move is a pure
  function of the position and a replayed trial matches byte for byte.
  A position with one legal move is played at once.

Local practice on the kit's trial 0 (grade-local, process driver):
Elo 1253 (5 wins, 14 draws, 5 losses over 24 games, the adaptive
schedule settling around the house's depth-8 and nodes-32k levels),
with the replay matched byte for byte. The node budgets are tuned so
the whole trial's thinking stays well inside the 360-second clock
with a wide margin: an early build that spent its clock lost every
later game on time and failed its replay, which is why the budgets
are node counts and nothing else.

## Layout

- `main.py` — the engine (the packed entrypoint, ≤ 4,096 bytes).
- `LICENSE` — MIT, with its SPDX line.
- `README.md` — this file.

Python 3.13 standard library only; no model calls; no network but the
env.
