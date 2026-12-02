# tiny-checkers-engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/LFYYYDSNB/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/LFYYYDSNB/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A 4 KB checkers (English draughts) engine in a single Python file, built for the
[make.fun bounty "The strongest checkers engine in 4 KB of Python"](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Engine

- `main.py` — the submission engine: **3,732 / 4,096 bytes**, Python 3.13 standard
  library only, single file, deterministic (fixed node budgets, no clock, no
  randomness).
- Search: negamax + alpha-beta + transposition table + iterative deepening +
  capture quiescence. Evaluation: material (man 100, king 180) + positional
  tables + endgame bonus. Node budget adapts to piece count (12k / 18k / 30k).

## Local test results

- Move generator cross-validated 300/300 random positions against an
  independent 8x8 generator; perft(1)=7, perft(2)=49, perft(3)=302.
- vs random: 6–0. vs greedy capture: 6–0.
- vs checkers-lite (depth 7, the bounty baseline): 40 games, **23 wins, 17 draws,
  0 losses**.
- ~0.19s per move, well inside the 10s/move and 360s clock limits.
- Full test log: `REPORT.md`. AI build session record: `TRANSCRIPT.md`.

## License

MIT. See `LICENSE`.
