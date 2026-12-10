# Changes that did not help

Do not use these changes with Inkling 2 Mini. Each has 1 or 2 runs on
`squashfs_v2`, and none passed.

| Change | Config | Result |
|---|---|---|
| A rule to plan first | G7 (G5 and "plan first") | Stopped at 55 min. It never wrote PLAN.md. |
| A rule to add to the plan after each read | G8 | Stopped at 81 min with no step done. |
| The `ask_file` tool | G6 | Stopped at 157 min with 56 compactions. The model did not call `ask_file`. |
| A loop of fresh sessions | RALPH | Stopped at 96 min. Step 4 of 14 was too large for one session. |
| One AGENTS.md rule on plain maki | M2 | Both runs stopped at 60 min with no code. |
| No config | PLAINX | 0 of 3 passed. Thinking was off. |
| No config, `max_continuation_turns` raised | PLAINC | Stopped at 148 min with 169 compactions and 153 cut turns. |

"Stopped" means that the run was ended by hand.

## maki PR 1939

[maki PR 1939](https://github.com/tontinton/maki/pull/1939) changes the
compaction summary to a checkpoint with a "Next action". The bench ran two
builds of it, without plugins:

| Config | Result |
|---|---|
| PLAINXP (no config) | Stopped at 24 min with 6 compactions and no code. |
| G5OLP, G5OLP2 (G5OL without plugins) | Stopped at 53 and 39 min, no build. |
| G5OLP3 (G5OLP2 with the `memory` tool on) | Passed in 97 min, with 21 compactions. |
| G5OLPF2 (G5OL and the cut-turn workaround) | Ended at 14 min: both tries of a compaction gave no summary text. |

The runs that failed did not add `mod v2`. The runs on maki 0.7.4 and on
upstream main of the same day did not add it either, so these runs do not
show an effect of the PR.
After each checkpoint, the model first read the files again to "verify the
current state", and the "Next action" moved later at each compaction.

## Other agents

| Agent | Runs | Passed | Notes |
|---|---|---|---|
| pi 1.5.2, no config | 2 | 1 | Passed in 51 min. The other run had no code at 45 min. |
| opencode 1.19.6, no config | 1 | 0 | Ended at 21 min, when a turn hit the output limit. |
