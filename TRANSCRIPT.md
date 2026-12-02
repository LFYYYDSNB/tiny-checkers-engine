# AI build session record — make.fun tiny-checkers bounty

This file is the session record for the AI-assisted build of the engine in
`main.py`. It is a summary record of the session, not a verbatim chat log.

- Bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201
  ("The strongest checkers engine in 4 KB of Python"), $250, deadline
  2026-12-08 12:00.
- Built on: 2026-12-02.
- Built by: an AI coding agent (Muse), directed by the repo owner, Liu Fengyi.
- Task given to the agent: read the bounty page for the exact interface first;
  build `main.py` (at most 4,096 bytes, Python 3.13 standard library only,
  deterministic, single file); test it locally for legality, determinism,
  timing, byte size and strength against simple opponents and the checkers-lite
  baseline; do not register or submit.

## Design

negamax + alpha-beta + transposition table + iterative deepening with fixed
node budgets (no clock) + capture quiescence search. Evaluation: material
(man 100, king 180) + positional tables + endgame bonus. Node budget adapts to
piece count: 12,000 nodes with 16+ pieces, 18,000 with 8–15, 30,000 with fewer
than 8. Deterministic: fixed node budgets, no clock reads, no unseeded random.

## Testing performed (full log in REPORT.md)

- Move-generator cross-validation: 300/300 random positions matched an
  independent 8x8 generator. perft(1)=7, perft(2)=49, perft(3)=302.
- Rules checks passed: kinging stops the move, captures are forced, no-move
  loses.
- Determinism: two fresh engine instances give the same move for the same
  position; the same 10-game match replayed from cold starts produced
  identical results and per-move times.
- Timing: about 0.19s per move; 20 games took 163–217s of thinking time
  (24 games extrapolated to roughly 200–260s, inside the 360s clock).
- Match results: vs random 6–0; vs greedy capture 6–0; vs checkers-lite
  (depth 7, the bounty baseline) 40 games: 23 wins, 17 draws, 0 losses.
- Protocol end-to-end: the engine client completed full games against a local
  simulated environment server (49 moves accepted, no rejections).

## One real bug found and fixed during testing

The first client loop called `/game` after every move, which started a new game
after a single move. Fixed to the standard loop: each `/move` response is the
next position, and `/game` is only called when a game ends. Verified by the
mini environment test.

## Known limits (honest)

- Draw-heavy against the baseline (17 draws in 40 games); converting endgames
  into wins is the main weakness.
- A full 24-game trial was not run locally (too slow in the Python simulator);
  total clock use is extrapolated, not measured.
- Not tested against the 125k-node or handicap levels.
- Scoring-machine speed may differ from the test machine by about ±30%.
