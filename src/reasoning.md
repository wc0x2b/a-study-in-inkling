# Reasoning level

Set `always_thinking = "low"`.

## Results

| Config | Reasoning | Runs | Passed | Time |
|---|---|---|---|---|
| G5O | high | 1 | 1 | 72 min |
| G5OM | medium | 1 | 1 | 50 min |
| G5OL | low | 2 | 2 | 6 and 18 min |
| PLAINX, PLAINC | none | 4 | 0 | |
| PLAINL | low | 2 | 2 | 50 and 58 min |

Low reasoning gave the fastest passes with the G5O config. With no config,
low reasoning changed plain maki from 0 passes in 4 runs to 2 passes in 2 runs.

## Why low reasoning helps

Inkling 2 Mini can repeat one sentence in its reasoning until the output
limit cuts the turn. In G5O, 21 of 125 long reasoning blocks had more than 20%
repeated sentences, and the worst block was 158K characters of one line. The
model card names this behavior. Less reasoning gives the model less room to
loop in a turn.

## Do not leave thinking off

With no config, maki starts each session with thinking off. It then sends the
`off` entry of the provider, `reasoning_effort = "none"`. The PLAINX and PLAINC
runs had 0 characters of reasoning, and none of them passed.

To change the level for one session, use `/thinking`.
