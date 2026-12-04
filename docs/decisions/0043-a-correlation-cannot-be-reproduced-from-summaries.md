# 0043. A correlation cannot be reproduced from summary statistics

Date: 2026-12-04 · Status: accepted (amends 0004 and 0032 for Pearson, 0036's "verified" for numbers that rest on a
correlation, and the v1 scope in the plan)

## Context
- reprokit gives the Pearson correlation the verdict "APA set suffices". Its reason reads "n, M and
  SD of both variables, and r determine the reported results exactly". M and SD play no part, and
  the one summary that does the work, r, is the result itself. r is a function of the paired
  values (their cross-products). No summary statistic simpler than r gives it back, and papers do
  not print the covariance.
- In the check, r counts as a descriptive (`descriptive_quantities()`), so t, p and both CI bounds
  come out "verified" (recomputed from the descriptives) and r "coherent". For Pearson this is
  circular: the number they are recomputed from is the reported result.
- The plan counts correlations as basic descriptives (APA §6.43 lists them with means, SDs and
  sample sizes). For the other tests that holds, and it shows a pattern across the v1 tests:
  - independent and one-sample t, one-way and factorial ANOVA, χ²: n, means, SDs or counts
    reproduce the result; the APA set suffices;
  - paired t: the result follows once the correlation between the conditions is added;
  - regression and mediation: the results follow from the correlation matrix plus means and SDs;
  - Pearson: the result is the correlation, and nothing reproduces it.
  So the correlations are the one thing the basic tests need beyond APA's summaries, and the one
  thing summaries can never replace. A single correlation or a matrix of them has to be reported
  as it is.

## Decision
1. **Pearson: summaries insufficient.** The verdict is `summaries_insufficient` (condition 1 of
   0004 fails: the summaries do not determine the result, because the result is the summary).
   The reason reads: "r cannot be computed from summary statistics; reproducing it needs the raw
   data. n and r give t, p and the confidence interval, but r itself can only be reported, not
   reproduced." Sharing for a Pearson correlation means sharing the raw data.
2. **No Pearson appendix.** As for every analysis with this verdict, `sufficient_stats()` gives the
   verdict and advice. It stores no summaries, and `appendix()` refuses with the reason (an
   impossible request, `abort_impossible()`). The APA set already prints n (as df), r, p and the
   CI. An appendix could add nothing.
3. **The Pearson check stays, as coherence only.** `check_reported("pearson", ...)` still checks r,
   t, p and the CI against each other. A reviewer still catches a typo between r and p without
   the data. They are "coherent with the results" when they agree. None is "verified" (point 5).
4. **Every other test keeps its appendix.** Paired t stays "APA set + additions suffice" (the added
   r). Regression and mediation keep their sufficient sets, which hold the correlation matrix.
   Adding the correlations makes the appendix complete enough for every number to be checked for
   coherence. Coherence is enough for an appendix. Each of these appendices says that the
   correlations are what APA does not ask for, and that summaries cannot stand in for them.
5. **Levels: "verified" never rests on a correlation.** "Coherent" is split in two, which gives
   one ladder for every reported number:
   - **verified**: recomputed from per-variable summaries only (n, M, SD, counts);
   - **coherent with the descriptives**: holds against the reported descriptives, but the
     recomputation goes through a correlation. Its detail says verifying it needs the raw data;
   - **coherent with the results**: holds only against other reported results (p against t, r
     against t);
   - inconsistent, not reproducible, unconfirmed and not checkable stay as they are.
   - Why the line falls here: means and SDs cannot be checked without the raw data either, so the
     criterion is not "checkable or not". A mean or SD describes one variable on its own. A
     correlation describes how two variables vary together, which depends on which values belong
     together, and no per-variable summary carries that. The per-variable summaries (n, M, SD,
     counts) are APA's generic sufficient set (§3.7), and a test built only on them is reproduced
     completely, so "verified" fits it. A correlation carries the pairing, which only the raw data
     hold, and the relationship it describes is often the research question itself. Pearson is
     the extreme case: its result is that pairing.
   - A number's level comes from the relations that output it. A number that only agrees as an
     input (n, M, SD or r fed into a relation that holds) is "coherent with the results", as an
     input was "coherent" before. A correlation is never recomputed, so r itself is at best
     "coherent with the results" in every test.
   - When the descriptives are reported, "coherent with the descriptives" covers what a paired t
     recomputes through r (t, p, the CI of the difference, d_z), and in regression and mediation
     every coefficient, SE, β, R², adjusted R², F and model p. The regression intercept goes
     through b, so it is coherent with the descriptives too. Numbers recomputed from n, means, SDs
     or counts alone stay "verified", such as a paired t's df from n. When a paper does not report
     the descriptives a relation needs, its numbers stay "coherent with the results"; the ceiling
     line still shows what the test could reach.
   - For Pearson, r is the result, so r, t, p and the CI are at best "coherent with the results".
   - **A ceiling per check.** Each check prints the highest level the test can reach from
     summaries, and what lies above it: "Highest level from summaries: verified" (independent and
     one-sample t, ANOVA, χ²); "Highest level from summaries: coherent with the descriptives.
     Verifying needs the raw data" (paired t, regression, mediation); "Highest level from
     summaries: coherent with the results. Verifying needs the raw data" (Pearson). The ceiling is
     declared by the test's relations, not by the numbers a paper happened to report. Adding r
     takes a reader one step up; only the raw data reach the top.
   - The upgrade hint ("which missing numbers would raise it") never offers a correlation as a way
     to "verified". It can offer one as the way from "coherent with the results" to "coherent with
     the descriptives". Above that it names the raw data.
6. **Plan and docs.** The plan's v1 scope moves Pearson from "share, check and appendix" to "check
   only, verdict summaries insufficient". §3 gets Pearson as an example of the third verdict, next
   to rank tests. The coverage table follows from the registry. The README, vignettes and app
   texts that show a Pearson appendix change.
7. **Evidence.** Verdict labels do not change ranges, so the false-positive gate and planted
   errors stay as they are and must still pass (the gate's checked share counts checks that
   can falsify a number, whatever its label). Unit tests pin the Pearson verdict, `appendix()` refusing, and for one
   case per test which numbers reach which level, and the ceiling line. The gate's mediation
   criterion that tests for "coherent" tests for the matching new level, no looser. The appendix round trip
   drops Pearson and still expects every printed number verified or coherent.

## Consequences
- + The verdict is honest. reprokit no longer claims a correlation is reproduced from summaries.
- + The class point is concrete: for the basic tests, the correlations are what APA leaves out
  and what summaries cannot give. For Pearson, which is nothing but a correlation, there is no
  substitute for the data.
- − Pearson loses its appendix and its share output beyond the verdict. Tests, snapshots, the
  app's share path and the docs that show one change.
- − One more test sits under `summaries_insufficient`, so the coverage counts change.
- − `check_reported()`'s status values change ("coherent" becomes two values), and paired t,
  regression and mediation numbers that were "verified" become "coherent with the descriptives".
  Code that reads the statuses, the app, snapshots and the check vignette change with them.
