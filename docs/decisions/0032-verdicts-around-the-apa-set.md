# 0032. Verdicts around the APA set; typed numbers; synthetic data parked

Date: 2026-11-25 · Status: accepted · Amends plan §3 and ADR 0004

## Context

- Plan §3 has three verdicts: summaries suffice, synthetic data possible, and needs the raw data.
  reprokit has no synthetic route, and no handler returns `synthetic_possible`.
- For every v1 test, the summaries determine the result. Raw data is never needed for what APA
  requires. The useful distinction is whether **the numbers APA already asks for** are enough, or
  which numbers must be added.
- `coverage_table()` gives, per test, the APA set and the sufficient set. Their difference is
  empty for:
  - Pearson;
  - the independent and one-sample t tests;
  - one-way and factorial ANOVA;
  - χ² independence.

  It is non-empty for:
  - paired t: the correlation r;
  - simple regression: r (but see point 1: r is covered);
  - multiple regression: the correlations;
  - moderation: the correlations and the X·Z moments;
  - mediation: the correlations of X, M and Y;
  - goodness of fit: the H0 proportions.
- In the class assignment, students work from scenario cards that hold numbers but no data.

## Decision

1. **Three active verdicts.**
   - `apa_suffices`: the APA set reproduces the result.
   - `apa_plus_suffices`: the APA set plus the named additions reproduce it. The headline names
     each addition and says why: "If you also report r between the paired measures, the result
     becomes reproducible."
   - `needs_raw_data`: no finite set of summaries determines the result (logistic, multilevel and
     others), or the needed summaries are close to the raw data.

   **Which numbers count as covered by the APA set.**
   - A number in the sufficient set is covered if APA prints it.
   - It is also covered if an exact identity of APA numbers fixes it at the precision it would
     have if printed.
     - Example: in simple regression, r equals the standardized β and sign(b)·√R², and
       t / √(t² + df) gives it as well. Simple regression is therefore `apa_suffices`.
   - A number that APA numbers fix only roughly is an addition. Example: paired t, where t, the
     means, the SDs and n imply r only to about ±0.02.
   - A number that APA numbers do not fix at all is an addition too. Example: the predictor
     correlations in multiple regression, where β is partial and not a correlation.
   - Each handler declares which of its additions are covered and by which identity. A test
     asserts each identity.
   - The prompt for a rough addition shows the range the APA numbers imply ("r is implied between
     .60 and .64; reporting it makes the result exact"). It reuses `check_reported()`'s implied
     ranges.

   Choices to declare (Welch or Student, the d convention) are not additions. They are always
   asked for, as before (ADR 0013).
2. **Synthetic data is parked.**
   - `synthetic_possible` is removed from `verdicts()` and from the verdict logic.
   - For tests where it would apply, the advice text mentions synthetic data as an option outside
     reprokit.
   - Reviving it needs its own ADR, which first checks whether synthetic data really holds up for
     those tests (plan §13, v2).
3. **Active prompts on both sides.**
   - `sufficient_stats()` lists the additions.
   - `check_reported()` ends with one line, "Also report … to make this fully checkable.", built
     from the numbers whose relations stalled.
4. **Typed numbers.**
   - `sufficient_stats(test = , ...)` accepts reported numbers as strings, with the same
     vocabulary and parsing as `check_reported()`.
   - It returns the verdict and the additions list. It does not return summaries that can feed
     `appendix()`, because typed numbers are already rounded and cannot be recomputed exactly.
   - `appendix()` refuses such an object and says it needs a model or data.
5. Every verdict still ends with "sharing the raw data remains the standard" (APA §1.14, Ethics
   Code 8.14).

## Consequences

- `verdicts()` changes. The app uses it, and the collaborator adapts.
- Plan §3, the §4 note and §13 are updated.
- The sufficient_stats print, the README, the vignettes and NEWS change.
