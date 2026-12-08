# Introduction

This book gives the maki settings to use with Inkling 2 Mini
(`thinkingmachines/inkling-2-mini`), and the bench results that each setting
comes from. The bench ran maki 0.7.4. Each config has a name, for example
G5OLS, and this book gives the full files of the config that it recommends.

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
