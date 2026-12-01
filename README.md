# tiny-checkers

An 8x8 English draughts (checkers) engine in a single `main.py` of at most
4,096 bytes, built for make.fun's "The strongest checkers engine in 4 KB of
Python" bounty (December 2026).

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

One file, Python 3.13 standard library only. It talks to the trial env over
HTTP at `$MAKEFUN_ENV_URL`, plays one served position at a time, and exits
when the env reports the trial is done.

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 -P -s main.py
```

The engine is a negamax alpha-beta search with forced-capture continuation,
piece-square evaluation, history and killer move ordering, and iterative
deepening under a fixed node budget, so every position gets the same move on
replay. `main.py` is packed from `engine.py` by `makefun compress`; the source
is kept uncommitted beside it and uploaded with the transcripts.

MIT licensed.
