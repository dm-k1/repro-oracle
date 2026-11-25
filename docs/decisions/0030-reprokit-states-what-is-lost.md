# 0030. reprokit states what is lost; the author states why

Date: 2026-11-25 · Status: accepted

## Context

- ADR 0027 gave `appendix()` a `lost` argument, pre-filled from the handler default and required
  to be non-empty.
- What is lost when only summaries are shared is a property of the test: diagnostics,
  reanalysis, fraud detection, bootstrap intervals and so on. Each handler already defines it.
  Asking the author to fill it invites them to understate it, and turns a fixed fact into a
  form field.
- Why the raw data cannot be shared is the author's own situation. reprokit cannot know it and
  should not suggest or rank reasons.

## Decision

1. **`lost` is not an argument.** It is not taken by `appendix()`, `sufficient_stats()` or the
   app. reprokit fills it from the handler. Every handler's `lost` must be non-empty, and the
   registry validates this when a handler is registered.
2. **`sharing_reason` stays required** in `appendix()`, in the author's own words. reprokit does
   not offer preset reasons, defaults or wording that motivates not sharing. An empty or missing
   reason is refused with `abort_impossible()`.
3. The sufficient_stats object holds the handler's `lost`. Its print and the appendix show it as
   reprokit's statement, not as the author's.

## Consequences

- Amends ADR 0027 point 2 and the plan §5.5 `appendix()` row.
- The reprokit CLAUDE.md rule becomes: every handler has a non-empty `lost`, and `appendix()`
  requires `sharing_reason`. The validators are not weakened.
- The app drops its "what is lost" input and shows reprokit's list read-only. The reason input
  stays required, as a free-text field with no suggested reasons.
