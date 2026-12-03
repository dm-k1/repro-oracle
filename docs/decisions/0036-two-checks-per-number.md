# 0036. Two checks per reported number: from the descriptives, and against the other results

Date: 2026-12-03 · Status: accepted (amends 0010, point 2)

## Context
- `check_reported()` gives each reported number one status. *verified* means recomputed from
  descriptives (n, M, SD, r) by a single relation; *coherent* means it fits, but only as an input
  or through reported test statistics.
- So in a Welch t test with n, M, SD, t, df and p reported, t and df are verified but p is only
  coherent: p is checked against the reported, rounded t and df, never recomputed from n, M and
  SD. A reported statistic blocks the chain: the engine only uses a derived t when t is not
  reported, and a relation with a reported t, F or χ² as input never counts as from the
  descriptives.
- The app's explanation of *coherent* ("used only as an input") is wrong for p in that case.
- Readers ask two different questions, and one status mixes them: *do the reported results follow
  from the descriptives?*, and *do the reported results agree with each other?* A number can pass
  one and fail the other, and the reader should see which, and why.

## Decision
1. **Two checks.** Every reported number is checked in two ways where possible, and each is
   reported separately:
   - **A, from the descriptives.** The number is recomputed from the reported descriptives
     (n, M, SD, r, and per-cell or per-variable versions of them), through chains where needed:
     p from the t that n, M and SD give and the df that n (and SD, for Welch) give. A reported
     test statistic is never an input in this check.
   - **B, against the other results.** The number is checked against the other reported
     results by the relations that use at least one reported number that is not a descriptive:
     p from the reported t and df, d from the reported t and n, F from the reported R².
   A relation is in A when all its inputs are descriptives or derived from them in A, and in B
   otherwise. Sample sizes count as descriptives. No handler declares this by hand.
2. **Chains are sound per choice.** A derived intermediate (t from n, M, SD) is computed separately
   for each value of the choice it depends on (Student or Welch, SS type), not as a hull over all of
   them, so the shared-choice rule (one test, level and tail for all relations) still applies across
   both checks. Intervals are only ever widened by chaining, so a correct paper cannot fail
   because of it.
3. **Per-number results.** `check_reported()$numbers` keeps `quantity`, `reported`, `status` and
   `checked_against`, and adds per check (`descriptives_*` and `results_*`):
   - the outcome: holds, fails, not reproducible (only a convention relation that cannot falsify
     fails), unconfirmed (a relation exists but an input is missing), or NA (no relation);
   - the relations used (with the chain), or which number is needed;
   - the recomputed range, so a failure says what the other numbers give ("n, M, SD give 0.80
     to 0.84").
4. **Overall status.** *verified* when check A holds for the number; *coherent* when only check B
   holds; *inconsistent* when either check fails (or no single choice of test, level and tail fits
   both); *not reproducible*, *unconfirmed* and *not checkable* as before. `consistent` is still
   "no number inconsistent".
5. **Display.** The printed result and the app show one row per number with a column per check:
   a mark, and the reason, including the recomputed range when it fails. The app keeps the
   overall verdict, the counts and the status help, and the help text explains the two checks.
6. Mediation's indirect effect (a·b against the reported paths) is a check B.

## Consequences
- + Every number that can be recomputed from the descriptives is: p, CIs and effect sizes reached
  only through a chain are now verified, not just coherent.
- + A disagreement is located: "does not follow from the descriptives" and "does not fit the
  reported t and df" are different findings, and each says what the other numbers give.
- − Check A adds failures a paper can trigger (a p that fits t but not the descriptives), so the
  false-positive gate (`inst/validation/check-false-positives.R`) must pass again before release,
  and the planted-errors detection rate is re-measured.
- − `$numbers` gains columns; the tests and documentation that pin statuses change. Nothing has
  been released.
- − More evaluation per check (one chain per choice value); the gate's runtime is re-measured.

## Implementation notes
- A sample size implied from df counts as a reported result, not a descriptive: with only r, df
  and p reported, p is coherent in check B and check A is unconfirmed (needs n).
- A relation can run in both layers, so relations are keyed `layer:relation`.
- Check A runs once per joint choice of the kinds that intermediate numbers depend on (Student
  or Welch for t and df); a relation that does not run in every choice is dropped from all.
- Re-measured: false-positive gate 0 false positives; planted-errors pooled large-mean-error
  detection 91.8% to 93.2%, lowest test 76.5% to 81.7%. The planted-errors oracle now models the
  chain from the descriptives (t, F, goodness-of-fit table to p).
