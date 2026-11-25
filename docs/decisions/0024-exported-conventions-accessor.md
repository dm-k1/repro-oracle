# 0024. Exported `conventions()` accessor

Date: 2026-11-25 · Status: accepted

## Context

- The app's share tab offers the effect-size conventions and SS types that reprokit accepts. It
  kept its own hard-coded copy of the codes, because reprokit had no exported way to list them.
- Two copies of the same list can drift apart. The app may contain no statistics (reprokit-app
  CLAUDE.md), so it should also hold no statistical vocabulary of its own.

## Decision

1. reprokit exports `conventions(handler = NULL)`. It returns a data.frame with one row per accepted
   code and the columns `handler`, `choice` (the argument name), `code`, `default` and `label`.
2. The accessor reads the same single source that reprokit's own argument validation uses. There
   is no second list inside the package.
3. Every handler that accepts a convention choice is listed. An unknown handler is refused with
   `abort_impossible()`.
4. The app takes its choices from `reprokit::conventions()` and keeps no copy.

## Consequences

- Adding a convention to a handler shows up in the app without an app change.
- Part of the 0.1.0 API (plan §5.5 lists it with the other exported functions).
