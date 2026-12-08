# AGENTS.md rules

Use the `AGENTS.md` in [The config files](files.md). These are the rules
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
