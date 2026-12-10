# Settings to use

Use the LIVE2 config: the G5O config with low reasoning, `loop_guard`,
`failure_memory`, `session_notes` and `crate_guard`, and an `AGENTS.md` rule to
add the `mod` line of a new module first. LIVE2 passed `squashfs_v2` in 7 and
10 minutes.

[Config files](files.md) gives `AGENTS.md`, `init.lua` and
`providers.toml` in full. Put them in `~/.config/maki/`. `init.lua` installs
the plugins; see [Plugins](plugins.md).

LIVE2 has four changes from G5OLS:

- `init.lua` sets `agent.max_continuation_turns = 100000`. See
  [Output limit and cut turns](output-limit.md).
- The maki-local-models package has a newer `session_notes`. See
  [Plugins](plugins.md).
- The package has `crate_guard`. See [Plugins](plugins.md).
- `AGENTS.md` has the `mod` line rule. See [AGENTS.md rules](agents-md.md).

## Profiles

`init.lua` reads the `MAKI_PROFILE` environment variable:

- `local` (the default) applies the settings for small models in this book.
- `frontier` gives all tools and the default output limits, for a large model.

At the first model response of a session, the `local` profile writes
"MAKI_PROFILE=local is active: the small model settings apply" to the maki log.
Use this line to make sure that the settings apply.

## Settings in the `local` profile

| Setting | Value | Chapter |
|---|---|---|
| `always_thinking` | `"low"` | [Reasoning level](reasoning.md) |
| `agent.max_turn_output` | `8192` | [Output limit and cut turns](output-limit.md) |
| `agent.max_continuation_turns` | `100000` | [Output limit and cut turns](output-limit.md) |
| `agent.compaction_instructions` | keep a list of failed fixes | [Plugins](plugins.md) |
| `agent.max_output_lines`, `agent.max_output_bytes` | `300`, `16384` | below |
| `plugins` | `code_execution`, `batch`, `memory`, `multiedit` and `edit_lines` off | below |
| `plugins.task.max_concurrent` | `2` | below |
| `provider.low_speed_timeout_secs` | `300` | below |

`agent.max_continuation_turns` is set in all profiles, because the maki bug
that it works around is not specific to one model.

The bench did not test the other settings in the table one at a time. They
have these reasons:

- Long tool output pushes earlier attempts out of a small context, so tool
  output is limited to 300 lines and 16 KB.
- maki sends each tool definition on each turn, and a small model selects the
  wrong tool more frequently when it has more tools. The disabled tools have a
  simpler tool that does the same work, or the model seldom needs them.
- A shared GPU server runs parallel requests more slowly, so `task` runs at
  most 2 subagents at a time.
- A shared server can hold a request in its queue before it sends the first
  byte. At the 120 s default, maki stops the request and sends it again, to
  the end of the queue.

## Provider settings

`providers.toml` has the `gpustack` provider for the work server, and
`openrouter-128k` for the bench. For each Inkling entry:

- Set `context_window = 131072`. maki compacts at this window less its 20%
  buffer, at about 105K tokens. If the model gets worse late in a session,
  try `65536`.
- Set the sampling values in each `thinking_fields` table: `temperature = 0.7`,
  `top_p = 0.8`, `top_k = 20`, `repetition_penalty = 1.05`. maki sends no
  sampling values of its own, and greedy decoding causes endless repetition.
  Thinking Machines gives no values for Inkling, so these are the values of
  the Qwen3-Coder model card.
- The model `id` must be the name that the server shows in `maki models`.
  With a different name, maki sends none of the model settings.
