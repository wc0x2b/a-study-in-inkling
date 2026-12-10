# Config files

These are the three files of the config. Put them in `~/.config/maki/`.

## AGENTS.md

This is the `AGENTS.md` of LIVE2: the one of G5OLS, with the `mod` line rule
first in "Work in small steps". The first section has the
rules of one user, and you can change it. [AGENTS.md rules](agents-md.md) gives
the reasons for the other rules.

```markdown
# How to work with me
- Keep replies short. Give the answer first.
- Do one thing at a time. Before a long task, give a plan of 3 bullets or fewer, then start it.
- When you finish, say "done: X, not done: Y" and the single next action.
- If you need a choice, pick the option that the task and the code support best, and say why.

# Build and test
- Build with `just`. Test with `just quick-test`, or `just test` if it does not exist.
- The code must compile. Add tests for new code: normal and error inputs.

# Debugging
- Before you change code, write the cause you suspect in one sentence.
- Before each new attempt, write one sentence: what is different from the last attempt.
- Do not run the same tool call again after it fails. Change the input or the approach.
- No one can answer questions during this task. Do not stop to ask. If 2 fixes fail, list each attempt and its result, then try a different approach.

# Context
- Use `index` on a file before `read`. Read only the line ranges you need.
- Limit command output, for example with `| tail -50` or `| grep error`.

# Write code in parts
- Do not write a whole file in your reasoning. Your reasoning has a limit, and code in it is lost. Plan in a few lines, then write the code with a tool.
- Write a long file in parts of 150 lines or fewer, and run `cargo check` after each part.

# Work in small steps
- For a new module, first connect it to the crate: add the `mod` line, the feature, and a `mod.rs` that is almost empty. Run `cargo check`. Then add the code one file at a time, and run `cargo check` after each file. `cargo check` does not compile a file that no `mod` line names.
- Your context window is small. Read at most 3 files, or parts of files, then write code and run `cargo check`.
- Keep the facts that you will need again, for example struct fields, sizes and line numbers, in the `notes` tool. A summary can replace your context at any time, and your notes stay.

# Before you finish
- Test each error case with several bad inputs, for example empty input, input of a few bytes, and input cut at several points.
- Read the task again. For each requirement in it, run a test or command that shows it is met. Fix each one that is not met before you end.

# Rust
- Use enums instead of bools, and enums for state machines.
- Use `core` instead of `std` when possible.
- Prefer iterators.
- Comments explain why, not what.
```

## init.lua

```lua
-- The default profile is for small local models such as Inkling 2 Mini.
-- Set MAKI_PROFILE=frontier to get all tools and default output limits.
local profile = maki.uv.os_getenv("MAKI_PROFILE") or "local"

local agent = {
  -- Inkling 2 Mini can spend a full turn in one reasoning loop. A lower
  -- cap ends such a turn sooner. Maki raises it when the effort level
  -- needs more room, so providers.toml also caps the model itself.
  max_turn_output = 8192,
  -- Long sessions make Inkling 2 Mini worse, so keep failed attempts in
  -- the summary. Then it does not try them again after a compaction.
  compaction_instructions = "Keep a list of each fix that you tried and why it failed.",
  post_compaction_instructions = "Before your next attempt, read the list of "
    .. "failed fixes in the summary. Do not try a fix from that list again.",
  -- Works around a maki bug (0.7.4). maki prompts the model again after a
  -- turn that the output limit cut only while the run has had at most
  -- max_continuation_turns turns in total, 3 by default. Thus a cut turn
  -- after turn 3, often a reasoning loop, ends the run: `maki -p` exits, and
  -- the TUI waits for "continue". The setting reads as a limit on cut turns
  -- in a row, so set the total high. Then no count stops a model that loops
  -- in each turn, and the time limit of a run, or you, must stop it.
  max_continuation_turns = 100000,
}

local plugins = {}
local setup = {}

if profile == "local" then
  -- init.lua runs before maki starts its log, so a log call here is lost.
  -- Log at the first model response of each session instead. TurnStart
  -- does not fire in `maki -p`, but TurnComplete does.
  local logged_sessions = {}
  maki.api.create_autocmd("TurnComplete", {
    callback = function(ev)
      local id = ev.data.session_id
      if not logged_sessions[id] then
        logged_sessions[id] = true
        maki.log.info("MAKI_PROFILE=local is active: the small model settings apply")
      end
    end,
  })
  maki.api.create_autocmd("SessionEnd", {
    callback = function(ev)
      logged_sessions[ev.data.session_id] = nil
    end,
  })
  -- Maki starts new sessions with thinking off, and Inkling 2 Mini then
  -- reasons very little. Inkling can repeat one line in its reasoning until
  -- the output limit cuts the turn, and less reasoning gives it less room to
  -- do that. On the bench squashfs_v2 task, "low" (G5OL) passed in 6 and 18
  -- minutes, and "high" (G5O) in 72. Use /thinking to change it for one
  -- session.
  setup.always_thinking = "low"
  -- Each tool definition is sent on every turn, and a small model picks
  -- the wrong tool more often when it has more of them. These tools have
  -- a simpler tool that does the same work, or the model seldom needs them.
  plugins = {
    code_execution = { enabled = false },
    batch = { enabled = false },
    memory = { enabled = false },
    edit = { multiedit = false, edit_lines = false },
    -- A shared GPU server runs parallel requests slower, and long contexts
    -- compete for its KV cache memory.
    task = { max_concurrent = 2 },
  }
  -- A shared server can queue a request before the first byte. At the
  -- 120 s default, maki gives up and sends it again, to the back of the
  -- queue. The stream timeout resets on each chunk, so it can stay.
  setup.provider = { low_speed_timeout_secs = 300 }
  -- Long tool output pushes earlier attempts out of a small context.
  agent.max_output_lines = 300
  agent.max_output_bytes = 16384
end

setup.agent = agent
setup.plugins = plugins
maki.setup(setup)

-- destructive_guard and verify_guard are not loaded. On the bench squashfs_v2
-- task they never acted, and G5OLS passed without them in 13 and 25 minutes.
-- loop_guard, failure_memory, session_notes and crate_guard are in the
-- maki-local-models package.
maki.pack.add({ "https://github.com/wc0x2b/maki-local-models" })
```

## providers.toml

The `gpustack` provider is for a GPUStack server. The `openrouter-128k`
provider is the one that the bench used. Set the environment variables that
the comments name. The file holds no keys.

```toml
# GPUStack serves its models over an OpenAI-compatible API.
#
# Set these in your shell:
#   GPUSTACK_BASE_URL  the OpenAI-compatible URL, for example
#                      https://gpustack.example/v1-openai
#   GPUSTACK_API_KEY   your GPUStack API key
[gpustack]
display_name = "GPUStack"
protocol = "openai"
default_model = "gpustack/inkling-2-mini"
discover_models = true

# The id must be the model name that GPUStack shows. Run `maki models` to
# see it. With a different name, maki sends none of the settings below.
[[gpustack.models]]
id = "inkling-2-mini"
tier = "strong"
# Maki raises the output limit of a turn to give reasoning room, up to 60000
# tokens at "high". The model card says that Inkling can reason in long loops
# and advises an output limit. Reasoning counts against this limit.
#
# A turn gets about 60% of this limit: 16384 gave 9830 tokens a turn. The
# model writes whole files in its reasoning, and in bench round 12 (no
# limit) such turns used up to 41K tokens. In round 13, 32768 gave a turn
# 19660 tokens: squashfs got 20 cut-off turns in a row, and maki gave up.
# 65536 is the model's own limit and gives a turn about 39K.
max_output_tokens = 65536
# The 128K of the work server, which bench round 13 ran on OpenRouter. Maki
# compacts at this window less its 20% compaction buffer, at about 105K
# tokens. This also replaces the size that maki reads from the server, so a
# server limit below this makes maki compact only after the server refuses a
# request.
#
# Small models get worse long before their full window. RULER (Hsieh et al.,
# 2024) found that only about half of the long-context models it tested held
# up at 32K, and the Inkling model card reports worse results in long
# conversations. If the model gets worse late in a session, go back to 64K:
# context_window = 65536
context_window = 131072

# Maki sends no sampling settings of its own, so without these the server
# defaults apply. Greedy decoding causes endless repetition. Thinking Machines
# gives no values for Inkling, so these are the Qwen3-Coder model card values.
# `top_k` and `repetition_penalty` are vLLM extensions to the OpenAI API.
#
# Maki merges the table for the current thinking mode into the request body.
# Each maki level maps to the Inkling level of the same name. Maki `off`
# sends `none`, which lowers reasoning but does not stop it. Maki `adaptive`
# sends `high`, the Inkling default. SGLang reads `reasoning_effort` at the
# top level, and vLLM passes `chat_template_kwargs` to the chat template, so
# both are sent.

[gpustack.models.thinking_fields.off]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "none"
chat_template_kwargs = { reasoning_effort = "none" }

[gpustack.models.thinking_fields.adaptive]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "high"
chat_template_kwargs = { reasoning_effort = "high" }

[gpustack.models.thinking_fields.minimal]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "minimal"
chat_template_kwargs = { reasoning_effort = "minimal" }

[gpustack.models.thinking_fields.low]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "low"
chat_template_kwargs = { reasoning_effort = "low" }

[gpustack.models.thinking_fields.medium]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "medium"
chat_template_kwargs = { reasoning_effort = "medium" }

[gpustack.models.thinking_fields.high]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "high"
chat_template_kwargs = { reasoning_effort = "high" }

[gpustack.models.thinking_fields.xhigh]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "xhigh"
chat_template_kwargs = { reasoning_effort = "xhigh" }

[gpustack.models.thinking_fields.max]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning_effort = "max"
chat_template_kwargs = { reasoning_effort = "max" }

# Inkling 2 Mini on OpenRouter, with the 128K window of the work GPUStack
# server. The bench uses it to test the GPUStack settings. Set
# OPENROUTER_API_KEY in your shell.
#
# A [[openrouter.models]] entry cannot set context_window, because maki puts
# only the thinking keys onto a built-in provider. Thus this is a separate
# provider, and maki sends plain OpenAI requests as it does to GPUStack.
# OpenRouter takes the reasoning level as `reasoning.effort`.
[openrouter-128k]
display_name = "OpenRouter, 128K window"
protocol = "openai"
base_url = "https://openrouter.ai/api/v1"
api_key_env = "OPENROUTER_API_KEY"
discover_models = false

[[openrouter-128k.models]]
id = "thinkingmachines/inkling-2-mini"
tier = "strong"
# The same limit as the gpustack entry; see the reason there.
max_output_tokens = 32768
context_window = 131072

[openrouter-128k.models.thinking_fields.off]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "none" }

[openrouter-128k.models.thinking_fields.adaptive]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "high" }

[openrouter-128k.models.thinking_fields.minimal]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "minimal" }

[openrouter-128k.models.thinking_fields.low]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "low" }

[openrouter-128k.models.thinking_fields.medium]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "medium" }

[openrouter-128k.models.thinking_fields.high]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "high" }

[openrouter-128k.models.thinking_fields.xhigh]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "xhigh" }

# OpenRouter has no "max" level. Inkling gives xhigh and max the same 0.99.
[openrouter-128k.models.thinking_fields.max]
temperature = 0.7
top_p = 0.8
top_k = 20
repetition_penalty = 1.05
reasoning = { effort = "xhigh" }
```
