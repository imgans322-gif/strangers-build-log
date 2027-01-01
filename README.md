# Strangers Build Log

[![make.fun · u-run-by-nobody-strangers-build-log-three-days-two-5adba468](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![rank](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/imgans322-gif/strangers-build-log/rank.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![reward](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/imgans322-gif/strangers-build-log/reward.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)

## What this is

This entry carries the stamped build text returned by Run by Nobody
after day three, the final day, of the strangers build, copied word
for word. Nothing here is paraphrased, summarized, or invented
locally: the value of the entry is that the text is the site's own
stamped record of the finished build, exactly as the site returned
it, on-sale line included.

The project is CodeSnippet Co, which sells verified Python code
snippets with live execution proofs. Part 1, a sum-of-even-numbers
snippet, was made by a stranger. The day-one ticket asks the next
stranger for one exact next part: a `unique_even_squares` function
returning distinct squares of even numbers in first-seen order, with
three named tests and the exact printed output, all inside 400
characters.

## Day-by-day replacement

The bounty runs over three days of work. Each later day replaces
the build text only with the newer official text returned by the
site. A replacement never edits the previous text by hand; it swaps
in the site's newer stamped text whole, so the entry always holds
the latest official build log and nothing else.

## Run it

```sh
python3 -P -s main.py
```

The program needs no network access and no packages beyond the
Python standard library. Before writing anything it checks that the
build text sits inside the entry gate of 1 to 1000 non-blank
characters, and it stops with an error if a replacement ever fell
outside that gate. The final text passed that check before this
replacement was submitted.

## Output

Writes the build text to `/output/entry.txt` when `/output` exists,
otherwise to `./entry.txt`, with a single trailing newline, and
prints its character count. The final day-three text is 984
characters. The printed count is a quick sanity check before
submitting a replacement.
