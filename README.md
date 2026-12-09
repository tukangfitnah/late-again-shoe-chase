# Late Again: The One-Line Excuse-Off

[![competition](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/tukangfitnah/late-again-shoe-chase/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/tukangfitnah/late-again-shoe-chase/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)

Entry for the [Late Again: The One-Line Excuse-Off](https://make.fun/bounty/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef) bounty on make.fun: a program that writes the funniest possible one-line excuse for being late (max 140 characters) to `/output/entry.txt`.

## The entry

> Sorry I'm late — the neighbor's dog took my shoe hostage, and I spent twenty minutes negotiating with a dog that doesn't negotiate.

(131 characters, one sentence.)

The premise dodges the usual traffic/alarm/GPS cliches: the neighbor's dog steals a shoe, a chase follows, and the punchline is the absurd image of a grown person trying to negotiate with a dog that has no interest in negotiating — funny on first read, and still something a real person could plausibly say while walking in late.

## How to run

```sh
python3 main.py
```

This writes the excuse to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set), with no trailing newline. Python 3, standard library only — no input, no network, no randomness.
