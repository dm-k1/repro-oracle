# 0027. One share verb, one check verb

Date: 2026-11-25 · Status: accepted

## Context

- Before the v1 tag, reprokit exported 18 functions. Sharing went through triage(),
  sufficient_stats(), reproduce() and appendix(), and checking through check_reported() plus six
  per-test wrappers. Only `lm` was accepted as a model.
- Users found this hard to follow. Their mental model has four parts:
  - a reference that says what each test needs (coverage_table());
  - one function that tells an author, for their own analysis, whether summaries can make it
    reproducible and what to publish;
  - one function that writes the appendix from the author's model;
  - one function a reader uses to check a published result.
- ADR 0026 (sharing from fitted results) was accepted but not built. It belongs in this redesign.
- Internally, checking evaluates the handlers' relations on intervals, because printed numbers are
  rounded. reproduce() computes exact values with each handler's own formulas. These are two
  implementations.

## Decision

1. **`sufficient_stats(x, ..., threshold = 5)` is the author's verb.**
   - `x` can be any of these:
     - a model or result: lm, aov, chisq.test, or t.test / cor.test together with `data`;
     - a formula with `data` and `test`.
   - It never errors on the verdict. It returns a `reprokit_sufficient_stats` object holding:
     - the verdict and its reasons;
     - what must be published;
     - the default "what is lost";
     - the summaries, when they suffice.
   - Its print narrates. `triage()` is no longer exported: its logic is internal and
     sufficient_stats() wraps it.
2. **`appendix(x, ..., sharing_reason, lost, choices = list())` writes the appendix.**
   - `x` is a model or result as above, or a sufficient_stats object. The object is needed for
     tests that have no single model, such as mediation.
   - It calls sufficient_stats() itself. If summaries do not suffice, it refuses and gives the
     narration.
   - `sharing_reason` and `lost` move here, because this is where something is published. `lost`
     must be non-empty and is pre-filled from the handler default.
3. **`reproduce(x, ...)` recomputes exact results.** It takes a sufficient_stats object, a model
   or result, or a formula with data.
4. **`check_reported(test, ...)` is the reader's verb.**
   - `test` uses the vocabulary of `sufficient_stats(test=)`, plus `"lm"` and `"mediation"`.
   - The per-test wrappers check_t, check_r, check_F, check_chisq, check_lm and check_mediation
     are no longer exported. They become internal, and their argument handling is kept.
   - The range engine is unchanged.
5. **Model input follows ADR 0026's rules:**
   - aov routing;
   - chisq.test through the χ² counts path;
   - t.test and cor.test with `data`;
   - choices read from the result;
   - the 1e-8 match check;
   - `meta$route`.

   This ADR supersedes only ADR 0026's interface parts.
6. **Still exported:** coverage_table(), conventions(), verdicts(), handlers(), quantity_names(),
   new_sufficient_stats() and is_sufficient_stats().

## Consequences

- This is a breaking change against the unreleased 0.1.0 tree. Nothing was published, so the
  version stays 0.1.0 and NEWS describes the final API only.
- Every call site in the tests, vignettes, README and validation scripts changes. All validation
  is re-run and re-recorded.
- **Post-v1, not built:**
  - one shared set of formulas for the range engine and reproduce();
  - check_reported() given an appendix's summaries, comparing reproduce() output with the printed
    numbers within rounding.

## Amendment (2026-11-25)

Point 3 is amended by `0029-reproduce-is-internal.md`: `reproduce()` is not exported.

Point 2 is amended by `0030-reprokit-states-what-is-lost.md`: `lost` is not an argument; reprokit fills it from the handler. `sharing_reason` is optional and belongs to `appendix()` only; when it is missing, `appendix()` warns.
