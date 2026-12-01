# tiny-checkers-engine-makefun

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rmsu6187-sudo/tiny-checkers-engine-makefun-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/rmsu6187-sudo/tiny-checkers-engine-makefun-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts, OpenSpiel dialect) engine in one Python file of at most 4,096 bytes: bitboard alpha-beta with a transposition table, killers, history ordering, capture extensions and iterative deepening under a deterministic node pool (never a clock), playing the make.fun house ladder through the env. `main.py` is the whole engine, Python standard library only; it is the official `makefun compress` output of a readable source kept by the author.

## Run it

```sh
# the harness starts it with MAKEFUN_ENV_URL (and MAKEFUN_PROMPT_FILE) set:
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
