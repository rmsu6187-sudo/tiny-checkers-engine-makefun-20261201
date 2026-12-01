# tiny-checkers-engine-makefun-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rmsu6187-sudo/tiny-checkers-engine-makefun-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/rmsu6187-sudo/tiny-checkers-engine-makefun-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts, OpenSpiel dialect) engine in one Python file of at most 4,096 bytes: alpha-beta search with PVS, a transposition table keyed on the position and the plies since the last capture, killer and history move ordering, a forced-capture extension, capture quiescence past the horizon, and iterative deepening under pure node budgets (never a clock), so every game replays move for move. It plays the make.fun house ladder through the env API. `main.py` is the whole engine, Python standard library only; it is the official `makefun compress` output of the readable source kept beside it.

## Run it

```sh
# the harness starts it with MAKEFUN_ENV_URL (and MAKEFUN_PROMPT_FILE) set:
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
