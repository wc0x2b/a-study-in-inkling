# Output limit and cut turns

## Set max_continuation_turns high

Set `agent.max_continuation_turns = 100000`. This works around a bug in maki
0.7.4.

maki prompts the model again after a turn that the output limit cut only
while the run has had at most `max_continuation_turns` turns in total. The
default is 3. Thus, after turn 3, the first cut turn ends the run: `maki -p`
exits, and the TUI waits for a message. The PLAINX run on `squashfs_v2` ended
this way at about turn 900, after one turn of 32768 tokens that repeated one
line.

The G5OLPF run ended in the same way at turn 63, after 7 minutes. The model
started a 39 KB `notes` call, and the output limit cut it. The cut turn had
the start of the call as text, so maki took it as the answer and ended the
run. A cut turn with no text gets a "continue" message, so most runs went on.

The cause is in `maki-agent/src/agent/run.rs`. `num_turns` starts at 0 when a
run starts, each turn adds 1, and a cut turn does not set it back to 0.

With the workaround, no count stops a model that loops in each turn. The time
limit of the run, or you, must stop it.

## Output limit of a turn

`init.lua` sets `agent.max_turn_output = 8192`, so a turn in a reasoning loop
ends sooner. maki raises the limit when the reasoning level needs more room,
so `providers.toml` also sets `max_output_tokens` for the model.

A turn gets about 60% of `max_output_tokens`. The bench found these effects of
the limit:

- At 32768, a turn got 19660 tokens. The model wrote whole files in its
  reasoning, and 20 turns in a row were cut.
- At a 64K output limit with the default `max_continuation_turns`, maki
  stopped the PLAIN run after 3 cut turns, at 22 minutes.
- opencode ends a run after one cut turn.

## Long sessions

The model gets worse in long sessions. In PLAINC, none of the 1064 turns in
the first 60 minutes was cut. In minutes 60 to 90, 30 of 260 turns were cut.
After 90 minutes, all 123 turns were cut. Each cut turn costs up to 32K output
tokens. If a run goes past 60 minutes, look at it, and start a new session if
most turns are cut.
