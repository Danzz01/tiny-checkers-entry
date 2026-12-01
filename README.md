[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Danzz01/tiny-checkers-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Danzz01/tiny-checkers-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers entry

A checkers engine in 4 KB for make.fun `tiny-checkers-01-run-20261201`.

`main.py` is the whole engine, packed with the kit's `makefun compress`
(LZMA stub, `makefun-compress/v1`) from the readable source `engine.py`.
It plays every game through the env at `MAKEFUN_ENV_URL`.

Engine: 32-square bitboards, negamax alpha-beta under a fixed 32,000-node
budget per move (never a clock), quiescence on forced captures, a small
transposition table, iterative deepening, and evaluation on material
(man 100, king 155), piece-square terms and mobility. It models the
40-ply no-capture draw in search, so a won position is pushed toward a
capture and a lost one toward the draw. No randomness, no model calls.

License: MIT. See LICENSE.
