[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Danzz01/tiny-checkers-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Danzz01/tiny-checkers-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers entry

A checkers engine in 4 KB for make.fun `tiny-checkers-01-run-20261201`.

`main.py` is the whole engine, packed with the kit's `makefun compress`
(LZMA stub, `makefun-compress/v1`) from the readable source `engine.py`.
It plays every game through the env at `MAKEFUN_ENV_URL`.

Engine: 32-square bitboards, negamax alpha-beta with iterative deepening,
aspiration windows, LMR, single-reply extensions, TT, history heuristic,
and forced-capture quiescence under a fixed 20,000-node budget per move
(never a clock). Evaluation uses an incrementally updated 2-perspective
16-neuron SWAR-NNUE (4 material buckets, clipped ReLU, Gen-2 trained
weights). Models the 40-ply no-capture draw in search. Stdlib only,
deterministic, no randomness, no model calls.

License: MIT. See LICENSE.
