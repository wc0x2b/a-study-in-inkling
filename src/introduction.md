# Introduction

This book gives the maki settings to use with Inkling 2 Mini
(`thinkingmachines/inkling-2-mini`), and the bench results that each setting
comes from. The bench ran maki 0.7.4. Each config has a name, for example
LIVE2, and this book gives the full files of the config that it recommends.

## The bench task

Round 13 of the bench ran Inkling 2 Mini on OpenRouter with a 128K context
window, the size of the work GPUStack server. The `squashfs_v2` task adds
squashfs v2 read support to backhand. The prompt names only the two C files of
the sasquatch reference, so the model must find the structs and line numbers
itself. A run passes when all 6 hidden tests and `cargo clippy -- -D warnings`
pass. [The bench prompt](prompt.md) gives the full prompt and command.

## How much the results show

Most configs have 1 or 2 runs, and two runs of one config can differ a lot.
For example, pi with no config wrote no code in 45 minutes in one run, and
passed in 51 minutes in the next. Thus each recommendation is the best result so
far. The runs do not measure the size of a difference.

## Summary of the results on squashfs_v2

The runs of 9 and 10 December came after the earlier runs, and they found the
main cause of stalled runs: the model wrote a new module and did not add its
`mod` line to the crate root. Thus `cargo check` did not compile the new code
and gave no errors. See [AGENTS.md rules](agents-md.md).

| Config | Runs | Passed | Time |
|---|---|---|---|
| LIVE2 (G5OLS, the `mod` line rule and `crate_guard`) | 2 | 2 | 7 and 10 min |
| G5OLW (G5OLR and the `mod` line rule) | 4 | 4 | 13, 14, 15 and 20 min |
| G5OLG2 (G5OLR and `crate_guard`) | 2 | 2 | 7 and 31 min |
| LIVEN (LIVE2 without loop_guard and failure_memory) | 2 | 2 | 15 and 18 min |
| PLAINLW (PLAINL and the `mod` line rule) | 4 | 3 | 18, 21 and 91 min |
| G5OLR (G5OL and the cut-turn workaround) | 1 | 0 | |
| G5OLM (G5OLR on upstream maki main) | 1 | 0 | |

The earlier runs:

| Config | Runs | Passed | Time |
|---|---|---|---|
| G5OL (G5O, low reasoning) | 2 | 2 | 6 and 18 min |
| G5OLS (G5OL without destructive_guard and verify_guard) | 2 | 2 | 13 and 25 min |
| G5OLF (G5OLS without failure_memory) | 2 | 2 | 31 and 18 min |
| G5OLN (G5OL without the notes tool) | 2 | 2 | 24 and 45 min |
| G5OM (G5O, medium reasoning) | 1 | 1 | 50 min |
| G5O (high reasoning) | 1 | 1 | 72 min |
| PLAINL (no config, low reasoning, cut-turn workaround) | 2 | 2 | 50 and 58 min |
| PLAINX (no config) | 3 | 0 | |
| M2 (one AGENTS.md rule) | 2 | 0 | |
