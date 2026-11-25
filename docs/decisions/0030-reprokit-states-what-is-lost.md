# 0030. reprokit states what is lost; the author may state why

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
2. **`sharing_reason` is optional and belongs to `appendix()` only.** `sufficient_stats()` does
   not take or store it. In `appendix()` it is the author's own words. reprokit offers no preset
   reasons, defaults or wording that motivates not sharing. If it is missing or empty, `appendix()`
   still writes the appendix, gives an R warning that no reason was stated, and the appendix
   says "Reason for not sharing the raw data: not stated by the author."
3. The sufficient_stats object holds the handler's `lost`. Its print and the appendix show it as
   reprokit's statement, not as the author's.

## Consequences

- Amends ADR 0027 point 2 and the plan §5.5 `appendix()` row.
- The reprokit CLAUDE.md rule becomes: every handler has a non-empty `lost`, and a missing
  `sharing_reason` gives a warning and is stated as missing, never filled in. The validators are
  not weakened.
- The app drops its "what is lost" input and shows reprokit's list read-only. The reason input is
  an optional free-text field with no suggested reasons. Leaving it empty shows reprokit's warning
  next to the download. This replaces the app rule "a reason is required".
