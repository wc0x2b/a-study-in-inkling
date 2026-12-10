# AGENTS.md rules

Use the `AGENTS.md` in [Config files](files.md). These are the rules
that the bench results support.

## Do not tell the model to ask you

In an unattended run (`maki -p`), the rules "wait for go" and "ask me" made the
model stop and ask, and this ends the run. The `AGENTS.md` says:

> No one can answer questions during this task. Do not stop to ask.

and, for choices:

> If you need a choice, pick the option that the task and the code support
> best, and say why.

opencode also reads `~/.claude/CLAUDE.md`. If that file has rules of this
type, set `OPENCODE_DISABLE_CLAUDE_CODE` for an unattended opencode run.

## Connect a new module first

> For a new module, first connect it to the crate: add the `mod` line, the
> feature, and a `mod.rs` that is almost empty. Run `cargo check`. Then add the
> code one file at a time, and run `cargo check` after each file. `cargo check`
> does not compile a file that no `mod` line names.

This rule has the largest measured effect of the `AGENTS.md` rules.

In each of the 6 stalled runs that the bench checked, `lib.rs` had no
`mod v2` at the end. The model copied the v3 module or wrote up to 2500 lines
in `backhand/src/v2/`, but `cargo check` did not compile them and gave no
errors.
Thus the model checked the code by eye: it read the C reference and the v3
code again, filled the window, compacted, and read them again. In each of the
4 passing runs that the bench checked, the model added `mod v2` and the `v2`
feature, ran `cargo check`, and then fixed compiler errors until the tests
passed.

| Config | Runs | Passed | Time |
|---|---|---|---|
| G5OLR (G5OL and the cut-turn workaround) | 1 | 0 | stopped at 41 min, no build |
| G5OLM (G5OLR on upstream maki main) | 1 | 0 | stopped at 41 min, no build |
| G5OLW (G5OLR and this rule) | 4 | 4 | 13, 14, 15 and 20 min |
| PLAINL (plain maki, low reasoning) | 2 | 2 | 50 and 58 min |
| PLAINLW (PLAINL and this rule) | 4 | 3 | 18, 21 and 91 min |

The fourth PLAINLW run had no `mod v2` at 172 minutes. Thus the rule alone
does not always work, and the `crate_guard` plugin enforces it. See
[Plugins](plugins.md).

## Work in small steps

> Your context window is small. Read at most 3 files, or parts of files, then
> write code and run `cargo check`.

> Keep the facts that you will need again, for example struct fields, sizes and
> line numbers, in the `notes` tool.

These rules stop the cycle of reading, compacting and forgetting. They work
with the notes tool. The small-steps rule alone (M2, on plain maki) failed 2 of
2 runs.

## Write code in parts

> Do not write a whole file in your reasoning. [...] Plan in a few lines, then
> write the code with a tool.

> Write a long file in parts of 150 lines or fewer, and run `cargo check` after
> each part.

The model wrote whole files in its reasoning, and the output limit cut those
turns. Code in a cut turn is lost.

## Check before the end

> Read the task again. For each requirement in it, run a test or command that
> shows it is met.

This rule is part of G5, and all G5 variants with reasoning on passed. The
bench did not test it alone.

## A rule that did not make runs faster

In the runs that passed, 80% of the tool calls read files, and most runs read
until 85 to 90% of their calls. LIVEC is LIVE2 with this rule:

> When the task names existing code as the model for new code, copy those
> files first [...]. Then change the copy where the reference differs. Let the
> compiler errors and the tests show what to change next, and read only the
> parts of the reference that an error is about.

LIVEC passed in 10 and 93 minutes, and LIVE2 in 7 and 10. In the 93-minute
run, the output limit cut 26 turns. Do not use this rule.
