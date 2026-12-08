# Plugins

Load `loop_guard`, `failure_memory` and `session_notes`. Do not load
`destructive_guard`, `verify_guard`, `ask_file` or `orchestrator` for this
model.

The three plugins are in the
[maki-local-models](https://github.com/wc0x2b/maki-local-models) package. The
`init.lua` in [Config files](files.md) installs it from GitHub with this
line. Start the maki TUI one time to approve it:

```lua
maki.pack.add({ "https://github.com/wc0x2b/maki-local-models" })
```

## session_notes

This plugin gives the model a `notes` tool. The notes stay when a compaction
replaces the context. It has the largest measured effect of the plugins:

| Config | Runs | Passed | Tool calls | Time |
|---|---|---|---|---|
| G5OL (with notes) | 2 | 2 | 180 and 185 | 6 and 18 min |
| G5OLN (no notes) | 2 | 2 | 544 and 901 | 24 and 45 min |

Without the notes tool, the runs used 3 to 5 times as many tool calls.

The main cause of failed runs was a cycle: the model reads the C reference,
fills the window, compacts, loses what it read, and reads it again. Failed
runs compacted every 1 to 2 minutes and used 45 to 63% of their tool calls on
the C reference. G5 used 21%. The notes keep the struct fields, sizes and line
numbers through each compaction.

The maki-local-models package has a newer `session_notes` than the G5OLS
runs used:

- In G5OLS, the limit was 4 KB, only the error gave it, and the tool refused
  notes over the limit.
- In the package, the limit is 16 KB, the tool description gives it, and notes
  over the limit are cut and saved.

The changes came from runs by hand of the G5O config. In one run, the model
wrote 60 to 70 KB of notes in one call, its turn ended in the middle of the
call, and the call failed. In another, the tool refused 12 KB of notes, and
maki compacted before the model could send them again. No scored run on
`squashfs_v2` used the newer tool.

## loop_guard

This plugin blocks the third call with the same input since the last file
edit, and gives the earlier result back. Use `halt_scope = "repeats"`, so that
a block stops only the repeated call. A halt that stops all tools made the
model stop and ask, and this ends `maki -p`.

Two fixes from round 13 are necessary. The current maki-local-models
package has both:

- The guard lifts its blocks after a compaction and after a shell edit. Before, it blocked reads that the model had to make again, up
  to 38 times in one run.
- A block gives the earlier result back. Before, one run made the
  same two blocked calls 180 times.

## failure_memory

This plugin keeps the newest failed tool results in full when maki compacts,
so the summary can say why each attempt failed. `init.lua` also sets
`compaction_instructions` and `post_compaction_instructions`, which tell the
summary to list each failed fix and tell the model not to try those fixes
again.

The evidence for this plugin is weak:

| Config | Runs | Passed | Tool calls | Time |
|---|---|---|---|---|
| G5OLS (with failure_memory) | 2 | 2 | 216 and 475 | 13 and 25 min |
| G5OLF (no failure_memory) | 2 | 2 | 507 and 332 | 31 and 18 min |

At each of the 9 compactions of G5OLS, the plugin kept 2 to 4 of 15 to 31
failed results. The first G5OLF run repeated one `grep` 200 times and another
61 times. Keep the plugin until more runs show a difference.

## destructive_guard and verify_guard

These plugins never acted in the G5O and G5OL runs. G5OLS passed without them,
so the config in this book does not load them.

## ask_file and orchestrator

In G6, which is G5 with `ask_file`, the model did not call `ask_file`, and the
run stopped at 157 minutes with 56 compactions. The `orchestrator` plugin has
no round 13 result on `squashfs_v2`.
