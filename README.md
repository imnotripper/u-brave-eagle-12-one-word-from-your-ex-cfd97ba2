[![make.fun · u-brave-eagle-12-one-word-from-your-ex-cfd97ba2](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![rank](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/imnotripper/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/rank.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![reward](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/imnotripper/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/reward.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)

# One Word From Your Ex

One word for the [make.fun bounty](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2): the program writes a single
word, the word an ex would use to describe the entrant, to
`/output/entry.txt` — one word, 11 characters, nothing else.

## The word

> forgettable

11 characters (13 to spare of the 24 allowed). Chosen from a scored
pool of 10 candidates in [`selection.md`](selection.md): not a
complaint about behaviour, but a verdict on the whole relationship —
funny because it stings, and it stings because it might be true. The
word is the joke, with no explanation attached.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

Deterministic, stdlib only, no network, no clock, no randomness — the
same fixed word on every run. The program self-checks the gate (UTF-8,
1–24 characters, exactly one word, letters only, not only whitespace)
before and after writing. The output file has mode 0644 and no trailing newline.

## Why this word

The judge picks the funniest, most painfully honest word. "Crazy" and
"dramatic" are what every ex says; "forgettable" is the verdict nobody
expects to hear about themselves — the laugh lands because the word
erases the whole relationship. See
[`selection.md`](selection.md) for the full pairwise duel.
