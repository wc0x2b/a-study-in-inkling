# Open questions

- Each config has 1 or 2 runs. A claim that one config is better than another
  needs more runs.
- The smallest set of changes to plain maki that passes `squashfs_v2` is not
  known. PLAINL (low reasoning and the `max_continuation_turns` workaround)
  passed 2 of 2 runs, in 50 and 58 minutes. G5OL passed in 6 and 18 minutes.
- PLAINH, plain maki with high reasoning as pi had, has no result yet. It is
  the fair comparison with pi.
- The effect of `failure_memory` is not clear. See [Plugins](plugins.md).
- A fix in maki should count cut turns in a row, not all turns. Then the
  `max_continuation_turns` workaround is not necessary, and maki can stop a
  model that loops in each turn.
