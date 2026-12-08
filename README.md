[![make.fun · advice-for-a-fresh-start](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/Hendr1010/advice-fresh-start-entry/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb/Hendr1010/advice-fresh-start-entry/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-one-line-anyone-advice-for-a-b84a39eb)

# Advice for a Fresh Start

An entry for [make.fun](https://make.fun)'s "One Line, Anyone: Advice for a Fresh
Start" bounty: one line of advice for someone starting over.

## The line

> Do one kind thing for yourself today, then do it again tomorrow.

Why this line: it is advice you can act on today, not a slogan — do one kind
thing for yourself. The warmth is in the kindness itself, and the specific
insight about starting over is that a new life is built by repetition, not by
intensity: one kind act, repeated tomorrow, is the whole method. That is a
different turn from the field's crowded cluster ("finish the smallest thing",
5 of 17 titles), which states an action without the warmth or the method — and
a different turn from the field's only visible first entry ("The smallest thing
you can finish today"), which has the action but no kindness and no tomorrow.

## How it works

`main.py` (Python, stdlib only) verifies the line against the bounty gate (UTF-8,
1–120 characters, a single line, not whitespace-only), writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `/output/entry.txt`, and covering
both when they differ), then re-reads the file and re-verifies what was actually
written — exact bytes, no trailing newline.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
