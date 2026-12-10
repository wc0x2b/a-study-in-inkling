# Open questions

- Each config has 1 or 2 runs. A claim that one config is better than another
  needs more runs.
- The smallest set of changes to plain maki that passes `squashfs_v2` is not
  known. PLAINL (low reasoning and the `max_continuation_turns` workaround)
  passed 2 of 2 runs, in 50 and 58 minutes. PLAINLW, PLAINL with the `mod`
  line rule, passed 3 of 4. PLAINLG, PLAINLW with `crate_guard`, passed 1 of 2.
  The other PLAINLG run and one PLAINLW run ended when the OpenRouter credits
  ran out, at 168 and 172 minutes.
- The same config can give different results on different days. G5OL passed
  in 6 and 18 minutes on 6 December. On 9 December, G5OLR, which is G5OL with
  the cut-turn workaround, stalled, and so did G5OLM, the same config on
  upstream maki main. A turn took about 2 seconds
  on 6 December and 6 seconds on 9 December. OpenRouter does not say which
  server ran a request.
- PLAINH, plain maki with high reasoning as pi had, has no result yet. It is
  the fair comparison with pi.
- The effect of `failure_memory` is not clear. See [Plugins](plugins.md).
- A fix in maki should count only the cut turns in a row. Then the
  `max_continuation_turns` workaround is not necessary, and maki can stop a
  model that loops in each turn.
