# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sunney198505-netizen/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sunney198505-netizen/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 3,032-byte Python checkers engine: bitboard alpha-beta, transposition table, capture quiescence, ~865 Elo in local practice trials. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty, $250 in USDC.

`main.py` is the whole engine (Python 3.13 stdlib only, deterministic, fixed node budgets — no clock, no randomness, no model calls). It talks to the make.fun env over HTTP: asks for the game in play, searches, and posts moves like `c3d4` or `a3c5e7`.

Design in a few lines: 32-square bitboards; iterative deepening to depth 12 with a fixed node budget per position (4k opening, 12k middlegame, 10–30k endgame); PVS + transposition table + killers + history; capture-only quiescence (no stand-pat); eval = material (man 100 / king 175) + piece-square tables + trade bonus + quiet-leaf mobility; mandatory captures and multi-jumps handled exactly, kings stay kings, men crown and stop.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref={referral_code}&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
