# checkers-engine-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jinhuiding97-cyber/checkers-engine-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jinhuiding97-cyber/checkers-engine-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong English draughts (checkers) engine in under 4 KB of Python,
built for the make.fun "strongest checkers engine in 4 KB" bounty.
`main.py` is the whole engine; it is lzma-packed (the unpacker and the
payload together are the file) and needs only the Python 3 standard
library.

This build is the 2026-12-02 submission, built from the 2026-12-01
held best: identical to the first submission except for the node
budgets described below (king value unchanged at 175).

## How it plays

- Bitboard board (three 32-bit masks: black, white, kings) with
  bit-parallel move generation; captures are forced and multi-jumps are
  generated as single moves, per OpenSpiel English draughts rules.
- Iterative-deepening PVS alpha-beta search under fixed node budgets
  (6.5k / 10k / 24k nodes by game phase, tapered late in very long
  games) — never a clock, so the same position always produces the
  same move. The endgame budget was raised from 17k to 24k nodes (and
  the opening/midgame budgets trimmed to match) so the engine searches
  deep enough to convert drawn endgames into wins.
- Transposition table (Zobrist hashing, including the 40-ply quiet and
  400-ply draw counters), killer and history move ordering, and a
  quiescence search that continues while the side to move must capture.
- Incremental evaluation: material (king = 175), advancement and
  piece-square tables (center, edges, back-rank guard), king centrality,
  and a trade bonus that rewards exchanges when ahead.

## How to run

The engine talks to the game environment over HTTP:

    MAKEFUN_ENV_URL=http://localhost:PORT python3 -P -s main.py

It fetches the game in play with `POST /game`, answers each
`your_move` with `POST /move`, and stops when the trial is done.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
