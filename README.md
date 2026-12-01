# tiny-checkers-4k

An 8x8 English draughts (checkers) engine in one `main.py` of at most 4,096
bytes, built for make.fun's "The strongest checkers engine in 4 KB of Python"
bounty (December 2026).

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mihkelpoldoja/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mihkelpoldoja/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

One file, Python 3.13 standard library only. It talks to the trial env over
HTTP at `$MAKEFUN_ENV_URL`, plays one served position at a time, and exits when
the env reports the trial is done.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 -P -s main.py
```

The engine is a negamax alpha-beta search with a transposition table,
principal-variation search, forced-capture continuation, piece-square
evaluation, history and killer move ordering, and iterative deepening under a
fixed node budget tied to the trial's clock, so every position gets the same
move on replay. `main.py` is packed from `engine.py` by `makefun compress`; the
source is kept uncommitted beside it and uploaded with the transcripts.

MIT licensed. Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201).
