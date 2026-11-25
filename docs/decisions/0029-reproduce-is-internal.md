# 0029. reproduce() is internal

Date: 2026-11-25 · Status: accepted

## Context

- ADR 0027 kept `reproduce()` exported next to the three verbs.
- Authors never need it: `appendix()` calls it to produce the reproduced numbers, and
  `sufficient_stats()` reports whether summaries suffice.
- Readers check printed numbers with `check_reported()`. Checking against an appendix's summaries is
  the post-v1 item in ADR 0027, and it will go through `check_reported()` too.
- One more export only adds to what users must learn.

## Decision

1. `reproduce()` is no longer exported. It stays as the internal exact engine, under the same name,
   and appendix(), the tests and inst/validation use it (`reprokit:::reproduce` where needed).
2. The public verbs are `sufficient_stats()`, `appendix()` and `check_reported()`. The reference
   functions and helpers in ADR 0027 point 6 stay exported.

## Consequences

- Amends ADR 0027 point 3 and the plan §5.5 table.
- The reprokit.Rmd walk-through becomes sufficient_stats(model) → appendix(model) → check_reported().
  The round trip is shown in concepts.Rmd as what appendix() does underneath, not as a user call.
