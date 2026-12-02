---
name: benchmark-checklist
description: Validate a measured speedup, regression, latency or throughput claim before using it to choose a change. Check what ran, what the timer measures, failures, the limiter and end-to-end relevance.
---

# Benchmark Checklist

Write the claim and the decision it would change before running the comparison.
Read the measurement code. Identify the timed region, counted and excluded work,
clock and unit. A requested rough estimate can use one labelled run, but still
check successful execution and completed work.

## Validate the comparison

- Identify the limiting resource or code path from a profile or counters. Profile
  separately when instrumentation changes timing. Check whether the load generator
  becomes the limiter.
- Match realistic inputs, concurrency, versions, release settings, transaction
  boundaries and cache conditions. Tune each option for its intended use before
  choosing between implementations.
- Check host load with available platform tools. Alternate or randomize sides to
  reduce warmup and drift. Choose repetitions and a noise threshold appropriate to
  the decision, and report their count and spread.
- Count failures, timeouts, rejected operations and retries. Verify correct outputs.
  Confirm that intended work completed inside the timed region.
- Check physical and algorithmic bounds. A change to a small part of a request
  cannot save more time than that part consumed. Investigate results beyond the bound.
- Measure the user-visible path alongside a microbenchmark. Keep acceptance and
  completed work equivalent across variants.

For agent sessions, use recorded triggers to distinguish interactive requests from
scheduled monitoring. Pair full session, turn and call identities. Preserve missing,
duplicate, interrupted and incomplete observations. Compare request-to-result time
with reported execution time and available approval, delivery and host suspend/resume
events. A gap does not identify its cause. Concurrent lifetimes and call counts alone
do not establish a blocking dependency or serial execution.

Report the outcome as faster, slower, no measurable difference or inconclusive.
Keep units, workload, repetitions, spread, failure counts and observed limiter
with the result. State unavailable evidence. A localized improvement establishes
only its measured scope. Retain raw runs and use matched workloads before
attributing a whole-session improvement to a change.

Adapted from pstack’s [benchmark-checklist](https://github.com/cursor/plugins/tree/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/benchmark-checklist), [principle-explain-the-number](https://github.com/cursor/plugins/tree/43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9/pstack/skills/principle-explain-the-number) by Lauren Tan. See [MIT license](../correct/LICENSE).
